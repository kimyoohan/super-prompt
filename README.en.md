# Super Prompt (`super-prompt`)

> **Turn any rough request—in any field, even unusual ones—into an expert-grade execution prompt.**  
> Works for Claude Code, Codex, Antigravity, ChatGPT, Gemini, deep-research AIs, image/video/music generators, and human contractor briefs.

[한국어 README](README.md) · [12-Point Absolute Rubric (KR)](eval/rubric.md) · [Changelog (KR)](CHANGELOG.md)

> **Language Note**: The skill files under `skills/super-prompt/` are currently written in **Korean** (with Korean domain nuances and Korean/English trigger descriptions). If you use Korean prompts or want to adapt the architecture into English, everything is modular and structured for progressive disclosure.

---

## What Makes This Different

Most prompt-generator skills only pad requests with generic role-play and output formatting. `super-prompt` targets the concrete failure modes that actually ruin AI outputs:

1. **Bold expert decisions, zero fabricated facts** — Fills ambiguous gaps with concrete expert choices (structure, sequence, numbers, visual details) while isolating real-world facts (names, prices, anecdotes, contacts) in a dedicated Section 0 placeholder block.
2. **Measure instead of guessing** — Unverified claims (platform algorithms, audience questions, ideal length, performance) are converted into concrete verification/measurement steps, treating top-ranking patterns as reference ranges rather than causes.
3. **Executor-matched check loops + exit rule** — Tailors verification to what the target executor can actually do (local coding agent tests/screenshots vs. chat AI self-check vs. user checklist for generative models), with an explicit `Unverifiable` reporting rule so missing data never causes infinite loops or fake passes.
4. **Works on unseen domains** — Includes 13 domain playbooks (`references/domains.md`) plus a universal 5-question + 12-lens generator (`references/universal.md`) for completely novel topics.
5. **12-point absolute rubric** — Refined against a strict 12-criteria pass/fail rubric (`eval/rubric.md`) in clean, uncontaminated blind runs rather than vague relative comparisons.

---

## Quick Install

### Via `skills` CLI

```bash
# Claude Code
npx skills add kimyoohan/super-prompt --skill super-prompt -g -a claude-code -y

# Shared .agents/skills (Codex, Antigravity, etc.)
npx skills add kimyoohan/super-prompt --skill super-prompt -g -y
```

### Manual Install

Copy `skills/super-prompt/` into your agent's skills directory:
- Claude Code: `~/.claude/skills/super-prompt/`
- Codex / Antigravity: `~/.agents/skills/super-prompt/`

---

## Opinionated Default Build Standard (`build-standard.md`) — Easy to Remove or Swap

By default, code-related prompts load [skills/super-prompt/references/build-standard.md](skills/super-prompt/references/build-standard.md), which applies a strong engineering philosophy:

- **Right-sized architecture**: Small tool (single crate + `--json` CLI) vs. medium tool vs. large system to prevent over-engineering.
- **One core + two entries**: Pure core logic shared by a human UI/CLI and a Code Mode MCP (`search` + `execute`) AI entry.
- **Rust-first with pragmatic exceptions** (pure HTML/CSS/TS for UI, Python for AI model execution, etc.).
- **Crash-safe file operations**: `--dry-run` default, write-ahead log → atomic rename → resumable recovery.

### Want to Disable or Replace It?

`build-standard.md` is a **drop-in optional module**:

- **Disable it (use general best-fit tech stacks)**: Simply delete `references/build-standard.md` from your installed skill folder. `SKILL.md` gracefully falls back without errors.
  ```bash
  rm ~/.claude/skills/super-prompt/references/build-standard.md
  ```
- **Swap in your own stack**: Replace the contents of `references/build-standard.md` with your team's TypeScript, Python, Go, or framework guidelines.

---

## Optional Local Environment Layer (`user-env.md`)

To inject your own workspace paths, internal CLI tools, or deployment rules **only** for local coding agents:

1. Copy `skills/super-prompt/references/user-env.example.md` to `skills/super-prompt/references/user-env.md`.
2. Fill in your local paths and rules (`user-env.md` is gitignored by default).

---

## Repository Layout

```text
super-prompt/
├── README.md                                  # Korean README
├── README.en.md                               # English README
├── CHANGELOG.md                               # Release history
├── LICENSE                                    # MIT License
├── eval/
│   └── rubric.md                              # 12-point absolute grading rubric
└── skills/
    └── super-prompt/
        ├── SKILL.md                           # Core 5-step workflow & 12 absolute checks
        └── references/
            ├── domains.md                     # 13 domain quality standards & anti-patterns
            ├── universal.md                   # Universal quality lenses & measurement rules
            ├── build-standard.md              # [Optional/Swappable] Rust + Code Mode MCP standard
            ├── examples.md                    # 4 original reference prompt examples
            └── user-env.example.md            # [Optional] Local environment template
```

---

## License

[MIT](LICENSE)
