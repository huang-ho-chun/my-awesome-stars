---
title: AI Engineering from Scratch · Phase 01
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 1
lesson_count: 22
---

# AI Engineering from Scratch｜階段 01．數學基礎（22 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜線性代數直覺 · Linear Algebra Intuition](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/01-linear-algebra-intuition/docs/en.md)

把資料看成空間中的點，就能從方向、夾角和投影理解模型怎麼比較兩筆資料。拿文章主題為例，向量每一個維度代表某種特徵，位置相近可以提供分類線索。想對照實作時，可看 Python、Julia 範例，配套文件有[prompt-linear-algebra-tutor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/01-linear-algebra-intuition/outputs/prompt-linear-algebra-tutor.md)。

## [第 02 課｜向量與矩陣運算 · Vectors, Matrices & Operations](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/02-vectors-matrices-operations/docs/en.md)

一筆資料用向量表示，多筆資料便能排成矩陣。用商品單價和購買數量對照內積，再把多位顧客一起計算，就能理解每一列、每一欄和輸出形狀的意義。每位顧客最後各得到一個消費總額。這堂的程式示例採用 Python、Julia，延伸材料有[prompt-matrix-operations](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/02-vectors-matrices-operations/outputs/prompt-matrix-operations.md)。

## [第 03 課｜矩陣變換與特徵值 · Matrix Transformations & Eigenvalues](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/03-matrix-transformations/docs/en.md)

想像把方格紙拉伸、旋轉或壓扁，觀察哪些箭頭在變換後仍落在原本的直線上。這些特殊方向和伸縮倍率有助理解資料中較穩定的變化模式。例如投影時某個方向可能完全消失。依官方目錄，本課使用 Python、Julia，隨課附上[prompt-transformation-visualizer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/03-matrix-transformations/outputs/prompt-transformation-visualizer.md)。

## [第 04 課｜導數與梯度 · Calculus for ML: Derivatives & Gradients](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/04-calculus-for-ml/docs/en.md)

調整一個參數時，誤差會變大還是變小？導數描述局部變化率，多個參數的偏導數則組成梯度。比較斜率陡峭和平坦的區域，可以理解更新幅度如何影響學習。步幅過大時可能直接跨過低點。教材列出的練習語言包括 Python、Julia，另附[skill-gradient-computation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/04-calculus-for-ml/outputs/skill-gradient-computation.md)。

## [第 05 課｜連鎖律與自動微分 · Chain Rule & Automatic Differentiation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md)

從輸入經過多層計算才得到誤差時，連鎖律能把各段變化率串在一起。沿著計算圖反向追蹤，可理解自動微分怎麼累積同一個變數經不同路徑產生的影響。同一權重若被重用，各路徑的貢獻需要相加。官方範例使用 Python、Julia，搭配[skill-autodiff](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/05-chain-rule-and-autodiff/outputs/skill-autodiff.md)。

## [第 06 課｜機率與分布 · Probability & Distributions](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/06-probability-and-distributions/docs/en.md)

擲硬幣、等待下一班車和測量身高，各自適合用不同分布描述。這堂比較離散與連續變數，幫助分辨平均值、變異程度及極端結果出現的機會各代表什麼。記錄單位也會影響選擇分布的方式。本課可參考的語言有 Python、Julia，另可查閱[skill-probability-reasoning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/06-probability-and-distributions/outputs/skill-probability-reasoning.md)。

## [第 07 課｜貝氏定理 · Bayes' Theorem & Statistical Thinking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/07-bayes-theorem/docs/en.md)

警示系統發出通知後，事件真的發生的機率有多高？把原本的發生比例、正確偵測率與誤報率一起考慮，就能看出罕見事件即使偵測準確仍可能出現大量誤報。想對照實作時，可看 Python、TypeScript 範例，配套文件有[prompt-bayesian-reasoning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/07-bayes-theorem/outputs/prompt-bayesian-reasoning.md)。

## [第 08 課｜梯度下降法 · Optimization: Gradient Descent Family](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/08-optimization/docs/en.md)

沿著誤差下降的方向逐步調整參數，可以比較一次看全部資料與只抽一小批樣本的差別。觀察下降路徑是否來回震盪，便能理解步幅、雜訊和收斂速度的關係。每輪更新次數也會隨批次大小改變。這堂的程式示例採用 Python、Julia，延伸材料有[prompt-optimizer-guide](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/08-optimization/outputs/prompt-optimizer-guide.md)。

## [第 09 課｜熵與相對熵 · Information Theory: Entropy, KL Divergence](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/09-information-theory/docs/en.md)

熵可以描述一個結果有多難預測，相對熵則幫助比較兩個機率分布的差異。以模型預測下一個字為例，候選字機率接近時，比集中在單一答案更難猜中。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-information-theory](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/09-information-theory/outputs/skill-information-theory.md)。

## [第 10 課｜降維視覺化 · Dimensionality Reduction: PCA, t-SNE, UMAP](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/10-dimensionality-reduction/docs/en.md)

把高維資料畫成平面散點圖時，PCA、t-SNE 與 UMAP 各自保留的資訊不同。比較同一批文章在不同圖上的鄰近關係，能避免把視覺分群當成確定的類別。教材列出的練習語言包括 Python、TypeScript、Julia，另附[skill-dimensionality-reduction](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/10-dimensionality-reduction/outputs/skill-dimensionality-reduction.md)。

## [第 11 課｜奇異值分解 · Singular Value Decomposition](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/11-singular-value-decomposition/docs/en.md)

