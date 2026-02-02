Damago 앱은 펫 키우기 게임의 특성상 '실시간성'이 매우 중요합니다. 파트너가 펫에게 밥을 주면 내 화면에서도 즉시 펫이 배부른 표정을 지어야 하고, 레벨업을 하면 즉시 반영되어야 합니다.
이를 위해 저희는 **Firestore SnapshotListener**를 시작점으로 하여, **GlobalStore**라는 전역 상태 저장소까지 이어지는 반응형 파이프라인을 구축했습니다.

---

## 🏗 아키텍처 오버뷰 (Data Flow)

데이터는 아래와 같은 파이프라인을 타고 흐릅니다.

1.  **FirestoreService (Low Level)**: `addSnapshotListener`를 통해 변경사항을 실시간으로 감지하고 `Decodable` 객체로 변환합니다.
2.  **Repository (Data Layer)**: Entity(DTO) 단위의 Publisher를 제공합니다.
3.  **UseCase (Domain Layer)**: `CombineLatest` 등을 사용하여 User, Couple, Pet 등 흩어진 데이터 스트림을 하나로 조합(Combine)합니다.
4.  **GlobalStore (Presentation/State)**: 조합된 데이터를 구독하며 `GlobalState`라는 단일 진실 공급원(Single Source of Truth)을 유지합니다.
5.  **ViewModel/View**: `GlobalStore.globalState`를 구독하여 UI를 그립니다.

```mermaid
graph TD
    subgraph "External"
        Cloud((Firestore Cloud))
    end

    subgraph "Infrastructure Layer"
        FS[FirestoreService]
        NoteFS["addSnapshotListener<br/>Publisher Conversion<br/>Multicast & Autoconnect"]
        
        Cloud -->|Realtime Updates| FS
        FS -.- NoteFS
    end

    subgraph "Data Layer"
        UserRepo[UserRepository]
        PetRepo[PetRepository]
        CoupleRepo[CoupleRepository]
        
        FS -->|Decoded DTO| UserRepo
        FS -->|Decoded DTO| PetRepo
        FS -->|Decoded DTO| CoupleRepo
    end

    subgraph "Domain Layer"
        UC[ObserveGlobalStateUseCase]
        NoteUC["CombineLatest3<br/>switchToLatest<br/>Logic: Merge Snapshots"]
        
        UserRepo -->|UserSnapshot Stream| UC
        PetRepo -->|PetSnapshot Stream| UC
        CoupleRepo -->|CoupleSnapshot Stream| UC
        UC -.- NoteUC
    end

    subgraph "Presentation Layer"
        GS[GlobalStore]
        NoteGS["CurrentValueSubject<br/>Single Source of Truth"]
        
        VM[ViewModel]
        View[View / ViewController]
        
        UC -->|GlobalState| GS
        GS -.- NoteGS
        GS -->|State Publisher| VM
        VM -->|Output Driver| View
    end

```

---

## 1. Deep Dive: Low-Level Listener (FirestoreService)

# [Deep Dive] Firestore SnapshotListener와 Combine의 우아한 결합

Firestore의 `addSnapshotListener`는 실시간 데이터를 가져오는 강력한 도구이지만, 이를 단순히 사용하는 것과 **Combine의 스트림 최적화**를 거쳐 사용하는 것에는 큰 성능적, 비용적 차이가 있습니다.

Damago 프로젝트의 `FirestoreServiceImpl`이 어떤 의도를 가지고 설계되었는지, 그리고 각 Combine 연산자들이 데이터 흐름을 어떻게 정제하는지 상세히 분석합니다.

---

### 1. 핵심 코드: `FirestoreServiceImpl`

```swift
func observe<T: Decodable>(collection: String, document: String) -> AnyPublisher<Result<T, Error>, Never> {
    lock.lock()
    defer { lock.unlock() }

    let path = "\(collection)/\(document)"

    // 1. 캐싱 (Identity Strategy)
    if let existingObserver = observers[path] as? AnyPublisher<Result<T, Error>, Never> {
        return existingObserver
    }

    let subject = PassthroughSubject<Result<T, Error>?, Never>()

    // 2. 비동기 콜백 바인딩
    let listener = Firestore.firestore()
        .collection(collection)
        .document(document)
        .addSnapshotListener { snapshot, error in
            // ... (데이터 디코딩 및 subject.send)
        }

    // 3. 데이터 흐름 정제 파이프라인
    let publisher = subject
        .handleEvents(receiveCancel: { [weak self] in
            self?.removeObserver(path: path, listener: listener)
        })
        .multicast { CurrentValueSubject<Result<T, Error>?, Never>(nil) }
        .autoconnect()
        .compactMap { $0 }
        .eraseToAnyPublisher()

    observers[path] = publisher
    return publisher
}
```

---

### 2. 왜 이렇게 설계했는가? (Design Intent)

