# portfolio-tools (더프롬 기획팀)

이직용 포트폴리오를 **검수 → 역질문 → 폴더 히어로+탭 HTML 생성/업데이트**로 자동화하는
Claude Code 플러그인. 어느 기기에서든 동일한 품질이 나오도록 스킬과 자산을 한 저장소에 담았다.

## ⚠️ 보안 (올리기 전 필독)
- 이 저장소는 **반드시 Private** 으로 만든다.
- **실제 포트폴리오·PDF·개인정보(이메일 등)·고객사 대외비는 넣지 않는다.** 스킬 파일만 둔다.
  (`.gitignore`가 1차 안전장치지만, 커밋 전 `git status`로 직접 확인할 것.)

## 구조
```
portfolio-tools/
├── .claude-plugin/
│   ├── plugin.json          # 플러그인 정의
│   └── marketplace.json     # 마켓플레이스 정의(루트=마켓플레이스=플러그인)
└── skills/portfolio/
    ├── SKILL.md             # 스킬 본문 (${CLAUDE_SKILL_DIR} 상대 참조)
    ├── assets/
    │   └── template-folio.html   # 디자인 템플릿(테마 6종)
    └── references/
        ├── form-folio.md         # 입력 양식(개정안)
        └── masking-rules.md      # 대외비 마스킹 규칙(패턴만, 실값 없음)
```

## 올리기 (최초 1회)
> git이 없으면 먼저 설치: `winget install Git.Git` (새 터미널에서 이어서).

1. GitHub에서 **Private** 저장소 `portfolio-tools` 생성 (빈 상태로).
2. 이 폴더에서:
   ```
   git init
   git add .
   git status            # ← PDF·개인정보 없는지 눈으로 확인
   git commit -m "portfolio skill plugin v1"
   git branch -M main
   git remote add origin https://github.com/<본인ID>/portfolio-tools.git
   git push -u origin main
   ```
3. (선택) 검증: `claude plugin validate .`

## 다른 기기에서 설치
Claude Code 세션 안에서:
```
/plugin marketplace add <본인ID>/portfolio-tools
/plugin install portfolio-tools@the-from-tools
```
→ 이후 **`/portfolio-tools:portfolio`** 로 호출.
> Private 저장소면 그 기기에 git 자격증명이 있어야 한다(`gh auth login` 또는 SSH 키).

## 업데이트 배포
1. 파일 수정 후 `plugin.json`의 `version` 올리기(예: 1.0.1).
2. `git add . && git commit -m "..." && git push`
3. 사용자 기기에서 `/plugin marketplace update the-from-tools`.

## 호출 이름 참고
플러그인 스킬은 네임스페이스가 붙어 `/portfolio-tools:portfolio` 가 된다.
(프로젝트 로컬 `.claude/skills/portfolio` 의 `/portfolio` 와는 별개.)
