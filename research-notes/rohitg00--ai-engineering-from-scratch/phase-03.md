---
title: AI Engineering from Scratch · Phase 03
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 3
lesson_count: 13
---

# AI Engineering from Scratch｜階段 03．深度學習核心（13 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜感知器 · The Perceptron: Where It All Started](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/01-the-perceptron/docs/en.md)

先用一條直線把兩種資料分開，觀察判斷錯誤後如何調整權重與偏差。當正反兩組資料交錯排列，就能看出單一感知器難以表示的規則，理解為何需要多層結構。想對照實作時，可看 Python、TypeScript、Rust、Julia 範例，配套文件有[skill-perceptron](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/01-the-perceptron/outputs/skill-perceptron.md)。

## [第 02 課｜多層網路與前向傳播 · Multi-Layer Networks & Forward Pass](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/02-multi-layer-networks/docs/en.md)

一批資料進入網路後，各層依序進行加權、平移與非線性轉換。逐層記錄輸入和輸出的形狀，有助理解前一層產生的特徵如何成為下一層預測的材料。這堂的程式示例採用 Python、TypeScript、Julia，延伸材料有[prompt-network-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/02-multi-layer-networks/outputs/prompt-network-architect.md)。

## [第 03 課｜反向傳播 · Backpropagation from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/03-backpropagation/docs/en.md)

從最終誤差開始，沿計算順序往回追查各參數對結果的影響。利用簡單的小型網路對照梯度和實際微小擾動造成的變化，能找出連鎖律中容易漏掉的乘數。依官方目錄，本課使用 Python、TypeScript、Rust、Julia，隨課附上[prompt-gradient-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/03-backpropagation/outputs/prompt-gradient-debugger.md)。

## [第 04 課｜啟動函數 · Activation Functions: ReLU, Sigmoid, GELU & Why](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/04-activation-functions/docs/en.md)

ReLU、Sigmoid 和 GELU 都能引入非線性，但對負值、大幅輸入和接近零的區域有不同反應。比較曲線與斜率，便能理解選擇函數時為何要注意梯度是否容易傳遞。教材列出的練習語言包括 Python、TypeScript、Julia，另附[prompt-activation-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/04-activation-functions/outputs/prompt-activation-selector.md)。

## [第 05 課｜損失函數 · Loss Functions: MSE, Cross-Entropy, Contrastive](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/05-loss-functions/docs/en.md)

預測連續數值、選擇正確類別和拉近相似樣本的距離，各需要不同的錯誤衡量方式。這堂以均方誤差、交叉熵與對比損失連結模型輸出和實際學習目標。官方範例使用 Python、TypeScript、Julia，搭配[prompt-loss-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/05-loss-functions/outputs/prompt-loss-debugger.md)、[prompt-loss-function-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/05-loss-functions/outputs/prompt-loss-function-selector.md)。

## [第 06 課｜最佳化器 · Optimizers: SGD, Momentum, Adam, AdamW](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/06-optimizers/docs/en.md)

比較基本隨機梯度下降、累積過往更新方向的動量法，以及會依參數調整步幅的 Adam。接著觀察 AdamW 如何處理權重衰減，理解相同學習率下的路徑差異。本課可參考的語言有 Python、TypeScript、Julia，另可查閱[prompt-optimizer-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/06-optimizers/outputs/prompt-optimizer-selector.md)。

## [第 07 課｜正則化與批次正規化 · Regularization: Dropout, Weight Decay, BatchNorm](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/07-regularization/docs/en.md)

隨機停用神經元、限制權重大小和調整中間特徵分布，分別改變訓練的不同環節。可對照模型訓練與推論模式，釐清哪些統計量和隨機操作需要切換。想對照實作時，可看 Python、TypeScript、Julia 範例，配套文件有[prompt-regularization-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/07-regularization/outputs/prompt-regularization-advisor.md)。

## [第 08 課｜權重初始化 · Weight Initialization & Training Stability](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/08-weight-initialization/docs/en.md)

如果每層的訊號都縮小一點，深層網路末端可能幾乎看不到原有變化。從各層輸出和梯度的分布，觀察初始權重尺度如何影響訓練一開始的穩定程度。這堂的程式示例採用 Python、TypeScript、Julia，延伸材料有[prompt-init-strategy](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/08-weight-initialization/outputs/prompt-init-strategy.md)。

## [第 09 課｜學習率排程 · Learning Rate Schedules & Warmup](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md)

同一個更新幅度可能在開始時太大，接近收斂時又不夠細緻。這堂比較先逐步增加學習率、後續再降低的安排，幫助判斷損失突然震盪是否與排程有關。依官方目錄，本課使用 Python、TypeScript、Julia，隨課附上[prompt-lr-schedule-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/09-learning-rate-schedules/outputs/prompt-lr-schedule-advisor.md)。

## [第 10 課｜小型學習框架 · Build Your Own Mini Framework](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/10-mini-framework/docs/en.md)

從資料表示、運算、梯度追蹤到參數更新，這堂把分散的概念放回一個完整訓練循環。沿著一次預測看哪些資料需要保留，便能了解成熟框架代為管理了什麼。教材列出的練習語言包括 Python、TypeScript、Julia，另附[prompt-framework-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/10-mini-framework/outputs/prompt-framework-architect.md)。

## [第 11 課｜PyTorch入門 · Introduction to PyTorch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md)

以張量、模型模組和自動微分串起一次訓練，分辨計算損失、累積梯度、更新權重及清除舊梯度各自的時間點。適合用來讀懂常見的深度學習範例流程。漏掉清除步驟可能讓前一批的梯度持續累加。官方範例使用 Python，搭配[prompt-pytorch-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/11-intro-to-pytorch/outputs/prompt-pytorch-debugger.md)、[skill-pytorch-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/11-intro-to-pytorch/outputs/skill-pytorch-patterns.md)。

## [第 12 課｜JAX入門 · Introduction to JAX](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/12-intro-to-jax/docs/en.md)

從數值函式出發，觀察如何對同一個計算套用微分、批次化與編譯等轉換。與逐步改動物件狀態的方式比較，可以理解為何明確傳入參數和隨機狀態很重要。同樣的輸入與狀態也較容易重現相同結果。本課可參考的語言有 Python，另可查閱[prompt-jax-optimizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/12-intro-to-jax/outputs/prompt-jax-optimizer.md)、[skill-jax-patterns](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/12-intro-to-jax/outputs/skill-jax-patterns.md)。

## [第 13 課｜神經網路除錯 · Debugging Neural Networks](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md)

損失完全不下降時，可以先檢查少量樣本與標籤是否配對，再觀察梯度、權重與各層輸出的範圍。把資料問題和更新問題分開，有助縮小需要排查的範圍。若連單一樣本都學不會，就可以先縮小檢查範圍。想對照實作時，可看 Python 範例，配套文件有[prompt-nn-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/13-debugging-neural-networks/outputs/prompt-nn-debugger.md)、[skill-debug-checklist](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/03-deep-learning-core/13-debugging-neural-networks/outputs/skill-debug-checklist.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
