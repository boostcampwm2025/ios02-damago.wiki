# 커밋 컨벤션
- 안 헷갈리면 된다.
- 대문자? 소문자? >> 상관없다.
- 결정: `[#이슈번호] 라벨명: 커밋 메시지`
- 라벨 종류
```
[
  { "name": "😩 chore", "color": "E3DEDE", "description": "빌드 업무 수정, 패키지 매니저 수정 등 프로덕션 코드 외 기타 수정 (.gitignore, build.gradle 등)" },
  { "name": "✨ feat", "color": "A2EEEF", "description": "새로운 기능 추가" },
  { "name": "🐞 fix", "color": "D73A4A", "description": "버그 수정" },
  { "name": "📃 docs", "color": "1D76DB", "description": "문서 작성 및 수정" },
  { "name": "🥰 style", "color": "FACFCF", "description": "코드 포맷팅, 세미콜론 등 가독성 개선 (코드 로직 변경 없음)" },
  { "name": "🔨 refactor", "color": "F29A4E", "description": "코드 리팩토링 (기능 변화 없이 구조 개선, 불필요한 import 제거 등)" },
  { "name": "✅ test", "color": "CCFFC4", "description": "테스트 코드 추가 및 리팩토링" },
  { "name": "🎨 design", "color": "FDDC5C", "description": "UI 디자인 변경" },
  { "name": "💬 comment", "color": "BFDADC", "description": "필요한 주석 추가 및 변경" },
  { "name": "📝 rename", "color": "C5DEF5", "description": "파일 또는 폴더명 변경 또는 이동 작업" },
  { "name": "🗑️ remove", "color": "D1C4E9", "description": "파일 삭제 작업" },
  { "name": "🚀 !hotfix", "color": "FF4136", "description": "급하게 치명적인 버그를 수정 (핫픽스)" },
  { "name": "💥 !breaking change", "color": "C00000", "description": "API 시그니처 변경, DB 구조 수정 등 대규모 변경" }
]
```


# 브랜치 컨벤션
- 기본적으로 Git Flow를 따른다.
    - `main` 브랜치에서 분기를 따서 시작

- main (배포) / develop (개발) (default branch) / feature (기능개발) / release / hotfix 소문자로 브랜치 종류 작성
- 결정: `브랜치종류/#이슈번호-기능-이름`

# 서브 이슈 관리
- 하나의 이슈의 작업 단위가 클 경우, 서브 이슈로 나누어 처리한다
- 서브 이슈 브랜치 -> 부모 이슈 브랜치 Merge
- 브랜치명은 위와 동일하게 `브랜치종류/#이슈번호-기능-이름`
