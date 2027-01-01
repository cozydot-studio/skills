# CozyDot Skills

Small, reusable AI skills extracted from real mistakes at [CozyDot Studio](https://cozydot.app/en/).

[繁體中文版 README](./README.zh-TW.md) | [Field Notes & Articles (`cozydot.app`)](https://cozydot.app/en/) | [Security Policy](./SECURITY.md) | [MIT License](./LICENSE)

Every skill here works two ways:
- **For everyday AI users (ChatGPT, Gemini, Claude)**: Open the skill file and copy the plain-language prompt right at the top. No terminal needed.
- **For developers and agent tools (Antigravity, Claude Code, Cursor, Codex)**: Install cleanly with one command.

Zero API keys, zero cloud servers, and MIT licensed.

## Available Skills

| Skill | Everyday Problem It Solves | Best For | Full Story |
| :--- | :--- | :--- | :--- |
| [`handoff-audit`](./skills/handoff-audit/SKILL.md) | Long chats where AI quietly adds guesses into your "decided" list | Trip plans, event proposals, meeting notes, switching AI models | [Keep the Sketch Out of the Chat](https://cozydot.app/articles/en/keep-the-sketch-out-of-the-chat.html) |
| [`blind-review`](./skills/blind-review/SKILL.md) | Asking the same AI "looks good?" and getting blind praise back | Reports to your boss, resumes, announcements, pre-launch apps | [Two Blank Claudes Caught 5 Launch Bugs](https://cozydot.app/articles/en/two-blank-claudes-caught-5-launch-bugs.html) |

## How to Use

### Option 1: Copy & Paste into Web AI (No Setup)

1. Click any skill link in the table above.
2. Copy the plain-language prompt block inside `SKILL.md` (both English and Traditional Chinese versions are included).
3. Paste it into **ChatGPT**, **Google Gemini**, or **Claude** (or upload `SKILL.md` to Gemini Skills / Claude Projects / ChatGPT Projects).

### Option 2: Install with the Skills CLI (Antigravity, Claude Code, Cursor, Codex)

```bash
npx skills add cozydot-studio/skills
```

To install a single skill only:

```bash
npx skills add cozydot-studio/skills --skill blind-review
```

## Standalone Tools from CozyDot Studio

Larger tools with their own web UI or test suites live in separate repositories under [`cozydot-studio`](https://github.com/cozydot-studio):

- [EssayDot](https://github.com/cozydot-studio/essaydot): Bring-your-own-AI English essay red-pen coach with 9 public exam rubrics.
