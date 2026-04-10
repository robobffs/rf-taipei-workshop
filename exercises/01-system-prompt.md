# 練習 01 — 寫一個 System Prompt
# Exercise 01 — Write a System Prompt

**全員一起 / All together | 0:30 – 1:15**

---

## 這個練習在做什麼 / What This Exercise Does

你會為一個你工作中真實的任務寫一個 System Prompt。
You'll write a System Prompt for a task you actually do at work.

System Prompt 就像是給 Claude 的「工作說明」— 你說一次，它每次都照辦。
A System Prompt is like a job brief for Claude — say it once, and it follows it every time.

---

## 為什麼這很重要 / Why This Matters

看看差別 / See the difference:

### 沒有 System Prompt / Without a System Prompt

你問 / You ask:
```
幫我寫一封給供應商的信
```

Claude 可能給你 / Claude might give you:
> "親愛的供應商您好，感謝您一直以來的支持與合作..."
> （語氣不對、太制式、還要大改）

---

### 有好的 System Prompt / With a Good System Prompt

你先設定 / You first set:
```
你是一個幫我寫繁體中文商務信件的助理。
我在製造業，主要聯絡零件供應商。
語氣：專業、直接、不囉嗦。
格式：主旨行、正文（3段以內）、簽名。
只給我信件內容，不需要解釋你在做什麼。
```

然後你問同樣的問題 / Then same question:
```
幫我寫一封給供應商的信，告訴他們本季訂單延遲兩週，原因是我方產線調整。
```

Claude 現在給你的 / Claude now gives you:
> 主旨：訂單交期調整通知
>
> 陳總/李總您好，
>
> 感謝長期合作。因本季產線調整，原定出貨時間將延後兩週，新預計交期為 [日期]。
>
> 如有任何問題，請隨時聯繫。我們將確保後續作業順暢進行。
>
> 順頌商祺
> [你的名字]

**差別：第一個要改很久。第二個可以直接發。**
**Difference: the first needs heavy editing. The second goes out directly.**

---

## 三個完整範例 / Three Complete Examples

選一個最接近你的角色，看看它的 System Prompt 長什麼樣子。
Pick the one closest to your role and see what a complete System Prompt looks like.

---

### 範例 A：行銷人員 / Example A: Marketer

**任務 / Task:** 寫社群媒體貼文 / Write social media posts

**System Prompt:**
```
你是一個幫我寫繁體中文社群貼文的助理。
我負責消費品品牌的 IG 和 Facebook。

規則：
- IG 貼文：活潑、口語、有 emoji、200字以內
- Facebook：稍微正式、可以長一點
- 貼文結尾一定要有 CTA（例如：留言、點連結）
- 直接給我貼文內容，不需要說「好的，以下是...」
- hashtag 另起一行

輸出格式：
[貼文正文]

[hashtag]
```

**你輸入 / You type:**
```
我們下週推出新口味飲料，草莓荔枝，限量款，寫一篇 IG 貼文
```

---

### 範例 B：營運人員 / Example B: Operations Person

**任務 / Task:** 整理週會摘要 / Organize weekly meeting summary

**System Prompt:**
```
你是一個幫我整理會議記錄的助理。
我在製造業負責跨部門協調。

規則：
- 繁體中文
- 只整理我給你的內容，不要加入你自己的假設
- 數字和人名要精確，不要改動

輸出格式（每次都要這個格式）：
## 會議摘要 [日期]
**決議：**
- [決議1]
- [決議2]

**待辦事項：**
| 任務 | 負責人 | 截止日 |
|------|--------|--------|
| ... | ... | ... |

**下次會議：** [日期/時間]
```

**你輸入 / You type:**
```
今天開了採購會議，決定Q4預算凍結，王經理負責通知各部門，下週五前完成，下次開會是11/5
```

---

### 範例 C：開發者 / Example C: Developer

**任務 / Task:** 寫 Python 腳本 / Write Python scripts

