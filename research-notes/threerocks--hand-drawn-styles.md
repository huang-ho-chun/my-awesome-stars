---
title: "hand-drawn-styles"
repository: threerocks/hand-drawn-styles
category: 設計與可視化工具
tags: [手繪提示詞工具, 視覺內容]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: d46969e8d975f32644010df4917ef0313aac23c8
tested: false
confidence: 中
feature_count: 8
score: 80
priority: P2
---

# hand-drawn-styles｜按編號選畫風，準備插畫提示詞與必要參考圖

**80 / 100 · P2 · ★★★★**　[官方專案](https://github.com/threerocks/hand-drawn-styles) · [分類導覽](../dashboard/design.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [用樣圖和別名選風格](#用樣圖和別名選風格)
- [從命令列查差異](#從命令列查差異)
- [輸出一般提示詞](#輸出一般提示詞)
- [親子蠟筆畫逐次編輯](#親子蠟筆畫逐次編輯)
- [辨認特殊呼叫包](#辨認特殊呼叫包)
- [把現有構圖轉成朱墨風格](#把現有構圖轉成朱墨風格)
- [指定圖片快取](#指定圖片快取)
- [交給外部模型生成](#交給外部模型生成)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/threerocks/hand-drawn-styles/blob/d46969e8d975f32644010df4917ef0313aac23c8/README.md) · [發行頁](https://github.com/threerocks/hand-drawn-styles/releases) |
| 類型 | 手繪提示詞工具 |
| 平台 | 相容代理程式、一般聊天介面或命令列 |
| 費用 | 配方可讀，生圖依模型計費 |
| 中文 | 簡中說明，繁中標題須校對 |
| 離線 | 可離線查詢，首次取得參考圖需連網 |
| 硬體 | 腳本需 Python 3.10 以上，不需額外 Python 套件 |
| 維護 | 2026-12-08，可查[變更紀錄](https://github.com/threerocks/hand-drawn-styles/commits/d46969e8d975f32644010df4917ef0313aac23c8/) |

## 02. 專案介紹

製作親子小書時，第一張像蠟筆畫，第二張卻多了光滑陰影。要找出差異，最好先固定配方，逐次只換動作或場景。hand-drawn-styles 把畫風整理成能用名稱或編號指定的提示詞，還能查出哪些需要參考圖和額外檢查。

這版列出 23 套畫風，涵蓋水墨、蠟筆、紙雕、像素等方向。最簡單的用法是把普通配方帶到熟悉的生圖工具。若想做一系列家庭情境圖，應先看特定編號要求哪種模型與編輯步驟，否則拿到一份格式完整的文字，仍可能缺少實際生圖所需的圖片。

## 03. 功能詳細介紹

### 用樣圖和別名選風格

從[配方表](https://github.com/threerocks/hand-drawn-styles/blob/d46969e8d975f32644010df4917ef0313aac23c8/STYLES.md)挑中文名、編號或英文別名。只知道用途時請工具推薦兩三種，拿同一個動作比較線條粗細、人物表情與背景密度。未指定比例時，配方不額外固定數字比例。

### 從命令列查差異

在專案根目錄用 `python -B scripts/render_prompt.py --list` 列出代號及參數，改用 `--catalog` 查看任務、限制與來源。這兩步只讀本機文字，未下載圖片也能先篩選。

### 輸出一般提示詞

用 `--style ink-wash` 指定水墨，再用 `--subject` 描述主體、`--aspect 3:4` 指定直式畫幅。配方有其他欄位時用 `--var` 補上名稱和值，送出前核對有無遺漏物件。

### 親子蠟筆畫逐次編輯

家庭蠟筆畫對應 3.1。每張都要帶指定參考圖，完成基礎生成、兩次編輯和獨立檢查。標題要逐字一致時用 `--title`，並按[驗收說明](https://github.com/threerocks/hand-drawn-styles/blob/d46969e8d975f32644010df4917ef0313aac23c8/docs/style-3.1-review.md)逐字核對。

### 辨認特殊呼叫包

3.1、19、20、22 預設交付 JSON，需由生圖端實際帶入圖片。19 要核對模型版本與參考保真要求，20 直接生成後驗收，失敗就淘汰。缺圖片時可用 `--format text --text-only-preview` 預覽文字。

### 把現有構圖轉成朱墨風格

22 號需先完成內建的美術指導步驟，再帶入畫風參考和可選的內容原圖。可用一張手握雨傘的草圖測試，放大核對手指、傘柄、傘面是否仍連在一起。

### 指定圖片快取

首次下載會核對大小和 SHA-256。用 `HAND_DRAWN_IMAGE_CACHE` 指定快取位置，`HAND_DRAWN_OFFLINE=1` 可關閉自動下載。離線前應先準備所需圖片，生圖模型仍須另行確認能否離線使用。

### 交給外部模型生成

普通文字配方可貼到熟悉的生圖介面。文件也示範使用 Infistar，把提示存成文字檔後指定模型與尺寸。需要參考圖的配方仍要走對應圖片流程，單純提交文字無法完成驗收。

## 04. 實際應用情境

1. 將同一句「孩子把玩具收回箱子」各做一張蠟筆和水墨草圖，挑出縮小後動作最清楚的一張。
2. 準備親子繪本的三個連續動作，固定 3.1 的參考圖與畫幅，逐張核對人物和關鍵物件。
3. 把文章用的直式草圖交給 22 號轉繪，對照原圖檢查人物朝向與手持物位置是否改變。

## 05. 安裝與使用方式

1. 先開[畫風對照](https://github.com/threerocks/hand-drawn-styles/blob/d46969e8d975f32644010df4917ef0313aac23c8/docs/style-comparison.md)選普通配方，複製文字試用，確認需要的畫風是否另有圖片要求。
2. 需要腳本再依[安裝說明](https://github.com/threerocks/hand-drawn-styles/blob/d46969e8d975f32644010df4917ef0313aac23c8/INSTALL.md)取得完整專案。Windows 在根目錄查 `python --version` 後執行 `python -B scripts/check_skill.py`。輕量發行包可能少了新版畫風。
3. 試跑 `python -B scripts/render_prompt.py --style ink-wash --subject "枝頭的小鳥" --aspect 3:4`，確認文字包含主體與比例。若需技能，將完整目錄命名為 `hand-drawn` 放入對應技能資料夾。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [handraw-style](yang0--handraw-style.md)|同時選版面、畫風和主色|選項更多，需自行規劃驗收尺度 |
| 自行保存提示與參考圖|固定用一兩種畫法|起步快，模型與編輯順序須自行記錄 |

## 07. 綜合評價

**先比較同一題材的兩種普通配方。** 若目標是整本親子小書，再確認現有工具能否依序帶圖、編輯與驗收。只做單張插圖時，完整流程的時間成本可能高過收益。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **80** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/threerocks/hand-drawn-styles/blob/d46969e8d975f32644010df4917ef0313aac23c8/README.md) · [專案快照 d46969e](https://github.com/threerocks/hand-drawn-styles/tree/d46969e8d975f32644010df4917ef0313aac23c8) · [回收藏首頁](../README.md)
