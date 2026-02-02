앱 내 미니게임 '카드 뒤집기(Card Flip)' 기능을 구현하던 중, 기본 애니메이션 API의 한계를 느끼고 Core Animation 레벨로 내려가 **3D 회전 애니메이션** 을 구현한 경험을 공유하고자 합니다. 어떤 시도를 했고, 어떤 문제에 부딛혀 어떻게 해결했는지 소개합니다.

https://private-user-images.githubusercontent.com/55729213/540993191-76c5d24e-dc6b-4dc8-af6f-5c9e86d6ca0b.mov?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzAwMDk3NDksIm5iZiI6MTc3MDAwOTQ0OSwicGF0aCI6Ii81NTcyOTIxMy81NDA5OTMxOTEtNzZjNWQyNGUtZGM2Yi00ZGM4LWFmNmYtNWM5ZTg2ZDZjYTBiLm1vdj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAyMDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMjAyVDA1MTcyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTM5NGVlZmY5ZmQ3NTIzODA5NDA0NzcyOGUxNDA0NDU4ZTExN2RhMzZiZDFmM2ZjODNjYWRjZjI5NmRiZGFmYTImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.7YNrl01TwoZmEJCnNns6YhyMZr-ynPUkjuqbATjF3W8

---

## 1. 문제 상황: "카드가 왜 시꺼매지죠?"

처음에는 가장 직관적으로 떠올릴 수 있는 `UIView.transition`을 사용했습니다.

```swift
// ❌ 기존 시도: UIView.transition
UIView.transition(
    with: containerView,
    duration: 0.3,
    options: .transitionFlipFromLeft, // or .transitionFlipFromRight
    animations: {
        self.frontView.isHidden = !self.isFlipped
        self.backView.isHidden = self.isFlipped
    },
    completion: nil
)
```

이 방식은 코드가 짧다는 장점이 있지만, **치명적인 단점** 이 있었습니다.
애니메이션 중간에 시스템이 자동으로 그림자(Shadow/Dimming) 효과를 강하게 넣어버려서, 카드가 회전할 때마다 순간적으로 부자연스럽게 어둡게 변하는 현상이 발생했습니다. 이 그림자 효과를 제거할 수 있는 속성이나 메소드도 제공되지 않았습니다.

결국 **"그림자 없이 깔끔하게 돌아가는 3D 회전"** 을 위해 `CATransform3D`를 직접 다루기로 결정했습니다.

---

## 2. 해결 방법: Core Animation과 CATransform3D

`CALayer`의 `transform` 속성을 조작하면 3차원 공간에서의 회전을 구현할 수 있습니다. 하지만 단순히 Y축으로 회전만 시키면, 우리가 기대하는 '입체감'은 전혀 느껴지지 않습니다. 단순히 가로 폭(Width)만 줄어들다가 다시 늘어나는 것처럼 보일 뿐이죠.

이를 진짜 3D처럼 보이게 만드는 키워드가 바로 **`m34`** 입니다.

### 2.1 3D 변환의 수학적 원리 (The Math behind `m34`)

컴퓨터 그래픽스에서 3D 변환은 4x4 행렬(Matrix)로 표현됩니다. `CATransform3D` 구조체는 아래와 같은 동차 좌표계(Homogeneous Coordinates) 행렬에 대응됩니다.

$$ 
\begin{bmatrix}
m11 & m12 & m13 & m14 \\
m21 & m22 & m23 & m24 \\
m31 & m32 & m33 & m34 \\
m41 & m42 & m43 & m44
\end{bmatrix}
$$ 

여기서 **`m34`** (3행 4열) 값은 **투영(Projection)**, 즉 **원근감(Perspective)**을 결정하는 결정적인 요소입니다.

#### 1) Orthographic Projection (직교 투영, `m34 = 0`)
기본값입니다. 멀리 있는 물체나 가까이 있는 물체나 크기가 똑같이 보입니다.
카드를 Y축으로 회전시키면, Z축(깊이) 변화가 화면상의 X, Y 좌표에 아무런 영향을 주지 않습니다. 그 결과, 카드가 회전하는 게 아니라 **가로로 찌그러지는(Squash) 것처럼** 보이게 됩니다.

