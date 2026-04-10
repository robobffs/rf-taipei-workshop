# Track B — API 資料抓取器
# Track B — API Data Fetcher

**Track B (技術軌 / Technical Track) | 1:30 – 2:45**
**適合：需要從網路抓資料的人（技術背景較強）/ Good for: people who pull data from APIs (stronger technical background)**

---

## 你要建的 / What You'll Build

一個 Python 腳本，從免費的公開 API 抓資料，清理轉換後存成 CSV 或 JSON，可以重複執行累積資料。
A Python script that pulls data from a free public API, transforms it, and saves as CSV or JSON — run it repeatedly to accumulate data over time.

**使用的 API / API used:**
Open-Meteo — 免費天氣 API，不需要 API key，不需要註冊
Open-Meteo — free weather API, no API key required, no sign-up

---

## 步驟說明 / Step-by-Step

### 步驟 0：確認 requests 套件已安裝 / Step 0: Confirm requests is Installed

```bash
pip install requests
```

---

### 步驟 1：在 Claude Code 裡輸入這個 / Step 1: Type This into Claude Code

```bash
claude
```

然後輸入 / Then type:

```
我要建一個 API 資料抓取工具，從 Open-Meteo 抓台北天氣資料。

Open-Meteo API endpoint：
https://api.open-meteo.com/v1/forecast?latitude=25.0478&longitude=121.5319&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code&timezone=Asia/Taipei

（這個 API 完全免費，不需要 API key）

需求：
- 命令列參數：
  --output-file：輸出檔案路徑（預設：my-builds/weather_log.csv）
  --format：csv 或 json（預設：csv）
  --location：地點名稱（預設：台北 Taipei）
- 從 API 抓取並整理這些欄位：
  * 抓取時間（timestamp，台北時間，格式 YYYY-MM-DD HH:MM:SS）
  * 地點（location）
  * 溫度攝氏（temperature_c）
  * 濕度百分比（humidity_pct）
  * 風速公里/時（wind_speed_kmh）
  * 天氣狀態（weather_condition，把 weather_code 轉成可讀文字，例如：0=晴天 Clear, 1=大致晴 Mainly Clear, 2=局部多雲 Partly Cloudy, 3=陰天 Overcast, 45=霧 Foggy, 61=小雨 Light Rain, 63=中雨 Rain, 65=大雨 Heavy Rain, 80=陣雨 Showers, 95=雷雨 Thunderstorm）
- 把資料「附加」到輸出檔，不要覆蓋（這樣可以累積多次記錄）
- CSV 模式：第一次執行加標題行，之後附加資料行
- JSON 模式：輸出一個 JSON 陣列，每次執行把新記錄加進去
- API 失敗時，印出清楚的錯誤訊息（HTTP 狀態碼 + 錯誤內容），不要讓程式崩潰
- 執行成功後印出抓到的資料摘要

用 Python，需要：requests（其他用標準函式庫）
加上繁體中文行內注釋。
把腳本存到 my-builds/fetch_weather.py
```

---

### 步驟 2：執行它 / Step 2: Run It

```bash
python my-builds/fetch_weather.py
```

---

### 步驟 3：預期輸出 / Step 3: Expected Output

```
🌤  抓取天氣資料：台北 Taipei
📡 API 呼叫成功

=== 當前天氣 ===
時間：2026-04-10 14:30:00
地點：台北 Taipei
溫度：26.4°C
濕度：72%
風速：15.2 km/h
天氣：局部多雲 Partly Cloudy

✅ 資料已附加：my-builds/weather_log.csv
📊 目前記錄數：1 筆
```

---

### 步驟 4：再執行幾次，累積資料 / Step 4: Run It a Few More Times to Accumulate Data

```bash
# 等一下再跑，或直接再跑幾次
python my-builds/fetch_weather.py
python my-builds/fetch_weather.py
```

然後看看累積的資料：
Then check the accumulated data:

```bash
# Mac / Linux
cat my-builds/weather_log.csv

# Windows PowerShell
Get-Content my-builds/weather_log.csv
```

---

### 步驟 5：測試 JSON 格式 / Step 5: Test JSON Format

```bash
python my-builds/fetch_weather.py --format json --output-file my-builds/weather_log.json
```

---

## 進階挑戰 / Advanced Challenges

**挑戰 A：抓多個城市**
告訴 Claude：
```
修改腳本，讓它可以一次抓多個城市的天氣資料，城市清單：
台北 Taipei: 25.0478, 121.5319
台中 Taichung: 24.1477, 120.6736
高雄 Kaohsiung: 22.6273, 120.3014
新竹 Hsinchu: 24.8138, 120.9675

每次執行，把四個城市都抓一遍，存到同一個 CSV 檔
```

**挑戰 B：每日摘要**
```
加一個 --daily-summary 選項，讀取 weather_log.csv，
計算今天的平均溫度、最高溫、最低溫、平均濕度，印出摘要
```

**挑戰 C：換一個 API**
Open-Meteo 也提供歷史天氣、紫外線指數、空氣品質等資料：
- 歷史天氣：`https://archive-api.open-meteo.com/v1/archive`
- 空氣品質：`https://air-quality-api.open-meteo.com/v1/air-quality`

告訴 Claude：
```
幫我修改腳本，改成抓台北的空氣品質資料（PM2.5、PM10、AQI），
API：https://air-quality-api.open-meteo.com/v1/air-quality?latitude=25.0478&longitude=121.5319&current=pm10,pm2_5,us_aqi&timezone=Asia/Taipei
```

---

## 你完成了，當... / You're Done When...

- [ ] 腳本可以執行，成功呼叫 API / Script runs and API call succeeds
- [ ] 資料正確存到 CSV 或 JSON / Data correctly saved to CSV or JSON
- [ ] 執行多次後資料累積（不是覆蓋）/ Multiple runs accumulate data (not overwrite)
- [ ] 錯誤處理正常（試試拔掉網路看看）/ Error handling works (try disconnecting internet)

---

## Open-Meteo Weather Codes 參考 / Weather Code Reference

| Code | 天氣 | Weather |
|------|------|---------|
| 0 | 晴天 | Clear sky |
| 1 | 大致晴 | Mainly clear |
| 2 | 局部多雲 | Partly cloudy |
| 3 | 陰天 | Overcast |
| 45, 48 | 霧 | Foggy |
| 51-55 | 毛毛雨 | Drizzle |
| 61-65 | 雨 | Rain |
| 71-77 | 雪 | Snow |
| 80-82 | 陣雨 | Showers |
| 95 | 雷雨 | Thunderstorm |

---

*儲存成果 → `my-builds/` | 貼到 Discord #taipei-build-log*
*Save your build → `my-builds/` | Post to Discord #taipei-build-log*
