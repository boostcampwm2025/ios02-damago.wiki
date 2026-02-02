# SpriteAnimationView

`SpriteAnimationView`는 **UIKit** 환경에서 **SpriteKit**을 활용하여 고성능 스프라이트 시트 애니메이션을 손쉽게 구현할 수 있는 커스텀 `UIView`입니다.

## 📋 개요 (Overview)
* **기반 프레임워크**: `UIKit`, `SpriteKit`
* **주요 기능**:
  * **1-Row 스프라이트 시트 자동 감지**: 별도의 설정 없이 이미지 이름만으로 프레임 수 자동 계산 (정사각형 프레임 기준).
  * **Auto Layout 지원**: 일반 `UIView`처럼 오토레이아웃으로 크기와 위치를 잡으면 자동으로 렌더링 됩니다.
  * **자동 복귀(Fallback) 시스템**: 공격, 피격 등 일회성 애니메이션(`repeatCount` 지정)이 끝나면 **자동으로 기본(Idle) 애니메이션으로 돌아옵니다.**

---

## 🖼 에셋 규격 (Asset Requirements)

이 뷰는 **가로 1열(Horizontal Strip)** 형태의 스프라이트 시트에 최적화되어 있습니다.
자동 감지(`init`) 기능을 사용하려면 **각 프레임이 정사각형**이어야 합니다.

> **계산 공식**: `이미지 전체 너비` / `이미지 높이` = `프레임 개수`


## 🚀 사용법 (Usage)
### 1. 기본 초기화 (Initialization)
기본 상태(Idle)로 사용할 스프라이트 시트의 이름을 지정하여 초기화합니다. 뷰의 레이아웃이 잡히는 순간 애니메이션이 자동으로 시작됩니다.

```swift
import UIKit

class CharacterViewController: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Assets.xcassets에 'idle_sheet' 이미지가 있어야 합니다.
        let charView = SpriteAnimationView(spriteSheetName: "idle_sheet")
        
        // 애니메이션 속도 설정 (기본값: 0.2초)
        charView.frameDuration = 0.15
        
        view.addSubview(charView)
        
        // 오토레이아웃 설정 (SnapKit 예시)
        charView.snp.makeConstraints { make in
            make.center.equalToSuperview()
            make.width.height.equalTo(120) // 뷰 크기에 맞춰 이미지가 스케일링됨
        }
    }
}
```

### 2. 일회성 액션 실행 (Action Animation)
캐릭터가 공격하거나 점프하는 등 일시적인 동작을 수행한 후, 다시 기본 상태로 돌아와야 할 때 사용합니다.

```swift
// 사용 예: 공격 버튼 탭 시
@objc func attackButtonTapped() {
    // 1. "attack_sheet"를 1회 재생합니다.
    // 2. 재생이 끝나면 자동으로 초기화 시 설정한 "idle_sheet" 무한 반복 상태로 복귀합니다.
    charView.animate(spriteSheetName: "attack_sheet", repeatCount: 1)
}
```

### 3. 상태 영구 변경 (State Change)
걷기, 뛰기 등 기본 상태 자체를 변경하여 계속 반복해야 할 때 사용합니다.

```swift
// "walk_sheet"로 시트를 변경하고 무한 반복합니다.
charView.animate(spriteSheetName: "walk_sheet")
```

### 4. 수동 컬럼 지정 (Manual Columns)
프레임이 정사각형이 아니거나 자동 감지가 부정확할 경우, 프레임 수(Columns)를 직접 지정하여 재생할 수 있습니다.

```swift
// 전체 이미지를 8등분하여 재생
charView.animate(spriteSheetName: "special_effect", columns: 8, repeatCount: 1)
```

### 5. 애니메이션 중지 (Stop)
화면에서 사라지거나 리소스를 정리해야 할 때 사용합니다

```swift
charView.stopAnimation()
```

---

## 📚 API 명세 (API Reference)

### Methods

#### `init(frame: CGRect, spriteSheetName: String)`
* 뷰를 초기화하고 기본(Default) 스프라이트 시트를 설정합니다.
* **spriteSheetName**: 에셋 카탈로그에 등록된 이미지 이름.

#### `animate(repeatCount: Int? = nil)`
* 초기화 시 설정된 **기본 시트**를 재생합니다.
* **repeatCount**: 반복 횟수 (`nil`일 경우 무한 반복).

#### `animate(spriteSheetName: String, repeatCount: Int? = nil)`
* **새로운 시트**로 애니메이션을 재생합니다.
* **Auto-fallback 기능**: `repeatCount`가 설정되어 있고(예: 1회), 현재 시트와 다른 시트를 재생할 경우, 애니메이션이 끝나면 **자동으로 기본 시트 애니메이션으로 복귀**합니다.

#### `animate(spriteSheetName: String, columns: Int, repeatCount: Int? = nil)`
* 프레임 개수(`columns`)를 명시적으로 지정하여 애니메이션을 재생합니다.

#### `stopAnimation()`
* `SKScene`을 제거하고 애니메이션을 즉시 중단합니다.