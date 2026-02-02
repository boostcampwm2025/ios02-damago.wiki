# 로컬 캐싱 및 SwiftData 도입 배경과 전략

서버 비용 절감, 오프라인 사용성 개선, 그리고 추후 도입될 '지난 질문 보기(히스토리)' 기능을 대비하기 위해 로컬 데이터베이스(DB)를 도입했습니다. 본 문서에서는 SwiftData를 선택한 이유와 구체적인 구현 전략을 설명합니다.

## 관련 PR
- [Fallback 캐싱 #165](https://github.com/boostcampwm2025/ios02-damago/pull/165) 
- [캐싱 전략 수정 #217](https://github.com/boostcampwm2025/ios02-damago/pull/217)

## 1. 왜 SwiftData인가?

프로젝트의 타겟 버전이 iOS 17 이상이므로, 최신 기술 스택인 SwiftData를 적극적으로 도입했습니다.

- **생산성 (Productivity)**: 기존 Core Data의 `.xcdatamodeld` 파일 관리나 복잡한 설정 과정 없이, 순수 Swift 코드(`@Model`)만으로 모델을 정의할 수 있어 유지보수와 협업 효율이 높습니다.
- **안정성 (Stability)**: 내부적으로는 검증된 Core Data 프레임워크를 기반으로 동작하므로, 대용량 데이터 처리와 메모리 관리에 있어 이미 최적화된 성능을 보장합니다.

## 2. 주요 구현 내용

### 모델링 및 저장소
- **`DailyQuestionEntity`**: 질문 ID, 질문 내용, 내 답변, 상대방 답변 등을 저장하는 로컬 모델입니다.
- **`SwiftDataStorage`**: 위젯 등 앱 익스텐션(Extension)과 데이터를 공유할 수 있도록 **App Group 컨테이너**를 기반으로 저장소를 설정했습니다.
- **`DailyQuestionLocalDataSource`**: Repository 계층에서 로컬 데이터에 쉽게 접근하여 CRUD(생성, 읽기, 수정, 삭제)를 수행할 수 있도록 추상화했습니다.

## 3. 오프라인 Fallback 전략

네트워크 불안정 상황을 고려하여 다음과 같은 Fallback 전략을 수립했습니다.

1. **API 호출 우선**: `DailyQuestionRepository`에서 최신 질문을 가져오기 위해 먼저 API(`fetchDailyQuestion`)를 호출합니다.
2. **실패 시 로컬 조회**: API 호출이 실패할 경우, 즉시 로컬 DB(`fetchLatestQuestion`)를 조회하여 가장 최근에 저장된 데이터를 반환합니다.
3. **사용자 경험 보존**: 이를 통해 서버 장애나 오프라인 상태에서도 사용자는 마지막으로 확인한 질문과 답변을 확인할 수 있습니다. 또한 `isUser1`과 같은 식별 정보도 로컬에 함께 저장하여, 오프라인에서도 내 답변과 상대 답변을 정확히 구분하여 표시합니다.

## 4. 실시간 데이터 동기화와 캐싱의 조화

서버 데이터와 로컬 데이터 간의 정합성을 유지하기 위해 다음과 같은 흐름을 따릅니다.

- **Read (조회)**: API 호출 성공 시, 가져온 최신 데이터를 로컬 DB에 저장(캐싱)합니다.
- **Observe (관찰)**: Firestore의 `SnapshotListener`를 통해 실시간 답변 변경이 감지되면, 변경 사항을 즉시 로컬 DB에도 업데이트합니다.

이러한 구조를 통해 앱은 항상 최신 상태를 유지하려고 노력하며, 동시에 네트워크 비용을 절감하고 오프라인 대응력을 확보했습니다.

---

## 5. Local First 전략 도입 (SSOT 강화)

기존에는 네트워크 요청 실패 시에만 로컬 데이터를 보여주는 **Fallback 방식**이었으나, 이는 매번 로딩이 발생하고 로컬 데이터의 활용도가 낮다는 단점이 있었습니다.
이를 개선하기 위해 로컬 DB(SwiftData)를 우선 조회하여 즉시 화면을 그리고, 백그라운드에서 네트워크 요청을 통해 데이터를 최신화하는 **Local First 전략**으로 변경했습니다.

### AsyncStream 도입
`DailyQuestionRepository`와 `UseCase`의 반환 타입을 `async/await`에서 `AnyPublisher` 스트림으로 변경했습니다.
- **도입 배경**: 초기에는 Combine의 `Future`와 `merge`를 사용했으나, '로컬 조회 -> 네트워크 요청'이라는 순차적인 다발 요청 로직을 표현하기에 코드가 복잡했습니다.
- **해결**: Swift Concurrency의 `AsyncStream`을 도입하여, `if`문과 `await`만으로 실행 순서가 명확히 보이는 직관적인 코드로 개선했습니다. 전체적인 기술 통일성보다는 해당 로직에 가장 적합한 도구를 선택적으로 적용했습니다.

### 낙관적 업데이트 및 롤백 (Optimistic Update & Rollback)
답변 제출 시 서버 응답을 기다리지 않고 로컬 DB를 먼저 갱신합니다.
- **장점**: 사용자는 전송 즉시 결과 화면으로 전환되는 듯한 빠른 피드백을 받습니다. Local First의 UX 및 SSOT 일관성을 유지합니다.
- **안정성**: 네트워크 전송 실패 시, 저장해둔 `previousEntity` 정보를 사용하여 로컬 데이터를 이전 상태로 자동 롤백함으로써 데이터 무결성을 보장합니다.
