---
title: "Modern Web Guidance"
repository: GoogleChrome/modern-web-guidance
category: AI Agent & 大模型
tags: [Agent Skills, 查瀏覽器支援與替代做法]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: f86bda736bdb4cf7391e097b74adb0c2c8b700d0
tested: false
feature_count: 7
research_level: A
research_status: completed
score: 86
priority: P2
confidence: 中
---

# Modern Web Guidance｜查瀏覽器支援與替代做法

**86 / 100 · P2**　[官方專案](https://github.com/GoogleChrome/modern-web-guidance) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [自然語言搜尋](#自然語言搜尋)
- [指定指南](#指定指南)
- [舊模式盤點](#舊模式盤點)
- [版面和文件語意](#版面和文件語意)
- [平台介面](#平台介面)
- [漸進增強](#漸進增強)
- [實驗功能設定](#實驗功能設定)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md) · [下載快照](https://github.com/GoogleChrome/modern-web-guidance/archive/f86bda736bdb4cf7391e097b74adb0c2c8b700d0.zip) |
| 類型 | 網頁平台指引與 CLI |
| 平台 | Node.js 22 以上，使用 npx |
| 費用 | 可直接查指引，模型用量另計 |
| 中文 | 官方教材以英文為主 |
| 離線 | 首次下載與即時相容資料需網路 |
| 硬體 | 未列顯示卡需求 |
| 維護 | [查核版本 f86bda7](https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0) · [歷史紀錄](https://github.com/GoogleChrome/modern-web-guidance/commits/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/)，未推定發版週期 |

## 02. 專案介紹

Modern Web Guidance 是提供給 Coding Agent 的現代網頁開發指引與命令列工具。README 說明它涵蓋瀏覽器 API、CSS 佈局、效能、表單、無障礙及相容性等主題。Agent 可依任務搜尋並取回特定指南，而不是把整套材料放進對話。專案另提供 Chrome 擴充功能開發的 Skill 套件。

以一個對話框為例，動畫消失頂多少了視覺效果，關閉按鈕不能用卻會讓整個流程卡住。可以先找出支援範圍，再決定哪些裝飾能省略、哪些操作要保留替代入口。

## 03. 功能詳細介紹

### 自然語言搜尋

`search` 用任務描述找合適的指南。若不記得 CSS 屬性名稱，可以輸入想讓對話框背景淡出的效果，再按搜尋結果選取與目前問題最接近的文件。

### 指定指南

`retrieve` 依識別碼取得內容，例如 `animate-to-from-top-layer`。將同一識別碼留在設計紀錄裡，其他人接手時就能核對相同的說明和限制。

### 舊模式盤點

`legacy-scan` 針對指定專案找出可以現代化的模式。結果是候選清單，應先核對實際使用者的瀏覽器與原本保留相容做法的原因，再決定是否修改。

### 版面和文件語意

查核版列出 150 個 CSS 與版面項目、39 個 HTML 與 DOM 項目。可以從表單、焦點、彈窗與窄螢幕排列切入，分別檢查使用鍵盤和觸控操作的結果。

### 平台介面

JavaScript 與 API 類列出 95 個項目。查資料傳送、頁面生命週期等能力時，特別留意文件列出的大小上限、平台差異與瀏覽器行為，避免把展示範例直接套到所有裝置。

### 漸進增強

透過 Baseline 相容資訊區分哪些功能可以讓舊版瀏覽器忽略，哪些應加上替代方式。對重要操作優先考慮小範圍相容處理或按需載入，減少所有人都要下載的額外內容。

### 實驗功能設定

搜尋仍可能看見 Origin Trial 或尚在變動的特性，取回完整指南有額外限制。專案可在 `.mwgrc` 分別管理 `allowOriginTrials` 和 `allowVolatileFeatures`，先確認展示與正式環境的使用範圍。

## 04. 實際應用情境

1. 替彈窗查動畫支援，關閉動畫仍要能退出。
2. 表單加入鍵盤操作測試，確認焦點順序。
3. 盤點既有相容處理，列出仍須支援的瀏覽器。

## 05. 安裝與使用方式

1. Windows 終端機先確認 `node --version` 至少為 22。
2. 用 `npx modern-web-guidance@latest search "animate a dialog modal backdrop"` 搜尋，再以 `npx modern-web-guidance@latest retrieve "animate-to-from-top-layer"` 讀指南。
3. 需要長期使用再執行 `npx modern-web-guidance@latest install`。既有專案可從根目錄用 `npx modern-web-guidance@latest legacy-scan .` 盤點，最後在目標瀏覽器測試。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Modern Web Guidance | 把平台知識帶到助理 | 仍需裝置實測 |
| MDN | 精查單一 API | 要自己串起多項說明 |
| 瀏覽器開發者工具 | 重現實際問題 | 無法代替跨平台查證 |

## 07. 綜合評價

**適合在介面準備支援多種瀏覽器時使用。** 只有單張靜態頁時，直接查 [MDN](https://developer.mozilla.org/) 或[官方指南](https://developer.chrome.com/docs/modern-web-guidance) 就夠。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **86** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/GoogleChrome/modern-web-guidance/blob/f86bda736bdb4cf7391e097b74adb0c2c8b700d0/README.md) · [版本 f86bda7](https://github.com/GoogleChrome/modern-web-guidance/tree/f86bda736bdb4cf7391e097b74adb0c2c8b700d0) · 查核於 2026-12-19，未安裝或執行。
