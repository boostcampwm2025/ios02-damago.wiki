
DamagoAttributes는 @MainActor 등의 액터 격리 어트리뷰트를 명시하지 않았습니다.  
그럼에도 불구하고 ActivityAttributes 준수(conformance)와 관련하여 다음과 같은 경고가 발생했습니다.

<img width="914" height="528" alt="SCR-20260115-brer" src="https://github.com/user-attachments/assets/df3759d3-b86e-4d0f-b225-30e685aac398" />
<img width="555" height="237" alt="SCR-20260115-bwwt" src="https://github.com/user-attachments/assets/d060b56b-327e-45f9-9af0-8a59dca32cef" />

---

따로 격리하지 않은 객체에 `MainActor`가 기본 적용 되는 것을 토대로 원인을 추정해보니 SwiftCompiler 타깃의 build setting에서 default actor isolation이 MainActor로 설정되어있는 것 때문으로 예상되었습니다.  

실제로 해당 값을 non-isolated로 변경할 경우 관련 경고가 모두 사라지는 것을 확인했습니다. 

<img width="549" height="113" alt="SCR-20260115-bwto" src="https://github.com/user-attachments/assets/2e5eda66-ddaa-4c63-ba1e-76cc1d879aa6" />

---

해당 원인에 대한 선택지로 세 가지 정도를 찾을 수 있었습니다.  

1. 메인 앱 타깃의 빌드 설정에서 default actor isolation을 non-isolated로 변경하고, UI코드에 MainActor처리를 꼼꼼하게 챙긴다.
2. 문제가 되는 AppIntent코드를 메인스레드에서 동작하도록 한다.
3. Attributes코드를 별도의 package로 분리하여 사용하고, non-isolated를 적용한다.

우선 1번의 default actor isolation을 non-isolation으로 변경하는 해결법은 사이드 이펙트가 발생할 수 있다고 생각되어 해당 값을 임의로 변경하지 않는 것이 낫다고 생각되었습니다.  
예상된 변화는 다음과 같았습니다. 
- UI Thread 규칙을 컴파일러가 잘 잡기 힘들어진다.(격리 및 경고가 기본이 아니므로 메인 스레드로 보호하는 것을 반드시 챙겨야 함)  
- 레이스 컨디션을 실수로 만들 가능성이 생긴다.(암묵적으로 직렬 실행이 보장되는 코드가 줄어들고, 여러 task에서 접근하는 경우가 발생할 수 있음)

다음으로 3번의 경우엔 다양한 곳에서 Attributes 코드를 사용하고 있어 팀원들과 충분한 상의 후 리팩토링 형태로 변경하는 것이 적절할 것이라 생각되었습니다. 

따라서 당장 조치할 수 있는 2번 해결책을 선택하여 적용했습니다.  
다음과 같은 Activity 객체 관련 코드에 대해 개선을 시작했습니다.
```swift
guard let activity = Activity<DamagoAttributes>.activities.first(where: { $0.id == activityID }) else {
            return .result()
        }
```

```swift
guard let activity = Activity<DamagoAttributes>.activites.first(where: { $0.id == activityID }) else { return .result() }
var state = activity.content.state
state.screen = .sending
await activity.update(ActivityContent(state: state, staleDate: nil))
```

---

최종적으로 중첩 함수 형태로 내부에 분리하여 다음과 같은 코드로 개선하였습니다.  
```swift
func perform() async throws -> some IntentResult {
        @MainActor
        func setScreen(_ screen: DamagoAttributes.Screen) async {
            guard let activity = Activity<DamagoAttributes>.activities.first(where: { $0.id == activityID }) else {
                return
            }
            var next = activity.content.state
            next.screen = screen
            await activity.update(ActivityContent(state: next, staleDate: nil))
        }

        // 1) 전송 중 화면
        await setScreen(.sending)

        let networkProvider = NetworkProvider()

        do {
            // 2) 네트워크 (메인 액터에서 하지 않음)
            try await networkProvider.requestSuccess(
                PushAPI.poke(udid: udid, message: message)
            )

            // 3) 성공: idle 복귀
            await setScreen(.idle)
        } catch {
            // 3) 실패: 에러 화면 노출
            await setScreen(.error)

            // 짧게 보여준 뒤 idle 복귀
            try? await Task.sleep(nanoseconds: 1_200_000_000)
            await setScreen(.idle)
        }

        return .result()
    }
}
```