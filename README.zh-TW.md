# CozyDot Skills（繁體中文）

這裡收錄 [CozyDot Studio](https://cozydot.app/) 從真實踩雷經驗拆出來的白話 AI 檢核口訣與輕量 Skill。

[English README](./README.md) | [完整踩雷文章（cozydot.app）](https://cozydot.app/articles/zh/) | [安全說明](./SECURITY.md) | [MIT 授權](./LICENSE)

這裡的每一包 Skill 都設計成兩種用法：
- **一般 AI 使用者（ChatGPT、Gemini、Claude）**：點進檔案，最上面就是白話複製貼上版，**完全不用開終端機**。
- **工程師與 Agent 工具（Antigravity、Claude Code、Cursor、Codex）**：支援一行指令安裝。

完全免 API Key、不架雲端伺服器，採用 MIT 開源授權。

## 已收錄 Skill

| Skill | 解決什麼日常踩雷 | 誰最常用得到 | 完整踩雷文章 |
| :--- | :--- | :--- | :--- |
| [`handoff-audit`](./skills/handoff-audit/SKILL.md) | 跟 AI 聊太久，它偷幫你做決定、把猜測寫成已同意 | 排自由行行程、寫活動企劃、整理開會紀錄、換 AI 視窗 | [把草圖和對話分開（雙色白板）](https://cozydot.app/articles/zh/keep-the-sketch-out-of-the-chat.html) |
| [`blind-review`](./skills/blind-review/SKILL.md) | 叫同一個 AI 自查，結果像自己改考卷一樣打包票沒問題 | 寄給主管／客戶的報告、履歷自傳、活動公告、公開前作品 | [兩隻空白 Claude 盲測抓 5 個真 Bug](https://cozydot.app/articles/zh/two-blank-claudes-caught-5-launch-bugs.html) |

## 使用方式

### 方法一：直接複製貼上（最簡單，免安裝）

1. 點上面表格裡的 Skill 名稱。
2. 複製裡面最上方的**繁體中文白話指令**。
3. 直接貼進 **ChatGPT**、**Gemini** 或 **Claude** 使用；常常用到的話，也可以把整份 `SKILL.md` 存進 Gemini Skills 或 Claude / ChatGPT Projects。

### 方法二：用指令一鍵安裝（Antigravity、Claude Code、Cursor、Codex）

```bash
npx skills add cozydot-studio/skills
```

只裝其中一包：

```bash
npx skills add cozydot-studio/skills --skill blind-review
```

## CozyDot 其他獨立開源工具

含獨立網頁介面或完整測試套件的工具放在 [`cozydot-studio`](https://github.com/cozydot-studio) 的獨立倉庫：

- [EssayDot](https://github.com/cozydot-studio/essaydot)：免 API Key、自帶免費 AI 的英文作文紅筆教練（內建 9 套公開考題評分規準）。
