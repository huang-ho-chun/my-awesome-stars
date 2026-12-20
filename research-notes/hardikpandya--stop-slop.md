---
title: "Stop Slop"
repository: hardikpandya/stop-slop
category: AI Agent & 大模型
tags: [Agent Skills, 精簡英文公告與冗長開場]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 8da1f030185bdfe8471220585162991eaeb970e9
tested: false
feature_count: 5
research_level: A
research_status: completed
score: 75
priority: P3
confidence: 中
---

# Stop Slop｜精簡英文公告與冗長開場

**75 / 100 · P3**　[官方專案](https://github.com/hardikpandya/stop-slop) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **低** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 5 項功能索引</summary>

- [刪除空泛措辭](#刪除空泛措辭)
- [重整論述結構](#重整論述結構)
- [逐句檢查](#逐句檢查)
- [改寫例句](#改寫例句)
- [五項評分](#五項評分)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/hardikpandya/stop-slop/blob/8da1f030185bdfe8471220585162991eaeb970e9/README.md) · [下載快照](https://github.com/hardikpandya/stop-slop/archive/8da1f030185bdfe8471220585162991eaeb970e9.zip) |
| 類型 | 英文編輯指引 |
| 平台 | Claude Code、Claude Projects、自訂指令或 API |
| 費用 | 規則可直接閱讀，推論費用依宿主 |
| 中文 | 英文為主，中文語感未驗證 |
| 離線 | 規則可離線，模型另計 |
| 硬體 | 無專用硬體說明 |
| 維護 | [查核版本 8da1f03](https://github.com/hardikpandya/stop-slop/tree/8da1f030185bdfe8471220585162991eaeb970e9) · [歷史紀錄](https://github.com/hardikpandya/stop-slop/commits/8da1f030185bdfe8471220585162991eaeb970e9/)，未推定發版週期 |

## 02. 專案介紹

Stop Slop 是一套以英文散文為主的編輯指引。核心規則整理在 SKILL.md，另有詞句、結構與改寫範例，並以直接性、節奏等五個面向評估稿件。可把產品說明或文章初稿中的空泛開場、商業術語與過度戲劇化的短句標出來，幫助找回主要資訊。

例如一篇英文版本公告，讀者最想知道哪些錯誤已修好、自己需不需要更新。先把這兩項事實寫在旁邊，再讓工具標出花了一整段才進入正題的地方。縮短後仍須保留影響範圍和已知例外，尤其「通常」、「可能」這些詞有時表達的是實際限制。

## 03. 功能詳細介紹

### 刪除空泛措辭

[片語表](https://github.com/hardikpandya/stop-slop/blob/8da1f030185bdfe8471220585162991eaeb970e9/references/phrases.md) 收錄拖延開場、強調詞、商務術語和自我解說等類型。可以先找出刪去仍不影響資訊的片語，再決定哪些副詞負責表達實際程度。例如公告開頭若連續兩句都在強調更新很重要，可先留下實際變更和生效日期。

### 重整論述結構

[結構指引](https://github.com/hardikpandya/stop-slop/blob/8da1f030185bdfe8471220585162991eaeb970e9/references/structures.md) 處理強制對比、故作戲劇性的斷句、設問與被動語態。若英文操作說明看不出動作由誰執行，先找出正確主詞再調整語序。像是把「將會另行通知」改成明確的聯絡單位和時間，但原文未交代的資訊要保持未知。

### 逐句檢查

技能對 Wh 開頭、長破折號和過度絕對的字眼有明確偏好。套用到問答集或故障排除時，先確認原有疑問句是否就是讀者會搜尋的詞，再決定是否採用建議。

### 改寫例句

[前後範例](https://github.com/hardikpandya/stop-slop/blob/8da1f030185bdfe8471220585162991eaeb970e9/references/examples.md) 可以當成模仿教材。把原文遮住，只讀成稿，試著找出事件、行動和結果。若看不出誰負責，就回頭保留必要背景。

### 五項評分

直接程度、節奏、信任感、自然度和資訊密度各給一到十分。作者建議低於 35 分再修。這是編輯者的主觀尺規，適合比較同一篇文章不同版本，不宜當成事實正確率。

## 04. 實際應用情境

1. 英文產品頁移除宣傳形容詞，保留能驗收的行為。
2. 錯誤公告把受影響版本提早到首句。
3. 英文自介縮短開頭，保留實際完成的工作。

## 05. 安裝與使用方式

1. 免安裝可先讀 [SKILL.md](https://github.com/hardikpandya/stop-slop/blob/8da1f030185bdfe8471220585162991eaeb970e9/SKILL.md) 並把核心規則放進自訂指令。
2. Claude Projects 可一併匯入參考檔，Claude Code 則加入整個技能目錄。
3. 用同一段文字比較原稿與新稿的五項評語，確認版本與限制條件沒有消失。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Stop Slop | 英文短稿 | 句型限制較強 |
| Humanizer | 保留文風與讀者背景 | 需檢查新增細節 |
| 人工校稿 | 固定格式公告 | 逐句花時間 |

## 07. 綜合評價

**適合英文公告的最後一輪精簡。** 對教學問答或刻意保留口語停頓的訪談，先挑幾條規則使用，比套完整套指引更合適。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 20 | 30 |
| 功能實用 | 15 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 3 | 5 |
| **合計** | **75** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/hardikpandya/stop-slop/blob/8da1f030185bdfe8471220585162991eaeb970e9/README.md) · [版本 8da1f03](https://github.com/hardikpandya/stop-slop/tree/8da1f030185bdfe8471220585162991eaeb970e9) · 查核於 2026-12-19，未安裝或執行。
