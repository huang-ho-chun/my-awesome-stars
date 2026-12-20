---
title: "pxl"
repository: augusto-scarvalho/claude-pxl
category: 設計與可視化工具
tags: [像素美術與動畫輸出, 視覺內容]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 9a0634b75771b261dfaba75110d9f0f2d457fed5
tested: false
confidence: 中
feature_count: 10
score: 85
priority: P2
---

# pxl｜從文字與模型製作能逐格校正的像素素材

**85 / 100 · P2 · ★★★★**　[官方專案](https://github.com/augusto-scarvalho/claude-pxl) · [分類導覽](../dashboard/design.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [從現成物件開始作畫](#從現成物件開始作畫)
- [分析參考圖與動作](#分析參考圖與動作)
- [製作地圖與環境動畫](#製作地圖與環境動畫)
- [把三維模型轉成多方向像素圖](#把三維模型轉成多方向像素圖)
- [即時預覽與標註](#即時預覽與標註)
- [追查局部位置](#追查局部位置)
- [限定修改範圍](#限定修改範圍)
- [檢查動畫與像素邊緣](#檢查動畫與像素邊緣)
- [輸出遊戲格式](#輸出遊戲格式)
- [選擇運算與操作方式](#選擇運算與操作方式)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/augusto-scarvalho/claude-pxl/blob/9a0634b75771b261dfaba75110d9f0f2d457fed5/README.md) · [發行頁](https://github.com/augusto-scarvalho/claude-pxl/releases) |
| 類型 | 像素美術與動畫輸出 |
| 平台 | Node.js 22.18 以上，瀏覽器預覽 |
| 費用 | 執行工具不需安裝額外 npm 套件，模型另計 |
| 中文 | 英文文件，繁中介面未確認 |
| 離線 | 本機繪製與檢查可離線，遠端代理另計 |
| 硬體 | 一般 CPU 可用，進階加速需獨顯與 Rust |
| 維護 | 2026-12-09，可查[變更紀錄](https://github.com/augusto-scarvalho/claude-pxl/commits/9a0634b75771b261dfaba75110d9f0f2d457fed5/) |

## 02. 專案介紹

把一張角色圖做成遊戲素材，最花時間的常是後續微調。改一個顏色卻連輪廓一起改掉，或八個方向的步伐各差一格，都會讓素材難以重用。pxl 讓代理工具把畫面保存為可重算的繪圖檔，使用者在瀏覽器看結果、標出要改的像素，再取得修正版和檢查報告。

它可以做圖示、地圖、逐格角色與立體場景，也能從自己的三維模型取得多方向圖集。若只需要一張固定圖，設定環境未必划算。當同一批素材要換色、更新動作並反覆匯入引擎時，保留繪圖檔與輸出設定就很有用。

## 03. 功能詳細介紹

### 從現成物件開始作畫

用 `pxl lib` 或[素材目錄](https://github.com/augusto-scarvalho/claude-pxl/blob/9a0634b75771b261dfaba75110d9f0f2d457fed5/lib/README.md)查建築、樹木、道具、模組角色及坐騎。先指定 32×32、透明背景與色數，再要求用同一輪廓產生兩個配色，避免每一版都重新構圖。

### 分析參考圖與動作

把自己的 PNG、GIF、影片或三維檔交給 `pxl study`，取得像素格、色盤、透視、光線或模型比例。`--beats` 可抓動畫節奏。JPEG、WebP 和影片分析需 FFmpeg，轉換 .blend 才需要 Blender。

### 製作地圖與環境動畫

可要求自動接合的地圖磚、場景燈、日夜色變、風吹擺動、消散、動物與地面痕跡。先做幾格相鄰地磚，核對轉角及接縫，再把同一組規則套到較大範圍，避免整張地圖一起返工。

### 把三維模型轉成多方向像素圖

可用 GLB、OBJ、STL、骨架動畫與 BVH 動作，或處理體素、距離場和 PLY 高斯潑濺。要求固定鏡頭與尺寸輸出八方向，先比較正側背面腳底基準，再增加景深、霧或泛光。

### 即時預覽與標註

`pxl serve` 可監看檔案或資料夾，更新後在瀏覽器回放繪製過程，`/3d` 可旋轉模型。按 A 畫記號和編號定位點，存入 `_feedback` 的 JSON，讓下一輪能按座標處理每個意見。

### 追查局部位置

`pxl describe` 摘要物件與動作，`ascii` 顯示像素鍵與部件識別碼，`steps --at x,y` 追查單點繪製順序。用 `shot` 輸出多角度對照及頭腳特寫，檢查物件是否錯層或被裁掉。

### 限定修改範圍

先用 `inspect` 按名稱找到目標，再以 `edit` 改動單一數值，例如燈籠向左 4 像素。工具會拒絕影響無關像素的修改，仍可用 `compare --metrics` 檢查兩版差異，核對陰影是否也跟著移動。

### 檢查動畫與像素邊緣

`check --motion --edges` 可查腳底滑動、循環接縫、閃爍、八方向頭部差異與輪廓，也可檢查光線、地面接觸和三維碰撞。`--fix` 只適合可數值修正的布局問題，最後仍需播放檢視節奏。

### 輸出遊戲格式

可取原倍率 PNG、GIF、Aseprite 檔、Tiled 地圖或含 JSON 的圖集，搭配 `_n.png` 法線與 `_e.png` 發光圖。Godot 4 使用 `build art.px.js --godot` 產出 SpriteFrames 的 .tres，匯入時保留相對位置。

### 選擇運算與操作方式

小圖先用 CPU。大量場景可查[加速說明](https://github.com/augusto-scarvalho/claude-pxl/blob/9a0634b75771b261dfaba75110d9f0f2d457fed5/docs/perf-notes.md)，具備 Rust 與獨顯時用 `npm run build:gpu`、`pxl --gpu-list` 確認再加 `--gpu`。代理工具可選技能或 `pxl mcp`，連接方式見[操作指南](https://github.com/augusto-scarvalho/claude-pxl/blob/9a0634b75771b261dfaba75110d9f0f2d457fed5/docs/agents.md)。

## 04. 實際應用情境

1. 拿自己的角色 GLB 做八方向待機圖，將頭腳對照表與引擎中的實際尺寸並排，選擇能看清臉部的解析度。
2. 用商店場景示範標註一盞燈的位置，要求只移動燈和相關光影，驗收其他招牌是否維持原樣。
3. 做兩款配色的同一個道具，輸出透明圖和發光圖放進夜景，檢查輪廓在深色背景是否仍然清楚。

## 05. 安裝與使用方式

1. 原收藏名稱為 claude-pxl，查核版 README 的安裝位置指向 [tare.tools.pxl](https://github.com/augusto-scarvalho/tare.tools.pxl)。Windows 先以 `node -v` 確認 22.18 以上，再下載並解壓專案。
2. 在根目錄執行 `node bin/pxl.js serve examples/shop.px.js`，確認能看到商店並按 A 做標記。文中 `pxl` 可用 `node bin/pxl.js` 代替。
3. 依[入門指南](https://github.com/augusto-scarvalho/claude-pxl/blob/9a0634b75771b261dfaba75110d9f0f2d457fed5/docs/getting-started.md)準備自己的 `art.px.js`，執行 `node bin/pxl.js check art.px.js --motion --edges`，再依目標選格式匯出。
4. 先用 CPU 核對一張正確的原倍率圖，若檔案路徑或 Node 版本不符，先處理基礎環境再考慮加速。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| pixelfx|只缺火焰或命中特效|現成演出不一定符合自有角色輪廓 |
| Aseprite|自行逐點繪製與微調|多視角一致性與批次檢查要另外安排 |
| Blender 固定鏡位渲染|已有完整三維動畫|需額外處理縮色、圖集和像素輪廓 |

## 07. 綜合評價

**值得先用內建場景試一次標註與修正。** 最有價值的是能重複輸出同一角色的多個變體，並明確查出哪裡改動。複雜場景可能需要多輪模型費用，若只改一兩個像素，直接用現有繪圖軟體更快。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **85** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/augusto-scarvalho/claude-pxl/blob/9a0634b75771b261dfaba75110d9f0f2d457fed5/README.md) · [專案快照 9a0634b](https://github.com/augusto-scarvalho/claude-pxl/tree/9a0634b75771b261dfaba75110d9f0f2d457fed5) · [回收藏首頁](../README.md)
