## 관련 PR
- [UX 가이드 툴팁 #233](https://github.com/boostcampwm2025/ios02-damago/pull/233)

## 1. TipKit 도입 배경

기존에는 커스텀 뷰나 직접 구현한 팝업 방식을 고려했으나, 다음과 같은 이유로 TipKit을 선택했습니다.

- **안정성 및 관리 효율**: `Tip` 프로토콜을 준수함으로써, 팁의 노출 빈도(`MaxDisplayCount`)나 조건(`Rule`)을 시스템 레벨에서 안정적으로 관리할 수 있습니다.
- **시스템 일관성**: iOS 시스템 표준 디자인을 따름으로써 앱 전체의 UI 일관성을 유지하고, 커스텀 디자인 유지보수에 드는 비용을 절감했습니다.

## 2. 주요 구현 내용

### ReusableTip 구조체
모든 팁 데이터를 공통으로 관리하기 위해 `ReusableTip` 구조체를 정의했습니다.
- `id`, `title`, `message`를 통해 팁의 콘텐츠를 정의합니다.
- `monitor` 메서드를 통해 뷰 컨트롤러의 생명주기와 연동하여 팁을 관찰하고 표시합니다.

### 설정 화면 내 동적 위치 추적
설정 화면과 같이 리스트 형태의 UI에서 특정 셀(예: 다이내믹 아일랜드 설정)을 가리켜야 할 때, `DiffableDataSource`의 스냅샷 데이터를 활용했습니다.
- 특정 아이템의 `IndexPath`를 실시간으로 찾아 정확한 셀 위치에 팁을 띄우도록 구현했습니다.

### 메모리 및 태스크 관리
- `monitor` 함수 내부에서 `TipSession`을 생성하여 팁을 표시합니다.
- `defer { session?.cleanup() }` 및 `Task.isCancelled` 체크를 통해 화면 이탈 시 불필요한 리소스와 제스처 인식기를 확실하게 정리하여 메모리 누수를 방지했습니다.

## 3. 코드리뷰 UX 개선: "가려짐" 문제 해결 (Peek Mode)

### 문제 상황
팁이 "위 성장 게이지를 확인하세요"라는 메시지와 함께 표시될 때, 정작 그 **성장 게이지를 팁이 가려버리는 문제**가 발생했습니다.
시스템 뷰(`TipUIPopoverViewController`)를 사용하므로 위치를 픽셀 단위로 세밀하게 조정하기에는 복잡도가 높았습니다.

### 해결책: 롱 프레스(Long Press) 투명화
사용자가 팁 바깥 영역을 꾹 누르고 있는 동안 팁을 일시적으로 숨겨주는 인터랙션을 추가했습니다.

1.  **제스처 추가**: `TipSession`에서 팁이 표시될 때, 부모 뷰에 `UILongPressGestureRecognizer`를 추가합니다.
2.  **투명도 조절**:
    - **Press Began**: 팁 컨테이너 뷰의 `alpha`를 0으로 변경하여 내용을 보여줍니다.
    - **Press Ended/Cancelled**: `alpha`를 다시 1로 복구하여 팁을 다시 보여줍니다.
3.  **결과**: 커스텀 팝업을 새로 만드는 비용 없이, 직관적인 제스처만으로 사용자가 가려진 UI를 확인할 수 있도록 개선했습니다.

## 4. 코드 스니펫 (ReusableTip.swift)

```swift
// TipSession 내부의 롱 프레스 제스처 처리 로직
@objc
private func handleLongPress(_ sender: UILongPressGestureRecognizer) {
    guard let presentedVC = viewController?.presentedViewController,
          presentedVC is TipUIPopoverViewController,
          let containerView = presentedVC.presentationController?.containerView else { return }
    
    switch sender.state {
    case .began:
        // 꾹 누르면 팁을 숨김 (내용 확인)
        UIView.animate(withDuration: 0.2) { containerView.alpha = 0 }
    case .ended, .cancelled, .failed:
        // 손을 떼면 팁 복구
        UIView.animate(withDuration: 0.2) { containerView.alpha = 1 }
    default:
        break
    }
}
```
