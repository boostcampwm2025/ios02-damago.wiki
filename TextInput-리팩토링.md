## 1차 리팩토링

TextInput 관련 유틸은 `UITextField`와 `UITextView`의 텍스트 변경을 공통 퍼블리셔로 다루고,
최대 길이 제한 및 글자 수 카운터 UI를 제공하기 위한 구성입니다.

### 목적
- 텍스트 입력 변경을 Combine 퍼블리셔로 통합
- `maxLength` 기반 길이 제한 공통 처리
- 현재 글자 수/최대 글자 수 카운터 UI 제공

### 파일 구성
- `TextInputState.swift`
  텍스트 입력 상태 모델 및 저장소
- `TextInputPublishing.swift`
  텍스트 변경 퍼블리셔
- `TextInputMaxLength.swift`
  maxLength 로직, KVO 감지
- `UITextField+TextInput.swift`
  UITextField 확장 구현
- `UITextView+TextInput.swift`
  UITextView 확장 구현

### 동작 요약
- 텍스트 변경 시 NotificationCenter 기반으로 퍼블리셔 발행
- `maxLength`가 설정되면 길이 제한을 적용
- 글자 수 카운터 라벨을 UI에 표시
- 프로그램적으로 텍스트를 할당하는 경우에도 KVO로 카운터를 갱신

### 동작 방식

#### 1) 텍스트 변경 퍼블리셔
`UITextField`/`UITextView`는 NotificationCenter 기반으로 변경 이벤트를 발행하고, 이를 공통 퍼블리셔로 래핑합니다.

```swift
extension TextInputPublishing {
    var textPublisher: AnyPublisher<String, Never> {
        NotificationCenter.default.publisher(
            for: Self.textDidChangeNotificationName,
            object: self
        )
        .map { [weak self] _ in self?.currentText() ?? "" }
        .eraseToAnyPublisher()
    }
}
```

#### 2) maxLength 설정 및 옵저버 등록
`maxLength`를 지정하면 변경 알림 옵저버를 등록하고, 길이 제한 및 카운터 업데이트를 수행합니다.

```swift
var maxLength: Int? {
    get { textInputState.maxLength }
    set {
        textInputState.maxLength = newValue

        if newValue == nil {
            removeMaxLengthObserverIfNeeded()
        } else {
            registerMaxLengthObserverIfNeeded()
            enforceMaxLengthIfNeeded()
            updateCounterLabelIfNeeded()
        }
    }
}
```

#### 3) 길이 제한 적용
현재 텍스트가 최대 길이를 초과하면 잘라내고, 커서/이벤트를 동기화합니다.

```swift
private func enforceMaxLengthIfNeeded() {
    guard let maxLength, maxLength >= 0 else { return }
    guard let text = currentText(), text.count > maxLength else { return }
    let limited = String(text.prefix(maxLength))
    setText(limited)
    didEnforceMaxLength(limited.count)
}
```

#### 4) 카운터 UI 업데이트
텍스트 변경 시 현재 글자 수와 최대 글자 수를 표기합니다.

```swift
private func updateCounterLabelIfNeeded() {
    guard let maxLength, maxLength >= 0 else { return }
    let current = currentText()?.count ?? 0
    updateCounterLabel(current: current, max: maxLength)
}
```

### 퍼블리셔
- `textPublisher`
- `trimmedTextPublisher`
- `nonEmptyTextPublisher`

### maxLength
- `maxLength: Int?`
- `nil`이면 제한 없음
- 설정 시 변경 알림 옵저버 등록
- 초과 입력은 즉시 잘라내기

### 카운터 UI
현재 글자 수/최대 글자 수 형태로 표기
- `UITextField`
  - `rightView`에 카운터 표시
  - 텍스트 폰트를 그대로 사용
  - 패딩 적용
- `UITextView`
  - 상위 뷰에 라벨을 추가하여 우측 하단에 고정
  - `.caption` 폰트 사용
  - 패딩 적용

### 상태 저장 변경점 (Obj-C → Swift)
이전에는 `objc_getAssociatedObject` / `objc_setAssociatedObject`를 사용해 `UITextField`/`UITextView`에 상태를 붙였습니다.  
현재는 **NSMapTable 기반 Swift 저장소**로 이동해, 텍스트 입력 인스턴스를 키로 상태를 관리합니다.

