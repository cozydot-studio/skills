---
name: blind-review
description: |
  Never ask the same AI that drafted your work "Is this good to go?"
  Runs two independent, zero-context reviewers (a skeptical first-time reader and a
  strict contradiction checker) in fresh chats or read-only agent sessions, followed
  by a 4-point hands-on check before you hit send or publish.
  Use before sending important reports, resumes, proposals, public posts, or shipping tools.
license: MIT
metadata:
  version: "1.0.0"
  author: "CozyDot Studio"
---

# Blind Review (Stop Letting AI Grade Its Own Homework)

After 20 or 30 turns of drafting a report, polishing a resume, building a proposal, or shipping a small app, asking the same AI "Does everything look okay?" is like asking a student to grade their own exam. It remembers how hard you both worked and talks itself into saying "Looks great, ready to go."

This skill breaks that blind spot with two fresh, zero-context roles plus one real-world check at the end.

Works in ChatGPT, Google Gemini, Claude, Antigravity, Claude Code, Cursor, and Codex.

---

## Step 1: Open Two Brand-New Blank Chats (Zero Backstory)

Do **not** explain how long you spent on the draft. Do **not** say "I worked hard on this" or ask for encouragement. Open two separate blank chats and paste your finished draft/file into each one.

### Role A: The Skeptical Stranger (毒舌路人)

Catches anything that looks embarrassing, confusing, or self-contradictory to someone seeing your work for the first time.

#### Copy-Paste (繁體中文)
```text
你現在是一個完全沒看過前情提要、第一次看到這份內容的陌生人（例如收到這封信的主管、HR、客戶或路人）。
請不要客氣、不要誇獎我，直接告訴我：

1. 你看到前 30 秒內，最容易讓你皺眉、看不懂、或覺得「這裡很怪」的地方是哪裡？
2. 裡面有沒有「前面講一套、後面打臉自己」的地方？（例如標準寫 250 字，範本卻只有 55 字）
3. 如果這份東西今天直接公開或寄出去，最容易讓人當場出糗的 3 個破口是什麼？

規則：只准列真實存在的問題並附上原文句子，不要為了挑毛病而硬湊。
```

#### Copy-Paste (English)
```text
You are a skeptical first-time reader seeing this work with zero background (a busy manager, recruiter, client, or stranger online).
Skip all praise. Tell me directly:

1. In the first 30 seconds, where do you get confused, lose trust, or think "wait, that looks off"?
2. Where does this draft contradict itself? (For example, stating a rule in one place and breaking it in an example.)
3. If I send or publish this today, what are the top 3 things most likely to embarrass me?

Rule: Cite exact lines from the draft for every issue. Do not invent fake complaints.
```

---

### Role B: The Cold Fact & Consistency Checker (冷面糾察隊)

Catches mismatched labels, broken numbers, leftover old drafts, and missing edge cases.

#### Copy-Paste (繁體中文)
```text
你現在是只看證據的冷面糾察隊。
規定：不准誇獎、不准直接幫我改寫整份內容，只准一條一條抓錯。

請幫我逐段核對這份內容，專門抓下面 4 種錯：
1. 名稱／標籤／等級前後寫反或對不起來（例如按鈕寫中級，內容其實是初級）
2. 數字、日期、字數、金額、比例算錯或沒過自己訂的門檻
3. 還留著舊版沒刪乾淨的文字、重複段落、或沒填完的空白佔位字
4. 讀者照著做會卡住的地方（缺步驟、條件互相衝突）

每條請照這個格式回：
- [嚴重／提醒] 位置或原句 -> 哪裡錯 -> 最短怎麼修
```

#### Copy-Paste (English)
```text
You are a strict consistency and detail auditor.
Rules: No praise. Do not rewrite the whole draft. Only list verifiable defects.

Check the material line by line for:
1. Swapped or mismatched labels, titles, tiers, or names.
2. Wrong numbers, dates, totals, word counts, or rules violated by the draft itself.
3. Leftover text from earlier drafts, duplicated blocks, or unfilled placeholders.
4. Missing steps or conflicting rules that would block a reader on day one.

Format every item as:
- [Blocker / Minor] Exact location or quote -> What is wrong -> Minimal fix
```

---

## Step 2: The 4-Point Reality Check (Never Trust "Fixed!")

After you fix the issues, do **not** stop at the AI saying "All fixed!" Check these 4 things yourself (or with a deterministic script):

1. **Re-count key numbers**: Word counts, prices, dates, totals, and pass/fail thresholds (an AI rewrite can easily land at 248 words for a 250-word rule).
2. **Test the output as a real user**: Save the file and reopen it, click every link/button, or read it on your phone.
3. **Check for leftover draft scraps**: Search for `TODO`, `TBD`, `undefined`, `[insert]`, or old names/dates.
4. **Confirm no new contradiction crept in**: Re-read the headline and rules against the final example.

---

## Everyday Examples Where This Pays Off

- **Important emails or reports to your boss / clients**: Catch wrong dates, swapped numbers, or a tone that clashes with the subject line.
- **Resumes and cover letters**: Catch old company names left in a template or claims that contradict your timeline.
- **Event announcements and price sheets**: Catch mismatched early-bird deadlines, wrong dates/weekdays, or missing links.
- **Public posts, websites, and small apps**: Catch day-one bugs before strangers see them.

## When You Do NOT Need This

Skip it for casual chats, internal rough drafts, or one-line edits. Save it for things going out to a boss, client, recruiter, or public audience.

---

## Agent / Coding Tool Usage (Antigravity, Claude Code, Codex, Cursor)

When reviewing a code repository or multi-file project, run two **fresh, read-only** subagents in parallel so neither reviewer can edit files or inherit the author's confirmation bias:

```bash
# Example with Claude Code (read-only tools only, fresh session)
claude -p --allowedTools "Read,Grep,Glob" -- \
  "Act as Role A (Skeptical First-Time User). Inspect this repo read-only and list credibility gaps, self-contradictions, and leftover dead code with exact file:line citations."

claude -p --allowedTools "Read,Grep,Glob" -- \
  "Act as Role B (Strict Defect & Security Auditor). Inspect this repo read-only and list real bugs, mismatched field names, encoding/CSP edge cases, and broken flows with exact file:line citations."
```

After fixes are applied, run automated tests or real browser/script checks to verify every single fix before publishing.
