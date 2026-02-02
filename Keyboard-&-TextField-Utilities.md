# Keyboard & TextField Utilities

`UIKit` 환경에서 키보드 인터랙션(올라옴/내려감 감지, 뷰 이동, 터치로 내리기)과 `UITextField`의 `Combine` 통합을 돕는 Extension 모음입니다.

## 📋 개요 (Overview)
* **기반 프레임워크**: `UIKit`, `Combine`
* **주요 기능**:
  * **Smart Keyboard Dismissal**: 화면 터치 시 키보드를 내리되, 버튼이나 다른 입력 필드 터치는 방해하지 않음.
  * **Keyboard Avoidance**: 키보드가 올라올 때 특정 Constraint를 조정하여 입력 필드가 가려지지 않게 함.
  * **Combine Support**: `Publisher` 체인 내에서 키보드 내리기, `UITextField`의 텍스트 변경 감지 스트림 제공.

---

## 🚀 사용법 (Usage)

### 1. 화면 터치로 키보드 내리기 (Smart Dismiss)
`setupKeyboardDismissOnTap`을 사용하면 뷰를 탭했을 때 키보드가 내려갑니다.
**특장점**: 버튼(`UIButton`)이나 다른 텍스트 필드를 터치할 때는 제스처가 무시되어, "버튼을 눌렀는데 키보드만 내려가고 버튼 동작은 안 되는" 문제가 발생하지 않습니다.

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    
    // 1. 기본 사용 (단순히 키보드만 내림)
    view.setupKeyboardDismissOnTap()
    
    // 2. 추가 동작이 필요한 경우 (예: 배경 탭 시 특정 로직 실행)
    view.setupKeyboardDismissOnTap { point in
        print("키보드가 없는 상태에서 배경이 탭되었습니다: \(point)")
    }
}
```

### 2. 키보드 회피 (Keyboard Avoidance)
키보드가 올라올 때 화면 전체 혹은 특정 컨테이너를 위로 올려 입력창이 가려지는 것을 방지합니다. NSLayoutConstraint를 직접 조작합니다.

```swift
import UIKit

class SimpleViewController: UIViewController {
    
    // 1. 텍스트필드 생성
    let myTextField: UITextField = {
        let tf = UITextField()
        tf.borderStyle = .roundedRect
        tf.placeholder = "여기를 터치하세요"
        return tf
    }()
    
    // 2. 움직일 제약조건을 담을 변수 (핵심!)
    var centerYConstraint: NSLayoutConstraint?

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .white
        
        view.addSubview(myTextField)
        myTextField.translatesAutoresizingMaskIntoConstraints = false
        
        // 3. 제약조건 생성 및 변수에 할당
        // (바로 activate 하지 않고 변수에 먼저 담습니다)
        centerYConstraint = myTextField.centerYAnchor.constraint(equalTo: view.centerYAnchor)
        centerYConstraint?.isActive = true
        
        // 나머지 제약조건 (너비, X축 정렬)
        myTextField.centerXAnchor.constraint(equalTo: view.centerXAnchor).isActive = true
        myTextField.widthAnchor.constraint(equalToConstant: 200).isActive = true
        
        // 4. 키보드 함수 연결
        view.adjustViewForKeyboard(
            constraint: centerYConstraint!, // 아까 저장한 제약조건 전달
            textFieldsGetter: { [weak self] in
                // 현재 화면의 텍스트필드 리턴
                return [self?.myTextField].compactMap { $0 }
            }
        )
        
        // (선택) 화면 터치 시 키보드 내리기
        view.setupKeyboardDismissOnTap()
    }
}
```

### 3. Combine 활용 (Reactive Extensions)

#### 텍스트 변경 감지
Delegate 패턴 없이 textPublisher를 통해 입력값을 구독할 수 있습니다.

```swift
textField.textPublisher
    .sink { text in
        print("Current Input: \(text)")
    }
    .store(in: &cancellables)
```

#### 스트림 처리 중 키보드 내리기
API 요청 시작 등 특정 이벤트 발생 시 체인 내부에서 키보드를 내릴 수 있습니다.

```swift
loginButton.tapPublisher
    .dismissKeyboard(from: view) // 이 시점에 view.endEditing(true) 실행
    .flatMap { _ in authService.login() }
    .sink(...)
    .store(in: &cancellables)
```

---

## 📚 API 명세 (API Reference)

### UIView Extension

#### `func adjustViewForKeyboard(constraint: NSLayoutConstraint, textFieldsGetter: @escaping () -> [UITextField], padding: CGFloat = 20)`
키보드 등장 시 뷰가 가려지지 않도록 **오토레이아웃 제약조건(Constraint)을 조정**하여 뷰를 이동시킵니다.
* **constraint**: 키보드가 올라올 때 조정할 제약조건 (주로 `centerYAnchor`나 `bottomAnchor` 관련).
* **textFieldsGetter**: 현재 화면의 활성 가능한 텍스트 필드들을 배열로 반환하는 클로저. (First Responder가 이 배열 내에 있을 때만 이동 동작 수행).
* **padding**: (옵션) 추가적인 여백, 기본값 `20`.

#### `func setupKeyboardDismissOnTap(additionalAction: ((CGPoint) -> Void)? = nil)`
뷰(배경)를 탭했을 때 키보드를 내리는 제스처를 등록합니다.
* **Smart Filter**: `UIButton`, `UITextField`, `UITextView`를 터치했을 때는 제스처가 무시되어 원래의 터치 동작(클릭, 입력 포커스 등)이 유지됩니다.
* **additionalAction**: 키보드가 내려가 있는 상태에서 배경을 탭했을 때 실행될 선택적 클로저 (탭 위치 `CGPoint` 전달).

---

### UITextField Extension

#### `var textPublisher: AnyPublisher<String, Never>`
* `.editingChanged` 이벤트를 감지하여 현재 입력된 텍스트를 방출하는 Combine Publisher입니다.
* Delegate 구현 없이 반응형으로 입력을 처리할 때 사용합니다.

#### `var maxLength: Int?`
* 텍스트 필드의 최대 입력 길이를 저장하기 위한 속성입니다 (Associated Object 사용).
* *참고: 이 속성은 값 저장 용도이며, 실제 글자 수 제한 로직은 Delegate 등에서 별도로 이 값을 참조하여 처리해야 합니다.*

---

### Publisher Extension (Combine)

#### `func dismissKeyboard(from view: UIView) -> AnyPublisher<Output, Failure>`
* 스트림에서 값이 방출될 때 `view.endEditing(true)`를 호출하여 키보드를 내립니다.
* 네트워크 요청 직전이나 특정 버튼 탭 스트림 처리 시 유용합니다.