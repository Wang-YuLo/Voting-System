# 系學會會長選舉線上投票系統

臺大森林環境暨資源學系系學會會長選舉使用的線上投票網站（Python / Flask）。

## 功能

- 以姓名與學號登記，取得投票密鑰（RC4 + Base64）
- 用登記取得的密鑰投下同意／不同意票；每個學號只能登記一次，每組密鑰只能投一次
- `/background` 頁面查看票數與登記名單

## 版本沿革

| 時間 | 內容 |
|---|---|
| 2022 | 初版：上傳學生證照片，以 OpenCV + Tesseract OCR 辨識學號驗證身分 |
| 2023 | 合作改版：Bootstrap 介面、後台頁面、gevent 部署；OCR 驗證停用（程式保留於 `module/`） |

## 開發團隊

高宇颺、劉耘志、王迒午

原合作版本：[xiayu0424/NTUF-vote](https://github.com/xiayu0424/NTUF-vote)

## 我負責的部分

<!-- TODO：用兩三句寫下你做了什麼 -->

## 執行方式

```bash
pip install -r requirements.txt
python app.py
```

開啟 http://localhost:5000 。第一次執行會由 `data.example.json` 建立 `data.json`。
可用環境變數 `VOTE_KEY` 指定加密金鑰。

## 已知限制

這是課餘專案，不適合直接用於正式選舉：

- 身分驗證只靠自行填寫的姓名與學號，可以冒名或用虛構學號登記
- `/background` 沒有存取控制
- RC4 已不建議用於新系統

> 為保護隱私，學生證照片、候選人文宣與投票資料已自版本紀錄中移除。
