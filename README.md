# CozyDot Skills

Small, reusable AI skills extracted from real shipping mistakes at [CozyDot Studio](https://cozydot.app/en/).

[繁體中文版 README](./README.zh-TW.md) | [Field Notes & Articles (`cozydot.app`)](https://cozydot.app/en/) | [Security Policy](./SECURITY.md) | [MIT License](./LICENSE)

Each folder under `skills/` is a self-contained skill (`SKILL.md`, plus optional zero-dependency helper scripts where needed). Zero API keys, zero cloud servers, and MIT licensed.

## How to Use

### Option 1: Install with the Skills CLI (Antigravity, Claude Code, Cursor, Codex)

```bash
npx skills add cozydot-studio/skills
```

To install a single skill only:

```bash
npx skills add cozydot-studio/skills --skill <skill-name>
```

### Option 2: Copy `SKILL.md` into Web AI (Gemini, Claude, ChatGPT)

1. Open the skill folder you want under `skills/<skill-name>/`.
2. Open `SKILL.md` and copy the full text (or download the file).
3. Paste or upload it into:
   - **Gemini**: Customize -> Skills -> Create -> Upload
   - **Claude**: Projects -> Project Instructions
   - **ChatGPT**: Projects -> Project Instructions

## Skills Directory

Skills are added alongside each published write-up and Threads guide.

| Skill | What It Solves | Full Write-Up | Status |
| :--- | :--- | :--- | :--- |
| *(First batch coming soon)* | Blind independent review, monthly rule-file pruning, and script-backed report checks | [cozydot.app/articles/zh/](https://cozydot.app/articles/zh/) | Preparing |

## Standalone Tools from CozyDot Studio

Larger tools with their own web UI or test suites live in separate repositories under [`cozydot-studio`](https://github.com/cozydot-studio):

- [EssayDot](https://github.com/cozydot-studio/essaydot): Bring-your-own-AI English essay red-pen coach with 9 public exam rubrics.
