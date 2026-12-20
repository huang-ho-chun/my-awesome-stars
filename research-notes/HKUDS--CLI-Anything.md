---
title: "CLI-Anything"
repository: HKUDS/CLI-Anything
category: AI Agent & 大模型
tags: [桌面自動化, Agent 工具]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 34f519533bc175d2fe287ab8316b0dd99bb9cc43
tested: false
confidence: 中
feature_count: 7
score: 83
priority: P2
---

# CLI-Anything｜把重複的桌面操作變成可重跑的指令

**83 / 100 · P2 · ★★★★**　[官方專案](https://github.com/HKUDS/CLI-Anything) · [分類導覽](../dashboard/ai.md)

上手門檻 **中高** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [搜尋與查閱套件](#搜尋與查閱套件)
- [安裝與管理](#安裝與管理)
- [單次指令與結構化結果](#單次指令與結構化結果)
- [連續編輯](#連續編輯)
- [軟體預覽](#軟體預覽)
- [建立與擴充指令](#建立與擴充指令)
- [測試與操作說明](#測試與操作說明)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/README.md) · [發行頁](https://github.com/HKUDS/CLI-Anything/releases) |
| 類型 | 桌面自動化 |
| 平台 | Python 與各軟體支援的平台，Windows 需另核對執行檔與 shell 路徑 |
| 費用 | CLI-Hub 可直接取得，原軟體與生成代理另計 |
| 中文 | 指令為英文，中文檔名需分工具確認 |
| 離線 | 已裝的本機工具依原軟體能力運作，下載需網路 |
| 硬體 | 以實際處理圖片、影片或模型的原程式為準 |
| 維護 | 查核版本提交於 2026-09-22，可查[變更紀錄](https://github.com/HKUDS/CLI-Anything/commits/34f519533bc175d2fe287ab8316b0dd99bb9cc43/) |

## 02. 專案介紹

每週都要把同一批圖稿調整尺寸、加入底色並匯出，最費心的是確定每次都做了同樣的事。CLI-Anything 讓代理透過有名稱和參數的指令操作軟體。若社群已經做好介面，可以直接透過 CLI-Hub 找來試用。

另一條路是替尚未支援的軟體產生介面，這需要準備專案、代理和測試環境。只想用現成工具時，先查現有套件涵蓋哪些操作，尤其要確認最後能用原本的軟體重新開啟成品。能執行指令與能交付正確格式的檔案是兩個驗收點。

## 03. 功能詳細介紹

### 搜尋與查閱套件

在[套件目錄](https://hkuds.github.io/CLI-Anything/)或用 `cli-hub search image` 找影像工具。找到名稱後先執行 `cli-hub info gimp` 看需求，確認本機已有必要的軟體，再決定要不要安裝。

### 安裝與管理

`cli-hub install gimp` 取得介面，`cli-hub list` 可查看清單。需要更新時用 `cli-hub update` 搭配名稱。更新前留一份曾經成功的輸出，以便比較新舊結果。

### 單次指令與結構化結果

可用 `cli-anything-gimp --help` 找支援的動作，官方示例能建立指定寬高的專案，再加上純色背景。搭配 `--json` 取得結構化資料，可讓下一步按欄位判斷成功與否。

### 連續編輯

互動模式 REPL 能在一輪操作內接續編輯，適合先試出一組參數。若要改成排程批次作業，先檢查每次啟動是否需要指定工作檔，別把上一輪選取的圖層誤用到下一張。

### 軟體預覽

Blender、FreeCAD 等示例展示預覽與操作軌跡。可以先看鏡頭是否對準物件，再決定是否做完整算圖。不同介面提供的預覽能力有差異，請以個別工具說明為準。

### 建立與擴充指令

作者提供代理外掛產生新介面，也可用 `/cli-anything:refine` 限定補強方向，例如只加批次濾鏡。已有介面但少一個步驟時，先確認是否可用原軟體功能補足。

### 測試與操作說明

`:test` 和 `:validate` 分別用於執行測試與驗證介面，並可產生給代理使用的 SKILL.md。實際驗收時還應開啟成品，確認圖層和輸出格式都正確。

## 04. 實際應用情境

1. 海報換尺寸，先用一張圖比較輸出尺寸、文字裁切與原始圖層。
2. 3D 場景批次預覽，先固定相機和光源比較兩張縮圖。
3. 同一份資料做多個版本，保存指令和 JSON 結果以便重跑。

## 05. 安裝與使用方式

1. 在獨立 Python 環境依文件執行 `pip install cli-anything-hub`。
2. 用 `cli-hub search image` 和 `cli-hub info gimp` 查需求，系統已有 GIMP 再裝對應介面。
3. 用 `cli-anything-gimp --help` 確認路徑，拿副本做一次輸出，在原程式核對畫布與圖層。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 原軟體巨集|固定流程|只要學一套，但跨軟體要重做 |
| GUI 操作代理|偶爾用到的選單|視窗位置與畫面變化可能影響重現 |

## 07. 綜合評價

**先查有沒有合用的現成介面。** 若最常重複的步驟已涵蓋，值得試一組圖。若要自己生成整套介面，單次編輯通常直接用原軟體比較快。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **83** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/README.md) · [專案快照 34f5195](https://github.com/HKUDS/CLI-Anything/tree/34f519533bc175d2fe287ab8316b0dd99bb9cc43) · [回收藏首頁](../README.md)
