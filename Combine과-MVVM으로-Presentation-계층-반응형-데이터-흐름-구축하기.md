저희 프로젝트 Damago에서는 이 문제를 해결하기 위해 **Combine 프레임워크**를 활용한 MVVM 아키텍처를 채택했습니다.

**Custom UI Publisher**, 그리고 **렌더링 최적화를 위한 Custom Operator**들을 어떻게 유기적으로 결합했는지 실제 코드를 통해 상세히 살펴보겠습니다.

---

## 1. 배경: 우리가 마주했던 문제들

아키텍처를 개편하기 전, 우리는 흔히 발생하는 iOS 개발의 고질적인 문제들에 직면했습니다.

### 😢 분산된 비즈니스 로직과 상태 불일치
기존의 명령형 방식에서는 UI 이벤트가 발생할 때마다 ViewController가 직접 상태를 변경하거나, 여러 Closure를 통해 데이터를 전달받았습니다.

*   **문제 1 (Massive VC):** `addTarget`, `delegate` 메서드들이 다수 생기며 VC가 비대해짐.
*   **문제 2 (Race Condition):** 여러 비동기 작업(Network, UserSession)이 동시에 상태를 건드리며 UI가 꼬이는 현상.
*   **문제 3 (Main Thread Safety):** 백그라운드 작업 후 UI 업데이트 시 `DispatchQueue.main.async` 누락으로 인한 런타임 에러.
*   **문제 4 (Over-Rendering):** 데이터의 일부분만 바뀌어도 화면 전체를 다시 그리거나, 값이 바뀌지 않았는데도 UI 업데이트 로직이 실행되는 낭비.

우리는 이러한 문제들을 **"데이터 흐름의 단방향화"**와 **"상태의 중앙 집중화"**를 통해 해결하고자 했습니다.

---

## 2. Core Architecture: ViewModel Protocol

모든 ViewModel이 동일한 인터페이스를 가지도록 강제함으로써 가독성과 유지보수성을 확보했습니다.

```swift
// Sources/Presentation/Shared/Protocols/ViewModel.swift
import Combine

/// 모든 ViewModel이 준수해야 할 프로토콜
/// @MainActor를 통해 모든 상태 변화와 변환 로직이 메인 스레드에서 안전하게 실행됨을 보장합니다.
@MainActor
protocol ViewModel {
    /// View에서 발생하는 모든 이벤트 (Taps, TextInputs, LifeCycle)
    associatedtype Input
    
    /// View가 표현해야 할 단일 진실 공급원(Single Source of Truth)
    associatedtype State
    
    /// View에게 전달될 최종 출력 스트림
    typealias Output = AnyPublisher<State, Never>

    /// Input을 받아 비즈니스 로직을 수행하고 State 스트림으로 변환합니다.
    func transform(_ input: Input) -> Output
}
```

---

## 3. UI 인터랙션의 선언적 처리: UIControl+Publisher

`UIControl`을 확장하여 UI 이벤트를 하나의 스트림(Publisher)으로 취급할 수 있게 되었습니다.

### 🛠 UIButton+Publisher 예시
실제 프로젝트에서 사용하는 `tapPublisher`의 구현 방식입니다.

```swift
// Sources/Presentation/Shared/Utils/UIButton+Publisher.swift

extension UIButton {
    /// 버튼 탭 이벤트를 Publisher로 반환합니다.
    var tapPublisher: AnyPublisher<Void, Never> {
        controlPublisher(for: .touchUpInside)
            .map { _ in }
            .eraseToAnyPublisher()
    }
}

// 내부적으로는 UIControl.Event를 구독하는 Custom Publisher를 사용합니다.
extension UIControl {
    func controlPublisher(for event: UIControl.Event) -> AnyPublisher<UIControl, Never> {
        return InteractionPublisher(control: self, event: event)
            .eraseToAnyPublisher()
    }
}
```

