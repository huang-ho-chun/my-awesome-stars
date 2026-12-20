---
title: "writing-skills.TW"
repository: aeopress/writing-skills.TW
category: AI Agent & 大模型
tags: [Agent Skills, 中英潤稿與概念寓言]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 3376a84ce99f936110bddd6a1cd49a7f81833a4e
tested: false
feature_count: 7
research_level: A
research_status: completed
score: 83
priority: P2
confidence: 中
---

# writing-skills.TW｜中英潤稿與概念寓言

**83 / 100 · P2**　[官方專案](https://github.com/aeopress/writing-skills.TW) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [語言分流](#語言分流)
- [繁中在地化](#繁中在地化)
- [英文校訂](#英文校訂)
- [只做標註與語感校準](#只做標註與語感校準)
- [調整中文節奏](#調整中文節奏)
- [用寓言學經濟](#用寓言學經濟)
- [跨領域寓言](#跨領域寓言)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/aeopress/writing-skills.TW/blob/3376a84ce99f936110bddd6a1cd49a7f81833a4e/README.md) · [下載快照](https://github.com/aeopress/writing-skills.TW/archive/3376a84ce99f936110bddd6a1cd49a7f81833a4e.zip) |
| 類型 | Claude Code 外掛組 |
| 平台 | Claude Code CLI |
| 費用 | 未列外掛費用，模型用量另計 |
| 中文 | 繁中與英文分流 |
| 離線 | 文件可離線閱讀，生成依模型 |
| 硬體 | 未列 GPU 需求 |
| 維護 | [查核版本 3376a84](https://github.com/aeopress/writing-skills.TW/tree/3376a84ce99f936110bddd6a1cd49a7f81833a4e) · [歷史紀錄](https://github.com/aeopress/writing-skills.TW/commits/3376a84ce99f936110bddd6a1cd49a7f81833a4e/)，未推定發版週期 |

## 02. 專案介紹

這組 Claude Code Skills 把中英文潤稿、繁中文句節奏與寓言教學做成不同功能。中英文可由同一入口分流，中文稿還能接續一輪節奏編輯。長文可以分兩輪處理，先修混用詞彙和套語，再挑段落調整長短句與動詞。技術稿可用較保守的模式，寓言工具則可獨立用於解釋概念。

假設手上有一份雙語產品說明，中文是從簡體轉過來的，英文則是同事直接寫的。可以先分開處理兩種語言的慣用句，再把兩稿並排核對承諾的功能和限制。另一種用法是把陌生概念變成故事，讀完再回原文找出比喻失效的地方。

## 03. 功能詳細介紹

### 語言分流

用 `/humanizer` 交付整篇草稿，讓入口依語言選擇編輯方式。如果專有名詞多到看起來像英文稿，可以直接指定繁中技能，要求只處理說明文字。

### 繁中在地化

`humanizer-tw` 可處理 OpenCC 轉換後留下的詞彙與句法。先列出不能換掉的品牌與正式欄位名稱，再看哪些文字可以用台灣讀者熟悉的動詞取代。

### 英文校訂

`humanizer-en` 提供 37 種模式、自訂文風和標註。與上游 Humanizer 已分開維護，若曾用過另一版，拿同一份介紹測試是否保留原來的保留語氣。

### 只做標註與語感校準

還沒決定是否改稿時，可請它列出可疑句子並附理由。想保留個人聲音，先交同類型範文，再比較改寫後的段落是否還保有原作者的習慣。

### 調整中文節奏

`good-writing-tw` 用在意思已經確定的第二輪。可以選連續三句都以相同方式開頭的地方，檢查動詞、停頓和長短句。技術文件則採保守潤飾，避免把條件句縮掉。

### 用寓言學經濟

`fable-econ` 用故事示範經濟學概念。拿機會成本當例子，讀完請自己指出主角選了什麼、放棄哪個次佳選項，再核對是否符合課本定義。

### 跨領域寓言

`fable-explore` 可以調整風格、模式和從國小到專家的難度。向不同程度的同事解釋快取時，可比較兩版故事是否都有說清楚資料過期的情況。

## 04. 實際應用情境

1. 雙語說明分開潤稿，對照兩版保固期間。
2. 研究摘錄先只標註，確認引文沒被改掉。
3. 學機會成本時讀兩版寓言，回頭用自己的例子解釋。

## 05. 安裝與使用方式

1. 在 Claude Code 執行 `/plugin marketplace add aeopress/writing-skills.TW`。
2. 輸入 `/plugin install writing-skills@writing-skills-tw`，重啟或用 `/reload-plugins`。
3. 貼一段雙語介紹給 `/humanizer`，檢查是否分別處理中英文，再單獨選一段中文測試節奏調整。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| writing-skills.TW | 雙語分工與教學 | 需 Claude Code |
| Formosa Humanizer | 繁中用語優先 | 沒有寓言工作流程 |
| 人工編輯 | 敏感引述與正式公文 | 需自行統整用字 |

## 07. 綜合評價

**常寫雙語內容時值得試。** 建議先比較同一段的標註稿和成稿。若需求只有繁中詞彙統一，單一詞表較容易維護。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **83** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/aeopress/writing-skills.TW/blob/3376a84ce99f936110bddd6a1cd49a7f81833a4e/README.md) · [版本 3376a84](https://github.com/aeopress/writing-skills.TW/tree/3376a84ce99f936110bddd6a1cd49a7f81833a4e) · 查核於 2026-12-19，未安裝或執行。
