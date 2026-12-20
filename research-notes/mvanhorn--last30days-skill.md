---
title: "Last30Days｜查一項工具近三十天的使用經驗和版本變化"
repository: mvanhorn/last30days-skill
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: ceebdb425d4bada5b222bd2f2f9ad91269813b6b
tested: false
feature_count: 7
score: 87
priority: P2
confidence: 中
---

# Last30Days｜查一項工具近三十天的使用經驗和版本變化

**87 / 100 · P2**　[官方專案](https://github.com/mvanhorn/last30days-skill) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [辨認主題](#辨認主題)
- [社群回應](#社群回應)
- [影音與中文社群](#影音與中文社群)
- [研究與工程](#研究與工程)
- [外部訊號](#外部訊號)
- [額外工具與本機資料](#額外工具與本機資料)
- [排序與合併](#排序與合併)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/mvanhorn/last30days-skill/blob/ceebdb425d4bada5b222bd2f2f9ad91269813b6b/README.md) · [版本快照](https://github.com/mvanhorn/last30days-skill/tree/ceebdb425d4bada5b222bd2f2f9ad91269813b6b) |
| 類型 | 近期議題研究技能 |
| 平台 | Claude Code、Codex、Cursor、Gemini CLI 等 |
| 費用 | 部分公開來源免金鑰，模型與進階服務另計 |
| 中文 | 可查中文名稱，來源語言不一 |
| 離線 | 即時搜尋需網路，本機語料另計 |
| 硬體 | 依代理與來源工具，未列固定 GPU 下限 |
| 維護 | [查核版本 ceebdb4](https://github.com/mvanhorn/last30days-skill/commit/ceebdb425d4bada5b222bd2f2f9ad91269813b6b) · [更新紀錄](https://github.com/mvanhorn/last30days-skill/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

一個專案短時間收到很多關注，可能是剛好發布新版本，也可能是同一則展示影片在多處流傳。Last30Days 從人物、公司、產品或比較問題出發，展開多組搜尋詞，把近一個月相關的原始說法、討論與回應排在一起，再把重複報導合併。

最有用的地方是能在同一題裡比較不同類型的證據。例如作者在發行說明宣稱改善 Windows 支援，使用者卻在討論區回報某個特定版本仍然失敗。先比對日期、平台和操作條件，再決定是否值得安排實測。

## 03. 功能詳細介紹

### 辨認主題

提供完整名稱、專案網址與關心的版本。代理會找出可能對應的社群帳號、討論板、頻道和儲存庫，並行搜尋。若遇同名公司或舊專案名稱，先看結果中的實體是否正確，再要求擴充來源。

### 社群回應

Reddit 可讀取熱門留言及互動，Hacker News 便於看技術爭論。X、Threads、Bluesky、LinkedIn 與 Telegram 等來源需另核對取得方式。分清楚原作者自述與其他人實際使用後的意見。

### 影音與中文社群

YouTube 可用逐字稿定位內容，TikTok 和 Instagram Reels 的文字資料適合找短片線索。文件另列小紅書、稀土掘金和 V2EX。只有字幕時，無法驗證畫面操作成功，仍需回到影片。

### 研究與工程

GitHub 能追專案發行、議題與討論，arXiv 可找近期論文，亦列有專利與開發者文章來源。適合比較官方宣稱和技術背景，先核對論文版本、產品名稱與功能推出日期。

### 外部訊號

文件另列 Techmeme、Digg、Trustpilot、Amazon、徵才頁、廣告資料和市場來源。可用來補充公司活動背景，不能只依職缺、宣傳或討論量推斷某項功能已實際交付。

### 額外工具與本機資料

部分來源在對應命令列工具可用時才啟用，也列有本機語料和網頁搜尋。先檢查[來源表](https://github.com/mvanhorn/last30days-skill/blob/ceebdb425d4bada5b222bd2f2f9ad91269813b6b/README.md)再決定需不需要配置更多服務。報告中應標明哪些資料來自自備文件。

### 排序與合併

依相關性、新鮮度和互動整理結果，同一事件跨平台出現時合併為一組，保留來源。閱讀時數一數有幾位獨立作者、幾個不同測試環境，避免把同一公告的轉述當成多次驗證。

## 04. 實際應用情境

1. 查新版工具的 Windows 安裝回報，按版本分欄。
2. 比較兩款語音工具，分開列論文指標和使用者回饋。
3. 追蹤作者訪談，把每個日期和原始發行紀錄對齊。

## 05. 安裝與使用方式

1. 在測試專案依文件使用 `npx skills add mvanhorn/last30days-skill`，加上 -g 才會擴大安裝範圍。
2. 先用預設可取得的 Reddit、Hacker News、GitHub 來源，請助理清楚列出未啟用的服務。
3. 以 `/last30days` 搭配產品名與具體問題，抽查連結、日期、重複事件與來源範圍。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| 官方發行頁|核對單一功能|缺使用者經驗 |
| Last30Days|多語討論與跨站查證|部分來源另設服務 |
| last30days-cn|中文平台為主|受登入狀態限制 |

## 07. 綜合評價

**值得搭配工具試用前的查證。** 若結果能指出版本、環境和可追查的原文，就能設計更精確的測試。單一規格仍先看官方文件。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **87** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/mvanhorn/last30days-skill/blob/ceebdb425d4bada5b222bd2f2f9ad91269813b6b/README.md) · [版本 ceebdb4](https://github.com/mvanhorn/last30days-skill/tree/ceebdb425d4bada5b222bd2f2f9ad91269813b6b) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
