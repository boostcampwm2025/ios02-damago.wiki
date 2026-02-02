### 동작 방식 결정

| 방식 | 구조/원리 | 성능·메모리 특징 | 장점 | 단점 |
| --- | --- | --- | --- | --- |
| UIImageView + animationImages | GIF를 프레임 배열로 만들어 `animationImages`에 모두 올린 뒤 `animationDuration`과 `startAnimating()`으로 재생 | 프레임 수·해상도에 비례해 메모리 사용량이 크게 늘어나고, 큰/긴 애니메이션에서 메모리 워닝·크래시 위험이 큼 | 구현이 가장 단순, 외부 라이브러리 불필요 | 메모리 비효율, 여러 GIF·고해상도에서 위험, 세밀한 컨트롤 한계 |
| Gifu (GIF 엔진) | `Animator` + `FrameStore` 구조로 일부 프레임만 버퍼에 유지하고 `CADisplayLink`로 그려줌 | 전체 프레임을 올리지 않아 large GIF나 여러 개 동시 재생에서도 메모리 사용량이 상대적으로 낮고 안정적 | 성능·메모리 균형 좋고, pause/resume 등 컨트롤 제공, 여러 GIF 동시 재생에 유리 | 외부 라이브러리 의존성, API 학습 필요 |
| WKWebView로 GIF 표시 | HTML `<img src="...gif">`를 WKWebView에 로드해 WebKit이 GIF 렌더링 | 웹 엔진 전체가 돌아서 레이아웃·렌더링 비용이 크고, 많은 이미지/복잡한 DOM에서는 네이티브보다 비효율적일 수 있음 | 이미 웹 콘텐츠를 쓰는 화면에서는 구현 간단, HTML/CSS로 레이아웃 가능 | 순수 네이티브 화면 기준으로는 오버킬, 이미지 제어·최적화에 한계, WebView 특유의 오버헤드 |

이외에도 영상을 반복 재생하는 형식도 고려했으나 최종적으로 성능이 가장 안정적인 `Gifu`를 이용하는 것으로 결정  
UIKit에 적합한 프레임워크이기 때문에 현재 프로젝트 구조에도 적합하다고 판단


### 동작 방식 변경
`Gifu`는 외부 라이브러리였기 때문에 `UIImageView + animationImages`로 변경을 고민
하지만 디자인 에셋을 스프라이트 시트 형태로 변경함에 따라 `SpriteKit`을 활용하기로 결정

자세한 사용법은 [SpriteKit을 이용한 애니메이션](https://github.com/boostcampwm2025/ios02-damago/wiki/SpriteKit%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%95%A0%EB%8B%88%EB%A9%94%EC%9D%B4%EC%85%98)에서 확인 가능