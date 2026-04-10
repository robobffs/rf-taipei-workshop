# Track B — CSV 資料清理器
# Track B — CSV Data Cleaner

**Track B (技術軌 / Technical Track) | 1:30 – 2:45**
**適合：常處理 Excel/試算表資料的人 / Good for: people who work with spreadsheet data often**

---

## 你要建的 / What You'll Build

一個 Python 腳本，接收一個髒亂的 CSV 檔案，自動清理常見問題，輸出乾淨版本加上清理報告。
A Python script that takes a messy CSV file, automatically cleans common issues, and outputs a clean version with a cleanup report.

**功能 / Features:**
- 移除完全重複的行 / Remove duplicate rows
- 清除欄位前後空白 / Trim whitespace from all fields
- 把空白格填入 "N/A" / Fill empty cells with "N/A"
- 統一日期、電話格式 / Standardize date and phone formats
- 印出清理摘要 / Print a cleanup summary

**測試資料已準備好 / Test data ready:**
`sample-data/dirty-contacts.csv` — 20 行的髒亂聯絡人資料
`sample-data/dirty-contacts.csv` — 20 rows of messy contact data

---

## 步驟說明 / Step-by-Step

### 步驟 0：確認 Python 已安裝 / Step 0: Confirm Python is Installed

```bash
python --version
# 或 / or
python3 --version
```

需要 Python 3.7+。如果沒有安裝，舉手讓助教幫你。
Need Python 3.7+. If not installed, raise your hand for a facilitator.

---

### 步驟 1：在 Claude 裡輸入這個 / Step 1: Type This into Claude

確保你在 `student-workspace/` 資料夾裡執行 Claude。
Make sure you're running Claude from inside the `student-workspace/` folder.

```bash
claude
```

然後輸入 / Then type:

```
我要建一個 CSV 資料清理工具。

需求：
- 接受命令列參數：輸入檔案路徑、輸出檔案路徑
- 自動移除完全重複的行（整行都一樣才算重複）
- 清除每個欄位的前後空白
- 把空白格填入 "N/A"
- 如果有欄位叫 "電話" 或 "phone"，統一格式成 09XX-XXX-XXX
- 如果有欄位叫 "日期" 或 "date"，統一格式成 YYYY-MM-DD
- 最後印出摘要：原始幾行、移除幾個重複、清理幾個空白、填入幾個 N/A

用 Python，只用標準函式庫（csv, re, sys, datetime）。
加上繁體中文行內注釋。
把腳本存到 my-builds/clean_csv.py
```

---

### 步驟 2：等 Claude 建立腳本 / Step 2: Wait for Claude to Build the Script

Claude 會建立 `my-builds/clean_csv.py`。建立完成後繼續。
Claude will create `my-builds/clean_csv.py`. Continue after it's done.

---

### 步驟 3：執行它 / Step 3: Run It

```bash
python my-builds/clean_csv.py sample-data/dirty-contacts.csv my-builds/clean-contacts.csv
```

你應該看到類似這樣的輸出 / You should see output like:

```
=== CSV 清理完成 ===
📂 讀取：sample-data/dirty-contacts.csv
📊 原始資料：20 行
🗑  移除重複：3 行
✂️  清理空白：14 個欄位
📝 填入 N/A：7 個空白格
📅 格式化日期：5 個欄位
📞 格式化電話：8 個欄位
✅ 儲存完成：my-builds/clean-contacts.csv（17 行）
```

---

### 步驟 4：確認輸出正確 / Step 4: Verify the Output

```bash
# Mac / Linux
cat my-builds/clean-contacts.csv

# Windows PowerShell
Get-Content my-builds/clean-contacts.csv
```

對照 `sample-data/dirty-contacts.csv` 看看有什麼變化。
Compare with `sample-data/dirty-contacts.csv` to see what changed.

---

### 步驟 5：如果有錯誤 / Step 5: If There Are Errors

把錯誤訊息貼給 Claude：
Paste the error message to Claude:

```
這個錯誤怎麼修：
[貼上完整錯誤訊息 / paste full error message]
```

---

## 進階挑戰 / Advanced Challenges

完成基本版後，試試加功能：
After finishing the basic version, try adding features:

**挑戰 A：加上 --dry-run 選項**
```
幫 clean_csv.py 加上 --dry-run 選項，只印出會做什麼清理，不真的寫檔
```

**挑戰 B：處理你自己的 CSV**
```
我有一個 CSV，欄位是這些：[列出你的欄位名稱]
幫我修改腳本，針對這些欄位做對應的清理
```

**挑戰 C：產生清理報告**
```
在清理完成後，另外產生一個 cleaning-report.txt，
記錄：哪幾行被刪除（原始行號）、哪些欄位做了什麼修改
```

---

## 預期的最終結果 / Expected Final Result

```
my-builds/
└── clean_csv.py          ← 你的清理腳本
└── clean-contacts.csv    ← 清理完的資料
```

---

## 你完成了，當... / You're Done When...

- [ ] `clean_csv.py` 可以執行，不報錯 / `clean_csv.py` runs without errors
- [ ] 輸出的 CSV 比輸入的乾淨 / Output CSV is cleaner than input
- [ ] 摘要正確顯示做了什麼清理 / Summary correctly shows what was cleaned
- [ ] 你可以用自己的 CSV 測試 / You can test with your own CSV

---

## Show & Tell 準備 / Show & Tell Prep

Show & Tell 時要展示的 / What to show at Show & Tell:

1. 打開 `sample-data/dirty-contacts.csv` — 給大家看有多亂 / Show the messy input
2. 執行腳本，讓大家看終端機輸出 / Run the script, show terminal output
3. 打開 `my-builds/clean-contacts.csv` — 看乾淨的結果 / Show the clean output
4. 說一句話：你工作中什麼時候會用到這個？/ Say one sentence: when would you use this at work?

---

*儲存成果 → `my-builds/` | 貼到 Discord #taipei-build-log*
*Save your build → `my-builds/` | Post to Discord #taipei-build-log*
