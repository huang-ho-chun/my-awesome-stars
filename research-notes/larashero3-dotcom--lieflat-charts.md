---
title: "Lieflat Charts"
repository: larashero3-dotcom/lieflat-charts
category: 設計與可視化工具
tags: [資料視覺化, 圖表和圖形]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 4b4e75bde11cbef44263de769f3705db54bbb277
tested: false
confidence: 中
feature_count: 8
score: 86
priority: P2
---

# Lieflat Charts｜將數據做成可互動圖表、翻頁簡報與整頁報告

**86 / 100 · P2 · ★★★★**　[官方專案](https://github.com/larashero3-dotcom/lieflat-charts) · [分類導覽](../dashboard/design.md)

上手門檻 **低** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [依問題選圖與張數](#依問題選圖與張數)
- [保留每筆事件的細節](#保留每筆事件的細節)
- [使用常見統計圖](#使用常見統計圖)
- [快速看懂排名與異常](#快速看懂排名與異常)
- [互動追蹤關聯與流向](#互動追蹤關聯與流向)
- [設定整套配色](#設定整套配色)
- [製作翻頁簡報](#製作翻頁簡報)
- [編排整頁報告](#編排整頁報告)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/larashero3-dotcom/lieflat-charts/blob/4b4e75bde11cbef44263de769f3705db54bbb277/README.md) · [發行頁](https://github.com/larashero3-dotcom/lieflat-charts/releases) |
| 類型 | 資料視覺化 |
| 平台 | 支援 Agent Skills 的助手與瀏覽器 |
| 費用 | 公開精選版可下載，完整包另購，模型費另計 |
| 中文 | 附中英模板，繁中字形待驗 |
| 離線 | HTML 依外部資源而定，生成取決於模型 |
| 硬體 | 未列最低規格 |
| 維護 | 2026-11-12，可查[變更紀錄](https://github.com/larashero3-dotcom/lieflat-charts/commits/4b4e75bde11cbef44263de769f3705db54bbb277/) |

## 02. 專案介紹

一張每週新增收藏的表，開會時只想看哪類增幅最大，寫年度回顧時卻想保留每次收藏的日期與脈絡。Lieflat Charts 可以讓助手依閱讀目的選圖，將 CSV、報告或論文中的數據配上標題、旁注與來源，做成單張圖、可翻頁簡報或一整頁網頁。

預設會先做圖。需要翻頁時要說明要做一套簡報，想讓人一路往下讀則指定報告。這個差別會影響版面與交付方式，特別是對方若要求可在 PowerPoint 拆開編輯的物件，應先確認能否接受 HTML 或 PDF。公開版已有中英文基礎簡報，適合先拿一週的真實資料驗證數字與閱讀效果。

## 03. 功能詳細介紹

### 依問題選圖與張數

請助手先列出每張圖要回答的問題，再從[圖表目錄](https://github.com/larashero3-dotcom/lieflat-charts/blob/4b4e75bde11cbef44263de769f3705db54bbb277/catalog.md)配對。單一問題通常只畫一張，長文可用四至六張，單頁預設最多六張。指定張數時也應避免拿同一組排名反覆換圖湊數。

### 保留每筆事件的細節

用 Lupi Editorial 指定一點代表一筆收藏，按日期排列，再標出異常密集的時段。公開精選版含九款，完整包有十九款。適合讓讀者逐項辨認例外，也可加入註解說明某一天為何突然增加。

### 使用常見統計圖

選 Lupi Basics，把每天新增量畫成折線、各類占比畫成環形，或用矩形面積比較類別規模。要求列出一格、一條細線各代表多少單位。README 預覽與清單的款數有落差，選圖以實際目錄為準。

### 快速看懂排名與異常

在提示中指定 Glance，要求先彙整再依差額排序，突出變化最大的一項。適合會議、監控與週報。若上週資料只有三天，先對齊比較區間，避免醒目的大數字放大統計落差。

### 互動追蹤關聯與流向

有節點、路徑或多階段轉移紀錄時選 Interactive。依模板可將游標移到節點看詳細資料、拖曳與縮放網路、聚焦或固定路徑。交付網頁前試著追一筆已知記錄，確認狀態列與來源相符。

### 設定整套配色

有序數值用青瓷藍的明度，少量無順序類別用椰林綠，需單點強調則用編輯部紅。配對不明確時保留 Mono，亦可提供品牌色碼。要求換色時鎖定資料比例和圖型，再查文字對比與圖例一致性。

### 製作翻頁簡報

指定 16 比 9、中英文與預計頁數，從[簡報目錄](https://github.com/larashero3-dotcom/lieflat-charts/blob/4b4e75bde11cbef44263de769f3705db54bbb277/presentation-catalog.md)挑版。公開版含 Mono 基本款，可用方向鍵翻頁、總覽或逐頁列印成 PDF。三套彩色簡報模板屬完整包，與圖表換色分開。

### 編排整頁報告

從[十二套雙語報告版型](https://github.com/larashero3-dotcom/lieflat-charts/blob/4b4e75bde11cbef44263de769f3705db54bbb277/report-catalog.md)選研究簡報、儀表板、海報或生活紀錄等形式。先列出結論與對應欄位，再讓助手替各區塊選圖，產生單檔 HTML。請逐一檢查圖中數字是否和文字摘要一致。

## 04. 實際應用情境

1. 把每類收藏的總量、待研究量與上週差額交給 Glance，產出能直接決定下週順序的排名。
2. 用有明確來源的筆記連結表畫互動網路，從一篇課程筆記追到對應工具。
3. 同一份年度資料先做長頁回顧，再把三個重點轉成可翻頁的會議版。

## 05. 安裝與使用方式

1. 可先看[中文簡報樣板](https://github.com/larashero3-dotcom/lieflat-charts/blob/4b4e75bde11cbef44263de769f3705db54bbb277/templates/presentations/presentation.zh.html)與 README 預覽，確認接受網頁形式。
2. Windows 若已有 Node.js 與 npx，可執行 `npx skills add https://github.com/larashero3-dotcom/lieflat-charts --skill lieflat-charts`，選擇使用的助手。若命令無法啟動，先檢查 npx 是否可用。
3. 確認技能資料夾有 `SKILL.md`、`templates/`、`catalog.md`、`mono-tokens.js`。給五列測試資料，要求「用 Glance 做一張繁中排名圖，標明件數、日期與來源」。
4. 用瀏覽器開啟成果，核對排序、總數、繁中字型及列印。若要離線展示，先斷網重新載入，確認圖表仍出現。用 Git 複製安裝的版本可在該目錄以 `git pull` 更新。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Excel|反覆核算與編修小型資料表|編輯式長頁與旁注需手動安排 |
| PPT Master|交付可在 PowerPoint 改字的檔案|多了簡報轉換與版面驗收工作 |

## 07. 綜合評價

**優先用一份收藏週報試做。** 同一批資料能同時用來快速排優先順序與追查個別紀錄，最值得驗證。先比較 Glance 與 Lupi 各一張，確認公開版能否滿足閱讀需求後再看付費模板。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 6 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **86** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/larashero3-dotcom/lieflat-charts/blob/4b4e75bde11cbef44263de769f3705db54bbb277/README.md) · [專案快照 4b4e75b](https://github.com/larashero3-dotcom/lieflat-charts/tree/4b4e75bde11cbef44263de769f3705db54bbb277) · [回收藏首頁](../README.md)
