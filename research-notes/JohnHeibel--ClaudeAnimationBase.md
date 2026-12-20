---
title: "Claude Animation Base"
repository: JohnHeibel/ClaudeAnimationBase
category: 影片、音訊與內容生成
tags: [手繪動畫起始專案, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 0ac8bf2b31942376cb6b8c4074715595d512acd2
tested: false
confidence: 中
feature_count: 7
score: 78
priority: P3
---

# Claude Animation Base｜以手繪角色範例規劃分鏡並輸出動畫短片

**78 / 100 · P3 · ★★★**　[官方專案](https://github.com/JohnHeibel/ClaudeAnimationBase) · [分類導覽](../dashboard/media.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [用表情表規劃角色](#用表情表規劃角色)
- [規劃無字分鏡](#規劃無字分鏡)
- [調整鏡頭與筆觸](#調整鏡頭與筆觸)
- [安排節奏與轉場](#安排節奏與轉場)
- [逐格查看示範](#逐格查看示範)
- [輸出檢查圖與成片](#輸出檢查圖與成片)
- [排查瀏覽器與顯示卡](#排查瀏覽器與顯示卡)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md) · [發行頁](https://github.com/JohnHeibel/ClaudeAnimationBase/releases) |
| 類型 | 手繪動畫起始專案 |
| 平台 | Node.js、Chrome、FFmpeg，另列 Linux 渲染選項 |
| 費用 | 本機渲染未列費用，代理工具另計 |
| 中文 | 英文指南，範例偏無字敘事 |
| 離線 | 備妥依賴後可本機渲染，代理服務另計 |
| 硬體 | 獨顯有助水彩填色，內顯或軟體渲染耗時較長 |
| 維護 | 2026-09-24，可查[變更紀錄](https://github.com/JohnHeibel/ClaudeAnimationBase/commits/0ac8bf2b31942376cb6b8c4074715595d512acd2/) |

## 02. 專案介紹

如果想做一段角色看到問題、試了幾次、最後找到解法的短片，最難的常是讓觀眾從動作讀懂情緒。Claude Animation Base 提供手繪角色、表情與視角對照、示範場景和動畫指南，可以先看紙張質感、變動的輪廓及筆刷轉場，再拿自己的角色設定設計一段無字故事。

它用 p5.js 和 p5.brush 製作逐格畫面，適合讓代理工具根據分鏡調整動作、產出連續縮圖和影片。現成專案能縮短建立畫面與檢查流程的時間，若要換角色、改場景和控制動作，仍需描述需求並等待重新渲染。

## 03. 功能詳細介紹

### 用表情表規劃角色

先看[表情圖](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/docs/emotions.jpg)、[動態表情](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/docs/emotions.webp)和[角度與動作圖](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/docs/views.jpg)。將自己角色的眼神、嘴型、帽子和姿態列成對照表，確認正面與側面都能清楚表達驚訝或遲疑。

### 規劃無字分鏡

依[動畫指南](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/ANIMATION_GUIDE.md)先描述起因、嘗試與結果，要求列出每鏡長度、角色意圖和下一鏡如何接續。先不靠字幕，用一組關鍵畫面測試觀眾是否看得懂，必要時增加停頓或調整視線。

### 調整鏡頭與筆觸

用紙張、光線、平面色塊、水彩填色和微微變動的線條維持手繪感。安排運鏡時，讓角色的主要動作先完成，再移動視角或切換景別，便於分辨是人物移動還是鏡頭在移動。

### 安排節奏與轉場

可指定鏡頭長度、節拍、循環動作和筆刷擦拭轉場。做一段教學片頭時，先指定角色抬手與看向物件的時間，再決定何時讓下一幕出現。若動作被轉場蓋掉，就縮短轉場或延後起點。

### 逐格查看示範

以 Chrome 開啟 `studio.html` 拖動時間，網址附加 `?loop=emotions` 或 `?loop=views` 可循環查看表情或視角。比較動作前後的眼睛、手腳與物件接觸點，找出姿勢突然跳動的位置。

### 輸出檢查圖與成片

渲染器可做連續縮圖、影格帶、局部裁切、單張圖和 MP4。先取動作起點、中間與終點，確認方向和形狀，再看完整影片的時間感。長片修改時先重看有問題的區間，避免反覆等待全片輸出。

### 排查瀏覽器與顯示卡

找不到 Chrome 時指定 `--chrome=<path>` 或 CHROME_PATH。沒有 GPU 可用 `--soft-gl`，Linux 無螢幕的 NVIDIA 環境另有 `--gpu-angle=gl-egl` 或 vulkan。若水彩填色每格需數秒，可先改用平面色塊。

## 04. 實際應用情境

1. 替自創角色畫三種表情，排成發現錯誤、思考、解決的三鏡短片，靜音看能否理解故事。
2. 用同一個揮手動作比較水彩與平面填色，記下單格耗時，估算整段片頭需要多久。
3. 準備一段可循環的等待動畫，將最後一格和第一格並排，確認紙張、陰影及人物重心能接回起點。

## 05. 安裝與使用方式

1. 先看[官方說明](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md)和角色對照圖，再決定是否需要這類無字手繪短片。
2. Windows 準備 Node.js、Google Chrome、FFmpeg，解壓專案後在根目錄執行 `npm install`，以 Chrome 開啟 `studio.html` 檢查現成示範。
3. 執行 `node render.mjs --clip --out=out/video.mp4` 可輸出預設約十一秒示範。先確認影片能播放、畫面完整，再要求依自己的原創角色和分鏡修改。
4. 若畫面空白，先確認 Chrome 路徑與圖形支援。需要檢查渲染器時，文件另列 `node gpu_probe.mjs <chrome path>`。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Animate|想用剪紙、版畫等不同風格做短片|需另外安排風格與分鏡確認 |
| 手繪逐格動畫|每個姿勢與線條都需精準控制|調整時間和補中間格較費工 |

## 07. 綜合評價

**想反覆使用同一位原創角色時值得試。** 先拿示範確認機器速度，再以三個簡單動作測試角色一致性。若目標是剪輯已拍好的生活影片，直接使用現有剪輯軟體更快。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 16 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **78** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md) · [專案快照 0ac8bf2](https://github.com/JohnHeibel/ClaudeAnimationBase/tree/0ac8bf2b31942376cb6b8c4074715595d512acd2) · [回收藏首頁](../README.md)
