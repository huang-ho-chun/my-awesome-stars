---
title: "Formosa Humanizer"
repository: nagameTW/formosa-humanizer
category: AI Agent & 大模型
tags: [Agent Skills, 校訂台灣用字與中文標點]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 4f7c1d9a3e955e97da9bb5aef6a53f052a604153
tested: false
feature_count: 6
research_level: A
research_status: completed
score: 90
priority: P1
confidence: 中
---

# Formosa Humanizer｜校訂台灣用字與中文標點

**90 / 100 · P1**　[官方專案](https://github.com/nagameTW/formosa-humanizer) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **低** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [逐類檢查語氣](#逐類檢查語氣)
- [在地用語與標點](#在地用語與標點)
- [段落與讀者](#段落與讀者)
- [引用和工具殘留](#引用和工具殘留)
- [依範文修稿](#依範文修稿)
- [原地編輯文件](#原地編輯文件)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/nagameTW/formosa-humanizer/blob/4f7c1d9a3e955e97da9bb5aef6a53f052a604153/README.md) · [下載快照](https://github.com/nagameTW/formosa-humanizer/archive/4f7c1d9a3e955e97da9bb5aef6a53f052a604153.zip) |
| 類型 | 中文編輯技能 |
| 平台 | Claude Code、Claude 網頁與桌面、相容 Skills CLI 的工具 |
| 費用 | Claude 網頁及桌面匯入需付費方案及程式碼執行功能 |
| 中文 | 台灣繁中，附兩岸用語表 |
| 離線 | 可離線查表，改稿依模型 |
| 硬體 | 未列顯示卡要求 |
| 維護 | [查核版本 4f7c1d9](https://github.com/nagameTW/formosa-humanizer/tree/4f7c1d9a3e955e97da9bb5aef6a53f052a604153) · [歷史紀錄](https://github.com/nagameTW/formosa-humanizer/commits/4f7c1d9a3e955e97da9bb5aef6a53f052a604153/)，未推定發版週期 |

## 02. 專案介紹

這套 Skill 以台灣華語重寫 Humanizer 的編輯規則，檢查制式措辭、混入的中國用語和西式標點，也有改寫前後的例子。把翻譯或 AI 初稿交給它做一輪編輯，能找出讀起來像直譯的字詞、句型或標點。也可以給它一段自己的作品做語氣參考。

例如要把一份新功能公告貼到社群，文中已有正確的日期、下載網址和支援版本，只是語氣像翻譯稿。最有價值的用法是先留下這三項不可更動的資料，再讓它處理字詞和段落。若原稿沒有交代適用對象，應回頭向作者確認，別讓潤稿代替事實查核。

## 03. 功能詳細介紹

### 逐類檢查語氣

1.7.0 列出 49 種模式。先在 [PATTERNS.md](https://github.com/nagameTW/formosa-humanizer/blob/4f7c1d9a3e955e97da9bb5aef6a53f052a604153/PATTERNS.md) 對照改寫前後，再分辨「業界一致肯定」這類沒有來源的歸因，以及只為強調重要性而寫的開頭。可要求保留有具體證據的評語。

### 在地用語與標點

[用語表](https://github.com/nagameTW/formosa-humanizer/blob/4f7c1d9a3e955e97da9bb5aef6a53f052a604153/references/zh-cn-glossary.md) 可協助判斷不同地區的慣用字。像軟體介面的正式按鈕名稱應和畫面一致，敘述文字才換成台灣用法。另可檢查濫用括號、連續驚嘆號及半形標點。

### 段落與讀者

如果每一節都先解釋標題、最後補一句泛用結語，可先選出讀者實際要知道的動作，再移除聊天回覆的客套話、假設性的反駁或罐頭情感。讀者已熟悉背景的內部通知尤其適合。

### 引用和工具殘留

檢查占位符號、引用殘碼、追蹤參數和缺乏支持的精確數字。將可疑處放回原始來源旁逐一核對，尤其是含必要查詢條件的網址，不要因看起來冗長就刪掉整串參數。

### 依範文修稿

依[使用說明](https://github.com/nagameTW/formosa-humanizer/blob/4f7c1d9a3e955e97da9bb5aef6a53f052a604153/docs/usage.md)提供自己的短文，再交付相似情境的草稿。比較稱謂、句子長度與收尾方式，避開把範文事件寫進新稿。這項設定針對指定文章，平常的聊天口氣並不會連帶改變。

### 原地編輯文件

指定 Markdown 路徑時會直接改檔。依文件說明，處理範圍為散文，程式碼區塊和檔頭屬性保留。第一次可先交出副本，修改後逐行比較標題、清單、設定欄位與引文。

## 04. 實際應用情境

1. 把軟體更新紀錄轉成社群公告，核對日期與下載位置。
2. 挑一頁繁體翻譯，逐個確認台灣用語是否符合介面。
3. 將教學內的聊天回覆改寫成步驟，保留原始指令。

## 05. 安裝與使用方式

1. Claude Code 依序輸入 `/plugin marketplace add nagameTW/formosa-humanizer` 和 `/plugin install humanizer-zh-tw@humanizer-zh-tw`。
2. Claude 網頁或桌面可直接上傳[發行 ZIP](https://github.com/nagameTW/formosa-humanizer/releases/latest/download/humanizer-zh-tw.zip)，不解壓縮。在 Skills 啟用後開新對話。
3. 用 `/humanizer-zh-tw:humanizer-zh-tw` 或自然語言提交一段公告，確認沒有額外補出原稿未列的承諾。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Formosa Humanizer | 繁中草稿與在地措辭 | 編輯後仍需核對事實 |
| zh-tw-humanizer | 比對版本號、日期 | 額外比對需 Python |
| 人工詞表 | 單純統一術語 | 無法判斷段落節奏 |

## 07. 綜合評價

**適合先拿一篇翻譯稿試用。** 若一輪就能修掉直譯和過度宣傳，又沒改壞按鈕名稱，才值得擴到其他文件。純粹校對數字時，優先用有前後差異報告的工具。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **90** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/nagameTW/formosa-humanizer/blob/4f7c1d9a3e955e97da9bb5aef6a53f052a604153/README.md) · [版本 4f7c1d9](https://github.com/nagameTW/formosa-humanizer/tree/4f7c1d9a3e955e97da9bb5aef6a53f052a604153) · 查核於 2026-12-19，未安裝或執行。
