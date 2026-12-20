---
title: "Holo Card Studio｜製作可翻轉的全息卡與雙圖光柵卡"
repository: EverettFish/holo-card-studio
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: cce97187874f8aac53ab8374ed1d4decaa6c0116
tested: false
feature_count: 7
score: 80
priority: P2
confidence: 中
---

# Holo Card Studio｜製作可翻轉的全息卡與雙圖光柵卡

**80 / 100 · P2**　[官方專案](https://github.com/EverettFish/holo-card-studio) · [設計導覽](../dashboard/design.md) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [四層素材](#四層素材)
- [材質與視差](#材質與視差)
- [雙圖光柵](#雙圖光柵)
- [工程與渲染](#工程與渲染)
- [操作與驗收](#操作與驗收)
- [環境與重跑](#環境與重跑)
- [分享與展廳](#分享與展廳)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/EverettFish/holo-card-studio/blob/cce97187874f8aac53ab8374ed1d4decaa6c0116/README.md) · [版本快照](https://github.com/EverettFish/holo-card-studio/tree/cce97187874f8aac53ab8374ed1d4decaa6c0116) |
| 類型 | 卡片製作與展示技能 |
| 平台 | Codex、Blender、Three.js 瀏覽器 |
| 費用 | 生圖工具與運算另計 |
| 中文 | 可指定中文字型，Blender 預設簡中 |
| 離線 | 首次取得依賴需網路 |
| 硬體 | Python 3、Pillow、Node.js、npm、Blender |
| 維護 | [查核版本 cce9718](https://github.com/EverettFish/holo-card-studio/commit/cce97187874f8aac53ab8374ed1d4decaa6c0116) · [更新紀錄](https://github.com/EverettFish/holo-card-studio/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

想把一張寵物照做成可以拖曳轉動的紀念卡，可以先決定要看見前後景深差，還是希望轉到某個角度時換成另一張完整畫面。前者用分層的全息效果，後者需要兩幅構圖和主體位置能對齊的卡面。

工作完成後會留下能修改的 Blender 場景、素材、設定和瀏覽器展示頁。要換名字或編號時可以只改文字與設定，再重新輸出。適合想保留製作檔的系列創作。若只是傳送一張靜態賀卡，準備分層、安裝依賴與檢查手機操作的時間可能超過需要。

## 03. 功能詳細介紹

### 四層素材

背景向後退、主體略往前，線稿定義發光輪廓，文字固定在表面。分開準備可避免卡片轉動時字也偏移。先用高對比背景檢查邊緣，看看主體移動後有沒有露出原圖缺口。

### 材質與視差

調整主體大小和深度，再看背景位移。雷射條紋可換角度、密度和扭曲程度，線稿可調遮罩及發光強度，星點則可改尺度與變化。用同一個斜角逐項調整，才看得出哪個效果遮住文字。

### 雙圖光柵

使用 `lenticular` 模式，準備 image_a.png、image_b.png 與 text.png。兩張圖隨角度切換，適合白天與夜晚兩個版本。先固定主角比例、服裝和鏡位，再變化光線，以免轉換時產生跳動感。

### 工程與渲染

card.blend 可以繼續調整燈光與材質，card-config.json 保存名稱、編號與模式。雙圖版本會交付正面與傾斜渲染、GLB 和驗證報告。網頁與離線畫面的色澤、光暈和背面裝飾可能不同。

### 操作與驗收

在瀏覽器用滑鼠拖曳、翻面並調整材質與景深。手機要測觸控和文字是否被裁切。可參照[驗收說明](https://github.com/EverettFish/holo-card-studio/blob/cce97187874f8aac53ab8374ed1d4decaa6c0116/references/verification.md)，把正面、斜視與翻面的檢查分開記錄。

### 環境與重跑

流程優先使用既有 Blender，亦可用 `--blender` 指定位置。缺少時會取得官方便攜版並核對檔案，設定留在專案內。只檢查部分流程可選 `--skip-render` 或 `--skip-npm`，後者需已備妥網頁依賴。

### 分享與展廳

打包技能的 ZIP 只收指定文字檔，成品需另外保存。系列作品可以每張卡放一個目錄，再依[展廳規格](https://github.com/EverettFish/holo-card-studio/blob/cce97187874f8aac53ab8374ed1d4decaa6c0116/references/gallery-distribution.md)整理人物、主題與稀有度。配套展廳專案須另獲存取權。

## 04. 實際應用情境

1. 寵物紀念卡先用單張參考圖分層，檢查耳朵邊緣。
2. 雙圖季節卡用同一棵樹比較春夏切換。
3. 活動卡用不同編號複用設計，抽查字型與反光。

## 05. 安裝與使用方式

1. 將完整技能目錄放入 `~/.codex/skills/holo-card-studio/`，確認 Python、Pillow、npm 可用。
2. 請助理先列素材與規格，在測試資料夾準備設定後選 `--mode holographic` 或 `--mode lenticular`。
3. 依[專案說明](https://github.com/EverettFish/holo-card-studio/blob/cce97187874f8aac53ab8374ed1d4decaa6c0116/README.md)產生本機預覽，對照靜態圖與手機拖曳，最後確認工程可重新開啟。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 平面排版|只印卡片|沒有角度切換 |
| 此技能|需要互動展示與工程|須整理圖層和環境 |
| 手動 Blender|要特製鏡頭或燈光|製作時間長 |

## 07. 綜合評價

**適合先做單張可修改的卡。** 若重開工程能替換文字且網頁角度切換順暢，再考慮系列化。多卡展廳不能直接當成免費附送的部署功能。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **80** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/EverettFish/holo-card-studio/blob/cce97187874f8aac53ab8374ed1d4decaa6c0116/README.md) · [版本 cce9718](https://github.com/EverettFish/holo-card-studio/tree/cce97187874f8aac53ab8374ed1d4decaa6c0116) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
