---
title: AI Engineering from Scratch · Phase 02
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 2
lesson_count: 21
---

# AI Engineering from Scratch｜階段 02．機器學習基礎（21 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜認識機器學習 · What Is Machine Learning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/01-what-is-machine-learning/docs/en.md)

把「改善服務」改寫成預測工單類別或估計等待時間，就能決定需要哪種資料和評估方式。本課介紹如何區分有標籤與無標籤問題，建立可比較的基準。還能用現行人工規則評估導入後的改善幅度。教材列出的練習語言包括 Python，另附[prompt-ml-problem-framer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/01-what-is-machine-learning/outputs/prompt-ml-problem-framer.md)。

## [第 02 課｜線性迴歸 · Linear Regression from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/02-linear-regression/docs/en.md)

從房屋面積估算租金時，一條直線描述兩者的平均關係。比較每個觀測值與預測值之間的殘差，可以看出離群資料和未納入的因素如何影響整體結果。殘差若持續偏向一側，預測可能有系統性偏差。官方範例使用 Python、Rust、Julia，搭配[skill-regression](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/02-linear-regression/outputs/skill-regression.md)。

## [第 03 課｜邏輯斯迴歸 · Logistic Regression & Classification](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/03-logistic-regression/docs/en.md)

模型給出一封郵件屬於廣告的可能性後，還要設定門檻才會產生分類決策。這堂介紹如何把線性分數轉成機率，並觀察調整門檻如何改變誤判與漏判的比例。本課可參考的語言有 Python、Rust、Julia，另可查閱[skill-classification-baseline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/03-logistic-regression/outputs/skill-classification-baseline.md)。

## [第 04 課｜決策樹與隨機森林 · Decision Trees & Random Forests](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/04-decision-trees/docs/en.md)

決策樹透過一連串條件切分資料，可以追查一筆預測經過哪些判斷。隨機森林則讓多棵看過不同樣本與特徵的樹一起投票，減少單一切分過度左右答案。想對照實作時，可看 Python、TypeScript 範例，配套文件有[prompt-tree-interpreter](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/04-decision-trees/outputs/prompt-tree-interpreter.md)。

## [第 05 課｜支援向量機 · Support Vector Machines](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md)

若有許多直線都能將資料分開，支援向量機偏好與兩側最近資料點保留較大間隔的邊界。這堂也能幫助理解核函數如何處理原本空間中難以分離的資料。最靠近邊界的樣本尤其值得回頭確認。這堂的程式示例採用 Python、Julia，延伸材料有[skill-svm-kernel-chooser](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/05-support-vector-machines/outputs/skill-svm-kernel-chooser.md)。

## [第 06 課｜最近鄰分類 · KNN & Distance Metrics](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md)

新資料可以參考附近幾筆已知案例來決定類別。拿顧客消費金額與購買次數為例，兩種數值尺度差距很大時，標準化和距離公式都會改變誰是最近的鄰居。依官方目錄，本課使用 Python、TypeScript，隨課附上[prompt-distance-metric-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/06-knn-and-distances/outputs/prompt-distance-metric-advisor.md)。

## [第 07 課｜非監督分群 · Unsupervised Learning: K-Means, DBSCAN](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md)

K-Means 依照與群中心的距離分配樣本，DBSCAN 則根據局部密度找出相連區域。比較圓形、彎曲和零散的點群，有助判斷是否需要預先指定群數。教材列出的練習語言包括 Python、TypeScript，另附[skill-clustering-guide](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/07-unsupervised-learning/outputs/skill-clustering-guide.md)。

## [第 08 課｜特徵工程 · Feature Engineering & Selection](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/08-feature-engineering/docs/en.md)

原始日期可以轉成星期、月份或距離上次交易的天數。這堂說明如何把任務知識整理成模型可使用的欄位，同時確認這些資訊在實際預測當下已經取得。日後才補登的資訊很容易造成資料洩漏。官方範例使用 Python、TypeScript，搭配[prompt-feature-engineer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/08-feature-engineering/outputs/prompt-feature-engineer.md)。

## [第 09 課｜模型評估與交叉驗證 · Model Evaluation: Metrics, Cross-Validation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/09-model-evaluation/docs/en.md)

分類正確率可能掩蓋少數類別的錯誤。本課比較精確率、召回率與不同資料切分方式，並透過多次輪替驗證資料，觀察模型成績是否只對特定樣本有利。各輪成績的分散程度也能反映結果穩定性。本課可參考的語言有 Python、Julia，另可查閱[skill-evaluation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/09-model-evaluation/outputs/skill-evaluation.md)。

## [第 10 課｜偏差與變異 · Bias, Variance & the Learning Curve](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/10-bias-variance/docs/en.md)

畫出訓練資料量增加時的訓練和驗證成績，可以看出兩條曲線是一起停在低點，還是長期保留落差。前者可能需要更合適的特徵，後者可再評估增加樣本。前提是新資料能代表未來真正會遇到的案例。想對照實作時，可看 Python 範例，配套文件有[prompt-model-diagnostics](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/10-bias-variance/outputs/prompt-model-diagnostics.md)。

## [第 11 課｜集成方法 · Ensemble Methods: Boosting, Bagging, Stacking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md)

