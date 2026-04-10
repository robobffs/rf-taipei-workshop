# Track B — Slack 訊息格式化器
# Track B — Slack Message Formatter

**Track B (技術軌 / Technical Track) | 1:30 – 2:45**
**適合：常在 Slack 發公告或進度更新的人 / Good for: people who post announcements or updates in Slack**

---

## 你要建的 / What You'll Build

一個 Python 腳本，接收一段原始文字（週更新、進度報告、任何東西），輸出格式化的 Slack 訊息，帶有清楚的結構、emoji、和粗體標題。
A Python script that takes raw text (weekly update, status report, anything) and outputs a formatted Slack message with clear structure, emojis, and bold headers.

**你輸入 / You put in:**
```
本週完成了網站重新設計，正在進行後端 API 整合，下週要完成用戶測試
```

**Claude 輸出 / What it outputs:**
```
✅ *本週完成*
• 網站重新設計

🔄 *進行中*
• 後端 API 整合

➡️ *下週計畫*
• 完成用戶測試
```

---

## 步驟說明 / Step-by-Step

### 步驟 1：在 Claude Code 裡輸入這個 / Step 1: Type This into Claude Code

```bash
claude
```

然後輸入 / Then type:

```
我要建一個 Slack 訊息格式化工具。

需求：
- 從標準輸入（stdin）讀取一段文字，或從命令列參數指定的檔案讀取
- 分析內容，自動識別並分類成三種區塊：
  * 已完成的事情（關鍵詞：完成、做好、結束、finish、complete、done）
  * 進行中的事情（關鍵詞：正在、進行中、還在、in progress、ongoing、working on）
  * 下一步計畫（關鍵詞：下週、下次、接下來、next、will、plan to）
- 輸出格式化的 Slack 訊息：
  * ✅ *本週完成* 區塊，條列完成事項
  * 🔄 *進行中* 區塊，條列進行中事項
  * ➡️ *下週計畫* 區塊，條列計畫事項
  * 如果有阻礙或問題，加上 ⚠️ *需要協助* 區塊
- 如果某個區塊沒有內容，不要顯示那個區塊
- 輸出可以直接複製貼到 Slack

用 Python 標準函式庫，不需要外部套件。
加上繁體中文行內注釋。
讓我可以這樣執行：
  echo "本週完成了XX，正在進行YY，下週要ZZ" | python my-builds/slack_format.py
或是：
  python my-builds/slack_format.py my-update.txt

把腳本存到 my-builds/slack_format.py
```

---

### 步驟 2：執行第一個測試 / Step 2: Run the First Test

**Mac / Linux:**
```bash
echo "本週完成了Q3報告和供應商合約，正在進行年度預算規劃，下週要開始招募流程，有個問題是IT系統存取還沒開通" | python my-builds/slack_format.py
```

**Windows PowerShell:**
```powershell
echo "本週完成了Q3報告和供應商合約，正在進行年度預算規劃，下週要開始招募流程，有個問題是IT系統存取還沒開通" | python my-builds/slack_format.py
```

---

### 步驟 3：預期輸出 / Step 3: Expected Output

```
✅ *本週完成*
• Q3 報告
• 供應商合約

🔄 *進行中*
• 年度預算規劃

➡️ *下週計畫*
• 開始招募流程

⚠️ *需要協助*
• IT 系統存取開通
```

---

### 步驟 4：用英文測試 / Step 4: Test with English

**Mac / Linux:**
```bash
echo "Completed the product roadmap and design review. Currently working on backend API integration and QA testing. Next week: user interviews. Blocker: waiting for legal approval on data terms." | python my-builds/slack_format.py
```

---

### 步驟 5：用你自己的更新測試 / Step 5: Test with Your Own Update

建立一個文字檔，貼入你今天或這週的真實工作更新：
Create a text file with your real work update from today or this week:

```bash
# Mac / Linux
echo "你的工作更新..." > my-update.txt
python my-builds/slack_format.py my-update.txt

# Windows PowerShell
"你的工作更新..." | Out-File my-update.txt
python my-builds/slack_format.py my-update.txt
```

---

## 如果有錯誤 / If There Are Errors

```
這個錯誤怎麼修：[貼上錯誤訊息]
```

```
腳本跑了但是所有內容都放到同一個區塊，怎麼修？
```

---

## 進階挑戰 / Advanced Challenges

**挑戰 A：加上 thread 格式**
告訴 Claude：
```
修改腳本，輸出兩個部分：
1. 主訊息：簡短的一句話摘要（適合發在頻道）
2. 完整格式化版本：適合貼在 thread 回覆裡
```

**挑戰 B：支援多個人的更新**
告訴 Claude：
```
修改腳本，支援讀取多個人的更新。
輸入格式：
Kevin: 完成了XXX，正在做YYY
Cindy: 完成了AAA，下週要BBB

輸出：每個人一個區塊，人名當作標題
```

**挑戰 C：存成範本**
告訴 Claude：
```
加一個 --save-template 選項，把這次輸入的內容結構存成範本，
下次我可以用 --use-template 載入，只需要填入新的內容
```

---

## 你完成了，當... / You're Done When...

- [ ] 腳本可以從 stdin 或檔案讀取文字 / Script reads from stdin or file
- [ ] 輸出正確分類成三個（或更多）區塊 / Output correctly categorizes into sections
- [ ] 格式可以直接貼到 Slack / Format is directly pasteable into Slack
- [ ] 你用自己的真實更新測試過 / You've tested with your own real update

---

*儲存成果 → `my-builds/` | 貼到 Discord #taipei-build-log*
*Save your build → `my-builds/` | Post to Discord #taipei-build-log*
