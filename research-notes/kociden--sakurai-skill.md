---
title: "sakurai-skill"
repository: kociden/sakurai-skill
category: AI Agent & 大模型
tags: [Agent Skills, 從遊戲設計原則檢查操作手感]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 913dc46b9dedc5e0b12e3834d25d684cf8213f87
tested: false
feature_count: 7
research_level: A
research_status: completed
score: 74
priority: P3
confidence: 中
---

# sakurai-skill｜從遊戲設計原則檢查操作手感

**74 / 100 · P3**　[官方專案](https://github.com/kociden/sakurai-skill) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [企劃與玩法](#企劃與玩法)
- [新手引導與難度](#新手引導與難度)
- [動作與鏡頭](#動作與鏡頭)
- [視聽回饋](#視聽回饋)
- [調校與除錯](#調校與除錯)
- [提案與團隊協作](#提案與團隊協作)
- [案例和影片索引](#案例和影片索引)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/kociden/sakurai-skill/blob/913dc46b9dedc5e0b12e3834d25d684cf8213f87/README.md) · [下載快照](https://github.com/kociden/sakurai-skill/archive/913dc46b9dedc5e0b12e3834d25d684cf8213f87.zip) |
| 類型 | 遊戲設計審查技能 |
| 平台 | 以 Claude Code 為例，附 Godot 示範 |
| 費用 | 閱讀文件無需訂閱，模型依宿主 |
| 中文 | 日文教材，可要求繁中解釋 |
| 離線 | 參考文件可離線，影片另需連線 |
| 硬體 | 查閱無專用硬體，執行遊戲另計 |
| 維護 | [查核版本 913dc46](https://github.com/kociden/sakurai-skill/tree/913dc46b9dedc5e0b12e3834d25d684cf8213f87) · [歷史紀錄](https://github.com/kociden/sakurai-skill/commits/913dc46b9dedc5e0b12e3834d25d684cf8213f87/)，未推定發版週期 |

## 02. 專案介紹

sakurai-skill 是一套非官方、日文的 Agent Skill。作者將 YouTube「桜井政博のゲーム作るには」全本編 257 支影片的自動字幕整理成遊戲製作原則，主 Skill 分成 14 章，具體數值、案例與步驟則放在分類參考文件，並保留影片編號與標題以便回查。內容是 AI 摘要，不是櫻井政博的逐字發言，也可能保留字幕辨識錯誤。

比如玩家覺得跳躍很黏，可以先請助理列出按鍵到起跳、空中控制和落地三段可能原因，再一次只改一個條件。畫面有變化後要請實際玩家重試，才能判斷操作感是否真的比較好。

## 03. 功能詳細介紹

### 企劃與玩法

先說清楚玩家每回合要做的選擇、冒什麼風險以及得到什麼。若兩種選擇結果一樣，可請它檢查獎勵是否足以讓人嘗試較困難的路線。例如繞遠路能多取得一個道具，先比較玩家是否真的願意為它多花半分鐘。

### 新手引導與難度

將第一次操作的錄影和失敗位置交給助理，分辨玩家沒有理解規則、沒看見提示，還是反應時間不夠。這三種情況需要分別調整說明、畫面或時機。可讓兩位沒看過規則的玩家各自試一次，觀察是否在同一處停下。

### 動作與鏡頭

從跳躍、命中停頓和鏡頭反應檢查操作感。可以把按下按鍵、角色開始動作和首次命中的時間標出來，逐一比對哪一段讓人感到遲鈍。再看按鍵後第一格動畫是否已經給出回應，區別輸入延遲與設計上的蓄力。

### 視聽回饋

分開討論動畫、特效、角色輪廓、介面與音效。一個命中效果可以先靜音觀看，再遮住分數重看，確認玩家靠動作和畫面也能理解結果。

### 調校與除錯

把參數、起始狀態和重現步驟組成一份測試紀錄。用同一關卡重播修改前後的操作，記下手感變好的場合，以及哪些地方反而變得過於容易。

### 提案與團隊協作

收錄企劃書、團隊和宣傳等主題。向同事說明一個玩法時，可請它先整理出玩家實際能做的動作，再核對展示影片與對外描述是否相符。

### 案例和影片索引

[Hajiki 示範說明](https://github.com/kociden/sakurai-skill/blob/913dc46b9dedc5e0b12e3834d25d684cf8213f87/examples/hajiki/README.md)列出設計與影片編號的對照。需要精確參數或引用時，回到[日文頻道](https://www.youtube.com/@sora_sakurai_jp)確認上下文，避免沿用字幕誤植。

## 04. 實際應用情境

1. 檢查第一關失敗錄影，分辨提示與難度。
2. 比對有無命中停頓的兩個版本。
3. 用公開案例核對設計原則與畫面演出。

## 05. 安裝與使用方式

1. 先閱讀[主技能](https://github.com/kociden/sakurai-skill/blob/913dc46b9dedc5e0b12e3834d25d684cf8213f87/skills/sakurai/SKILL.md)與[參考目錄](https://github.com/kociden/sakurai-skill/tree/913dc46b9dedc5e0b12e3834d25d684cf8213f87/skills/sakurai/references)。
2. 要供 Claude Code 使用，下載快照後把整個 `skills/sakurai` 放到使用者的 `.claude/skills`。
3. 拿自己設計的一段跳躍要求手感審查，確認回覆列出能分別測試的假設與來源編號。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| sakurai-skill | 依現象整理審查問題 | 日文摘要需回查 |
| 原始影片 | 確認示範和原意 | 檢索耗時 |
| 實際試玩 | 確認玩家反應 | 需安排測試者 |

## 07. 綜合評價

**有可玩的原型再試。** 它能幫忙縮小修改範圍，但決定保留哪種手感，仍以玩家在相同條件下的試玩結果為準。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 18 | 30 |
| 功能實用 | 16 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **74** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/kociden/sakurai-skill/blob/913dc46b9dedc5e0b12e3834d25d684cf8213f87/README.md) · [版本 913dc46](https://github.com/kociden/sakurai-skill/tree/913dc46b9dedc5e0b12e3834d25d684cf8213f87) · 查核於 2026-12-19，未安裝或執行。
