---
title: "Phasyn Studio"
repository: phasyn/phasyn-studio
category: 影片、音訊與內容生成
tags: [生成式剪輯, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: c0528375d421c5098bb82cea0770dcd8969e2023
tested: false
confidence: 中
feature_count: 9
score: 75
priority: P3
---

# Phasyn Studio｜在本機生成帶聲音的短鏡頭並剪成影片

**75 / 100 · P3 · ★★★**　[官方專案](https://github.com/phasyn/phasyn-studio) · [分類導覽](../dashboard/media.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [從文字建立有聲鏡頭](#從文字建立有聲鏡頭)
- [使用圖片與聲音參考](#使用圖片與聲音參考)
- [獨立製作參考圖片](#獨立製作參考圖片)
- [並排比較不同版本](#並排比較不同版本)
- [修補既有片段](#修補既有片段)
- [用時間軸完成剪輯](#用時間軸完成剪輯)
- [組合多個風格模型](#組合多個風格模型)
- [從影片訓練風格](#從影片訓練風格)
- [接續訓練與比較強度](#接續訓練與比較強度)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/README.md) · [發行頁](https://github.com/phasyn/phasyn-studio/releases) |
| 類型 | 生成式剪輯 |
| 平台 | Linux、NVIDIA 顯示卡、相容 CUDA 13.0 的驅動程式 |
| 費用 | 程式可下載，模型需另取，另有運算成本 |
| 中文 | 介面支援繁體中文、英文與日文 |
| 離線 | 以本機運算為主，需先下載模型 |
| 硬體 | 官方測過 RTX 3060、5080、DGX Spark，訓練另需大量記憶體 |
| 維護 | 2026-11-22，可查[變更紀錄](https://github.com/phasyn/phasyn-studio/commits/c0528375d421c5098bb82cea0770dcd8969e2023/) |

## 02. 專案介紹

做一支短片時，同一個鏡頭往往要試好幾次，才能決定哪一版的動作和聲音最自然。Phasyn Studio 把描述鏡頭、產生候選、左右比較、放進時間軸及輸出影片接在一起。可以先用一張自己的照片或一段影片當參考，再從多個結果挑出要保留的片段。

它的前提是有合適的 Linux 與 NVIDIA 環境。官方列出的測試裝置代表跑過部分工作，並未提供每種解析度或訓練需求的完整對照表。若目前只有 Windows 剪輯電腦，先確認是否已有可用的 Linux 主機，再評估自架生成工作站的時間與儲存空間。

## 03. 功能詳細介紹

### 從文字建立有聲鏡頭

在[鏡頭工作區](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/docs/images/shot-workspace.webp)描述主體、動作、取景與聲音。先固定一個簡單動作，再調整運鏡或氣氛，便於判斷哪句描述有效。若要接在真實素材旁，先比對光線和環境聲是否協調。

### 使用圖片與聲音參考

可以提供自己的圖片、短片和聲音作為參考，引導新鏡頭的外觀或聲音。建議先只用單一參考，核對主體、背景與聲音的一致性，再加入第二種材料，避免結果變差時難以追查原因。

### 獨立製作參考圖片

在 [Image Studio](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/docs/images/image-studio.webp) 從文字建立圖片，或基於現有圖像修改。先決定畫面的構圖、道具和色調，再將圖當作影片參考，可減少為了調整單一畫面而反覆生成整段影片。

### 並排比較不同版本

從[候選比較畫面](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/docs/images/shot-takes-compare.webp)查看同一鏡頭的兩個版本。先核對動作完成度、轉身時外觀與聲畫一致性，再挑出較好的版本剪入影片。若首尾幀要接其他素材，也要檢查銜接位置。

### 修補既有片段

可對已有的候選結果補細節、讓動作更平順、更換聲音或延長鏡頭。若只是結尾停留時間不足，先延長再比較原片；若畫面合適但聲音搶過旁白，可只重做聲音，保留原有運鏡。

### 用時間軸完成剪輯

進入[剪輯工作區](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/docs/images/edit-workspace.webp)排列和裁切鏡頭，補上轉場、文字、字幕與音樂，再從[輸出視窗](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/docs/images/export-dialog.webp)產生影片檔。文件未列出完整輸出編碼表，需要特定交付格式時先用短片確認。

### 組合多個風格模型

可在影片模型的元件設定疊加最多四個 LoRA，其中最多一個加速型。先用相同提示生成未套用的版本，再逐一增加風格和強度，觀察人物外觀、細節與動作變化，避免一次堆太多設定。

### 從影片訓練風格

實驗性的 Inference Studio → LoRA training 會切片、略過轉場和靜止段落、自動加描述、留出評估片段並遮蔽字幕與標誌。需另備 H3 權重及大容量記憶體的 GPU 節點，不能用一般短片生成成功推論一定能訓練。

### 接續訓練與比較強度

訓練分段執行，可在中斷後接續，完成後用相同提示並排比較不同強度。選擇保留會將風格登記到可選的生成路徑，也可捨棄。驗收時優先看未參與訓練的鏡頭，檢查能否呈現同樣的運鏡特色。

## 04. 實際應用情境

1. 用自己拍的靜物照製作兩版片頭，分別比較推近與固定鏡頭的效果。
2. 將三個候選鏡頭剪成十秒短片，替其中一個換音效並檢查轉場音量。
3. 用一組自有素材測試相同風格在不同場景能否維持一致，確認後才評估訓練。

## 05. 安裝與使用方式

1. 先看[繁中說明](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/README.zh-Hant.md)和[安裝條件](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/INSTALL.md)。官方要求 Linux 與 NVIDIA 環境，未確認 Windows 原生支援。
2. 在符合條件的電腦下載專案，從專案目錄執行 `./install.sh --dry-run` 先查看可用顯卡、模型與功能安排，確認儲存空間再決定是否執行 `./install.sh`。
3. 若採手動安裝，依[詳細設定](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/docs/install.md)分別配置 controller 與運算節點，完成模型下載後開啟 `http://127.0.0.1:8080`。
4. 先做一個短鏡頭並輸出，確認有畫面、聲音與可播放檔案。記下生成等待時間及空間用量，再試多個候選版本。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 既有剪輯軟體|已經有足夠的實拍素材|缺少的鏡頭需另外拍攝或製作 |
| Openjutsu|保留原始動作，修改某個人物或物件|需另準備 ComfyUI 和對應模型 |

## 07. 綜合評價

**先核對硬體，再決定是否實測。** 生成與剪輯都在同一環境，適合長期做原創短片的人。若現有電腦只需要剪實拍片段，維持原本工具最省工。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 23 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 11 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **75** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/phasyn/phasyn-studio/blob/c0528375d421c5098bb82cea0770dcd8969e2023/README.md) · [專案快照 c052837](https://github.com/phasyn/phasyn-studio/tree/c0528375d421c5098bb82cea0770dcd8969e2023) · [回收藏首頁](../README.md)
