# CozyDot Skills（繁體中文）

這裡收錄 [CozyDot Studio](https://cozydot.app/) 從實際踩雷經驗拆出來的輕量 AI Skill 與檢核清單。

[English README](./README.md) | [完整實戰與踩雷文章（cozydot.app）](https://cozydot.app/articles/zh/) | [安全說明](./SECURITY.md) | [MIT 授權](./LICENSE)

`skills/` 底下的每個資料夾都是一個獨立可帶走的 Skill（以純文字 `SKILL.md` 為主，必要時附極簡零相依小腳本），完全免 API Key、不架雲端伺服器，採用 MIT 開源授權。

## 使用方式

### 方法一：用指令安裝（Antigravity、Claude Code、Cursor、Codex）

```bash
npx skills add cozydot-studio/skills
```

只裝其中一包 Skill：

```bash
npx skills add cozydot-studio/skills --skill <skill-name>
```

### 方法二：直接複製貼進網頁版 AI（Gemini、Claude、ChatGPT）

1. 點進 `skills/<skill-name>/` 資料夾。
2. 打開裡面的 `SKILL.md`，複製全文或下載檔案。
3. 貼進你常用的 AI：
   - **Gemini**：自訂（Customize）→ Skills → 建立並上傳
   - **Claude**：Projects → 貼進 Project Instructions
   - **ChatGPT**：Projects → 貼進 Project Instructions

## 收錄清單

會跟著每篇 Threads 知識圖卡與官網實戰文陸續上架：

| Skill | 解決的問題 | 詳細踩雷全文 | 狀態 |
| :--- | :--- | :--- | :--- |
| *（第一批整理中）* | 雙空白 AI 盲測審查、規則檔定期瘦身、報表數字決定性驗證等 | [cozydot.app/articles/zh/](https://cozydot.app/articles/zh/) | 準備中 |

## CozyDot 其他獨立開源工具

含獨立網頁介面或完整測試套件的工具放在 [`cozydot-studio`](https://github.com/cozydot-studio) 的獨立倉庫：

- [EssayDot](https://github.com/cozydot-studio/essaydot)：免 API Key、自帶免費 AI 的英文作文紅筆教練（內建 9 套公開考題評分規準）。
