# Track B — 檔案整理工具
# Track B — File Organizer

**Track B (技術軌 / Technical Track) | 1:30 – 2:45**
**適合：下載資料夾一團亂、常需要整理檔案的人 / Good for: people with messy folders who organize files often**

---

## 你要建的 / What You'll Build

一個 Python 腳本，掃描一個資料夾，根據檔案類型自動移動到對應的子資料夾，並支援預覽模式（不真的移動）。
A Python script that scans a folder, automatically moves files into type-based subfolders, with a preview mode that shows what would happen without actually moving anything.

**測試資料已準備好 / Test data ready:**
`sample-data/messy-files/` — 10 個名稱混亂的空白檔案
`sample-data/messy-files/` — 10 empty placeholder files with messy names

---

## 步驟說明 / Step-by-Step

### 步驟 1：先看看測試資料 / Step 1: Look at the Test Data First

```bash
# Mac / Linux
ls sample-data/messy-files/

# Windows PowerShell
Get-ChildItem sample-data/messy-files/
```

你應該看到名稱很亂的檔案，像是：
You should see messily named files like:
```
IMG_20260401_final.jpg
final_v2_FINAL.docx
report_DRAFT_v3_USE THIS ONE.xlsx
...
```

---

### 步驟 2：在 Claude Code 裡輸入這個 / Step 2: Type This into Claude Code

```bash
claude
```

然後輸入 / Then type:

```
我要建一個檔案整理工具。

需求：
- 命令列參數：目標資料夾路徑
- 加上 --dry-run 選項（只顯示預覽，不真的移動）
- 掃描資料夾（不含子資料夾）
- 建立以下子資料夾並移動對應檔案：
  * 圖片/ — .jpg, .jpeg, .png, .gif, .heic, .webp
  * 文件/ — .pdf, .docx, .doc, .txt, .pages
  * 試算表/ — .xlsx, .xls, .csv, .numbers
  * 影片/ — .mp4, .mov, .avi, .mkv
  * 簡報/ — .pptx, .ppt, .key
  * 其他/ — 所有其他類型
- 如果有重名衝突，在檔名後面加上數字（例如：report_2.pdf）
- 執行時顯示每個檔案移動到哪裡
- 最後印出統計：移動了幾個檔案、到哪幾個資料夾

用 Python 標準函式庫（os, shutil, pathlib, sys）。
加上繁體中文行內注釋。
把腳本存到 my-builds/organize_files.py
```

---

### 步驟 3：先用預覽模式測試 / Step 3: Test with Preview Mode First

```bash
python my-builds/organize_files.py sample-data/messy-files --dry-run
```

你應該看到預覽，像是 / You should see a preview like:
```
=== 預覽模式（不會真的移動檔案）===

IMG_20260401_final.jpg     → 圖片/
final_v2_FINAL.docx        → 文件/
report_DRAFT_v3.xlsx       → 試算表/
project_presentation.pptx  → 簡報/
...

總共：10 個檔案
圖片/：3 個
文件/：3 個
試算表/：2 個
簡報/：1 個
其他/：1 個

（加上 --execute 真的執行）
```

---

### 步驟 4：修改腳本加上執行確認 / Step 4: Add Execution Confirmation

告訴 Claude：
Tell Claude:
```
修改腳本，讓 --dry-run 預覽完之後問使用者「確認執行嗎？(y/n)」，
如果回答 y 就執行，n 就退出。
不用 --dry-run 時直接執行，不問。
```

---

### 步驟 5：用測試資料執行 / Step 5: Run on Test Data

**注意：這會真的移動 sample-data/messy-files/ 裡的檔案**
**Note: This will actually move files in sample-data/messy-files/**

```bash
python my-builds/organize_files.py sample-data/messy-files
```

確認後，看看 `sample-data/messy-files/` 資料夾，你應該看到新的子資料夾出現了。
After confirming, check the `sample-data/messy-files/` folder — you should see new subfolders.

---

## 如果有錯誤 / If There Are Errors

```
這個錯誤怎麼修：[貼上錯誤訊息]
```

---

## 進階挑戰 / Advanced Challenges

**挑戰 A：用你自己的資料夾**

找一個你真實的凌亂資料夾（建議先備份，或用 --dry-run 確認）：
Find a real messy folder (recommend backup first, or use --dry-run to check):

```bash
# 先預覽
python my-builds/organize_files.py ~/Downloads --dry-run

# 確認沒問題再執行
python my-builds/organize_files.py ~/Downloads
```

**挑戰 B：加上日期分類**
```
修改腳本，在每個類型資料夾裡，再按年份建立子資料夾。
例如：圖片/2026/IMG_001.jpg
用檔案的最後修改日期來判斷年份。
```

**挑戰 C：重新命名規則**
```
加一個功能：對於「文件/」資料夾裡的 .docx 和 .pdf，
把檔名統一成小寫、空格換成底線。
例如：「Final Report DRAFT v3.docx」→「final_report_draft_v3.docx」
```

---

## 你完成了，當... / You're Done When...

- [ ] `--dry-run` 正確顯示預覽，不移動檔案 / `--dry-run` shows preview without moving
- [ ] 執行後檔案正確移動到對應子資料夾 / Files move to correct subfolders after running
- [ ] 重名衝突有正確處理 / Naming conflicts handled correctly
- [ ] 你知道怎麼用在你自己的資料夾 / You know how to use it on your own folder

---

*儲存成果 → `my-builds/` | 貼到 Discord #taipei-build-log*
*Save your build → `my-builds/` | Post to Discord #taipei-build-log*
