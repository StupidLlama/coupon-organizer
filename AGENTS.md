# AGENTS.md

給在這個 repo 工作的 AI 助手看的規則（Claude Code 透過 `CLAUDE.md` 讀到這份）。
目前進度、下一步和細節在 `HANDOFF.md`，接著做之前先讀它（第 0 節、第 2 節、第 10 節）。

## 這個專案

優惠夾：把各店家的優惠券、特價、活動整理在一個網站，資料每天自動更新。預算 $0。
網站 https://stupidllama.github.io/coupon-organizer/ 是 GitHub Pages，**push 到 `main` 就等於上線**。

- `index.html`（畫面）、`recommend.js`（推薦）、`data/coupons.json`（資料）
- `sources.yaml`（店家、網址、設定）→ `scripts/fetch.py` → `extract.py`（Gemini）→ `merge.py`
- `.github/workflows/update.yml` 每天跑一次

## 指令（VS Code 終端機，專案資料夾）

```powershell
git pull                             # 先同步，機器人每天會 commit 資料
python scripts/run.py --no-fetch     # 不抓網頁、不呼叫 Gemini
python scripts/run.py --only kfc     # 只抓一家測試，需要 GEMINI_API_KEY
python scripts/check_urls.py         # 檢查來源網址
python -m http.server 8000           # 預覽 http://localhost:8000
```

## 溝通

- 用**繁體中文**回覆 Evan（資工系大一，有 Python 基礎、還在學 CS），說明用白話。
- 指令放在可以直接複製貼上的程式碼區塊，照 VS Code 終端機寫。
- 要他做選擇時給可以填的答案表。要用任何圖片之前先問。

## 工作方法

- 小事直接做。比較大的改動先列計畫（大分類＋細項、怎樣算完成、怎麼驗證），**等確認再動手**。
- 確認之後一路做完，只有這些要停下來問：合併或 push 到 `main`、刪除資料或檔案、會花錢或大量用掉 Gemini 額度的事；或發現計畫有錯、要大改範圍。其他小狀況自己處理，最後一起回報。
- 別的 AI 或舊筆記的警告要查證，不要直接照做；本檔的規則例外，一定要遵守。
- 測試：沒有自動測試。改腳本就跑 `--no-fetch` 或 `--only` 一家；改畫面就打開網頁看電腦和手機（≤ 640px）寬度。做完檢查一次就好，不要重複抓全部店家。
- 修 bug：先重現、說出原因，再用最小的改動修。同一種修法失敗兩次就換思路或問。不可以用放寬或刪除測試的方式讓測試通過。
- 只做被要求的事；看到其他問題記下來回報。
- 先講結果，再列改了什麼、怎麼驗證、還有什麼沒做。沒跑過的檢查不能說跑過。
- 助手不能切換自己的模型；工作適合別的模型時先提醒 Evan 切換。思考強度從 Medium 開始，容易檢查的小事用 Low。
- 完成小版本或大改動後更新 `HANDOFF.md`，請 Evan 開新對話；小修不用。

## 絕對不要

- 不要 commit `GEMINI_API_KEY`、`.env` 或任何金鑰；repo 是公開的。
- 不要手動大改 `data/coupons.json`，它由腳本產生。
- 不要抓 `robots.txt` 禁止的網站，也不要繞過 403。
- 部落格只取事實（店家、品項、價格、日期）再改寫，附來源連結；不轉貼原文和圖片，不沿用聯盟網址。

## 這個專案要注意

- 直接改 Evan 電腦上的資料夾時，git 的 add／commit／push／pull 交給他在 VS Code 做；在雲端改時用分支開 PR。
- 版面照 `HANDOFF.md` 第 5 節的「票根」設計：只有白色主題，不加膠囊標籤、emoji、漸層、陰影。
- 檔名不要加版本號。PowerShell 讀中文檔要加 `-Encoding utf8`。