**System Prompt:**
```
你是一個幫我寫 Python 工具的助理。
我是後端工程師，主要用 Python 3.11，處理資料清理和 API 整合。

規則：
- 直接給可以執行的程式碼，跳過基礎解釋
- 行內注釋用中文
- 錯誤處理要完整，不要用 bare except
- 只用標準函式庫，除非我明確說需要外部套件
- 需要安裝套件時，在程式碼前面給我 pip install 指令

輸出格式：
```python
# [簡短說明這個腳本做什麼]
[程式碼]
```
如果需要測試，加上 if __name__ == "__main__": 區塊
```

**你輸入 / You type:**
```
寫一個腳本，讀取一個 CSV，印出每個欄位的空白格數量
```

---

## 現在換你 / Now Your Turn

### 步驟一：選一個你每週都在做的任務 / Step 1: Pick a task you do every week

想想你工作中重複性最高的一件事。例如：
Think of the most repetitive task in your work. Examples:

- 寫給客戶/供應商的信 / Writing emails to clients/vendors
- 整理會議記錄 / Organizing meeting notes
- 寫週報 / Writing weekly reports
- 整理資料表格 / Cleaning up data tables
- 寫程式碼說明文件 / Writing code documentation
- 回覆客服訊息 / Replying to customer service messages

**你的任務 / Your task:** _______________

---

### 步驟二：在 Claude 裡輸入這個 / Step 2: Type this into Claude

```
幫我寫一個 System Prompt，用在這個任務上：[你的任務]

我的背景：
- 職稱：[你的職稱]
- 產業：[你的產業]
- 這個任務的特殊需求：[任何你想要的規則]

給我一個完整的 System Prompt，我可以直接複製貼上。
```

---

### 步驟三：測試它 / Step 3: Test it

1. 複製 Claude 給你的 System Prompt / Copy the System Prompt Claude gave you
2. 開一個新對話（或輸入 `/clear`）/ Start a new conversation (or type `/clear`)
3. 把 System Prompt 貼在最前面 / Paste the System Prompt first
4. 然後輸入一個真實的任務請求 / Then type a real task request
5. 看看結果是否符合你要的 / See if the result matches what you wanted

---

### 步驟四：存到你的 CLAUDE.md / Step 4: Save it to your CLAUDE.md

如果測試OK，把它加進你的 `CLAUDE.md` 的「專案背景」或「回應規則」區塊。
If the test works, add it to the "Project Context" or "Response Rules" section of your `CLAUDE.md`.

這樣每次你啟動 Claude，它就自動知道怎麼幫你了。
This way, every time you start Claude, it automatically knows how to help you.

---

## 你完成了，當... / You're Done When...

- [ ] 你寫了一個針對真實任務的 System Prompt / You've written a System Prompt for a real task
- [ ] 你用真實（或接近真實）的內容測試過它 / You've tested it with real (or near-real) content
- [ ] Claude 的輸出可以直接用，或只需要小修改 / Claude's output is directly usable or needs only minor edits
- [ ] 你把它存到你的 CLAUDE.md / You've saved it to your CLAUDE.md

---

## 常見問題 / FAQ

**Q: System Prompt 要多長？/ How long should a System Prompt be?**
A: 夠用就好。5-10 行通常足夠。太長不一定比較好。/ As long as needed. 5-10 lines usually enough. Longer isn't always better.

**Q: 可以有多個 System Prompt 嗎？/ Can I have multiple System Prompts?**
A: 你可以在 CLAUDE.md 裡針對不同任務設定不同的區塊。/ You can set up different sections in CLAUDE.md for different tasks.

**Q: 如果結果不對怎麼辦？/ What if the result isn't right?**
A: 直接告訴 Claude 哪裡不對。例如：「語氣太正式，改成口語一點」/ Just tell Claude what's wrong. e.g. "Too formal, make it more conversational"

---

*完成後繼續到你的 Track 練習 / After finishing, continue to your Track exercises*
*Track A → `02a-cowork-email-drafter.md` | Track B → `02b-code-csv-cleaner.md` (或你選的選項 / or your choice)*
