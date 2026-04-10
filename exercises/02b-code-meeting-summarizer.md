# Track B — 會議記錄摘要器
# Track B — Meeting Notes Summarizer

**Track B (技術軌 / Technical Track) | 1:30 – 2:45**
**適合：常開會、要整理會議紀錄的人 / Good for: people who attend many meetings and need to summarize notes**

---

## 你要建的 / What You'll Build

一個 Python 腳本，把雜亂的會議記錄（txt 檔）轉成乾淨的摘要，包含決議、待辦事項、和執行摘要，存成 Markdown 檔。
A Python script that converts messy meeting notes (txt file) into a clean summary with decisions, action items, and an executive summary, saved as Markdown.

**測試資料已準備好 / Test data ready:**
`sample-data/meeting-notes.txt` — 一份真實台灣職場風格的雜亂會議記錄
`sample-data/meeting-notes.txt` — A realistic messy meeting notes file in Taiwan workplace style

---

## 步驟說明 / Step-by-Step

### 步驟 0：安裝 anthropic 套件 / Step 0: Install the anthropic Package

```bash
pip install anthropic
```

這個工具需要呼叫 Claude API 來分析會議記錄。
This tool calls the Claude API to analyze meeting notes.

---

### 步驟 1：設定 API Key / Step 1: Set Your API Key

**Mac / Linux:**
```bash
export ANTHROPIC_API_KEY="your_api_key_here"
```

**Windows PowerShell:**
```powershell
$env:ANTHROPIC_API_KEY = "your_api_key_here"
```

不知道你的 API key 在哪裡？去 `console.anthropic.com` → API Keys。
Don't know your API key? Go to `console.anthropic.com` → API Keys.

---

### 步驟 2：在 Claude Code 裡輸入這個 / Step 2: Type This into Claude Code

```bash
claude
```

然後輸入 / Then type:

```
我要建一個會議記錄整理工具。

需求：
- 從命令列參數讀取一個 .txt 檔案（會議記錄）
- 用 anthropic Python 套件呼叫 Claude API 分析內容
- ANTHROPIC_API_KEY 從環境變數讀取
- 輸出三個部分：
  1. 執行摘要（3句話以內，直接說重點）
  2. 決議（條列，每點一個具體決定，格式：✅ [決議內容]）
  3. 待辦事項（格式：[ ] [任務] | [負責人] | [截止日期]，如果記錄裡沒提就填「待確認」）
- 把結果存到 my-builds/meeting-summary.md
- 同時在終端機印出摘要

用 Python，需要：anthropic（Claude API）
如果 ANTHROPIC_API_KEY 環境變數沒有設定，印出清楚的錯誤訊息說明如何設定，然後退出。
加上繁體中文行內注釋。
把腳本存到 my-builds/summarize_meeting.py
```

---

### 步驟 3：執行它 / Step 3: Run It

```bash
python my-builds/summarize_meeting.py sample-data/meeting-notes.txt
```

---

### 步驟 4：預期輸出 / Step 4: Expected Output

終端機輸出 / Terminal output:

```
📋 分析會議記錄：sample-data/meeting-notes.txt
🤖 呼叫 Claude API 中...

=== 會議摘要 ===

📌 執行摘要
本次會議確認了 Q4 產品上線時間表，核准了額外預算，並指派各部門負責人。主要風險在於技術整合時間緊迫。下一個里程碑為 11 月底的 beta 版本上線。

✅ 決議
✅ Q4 產品上線時間表確認為 12 月 15 日
✅ 追加預算 NT$300,000 核准
✅ 由 Kevin 負責技術整合，Cindy 負責行銷準備

📋 待辦事項
[ ] 完成 API 整合 | Kevin | 11/30
[ ] 準備 beta 版使用者招募材料 | Cindy | 11/15
[ ] 確認法務合規審查 | 待確認 | 待確認

✅ 摘要已儲存：my-builds/meeting-summary.md
```

---

### 步驟 5：看輸出的 Markdown 檔 / Step 5: View the Markdown Output

```bash
# Mac / Linux
cat my-builds/meeting-summary.md

# Windows PowerShell
Get-Content my-builds/meeting-summary.md
```

---

## 如果有錯誤 / If There Are Errors

**常見問題 / Common Issues:**

| 錯誤 / Error | 解法 / Fix |
|-------------|-----------|
| `ModuleNotFoundError: anthropic` | `pip install anthropic` |
| `AuthenticationError` | 確認 `ANTHROPIC_API_KEY` 環境變數已設定 / Check env var is set |
| `FileNotFoundError` | 確認你在 `student-workspace/` 資料夾執行 / Run from `student-workspace/` folder |

把錯誤貼給 Claude：
Paste error to Claude:
```
這個錯誤怎麼修：[貼上錯誤]
```

---

## 進階挑戰 / Advanced Challenges

**挑戰 A：用你自己的會議記錄**
```bash
# 建立你自己的測試檔案，貼入你最近一次開會的雜亂筆記
# Create your own test file with notes from a recent meeting
python my-builds/summarize_meeting.py my-meeting-notes.txt
```

**挑戰 B：加上語言偵測**
告訴 Claude：
```
修改 summarize_meeting.py，讓它偵測會議記錄的語言，
如果是中文就輸出中文摘要，如果是英文就輸出英文摘要，
如果是中英混雜就輸出中文摘要
```

**挑戰 C：加上後續追蹤**
告訴 Claude：
```
加一個功能：在摘要最後加上一段「下次會議議程建議」，
根據這次的待辦事項和未決議的問題，自動產生下次開會應該討論的事項清單
```

---

## 你完成了，當... / You're Done When...

- [ ] 腳本可以執行，不報錯 / Script runs without errors
- [ ] `my-builds/meeting-summary.md` 有三個部分：摘要、決議、待辦 / Output has all three sections
- [ ] 你用測試資料得到了合理的摘要 / Test data gave a reasonable summary
- [ ] 你知道怎麼用你自己的會議記錄測試 / You know how to test with your own notes

---

*儲存成果 → `my-builds/` | 貼到 Discord #taipei-build-log*
*Save your build → `my-builds/` | Post to Discord #taipei-build-log*
