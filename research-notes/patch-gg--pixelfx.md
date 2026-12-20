---
title: "pixelfx"
repository: patch-gg/pixelfx
category: 設計與可視化工具
tags: [像素特效製作, 視覺內容]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 5294518ce7c72e48b6100a744596e0acf57f2826
tested: false
confidence: 中
feature_count: 9
score: 88
priority: P2
---

# pixelfx｜預覽像素特效、調色並匯出遊戲動畫圖集

**88 / 100 · P2 · ★★★★**　[官方專案](https://github.com/patch-gg/pixelfx) · [分類導覽](../dashboard/design.md)

上手門檻 **低** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [從圖庫挑選動作](#從圖庫挑選動作)
- [改色與控制方向](#改色與控制方向)
- [固定隨機結果](#固定隨機結果)
- [嵌入瀏覽器遊戲](#嵌入瀏覽器遊戲)
- [帶入角色與命中反應](#帶入角色與命中反應)
- [匯出特效或完整演出](#匯出特效或完整演出)
- [製作變體與檢查動畫](#製作變體與檢查動畫)
- [比較多個設計版本](#比較多個設計版本)
- [在 Patch 試玩與發布](#在-patch-試玩與發布)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/README.md) · [發行頁](https://github.com/patch-gg/pixelfx/releases) |
| 類型 | 像素特效製作 |
| 平台 | [線上展示](https://patch-gg.github.io/pixelfx/)，本機工具需 Node.js |
| 費用 | 展示與匯出未列費用，代理服務另計 |
| 中文 | 英文文件，中文介面未確認 |
| 離線 | 下載後可本機渲染，Patch 發布需連線 |
| 硬體 | 一般瀏覽器，發布流程另需 Windows 與 Patch Desktop |
| 維護 | 2026-11-12，可查[變更紀錄](https://github.com/patch-gg/pixelfx/commits/5294518ce7c72e48b6100a744596e0acf57f2826/) |

## 02. 專案介紹

做像素遊戲時，斬擊很漂亮卻讓人感覺沒有打中，問題可能在角色出手、停頓和對手後仰的時間。pixelfx 提供 244 個可播放的特效與動畫，涵蓋火焰、冰霜、天氣、拾取、介面提示到整套動作。你能先看角色搭配特效的節奏，再決定要保留哪一段。

瀏覽器遊戲可在執行時調色、改方向和發光，其他引擎可帶走透明圖集與每格時間。已有角色動畫的人尤其適合只取特效，參照命中時間接回自己的動作。若要把貼著身體的冰霜套到不同輪廓，仍需重新處理。

## 03. 功能詳細介紹

### 從圖庫挑選動作

在[完整目錄](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/docs/CATALOG.md)依類別找 moves、近戰、命中、投射、生成與消失、火焰、爆炸、水、冰、雷、科幻、祕法、神聖、暗影、狀態、自然、天氣、介面、拾取、轉場及小生物，再到線上圖庫觀看動作。

### 改色與控制方向

先從深到淺排列十六進位色碼當作 palette，將火焰換成冷色或替不同道具區分顏色。方向性特效預設朝右，依角色方向設定 flip 或 angle，調整 x、y 和發光後分別放到亮、暗背景比對。

### 固定隨機結果

比較兩款火花時固定 seed，讓相同影格保有相同的粒子分布，避免把隨機差異當成配色效果。連續循環的項目要對照首尾，爆炸與碎片則檢查最遠的一顆有沒有超出畫布範圍。

### 嵌入瀏覽器遊戲

已有 Canvas、Phaser 或 PixiJS 專案時可依[接入範例](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/README.md)使用 `npm i github:patch-gg/pixelfx`。以 createFx 播放單項效果，逐格更新後合成顏色與光暈，要看整段人物演出則改用 createAct。

### 帶入角色與命中反應

61 個涉及角色的特效和 12 套完整動作有演出資料。從 `meta.pixelfx.act` 查看 windup、hits、freeze、recovery 和 poses，把自己的起手提前，在命中點停格再恢復。需掛裝備時可取骨架關節或各部件畫面。

### 匯出特效或完整演出

`node tools/render.mjs ice/frost-nova --sheet` 產出透明 PNG 與含矩形、時間、循環和支點的 JSON。含角色版本改用 `node tools/act.mjs melee/sword-slash --sheet`，全庫則用 `node tools/sheets.mjs`。

### 製作變體與檢查動畫

用 `node tools/new.mjs arcane/my-spell` 建立新效果，需要循環加 `--loop`。以 render 產生連續縮圖，`--all` 查每格，`--gif` 或 `--mp4` 看動態，再用 `node tools/check.mjs arcane/my-spell` 查越界、接縫和過慢影格。

### 比較多個設計版本

依[製作指引](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/docs/AUTHORING.md)保留同一動作的幾種配色與節奏，執行 `node tools/serve.mjs` 開本機圖庫逐一比較。另有選用的 pixelfx 技能，可指定產生多款拾取光效，先看預覽再挑要輸出的版本。

### 在 Patch 試玩與發布

可直接在 [Patch 展示](https://patch.gg/patch/pixel-effects)挑特效和色盤試做瀏覽器遊戲。若之後確定要公開，依[發布流程](https://docs.patch.gg/quickstart)用 pch 登入、初始化和發布，Windows 上要開啟 Patch Desktop 供試玩檢查。

## 04. 實際應用情境

1. 把冰霜效果套在同一個自製角色的左右兩側，固定種子比較朝向與手掌位置，決定發射支點。
2. 用一套斬擊的命中時間調整角色停格和目標後仰，並排觀看前後兩段影片，判斷是否更容易看清命中瞬間。
3. 挑拾取、煙火與介面數字三個效果，統一色盤後匯入遊戲，確認在最小顯示尺寸仍能辨識獎勵。

## 05. 安裝與使用方式

1. 先開[線上圖庫](https://patch-gg.github.io/pixelfx/)調色、鏡射，記下分類和效果識別碼。
2. Windows 已有 Node.js 時，完整解壓專案，在根目錄執行 `node tools/render.mjs ice/frost-nova --sheet`，核對 PNG 與 JSON 同時產生。
3. 使用支援 Aseprite 圖集的匯入器，核對格數、每格時間與支點。若看不到人物，確認選的是單項特效還是含角色的演出。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| pxl|連角色、場景與特效一起客製|需要描述和修訂的內容較多 |
| Aseprite|逐格決定輪廓與節奏|變體及多方向輸出多需自行整理 |
| 引擎內建粒子|依遊戲碰撞即時改變軌跡|需自行設計像素形狀與命中時序 |

## 07. 綜合評價

**建議先拿一個命中特效測試。** 圖集和時序資料一起使用，較容易保留原本的動作感。若只需要隨機天氣且引擎已有粒子功能，沿用現有系統較容易跟場景互動。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **88** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/README.md) · [專案快照 5294518](https://github.com/patch-gg/pixelfx/tree/5294518ce7c72e48b6100a744596e0acf57f2826) · [回收藏首頁](../README.md)
