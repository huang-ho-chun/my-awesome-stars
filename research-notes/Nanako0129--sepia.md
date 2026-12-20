---
title: "Sepia｜用不同改稿幅度處理故事、技術文章和工作文件"
repository: Nanako0129/sepia
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: c2d7c3d47bd5e4ab6bde0bcf78edd8a02526ef37
tested: false
feature_count: 6
score: 82
priority: P2
confidence: 中
---

# Sepia｜用不同改稿幅度處理故事、技術文章和工作文件

**82 / 100 · P2**　[官方專案](https://github.com/Nanako0129/sepia) · [分類導覽](../dashboard/ai.md)

上手門檻 **低** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [寫作與自動選擇](#寫作與自動選擇)
- [只做診斷](#只做診斷)
- [局部或整篇改寫](#局部或整篇改寫)
- [小說三輪修訂](#小說三輪修訂)
- [專業文件](#專業文件)
- [中文節奏](#中文節奏)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/Nanako0129/sepia/blob/c2d7c3d47bd5e4ab6bde0bcf78edd8a02526ef37/README.md) · [版本快照](https://github.com/Nanako0129/sepia/tree/c2d7c3d47bd5e4ab6bde0bcf78edd8a02526ef37) |
| 類型 | 寫作與編輯技能 |
| 平台 | Claude Code、Codex、Grok Build、Antigravity、QwenPaw |
| 費用 | 依文字模型計費 |
| 中文 | 有中文節奏檢查，台灣用語另確認 |
| 離線 | 規則可本機查閱，生成依模型 |
| 硬體 | Skills CLI 方式需要 npx |
| 維護 | [查核版本 c2d7c3d](https://github.com/Nanako0129/sepia/commit/c2d7c3d47bd5e4ab6bde0bcf78edd8a02526ef37) · [更新紀錄](https://github.com/Nanako0129/sepia/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

同一段原稿可能只需要移除贅字，也可能從一開始就放錯重點。Sepia 讓使用者先選擇要診斷、局部修訂，還是依原始事實重新組織文章。把這幾種工作分開，可以避免只是詢問文章哪裡不清楚，結果卻收到一篇失去原來語氣的新稿。

工作文件和故事各有不同要求。更新公告要讓讀者先知道影響，事後檢討要交代時間和處置，小說則需要檢視觀點、情節和節奏。使用時最好同時準備不能動的事實、引語和名稱，交稿後逐一核對。

## 03. 功能詳細介紹

### 寫作與自動選擇

一般入口會辨認任務，明確要新稿時可用 sepia-write。先提供讀者、發表場合和事實清單。若只有簡短工作紀錄，要求保留資料缺口，避免把未確定的時間或結果補成定論。

### 只做診斷

sepia-review 適合把原文留在原地，先查段落結構、語氣和讀者需要的資訊。可要求逐段指出哪個判斷缺少根據、哪裡重複，讓作者決定是否真的要修改。

### 局部或整篇改寫

sepia-refactor 以少量改動為目標，適合保留原稿段落。sepia-recreate 則依事實與意圖重組。若是會議記錄，先鎖定人名、數字與決議，避免重組後混淆發言者。

### 小說三輪修訂

先看故事因果、敘述者與人物關係，再看段落推進、情節節奏與揭露時機，最後處理句子。可選內建 sepia-hemingway 或實驗性語氣設定，先核對視角是否仍符合作者原意。

### 專業文件

發布說明檢查使用者影響與證據，工作單檢查驗收條件，事故報告保留時間線和待辦負責人。用技術文章時，數據仍應附測試條件，不能為求簡短刪掉例外。

### 中文節奏

關注整段句長是否過度整齊，避免只用標點次數或平均長度判斷。朗讀時若每段都有同樣的開頭、轉折與收尾，可優先調整段落推進，再精簡句子。

## 04. 實際應用情境

1. 把同一份週報交給診斷與微調兩種入口，比對改動量。
2. 用有數字的技術文章查單位是否保留。
3. 短篇故事對照刪除解說前後的閱讀效果。

## 05. 安裝與使用方式

1. 依[官方安裝文件](https://github.com/Nanako0129/sepia/blob/c2d7c3d47bd5e4ab6bde0bcf78edd8a02526ef37/README.md)在測試專案使用 `npx skills add Nanako0129/sepia`，完整保留主技能與各入口。
2. Codex 可從 `$sepia-review` 開始，其他宿主照對照表選相應命令。
3. 用副本試局部修訂，檢查時間、引文和段落是否仍與原稿一致。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 人工校對|短句與正式引文|逐處閱讀 |
| Sepia|同份稿需不同改動幅度|要檢查事實 |
| 固定範本|例行格式|敘事彈性較少 |

## 07. 綜合評價

**建議先用只診斷模式。** 若指出的內容確實影響讀者理解，再逐段接受修改。正式紀錄仍以能追溯原始措辭為優先。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **82** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/Nanako0129/sepia/blob/c2d7c3d47bd5e4ab6bde0bcf78edd8a02526ef37/README.md) · [版本 c2d7c3d](https://github.com/Nanako0129/sepia/tree/c2d7c3d47bd5e4ab6bde0bcf78edd8a02526ef37) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
