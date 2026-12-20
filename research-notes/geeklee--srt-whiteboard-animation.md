---
title: "SRT 白板動畫"
repository: geeklee/srt-whiteboard-animation
category: 設計與可視化工具
tags: [字幕動畫, 視覺內容]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 696a7243c0e6ffb6827676e539c2ca5ebae2bf6b
tested: false
confidence: 中
feature_count: 6
score: 85
priority: P2
---

# SRT 白板動畫｜讓圖中的人物與動作跟著旁白出場

**85 / 100 · P2 · ★★★★**　[官方專案](https://github.com/geeklee/srt-whiteboard-animation) · [分類導覽](../dashboard/design.md)

上手門檻 **中高** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [字幕分幕與構圖](#字幕分幕與構圖)
- [逐句安排出場](#逐句安排出場)
- [區域與重疊保護](#區域與重疊保護)
- [線稿與上色](#線稿與上色)
- [預覽與回改](#預覽與回改)
- [逐幕輸出與合併](#逐幕輸出與合併)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/geeklee/srt-whiteboard-animation/blob/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b/README.md) · [發行頁](https://github.com/geeklee/srt-whiteboard-animation/releases) |
| 類型 | 字幕動畫 |
| 平台 | Python、瀏覽器預覽台，未列明作業系統版本 |
| 費用 | 本機渲染，另計線稿製作成本 |
| 中文 | 範例為簡中，繁中字幕需試排 |
| 離線 | 備妥環境和線稿可在本機製片 |
| 硬體 | 未列最低規格，先試一幕 |
| 維護 | 2026-07-27，可查[變更紀錄](https://github.com/geeklee/srt-whiteboard-animation/commits/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b/) |

## 02. 專案介紹

把一段已有時間碼的旁白做成手繪短片，最費心的是控制觀眾何時看到答案。這套工具讓同一張完成圖分區出現，旁白提到誰，筆尖才開始畫誰。可對照[原始線稿](https://github.com/geeklee/srt-whiteboard-animation/blob/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b/examples/scene-01-monkey-mountain.png)與[猴子山動圖](https://github.com/geeklee/srt-whiteboard-animation/blob/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b/examples/scene-01-monkey-mountain-stream.gif)，觀察場景、小猴、搶香蕉的大猴和旁觀者如何接力。

適合已剪好口播、可以先定稿插圖的知識短片。每幕要確認構圖、區域和先後次序，還得另行核對音軌。若腳本經常重寫，先拿一個完整轉折測試改時間碼需要多少工夫，再決定是否做整支影片。

## 03. 功能詳細介紹

### 字幕分幕與構圖

解析 SRT 時可把目標設為三十秒，容許二十五至三十五秒。讀完分幕建議後，找出橫跨兩幕的因果句，把解釋和結果放在同一幅圖內。先列出要留白的區域，避免最後一個動作沒有空間。

### 逐句安排出場

每個元素都有順序、對應字幕與敘事角色。畫面左側即使放了故事結尾，仍能等到最後一句才畫出。修改旁白時，沿著字幕找到對應物件，連同起始毫秒和繪製長度一起調整。

### 區域與重疊保護

以原圖尺寸和整數像素界定每個區域，另指定要暫時遮住的部分。例如手指蓋在獎品上，畫人物時就要保護獎品輪廓。產生檢查圖，逐區核對交界處有沒有提早透出線條。

### 線稿與上色

每區先畫墨線再補色。一般素材可從網格路徑開始，輪廓清楚的圖能比較骨架路徑。把同一段慢放，檢查筆尖是否跟著墨跡走，以及著色時有沒有蓋住下一個事件的提示。

### 預覽與回改

在瀏覽器開啟預覽台並載入單幕資料夾，可以拖改區域、交換順序、修時間與字幕關聯。存檔後重開，對照第一幀與中段確認修改生效。若換過圖片尺寸，需重新核對座標。

### 逐幕輸出與合併

先輸出單幕 MP4，片尾至少保留半秒完整畫面，讓觀眾讀完因果關係。以分鏡順序列出通過的檔案再合併，有一段旁白改動時就能只重畫那一幕。合併後再查轉場處的聲畫同步。

## 04. 實際應用情境

1. 教學短片先畫問題，再依解說補箭頭，最後才揭露正確結果。
2. 家庭紀錄片用手繪地圖交代移動順序，接回實拍前停留半秒。
3. 把一段課程字幕拆成三張示意圖，試算每分鐘需要多少標註時間。

## 05. 安裝與使用方式

1. 取得專案並閱讀[操作流程](https://github.com/geeklee/srt-whiteboard-animation/blob/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b/SKILL.md)。在根目錄執行 `python scripts/prepare_env.py --check`，缺環境時用 `python scripts/prepare_env.py`，記下 ENV_PY。
2. 執行 `python scripts/parse_srt.py demo.srt --target-sec 30 --min-sec 25 --max-sec 35`，確認分鏡後準備一張暖米底、深灰線條的 PNG。
3. 將 `scene-01.png` 與 `scene-01.annotation.json` 放在同一目錄，用 `assets/preview.html` 開啟並校正。在[官方命令](https://github.com/geeklee/srt-whiteboard-animation/blob/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b/README.md)找到產生檢查圖與單幕渲染的參數，以 ENV_PY 指定的解譯器執行。
4. 核對第一幀空白、中段遮罩和最後停留時間，再用 `merge_scenes.py` 依序合併，放進剪輯軟體對齊旁白。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 剪輯軟體遮罩|只需揭開兩三個區塊|每次改旁白得重拉關鍵影格 |
| 逐格手繪|人物要走動、轉身或改表情|每秒需要多張畫稿 |

## 07. 綜合評價

**值得拿一段有懸念的旁白先試。** 如果完全不看字幕也能從手繪順序看出事件先後，就能保留這種做法。最可能拖慢進度的是重疊物件的標註，第一張圖要故意放一處重疊來測。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 6 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **85** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/geeklee/srt-whiteboard-animation/blob/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b/README.md) · [專案快照 696a724](https://github.com/geeklee/srt-whiteboard-animation/tree/696a7243c0e6ffb6827676e539c2ca5ebae2bf6b) · [回收藏首頁](../README.md)
