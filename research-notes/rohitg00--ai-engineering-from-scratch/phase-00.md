---
title: AI Engineering from Scratch · Phase 00
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 0
lesson_count: 13
---

# AI Engineering from Scratch｜階段 00．環境與工具（13 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜開發環境 · Dev Environment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/01-dev-environment/docs/en.md)

課程涵蓋 Python、TypeScript 和 Rust，這堂先釐清各自的執行環境與工具鏈。若在終端機看得到版本，編輯器卻找不到套件，可以從執行檔路徑、目前資料夾與專案設定逐一核對，避免在不同位置重複安裝相同工具。

## [第 02 課｜版本控制與協作 · Git & Collaboration](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/02-git-and-collaboration/docs/en.md)

兩人同時修改一份實驗筆記，如何保留雙方的改動又能回到原來的版本？這堂介紹 Git 的提交、分支與合併概念。可從一個小型修改觀察工作目錄與已提交內容的差異，再用版本紀錄確認某次實驗究竟改動了哪些設定和文件。

## [第 03 課｜顯示卡與雲端環境 · GPU Setup & Cloud](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md)

訓練模型前，需要知道目前環境能否使用加速器、記憶體容量是否足夠，以及框架看見的是哪一張裝置。這堂以 Python 為練習入口，介紹本機與雲端的選擇。若只偶爾執行大規模實驗，還要把搬移資料與閒置計費的時間列入比較。

## [第 04 課｜介面與金鑰 · APIs & Keys](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md)

應用程式要使用外部模型，通常需設定服務位置、模型名稱和驗證資訊。這堂介紹如何區分請求內容與帳戶設定。當同一段請求在兩台電腦表現不同，可先核對環境變數是否正確載入，以及目前帳戶是否有權使用該服務，排查時不必公開金鑰。

## [第 05 課｜互動式筆記本 · Jupyter Notebooks](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/05-jupyter-notebooks/docs/en.md)

Jupyter 把解說、執行區塊和結果放在同一份文件中，適合逐步觀察資料。這堂提醒讀者留意執行順序與記憶中的變數。若畫面上的圖表看似正確，從頭開始卻無法重現，可檢查是否跳過資料準備，或先前執行的區塊留下舊狀態。

## [第 06 課｜隔離套件環境 · Python Environments](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/06-python-environments/docs/en.md)

兩個專案可能需要同一個套件的不同版本，直接共用整台電腦的設定容易互相影響。這堂介紹 Python 環境的用途，以及如何從命令列確認使用中的環境。換機時可以先核對相依套件及版本清單，再比對實際啟用的執行檔位置。

## [第 07 課｜以容器重現環境 · Docker for AI](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md)

一個人工智慧專案除了套件，還可能依賴特定作業系統元件。這堂用 Docker 說明如何把執行條件整理成可以重建的環境。閱讀時可區分映像檔、執行中的容器與另外掛載的資料夾，尤其要弄清楚容器結束後，模型權重和實驗成果會保存在哪裡。

## [第 08 課｜編輯器設定 · Editor Setup](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/08-editor-setup/docs/en.md)

準備編輯器時，可以先讓程式執行、錯誤提示與格式整理採用相同的專案設定。這堂介紹開發工具在日常工作中的角色。若檔案能直接執行，畫面卻一直標示找不到套件，就要檢查編輯器使用的環境，以及工具是否以正確的資料夾作為起點。

## [第 09 課｜資料管理 · Data Management](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/09-data-management/docs/en.md)

模型結果突然變好，有可能只是換了一批測試資料。這堂從資料管理角度說明保存原始檔、記錄版本與區分處理後成果的重要性。以影像分類為例，可以將照片來源、類別、資料切分及前處理方式一起記錄，之後才能重建同一份實驗資料。

## [第 10 課｜終端機與命令列 · Terminal & Shell](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md)

這堂介紹終端機如何接收指令、辨認目前目錄並把結果交給下一個工具。從查找一份實驗紀錄開始，可以分辨檔案名稱、相對路徑與絕對路徑的用途。若在不同視窗執行相同指令得到不同結果，便知道先確認工作位置和使用中的環境。

## [第 11 課｜人工智慧常用的Linux環境 · Linux for AI](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md)

許多雲端運算環境使用 Linux，這堂整理閱讀伺服器文件時常遇到的目錄、程序與權限概念。假設訓練工作已在背景執行，可以分別了解它使用哪些資源、紀錄寫到哪裡，以及目前帳戶能否讀取結果，減少把環境問題誤認成模型故障。

## [第 12 課｜除錯與效能分析 · Debugging & Profiling](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md)

程式能跑完卻很慢時，先將時間分成讀取資料、前處理、模型運算和寫入結果幾部分。這堂用 Python 說明錯誤追蹤與效能分析各適合回答哪些問題。若大半時間花在讀檔，換用更強的加速器也未必有明顯幫助，需要依觀察結果選擇改善方向。

## [第 13 課｜人工智慧工程的Python基礎 · Python for AI Engineering](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/00-setup-and-tooling/13-python-for-ai-engineering/docs/en.md)

把一批不同來源的資料讀入、整理欄位，再交給模型處理，是許多人工智慧專案共有的工作。這堂以 Python 的資料結構和函式為主，讓讀者理解如何拆分可重複的處理步驟。可以特別觀察缺值、空清單和型別不一致時各步驟如何處理。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
