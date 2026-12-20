---
title: 3DCodeVerse
repository: gaoypeng/3dcodeverse
category: AI Agent & 大模型
tags: [框架與引擎, 讓代理製作並檢查可編輯的 3D 作品]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
research_level: A
research_status: completed
reviewed_commit: 55d00d059d6d57a71eae9b73eccb910e773d6166
tested: false
confidence: 中
score: 77
priority: P3
feature_count: 8
---

# 3DCodeVerse｜讓代理製作並檢查可編輯的 3D 作品

**77 / 100 · P3**　[官方專案](https://github.com/gaoypeng/3dcodeverse) · [回分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [創作類型與工具選擇](#創作類型與工具選擇)
- [規劃與建置](#規劃與建置)
- [尺寸與連接](#尺寸與連接)
- [多角度對照](#多角度對照)
- [機構與場景檢查](#機構與場景檢查)
- [圖形效果](#圖形效果)
- [獨立檢視與修正](#獨立檢視與修正)
- [研究資料](#研究資料)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/gaoypeng/3dcodeverse/blob/55d00d059d6d57a71eae9b73eccb910e773d6166/README.md) · [專案首頁](https://github.com/gaoypeng/3dcodeverse)  |
| 類型 | 3D 創作外掛與研究資料集 |
| 平台 | 安裝說明採 Bash。Windows 原生步驟未確認 |
| 費用 | 主代理的模型用量另計，反覆修正會增加消耗 |
| 中文 | 指令理解取決於代理，未確認有繁中介面 |
| 離線 | 建置與算圖可在本機，代理模型可能需連網 |
| 硬體 | Python 3.13 起，物件算圖需 Node 20.6 起與 Chrome。EGL 顯示加速可選 |
| 維護 | [外掛指南](https://github.com/gaoypeng/3dcodeverse/blob/55d00d059d6d57a71eae9b73eccb910e773d6166/harness/README.md)標示 0.0.15，舊 CLI 紀錄另由 flywheel 讀取 |

## 02. 專案介紹

這是 3D 程式化創作的研究專案，包含 3DCodeVerse Harness 與大型 3D 程式碼資料集。它讓 Agent 將目標拆解、呼叫 3D 工具，並根據執行與視覺結果迭代。

想做一張椅子，正面預覽可能已經很像參考圖，換個角度卻發現椅腳沒有接到座面。這套外掛讓代理留下建置結果、多視角圖與尺寸量測，可以指出哪兩個零件需要再接合。確認結構之後，仍能回到同一份作品改木材、椅背高度或相機角度。若需求只有一張靜態概念圖，這些額外步驟的效益就小得多。

## 03. 功能詳細介紹

### 創作類型與工具選擇

先區分靜態物件、可動物件、場景與圖形效果。前者可用 Blender、CadQuery 或 Three.js，可動機構使用 URDF 與 Blender，圖形效果則有 GLSL 與 Python OpenGL 路線。選定類型再確認環境。

### 規劃與建置

透過 `init` 建立任務，讓代理把尺寸、零件與相對位置列進計畫。用 `validate-plan` 檢查後再 `build`。若只說做一張桌子，很難判定比例對不對，最好先約定桌面高度和長寬。

### 尺寸與連接

`measure`、`check-contract`、`check-connectivity` 可配合斷面檢查。遇到外觀完整但懷疑零件漂浮的模型，先看尺寸和連接情況，再要求只修正缺口，以免整件重做。

### 多角度對照

要求輸出不同視角與合併檢視圖，必要時隔離單獨部件，再用 `compare-reference` 和參考資料對照。保存同一角度的前後版本，比兩張不同構圖的成品更容易看出改善。

### 機構與場景檢查

關節物件可做 `joint-sweep`，觀察轉動途中是否穿過其他零件。完整場景則用場景檢視與位置檢查找出桌腳浮空、道具重疊或鏡頭遮擋，兩者的驗收條件不同。

### 圖形效果

著色器和 OpenGL 畫面有各自的探測工具，`gl-frames` 可把效果拆成不同時間的影格。若光影只在移動途中突然跳動，保留相鄰兩格有助於重新描述問題。

### 獨立檢視與修正

`check` 執行對應作品類型的檢查，再由 `judge` 整理版本、評審材料與指令，讓新的評審代理檢視。看 `score` 時仍要對照實圖，尺寸正確不保證符合預期風格。

### 研究資料

[3DCodeVerse-2M](https://huggingface.co/datasets/3dcodeverse/3dcodeverse-2m)提供超過兩百萬組條件與程式配對，供研究訓練使用。單純要產生物件，先裝外掛即可，不必先取得整包資料。

## 04. 實際應用情境

1. 製作一把木椅，核對四腳落地、座面寬度和椅背接合。

2. 設計一個鉸鏈盒，將開合角度分段檢查，找出盒蓋穿過側板的位置。

3. 排列街道家具，從行人視角與俯視圖各看一次，確認動線未受阻。

## 05. 安裝與使用方式

依[安裝指南](https://github.com/gaoypeng/3dcodeverse/blob/55d00d059d6d57a71eae9b73eccb910e773d6166/harness/docs/INSTALL.md)準備 Bash、Python 與 Node，下載專案後在根目錄執行 `bash harness/setup.sh`。用 `python -m codeverse3d.doctor` 檢查環境，走 Blender 路線需 5.2 LTS，CadQuery 及 moderngl 依類型加裝。

以 Codex 為例，先 `codex plugin marketplace add .`，再 `codex plugin add 3dcodeverse@3dcodeverse`。在測試資料夾要求製作單椅，確認能看到多視角 PNG 和尺寸。即使用 Blender 建模，若沒有 Chrome 與 Node，物件 GLB 預覽仍可能無法輸出。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| Blender 手動建模 | 少量精修 | 直接掌握細節，要熟悉操作 |
| [MCP for Blender](ahujasid--mcp-for-blender.md) | 在既有場景調整物件 | 可沿用場景，另訂驗收條件 |
| 3DCodeVerse | 同一物件反覆建置和檢查 | 需維護多套環境 |

## 07. 綜合評價

**值得先看外掛展示，再用單件家具驗證。** 如果經常遇到作品看似完成、換角度就露出破綻，量測與多視角回饋最有價值。只改材質時沿用現有 Blender 工具即可。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 4 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **77** | **100** |

分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/gaoypeng/3dcodeverse/blob/55d00d059d6d57a71eae9b73eccb910e773d6166/README.md) · [更新紀錄](https://github.com/gaoypeng/3dcodeverse/commits/55d00d059d6d57a71eae9b73eccb910e773d6166/) · [查核版本 55d00d0](https://github.com/gaoypeng/3dcodeverse/tree/55d00d059d6d57a71eae9b73eccb910e773d6166) · 2026-12-19 · [返回收藏](../README.md)
