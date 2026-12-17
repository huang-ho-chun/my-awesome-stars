---
title: HelloGitHub
repository_id: 58028038
repository: 521xueweihan/HelloGitHub
category: 資源合集
tags:
- 中文月刊
- 工具探索
- 開源清單
license: CC-BY-NC-ND-4.0
resource_type: collection
research_template: collection
template_updated: '2026-12-17'
research_template_version: '1.0'
research_level: A
research_status: completed
last_reviewed: '2026-12-17'
reviewed_commit: 10518f58df8ff9af85faab422975f7e124e310d9
tested: false
score: 85
priority: P2
confidence: 中
---

# HelloGitHub｜第 128 期，做教學筆記與短片值得看的 5 個資源

[本期圖文版](https://hellogithub.com/periodical/volume/128) · [本期文字版](https://github.com/521xueweihan/HelloGitHub/blob/10518f58df8ff9af85faab422975f7e124e310d9/content/HelloGitHub128.md) · [歷期目錄](https://github.com/521xueweihan/HelloGitHub#内容)

**要錄下操作，先看 Snow Shot。已有教材想改成互動課程，先看 Papermorph。只想找一個能立刻預覽的特效，直接開 [pixelfx 動畫圖庫](https://patch-gg.github.io/pixelfx/)。**

HelloGitHub 是中文開源月刊，收錄工具、教材、書籍和實作專案。本篇從第 128 期的 41 個項目中，挑出 5 個與筆記、影片及動畫創作有關的資源，依用途整理。另將全期名單與這份收藏庫比對，方便略過已經研究過的項目。

## 從手邊的素材挑工具

| 手邊有什麼 | 直接前往原專案 | 可以得到什麼 | 收藏庫狀態 |
|---|---|---|---|
| 一段要示範的電腦操作 | [05 · Snow Shot](https://github.com/mg-chao/snow-shot) | 長截圖、標示過的步驟圖、錄影或 GIF | 本庫未見 |
| 一批本機 Markdown 筆記 | [06 · ArcMD](https://github.com/Ciao1019/ArcMD) | 在桌面編輯器中開啟和編修筆記 | 本庫未見 |
| 一個缺少動態效果的遊戲畫面 | [13 · pixelfx](https://github.com/patch-gg/pixelfx) | 可換色、預覽與匯出影格圖集的像素特效 | [已有筆記](patch-gg--pixelfx.md) |
| 一章 PDF 教材或一篇故事 | [28 · Papermorph](https://github.com/DozenTwelve/Papermorph) | 互動網頁課程，或搭配字幕的影片 | 本庫未見 |
| 已完成的產品頁面 | [29 · video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 有分鏡與配樂的產品短片，後續還能調整鏡頭 | [已有筆記](Vincentwei1021--video-shotcraft.md) |

## 三個本庫還沒收錄的候選

### Snow Shot｜想省下截圖、標記、貼回筆記的時間

**最值得先看。** 官方提供 Windows 和 macOS 版本。碰到很長的設定頁，可用捲動截圖保存全貌，把需要對照的區域釘在其他視窗上，再用本機 OCR 擷取選項名稱。只要交代滑鼠點哪裡，幾秒鐘的 GIF 通常比整支教學影片更好回查。

先拿一頁繁中設定畫面試試。核對長截圖的接縫有沒有重複、辨識出的選項能不能直接貼進筆記。若只是偶爾截一張圖，現有截圖工具就夠用。[查看發行版本](https://github.com/mg-chao/snow-shot/releases)

### Papermorph｜想把講義做成能跟著理解的內容

它提供 Claude Code 與 OpenCode 的 Skill，能把教材做成帶旁白、圖解與練習的網頁，也提供影片與字幕輸出。適合處理「一張圖需要分步解釋」的內容，例如把一個流程圖拆成幾個連續動作。若只想從 PDF 找出幾句文字，先看已有的 [MarkItDown 筆記](microsoft--markitdown.md)，可以省掉製作整堂課的工作。

初次評估只需一頁自製講義。最值得看的細節是旁白提到某個步驟時，畫面是否正好指向同一處，以及繁中字幕有沒有被切錯。[查看官方示例](https://github.com/DozenTwelve/Papermorph#readme)

### ArcMD｜想換一個打開 Markdown 的方式

這是本機 Markdown 編輯器，官方列有 Windows 版本。如果常為了看一份單獨的筆記而切換整座筆記庫，可以先用它開一個資料夾副本。挑一篇包含相對路徑圖片、表格與內部連結的文章，來回存檔一次，確認內容仍能由原編輯器讀取。

若主要需求是把一篇文章交給別人校稿或列印，先比較已有的 [Arya 筆記](nicejade--markdown-online-editor.md)。兩者都能接觸 Markdown，但挑選時更重要的是你要繼續編修原檔，還是另外交付 Word 或 PDF。[查看 ArcMD 發行版本](https://github.com/Ciao1019/ArcMD/releases)

## 已收藏的資源，什麼時候再打開？

本期 41 個專案中，有 5 個名稱與本庫 README 的擁有者及專案名稱完全相符。上表的 pixelfx 與 video-shotcraft 已包含在這 5 個裡。

| 回到原筆記 | 值得重看的時機 |
|---|---|
| [pixelfx](patch-gg--pixelfx.md) | 已經有場景，只缺火焰、傳送門或天氣效果，先從圖庫預覽 |
| [video-shotcraft](Vincentwei1021--video-shotcraft.md) | 已有可操作的產品頁，想把幾個功能剪成介紹短片 |
| [Claude Code Game Studios](Donchitos--Claude-Code-Game-Studios.md) | 想把遊戲企劃、美術、實作和測試分工整理起來 |
| [geo-sleuth](Oldcircle--geo-sleuth.md) | 想研究公開地景照片中的地形或地圖線索 |
| [Modern Web Guidance](GoogleChrome--modern-web-guidance.md) | 要查網頁功能的瀏覽器相容性、效能或無障礙做法 |

## 下次找資源，從哪裡開始？

- 還不知道工具叫什麼，先從 [HelloGitHub 歷期目錄](https://github.com/521xueweihan/HelloGitHub) 看圖和短介。中文搜尋沒命中時，可換成簡體字或格式名稱，例如用「录屏」或「GIF」找螢幕錄影。
- 已經知道要查哪一類工具，改用 [Awesome 的主題索引](sindresorhus--awesome.md) 往下找，省去逐期翻閱。
- 已經知道專案名稱，直接看原作者的文件與發行版本。月刊以每月 28 日為預定發刊日，舊文章的功能描述可能落後。

**合集參考價值 85／100 · P2**　適合從中文實例認識新工具，也能用期數回查原文。取捨在於資料分散於各期，實際支援平台與輸出品質仍需個別確認。此分數只評估月刊本身。

本篇依月刊及五個精選專案的官方說明整理，未安裝或測試。比對日期為 2026-12-17，範圍為本庫 README，未比對帳號即時 Stars 或更名前的別名。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 精選實用性 | 17 | 20 |
| 與現有收藏互補性 | 10 | 15 |
| 查找便利 | 10 | 10 |
| 閱讀成本 | 10 | 10 |
| 更新情況 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **85** | **100** |

</details>

[官方月刊](https://github.com/521xueweihan/HelloGitHub) · [查核版本](https://github.com/521xueweihan/HelloGitHub/tree/10518f58df8ff9af85faab422975f7e124e310d9) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)