#### 이전 방식 (Obj-C 연관 객체)
```swift
private var textInputMaxLengthKey: UInt8 = 0

var maxLength: Int? {
    get { objc_getAssociatedObject(self, &textInputMaxLengthKey) as? Int }
    set {
        objc_setAssociatedObject(self, &textInputMaxLengthKey, newValue, .OBJC_ASSOCIATION_RETAIN_NONATOMIC)
    }
}
```

#### 현재 방식 (Swift)

```swift
final class TextInputState {
    var maxLength: Int?
    var observer: NSObjectProtocol?
    var textObservation: NSKeyValueObservation?
    var counterLabel: UILabel?
    var counterContainer: UIView?
}

protocol TextInputStateStoring: AnyObject {
    var textInputState: TextInputState { get }
}

extension UITextField: TextInputStateStoring {
    var textInputState: TextInputState {
        TextInputStateStore.state(for: self)
    }
}
```

---

## 2차 리팩토링: TextInput 컴포넌트화

1차 리팩토링의 obj-c -> swift 마이그레이션 과정에서 `NSMapTable`기반 전역 저장소가 생성되었습니다.
이는 스레드 안정성을 보장하지 못해 별도의 락을 필요로 했습니다.
락을 추가하는 방안도 있었지만 프로토콜로 추상화한 부분을 컴포넌트화 하면 자연스레 해결될 것이라 판단해 2차 리팩토링을 진행했습니다.

이번 리팩토링의 핵심은 **전역 상태 제거**와 **TextInput 컴포넌트화**입니다.  
`maxLength` 및 글자 수 카운터 기능을 전역 스토어 없이 `DamagoTextField`/`DamagoTextView` 내부 책임으로 옮겼습니다.

### 변경 요약
- 전역 상태 기반 maxLength 로직 → 컴포넌트 내부 상태로 이전
- 텍스트필드/텍스트뷰의 maxLength 처리 방식 통일
- 카운터 UI 위치를 컴포넌트 안에서 일관되게 관리
- `textPublisher`는 기존 유틸을 유지하여 ViewModel 의존성을 최소화

### 핵심 변경점

#### 1) 전역 스토어 제거
- `TextInputStateStore` 기반의 전역 상태 관리 제거
- `maxLength`, 카운터 UI, 변경 감지 모두 컴포넌트 내부로 이동

#### 2) 컴포넌트 도입
- `DamagoTextField`:
  - `UITextField` 상속
  - 내부에서 maxLength 제한 + 카운터 표시 처리
  - 텍스트 영역 인셋을 직접 계산해 카운터와 겹치지 않게 구성
- `DamagoTextView`:
  - `UITextView` 상속
  - Notification 기반으로 텍스트 변경 감지
  - superview 하단 우측에 카운터 표시

#### 3) 적용 범위 정리
- `EditProfileView`: 닉네임 입력
- `DamagoNamingPopupView`: 이름 입력
- `PokePopupView`: 커스텀 입력 및 편집 필드
- `DailyQuestionInputView`: 답변 입력

### 변경 후 동작 구조

#### DamagoTextField
```swift
final class DamagoTextField: UITextField {
    var maxLength: Int? { didSet { handleTextChange() } }

    private let counterLabel = UILabel()

    override func textRect(forBounds bounds: CGRect) -> CGRect {
        bounds.inset(by: contentInsets())
    }
}
```

#### DamagoTextView
```swift
final class DamagoTextView: UITextView {
    var maxLength: Int? { didSet { configureObserver(); handleTextChange() } }

    private func handleTextChange() {
        guard maxLength != nil else { return }
        enforceMaxLengthIfNeeded()
        updateCounterLabel()
        updateCounterAttachment()
    }
}
```

#### TextPublisher는 유지
```swift
extension UITextField: TextInputPublishing { ... }
extension UITextView: TextInputPublishing { ... }
```

### 리팩토링 결과
- **전역 상태 제거**로 구조 단순화
- **컴포넌트 책임 강화**로 유지보수성 향상
- 화면별 maxLength 적용이 더 명확해짐
- UI 레이아웃 충돌 가능성 감소 (카운터 위치 고정)