---
title: "Figures for Papers"
repository: ChenLiu-1996/figures4papers
category: 設計與可視化工具
tags: [科學繪圖, 圖表和圖形]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: daa2833f03878454cb9b6ad3f9ecb68acad36ade
tested: false
confidence: 中
feature_count: 9
score: 69
priority: P4
---

# Figures for Papers｜把比較數據製成可重複輸出的論文插圖

**69 / 100 · P4 · ★★**　[官方專案](https://github.com/ChenLiu-1996/figures4papers) · [分類導覽](../dashboard/design.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [比較多組數值](#比較多組數值)
- [拆解總量的組成](#拆解總量的組成)
- [用雷達圖看強弱分布](#用雷達圖看強弱分布)
- [對照多條變化曲線](#對照多條變化曲線)
- [追蹤每月趨勢](#追蹤每月趨勢)
- [呈現球面分布](#呈現球面分布)
- [組合概念圖與後製素材](#組合概念圖與後製素材)
- [按指南產生與更新圖檔](#按指南產生與更新圖檔)
- [查圖表出處與教學](#查圖表出處與教學)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/README.md) · [發行頁](https://github.com/ChenLiu-1996/figures4papers/releases) |
| 類型 | 科學繪圖 |
| 平台 | Python 繪圖環境，支援依路徑讀取文件的助手 |
| 費用 | 可下載範例，模型另計 |
| 中文 | 說明為英文，中文字型需驗證 |
| 離線 | 文件可本機讀取，生成視助手而定 |
| 硬體 | 未列最低規格 |
| 維護 | 2026-11-22，可查[變更紀錄](https://github.com/ChenLiu-1996/figures4papers/commits/daa2833f03878454cb9b6ad3f9ecb68acad36ade/) |

## 02. 專案介紹

同一批工具測了五種資料量，每次更新數字都要重新排圖例、改座標、另存圖片，很容易讓各版報告長得不一樣。Chen Liu 把論文實際使用過的圖表、示範成果和科學繪圖指南放在一起，提供一條從「我想做出這種比較圖」到「用自己的資料再畫一次」的路徑。

你可以先看圖挑版型，再指定資料欄位、單位及輸出檔名，請助手依指南產生繪圖檔。在本機跑過一次，往後換同格式資料就能檢查新舊結果。若只想看版面，也能直接開圖參考，不必先準備 Python。作者特別列出有後製的示意圖，這些範例要另外預留排版工時。

## 03. 功能詳細介紹

### 比較多組數值

用 [ImmunoStruct 長條圖](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_ImmunoStruct/figures/bars_comparison_IEDB.png)當樣本，指定橫軸為測試集、顏色為工具、縱軸為同一指標。分組次序固定後，讀者就能從不同資料集找出表現反轉的組合。

### 拆解總量的組成

參考 [Brainteaser 圖例](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_Brainteaser/figures/brute_force.png)，要求把每批處理結果按成功、跳過與失敗拆開。先確認類別互斥，標清楚畫的是件數或比例，另列分母才能看出兩批的實際規模。

### 用雷達圖看強弱分布

對照 [VIGIL 雷達圖](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_VIGIL/figures/comparison_radar.png)，先統一各指標方向與刻度，再讓助手按相同順序繪製各組。若速度和準確度單位不同，附上換算表，讀者才知道半徑增加的意義。

### 對照多條變化曲線

[VIGIL](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_VIGIL/figures/comparison_posttraining.png) 和 [MACL](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_MACL/figures/exp_sub_learning_curves.png) 提供不同折線範例。提供相同的觀測時間點與各組數值，標記中斷位置，可看出某一組何時趨於平穩，或在哪一輪開始分歧。

### 追蹤每月趨勢

依[月份範例](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_ophthal_review/figures/trend_by_month.png)先整理連續月份，再指定資料截止日。缺資料的月份保留缺值，確定沒有事件才填零。適合回顧收藏量和閱讀量是否一起上升。

### 呈現球面分布

[三維球面示範](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_Dispersion/figures/illustration.png)可供解釋方向或分散程度。給定三維座標後，要求各組沿用同一視角、球體半徑與標記大小，必要時另畫背面，避免把遮蔽誤認成沒有資料。

### 組合概念圖與後製素材

先看 [VIGIL 概念圖](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/figure_VIGIL/figures/concept.png)安排說明順序，再從 README 的 Miscellaneous 選對照圖。作者說明後者只有部分在 Python 完成，若希望每次更新都能重畫，先把數據層和手動註解分開。

### 按指南產生與更新圖檔

將[技能入口](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/scientific-figure-making/SKILL.md)、[設計原則](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/scientific-figure-making/references/design-theory.md)和[輸出慣例](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/scientific-figure-making/references/api.md)連同資料交給助手。指定 PNG 供筆記使用、PDF 供排版使用，保留繪圖檔、配色與尺寸，方便下次只更新資料。

### 查圖表出處與教學

從[範例導覽](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/scientific-figure-making/references/demos.md)找專案，再讀[圖型整理](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/scientific-figure-making/references/common-patterns.md)或[逐步教學](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/scientific-figure-making/references/tutorials.md)。若需引述原研究，展開 Related Papers 核對題名與 BibTeX。

## 04. 實際應用情境

1. 工具評測時把各模型處理相同文件的秒數分組畫成長條圖，留下相同軸距供下次更新。
2. 用每月已研究、待整理的專案數做趨勢圖，把資料不完整的月份直接標在圖上。
3. 把相同結果輸出成筆記用 PNG 和列印用 PDF，檢查縮小後能否辨認圖例。

## 05. 安裝與使用方式

1. 先從官方 README 點開一張與需求相近的圖。只參考版式可停在這一步。
2. Windows 使用者可下載並解壓專案，以助手開啟該資料夾，直接引用 `scientific-figure-making/SKILL.md`。官方符號連結範例採 Unix 語法，可略過。
3. 用三組已知數值請助手建立獨立繪圖檔，指定輸出位置、字型及 PNG、PDF。先確認該檔需要的 Python 套件，官方沒有提供適用全部範例的單一安裝清單。
4. 執行後核對原始值、圖例、中文缺字與裁切。只改其中一筆再產生一次，確認其餘設定維持一致。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Excel|少量數字要隨手調整|多張圖需自行統一格式，取決於現有訂閱 |
| Lieflat Charts|需要附旁注的網頁報告|若指定 Python 繪圖檔與論文插圖規格，仍需另做 |

## 07. 綜合評價

**等需要反覆重畫同一組評測圖再試。** 最有用的是能看著已發表的圖例描述需求，並留下可重跑的成果。一次性進度圖沿用試算表比較快。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 18 | 30 |
| 功能實用 | 16 | 20 |
| 工作流程整合 | 11 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 6 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **69** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/README.md) · [專案快照 daa2833](https://github.com/ChenLiu-1996/figures4papers/tree/daa2833f03878454cb9b6ad3f9ecb68acad36ade) · [回收藏首頁](../README.md)
