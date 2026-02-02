백엔드 응답 속도를 개선하기 위해 Google Cloud Functions의 리전을 미국 중부(`us-central1`)에서 서울(`asia-northeast3`)로 이전했습니다.

---

## 1. 문제 상황: "왜 이렇게 느려요?"

개발 초기에는 Firebase Cloud Functions의 기본 설정인 `us-central1`(아이오와)을 그대로 사용하고 있었습니다. 기능 구현에는 문제가 없었지만, 다음과 같은 성능 이슈가 발생했습니다.

*   **높은 레이턴시:** 한국에 있는 사용자가 미국 서버까지 요청을 보내고 응답을 받다 보니, 단순한 데이터 조회에도 약 1000ms ~ 2000ms 이상의 지연이 발생했습니다.
*   **사용자 경험 저하:** 펫에게 먹이를 주거나 찌르기(Poke)를 할 때, 즉각적인 반응이 오지 않아 앱이 멈춘 듯한 느낌을 주었습니다.

다마고는 실시간 상호작용이 중요한 앱이기에, 리전을 한국과 물리적으로 가장 가까운 **서울(`asia-northeast3`)**로 이전하기로 결정했습니다.

---

## 2. 마이그레이션 적용 (Backend)

Backend(Python)에서는 `firebase-functions` SDK의 설정을 변경해야 했습니다. 함수마다 개별적으로 리전을 설정할 수도 있지만, 프로젝트 전체의 일관성을 위해 전역 설정을 적용했습니다.

### Before
별도의 리전 설정이 없어 기본값인 `us-central1`에 배포되었습니다.

### After (`functions/main.py`)
`set_global_options`를 사용하여 모든 2세대(2nd Gen) 함수의 배포 리전을 `asia-northeast3`로 고정했습니다.

```python
from firebase_functions import https_fn
from firebase_functions.options import set_global_options
from firebase_admin import initialize_app

# ... imports ...

# 전역 옵션 설정: 모든 함수를 서울 리전에 배포
set_global_options(max_instances=10, region="asia-northeast3")
initialize_app()

@https_fn.on_request()
def generate_code(req: https_fn.Request) -> https_fn.Response:
    return auth_service.generate_code(req)

# ... 이하 생략 ...
```

이후 `firebase deploy`를 실행하면, 콘솔 상에서 함수의 리전이 변경된 것을 확인할 수 있습니다.

---

## 3. 클라이언트 연결 수정 (Frontend)

리전 마이그레이션에 맞춰, 클라이언트(iOS)가 요청을 보내는 **Base URL** 또한 변경했습니다.

우리는 `DamagoNetwork` 모듈 내에서 `BaseURL`을 관리하고 있으므로, 해당 파일을 수정했습니다.

### Before (`BaseURL.swift`)
```swift
// 기존: us-central1 서브도메인 사용
return "https://us-central1-damago-dev-26.cloudfunctions.net"
```

### After (`BaseURL.swift`)
도메인 주소의 리전 접두사를 `asia-northeast3`로 변경했습니다. 로컬 에뮬레이터 주소 또한 해당 리전 경로를 포함하도록 수정이 필요합니다.

```swift
// DamagoNetwork/Sources/DamagoNetwork/Network/BaseURL.swift

public enum BaseURL {
    public static var string: String {
        #if DEBUG
        // Local Emulator
        if let localIP = ProcessInfo.processInfo.environment["USE_LOCAL_EMULATOR"] {
            // 에뮬레이터 경로에도 리전이 포함됨에 주의!
            return "http://\(localIP):5001/damago-dev-26/asia-northeast3"
        }

        // DEV (서울 리전)
        return "https://asia-northeast3-damago-dev-26.cloudfunctions.net"
        #else
        // PROD (서울 리전)
        return "https://asia-northeast3-damago-a43da.cloudfunctions.net"
        #endif
    }
}
```

---

## 4. 결과 및 배운 점

### 🚀 성과
*   **속도 향상:** 평균 응답 속도가 획기적으로 단축되었습니다. (체감상 1~2초 -> 0.5초 이내)
*   **UX 개선:** 펫 상호작용 시 딜레이가 사라져 훨씬 쾌적한 앱 사용 경험을 제공하게 되었습니다.

이번 마이그레이션을 통해 물리적 거리가 사용자 경험에 미치는 영향을 다시 한번 체감할 수 있었습니다.