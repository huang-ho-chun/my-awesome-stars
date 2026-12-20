---
title: "MeTube"
repository: alexta69/metube
category: 影片、音訊與內容生成
tags: [自架媒體下載管理器, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 4ac327c2e70e6b3ffe3c5b8d6821eb13b99260ba
tested: false
confidence: 中
feature_count: 8
score: 89
priority: P2
---

# MeTube｜用瀏覽器把影片、音訊和字幕排進自架下載佇列

**89 / 100 · P2 · ★★★★**　[官方專案](https://github.com/alexta69/metube) · [分類導覽](../dashboard/media.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [逐筆選擇媒體](#逐筆選擇媒體)
- [控制清單數量與並行](#控制清單數量與並行)
- [分開影片與暫存位置](#分開影片與暫存位置)
- [統一命名和分章](#統一命名和分章)
- [追蹤新上傳](#追蹤新上傳)
- [區分完成紀錄與檔案](#區分完成紀錄與檔案)
- [保留歷史與環境設定](#保留歷史與環境設定)
- [套用共用選項與排錯](#套用共用選項與排錯)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/alexta69/metube/blob/4ac327c2e70e6b3ffe3c5b8d6821eb13b99260ba/README.md) · [發行頁](https://github.com/alexta69/metube/releases) |
| 類型 | 自架媒體下載管理器 |
| 平台 | 瀏覽器搭配 Docker 主機，提供 amd64 與 arm64 映像 |
| 費用 | 自行負擔主機、儲存與網路費用 |
| 中文 | 說明英文，繁中介面未確認，字幕依來源 |
| 離線 | 管理和檔案保存在主機，擷取線上內容需要網路 |
| 硬體 | 需 Docker 與可寫入的儲存空間，另預留暫存容量 |
| 維護 | 2026-12-17，可查[變更紀錄](https://github.com/alexta69/metube/commits/4ac327c2e70e6b3ffe3c5b8d6821eb13b99260ba/) |

## 02. 專案介紹

平常整理教學影片時，如果每次都要回到電腦貼指令、改檔名和搬資料夾，MeTube 可以把這些選項放進瀏覽器。它在自己的主機上提供 yt-dlp 操作介面，將網址、畫質、格式和目標位置整理成下載佇列。從另一台裝置送出連結時，檔案仍寫到執行服務的主機。

它適合管理自己發布或獲准保存的影片、音訊、字幕與縮圖。後續的轉錄、摘要和 Obsidian 筆記仍需另外處理。若既有腳本已能穩定產生標準檔名，先比較網頁佇列是否真的省時間，再決定要不要常駐一個容器。

## 03. 功能詳細介紹

### 逐筆選擇媒體

貼上來源連結，依可用選項挑影片、純音訊、畫質、格式或字幕。課程有現成字幕時先確認語言和時間碼，只有音檔時可獨立存放，減少後續轉錄時選錯來源。

### 控制清單數量與並行

可處理單片、播放清單或整個頻道。Items Limit 預設 0 表示全部，首次測試宜填少量。`MAX_CONCURRENT_DOWNLOADS` 預設三件同時執行，家用網路繁忙時可先降到一件。

### 分開影片與暫存位置

用 `DOWNLOAD_DIR`、`AUDIO_DOWNLOAD_DIR` 和 `TEMP_DIR` 分配儲存區。Advanced Options 可選子資料夾。暫存若放在記憶體磁碟，中斷之後可能無法續傳，長影片應預留穩定的空間。

### 統一命名和分章

[輸出模板](https://github.com/alexta69/metube/wiki/Output-templates)可依單片、清單、頻道和章節分別設定。長期保存可把來源識別碼加入檔名以避免同名。若筆記依賴整片時間碼，先不要開啟分章切檔。

### 追蹤新上傳

[訂閱功能](https://github.com/alexta69/metube/wiki/Subscriptions)會把新項目排入佇列。預設每六十分鐘檢查，取最近五十項，單一訂閱記錄最多五萬個已見識別碼。短時間大量更新的來源仍要另核對是否有遺漏。

### 區分完成紀錄與檔案

`CLEAR_COMPLETED_AFTER` 預設保留完成和失敗紀錄。`DELETE_FILE_ON_TRASHCAN` 預設只移除紀錄，也可設成 ask 逐次確認。清理佇列前先看實際設定，避免將唯一一份素材一起刪掉。

### 保留歷史與環境設定

`STATE_DIR` 預設在 `/downloads/.metube`，保存佇列、歷史、訂閱及可能存在的登入資料。將狀態目錄和筆記公開同步區分開，重新建立容器前核對掛載位置和寫入權限。

### 套用共用選項與排錯

固定需求可用[yt-dlp 選項與預設組合](https://github.com/alexta69/metube/wiki/yt-dlp-options)。來源變更導致失敗時先查容器版本及[疑難排解](https://github.com/alexta69/metube/wiki)，官方會隨穩定版 yt-dlp 更新映像。

## 04. 實際應用情境

1. 將自己上傳的兩支教學片與字幕排進測試佇列，按影片識別碼比對檔名及字幕時間。
2. 把已授權的音訊課程放到獨立音檔資料夾，讓後續轉錄工具只讀該位置。
3. 先取一份清單的兩筆，核對來源、順序和檔名，再決定是否值得使用訂閱功能。

## 05. 安裝與使用方式

1. Windows 若已有 Docker Desktop，先建獨立且空白的下載資料夾，核對容器能否寫入。預設設定可能在啟動時調整目錄擁有者，不要直接掛載整個筆記庫。
2. 依[快速開始](https://github.com/alexta69/metube/blob/4ac327c2e70e6b3ffe3c5b8d6821eb13b99260ba/README.md#quick-start)使用 `ghcr.io/alexta69/metube`，將測試資料夾掛到 `/downloads`。僅本機使用可把連接埠綁為 `127.0.0.1:8081:8081`，開啟 `http://localhost:8081`。
3. 用一支自己的短片確認完成狀態、實際檔案和字幕，重啟容器後再看歷史是否保留。先確認這些條件再增加清單或訂閱。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [yt-dlp](yt-dlp--yt-dlp.md)|已有固定指令與後續轉錄腳本|不需額外服務，跨裝置操作須自行處理 |
| 瀏覽器手動下載原始檔|來源本來就提供下載且數量少|不用自架，難以統一排程、格式和命名 |

## 07. 綜合評價

**若經常跨裝置排隊下載，值得試。** 用同一份清單對照現有 yt-dlp 流程，確認檔名和字幕能沿用。若主要需求是摘要而非排隊，維持原本流程更省事。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **89** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/alexta69/metube/blob/4ac327c2e70e6b3ffe3c5b8d6821eb13b99260ba/README.md) · [專案快照 4ac327c](https://github.com/alexta69/metube/tree/4ac327c2e70e6b3ffe3c5b8d6821eb13b99260ba) · [回收藏首頁](../README.md)
