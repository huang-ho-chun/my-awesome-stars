---
title: "Machine Learning Visualized｜7 組演算法筆記"
repository: gavinkhung/machine-learning-visualized
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
last_reviewed: '2026-12-18'
reviewed_commit: 0760b393c40eca7ab715f35b4a0e5a2e771a795b
reviewed_readme_blob: d1e80ca67f4b32bd0f536ac7f401141ab067777b
tested: false
research_level: A
research_status: completed
lesson_count: 7
---

# Machine Learning Visualized｜7 組演算法筆記

[原始目錄](https://github.com/gavinkhung/machine-learning-visualized/blob/0760b393c40eca7ab715f35b4a0e5a2e771a795b/README.md) · [回學習資源導覽](../dashboard/learning.md)

[線上書](https://ml-visualized.com/) · 依 README 的 Jupyter Notebooks 清單排列。各篇連到作者另行維護的教材庫。

## [01｜神經網路](https://github.com/gavinkhung/neural-network)

從輸入、隱藏層到預測結果，觀察一組權重如何共同改變模型可以畫出的分界。把一次預測失誤往回追，會更容易理解為何每一層都收到不同的更新訊號。對照訓練初期和後期的圖，看看分類邊界彎曲的地方是否正好集中在容易判錯的樣本附近。

## [02｜自動編碼器](https://github.com/gavinkhung/autoencoder)

模型先把輸入壓縮成少數特徵，再嘗試還原原本的資料。用相同樣本對照原圖與重建結果，就能理解壓縮過程保留了哪些訊息，以及為什麼重建誤差可以作為訓練目標。閱讀圖解時，可先猜猜哪些輪廓先恢復，哪些細節到最後仍然模糊，再回頭用公式確認原因。

## [03｜邏輯斯迴歸](https://github.com/gavinkhung/logistic-regression)

這一單元把線性分數轉成介於零和一之間的預測值。可以先固定一筆資料，只改權重，看看機率如何移動，再區分模型輸出的機率與人為設定的分類門檻。可以停在一次參數更新前，預測對同一筆判錯的資料，模型愈有信心時損失是否愈大，再看接下來的視覺化結果。

## [04｜感知器](https://github.com/gavinkhung/perceptron)

感知器用一條線或一個平面分開兩種樣本，遇到判斷錯誤時才修正參數。從圖上追蹤一次修正前後的差別，能直接連結代數式中的正負號和分界移動的方向。對照訓練初期和後期的圖，看看若兩群樣本彼此交錯，分界會不會持續來回移動。

## [05｜主成分分析](https://github.com/gavinkhung/pca)

主成分分析尋找資料變化較大的方向，再把每筆資料投影到選出的座標軸上。挑一群斜向分布的點，想像只能保留一個座標，就能看出旋轉座標軸和直接刪掉一欄的差別。閱讀圖解時，可先猜猜哪些原本相距很遠的點在投影後變得難以區分，再回頭用公式確認原因。

## [06｜K 平均分群](https://github.com/gavinkhung/k-means-clustering/)

這個方法交替進行兩件事，先替每個樣本找最近的中心，再用群內所有點的平均位置更新中心。圖像能幫助理解為什麼即使沒有預先提供標籤，群組仍會逐漸形成。可以停在一次參數更新前，預測哪些邊界附近的點會換組，起始中心不同是否改變最後分群，再看接下來的視覺化結果。

## [07｜梯度下降](https://github.com/gavinkhung/gradient-descent)

把損失函數想成有高低起伏的地形，梯度指出當下往哪個方向上升最快，訓練則朝反方向調整參數。這組筆記適合釐清步伐大小與收斂速度之間的關係。對照訓練初期和後期的圖，看看步長太大時會不會反覆越過最低點，太小又會多走多少步。


查核於 2026-12-18 · [查核版本 0760b39](https://github.com/gavinkhung/machine-learning-visualized/tree/0760b393c40eca7ab715f35b4a0e5a2e771a795b) · 依專案文件整理，未執行範例。
