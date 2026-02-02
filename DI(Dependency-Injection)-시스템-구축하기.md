Damago 프로젝트는 외부 라이브러리(Swinject 등)에 의존하지 않고, Swift의 언어적 특성을 활용한 **경량화된 커스텀 DI Container**를 직접 구현하여 사용하고 있습니다.

이 글에서는 Damago DI 시스템이 어떤 의도를 가지고 어떻게 작성되었는지 소개합니다.

---

## 1. Core Component: DIContainer

DI 시스템의 심장인 `DIContainer`는 의존성을 등록(`register`)하고 해결(`resolve`)하는 역할을 담당합니다.

### 1.1 DependencyName & ExpressibleByStringLiteral
같은 타입이라도 용도에 따라 다른 인스턴스를 주입해야 할 때가 있습니다 (예: `NetworkProvider`가 `Auth`용과 `API`용으로 나뉘는 경우). 이를 구분하기 위해 `DependencyName` 타입을 정의했습니다.

```swift
struct DependencyName: Hashable, ExpressibleByStringLiteral {
    let rawValue: String

    // ExpressibleByStringLiteral 채택으로 "Network" 같은 문자열 리터럴로 직접 초기화 가능
    init(stringLiteral value: String) {
        self.rawValue = value
    }
}
```
*   **작성 의도**: 문자열을 래핑하여 타입 안정성을 높이면서도, `ExpressibleByStringLiteral`을 채택하여 호출부에서는 문자열처럼 간편하게 사용할 수 있도록 편의성을 제공했습니다.

### 1.2 DependencyScope
객체의 생명주기를 관리하기 위해 두 가지 스코프를 지원합니다.

```swift
enum DependencyScope {
    case singleton  // 앱 실행 중 단 하나의 인스턴스만 유지 (메모리 상주)
    case transient  // 요청할 때마다 매번 새로운 인스턴스 생성
}
```

### 1.3 Thread Safety와 NSRecursiveLock
`AppDIContainer`는 멀티 스레드 환경에서 안전하게 동작해야 합니다. 이를 위해 `Actor`가 아닌 `NSRecursiveLock`을 사용했습니다.

```swift
final class AppDIContainer: DIContainer, @unchecked Sendable {
    // ...
    private let lock = NSRecursiveLock()

    func resolve<T>(_ type: T.Type, name: DependencyName? = nil) -> T {
        lock.lock()
        defer { lock.unlock() }
        // ...
    }
}
```

*   **왜 Actor를 쓰지 않았는가?**: `resolve` 메서드는 UI 렌더링이나 동기 함수 내부에서 즉시 값을 반환해야 하는 경우가 많습니다. `Actor`를 사용하면 모든 `resolve` 호출이 `await`를 필요로 하게 되어, 비동기 컨텍스트가 아닌 곳(예: `init`, `viewDidLoad`)에서의 사용이 매우 번거로워집니다.
*   **왜 NSRecursiveLock인가?**: `A` 객체를 생성하다가 의존성인 `B`를 `resolve`하고, `B`가 다시 `C`를 `resolve`하는 재귀적 호출 상황에서 Deadlock을 방지하기 위해 일반 `NSLock` 대신 `NSRecursiveLock`을 선택했습니다.

---

## 2. 모듈화의 핵심: Assembly & Assembler

모든 의존성 등록 코드를 `AppDelegate`나 한 파일에 몰아넣으면 가독성이 떨어지고 동일한 코드를 여러 작업자가 수정하면서 충돌이 발생하는 등 유지보수가 어려워집니다. 이를 역할별로 나누기 위해 `Assembly` 패턴을 도입했습니다.

### 2.1 Assembly Protocol
각 모듈(Network, Repository, UseCase 등)은 스스로 의존성을 컨테이너에 등록하는 방법을 알고 있습니다.

```swift
protocol Assembly {
    func assemble(_ container: DIContainer)
}
```

### 2.2 Assembler
앱 시작 시 여러 `Assembly`들을 모아서 한 번에 컨테이너에 등록해주는 관리자입니다.

```swift
final class AppAssembler {
    private let assemblies: [Assembly] = [
        ServiceAssembly(),     // Network, Auth, Crypto 등
        RepositoryAssembly(),  // Data Layer
        UseCaseAssembly(),     // Domain Layer
        StoreAssembly()        // Global State Store
    ]

    func assemble(_ container: any DIContainer) {
        assemblies.forEach { $0.assemble(container) }
    }
}
```

---

## 3. 실제 사용 예시

### 3.1 ServiceAssembly 구현
네트워크나 기본 서비스들을 등록하는 Assembly입니다.

```swift
final class ServiceAssembly: Assembly {
    func assemble(_ container: any DIContainer) {
        // 싱글톤 등록 (기본값)
        container.register(NetworkProvider.self) {
            NetworkProviderImpl {
                // ...
            }
        }
        
        // 의존성 주입을 활용한 등록
        container.register(AuthService.self) {
            // AuthService는 WindowProvider를 필요로 함 -> container.resolve로 즉시 주입
            AuthServiceImpl(windowProvider: container.resolve(WindowProvider.self))
        }
    }
}
```

### 3.2 ViewController에서의 주입 (Presentation Layer)
`UseCase`나 `ViewModel`을 주입받을 때도 간편하게 해결할 수 있습니다.

```swift
// UseCaseAssembly.swift
container.register(HomeUseCase.self) {
    HomeUseCaseImpl(repository: container.resolve(HomeRepository.self))
}

// ViewModel 생성 시 (또는 Coordinator에서)
let useCase = AppDIContainer.shared.resolve(HomeUseCase.self)
let viewModel = HomeViewModel(useCase: useCase)
```

---

## 4. 마무리하며

Damago의 DI 시스템은 **단순함(Simplicity)**과 **안정성(Stability)**을 최우선으로 설계되었습니다.

1.  **커스텀 컨테이너**: 불필요한 기능 없이 프로젝트에 딱 맞는 경량 컨테이너 구현.
2.  **재귀적 락 사용**: 복잡한 의존성 그래프 해결 시 발생할 수 있는 교착 상태 방지 및 동기적 해결 지원.
3.  **Assembly 패턴**: 계층별로 명확하게 분리된 의존성 등록 로직.
4.  **확장성**: `DependencyName`과 `Scope`를 통해 다양한 요구사항 수용 가능.

이 구조 덕분에 비즈니스 로직 작성 시 객체 생성의 복잡함에서 벗어나, 필요한 인터페이스를 정의하고 주입받는 것에만 집중할 수 있게 되었습니다.