多個模型能平行投票、依序修正錯誤，或把各自的預測交給另一個模型整合。這堂比較 Bagging、Boosting 與 Stacking 的分工，以及它們各自需要的驗證安排。這堂的程式示例採用 Python，延伸材料有[prompt-ensemble-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/11-ensemble-methods/outputs/prompt-ensemble-selector.md)、[skill-ensemble-builder](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/11-ensemble-methods/outputs/skill-ensemble-builder.md)。

## [第 12 課｜超參數調整 · Hyperparameter Tuning](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md)

樹的深度和每次學習的步幅都會影響模型表現。本課介紹如何在有限預算下搜尋參數組合，並保留最後才使用的測試資料，降低反覆挑選設定造成的樂觀偏差。每次搜尋採用的資料切分也應該保持一致。依官方目錄，本課使用 Python，隨課附上[prompt-tuning-strategy](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/12-hyperparameter-tuning/outputs/prompt-tuning-strategy.md)。

## [第 13 課｜實驗追蹤 · ML Pipelines & Experiment Tracking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md)

把清理資料、建立特徵、訓練與評估串成固定流程，每次保留資料版本、設定與成績。當兩次實驗表現不同時，便能找出差異究竟發生在哪一個步驟。保留失敗紀錄也有助避免重做相同嘗試。教材列出的練習語言包括 Python，另附[prompt-ml-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/13-ml-pipelines/outputs/prompt-ml-pipeline.md)。

## [第 14 課｜樸素貝氏分類 · Naive Bayes](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/14-naive-bayes/docs/en.md)

一封信同時出現幾個促銷字詞時，可以結合各詞在不同類別的出現機率做出判斷。這堂介紹條件獨立假設帶來的簡化，也能說明相關字詞為何可能被重複計算。少見詞的機率估計也值得另外檢查。官方範例使用 Python，搭配[skill-naive-bayes-chooser](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/14-naive-bayes/outputs/skill-naive-bayes-chooser.md)。

## [第 15 課｜時間序列 · Time Series Fundamentals](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/15-time-series/docs/en.md)

預測下週需求時只能使用當時已知的資訊。從趨勢、季節性和落後值開始，理解資料順序的重要性，再比較沿時間向前驗證與隨機切分會得到哪些不同結果。節慶期間的需求尤其適合拿來比較兩種做法。本課可參考的語言有 Python，另可查閱[prompt-time-series-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/15-time-series/outputs/prompt-time-series-advisor.md)。

## [第 16 課｜異常偵測 · Anomaly Detection](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md)

一筆交易可能金額特別高，也可能單看金額合理、搭配發生時間卻很少見。這堂介紹如何根據資料分布尋找異常，並評估門檻設定對人工複查工作量的影響。最後仍要看異常是否對應真正待處理的事件。想對照實作時，可看 Python 範例，配套文件有[skill-anomaly-detector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/16-anomaly-detection/outputs/skill-anomaly-detector.md)。

## [第 17 課｜不平衡資料 · Handling Imbalanced Data](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md)

少數事件只占百分之一時，全部預測成常見類別也能取得很高的正確率。本課比較重新抽樣和調整權重的做法，並說明為何評估時要保留真實資料比例。只在訓練集抽樣可以降低驗證資料洩漏的機會。這堂的程式示例採用 Python，延伸材料有[skill-imbalanced-data](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/17-imbalanced-data/outputs/skill-imbalanced-data.md)。

## [第 18 課｜特徵篩選 · Feature Selection](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/18-feature-selection/docs/en.md)

蒐集到的欄位很多，其中可能有重複資訊、雜訊或取得成本很高的資料。透過逐步比較移除欄位後的驗證成績，可以估計哪些訊息確實值得在正式服務保留。對照時需要固定使用同一批未參與訓練的樣本。依官方目錄，本課使用 Python，隨課附上[skill-feature-selector](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/18-feature-selection/outputs/skill-feature-selector.md)。

## [第 19 課｜機器學習系統設計 · ML System Design — From Problem to Deployed Model](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/19-ml-system-design/docs/en.md)

從需要做出的決策反推資料來源、預測頻率及容許等待時間，再決定批次處理或即時回應。這堂將訓練、部署與後續回饋串成一套可以持續檢查的服務。例如即時推薦與每日報表容許的等待時間截然不同。教材列出的練習語言包括 Python、TypeScript，另附[skill-ml-design-review](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/19-ml-system-design/outputs/skill-ml-design-review.md)。

## [第 20 課｜資料與概念漂移 · Monitoring Models in Production — Data Drift and Concept Drift](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/20-model-monitoring-and-drift/docs/en.md)

上線後可能換了一批使用者，也可能同類使用者的選擇方式改變。區分輸入分布變化和輸入與標籤關係的改變，能幫助決定該檢查資料來源或重新評估模型。季節交替時也能比較去年同期的資料變化。官方範例使用 Python、TypeScript，搭配[skill-drift-monitoring](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/20-model-monitoring-and-drift/outputs/skill-drift-monitoring.md)。

## [第 21 課｜特徵儲存與一致性 · Feature Stores and Training-Serving Skew](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/docs/en.md)

如果訓練時使用昨天結束前的累積金額，線上卻算進今天的新交易，同一欄位就有了兩種含義。這堂介紹共用特徵定義和時間點查詢對重現預測的重要性。本課可參考的語言有 Python、TypeScript，另可查閱[skill-feature-skew-audit](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/outputs/skill-feature-skew-audit.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