이 확장을 통해 ViewController의 `viewDidLoad`는 다음과 같이 깔끔하게 변합니다.

```swift
// ViewController 내에서의 사용
let input = HomeViewModel.Input(
    feedButtonDidTap: mainView.feedButton.tapPublisher,
    pokeButtonDidTap: mainView.pokeButton.tapPublisher
)
```

---

## 4. 실전! HomeViewModel 분석 (The Logic)

우리 프로젝트의 중심인 `HomeViewModel`을 통해 실제 데이터가 어떻게 가공되는지 보겠습니다.

### 4.1 State와 Route 설계
상태(`State`)는 화면을 그리기 위한 순수 데이터이며, `Route`는 네비게이션이나 알럿 같은 일회성 액션을 담당합니다.

```swift
final class HomeViewModel: ViewModel {
    struct State: Equatable {
        var isLoading = true
        var petName = ""
        var petType = ""
        var level = 0
        var currentExp = 0
        var maxExp = 0
        var foodCount = 0
        var isFeeding = false // 먹이 주기 진행 상태
        
        // 💡 계산 속성을 활용한 UI 로직 캡슐화
        // View는 "언제 활성화되는지" 몰라도 됩니다. 그냥 이 값을 바인딩할 뿐입니다.
        var isFeedButtonEnabled: Bool { foodCount > 0 && !isFeeding }
        
        // 일회성 이벤트를 위한 Pulse
        var route: Pulse<Route>?
    }

    enum Route: Equatable {
        case nameChangeSuccess
        case error(message: String)
    }

    @Published private var state = State()
    
    // ... 초기화 및 의존성 주입 생략 ...
}
```

### 4.2 Transform 메서드: 파이프라인 구축
`transform`은 Input 퍼블리셔들을 `sink`하여 내부 상태를 변경하는 거대한 컨트롤 타워 역할을 합니다.

```swift
func transform(_ input: Input) -> AnyPublisher<State, Never> {
    // 1. 초기 데이터 페칭
    input.viewDidLoad
        .receive(on: DispatchQueue.main)
        .sink { [weak self] in
            self?.fetchUserInfo()
            self?.bindGlobalState()
        }
        .store(in: &cancellables)

    // 2. 사용자의 '먹이 주기' 인터랙션 처리
    input.feedButtonDidTap
        .receive(on: DispatchQueue.main)
        .sink { [weak self] in 
            self?.feedPet() // 내부에서 state.isFeeding = true 등으로 상태 업데이트
        }
        .store(in: &cancellables)

    // 3. 펫 이름 변경 로직
    input.petNameChangeSubmitted
        .receive(on: DispatchQueue.main)
        .sink { [weak self] name in
            self?.updatePetName(name: name)
        }
        .store(in: &cancellables)

    // 최종적으로 @Published 변수인 state를 Publisher로 내보냅니다.
    return $state.eraseToAnyPublisher()
}
```

---

## 5. 최적화의 핵심: Custom UI Operators (The Performance)

단순히 `$state` 전체를 구독하면, `level`만 바뀌었는데 `coinAmount` 레이블까지 다시 그려질 수 있습니다. 이를 방지하기 위해 우리는 **"State Slicing"** 기법과 이를 돕는 커스텀 연산자를 구현했습니다.

### 🚀 mapForUI와 compactMapForUI
이 연산자들은 **[변환 -> 중복 제거 -> 메인 스레드 전달]**이라는 UI 업데이트의 필수 3단계를 자동화합니다.

```swift
// Sources/Presentation/Shared/Utils/Combine+.swift

extension Publisher where Failure == Never {
    /// UI 업데이트에 최적화된 형태로 데이터를 가공합니다.
    /// 값이 Equatable을 준수할 경우, 동일한 값은 방출하지 않아 불필요한 UI 렌더링을 방지합니다.
    func mapForUI<T: Equatable>(
        _ transform: @escaping (Output) -> T
    ) -> AnyPublisher<T, Failure> {
        self
            .map(transform)
            .removeDuplicates() // 🔥 값의 변화가 없을 때 Downstream을 차단하여 렌더링 최적화
            .receive(on: DispatchQueue.main) // 🔥 UI 작업은 항상 메인 스레드 보장
            .eraseToAnyPublisher()
    }
}
```

