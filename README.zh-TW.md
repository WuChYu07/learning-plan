# 後端與雲端學習計畫

[English](README.md)

11 週的學習計畫（2026/12 – 2027/02），方向是後端／雲端工程，並把 AI agent 當日常工具使用。每週約 24 小時。

## 每天固定四塊

| 區塊 | 時間 | 做什麼 |
|---|---|---|
| 刷題 | 1 小時 | 1–2 題 LeetCode（Python），先自己想 20 分鐘，晚點重寫一次 |
| 主題課 | 1 小時 | 一個章節或觀念 |
| 專案／Agent | 1.25 小時 | 每天做出一點小成果 |
| 面試準備 | 15–30 分鐘 | 不看筆記講一個主題 |

## 專案

- **Komorebi**：有間隔重複功能的日文單字 App（FastAPI、React、PostgreSQL）。正在重做，目標是每個部分都講得出來。
- **求職助手**：比對職缺描述和履歷的 agent，用評測集衡量準確率。

## 進度

### 第 1 週：陣列與雜湊表
- [x] LeetCode 1、217、242、49、347
- [ ] LeetCode 238、36、128
- [ ] JavaScript：入門、核心語法、常用寫法（完成）、非同步（進行中）
- [x] Komorebi：單字資料表設計

### 第 2 週：雙指標、滑動視窗、測試
- [ ] LeetCode 125、167、15、11、121、3
- [ ] SQL 1757、584、595、175、181、183
- [ ] pytest（fixture、parametrize、mock）、AWS IAM 和 S3
- [ ] 第一個 agent skill

### 第 3 週：堆疊與二分搜尋
- [ ] LeetCode 20、155、704、739 · SQL 182、596
- [ ] FastAPI 基礎、路徑與查詢參數、Pydantic、回應模型
- [ ] 最小的 tool calling 範例

### 第 4 週：FastAPI 深入、求職助手
- [ ] LeetCode 150、74、875、153、206、21、141、19、143 · SQL 570、176、184
- [ ] 錯誤處理、依賴注入、SQLAlchemy、JWT、API 測試
- [ ] 求職助手：repo、測試骨架、需求擷取、履歷比對

### 第 5 週：AI 整合與評測
- [ ] LeetCode 56、57、226、104、100、572、102 · SQL 1141、178、180
- [ ] 專案結構、AI API 整合、agent 基礎、非同步
- [ ] 評測集與評分腳本；送模型前移除個資

### 第 6 週：AWS、TypeScript、上架
- [ ] LeetCode 98、230、200、53、70 · SQL 197、1378、626
- [ ] TypeScript 泛型；EC2、VPC、RDS、DynamoDB、CloudWatch；資安基礎
- [ ] 公開專案，附 README 和評測結果

### 第 7 週：Google × Kaggle 課程
- [ ] 課程作業，每天複習 1 題

### 第 8 週：React
- [ ] LeetCode 424、567、435、198、322 · SQL 185
- [ ] closure 和 prototype；React 的 state、effect、routing、效能

### 第 9 週：後端主題、Docker、部署
- [ ] TypeScript 搭配 React、middleware、背景工作、WebSocket
- [ ] GitHub Actions、Docker、Kubernetes 概念、把 Komorebi 部署到 AWS

### 第 10 週：Node.js 與雲端
- [ ] Node.js 基礎、Express、REST API
- [ ] AWS Lambda、API Gateway、Cloud Practitioner（CLF-C02）範圍

### 第 11 週：收尾
- [ ] 計時刷題、模擬面試、回顧沒做完的項目
