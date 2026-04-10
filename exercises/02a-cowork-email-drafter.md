# Track A — 練習 1：電子郵件草稿工作流程
# Track A — Exercise 1: Email Draft Workflow

**Track A (非技術 / Non-technical) | 1:30 – 2:15**

---

## 你要建的 / What You'll Build

一個 Claude 工作流程，讓你輸入幾個關鍵資訊，就能自動產生一封可以直接寄出的商務電子郵件草稿。
A Claude workflow where you provide a few key details and get a ready-to-send business email draft every time.

**實際效果 / What it does:**
- 你輸入：收件人、目的、關鍵資訊
- Claude 輸出：主旨行 + 完整信件 + 可選的英文版

---

## 步驟說明 / Step-by-Step

### 步驟 1：建立你的 System Prompt / Step 1: Create Your System Prompt

在 Claude 對話裡輸入以下內容（可以修改括號裡的部分）：
Type the following into Claude (modify the parts in brackets):

```
你是一個幫我寫[繁體中文/英文]商務電子郵件的助理。
我的職稱是[你的職稱]，在[你的產業]工作。

每次我給你收件人、目的、和關鍵資訊，你給我：
1. 主旨行（簡潔、清楚、15字以內）
2. 正式的信件內文（3段以內）
3. 如果我說需要英文版，附上英文翻譯

規則：
- 語氣：專業但不生硬
- 不要使用「敬啟者」或「謹啟」等過於制式的開頭
- 結尾使用「順頌商祺」或「期待您的回覆」視情況選擇
- 直接給我信件，不需要說「好的，以下是您的信件：」

請先回覆「好，我準備好了，請告訴我這封信的：收件人、目的、關鍵資訊」
```

---

### 步驟 2：測試第一個情境 / Step 2: Test the First Scenario

當 Claude 說它準備好了，輸入這個測試情境：
When Claude says it's ready, type this test scenario:

```
收件人：林經理（採購部門主管）
目的：通知訂單延遲
關鍵資訊：
- 原訂交期是 11 月 15 日
- 因工廠設備維修，延後到 11 月 29 日
- 我方願意提供 5% 折扣作為補償
- 如有問題請聯絡我，我的分機是 2341
```

---

### 步驟 3：評估輸出 / Step 3: Evaluate the Output

看看 Claude 給你的信件，問自己：
Look at Claude's output and ask yourself:

- [ ] 語氣對嗎？/ Is the tone right?
- [ ] 資訊都包含了嗎？/ Is all the information included?
- [ ] 主旨行清楚嗎？/ Is the subject line clear?
- [ ] 我可以直接複製貼上發出去嗎？/ Can I copy-paste and send directly?

---

### 步驟 4：調整你的 System Prompt / Step 4: Refine Your System Prompt

如果有什麼不對，直接告訴 Claude：
If something's off, just tell Claude:

```
語氣太正式了，改成口語一點但還是專業
```

```
結尾改成英文版本
```

```
把補償的部分改成口頭說「我們會盡力彌補」，不要提具體折扣數字
```

當你滿意了，把最終版本的 System Prompt 複製儲存。
When you're satisfied, copy and save the final System Prompt.

---

### 步驟 5：用真實情境測試 / Step 5: Test with a Real Scenario

現在試試你工作中真實的一封信。輸入：
Now try with a real email from your work. Type:

```
收件人：[真實收件人的職稱，不需要名字]
目的：[你真正想寫的信的目的]
關鍵資訊：
- [第一個重點]
- [第二個重點]
- [任何特殊要求]
```

---

## 進階挑戰 / Advanced Challenge

如果你已經完成基本版，試試這些變體：
If you've finished the basic version, try these variations:

**挑戰 A：多語言版本**
```
同樣的信，給我中文版和英文版，放在一起
```

**挑戰 B：語氣選擇器**
```
給我這封信的三個版本：強硬版、普通版、非常客氣版
```

**挑戰 C：回覆模板**
```
幫我建一個通用的「我們已收到您的來信，目前正在處理」回覆模板，我可以快速填入客戶名字和案件編號
```

---

## 你完成了，當... / You're Done When...

- [ ] 你有一個可以重複用的 System Prompt / You have a reusable System Prompt
- [ ] 你用測試情境得到了可以直接用的信件 / The test scenario gave you a directly usable email
- [ ] 你用真實情境測試過 / You've tested with a real scenario
- [ ] 你知道怎麼調整語氣和格式 / You know how to adjust tone and format

---

*完成後繼續 → `02a-cowork-report-generator.md`*
*Done? Continue to → `02a-cowork-report-generator.md`*