#### 2) Perspective Projection (원근 투영, `m34 = -1.0 / d`)
우리의 눈(카메라)이 세상을 보는 방식입니다. 가까운 것은 크게, 먼 것은 작게 보입니다.
여기서 `d`는 **관찰자(눈)와 화면(Projection Plane) 사이의 거리(z distance)**를 의미합니다.

*   `m34`에 값이 설정되면, 변환된 좌표 `(x, y, z, 1)`에 대해 최종 화면 좌표 `x'`, `y'`는 다음과 같이 계산됩니다. 

```math
s = 1 + (z \times m34)
```

```math
x' = \frac{x}{s}, \quad y' = \frac{y}{s}
```

*   **물체가 화면 앞으로 튀어나오면 (z > 0)**: `s`가 1보다 작아짐 -> `x'`, `y'`가 커짐 -> **확대되어 보임**
*   **물체가 화면 뒤로 멀어지면 (z < 0)**: `s`가 1보다 커짐 -> `x'`, `y'`가 작아짐 -> **축소되어 보임**

이 원리로 인해 회전하는 카드의 한쪽 끝은 커지고(가깝고), 반대쪽 끝은 작아져서(멀어서) 입체적인 회전 효과가 만들어집니다.

> **💡 Tip:** `d` 값은 보통 500 ~ 1000 포인트를 사용합니다.
> *   `d = 200`: 눈을 아주 가까이 대고 보는 느낌. 왜곡(Fish-eye 효과)이 매우 심함.
> *   `d = 500`: 적당한 입체감. (이번 구현에서 `300`을 사용하여 다이내믹함을 강조)
> *   `d = 2000`: 멀리서 망원 렌즈로 보는 느낌. 원근감이 거의 없어짐.

### 2.2 구현 전략: 2단계 애니메이션 (Two-Step Rotation)

한 번에 180도를 휙 돌리면 중간에 이미지를 언제 교체해야 할지 타이밍을 잡기 어렵고, 뒷면이 보일 때 이미지가 좌우 반전되어 보이는 문제도 해결해야 합니다. 가장 깔끔한 방법은 **90도씩 끊어서** 처리하는 것입니다.

#### **Step 1: 0° ➡️ 90° (The Vanishing Act)**
*   **동작:** 카드를 Y축으로 90도 회전시킵니다.
*   **시각적 효과:** 카드의 너비가 점점 줄어들다가, 정확히 90도가 되는 순간 두께가 0이 되어 우리 눈에서 사라집니다. (마치 종이의 단면만 보이는 상태)
*   **Timing:** `EaseIn` 커브를 사용하여 처음엔 천천히 시작하다가 90도에 가까워질수록 빠르게 돕니다.

#### **Step 2: The Swap (View Toggle)**
*   **동작:** 90도가 되어 카드가 안 보이는 **바로 그 순간**, `frontImageView`를 숨기고 `backView`를 보이게 합니다.
*   **핵심:** 사용자는 카드의 옆면(두께)을 보고 있으므로, 우리가 뷰를 바꿔치기했다는 사실을 전혀 눈치채지 못합니다.

#### **Step 3: -90° ➡️ 0° (The Reappearance)**
*   **동작:** 이제 카드의 회전 각도를 **-90도(반대쪽)**로 순간 이동시킨 후, 다시 0도로 돌아옵니다.
*   **시각적 효과:** 반대쪽에서 카드가 나타나며 정면을 향해 안착합니다.
*   **Timing:** `EaseOut` 커브를 사용하여 빠르게 나타났다가 부드럽게 멈춥니다.
*   **왜 -90도에서 시작하나요?** 90도까지 돌리고 계속 180도까지 돌리는 게 아니라, **반대편(-90도)에서 0도로 돌아오는 것**이 구현상 더 직관적입니다. "뒷면을 보여준다"는 것은 "뒷면이 -90도에서 0도로 회전해 오는 것"과 같기 때문입니다.

---

## 3. 코드 상세 분석

실제 `FlipCardView.swift`에 적용된 코드입니다.

### 3.1 뷰 설정
앞면(`frontImageView`)과 뒷면(`backView`)을 겹쳐두고, 상태에 따라 `isHidden`을 토글합니다.

```swift
// FlipCardView.swift

private let containerView: UIView = { ... }
private let frontImageView: UIImageView = { ... }
private let backView: UIView = { ... }

// 초기 레이아웃 설정: 두 뷰를 완전히 겹쳐놓습니다.
private func setupLayout() {
    addSubview(containerView)
    containerView.addSubview(backView)
    containerView.addSubview(frontImageView)
    // AutoLayout Constraints 생략 (Edges를 모두 일치시킴)
}
```

