# 後端與雲端學習計畫

[English](README.md)

11 週的學習計畫（2026/12 – 2027/02），方向是後端／雲端工程，並把 AI agent 當日常工具使用。每週約 24–33 小時。

## 每天固定四塊（一月起）

| 區塊 | 時間 | 做什麼 |
|---|---|---|
| 刷題 | 1 小時 | LeetCode（Python）和 SQL，先自己想 20 分鐘，晚點重寫一次 |
| 面試準備 | 1 小時 | 不看筆記講一個專案或主題 |
| Komorebi／投遞 | 1 小時 | 單字連結的評測、投履歷 |
| 延伸 | 1–2 小時 | 學一章，當天就裝到專案上 |

每週留下一個看得到的成果。

## 專案

- **Komorebi**：我做來自己學日文的 App（FastAPI、React、Supabase、Gemini）。它用 embedding 找出相關的單字，但分不出「意思接近」和「可以互換」。我正在做一個小的評測集來量它，再加上第二階段判斷。
- **komorebi-links**：自己寫的小服務。給一個單字，回傳相關單字、關係類型和差別（FastAPI、PostgreSQL、React、TypeScript、Docker）。

## 進度

### 第 1 週：陣列與雜湊表
- [x] LeetCode 1、217、242、49、347
- [x] LeetCode 238、36、128
- [x] JavaScript：入門、核心語法、常用寫法、非同步
- [x] Komorebi：單字資料表設計

### 第 2 週：雙指標、滑動視窗、測試
- [x] LeetCode 125、167、15、3
- [ ] LeetCode 11、121
- [x] SQL 1757、584、595、175
- [ ] SQL 181、183
- [x] pytest（assert、fixture）

### 第 3 週：堆疊與二分搜尋
- [ ] LeetCode 20、155、704 · SQL 182、596
- [ ] FastAPI 基礎、路徑與查詢參數、Pydantic、回應模型
- [ ] Komorebi 架構圖

### 第 4 週：FastAPI 深入
- [ ] LeetCode 739、150、74、875、153、206、21、141、19、143 · SQL 570、176、184
- [ ] 錯誤處理、依賴注入、SQLAlchemy、JWT、API 測試（parametrize、mock）
- [ ] **成果：** 有登入和測試的 CRUD 服務

### 第 5 週：AI 整合與評測
- [ ] LeetCode 56、57、226、104、100、572、102 · SQL 1141、178、180
- [ ] 專案結構、AI API 整合、agent 基礎、非同步
- [ ] **成果：** LLM 判斷兩個單字的關係，並用標好的資料量準確度

### 第 6 週：React
- [ ] LeetCode 98、230、200、53、70 · SQL 197、1378、626
- [ ] closure；React 的 state、effect、routing；CORS
- [ ] **成果：** 能瀏覽單字和關聯的網頁

### 第 7 週：Google × Kaggle AI 評測課程
- [ ] 計時刷題、模擬面試
- [ ] **成果：** 一個可重複使用的 agent skill

### 第 8 週：TypeScript
- [ ] LeetCode 424、567、435、198、322 · SQL 185
- [ ] TypeScript 基礎、泛型、搭配 React；React 效能
- [ ] **成果：** TypeScript 版前端和短片

### 第 9 週：CI、Docker、AWS
- [ ] GitHub Actions、Docker、Docker Compose
- [ ] IAM、預算警示、S3、EC2、RDS
- [ ] **成果：** 部署到 AWS 的容器

### 第 10 週：Node.js 與 serverless
- [ ] Node.js 基礎、Express
- [ ] AWS Lambda、API Gateway、CloudWatch
- [ ] **成果：** 一個 serverless 端點

### 第 11 週：收尾
- [ ] Cloud Practitioner（CLF-C02）範圍
- [ ] **成果：** 專案 README，寫清楚取捨和限制