### 💓 Pulse: "이미 처리된 이벤트인가?"
`State` 내에 `Route`를 두면, 화면 회전이나 다른 상태 변화로 인해 `State`가 재방출될 때 알럿이 다시 뜨는 문제가 생깁니다. 이를 방지하기 위해 `Pulse` 구조체를 사용합니다.

```swift
struct Pulse<R>: Equatable {
    let value: R
    private let id = UUID() // 매번 고유 ID 생성

    // id가 같을 때만 같은 것으로 간주하므로, 
    // 동일한 value라도 새로 생성된 Pulse는 removeDuplicates를 통과하게 됩니다.
    static func == (lhs: Pulse<R>, rhs: Pulse<R>) -> Bool {
        lhs.id == rhs.id
    }
}
```

---

## 6. HomeViewController에서의 바인딩 실례 (The Result)

이제 ViewController의 코드가 얼마나 선언적이고 안전해졌는지 확인해봅시다.

```swift
// HomeViewController.swift

func bind(_ output: HomeViewModel.Output) {
    
    // 1. 코인 업데이트: 오직 totalCoin이 변할 때만 레이블 텍스트가 설정됩니다.
    output
        .mapForUI { $0.totalCoin }
        .sink { [weak self] amount in
            self?.mainView.updateCoin(amount: amount) 
        }
        .store(in: &cancellables)

    // 2. 펫 상태 업데이트: petType이나 isHungry가 변할 때만 이미지 리소스를 교체합니다.
    output
        .mapForUI({ ($0.petType, $0.isHungry) }, isDuplicate: ==)
        .sink { [weak self] petType, isHungry in
            self?.mainView.updateCharacter(petType: petType, isHungry: isHungry)
        }
        .store(in: &cancellables)

    // 3. 버튼 상태: 비즈니스 로직(Enabled 여부)은 이미 ViewModel에서 계산되어 넘어옵니다.
    output
        .mapForUI { HomeView.FeedButtonState(foodAmount: $0.foodCount, isEnabled: $0.isFeedButtonEnabled) }
        .sink { [weak self] state in
            self?.mainView.updateFeedButton(state: state)
        }
        .store(in: &cancellables)

    // 4. 네비게이션(Route) 처리: pulse 연산자를 사용하여 한 번만 실행됨을 보장합니다.
    output
        .pulse(\.route)
        .sink { [weak self] route in
            self?.handleRoute(route)
        }
        .store(in: &cancellables)
}
```

---

## 7. 아키텍처 도입 후의 변화

1.  **버그 감소**: 상태의 단방향 흐름 덕분에 "왜 이 레이블이 안 바뀌지?" 혹은 "왜 엉뚱한 값이 들어있지?"와 같은 추적하기 어려운 버그가 거의 사라졌습니다.
2.  **테스트 효율성**: UI 로직이 ViewModel의 `State` 계산 속성으로 이동하면서, View를 띄우지 않고도 **Unit Test**만으로 모든 비즈니스 규칙(예: 먹이가 0개면 버튼 비활성화)을 검증할 수 있게 되었습니다.
3.  **성능 향상**: `removeDuplicates`를 통한 렌더링 최적화 덕분에 복잡한 애니메이션이 포함된 홈 화면에서도 부드러운 프레임 유지가 가능해졌습니다.
4.  **코드 리뷰의 용이성**: 모든 화면이 `Input/Output`이라는 동일한 규격을 따르므로, 다른 팀원이 쓴 코드라도 로직의 흐름을 단번에 파악할 수 있게 되었습니다.
