# 브랜치별 역할

<img width="600" alt="image" src="https://github.com/user-attachments/assets/0b6c7731-8f64-4d1e-a0a7-2de012098360" />

브랜치 | 역할 | 분기 base | 작업 | 머지
-- | -- | -- | -- | --
main | 사용자에게 배포된 운영 중인 최안정 코드 관리 | 최초 생성 | 직접 수정 금지, 배포 완료 시 Tag(v1.0.0 등) 생성 | From: release, hotfix
develop | 다음 배포를 위한 기능 통합 베이스 | main | 기능 통합, 개발 환경 전체 빌드/테스트 | From: feature (Squash & Merge), release, hotfix / To: release
feature/* | 개별 기능 개발 및 UI 작업 | develop | 이슈 단위 구현 | To: develop (Squash & Merge)
release/* | 배포 준비, 최종 QA 및 수정 | develop | 버전 수정, 메타데이터 업데이트, 배포 전 버그 수정 | 완료 후 main + develop 양쪽에 Merge Commit
hotfix/* | 운영(main) 긴급 버그 즉시 수정 | main | 사고 대응 및 버그 수정 | 완료 후 main + develop 양쪽에 Merge Commit

# 머지 방법

**⚠️ `feature -> develop`의 경우 `Squash and Merge`**

**⚠️ 그 외의 경우에는 모두 `Create a Merge Commit`**

브랜치 방향 | 머지 전략 (GitHub) | 설명
-- | -- | --
feature → develop | Squash and Merge | 커밋 히스토리 단순화 및 가독성 확보
release → main & develop | Create a Merge Commit | 조상(Ancestor)을 유지하여 충돌 방지
hotfix → main & develop | Create a Merge Commit | 조상(Ancestor)을 유지하여 충돌 방지
develop → release | Create a Merge Commit | 히스토리 추적성 확보
