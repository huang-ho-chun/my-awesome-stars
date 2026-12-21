# Mathematical Foundations of Reinforcement Learning｜GitHub 專案導覽

> 來源：[專案 README](https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning#readme)（查閱日期 2026-12-21）。

## 1. 這是什麼？

這是趙世鈺（Shiyu Zhao）的強化學習教材首頁，整理全書章節、中文和英文講課影片及延伸材料。十章從狀態、動作、策略與 Bellman 方程式出發，逐步介紹價值迭代、蒙地卡羅學習、時序差分、策略梯度和 Actor-Critic。

## 2. 對我有什麼用？

書中沿用格子世界例題，可以在同一個環境裡觀察不同演算法如何估計價值、更新策略，並理解更新公式背後的假設。附錄可補習機率與線性代數。

## 3. 使用情境

- 初學時，畫出一個小格子世界，手算一次固定策略的價值更新。
- 已讀過 Q-learning 的程式範例時，回看時序差分章節，對照 Sarsa 和 Q-learning 各自使用的下一步資訊。

## 4. 我要怎麼用？

先從 README 的課程概覽或第一講開始，按章對照影片和書籍。讀完 Bellman 方程式後，先用小例子練習寫出狀態轉移和回報，再進到價值與策略迭代。遇到機率或矩陣運算卡關時，可回看附錄。

## 5. 值不值得研究？

如果想知道經典強化學習演算法為什麼這樣設計，值得循序研讀。已有機率與線性代數基礎會更容易跟上，先看一講並試著自己推一次公式，就能判斷教材的數學深度是否適合。
