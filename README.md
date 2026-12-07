# Super Prompt (`super-prompt`)

> **어떤 분야의 짧은 요청이든, 그 분야 최고 전문가가 쓴 것 같은 실행용 프롬프트로 바꾸는 AI 에이전트 스킬**  
> Claude Code · Codex · Antigravity · ChatGPT · Gemini · 리서치 AI · 생성 모델 · 외주/실무 브리프 대응

[English README](README.en.md) · [절대 기준 평가표](eval/rubric.md) · [변경 이력](CHANGELOG.md)

---

## 왜 만들었나요?

흔한 "프롬프트 생성기"는 역할 부여와 출력 형식만 길게 늘여 놓는 경우가 많습니다. 정작 AI가 결과를 망치는 지점은 따로 있습니다.

1. **모호한 빈칸을 평균값으로 채운다** → 전문가라면 내렸을 구체적인 결정(구성·순서·수치·장면)으로 못 박습니다.
2. **사실까지 지어낸다** → 실제 이름·수치·일화·연락처 같은 **사실**과 **전문가의 결정**을 맨 앞 `0번 칸`에서 칼같이 분리합니다.
3. **모르는 기준을 그럴듯하게 단정한다** → 검색 알고리즘·독자 니즈·적정 분량·성능은 단정하지 않고 **측정·조회·실험 방법**으로 바꿉니다. 측정한 공통점은 원인이 아니라 참고 범위로만 씁니다.
4. **실행 주체가 못 하는 검수를 시킨다** → 로컬 코딩 에이전트(실행·테스트·스크린샷), 채팅 AI(자가 점검표 대조), 생성 모델(사용자용 외부 점검표), 사람(납품 합격 기준)에 맞춰 검수 루프를 다르게 씁니다.
5. **자료가 부족하면 무한 루프에 빠지거나 대충 통과시킨다** → 확인할 수 없는 항목은 `확인 불가`로 보고하고 나머지를 완료하는 종료 규칙을 둡니다.

---

## 빠른 설치

### 1) `skills` CLI로 한 줄 설치 (추천)

```bash
# Claude Code
npx skills add kimyoohan/super-prompt --skill super-prompt -g -a claude-code -y

# Codex / Antigravity 등 공용 .agents/skills
npx skills add kimyoohan/super-prompt --skill super-prompt -g -y
```

### 2) 수동 설치

이 저장소의 `skills/super-prompt/` 폴더를 사용 중인 에이전트의 스킬 경로에 복사하면 바로 인식됩니다.

- Claude Code: `~/.claude/skills/super-prompt/`
- Codex / Antigravity 공용: `~/.agents/skills/super-prompt/`

---

## 이렇게 말하면 작동합니다

- **새 프롬프트 생성**: `"동네 베이커리 홈페이지 만드는 초전문가 프롬프트 써줘"`, `"아버지 칠순 가족 식사 진행안 짜는 프롬프트 만들어줘"`
- **기존 프롬프트 강화**: `"이 프롬프트 업그레이드해줘"` + 원문 (사용자의 기존 의도와 결정은 유지하고 빠진 칸과 약한 문장만 보강 + 끝에 `바꾼 것` 목록 첨부)
- **AI 자체 지침·스킬 프롬프트**: `"이 에이전트용 AGENTS.md 쓰는 프롬프트 만들어줘"`, `"○○ 스킬 업그레이드하는 프롬프트 써줘"`

출력은 항상 **바로 복사해서 붙여 넣을 수 있는 단일 `text` 블록**과 짧은 `내가 정한 것`(또는 `바꾼 것`) 요약으로 제공됩니다.

---

## 강한 기본 제작 표준(`build-standard.md`)과 빼기/교체 안내

이 스킬은 코드가 들어가는 요청(프로그램·홈페이지·웹앱·자동화·MCP)에 대해 **선명한 기본 제작 철학**([references/build-standard.md](skills/super-prompt/references/build-standard.md))을 기본으로 켭니다.

