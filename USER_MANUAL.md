# Autonomous Discovery Lab Dashboard 使用者手冊

版本：2026-12-26（Supabase 升級版）

## 1. 這是什麼

Autonomous Discovery Lab Dashboard 是一個自主探索（RSI / autoresearch 概念）的模擬儀表板：代理在一個「地景」上逐步做實驗、累積證據、提出主張（claims），並通過驗證門檻（gates）決定主張是否被「推廣」（promoted）。

重要界線（頁面上的 Interpretation boundary）：
- 活動、地景與主張都是**模擬**的（seeded generator），不是真實實驗結果。
- Proof panel 是 Lean-inspired，**不是**真的 Lean runtime，沒有 Lean kernel 在跑。
- 唯一真實量測是 METR 公布的 time horizons（2026-11-12 抓取）。
- 「Promoted」只代表主張通過模擬的門檻，不代表主張為真。
- Ground-truth 檢視只因這是模擬才存在。

## 2. 網址與架構

| 項目 | 位置 |
|---|---|
| 新站（Vercel） | https://discovery-lab-rsi.vercel.app/ |
| 舊站備份（Firebase Hosting） | https://discovery-lab-rsi-2026.web.app/ |
| 前端程式碼（GitHub） | https://github.com/ckt520728/discovery-lab-rsi |
| 後端資料庫（Supabase） | 專案 discovery-lab-rsi（孟買 ap-south-1） |

架構：GitHub 存前端 → Vercel 自動部署 → 瀏覽器用 Supabase JS SDK 直接讀資料庫。目前新站上半部以 iframe 嵌入舊站儀表板，下半部是 Supabase 實驗紀錄面板；完整檔案搬入 repo 後將移除 iframe 依賴。

## 3. 儀表板操作（上半部）

- 選擇情境（scenario）與參數後執行，代理會逐步消耗預算做實驗。
- KPI 區顯示剩餘預算、實驗次數、失敗次數、找到的目標與錯誤推廣數。
- 地圖區可切換 agent belief（代理信念）與 ground truth（真值，僅模擬可見）。
- 可勾選 Show random-planner experiments，與隨機規劃者對照。
- Literature prior 開關影響先驗是文獻型或平坦型。
- Export 按鈕匯出 JSON（kind: SIMULATION，含情境、seed、設定、claims 與事件紀錄）。
- 主題（深/淺色）會記在瀏覽器 localStorage（dlab-theme）。

## 4. 實驗紀錄面板（下半部，Supabase）

- 面板即時讀取 Supabase 的 `experiments` 表，欄位：Name、Metric、Value、Decision、Created。
- 權限（RLS）：任何人可讀；只有登入使用者可新增/更新；未登入寫入會被擋下。
- 目前有一筆 test 測試紀錄（metric: val_bpb，decision: pending）。
- 新增紀錄：登入 Supabase Dashboard → Table Editor → experiments → Insert row；或用 SQL Editor 執行 insert。decision 只能是 keep / discard / pending。

## 5. 日常維護

- 改前端：改 GitHub repo 的 index.html 並 commit 到 main，Vercel 自動重新部署。驗證三層：commit 成功 ≠ 部署成功 ≠ 網站更新，逐層確認。
- 改資料表：在 Supabase SQL Editor 執行 SQL；新表記得三件事：建表、啟用 RLS 並寫政策、GRANT 授權給 anon/authenticated，少一道前端就讀不到。
- 金鑰：publishable key 可放前端；資料庫密碼與 service_role key 絕不可放前端或公開處。
- 待辦：Vercel 2FA 於 2027-01-20 前設定；完整儀表板檔案搬入 repo。

## 6. 常見問題

- 面板顯示 Error: permission denied → 表缺 GRANT 授權或 RLS 政策，見第 5 節。
- 網站沒更新 → 先看 Vercel Deployments 是否成功，再強制重新整理（Ctrl+F5）。
- 紀錄不見了 → 資料在 Supabase，不在瀏覽器；換裝置也讀得到。
