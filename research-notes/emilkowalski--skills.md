---
title: "Skills for Designers and Engineers"
repository: emilkowalski/skills
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: collection
research_template: collection
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 82d613b20ae1ef6e8c1951232d8f8edabf784f95
tested: false
item_count: 22
---

# Skills for Designers and Engineers｜22 項

[原始清單](https://github.com/emilkowalski/skills/blob/82d613b20ae1ef6e8c1951232d8f8edabf784f95/README.md) · [分類導覽](../dashboard/ai.md)

依作者 Reference 排列，各標題連到技能範例。支援 `npx skills@latest add emilkowalski/skills`，Claude Code 外掛入口帶有 emil 前綴。

## 技能目錄

### 01．[emil-design-eng](https://aiforui.dev/skills/emil-design-eng)｜介面與動態設計原則

把版面、操作回饋和動態效果放在一起檢查，適合手上已有一個可用畫面，卻說不清為什麼用起來不順的人。以側邊欄為例，請助理說明開啟時應該把視線帶到哪裡，以及關閉後如何讓讀者找回剛才選的項目，再比較不同節奏的差別。

### 02．[animate](https://aiforui.dev/skills/animate)｜從零設計轉場

描述一個元素如何從目前狀態移到下一個狀態，讓助理挑選適合的曲線、時間與變化屬性。例如從小圖打開大圖，先讓人看清兩張圖片之間的關係，再觀察關閉時是否能自然回到原位置。試著連續操作三次，留意動作是否拖慢原本要做的工作。

### 03．[animate-expo](https://aiforui.dev/skills/animate-expo)｜手機原生動畫

專門處理 React Native 與 Expo 的操作，包括手勢、底部面板、觸覺回饋和換頁動作。拿滑動收起清單當例子，觀察手指放開時的速度和面板最後停下來的地方，並檢查應用程式正在載入資料時，畫面是否仍能穩定跟隨手指。

### 04．[review-animations](https://aiforui.dev/skills/review-animations)｜審查現有動態

用作者整理的規則逐一檢查已經完成的動畫。適合在正式展示之前，請助理指出哪個動作開始得太晚、結束得太突然，或與另一個元素的速度互相干擾。保留一段修改前的錄影，之後在相同視窗大小和操作速度下重播比較，觀察滑鼠放開後的最後幾格。

### 05．[improve-animations](https://aiforui.dev/skills/improve-animations)｜安排改善順序

一次盤點整個介面的動態效果，把每項問題整理成可以單獨處理的計畫，並依優先順序排列。適合產品頁面很多，沒辦法一次全部修改的情況。可以先看每天都會碰到的導覽和選單，再把偶爾出現的慶祝動畫排到後面，逐項安排驗收。

### 06．[find-animation-opportunities](https://aiforui.dev/skills/find-animation-opportunities)｜尋找值得動的地方

讓助理在現有操作流程中找出加入動態後可以幫助理解的轉折，也指出哪些地方維持靜止比較好。以拖動待辦事項為例，鄰近項目的讓位能暗示插入位置，讓使用者預知放手後的順序。如果每一個項目都在閃動，反而可能讓人找不到剛才移動的那一筆。

### 07．[remove-animations](https://aiforui.dev/skills/remove-animations)｜移除多餘動畫

針對反覆操作時會累積等待的效果提出刪減建議，例如鍵盤快捷鍵後的延遲、每個區塊的淡入，以及滑過一整排提示時每次都得等的停頓。可以記錄完成十次相同操作要花多久，再看拿掉過場後是否仍能辨識操作有沒有成功，尤其注意選取狀態是否清楚。

### 08．[choreograph](https://aiforui.dev/skills/choreograph)｜多元素節奏

當標題、圖示、背景與控制按鈕要一起進場時，先決定哪個元素引導視線、哪些可以同步出現，以及哪些應留在原處。以打開商品詳情為例，先讓原本點擊的商品維持視覺連續，再逐步顯示補充資料，檢查購買按鈕何時能開始操作。

### 09．[animation-performance](https://aiforui.dev/skills/animation-performance)｜查找卡頓

處理動態過程出現的掉幀和不連續。可先錄下同一條清單在快速滑動、開啟圖片和載入其他資料時的反應，讓助理找出哪些畫面更新特別容易產生停頓。改善後仍要用相同資料量和同一部裝置重看，才容易分辨效果是否真的穩定。

### 10．[animation-vocabulary](https://aiforui.dev/skills/animation-vocabulary)｜描述動作的詞彙

當「更自然」這類要求無法帶來預期效果，可以使用這份技能把想法拆成移動方向、起始速度、減速方式和結束狀態。試著描述同一張卡片是跟著手勢移動，還是點擊後自行展開，觀察助理能否根據操作方式提供兩種不同的動作規格。

### 11．[apple-design](https://aiforui.dev/skills/apple-design)｜把平台設計原則帶到網頁

整理 Apple 開發者大會中與介面和流暢動作相關的設計觀念，協助判斷哪些方式可以用在網頁上。可以從一張照片展開為全螢幕的過程開始，檢查畫面是否保有原始位置的線索，同時確認滑鼠和鍵盤使用者也能順利離開，回到同一張縮圖。

### 12．[gestures](https://aiforui.dev/skills/gestures)｜手勢與中斷

用於拖曳、滑動和抽屜面板等動作，重點是元件要貼著手指，鬆手時保留速度，而且移動到一半還能再抓住。測試時先慢慢拖曳再快速放開，接著立刻反向操作，看看元件是否突然跳到另一個位置，或必須等上一段動畫完全結束。

### 13．[pick-ui-library](https://aiforui.dev/skills/pick-ui-library)｜挑選介面元件庫

從作者常用的程式庫中找適合目前需求的選項，省去從頭製作一般提示、選單或對話框的時間。先列出專案使用的框架、是否需要鍵盤操作和樣式調整，再要求比較維護狀態及既有依賴，避免為了單一小元件增加整套重複功能。

### 14．[ui-research](https://aiforui.dev/skills/ui-research)｜調查既有產品

在動手設計前，先觀察成熟產品怎麼處理同一個操作問題，最後整理成一個有明確數值和理由的建議。例如比較搜尋框輸入後要多久顯示建議清單、一次列出幾筆。需要交給另一位助理接手時，可以要求另外產生含這些條件的工作說明。

### 15．[prototype](https://aiforui.dev/skills/prototype)｜同場比較多種原型

對同一個元件製作方向明顯不同的版本，並提供可以立即切換的介面。以筆記目錄為例，先固定相同的標題、日期和分類，分別試用側欄、卡片與表格，記錄哪一種最快找到上週看過的文章，避免只依第一眼的美觀程度選擇。再用較小的螢幕複查一次。

### 16．[mobile-native](https://aiforui.dev/skills/mobile-native)｜改善手機網頁操作

檢查觸控後一直保留的滑鼠狀態、點擊閃光、輸入欄自動縮放和手機瀏覽器高度變化。適合桌面版看起來正常，拿到手機卻常被鍵盤或底部安全區擋住按鈕的情況。可用直式與橫式各填一次表單，核對最後一欄能否操作，以及送出按鈕是否始終看得見。

### 17．[break-ui](https://aiforui.dev/skills/break-ui)｜用極端資料檢查版面

準備很長的姓名、只有一個字的名稱、特殊格式的電子郵件、空清單與超大數字，查看介面是否還能完整顯示。可以把日常使用的繁中標題與長英文網址放在同一列，特別檢查窄螢幕下的省略符號、換行和按鈕是否互相重疊，並測試放大字級的情況。

### 18．[fix-layout-shift](https://aiforui.dev/skills/fix-layout-shift)｜修正載入時的跳動

讓助理用較慢的網路條件檢視桌面和行動版頁面，記錄初次載入或互動後突然移位的元件。像是圖片晚到讓原本準備點擊的按鈕往下跑，就要查明預留空間的方式。可要求附上修正前後影片，確認處理到真正的位移來源，並記下畫面穩定所需的時間。

### 19．[interrupt-ui](https://aiforui.dev/skills/interrupt-ui)｜中途改變操作

刻意在每個動畫進行到一半時再做一次操作，找出忽略點擊、重新播放或直接跳到終點的元件。例如側邊面板剛滑出就立刻按關閉，或連續點兩次展開。除了看視覺效果，也要確認面板關閉後焦點和鍵盤操作真的回到原先位置。

### 20．[learn-taste](https://aiforui.dev/skills/learn-taste)｜累積設計偏好

工作結束時整理使用者提出的設計修正和自己手動改過的細節，把偏好和理由寫入 DESIGN.md，供下次任務參考。若同一種圓角只適合特定卡片，請把使用範圍一起記下來，以免一次性的修改意外成為所有頁面的通用規定。

### 21．[ask-emil](https://aiforui.dev/skills/ask-emil)｜查詢技能搭配

遇到「整體不好操作」這種還沒找到原因的問題，可以先說明裝置、使用步驟和最讓人困擾的現象，讓它選出適合的技能與呼叫順序。例如先找手機上的版面跳動，再評估是否需要增加過場。得到選擇理由後，就能逐項核對改善成果。

### 22．[ask-sonner](https://aiforui.dev/skills/ask-sonner)｜Sonner 提示元件指南

專門協助使用 Sonner 通知元件，涵蓋設定、樣式、常見使用方式和故障排除。可先描述儲存文件時希望出現的提示，區分處理中、成功與失敗三種狀態，再檢查連續儲存時是否出現多個過期訊息，並保留使用者重試的入口。

[官方使用說明](https://github.com/emilkowalski/skills/blob/82d613b20ae1ef6e8c1951232d8f8edabf784f95/README.md) · [版本 82d613b](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