### 3.2 핵심 애니메이션 로직

```swift
private func updateState(animated: Bool) {
    // 애니메이션이 필요 없으면 즉시 변경
    guard animated else {
        frontImageView.isHidden = !isFlipped
        backView.isHidden = isFlipped
        return
    }

    isAnimating = true
    
    // 1. Identity 행렬에서 시작
    var transform = CATransform3DIdentity
    
    // 2. 원근감(Perspective) 적용 🔥
    // -1.0 / 300.0 은 꽤 가까운 거리에서의 투영으로, 다이내믹한 뒤집기 효과를 줍니다.
    transform.m34 = -1.0 / 300 
    
    containerView.layer.transform = transform
    let duration = 0.4

    // 3. 첫 번째 애니메이션: 0도 -> 90도 (절반 회전)
    UIView.animate(
        withDuration: duration / 2,
        delay: 0,
        options: .curveEaseIn, // 가속도 붙으며 회전
        animations: { [weak self] in
            guard let self else { return }
            var rotateTransform = transform
            // Y축을 기준으로 90도 회전
            rotateTransform = CATransform3DRotate(rotateTransform, .pi / 2, 0, 1, 0)
            containerView.layer.transform = rotateTransform
        },
        completion: { [weak self] _ in
            guard let self else { return }

            // 4. 90도 시점(직각)에서 뷰 교체 🔄
            // 사용자의 눈에는 종이 한 장 두께만 보이므로 교체된 것을 눈치채지 못합니다.
            frontImageView.isHidden = !isFlipped
            backView.isHidden = isFlipped

            // 5. 두 번째 애니메이션 준비: -90도에서 시작
            // 💡 중요: 계속 돌리는 게 아니라, 반대편(-90도)으로 점프시킨 뒤 0도로 복귀시킵니다.
            var rotateTransform = transform
            rotateTransform = CATransform3DRotate(rotateTransform, -.pi / 2, 0, 1, 0)
            containerView.layer.transform = rotateTransform

            // 6. 두 번째 애니메이션: -90도 -> 0도 (나머지 회전)
            UIView.animate(
                withDuration: duration / 2,
                delay: 0,
                options: .curveEaseOut, // 감속하며 안착
                animations: { 
                    // 다시 원래 상태(0도)로 복귀
                    self.containerView.layer.transform = transform 
                },
                completion: { _ in
                    self.isAnimating = false
                    self.flippedSubject.send(self.isFlipped)
                }
            )
        }
    )
}
```

---

## 4. 다이어그램으로 보는 회전 프로세스

```mermaid
sequenceDiagram
    participant User
    participant View as ContainerView
    participant Content as Image/BackView
    
    User->>View: Tap (Flip)
    
    Note over View: Phase 1: 0° -> 90°
    View->>View: Apply m34 (Perspective)
    View->>View: Rotate Y +90° (EaseIn)
    
    Note over View, Content: View is perpendicular (Invisible)
    Content->>Content: Toggle isHidden (Swap Front/Back)
    View->>View: Set Rotation to -90° (Instant Jump)
    
    Note over View: Phase 2: -90° -> 0°
    View->>View: Rotate Y to 0° (EaseOut)
    
    Note over View: Animation Complete
```

---

## 5. 결론: 무엇이 좋아졌나요?

1.  **No More Dimming:** `UIView.transition`의 강제 그림자 효과가 사라져, 디자인 시안과 동일한 **깔끔하고 플랫한 회전**이 가능해졌습니다.
2.  **커스텀 제어 가능:** `m34` 값을 조절하여 원근감의 강도(더 튀어나오게 할지, 점잖게 돌지)를 미세 조정할 수 있었습니다. (현재 값 `-1.0 / 300` 사용)
3.  **학습 경험:** Core Animation의 행렬 연산과 3D 좌표계에 대해 깊이 이해하는 계기가 되었습니다.

iOS에서 3D 효과를 구현할 때 `CATransform3D`는 다소 복잡해 보이지만, **원근감(m34)** 하나만 이해하면 훨씬 더 풍부한 인터랙션을 만들어낼 수 있습니다.

```