#### 💰 비용과 성능의 최적화 (Multicasting)
Firestore는 리스너 하나당 비용이 발생하며, 네트워크 대역폭을 소모합니다. 만약 홈 화면의 여러 컴포넌트가 동시에 '유저 정보'를 구독한다면, 리스너가 중복으로 생성되는 것은 엄청난 낭비입니다. 
우리의 의도는 **"물리적 연결은 하나만 유지하되, 논리적 구독자는 무한히 늘어날 수 있게 하는 것"**입니다.

### 🛡️ 리소스 관리의 자동화
리스너를 생성하는 것만큼 중요한 것이 **제때 끄는 것**입니다. 수동으로 `remove()`를 호출하는 방식은 누락의 위험이 큽니다. 우리는 **"더 이상 이 데이터를 보는 뷰가 없을 때 자동으로 리스너가 자폭하게"** 만들고자 했습니다.

---

### 3. 연산자별 상세 분석 (Operator Magic)

데이터 흐름이 정제되는 과정을 연산자 단위로 뜯어보겠습니다.

#### ① `multicast` + `CurrentValueSubject`
**"Cold Observable을 Hot Observable로 변환"**

*   **의도**: `subject` 자체는 구독자가 생길 때마다 새로운 이벤트를 발생시키는 Unicast 방식입니다. 이를 **공유 가능한 스트림**으로 변환해야 합니다.
*   **왜 `CurrentValueSubject`인가?**: 
    *   새로운 구독자(예: 뒤늦게 들어온 화면)가 생겼을 때, Firestore에서 다음 데이터가 올 때까지 기다리게 해서는 안 됩니다. 
    *   가장 최근에 받아온 성공적인 상태를 **메모리에 들고 있다가(Replay)**, 새 구독자에게 즉시 쏴주기 위해 상태 저장 능력이 있는 `CurrentValueSubject`를 멀티캐스트의 버퍼로 사용했습니다.

#### ② `autoconnect`
**"연결 생명주기 관리의 자동화"**

*   **의도**: 멀티캐스트로 만들어진 중계소는 원래 누군가 "이제 시작해!"라고 `connect()`를 눌러줘야 작동합니다. 
*   **역할**: 
    1.  **최초의 구독자**가 나타나면 자동으로 Firestore 연결을 수행합니다.
    2.  이후의 구독자들에게는 별도의 연결 없이 중계소의 데이터만 공유합니다.
    3.  모든 구독자가 사라지면 Upstream에 취소 신호를 보냅니다.

#### ③ `handleEvents(receiveCancel:)`
**"안전한 자원 회수"**

*   **의도**: `autoconnect`에 의해 모든 구독자가 사라졌을 때, 실제 Firestore 리스너를 제거해야 합니다.
*   **역할**: 스트림이 취소되는 이벤트를 가로채서 `listener.remove()`를 실행합니다. 이를 통해 메모리 누수와 불필요한 네트워크 비용을 완벽하게 차단합니다.

#### ④ `compactMap`
**"초기 잡음 제거"**

*   **의도**: `CurrentValueSubject`는 초기값(`nil`)이 필수입니다. 하지만 UI 계층에서는 아직 로드되지 않은 `nil` 상태를 처리하고 싶지 않습니다.
*   **역할**: 스트림의 시작점에 있는 의미 없는 `nil`을 걸러내고, **실제 데이터가 도착한 시점부터**만 이벤트를 방출하도록 정제합니다.

---

## 2. 스트림의 결합 (UseCase Layer)

단순히 유저 정보만 필요한 게 아니라, 파트너 정보, 펫 정보, 커플 정보가 모두 합쳐져야 하나의 의미 있는 '앱 상태'가 됩니다.
`ObserveGlobalStateUseCase`는 이 흩어진 퍼즐 조각들을 맞추는 역할을 합니다.

### 📝 코드: `ObserveGlobalStateUseCaseImpl`

