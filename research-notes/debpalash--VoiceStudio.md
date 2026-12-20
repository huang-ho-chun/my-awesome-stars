---
title: "VoiceStudio"
repository: debpalash/VoiceStudio
category: 影片、音訊與內容生成
tags: [語音製作工作站, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 9a4bdeb85c02bdc60c7f1378c03da728a2177d3e
tested: false
confidence: 中
feature_count: 10
score: 92
priority: P1
---

# VoiceStudio｜在 Windows 本機試錄旁白、轉錄訪談與製作多語配音

**92 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/debpalash/VoiceStudio) · [分類導覽](../dashboard/media.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [用文字試做旁白](#用文字試做旁白)
- [從參考錄音建立聲音](#從參考錄音建立聲音)
- [用文字設計聲線](#用文字設計聲線)
- [轉錄音檔與浮動聽寫](#轉錄音檔與浮動聽寫)
- [影片翻譯與多人配音](#影片翻譯與多人配音)
- [製作有聲書與批次工作](#製作有聲書與批次工作)
- [製作歌曲與配樂](#製作歌曲與配樂)
- [下載模型與切換加速](#下載模型與切換加速)
- [重用處理設定](#重用處理設定)
- [分辨本機與跨機功能](#分辨本機與跨機功能)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/README.md) · [發行頁](https://github.com/debpalash/VoiceStudio/releases) |
| 類型 | 語音製作工作站 |
| 平台 | [桌面版](https://github.com/debpalash/VoiceStudio/releases/latest)支援 Windows 10/11 x64、Linux x64、macOS 13.3 以上 Apple Silicon |
| 費用 | 本機基本版免費免帳號，Pro 另計 |
| 中文 | 語言選單與語音引擎分開，台灣口音需試聽 |
| 離線 | 模型下載後可本機處理 |
| 硬體 | 可用 CPU，部分引擎支援 CUDA、Metal 或 Vulkan，記憶體需求依模型而異 |
| 維護 | 2026-12-20，可查[變更紀錄](https://github.com/debpalash/VoiceStudio/commits/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/) |

## 02. 專案介紹

錄教學影片時，旁白常在畫面剪好後才發現缺一句解說。VoiceStudio 把文字轉語音、參考聲音、聽寫、轉錄與影片配音放在同一個桌面工具，適合先用短文試聽，再把確認過的段落排入佇列。長篇內容也能分成故事或有聲書工作，減少為了一句修正反覆處理整份原稿。

對繁中使用者，最值得先驗證的是數字、英文縮寫、台灣用詞與說話速度。介面能換語言，模型可選擇下載，但各引擎能處理的語言和運算裝置不同。建議留下引擎名稱、輸入文字及成品，日後補錄才有基準。

## 03. 功能詳細介紹

### 用文字試做旁白

在 Voice cloning 工作區選示範聲音，輸入一小段含中英混排的句子生成語音。先比較句號、逗號和分行帶來的停頓，再按[表達方式指南](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/expressive-speech.md)查看所選引擎支援的控制方式。

### 從參考錄音建立聲音

準備自己的乾淨人聲或已取得同意的錄音，避開背景音樂、殘響和其他人說話的段落。加入參考後先用一句沒有出現在原錄音的文字測試，核對咬字和音色，雜訊明顯時先看[錄音品質說明](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/audio-quality.md)。

### 用文字設計聲線

沒有合適錄音時，可依[Voice design 指南](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/electron-voice-design.md)描述想要的音色和語氣。試做說明型旁白時，讓幾種聲線朗讀同一段內容，逐一比較中文斷句、英文名稱和長句末尾是否清晰。

### 轉錄音檔與浮動聽寫

錄好的訪談可走本機轉錄，短句草稿則用浮動聽寫工具。先錄一段帶專有名詞和時間的句子，與原音逐字核對。若辨識模型的速度或語言不合適，可查 [whisper.cpp 指南](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/engines/whisper-cpp.md)。

### 影片翻譯與多人配音

在[影片配音工作區](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/electron-dubbing.md)以原片語音的時間為基礎安排譯文。兩人以上先依[多人指南](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/dubbing/multi-speaker-guide.md)核對角色對應，再檢查插話與停頓。譯文太長可先縮句，最後按[匯出說明](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/dubbing/export.md)輸出。

### 製作有聲書與批次工作

用故事或有聲書流程按章節整理長篇文字，將待生成項目送進佇列。第一次先做一章，確認章名、標點、外文人名的念法與章節交界，再安排其餘內容。保留段落編號，方便把修訂版音訊放回原位置。

### 製作歌曲與配樂

在 Music 裡選 Make Music，依 [ACE Music 模型說明](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/engines/ace-music-flash.md)準備本機音樂引擎，可做純器樂或歌曲。用於講解時先取一小段配樂疊在旁白下，確認主要旋律沒有蓋過人聲。

### 下載模型與切換加速

從 Model Manager 選引擎或模型包，預設 VoiceStudio 使用 OmniVoice，下載前會提示。Windows 或 Linux 的 OmniVoice GGUF 可自選 GPU 和模型大小，其他 GGUF 需核對 Vulkan 支援。AMD ROCm 屬實驗功能，並非所有 RX 6000 都適用。

### 重用處理設定

固定任務可先存成可重用流程，再用監看資料夾處理新檔案。需要其他工具送件時，有[本機 API](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/speech-platform.md)、[MCP](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/mcp.md)與[命令列入口](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/install/script.md#terminal-command)。先用獨立測試資料夾確認相同名稱的輸入與輸出如何區分。

### 分辨本機與跨機功能

個人單機先用免費版。需要把工作派給自己其他電腦的 GPU 時，再看 [Pro](https://voicestudio.sh/pro) 的帳號與裝置限制。查核版將 Cloud 列為尚未推出的託管服務，不能把雲端排程當成桌面版現成功能。

## 04. 實際應用情境

1. 從已剪好的教學影片取一段十五秒空檔，試做兩種繁中旁白，對照畫面操作落點與句尾是否超時。
2. 把自己錄的訪談片段先轉成逐字稿，校對姓名和型號，再依人物測一輪雙語配音，核對發言順序。
3. 將同一篇文章分段排入有聲書佇列，修改其中一段後重新生成，檢查前後段音色、語速與空白時間。

## 05. 安裝與使用方式

1. Windows 先到[發行頁](https://github.com/debpalash/VoiceStudio/releases/latest)選 x64 安裝程式，依[平台指南](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/install/windows.md)設定。Windows ARM 為實驗版本，Intel Mac 需連接另一台電腦的後端。
2. 從示範聲音開始，只下載一個需要的模型。先用短句確認有聲音，再比對含日期、專案名稱和英文縮寫的繁中稿。
3. 若生成失敗或太慢，先核對[模型下載](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/downloading-models.md)和[引擎支援](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/feature-catalog.md)，再對照 [AMD 限制](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/install/windows-rocm.md)或改試 CPU。
4. 舊版 0.5.3 以前的 Tauri 使用者，按[遷移指南](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/docs/electron-migration.md)另外安裝新版，再檢查舊專案和聲音是否仍可使用。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 現有 Whisper 轉錄流程|只需要音訊轉文字與時間碼|配音及聲線設計需其他工具 |
| 自行錄音加剪輯軟體|需要精準語氣和真實情緒|修稿要重新錄音並匹配環境音 |

## 07. 綜合評價

**建議先試短句旁白和本機轉錄。** 同一台 Windows 電腦能串起兩項工作時，才值得增加模型和批次流程。若只是整理逐字稿，原有轉錄工具已足夠，無須先下載整套模型。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **92** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/debpalash/VoiceStudio/blob/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e/README.md) · [專案快照 9a4bdeb](https://github.com/debpalash/VoiceStudio/tree/9a4bdeb85c02bdc60c7f1378c03da728a2177d3e) · [回收藏首頁](../README.md)
