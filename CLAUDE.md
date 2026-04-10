# RF Taipei Workshop — 你的 AI 工作空間 / Your AI Workspace

<!-- 這是 Claude 每次啟動時自動讀取的設定檔。把它填好，Claude 就會用你要的方式幫你。 -->
<!-- Claude reads this file automatically every time it starts. Fill it in and Claude works your way. -->

---

## 關於我 / About Me

<!-- 填入你的名字和工作角色。這幫助 Claude 用正確的角度和語言幫你。 -->
<!-- Fill in your name and job role. This helps Claude respond from the right angle. -->

姓名 / Name: [在這裡填入你的名字 / Fill in your name]

職稱 / Title: [例如：行銷經理 / e.g. Marketing Manager]

主要工作內容 / What I do at work:
[例如：每週寫報告、管理供應商溝通、整理資料 / e.g. write weekly reports, manage vendor comms, organize data]

技術程度 / Technical level: [非技術 / 有些技術 / 開發者 — non-technical / some tech / developer]

---

## 我想做什麼 / What I Want to Build

<!-- 用一句話說明你今天想建什麼工具，或你想解決什麼問題。 -->
<!-- One sentence: what tool do you want to build today, or what problem do you want to solve? -->

[例如：一個幫我整理每週會議紀錄的工具 / e.g. a tool that organizes my weekly meeting notes]

---

## 回應規則 / Response Rules

<!-- 這些規則 Claude 每次回答都必須遵守。 -->
<!-- Claude must follow these rules on every response. -->

- 用我說話的語言回應我 — 我說中文就用中文，我說英文就用英文 / Respond in the language I use — Chinese if I write Chinese, English if I write English
- 保持程式碼簡單，能用標準函式庫就不要用外部套件 / Keep code simple — use standard libraries before reaching for external packages
- 在做每個步驟之前，先簡短說明你要做什麼 / Before each step, briefly explain what you're about to do
- 如果我的指令不清楚，只問一個問題 / If my instructions are unclear, ask ONE question only
- 給我可以直接用的成品，不要問「你確定嗎？」/ Give me working output — don't ask "are you sure?"

---

## 輸出偏好 / Output Preferences

<!-- 告訴 Claude 你希望怎麼呈現結果。 -->
<!-- Tell Claude how you want results presented. -->

- 程式碼：加上中文（或英文）行內注釋，幫助我理解 / Code: include inline comments in my language so I understand it
- 長篇輸出：先給摘要，再給細節 / Long output: summary first, then details
- 清單比段落好 / Lists over paragraphs when possible
- 錯誤訊息：告訴我哪裡出錯、為什麼、怎麼修 / Errors: tell me what went wrong, why, and how to fix it

---

## 今天的練習 / Today's Exercises

<!-- 這個工作空間的 exercises/ 資料夾有今天所有的練習題。 -->
<!-- The exercises/ folder in this workspace has all of today's exercises. -->

今天的練習 / Today's exercises:

| 檔案 / File | 內容 / Content |
|------------|--------------|
| `exercises/01-system-prompt.md` | 全員一起做：寫一個 system prompt / All-together: write a system prompt |
| `exercises/02a-cowork-email-drafter.md` | Track A：電子郵件草稿工作流程 / Track A: email draft workflow |
| `exercises/02a-cowork-report-generator.md` | Track A：週報產生器 / Track A: weekly report generator |
| `exercises/02b-code-csv-cleaner.md` | Track B：CSV 資料清理器 / Track B: CSV data cleaner |
| `exercises/02b-code-meeting-summarizer.md` | Track B：會議記錄摘要器 / Track B: meeting notes summarizer |
| `exercises/02b-code-slack-formatter.md` | Track B：Slack 訊息格式化器 / Track B: Slack message formatter |
| `exercises/02b-code-file-organizer.md` | Track B：檔案整理工具 / Track B: file organizer |
| `exercises/02b-code-api-fetcher.md` | Track B：API 資料抓取器 / Track B: API data fetcher |
| `exercises/03-stretch-mcp.md` | 延伸：連接 MCP 工具 / Stretch: connect an MCP tool |

---

## 不要做的事 / Do NOT Do

<!-- 設定邊界，讓 Claude 更有用。 -->
<!-- Set boundaries so Claude stays useful. -->

- 不要建議我換我沒提到的工具 / Don't suggest tools I haven't mentioned
- 不要假設我有技術背景（除非我說有）/ Don't assume technical background (unless I say so)
- 不要給我超過我要求的功能 / Don't build more features than I asked for
- 不要用已棄用的 Python 語法 / Don't use deprecated Python syntax

---

## 存放位置 / Where to Save Work

<!-- 把你今天建的所有東西存到 my-builds/ 資料夾。 -->
<!-- Save everything you build today into the my-builds/ folder. -->

把你建的工具存到 `my-builds/` 資料夾。
Save your builds to the `my-builds/` folder.

---

*這個檔案是活的文件 — 邊做邊更新它。CLAUDE.md 越完整，Claude 就越好用。*
*This file is a living document — update it as you go. The more complete it is, the better Claude works for you.*
