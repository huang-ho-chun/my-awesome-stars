---
title: "Blender Skills"
repository: arjun988/blender-skills
category: AI Agent & 大模型
tags: [Agent Skills, 用專門技能安排模型到遊戲匯出]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 7b6c2b12b00c9774d4e504f785db32ce9761f250
tested: false
feature_count: 10
research_level: A
research_status: completed
score: 89
priority: P2
confidence: 中
---

# Blender Skills｜用專門技能安排模型到遊戲匯出

**89 / 100 · P2**　[官方專案](https://github.com/arjun988/blender-skills) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [導演與技能分配](#導演與技能分配)
- [建模與模組化](#建模與模組化)
- [角色與生物](#角色與生物)
- [材質和貼圖](#材質和貼圖)
- [程序建模與佈景](#程序建模與佈景)
- [攝影與合成](#攝影與合成)
- [動畫和模擬](#動畫和模擬)
- [方向與風格](#方向與風格)
- [外部模型和參考圖](#外部模型和參考圖)
- [最佳化與引擎匯出](#最佳化與引擎匯出)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/README.md) · [下載快照](https://github.com/arjun988/blender-skills/archive/7b6c2b12b00c9774d4e504f785db32ce9761f250.zip) |
| 類型 | 3D 製作技能套件 |
| 平台 | Cursor、Claude Code、Kiro、Codex 搭配 Blender MCP |
| 費用 | 模型、線上生成與算圖服務視方案計費 |
| 中文 | 英文指引，需核對材質名稱與單位 |
| 離線 | 本機場景可運作，外部生成需網路 |
| 硬體 | 依 Blender 版本、幾何量與算圖引擎 |
| 維護 | [查核版本 7b6c2b1](https://github.com/arjun988/blender-skills/tree/7b6c2b12b00c9774d4e504f785db32ce9761f250) · [歷史紀錄](https://github.com/arjun988/blender-skills/commits/7b6c2b12b00c9774d4e504f785db32ce9761f250/)，未推定發版週期 |

## 02. 專案介紹

這是為 Blender 工作流程整理的 Agent Skills 集合。README 列出建模、材質、燈光、場景、最佳化與輸出等專業技能，並以 `blender-director` 將需求導向不同技能。它支援 Cursor、Claude Code、Kiro 與 Codex。要讓 Agent 實際操作 Blender，還需連接 Blender MCP。

例如要做一個能在遊戲中走動觀看的街角，可以先鎖定人行道寬度、相機高度和一棟主建築，確認比例後再逐步增加材質、路燈與植栽。這能提早看出路線是否通暢，避免把時間耗在最後會被遮住的細節。

## 03. 功能詳細介紹

### 導演與技能分配

查核版標示 1.3.0、95 項技能，可從 [blender-director](https://github.com/arjun988/blender-skills/tree/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/blender-director) 協調。把用途、尺寸與目標格式寫清楚，例如只做近景道具，與要匯入手機遊戲的場景會分配不同工作。

### 建模與模組化

硬表面、道具、車輛、環境、植被與角色各有指引。規劃街道時，先用簡單形體確定尺度，再把牆面、窗戶與路緣做成可重用模組，檢查接合時是否有縫隙。

### 角色與生物

角色原型、雕刻、重新拓樸、毛髮與服裝可分開處理。若角色要動，先決定肩、肘和膝蓋需要的活動幅度，再用測試姿勢確認表面沒有明顯塌陷。

### 材質和貼圖

依序處理 UV、材質、貼圖和外觀測試。讓同一顆球和一片牆使用相同材質，換兩種光源觀察紋理密度、接縫和反射，區分問題出在幾何或光照。

### 程序建模與佈景

用幾何節點、場景組裝和細部裝飾控制大量重複物件。建立樹列前先指定可用區域、間隔與保留通道，再從玩家視角確認植栽沒有擋住入口。

### 攝影與合成

鏡頭、燈光、渲染和合成分階段處理。比對參考圖時，固定相機角度與焦距，先看輪廓和陰影，再調整景深與色彩，避免後製掩蓋比例誤差。

### 動畫和模擬

骨架、動畫、物理、布料與視覺特效可用在同一場景。先驗收起始、接觸與結束三個姿勢，再加衣物擺動和粒子，避免角色碰撞尚未修好就反覆重算。

### 方向與風格

提供低多邊形、寫實、動漫、像素、恐怖與多種世界氛圍，也有依遊戲類型選擇的設計指引。可先限定一個主風格，再核對材質、輪廓和色彩是否一致。

### 外部模型和參考圖

[Meshy 流程](https://github.com/arjun988/blender-skills/tree/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/meshy-3d) 需要外部服務。生成後仍要核對尺寸、拓樸與貼圖。若要對照指定視角，另有參考圖比對流程，需保留原始鏡位和版本。

### 最佳化與引擎匯出

從資產最佳化、遠近細節層級、碰撞代理到 Unity、Unreal、Godot 匯出，依目標選用。最後應在引擎實際走一次，核對軸向、比例、材質、門口碰撞與遠處切換。

## 04. 實際應用情境

1. 室內走道先看尺度，再加家具與碰撞。
2. 角色揮手先測骨架，再檢查袖口穿模。
3. 同一台車做近景與遠景版本，在引擎觀察切換。

## 05. 安裝與使用方式

1. 先讀 [Blender MCP 設定](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/docs/BLENDER_MCP_SETUP.md)，準備 uv 和附加元件，開啟 Blender 的側欄連線。
2. 下載快照，把所需的 [.claude/skills](https://github.com/arjun988/blender-skills/tree/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills) 內各個技能目錄複製到宿主對應位置。Windows Cursor 使用 `.cursor/skills`，避免覆寫同名設定。
3. 重開助理，先讀取測試場景。若能列出物件，再在副本新增指定尺寸的立方體，確認其他物件與相機未變動。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Blender Skills | 跨建模和匯出的整段製作 | 須維護技能與連線 |
| 單用 Blender MCP | 明確的單一修改 | 需要自己安排驗收 |
| Blender 介面 | 精確手動調整 | 操作時間較長 |

## 07. 綜合評價

**值得用一個小場景試做。** 若技能能讓比例、材質與匯出檢查連得起來，便適合擴充到正式專案。畫面美感和引擎操作應分開驗收。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **89** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/README.md) · [版本 7b6c2b1](https://github.com/arjun988/blender-skills/tree/7b6c2b12b00c9774d4e504f785db32ce9761f250) · 查核於 2026-12-19，未安裝或執行。
