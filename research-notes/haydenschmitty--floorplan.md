# Floorplan｜GitHub 專案導覽

> 來源：[專案 README](https://github.com/haydenschmitty/floorplan/blob/HEAD/README.md)；查閱日期：2026-12-01。

## 1. 這是什麼？

Floorplan 讓 Claude Code 或 Codex 掃描程式庫，將模組、檔案、畫面與 API 端點整理成可縮放的互動地圖。它也能將前端請求與後端路由配對，並用易懂的文字描述各部分的用途。地圖可從瀏覽器探索或匯出為單一 HTML。

## 2. 對我有什麼用？

接手陌生的 Web 專案時，可以從自己熟悉的畫面出發，沿著請求找到後端程式和外部服務。近期變更標記能幫助回顧 Agent 修改過哪些地方。

## 3. 使用情境

- 追蹤註冊或結帳畫面呼叫的 API 與相關檔案。
- 從同一父資料夾檢視分開存放的前端和後端專案。
- 匯出架構地圖作為交接資料，分享前先檢查內容是否適合公開。

## 4. 我要怎麼用？

依 README 準備 Node.js 18 以上與 Codex 或 Claude Code。可在 Codex 的外掛頁加入 `haydenschmitty/floorplan` marketplace，再安裝 Floorplan。打開專案後請 Agent 為應用程式建立 floorplan，從畫面或模組挑一條已知流程，核對地圖上的端點和檔案。修改程式後可要求更新地圖。

## 5. 值不值得研究？

前後端跨多個 repo、或經常需要交接的專案值得試。建議先用一條實際流程核對對應關係，因為靜態掃描與 Agent 的描述可能漏掉執行時才決定的路由。
