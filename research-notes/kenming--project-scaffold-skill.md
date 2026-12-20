---
title: "Project Scaffold"
repository: kenming/project-scaffold-skill
category: AI Agent & 大模型
tags: [Agent Skills, 先預覽再建立專案文件骨架]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1
tested: false
feature_count: 6
research_level: A
research_status: completed
score: 87
priority: P2
confidence: 中
---

# Project Scaffold｜先預覽再建立專案文件骨架

**87 / 100 · P2**　[官方專案](https://github.com/kenming/project-scaffold-skill) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [模擬預覽](#模擬預覽)
- [目錄調整](#目錄調整)
- [主規則入口](#主規則入口)
- [分項規則](#分項規則)
- [研究和交接](#研究和交接)
- [衝突處理](#衝突處理)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/kenming/project-scaffold-skill/blob/e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1/README.md) · [下載快照](https://github.com/kenming/project-scaffold-skill/archive/e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1.zip) |
| 類型 | 文件與規則目錄產生器 |
| 平台 | 可操作檔案的 Agent，產生檔案需 Node.js 24 以上 |
| 費用 | 一般使用免安裝額外 npm 相依套件，模型另計 |
| 中文 | 沿用對話語言，保留指定名稱 |
| 離線 | 本機生成，對話依宿主 |
| 硬體 | 未列硬體門檻 |
| 維護 | [查核版本 e3aa9eb](https://github.com/kenming/project-scaffold-skill/tree/e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1) · [歷史紀錄](https://github.com/kenming/project-scaffold-skill/commits/e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1/)，未推定發版週期 |

## 02. 專案介紹

Project Scaffold 是一個協助開發者和 AI Agent **預覽、調整並建立專案規範與文件骨架**的 Agent Skill。你先描述想要的結構，它會顯示附用途註解的目錄樹。調整並確認後，才建立選定的檔案與目錄。

以新的學習筆記專案為例，先把教材快照、整理稿、查核紀錄和交接文件分開，後續每次更新就知道該找哪份依據。若已經有固定的目錄命名，可以在預覽時沿用，不必讓工具一次產生整套預設結構。

## 03. 功能詳細介紹

### 模擬預覽

尚未決定要採用哪些目錄時，明確指定只模擬、不寫入。畫面會列出每層用途，模擬中的確認也不會變成正式建立檔案的授權。

### 目錄調整

可以新增、刪除、改名或移動預定項目。改動父目錄時子項也跟著移動，缺少用途或要求不明才需補充。從預覽移除一項不會刪掉原本存在的資料。

### 主規則入口

可選 AGENTS.md、CLAUDE.md 或自訂檔名，整理先想清楚、保持簡單、限定修改範圍和驗證結果等原則。自訂名稱要先確認宿主是否會自動讀取。

### 分項規則

`.agent-rules` 可分開保存技術選擇、結構、進度與驗證原則。表單提供用途和待補章節，實際專案的測試條件與操作說明仍要自行決定。

### 研究和交接

`docs` 預設涵蓋需求、研究、架構、開發紀錄、交接與指南。可只保留研究與交接資料夾，讓原始證據和本次要接續的工作各有固定位置。

### 衝突處理

確認後才會啟動產生程序。相同內容會略過，不同內容會列為衝突，無強制覆蓋選項。若中途失敗，已建立的部分不會自動回復，應先查清楚完成清單再重跑。

## 04. 實際應用情境

1. 研究庫保留原文和整理稿兩層。
2. 小型自動化加入執行記錄及交接目錄。
3. 有現成規則的專案先用副本驗證衝突行為。

## 05. 安裝與使用方式

1. 先附上 [SKILL.md](https://github.com/kenming/project-scaffold-skill/blob/e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1/skills/project-scaffold/SKILL.md)，確保整個技能資料夾可讀，要求只模擬。
2. 選一個空白測試位置，調整用途和名稱。正式生成前檢查 `node --version` 至少為 24。
3. 確認目錄後建立一次，再檢查哪些是空目錄、哪些是規則檔。用相同設定重跑時核對既有相同內容是否被略過。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Project Scaffold | 需協商目錄與規則 | 生成依賴 Node.js |
| 複製範本 | 結構固定 | 須清掉上次專案資訊 |
| 手動新增 | 只要兩個資料夾 | 沒有統一預覽 |

## 07. 綜合評價

**下次建立研究專案時可先用模擬模式。** 預覽最有用的地方是先講清楚每份文件由誰補、何時會用到。只需要一頁筆記時不必另建骨架。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **87** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/kenming/project-scaffold-skill/blob/e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1/README.md) · [版本 e3aa9eb](https://github.com/kenming/project-scaffold-skill/tree/e3aa9eb2d3200e3bcd7ce4858da94a7527c97ed1) · 查核於 2026-12-19，未安裝或執行。
