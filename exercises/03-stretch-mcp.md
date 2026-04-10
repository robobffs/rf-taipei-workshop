# 延伸練習 — 連接一個 MCP 工具
# Stretch Exercise — Connect an MCP Tool

**Track B 延伸 / Track B Stretch | 只有完成練習 2 才做這個 / Only if you finished Exercise 2**

---

## MCP 是什麼 / What is MCP

MCP（Model Context Protocol）是一個開放標準，讓 Claude 可以連接到外部工具和資料來源。
MCP (Model Context Protocol) is an open standard that lets Claude connect to external tools and data sources.

**沒有 MCP，Claude 只能 / Without MCP, Claude can only:**
- 讀你貼給它的文字 / Read text you paste to it
- 寫程式碼給你執行 / Write code for you to run

**有了 MCP，Claude 可以 / With MCP, Claude can:**
- 直接讀寫你的檔案 / Directly read and write your files
- 搜尋網路 / Search the web
- 查詢資料庫 / Query databases
- 連接 Slack、GitHub、Notion 等工具 / Connect to Slack, GitHub, Notion, and more

今天我們只是試試看，了解它怎麼運作。Build Day 會深入用它。
Today we're just trying it out. Build Day will go deeper.

---

## 選一個 MCP 工具 / Pick One MCP Tool

### 選項 1：文件系統 MCP（最簡單，推薦）
### Option 1: Filesystem MCP (easiest, recommended)

讓 Claude 直接讀寫你指定的資料夾，不需要 API key。
Lets Claude directly read and write a folder you specify. No API key needed.

**安裝 / Install:**

```bash
# 在 student-workspace/ 資料夾執行 / Run from student-workspace/ folder
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .
```

這個指令告訴 Claude：「用 MCP 連接到目前這個資料夾（.）的文件系統」
This command tells Claude: "Connect to the current folder (.) via MCP filesystem"

**重新啟動 Claude / Restart Claude:**
```bash
# 按 Ctrl+C 退出，再重新執行
# Press Ctrl+C to exit, then run again
claude
```

**試試看 / Try it:**
```
列出這個工作空間裡的所有檔案，告訴我每個資料夾有幾個檔案
```

```
讀取 sample-data/dirty-contacts.csv 的前 5 行，告訴我有哪些欄位
```

```
在 my-builds/ 資料夾建立一個叫 notes.txt 的檔案，
寫入今天的日期和「我今天在 RF Taipei Workshop 學了 MCP」
```

---

### 選項 2：SQLite 資料庫 MCP
### Option 2: SQLite Database MCP

讓 Claude 可以直接查詢和建立本地 SQLite 資料庫。
Lets Claude directly query and create local SQLite databases.

**安裝 / Install:**

```bash
claude mcp add sqlite -- npx -y @modelcontextprotocol/server-sqlite ./my-builds/workshop.db
```

**重新啟動 / Restart:**
```bash
claude
```

**試試看 / Try it:**
```
建立一個簡單的任務追蹤資料庫，欄位：id, task_name, owner, due_date, status
加入 5 筆測試資料，包含不同的狀態（pending, in_progress, done）
```

```
查詢所有狀態是 pending 的任務，依截止日期排序
```

```
把 id=3 的任務狀態更新為 done
```

---

### 選項 3：搜尋 MCP（需要免費 API key）
### Option 3: Brave Search MCP (requires free API key)

讓 Claude 可以搜尋網路。
Lets Claude search the web.

**取得免費 API key / Get free API key:**
1. 去 `brave.com/search/api/`
2. 選 Free 方案（每月 2000 次查詢）
3. 複製你的 API key

**安裝 / Install:**
```bash
claude mcp add brave-search -e BRAVE_API_KEY=your_key_here -- npx -y @modelcontextprotocol/server-brave-search
```

**重新啟動 / Restart:**
```bash
claude
```

**試試看 / Try it:**
```
搜尋台灣 AI 工具最新消息，給我三個重點
```

```
搜尋 "Claude MCP tutorial" 找三個入門教學
```

---

## 驗證 MCP 有連上 / Verify MCP is Connected

```bash
# 在 Claude 啟動後可以輸入
claude mcp list
```

你應該看到你安裝的 MCP 工具。
You should see the MCP tools you installed.

---

## 這告訴你什麼 / What This Shows You

你剛才做的事，是**在 60 秒內給 Claude 一個新的能力**。
What you just did: **gave Claude a new capability in 60 seconds**.

在 Build Day，你會學到：
At Build Day, you'll learn:
- 怎麼連接 Slack MCP（讓 Claude 發訊息）/ How to connect Slack MCP (let Claude send messages)
- 怎麼連接 GitHub MCP（讓 Claude 管理你的 code）/ How to connect GitHub MCP
- 怎麼建立你自己的 MCP server / How to build your own MCP server
- 怎麼組合多個 MCP 工具建立 agent / How to combine MCP tools to build agents

---

## 你完成了，當... / You're Done When...

- [ ] 你安裝了至少一個 MCP 工具 / You've installed at least one MCP tool
- [ ] Claude 可以透過 MCP 做它之前不能做的事 / Claude can do something through MCP it couldn't before
- [ ] 你大致理解 MCP 是什麼 / You roughly understand what MCP is
- [ ] 你有一個問題或想法想在 Show & Tell 分享 / You have a question or idea to share at Show & Tell

---

## 常見問題 / Troubleshooting

| 問題 / Problem | 解法 / Fix |
|-------------|-----------|
| `npx: command not found` | 確認 Node.js 已安裝：`node --version` |
| MCP 安裝後 Claude 看不到 | 重新啟動 Claude（Ctrl+C 再 `claude`）|
| `claude mcp list` 顯示空的 | 安裝指令可能有誤，貼給 Claude 看 |
| filesystem MCP 存取被拒 | 路徑要是你有權限的資料夾 |

---

## 接下來 / What's Next

這是 Build Day 的預習。Build Day 你會：
This is a preview of Build Day. At Build Day you will:

- 選一個真實的工作問題 / Pick a real work problem
- 用一整天把它建成完整的 agent 工具 / Spend a full day building it into a complete agent tool
- 有導師一對一陪你 / Have mentors working with you one-on-one
- 帶回家一個可以真的用的東西 / Go home with something you can actually use

Discord #taipei-help 裡有 Build Day 的報名資訊。
Discord #taipei-help has Build Day sign-up info.

---

*這是今天最後一個練習。接下來 → Show & Tell！*
*This is the last exercise today. Next → Show & Tell!*