把一張灰階圖片表示成矩陣，再逐步減少保留的奇異值，能看見輪廓和細節依序改變。這種分解有助理解低秩近似如何用少量成分保留資料的主要結構。也能由重建誤差判斷哪些細節被捨棄。官方範例使用 Python、Julia，搭配[skill-svd](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/11-singular-value-decomposition/outputs/skill-svd.md)。

## [第 12 課｜張量運算 · Tensor Operations](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/12-tensor-operations/docs/en.md)

一批彩色影像包含張數、高度、寬度和通道等維度。這堂從重排、合併與廣播運算說明張量操作，讓讀者判斷形狀雖然相容，實際相加的軸是否對應正確。本課可參考的語言有 Python、TypeScript，另可查閱[prompt-tensor-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/12-tensor-operations/outputs/prompt-tensor-debugger.md)、[prompt-tensor-shapes](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/12-tensor-operations/outputs/prompt-tensor-shapes.md)。

## [第 13 課｜數值穩定性 · Numerical Stability](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/13-numerical-stability/docs/en.md)

在有限精度下，過大的指數可能溢位，過小的數值可能直接變成零。以計算類別機率為例，觀察等價公式的差異，可以理解運算順序如何影響模型的可靠性。想對照實作時，可看 Python、TypeScript、Julia 範例，配套文件有[prompt-numerical-debugger](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/13-numerical-stability/outputs/prompt-numerical-debugger.md)。

## [第 14 課｜範數與距離 · Norms & Distances](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/14-norms-and-distances/docs/en.md)

比較兩篇文章時，篇幅差距和主題方向代表不同資訊。這堂用向量長度、直線距離與夾角等概念說明相似性的選擇，幫助辨認特徵尺度對最近鄰結果的影響。這堂的程式示例採用 Python、TypeScript，延伸材料有[prompt-distance-chooser](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/14-norms-and-distances/outputs/prompt-distance-chooser.md)。

## [第 15 課｜機器學習統計 · Statistics for ML](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/15-statistics-for-ml/docs/en.md)

兩組模型成績只差一點時，先看樣本數、分散程度和抽樣方式，再判斷平均差距能說明多少。這堂把統計估計與模型比較連在一起，避免過度解讀單次結果。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-statistical-testing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/15-statistics-for-ml/outputs/skill-statistical-testing.md)。

## [第 16 課｜抽樣方法 · Sampling Methods](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/16-sampling-methods/docs/en.md)

若資料集大部分是常見類別，隨機取一小批可能完全漏掉少數案例。比較隨機與分層抽樣的做法，可以看出樣本代表性如何影響後面的訓練與評估。教材列出的練習語言包括 Python、TypeScript、Julia，另附[skill-sampling-strategy](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/16-sampling-methods/outputs/skill-sampling-strategy.md)。

## [第 17 課｜線性方程組 · Linear Systems](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/17-linear-systems/docs/en.md)

多組已知條件能否決定唯一一組未知數？從直線相交、重合或平行的情形理解解的數量，再延伸到實際含有誤差的觀測資料，思考如何找出合適的近似解。官方範例使用 Python、TypeScript、Julia，搭配[prompt-linear-solver](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/17-linear-systems/outputs/prompt-linear-solver.md)。

## [第 18 課｜凸最佳化 · Convex Optimization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/18-convex-optimization/docs/en.md)

先用碗形曲面理解局部最低點和整體最低點的關係，再加入參數範圍等限制。這能說明哪些問題較容易判斷解是否理想，以及為何深度模型的訓練更難保證結果。本課可參考的語言有 Python、TypeScript、Julia，另可查閱[skill-convexity-checker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/18-convex-optimization/outputs/skill-convexity-checker.md)。

## [第 19 課｜複數與旋轉 · Complex Numbers for AI](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/19-complex-numbers/docs/en.md)

把複數畫在平面上，乘法便能理解成同時改變長度與角度。這堂從實部、虛部和相位切入，為後面分析音訊頻率、理解週期訊號的表示方式建立直覺。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-complex-arithmetic](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/19-complex-numbers/outputs/skill-complex-arithmetic.md)。

## [第 20 課｜傅立葉轉換 · The Fourier Transform](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/20-fourier-transform/docs/en.md)

一段錄音在時間軸上是起伏的波形，轉到頻域便能看到不同頻率的成分。比較純音與混合音的頻譜，可以理解音高、諧波及週期雜訊如何呈現在圖上。這堂的程式示例採用 Python、TypeScript、Julia，延伸材料有[prompt-spectral-analyzer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/20-fourier-transform/outputs/prompt-spectral-analyzer.md)。

## [第 21 課｜圖論基礎 · Graph Theory for ML](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/21-graph-theory/docs/en.md)

把網站當成節點、超連結當成有方向的邊，就能用圖描述哪些頁面彼此可到達。這堂介紹節點關係、路徑和連通性，為分析社群與知識網路準備基本概念。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-graph-analysis](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/21-graph-theory/outputs/skill-graph-analysis.md)。

## [第 22 課｜隨機過程 · Stochastic Processes](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/22-stochastic-processes/docs/en.md)

一次抽樣只描述單一結果，隨機過程還要考慮狀態隨時間如何改變。以每天的天氣為例，比較已知今天狀態和完全不看歷史時，對明天所做的預測有何差異。狀態轉移表能整理各種可能的變化。教材列出的練習語言包括 Python、Julia，另附[prompt-stochastic-process-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/01-math-foundations/22-stochastic-processes/outputs/prompt-stochastic-process-advisor.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