- **크기별 과잉 설계 방지**: 작은 도구(단일 crate + `--json` CLI) / 중간 도구 / 큰 시스템 판정표
- **핵심 하나 + 입구 두 개**: 순수 로직(`core`)을 분리하고 사람용 입구(UI/CLI)와 AI용 입구(Code Mode MCP: `search` + `execute`)를 연결
- **Rust-first + 실용적 예외**: CLI·도구·서버·데스크톱은 Rust, 화면은 순수 HTML/CSS/TS, AI 모델 실행은 Python 등
- **중단 복구와 안전**: 파괴적 작업 `--dry-run` 기본, 기록 먼저 → 원자적 쓰기 → 재실행 대조 복구

### 이 제작 표준을 쓰고 싶지 않다면? (5초 만에 끄기 / 교체)

이 파일은 **선택형(교체 가능) 모듈**로 설계되어 있어, 원하지 않으면 파일 하나만 빼거나 바꾸면 됩니다.

- **일반 스택으로 끄기**: 설치된 스킬 폴더에서 `references/build-standard.md`를 삭제하세요. `SKILL.md` 본문이 오류 없이 요청에 가장 적합한 일반 기술 스택 기준으로 동작합니다.
  ```bash
  # 예: Claude Code 전역 설치 기준
  rm ~/.claude/skills/super-prompt/references/build-standard.md
  ```
- **내 팀 스택으로 교체하기**: `references/build-standard.md` 내용을 TypeScript/Next.js, Python/FastAPI, Go 등 본인 팀의 아키텍처·코딩 규칙으로 덮어쓰면 그 규칙이 모든 코딩 프롬프트에 자동 반영됩니다.

---

## 개인 PC / 팀 환경 연결 (선택 사항)

로컬 코딩 에이전트용 프롬프트에 본인 PC의 작업 폴더, 내부 CLI 도구, 배포 규칙을 넣고 싶다면:

1. `skills/super-prompt/references/user-env.example.md`를 같은 폴더에 `user-env.md`로 복사합니다.
2. 본인 환경에 맞게 경로와 규칙을 채웁니다.
3. `user-env.md`는 로컬 코딩 에이전트가 파일·배포를 다룰 때만 자동으로 읽히며, 채팅 AI나 생성 모델 프롬프트에는 섞이지 않습니다. (`.gitignore`로 커밋 차단)

---

## 저장소 구조

```text
super-prompt/
├── README.md                                  # 한국어 안내 (현재 문서)
├── README.en.md                               # English README
├── CHANGELOG.md                               # 변경 이력
├── LICENSE                                    # MIT License
├── eval/
│   └── rubric.md                              # 절대 기준 12개 평가 루브릭
└── skills/
    └── super-prompt/
        ├── SKILL.md                           # 핵심 워크플로 (1~5단계 · 절대 기준 12개)
        └── references/
            ├── domains.md                     # 13개 분야별 품질 기준·금지 패턴·검수 방법
            ├── universal.md                   # 처음 보는 분야용 5대 질문·품질 렌즈·측정 규칙
            ├── build-standard.md              # [선택/교체 가능] 코드 제작 표준 (Rust + Code Mode MCP)
            ├── examples.md                    # 오리지널 본보기 프롬프트 4종 (애니·웹·CLI·가족행사)
            └── user-env.example.md            # [선택] 개인 로컬 환경 템플릿
```

---

## 검증 기준 (절대 기준 12개)

이 스킬은 "이전 버전보다 나아 보인다"는 상대 비교 대신, [eval/rubric.md](eval/rubric.md)의 **절대 기준 12개**(의도와 실행 주체, 사실과 결정 분리, 구체성, 분야 전문성, 금지 목록, 단정 대신 확인, 실행 가능한 검수, 적정 크기, 위험 처리, 내적 일관성, 바로 쓸 수 있는 출력, 전문가 최종 판정)를 기준으로 깨끗한 블라인드 환경에서 검증해 다듬었습니다.

스킬을 포크해 수정하거나 새 분야(`domains.md`)를 기여할 때도 같은 기준표로 결과물을 점검할 수 있습니다.

---

## 라이선스

[MIT License](LICENSE) — 자유롭게 사용·수정·배포할 수 있습니다.