```swift
final class ObserveGlobalStateUseCaseImpl: ObserveGlobalStateUseCase {
    
    func execute(uid: String) -> AnyPublisher<GlobalState, Never> {
        // 1. 메인이 되는 유저 정보를 먼저 구독
        userRepository.observeUserSnapshot(uid: uid)
            .map { result -> AnyPublisher<GlobalState, Never> in
                switch result {
                case let .success(userSnapshot):
                    // 유저 정보가 오면, 그 안의 ID들을 이용해 나머지 정보를 구독하러 감
                    return self.combineSnapshots(userSnapshot: userSnapshot)
                case .failure:
                    return Just(GlobalState.empty).eraseToAnyPublisher()
                }
            }
            .switchToLatest() // 유저 정보(예: 커플 ID)가 바뀌면 이전 스트림을 버리고 새로운 스트림으로 갈아탐
            .eraseToAnyPublisher()
    }

    private func combineSnapshots(userSnapshot: UserSnapshotDTO) -> AnyPublisher<GlobalState, Never> {
        // 2. 유저 정보에 있는 ID들로 각각의 스트림 생성
        
        // 커플 정보 스트림
        let coupleStream: AnyPublisher<CoupleSnapshotDTO?, Never> = ...
            
        // 펫 정보 스트림 (담아고 ID가 있을 때만 구독)
        let petStream: AnyPublisher<PetSnapshotDTO?, Never>
        if let damagoID = userSnapshot.damagoID {
            petStream = petRepository.observePetSnapshot(damagoID: damagoID)
                .map { try? $0.get() } // 에러 처리 간소화
                .prepend(nil) // 초기값 보장
                .eraseToAnyPublisher()
        } else {
            petStream = Just(nil).eraseToAnyPublisher()
        }

        // 파트너 정보 스트림
        let partnerStream: AnyPublisher<UserSnapshotDTO?, Never> = ...

        // 3. CombineLatest3를 이용해 셋 중 하나라도 변하면 새로운 GlobalState 방출
        return Publishers.CombineLatest3(coupleStream, petStream, partnerStream)
            .map { couple, pet, partner in
                GlobalState(
                    nickname: userSnapshot.nickname,
                    opponentName: partner?.nickname,
                    coupleID: couple?.id ?? userSnapshot.coupleID, // Fallback 로직
                    petName: pet?.petName,
                    petType: pet?.petType,
                    level: pet?.level,
                    isHungry: pet?.isHungry,
                    // ... 기타 필드 매핑
                )
            }
            .eraseToAnyPublisher()
    }
}
```

### 💡 핵심 포인트
*   **`switchToLatest`**: 유저의 상태(예: 커플 매칭 해제, 새로운 펫 입양)가 변하면 구독해야 할 대상(Document ID)이 바뀝니다. 이때 `map` + `switchToLatest` 패턴을 사용하여 동적으로 구독 대상을 갈아끼웁니다.
*   **`CombineLatest3`**: 커플 정보, 펫 정보, 파트너 정보 중 **어느 하나라도 변경되면** 즉시 새로운 `GlobalState`를 만들어냅니다. 이것이 '실시간 동기화'의 마법이 일어나는 지점입니다.

---

## 3. GlobalStore: 단일 진실 공급원 (The Output)

마지막으로 `GlobalStore`는 이 복잡한 스트림을 구독하고 유지하며, 앱 전체에 현재 상태를 전파합니다.

### 📝 코드: `GlobalStore`

```swift
final class GlobalStore: GlobalStoreProtocol {
    private let globalStateSubject = CurrentValueSubject<GlobalState, Never>(.empty)
    
    // 외부에는 읽기 전용 Publisher만 노출
    var globalState: AnyPublisher<GlobalState, Never> {
        globalStateSubject.eraseToAnyPublisher()
    }

    func startMonitoring(uid: String) {
        stopMonitoring() // 기존 리스너 정리

        observeGlobalStateUseCase.execute(uid: uid)
            // scan을 활용하여 이전 상태(oldState)와 비교 가능하게 만듦
            .scan((nil, GlobalState.empty)) { (pair, newState) in
                (pair.1, newState) // (Old, New)
            }
            .sink { [weak self] oldState, newState in
                guard let self = self else { return }
                
                // 예: 커플 연결이 끊어졌을 때 특정 노티피케이션 발송
                if oldState?.coupleID != nil, newState.coupleID == nil {
                    NotificationCenter.default.post(name: .authenticationStateDidChange, object: nil)
                }
                
                // 최신 상태 업데이트 -> 이를 구독하는 모든 View가 갱신됨
                self.globalStateSubject.send(newState)
            }
            .store(in: &cancellables)
    }
}
```

---

## 4. 결론: 무엇이 좋은가?

이러한 **Firestore -> Combine -> GlobalStore** 파이프라인을 구축함으로써 얻은 이점은 명확합니다.

1.  **완전한 반응형 UI**: 개발자는 "데이터가 바뀌면 UI를 업데이트해라"라는 코드를 짤 필요가 없습니다. 그냥 **"이 데이터가 UI다"**라고 선언하면 끝입니다.
2.  **데이터 일관성 (Consistency)**: `GlobalStore`가 유일한 진실 공급원이므로, 홈 화면의 펫 레벨과 마이페이지의 펫 레벨이 다르게 표시되는 등의 불일치 문제가 원천 차단됩니다.
3.  **리소스 효율성**: `FirestoreServiceImpl`의 캐싱 로직 덕분에 화면이 여러 개 떠 있어도 동일한 문서는 단 한 번만 리스닝합니다.

Damago는 이 구조를 통해 복잡한 실시간 동기화 로직을 비즈니스 로직과 UI로부터 완전히 격리시키는 데 성공했습니다.
