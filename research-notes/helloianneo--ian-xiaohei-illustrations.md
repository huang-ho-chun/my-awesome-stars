---
title: "Ian Xiaohei Illustrations"
repository: helloianneo/ian-xiaohei-illustrations
category: 設計與可視化工具
tags: [文章插畫技能, 視覺內容]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 0741fd1a914883e2e3b39233d046310b8ac11193
tested: false
confidence: 中
feature_count: 6
score: 85
priority: P2
---

# Ian Xiaohei Illustrations｜把中文長文的關鍵轉折畫成白底小黑插圖

**85 / 100 · P2 · ★★★★**　[官方專案](https://github.com/helloianneo/ian-xiaohei-illustrations) · [分類導覽](../dashboard/design.md)

上手門檻 **低** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [先列配圖位置](#先列配圖位置)
- [為段落選擇構圖](#為段落選擇構圖)
- [只畫單一概念](#只畫單一概念)
- [固定整組畫面風格](#固定整組畫面風格)
- [逐張生成並保存](#逐張生成並保存)
- [修正錯字與多餘標題](#修正錯字與多餘標題)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/helloianneo/ian-xiaohei-illustrations/blob/0741fd1a914883e2e3b39233d046310b8ac11193/README.md) · [發行頁](https://github.com/helloianneo/ian-xiaohei-illustrations/releases) |
| 類型 | 文章插畫技能 |
| 平台 | 支援此技能的 Codex 工作區 |
| 費用 | 規劃與逐張生圖依模型額度 |
| 中文 | 面向中文文章，繁中圖中文字要校對 |
| 離線 | 圖片可本機保存，生成依模型 |
| 硬體 | 生成 PNG 需圖像模型，未列本機顯示卡需求 |
| 維護 | 2026-12-15，可查[變更紀錄](https://github.com/helloianneo/ian-xiaohei-illustrations/commits/0741fd1a914883e2e3b39233d046310b8ac11193/) |

## 02. 專案介紹

一篇文章提到「蒐集太快，整理跟不上」，可以放一張收藏清單截圖，也可以畫出一個努力分信的小黑，身後的信件已經滿到溢出。這套技能適合第二種做法。它先找出值得停下來想的段落，再安排角色正在做的動作，讓讀者一眼看出問題出在哪裡。

全篇採白底、黑色細線和少量彩色手寫註解。你可以先審閱每張圖的位置與構想，確認圖意不重複，再挑幾張生成橫式 PNG。若內容需要準確標示每個節點、精密數字或可逐層編輯的向量檔，這套插圖就不太合適。

## 03. 功能詳細介紹

### 先列配圖位置

貼上文章、Markdown、可讀的 Notion 內容或截圖，明確說先不要生圖。預設規劃四到八張，逐張列出放在哪段後、主題、核心意思、結構、小黑的動作與短標，便於刪掉重複畫面。

### 為段落選擇構圖

流程可畫成工作站，轉折可用前後對照，抽象感受可以用角色狀態。另有系統局部、概念比喻、方法分層、地圖路線和小漫畫。先挑一個讀者該看懂的變化，再選容得下它的結構。

### 只畫單一概念

已有明確觀點時只交一句話，要求設計一個能實際操作的物件。例如「篩選比收藏重要」可讓小黑拉動篩網。移除角色後若意思毫無改變，請它重新安排動作，避免角色淪為貼紙。

### 固定整組畫面風格

指定 16:9 橫式、純白底、略有抖動的黑色細線，主體約占四至六成。讓紅、橙、藍只出現在必要短註，拿第一張對照後面各張的線條與留白，避免照搬官方範例的物件。

### 逐張生成並保存

核准構想後每張分開呼叫模型，預設 PNG 放在 `assets/<article-slug>-illustrations/`。要求一併列出用途和路徑，插入文章時逐一核對段落。預設沒有簡報檔、可編輯 SVG 或 PDF。

### 修正錯字與多餘標題

指出錯字所在位置，要求只移除那行字並保留主體。錯字太多就減少標籤再生成，最後檢查有無多出的陰影、底色或標題。可從[提示範例](https://github.com/helloianneo/ian-xiaohei-illustrations/blob/0741fd1a914883e2e3b39233d046310b8ac11193/examples/prompts.md)找單張修圖問法。

## 04. 實際應用情境

1. 拿收藏研究流程畫一張小黑分流圖，讓「待試用」與「留作查詢」兩個去向容易辨識。
2. 替時間管理文章找三個轉折，先檢查每張圖的動作能否單獨說明相應段落，再決定要畫哪張。
3. 文章發現插圖多出錯誤標題時，只交回該張修正，對照原圖確認其餘畫面未被重排。

## 05. 安裝與使用方式

1. 先看官方 README 的八張樣圖，確認需要的是文章內頁插圖。下載後取出內層 `ian-xiaohei-illustrations`，放進 `CODEX_HOME` 下的 skills，Windows 預設可查 `$HOME\.codex\skills`。
2. 確認該層直接看得到 `SKILL.md`。輸入「`$ian-xiaohei-illustrations` 先列四張配圖構想，標出原文段落，不生圖」，檢查是否有讀錯觀點。
3. 只生成其中一張，按回報路徑開啟 PNG，核對角色動作、留白與繁中文字，再決定是否補齊整篇。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [handraw-style](yang0--handraw-style.md)|封面與內文要採不同畫風|選項較多，需要先選定視覺規則 |
| 自己畫流程圖|精確交代每個步驟與分支|圖中文字可控，較難表現角色和情緒 |

## 07. 綜合評價

**適合先試配圖規劃。** 把一篇現有研究交給它，只畫最難用文字解釋的一段。若遮住標題仍能看懂意思，再把這種插圖留作系列文章的固定風格。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **85** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/helloianneo/ian-xiaohei-illustrations/blob/0741fd1a914883e2e3b39233d046310b8ac11193/README.md) · [專案快照 0741fd1](https://github.com/helloianneo/ian-xiaohei-illustrations/tree/0741fd1a914883e2e3b39233d046310b8ac11193) · [回收藏首頁](../README.md)
