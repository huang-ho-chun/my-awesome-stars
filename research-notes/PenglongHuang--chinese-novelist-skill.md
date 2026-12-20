---
title: "Chinese Novelist Skill"
repository: PenglongHuang/chinese-novelist-skill
category: 影片、音訊與內容生成
tags: [中文長篇創作技能, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 2d37dee8d548c1ccc34e16eed3aa26ffe531e5ef
tested: false
confidence: 中
feature_count: 7
score: 75
priority: P3
---

# Chinese Novelist Skill｜規劃中文小說，按章續寫並核對人物與伏筆

**75 / 100 · P3 · ★★★**　[官方專案](https://github.com/PenglongHuang/chinese-novelist-skill) · [分類導覽](../dashboard/media.md)

上手門檻 **低** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [逐步確定故事方向](#逐步確定故事方向)
- [確認人物和章節規劃](#確認人物和章節規劃)
- [保存偏好與文風基準](#保存偏好與文風基準)
- [選擇寫作模式](#選擇寫作模式)
- [中斷後接續章節](#中斷後接續章節)
- [審讀和修復](#審讀和修復)
- [本機書房與全書報告](#本機書房與全書報告)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/PenglongHuang/chinese-novelist-skill/blob/2d37dee8d548c1ccc34e16eed3aa26ffe531e5ef/README.md) · [發行頁](https://github.com/PenglongHuang/chinese-novelist-skill/releases) |
| 類型 | 中文長篇創作技能 |
| 平台 | Claude Code、Codex CLI、Gemini CLI、Cursor 等相容工具 |
| 費用 | 文字生成沿用使用的服務，長篇與並行寫作會增加用量 |
| 中文 | 中文創作，說明和檔名以簡中為主，需指定台灣繁中 |
| 離線 | 書房與章節檔在本機，寫作材料依代理程式的模型設定處理 |
| 硬體 | 使用 npx 安裝需 Node.js，書房完整硬體需求未列 |
| 維護 | 2026-12-19，可查[變更紀錄](https://github.com/PenglongHuang/chinese-novelist-skill/commits/2d37dee8d548c1ccc34e16eed3aa26ffe531e5ef/) |

## 02. 專案介紹

故事開頭想得很清楚，寫到第五章才發現配角上一章已經離開，卻又出現在同一個場景。Chinese Novelist Skill 將人物檔案、章節規劃、文風樣本與每章摘要分開保存，讓下一次續寫能回頭查角色處境、事件後果和仍未解答的問題。

這套技能適合想寫連載故事，或想在多次對話之間沿用同一份設定的人。先試三章比一次要求寫完整本更容易評估效果。可以刻意安排一個物品轉交和一句未說完的約定，再看第三章是否還記得誰拿著物品、誰知道秘密。

## 03. 功能詳細介紹

### 逐步確定故事方向

三層問答逐步確認題材、人物、敘事視角和細節，沒有偏好的部分可跳過或隨機產生。想練習短篇時先指定篇幅、台灣繁中用詞與結局限制，將其餘設定留作候選。

### 確認人物和章節規劃

開始寫正文前先看故事概述、章名、設定詞典與人物檔案。核對主角動機、配角知道的資訊及事件先後，將不能提前揭露的線索寫進規劃，避免後面重寫整卷。

### 保存偏好與文風基準

跨作品偏好保存在 `user-preferences.json`，包括題材、敘事、章節數和文字密度。單一作品另有文風文件，能留基準段落。換題材時先檢查舊偏好是否適用，避免每本書讀起來都相似。

### 選擇寫作模式

支援依序撰寫、分派子代理和 Agent Teams，實際可用方式依工具能力。連續推理情節宜先逐章寫，獨立外傳才考慮並行。並行前先固定角色設定，並預留統整風格與用量的空間。

### 中斷後接續章節

工具會檢查斷點，寫作計畫保存各章狀態與字數，摘要記錄章末處境和後果。重開時先對照上一章末段及摘要，確認要從未完成的位置續接，避免把已定稿段落重寫。

### 審讀和修復

逐章檢查連貫性、表達與字數，不足時可修正。另有章節、人物、對話與懸念寫作參考。字數達標後仍要讀實際對話，留意是否為了補字重複描述同一場景。

### 本機書房與全書報告

寫作階段會啟動唯讀書房，從書架查看作品、進度、正文及創作資料，檔案改動後更新。審讀報告可提示節奏突變、人物長期消失和口頭禪出現情形，再由作者判斷是否刻意安排。

## 04. 實際應用情境

1. 用三章短篇測試一把鑰匙如何從甲轉交到乙，第三章檢查持有人和知情者有沒有寫反。
2. 先留下自己寫的一段對話作為文風基準，請工具續寫一章，核對語氣、稱謂和繁中用詞。
3. 一週後重新打開連載，先讀書房摘要再接寫，記錄是否仍需把整段世界觀貼回對話。

## 05. 安裝與使用方式

1. 確認現有代理程式支援技能後，依[快速開始](https://github.com/PenglongHuang/chinese-novelist-skill/blob/2d37dee8d548c1ccc34e16eed3aa26ffe531e5ef/README.md)執行 `npx skills add PenglongHuang/chinese-novelist-skill`。
2. 要求「用 chinese-novelist 規劃三章台灣繁中短篇，先讓我看人物與大綱」。確認文字與設定後再選逐章寫作。
3. 在 `.chinese-novelist/` 對照章節檔、摘要、狀態與書房進度。若要匯入筆記庫，只挑作品需要的 Markdown，跨專案偏好檔另存。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Obsidian 人物卡和章節索引|想親自掌握每一段文字|編排彈性高，人物狀態和進度需手動更新 |
| 一般文字對話搭配單篇大綱|一次寫完的短故事|起步簡單，長期續寫需自己準備交接摘要 |

## 07. 綜合評價

**有連載需求時值得測三章。** 先看中斷後人物與情節能否接得起來，再評估長篇成本。只要一段旁白或一篇短文時，直接寫稿會比較省事。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 19 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **75** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/PenglongHuang/chinese-novelist-skill/blob/2d37dee8d548c1ccc34e16eed3aa26ffe531e5ef/README.md) · [專案快照 2d37dee](https://github.com/PenglongHuang/chinese-novelist-skill/tree/2d37dee8d548c1ccc34e16eed3aa26ffe531e5ef) · [回收藏首頁](../README.md)
