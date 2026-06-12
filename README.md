# project-starter

혁의 새 프로젝트 시작 템플릿. CLAUDE.md(컨벤션·디자인 규칙) + GitHub Pages
자동 배포가 처음부터 들어가 있다.

## 폰에서 새 프로젝트 시작하는 법

1. GitHub 앱/브라우저 → New repository → **Repository template: h2j603/project-starter** 선택
   - Pages 무료 배포를 쓰려면 **Public**으로
2. Claude 앱 → Code 탭 → 새 리포 선택
3. 첫 지시: _"CLAUDE.md 프로젝트 섹션 채우고 ○○○ 만들어줘"_
4. main에 머지되면 자동으로 `https://h2j603.github.io/리포명/`에 배포

첫 배포가 실패하면: 리포 Settings → Pages → Source = **GitHub Actions**로
한 번 설정 후 Actions에서 deploy 재실행.

## 들어있는 것

- `CLAUDE.md` — 한국어·PR 워크플로·단일 HTML 원칙 (첫 세션에서 채우는 빈칸 포함)
- `.claude/rules/design.md` — 디자인 시스템 규칙 (그림자·글로우 금지 등)
- `.claude/rules/p5js.md` — p5.js 컨벤션
- `index.html` — 그리드 + Pretendard 뼈대
- `.github/workflows/deploy.yml` — Pages 자동 배포
