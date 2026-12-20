---
title: JoyAI-Image
repository: jd-opensource/JoyAI-Image
category: AI Agent & 大模型
tags: [多模態, 用文字控制畫面中的物件和鏡位]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
research_level: A
research_status: completed
reviewed_commit: 0dc5673f3a124d8a064f06daecc4300a4eb76b98
tested: false
confidence: 中
score: 68
priority: P4
feature_count: 8
---

# JoyAI-Image｜用文字控制畫面中的物件和鏡位

**68 / 100 · P4**　[官方專案](https://github.com/jd-opensource/JoyAI-Image) · [回分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [圖片理解](#圖片理解)
- [文字生圖](#文字生圖)
- [單張指令編輯](#單張指令編輯)
- [移動與旋轉](#移動與旋轉)
- [鏡位與多視角](#鏡位與多視角)
- [多圖合成](#多圖合成)
- [長文字與版面](#長文字與版面)
- [推論參數](#推論參數)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/jd-opensource/JoyAI-Image/blob/0dc5673f3a124d8a064f06daecc4300a4eb76b98/README.md) · [專案首頁](https://github.com/jd-opensource/JoyAI-Image)  |
| 類型 | 圖片理解、生成與編輯模型 |
| 平台 | Python 3.10 以上及 CUDA 環境 |
| 費用 | 自備算力和權重空間，遠端 GPU 另計 |
| 中文 | 長文字展示不保證繁中字形正確 |
| 離線 | 需先取得模型與核心依賴，斷網未驗證 |
| 硬體 | 需要 CUDA GPU，記憶體需求依模型設定 |
| 維護 | [Model Zoo](https://github.com/jd-opensource/JoyAI-Image/blob/0dc5673f3a124d8a064f06daecc4300a4eb76b98/README.md)列出 Und、Edit、Edit-Plus，蒸餾版仍標為待釋出 |

## 02. 專案介紹

這是面向影像理解、文字生成圖片與依文字修改圖片的模型及推論專案，不是免安裝的線上修圖服務。README 提供模型權重、能力展示與 Python 推論方式。

要畫一組產品示意圖時，往往只想把杯子向右移、把把手轉向正面，或換一個角度看看背後的結構。這裡把辨認畫面、描述變動和產生另一張圖結合起來，方便用同一組參考圖比較不同指令的效果。

開始前要區分理解、單圖編輯和多圖合成的下載項目。模型補出的背面細節未必符合實物，若是尺寸或裝配要求嚴格的設計，仍要用工程圖或實物確認。

## 03. 功能詳細介紹

### 圖片理解

JoyAI-Image-Und 可用來問物件位於何處、彼此有什麼關係。先準備一張有明確前後順序的桌面照片，確認模型認得想改的主體，避免將後續錯誤全部歸咎於修圖。

### 文字生圖

官方 `inference.py` 可省略 `--image` 以文字產圖。先描述主體數量、位置、背景和用途，再固定隨機種子比較兩種構圖。若有排版需求，先核對留白與字形。

### 單張指令編輯

提供輸入圖片與 `--prompt` 描述局部改動，例如將盤子改成藍色。把材質、陰影和盤外背景分開檢查，確定改色沒有同時改掉其他物品。

### 移動與旋轉

空間編輯指南分別示範物件移位和旋轉。以桌上的盒子為例，先保持相機不動只改盒子朝向，核對底面是否仍接觸桌面，再嘗試移動位置。

### 鏡位與多視角

要求改變觀察方向，對照同一物件在不同視角的輪廓與遮擋。適合做構圖探索，但不同角度的二維圖片不一定能還原成幾何一致的 3D 模型。

### 多圖合成

[Edit-Plus](https://huggingface.co/jdopensource/JoyAI-Image-Edit-Plus-Diffusers)支援跨圖片合成和共同編輯。先指定哪張圖提供主體、哪張提供環境，再查看主體比例和光源方向能否互相配合。

### 長文字與版面

展示包含多行文字和排版。試作海報時把指定標題、內文與數字另外留成純文字，逐字檢查是否漏字或錯排。需要完全精確時可只做背景，另用編輯器排字。

### 推論參數

命令列可調 `--steps`、`--guidance-scale`、`--basesize` 與 `--seed`，另有 Diffusers 路線。先用相同圖片與種子只改一個值，記錄時間、用量和畫面差異。

## 04. 實際應用情境

1. 把同一個杯子換三種顏色，比對商標與輪廓是否保持。

2. 從兩張道具照規劃桌面構圖，檢查陰影是否合理。

3. 製作繁中活動海報草稿，挑出所有需要重新排字的地方。

## 05. 安裝與使用方式

先看[編輯模型](https://huggingface.co/jdopensource/JoyAI-Image-Edit)的範例，再依 README 建立 Python 3.10 環境，下載專案後於根目錄執行 `pip install -e .`。首次載入 Flash Attention 3 時需下載預建元件。

備妥權重後以 `python inference.py --ckpt-root 模型目錄 --prompt "Turn the plate blue" --image test_images/test_1.jpg --output outputs/result.png --seed 123` 嘗試官方案例。驗收時同時對照盤子和背景。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| 一般修圖工具 | 精準上色或排字 | 手動選取，不必架模型 |
| JoyAI-Image | 反覆探索空間變化 | CUDA 和多份權重 |
| Blender | 多角度幾何必須一致 | 建模時間較長 |

## 07. 綜合評價

**有能使用的 CUDA 環境再試單圖編輯。** 最值得比較的是移位後其他物件保留多少。偶爾改一個標題或顏色，手動修圖容易控制。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 21 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 9 | 15 |
| 操作便利 | 4 | 10 |
| 使用成本 | 5 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **68** | **100** |

分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/jd-opensource/JoyAI-Image/blob/0dc5673f3a124d8a064f06daecc4300a4eb76b98/README.md) · [更新紀錄](https://github.com/jd-opensource/JoyAI-Image/commits/0dc5673f3a124d8a064f06daecc4300a4eb76b98/) · [查核版本 0dc5673](https://github.com/jd-opensource/JoyAI-Image/tree/0dc5673f3a124d8a064f06daecc4300a4eb76b98) · 2026-12-19 · [返回收藏](../README.md)
