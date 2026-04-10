# Track A — 練習 2：週報產生器
# Track A — Exercise 2: Weekly Report Generator

**Track A (非技術 / Non-technical) | 2:00 – 2:45**

---

## 你要建的 / What You'll Build

一個 Claude 工作流程，把你每週記的雜亂筆記，轉成一份格式整齊、可以直接發給主管或團隊的週報。
A Claude workflow that takes your messy weekly notes and turns them into a clean, ready-to-share weekly report.

**你輸入什麼 / What you put in:**
散亂的工作筆記、bullet points、甚至是流水帳
Scattered work notes, bullet points, even a stream of consciousness

**Claude 輸出什麼 / What Claude outputs:**
格式一致、重點清楚的週報，每次都長一樣
Consistent, clear weekly report with the same format every time

---

## 步驟說明 / Step-by-Step

### 步驟 1：建立週報 System Prompt / Step 1: Create the Report System Prompt

在 Claude 對話裡輸入：
Type into Claude:

```
你是一個幫我整理週報的助理。

我每週會給你這週的工作筆記（可能很亂），你幫我整理成固定格式的週報。

輸出格式（每次必須一樣）：

---
# 週報 [週次，例如：W45] | [日期範圍]

## 本週完成
- [完成事項1]
- [完成事項2]

## 進行中
- [進行中項目] | 進度：[%] | 預計完成：[日期]

## 下週計畫
- [計畫1]
- [計畫2]

## 需要協助 / 待確認
- [如果有的話，沒有就寫「無」]

---

規則：
- 繁體中文
- 條列簡短，每點不超過 20 個字
- 不要加入我筆記裡沒有的資訊
- 如果進度或日期不清楚，就不要填，留空讓我補
- 直接給我週報，不需要說「好的，以下是您的週報：」

準備好了嗎？請回覆「好，請把你這週的筆記貼給我」
```

---

### 步驟 2：用這份測試資料試試 / Step 2: Try with This Test Data

當 Claude 說準備好了，把這份雜亂筆記貼進去：
When Claude says it's ready, paste in this messy data:

```
這週做了什麼：
- 客戶A的提案終於定稿了，發出去了，等他們回
- 一直在跟IT部門溝通新系統的問題，還沒解決，他們說要下週
- 周三開了兩個小時的會，討論Q4策略，決定先做線上通路
- 幫新來的小張做了入職說明，花了半天
- 月報還沒寫，要下週一前交

下週要做：
- 跟客戶A開會，確認提案
- 月報
- 繼續跟IT追系統問題
- 開始做Q4的執行計畫

有個問題：Q4預算到底批了沒有，財務那邊一直沒回我
```

---

### 步驟 3：檢查輸出 / Step 3: Check the Output

- [ ] 格式對嗎？/ Is the format correct?
- [ ] 所有完成的事都被列出來了嗎？/ Are all completed items listed?
- [ ] 進行中的項目有進度嗎？/ Do in-progress items have status?
- [ ] 問題/需要協助的部分有抓到嗎？/ Were blockers/help-needed items captured?

---

### 步驟 4：客製化你的格式 / Step 4: Customize Your Format

告訴 Claude 你想要的調整：
Tell Claude what changes you want:

```
我的週報需要加一個「KPI 更新」的區塊，格式是：
指標 | 本週數字 | 目標 | 狀態（達標/未達標）
```

```
「進行中」的區塊改成只列出超過一週還沒完成的事
```

```
把整份週報改成英文，我需要發給外國客戶看
```

---

### 步驟 5：用你自己這週的資料測試 / Step 5: Test with Your Own This Week's Data

把你這週真實的工作筆記貼進去（可以是中文、英文、中英混雜，都沒關係）。
Paste in your real work notes from this week (Chinese, English, mixed — all fine).

看看 Claude 能不能把你的真實輸入整理成可以直接用的週報。
See if Claude can turn your real input into a directly usable report.

---

## 進階挑戰 / Advanced Challenge

**挑戰 A：建立季度回顧**
```
我要準備季度報告。把以下四週的週報摘要合併成一份季度回顧，
重點放在：主要成就、遇到的挑戰、下季度計畫。

[貼入四週週報]
```

**挑戰 B：比較版本**
```
幫我產生兩個版本的週報：
版本1：給主管看的（精簡，重點優先，突出成果）
版本2：給團隊看的（詳細，包含所有進行中項目和問題）
```

**挑戰 C：行動項目追蹤**
```
從我這個月的四份週報中，列出所有「下週計畫」但是在後續週報中沒有出現在「完成」的事項。
這些是可能漏掉的任務。
[貼入四週週報]
```

---

## 你完成了，當... / You're Done When...

- [ ] 你的 System Prompt 能把雜亂筆記轉成格式整齊的週報 / Your System Prompt converts messy notes to clean reports
- [ ] 格式每次一致 / Format is consistent every time
- [ ] 你用自己的真實資料測試過 / You've tested with your own real data
- [ ] 你知道怎麼要求格式調整 / You know how to request format adjustments

---

## 把它存起來 / Save It

把最終版 System Prompt 存到你的 `my-builds/` 資料夾，文件名叫做 `weekly-report-prompt.txt`。
Save your final System Prompt to the `my-builds/` folder as `weekly-report-prompt.txt`.

在 Claude 裡輸入：
Type in Claude:

```
把這個 System Prompt 的完整版本存到 my-builds/weekly-report-prompt.txt
```

---

*完成後 → Show & Tell 準備：你的 60 秒要說什麼？*
*Done? → Prep for Show & Tell: what's your 60-second demo?*
