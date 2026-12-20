---
title: "Cangjie Skill｜把教材裡的方法做成可重複使用的技能"
repository: kangarooking/cangjie-skill
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: a28de55ba881b9928956a55048f743f7a9e3b23e
tested: false
feature_count: 6
score: 87
priority: P2
confidence: 中
---

# Cangjie Skill｜把教材裡的方法做成可重複使用的技能

**87 / 100 · P2**　[官方專案](https://github.com/kangarooking/cangjie-skill) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [全篇閱讀與五路萃取](#全篇閱讀與五路萃取)
- [驗證能否成為技能](#驗證能否成為技能)
- [卡片與關係圖](#卡片與關係圖)
- [單一入口與套件](#單一入口與套件)
- [測試與評分](#測試與評分)
- [更新與回復](#更新與回復)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/kangarooking/cangjie-skill/blob/a28de55ba881b9928956a55048f743f7a9e3b23e/README.md) · [版本快照](https://github.com/kangarooking/cangjie-skill/tree/a28de55ba881b9928956a55048f743f7a9e3b23e) |
| 類型 | 教材方法萃取與編譯 |
| 平台 | 支援技能目錄的代理，另有 DeepSeek Harness 配套 |
| 費用 | 套件可下載，文件分析依模型計費 |
| 中文 | 可提供中文素材，繁中用語另指定 |
| 離線 | 編譯可在本機處理，閱讀推理依模型 |
| 硬體 | Python 3.10 以上及 PyYAML |
| 維護 | [查核版本 a28de55](https://github.com/kangarooking/cangjie-skill/commit/a28de55ba881b9928956a55048f743f7a9e3b23e) · [更新紀錄](https://github.com/kangarooking/cangjie-skill/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

讀完一本方法書，下一次遇到類似問題，可能只記得結論，卻想不起先決條件或實際步驟。倉頡把讀書工作拆開，先整理全書的問題與論證，再找出哪些內容足夠明確，能讓助理帶著使用者做一次。影片、課程和訪談也可使用，前提是先準備好字幕或逐字稿。

例如一場訪談提到如何評估產品需求，結果應能指出要準備哪些資料、什麼情況該追問，以及資訊不足時何時停下來。如果原作者只分享一次經驗，先把它留作案例，比硬套到每個情境更可靠。

## 03. 功能詳細介紹

### 全篇閱讀與五路萃取

先看 BOOK_OVERVIEW.md 如何描述結構、觀點和適用情境。接著分開整理框架、原則、案例、反例和詞彙。核對時可挑一個作者不建議採用的情境，確認反例沒有被正面案例蓋掉。

### 驗證能否成為技能

分別檢查來源是否完整、操作能否落實、對任務有沒有用。完整說明一次的公式也有資格保留。未達條件的內容可留作參考或待確認項目，另行決定是否需要單獨呼叫入口。

### 卡片與關係圖

把原文、解釋、應用、執行與界線整理進能力卡。不同卡片可以標出前置關係、對照及組合，並共用詞彙。若後一項決策必須先取得顧客訪談，圖中應能找到這項依賴。

### 單一入口與套件

同一批內容可編譯成 single，透過一個入口選方法，或用 pack 把適合獨立呼叫的部分分開。交付時另有 DIGEST.md、驗證結果與安裝檔。先看摘要能否辨認每個入口，再評估安裝。

### 測試與評分

準備正常問題、容易誘發誤用的問題和相鄰技能可能混淆的問題，觀察助理是否選對方法。新版也會考慮未完成的測試與數字單位，適合核對含計算規則的教材。

### 更新與回復

本機工具涵蓋診斷、編譯、重新規劃輸出、增量更新與修復。來源改版可先看差異和受影響的能力，確認人工修訂是否衝突，再決定是否出新版或回復快照。

## 04. 實際應用情境

1. 從一段訪談整理顧客問題清單，回查逐字稿。
2. 從短教材萃取公式，用相同單位驗算。
3. 對照新舊版講義，只更新改過的判斷條件。

## 05. 安裝與使用方式

1. 參考[v2.5.0 說明](https://github.com/kangarooking/cangjie-skill/blob/a28de55ba881b9928956a55048f743f7a9e3b23e/docs/releases/v2.5.0.md)。同一標籤有更新過的通用 ZIP，確認 BUILD_INFO.json 和發行日期，放入完整資料夾。
2. 在技能目錄以 `python scripts/cangjie.py doctor` 檢查環境，確認 PyYAML 可用。
3. 交給助理一份短文，先要求 single 和來源對照。找一個教材沒涵蓋的問題，檢查回答會否指出資料不足。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 一般摘要|只想回顧|無操作檢查 |
| 倉頡|同一方法會反覆使用|要驗證適用條件 |
| Learn from Materials|需要互動教材|產物較多 |

## 07. 綜合評價

**值得先用一章做測試。** 能保留公式限制、對錯誤問題提出疑問，才適合放入長期使用的技能庫。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **87** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/kangarooking/cangjie-skill/blob/a28de55ba881b9928956a55048f743f7a9e3b23e/README.md) · [版本 a28de55](https://github.com/kangarooking/cangjie-skill/tree/a28de55ba881b9928956a55048f743f7a9e3b23e) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
