---
title: "Elephant Goldfish Model"
repository: google/elephant-goldfish-model
category: AI Agent & 大模型
tags: [Agent Skills, 以獨立審查補齊規格]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 15c1636b749f143a81c4b63d0b2ab32ef4ee7829
tested: false
feature_count: 7
research_level: A
research_status: completed
score: 82
priority: P2
confidence: 中
---

# Elephant Goldfish Model｜以獨立審查補齊規格

**82 / 100 · P2**　[官方專案](https://github.com/google/elephant-goldfish-model) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [選擇與接續流程](#選擇與接續流程)
- [構想簡報](#構想簡報)
- [規格起草](#規格起草)
- [獨立審查](#獨立審查)
- [專項複查](#專項複查)
- [處理分歧](#處理分歧)
- [既有專案與精簡流程](#既有專案與精簡流程)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/google/elephant-goldfish-model/blob/15c1636b749f143a81c4b63d0b2ab32ef4ee7829/README.md) · [下載快照](https://github.com/google/elephant-goldfish-model/archive/15c1636b749f143a81c4b63d0b2ab32ef4ee7829.zip) |
| 類型 | 規格設計與審閱技能 |
| 平台 | ChatGPT、Codex、Claude Code、Antigravity 等，能力依宿主 |
| 費用 | 多輪審查會增加模型用量 |
| 中文 | 英文文件，可要求繁中規格 |
| 離線 | 多代理執行依宿主 |
| 硬體 | 無固定 GPU 門檻 |
| 維護 | [查核版本 15c1636](https://github.com/google/elephant-goldfish-model/tree/15c1636b749f143a81c4b63d0b2ab32ef4ee7829) · [歷史紀錄](https://github.com/google/elephant-goldfish-model/commits/15c1636b749f143a81c4b63d0b2ab32ef4ee7829/)，未推定發版週期 |

## 02. 專案介紹

這是軟體設計與規格審查的 Agent Skills。『Elephant』掌握專案脈絡並起草方案，『Goldfish』從新對話視角審閱資料與草稿，找出沒有寫清楚的假設。最終取捨仍由使用者決定。規劃測試系統、環境部署或需跨模組修改時，可用它把需求與限制寫清楚，減少進入實作後才發現缺口。小型且明確的修正未必需要完整流程。

例如需求只寫「失敗後自動重試」，熟悉系統的人可能知道上限，第一次看到文件的人卻不清楚何時停止、要不要重新發信、誰會收到通知。獨立審查的價值就在把這些假設找出來，交給需求方決定後補入驗收條件。

## 03. 功能詳細介紹

### 選擇與接續流程

透過 `/egm` 交代目標和現有文件，讓入口判斷該從構想、起草或審閱開始。已有一份完整提案時，可直接指定需要檢查的章節，不用重新腦力激盪。

### 構想簡報

Brainstorm 協助把模糊要求變成能討論的問題。若提案是要增加按鈕，可先說明使用者卡在哪一步，再比較修改既有頁面與新增入口的代價。

### 規格起草

Draft 將提案與現有筆記整理成設計稿。提供預期行為、限制與例外情況，要求把目前還沒有共識的內容留為開放問題，避免混入已決定的項目。

### 獨立審查

Review 用新的代理視角分五個階段看設計。審閱者不依賴前面討論形成的默契，可特別要求找出無法單靠規格決定的錯誤處理、資料保存和完成條件。

### 專項複查

Review loop 可指定審查群組聚焦單一任務。調整報表格式時，可請一組看閱讀需求，另一組看舊檔相容性，最後把意見合併成具體的待決問題。

### 處理分歧

Resolve 用來逐項處理審查結果。為每個議題留下接受、調整或暫緩的理由，再把已同意的部分寫回設計稿。團隊往後能查到當初為何做這項決定。

### 既有專案與精簡流程

Bootstrap 可補建或更新文件，Drift report 比較既有文件與實際專案，兩者都需要適當的讀取範圍。小型規格修訂可改用 Lite，只討論受影響的行為。

## 04. 實際應用情境

1. 批次失敗時釐清重試上限。
2. 報表改欄名時請另一位審閱者挑出舊格式問題。
3. 規劃同步功能時將尚未決定的刪除規則獨立列出。

## 05. 安裝與使用方式

1. 先查[各宿主安裝表](https://github.com/google/elephant-goldfish-model/blob/15c1636b749f143a81c4b63d0b2ab32ef4ee7829/docs/harnesses.md)，核對能否開獨立審閱者。
2. Codex CLI 可依序用 `codex plugin marketplace add google/elephant-goldfish-model` 和 `codex plugin add egm@egm`，再開始新對話。
3. 用已有草稿跑一次審查，要求先列問題。確認每條意見都能對回草稿位置與可判斷的後果。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| EGM | 需求多且跨人交接 | 多輪模型成本 |
| 另開對話 | 草稿短且只有一兩個問題 | 手動提供背景 |
| 人工評審 | 需要決定責任與期限 | 得安排時間 |

## 07. 綜合評價

**適合拿一份曾被誤讀的規格試跑。** 若獨立審查能找出當年漏掉的條件才值得常用。措辭調整或小錯字可直接修改。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **82** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/google/elephant-goldfish-model/blob/15c1636b749f143a81c4b63d0b2ab32ef4ee7829/README.md) · [版本 15c1636](https://github.com/google/elephant-goldfish-model/tree/15c1636b749f143a81c4b63d0b2ab32ef4ee7829) · 查核於 2026-12-19，未安裝或執行。
