---
title: "zh-tw-humanizer"
repository: acchuang/zh-tw-humanizer
category: AI Agent & 大模型
tags: [Agent Skills, 繁中改稿後比對數字與引文]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 969a2550d84305eaff4abe55ddedc678e248ab03
tested: false
feature_count: 7
research_level: A
research_status: completed
score: 93
priority: P1
confidence: 中
---

# zh-tw-humanizer｜繁中改稿後比對數字與引文

**93 / 100 · P1**　[官方專案](https://github.com/acchuang/zh-tw-humanizer) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [只標註或直接修文](#只標註或直接修文)
- [個人語氣校準](#個人語氣校準)
- [離線掃描](#離線掃描)
- [事實前後比對](#事實前後比對)
- [模式與節奏提示](#模式與節奏提示)
- [引文與批次報表](#引文與批次報表)
- [自我檢查](#自我檢查)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/acchuang/zh-tw-humanizer/blob/969a2550d84305eaff4abe55ddedc678e248ab03/README.md) · [下載快照](https://github.com/acchuang/zh-tw-humanizer/archive/969a2550d84305eaff4abe55ddedc678e248ab03.zip) |
| 類型 | 繁中編輯技能與離線檢查工具 |
| 平台 | 相容 Skills 的代理，檢查器需 Python 3 |
| 費用 | 機械檢查不呼叫 API，改稿依模型方案 |
| 中文 | 台灣華語、兩岸詞表與標點 |
| 離線 | 檢查器可離線，語意重寫另需模型 |
| 硬體 | 未列專用硬體 |
| 維護 | [查核版本 969a255](https://github.com/acchuang/zh-tw-humanizer/tree/969a2550d84305eaff4abe55ddedc678e248ab03) · [歷史紀錄](https://github.com/acchuang/zh-tw-humanizer/commits/969a2550d84305eaff4abe55ddedc678e248ab03/)，未推定發版週期 |

## 02. 專案介紹

這套 Markdown Skill 針對繁中改寫與台灣用語調整，附用語表、改寫評測案例及可離線執行的 Python 檢查腳本。修整句子後，可以把原稿與成稿交給腳本比對，找出可能遺漏或新增的數字、日期、網址及引文。也能先請 Agent 標註問題，再決定如何改。

對需要保存資料來源的研究筆記，最麻煩的錯誤常藏在流暢的新句子裡。原文的「預計 6 月推出」若變成「已於 6 月推出」，數字完全相同，含義卻改了。可以把格式與數值問題交給本機檢查，自己專心比對條件、主詞和否定語氣。這種分工很適合一批一批更新的資料庫。

## 03. 功能詳細介紹

### 只標註或直接修文

先請助理標出套話、用語和過度規整的段落，看到理由再決定是否重寫。指定檔案時會原地調整內文，按說明保留程式碼區塊、檔頭及連結目標，建議以同一份檔案的副本做前後對照。

### 個人語氣校準

給兩三段自己寫的文字，交代讀者和發表場合，再提供新稿。可以要求沿用句型節奏及稱謂，同時保留自己的特定術語。對技術文章宜提供相同類型的範文，避免把聊天習慣帶進文件。

### 離線掃描

檢查器可找簡體字、易混用字、隱形字元、破折號與半形標點。處理從 PDF 複製的資料時，先排查肉眼難以辨別的字元，避免同一個名稱在筆記庫裡變成兩筆搜尋結果。

### 事實前後比對

加 `--source` 後可比對數值、日期、版本、代碼、引文和網址。若報告指出缺少一筆數值，回到原句確認是合理刪減還是漏掉限制。數字出現並不代表單位與欄位的對應也正確。

### 模式與節奏提示

`--patterns` 補充注意詞與冒號密度等訊息。這些提示不影響結束代碼，適合在編輯時看，無須把每次觸發當成錯誤。例如規格表連續出現冒號，保留格式通常更易讀。

### 引文與批次報表

`--respect-quotes` 可略過中文引號內的檢查，搭配 `--json` 產生結構化報告。引文很多的筆記可先看外層敘述，再單獨核對引文和原始出處，避免引述本身被過度修飾。

### 自我檢查

`--self-test` 能執行內建檢查案例。若自行維護詞表，可另用 `scripts/validate_repo.py` 檢查清單、詞表數量和評測規則語法。一般只改文章時，先跑完稿比對即可。

## 04. 實際應用情境

1. 產品公告保留版本與網址，另列有差異的數字。
2. 訪談稿保護引文，檢查轉述有無新增判斷。
3. 大量筆記先輸出 JSON，集中處理有缺漏的檔案。

## 05. 安裝與使用方式

1. 只驗稿可下載快照並解壓，從專案根目錄用 Windows PowerShell 執行 `py -3 scripts/check.py --self-test`。
2. 需要模型改稿可用 `npx skills add acchuang/zh-tw-humanizer --global --agent claude-code`，若只需檢查就略過此步。
3. 準備兩個測試檔，在副本故意改一個版本號，執行 `py -3 scripts/check.py --source 原稿.md 完稿.md`。核對報告是否指出差異。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| zh-tw-humanizer | 改稿加機械比對 | 需保留兩份文件 |
| Formosa Humanizer | 查語氣和台灣用詞 | 數字另行確認 |
| 版本差異檢視 | 精確追蹤每處編輯 | 大幅換句時閱讀負擔高 |

## 07. 綜合評價

**優先測離線比對。** 可直接接在現有編輯習慣後面。若它能從長篇文件中正確指出遺漏的數字和連結，光使用這個功能就有價值。手動審閱仍要保留語意與因果的核對。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **93** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/acchuang/zh-tw-humanizer/blob/969a2550d84305eaff4abe55ddedc678e248ab03/README.md) · [版本 969a255](https://github.com/acchuang/zh-tw-humanizer/tree/969a2550d84305eaff4abe55ddedc678e248ab03) · 查核於 2026-12-19，未安裝或執行。
