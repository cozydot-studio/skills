---
name: handoff-audit
description: |
  Stop long AI chats from quietly inventing decisions you never approved.
  Splits any long chat into three buckets ([Decided], [AI Assumed], [Still Open])
  and runs a fresh-chat diff check to catch silently added assumptions.
  Use when switching AI chats, summarizing long planning sessions (trips, event plans,
  meeting notes, project specs), or checking whether an AI summary changed what you actually said.
license: MIT
metadata:
  version: "1.0.0"
  author: "CozyDot Studio"
---

# Handoff Audit (Stop AI From Quietly Making Decisions For You)

Long AI chats rarely break loudly. After 10 to 20 turns of planning a trip, drafting an event plan, organizing meeting notes, or working through a project, the AI starts filling in blanks on its own and presenting guesses as settled facts.

This skill gives you a two-step routine:
1. Force the current AI to separate **what you actually approved** from **what it guessed**.
2. Paste the original notes and the AI summary into a **brand-new blank chat** to spot every quiet edit.

Works in ChatGPT, Google Gemini, Claude, Antigravity, Claude Code, Cursor, and Codex.

---

## Step 1: Three-Bucket Handoff (Before Switching Chats or Saving a Summary)

When a long chat gets messy, tell the AI to stop writing a smooth narrative summary and output **only these three buckets**:

### Plain-Language Copy-Paste (繁體中文)
```text
請幫我把剛才的討論整理成下面三格，嚴禁把沒確認過的事寫進第一格：

1. 【我真的點頭決定的】：只寫我親口確認過的內容，每條括號附上我原本講的話。
2. 【AI 自己補上或猜的】：所有你順手幫我假設、補齊、建議，但我還沒說「好」的東西，全部放這裡。
3. 【還沒聊完的缺口】：還缺什麼條件、數字或決定才能往下走。

規則：不確定我有沒有答應的，一律放進第 2 格，不可自動放進第 1 格。
```

### Plain-Language Copy-Paste (English)
```text
Summarize our discussion into these three buckets only. Do not place anything unconfirmed in Bucket 1:

1. [Decided by Me]: Only items I explicitly approved, with a short quote of my words next to each item.
2. [AI Assumed or Suggested]: Anything you filled in, inferred, or recommended that I have not said "yes" to yet.
3. [Still Open]: Missing facts, numbers, or choices we have not settled yet.

Rule: If you are unsure whether I approved something, put it in Bucket 2.
```

---

## Step 2: Fresh-Chat Diff Check (Catch Quiet Rewrites)

Labels can still lie. Even with rules, the same AI can accidentally slip its own guesses into Bucket 1.

Open a **brand-new, blank chat** (with no prior conversation history) and paste **both** your original raw notes/messages and the AI's new summary:

### Plain-Language Copy-Paste (繁體中文)
```text
你現在是完全沒看過前面對話的第三方檢查員。
不要誇獎、不要幫我重寫，只做一件事：比對「我的原始說法」和「AI 整理的摘要」，一條一條抓出下面 3 種狀況：

1. 偷加戲：摘要裡多出我根本沒提過的條件、時間、預算或決定。
2. 偷升級：我原本只是隨口問問（例如「第三天去箱根好嗎？」），摘要卻寫成「已確定」。
3. 改原意：摘要把我的限制條件寫鬆、寫反，或換了原本的人／物／數字。

格式只輸出：
- [抓到項目] 原本說什麼 -> 摘要寫成什麼 -> 建議退回「還沒決定」或刪除
如果完全沒偷改，就直接回「未發現偷加或改寫」。
```

### Plain-Language Copy-Paste (English)
```text
You are an independent reviewer who has not seen the earlier chat.
Do not praise me and do not rewrite the document. Compare "My Original Notes" against "AI Summary" and list only these 3 problems:

1. Added assumptions: Details, dates, budgets, or decisions in the summary that I never stated.
2. Quiet upgrades: Tentative questions I asked (for example, "Maybe visit Hakone on Day 3?") turned into confirmed decisions.
3. Meaning shifts: Constraints softened, reversed, or numbers/owners changed.

Output format:
- [Issue] Original wording -> Summary wording -> Move back to [Still Open] or delete
If nothing was added or altered, reply: "No quiet additions or rewrites found."
```

---

## Everyday Examples Where This Saves Hours

- **Trip planning**: You casually ask "What if we stay near Shibuya on Day 3?" and 10 turns later the AI locks a hotel area you never picked.
- **Event or work proposals**: You mention a rough ballpark budget; the summary turns it into an approved cap.
- **Meeting notes**: An open question from a teammate gets written down as a confirmed action item.
- **Multi-AI workflows**: Moving a spec from ChatGPT or Gemini into Claude without carrying invisible guesses across.

## When You Do NOT Need This

Skip it for quick 1-to-3 turn lookups, brainstorming throwaway ideas, or small text polishes. Use it when a conversation passes ~10 turns and real money, dates, commitments, or published work depend on the summary.

---

## Agent / Coding Tool Behavior (Antigravity, Claude Code, Codex, Cursor)

When invoked as an agent skill on a conversation, draft, or spec handoff:
1. Never silently promote draft suggestions into a "Decided" or "Approved" section without explicit user confirmation in the provided source text.
2. When auditing a handoff document against source messages or files, read both inputs in full before reporting and cite exact phrases for every discrepancy found.
3. Report discrepancies in a concise diff list (`Original -> Summary -> Risk`) and wait for the user to decide which items to keep or revert.
