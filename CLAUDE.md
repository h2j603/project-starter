# CLAUDE.md — (프로젝트명)

> h2j603/project-starter 템플릿에서 시작된 프로젝트.
> **첫 세션에서 할 일**: 이 파일의 제목과 아래 "프로젝트" 섹션을 실제
> 내용으로 채우고, README.md도 프로젝트에 맞게 다시 쓸 것.

## 프로젝트

(여기에 무엇을 만드는지, 어떤 구조인지 채울 것)

- 기본 형태: **단일 HTML 파일** (`index.html`), 빌드 없음
- 배포: GitHub Pages (`.github/workflows/deploy.yml`) — main에 푸시하면
  자동 배포. 첫 배포가 실패하면 리포 Settings → Pages → Source를
  "GitHub Actions"로 한 번 바꿔주면 된다.

## 전역 규칙 (모든 세션 공통)

- 대화·커밋 메시지·코드 주석 모두 **한국어**. 커밋은 명령형.
- 작업은 feature 브랜치 → `main`으로 PR 생성 → 머지까지 완료.
  소유자는 폰으로 검수하니, 시각 변경은 PR 설명에 스크린샷·실측값을 남길 것.
- 가능한 단일 HTML 유지. 파일명은 영문 케밥 케이스.
- 한글 폰트: Pretendard 기본 (CDN), Noto Sans KR 대체.
- p5.js 쓸 경우 CDN 고정:
  `https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.11.3/p5.min.js`
- 디자인 상세 규칙 → `.claude/rules/design.md`, `.claude/rules/p5js.md`
- 포인트 컬러는 소유자와 상의 후 결정. 그 전엔 회색 계열만.
- 작동하는 코드를 "개선" 명목으로 구조 바꾸지 않기.
