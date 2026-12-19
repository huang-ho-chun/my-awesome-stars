---
title: AI Engineering from Scratch · Phase 09
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 9
lesson_count: 12
---

# AI Engineering from Scratch｜階段 09．強化學習（12 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜狀態、動作與獎勵 · MDPs, States, Actions & Rewards](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/01-mdps-states-actions-rewards/docs/en.md)

以走迷宮為例，位置代表狀態，移動方向代表動作，抵達目標時的回饋代表獎勵。這堂介紹馬可夫決策過程，讓讀者把環境變化和長期目標整理成可分析的問題。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-mdp-modeler](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/01-mdps-states-actions-rewards/outputs/skill-mdp-modeler.md)。

## [第 02 課｜動態規劃 · Dynamic Programming](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/02-dynamic-programming/docs/en.md)

如果知道每個動作可能通往哪些狀態，以及各自的機率和獎勵，就能從後續價值推算目前選擇。比較評估既有策略和改進策略的步驟，可理解反覆更新如何找到較佳路徑。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-dp-solver](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/02-dynamic-programming/outputs/skill-dp-solver.md)。

## [第 03 課｜蒙地卡羅方法 · Monte Carlo Methods](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/03-monte-carlo-methods/docs/en.md)

不需要先知道所有狀態轉移機率，也能從多次完整經驗估計某一步的長期結果。將同一起點的多場遊戲拿來平均，能觀察偶然勝負與樣本數對估計穩定性的影響。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-mc-evaluator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/03-monte-carlo-methods/outputs/skill-mc-evaluator.md)。

## [第 04 課｜動作價值更新 · Q-Learning, SARSA](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md)

Q-Learning 用下一個狀態中最有利的動作估計價值，SARSA 則採用接下來實際選擇的動作。在靠近危險區域的路線中，兩種更新方式可能學到不同的選擇。教材列出的練習語言包括 Python、TypeScript，另附[skill-td-agent](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/04-q-learning-sarsa/outputs/skill-td-agent.md)。

## [第 05 課｜深度Q網路 · Deep Q-Networks (DQN)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/05-dqn/docs/en.md)

畫面組合太多時，很難為每一種狀態建立完整表格。DQN 改用神經網路估計動作價值，並透過經驗回放和目標網路降低訓練不穩定性，適合了解遊戲代理如何從影像學習。官方範例使用 Python、TypeScript，搭配[skill-dqn-trainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/05-dqn/outputs/skill-dqn-trainer.md)。

## [第 06 課｜策略梯度 · Policy Gradients — REINFORCE](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md)

REINFORCE 直接調整不同動作被選中的機率，讓帶來較高回報的行為更可能再次出現。這堂從完整回合的結果切入，也能看出為什麼一次偶然得分會讓更新方向大幅波動。本課可參考的語言有 Python、TypeScript，另可查閱[skill-policy-gradient-trainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/06-policy-gradients-reinforce/outputs/skill-policy-gradient-trainer.md)。

## [第 07 課｜行動者與評論者 · Actor-Critic — A2C, A3C](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md)

一個模型選擇動作，另一個估計當前狀態的價值，兩者合作判斷這次表現是否優於預期。比較 A2C 與 A3C 的同步安排，可以理解多個環境如何共同提供訓練經驗。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-actor-critic-trainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/outputs/skill-actor-critic-trainer.md)。

## [第 08 課｜近端策略最佳化 · PPO](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/08-ppo/docs/en.md)

PPO 比較新舊策略對同一動作給出的機率，透過裁剪目標降低單次改變過大的誘因。觀察有利和不利動作各自的更新方向，能理解穩定學習與持續改善如何兼顧。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-ppo-trainer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/08-ppo/outputs/skill-ppo-trainer.md)。

## [第 09 課｜獎勵模型與人類回饋 · Reward Modeling & RLHF](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md)

有些任務很難寫出明確評分公式，卻容易比較兩個結果哪一個較好。這堂說明如何用偏好資料建立評分模型，再用分數調整策略，同時留意代理可能學會迎合評分方式。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-rlhf-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/09-reward-modeling-rlhf/outputs/skill-rlhf-architect.md)。

## [第 10 課｜多代理強化學習 · Multi-Agent RL](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md)

多個代理同時學習時，其他人的策略也會改變，原本有效的選擇可能很快失去優勢。從合作搬運和競爭遊戲比較共同獎勵與個別獎勵，可理解協調和分工的困難。教材列出的練習語言包括 Python、TypeScript，另附[skill-marl-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/10-multi-agent-rl/outputs/skill-marl-architect.md)。

## [第 11 課｜模擬轉移到現實 · Sim-to-Real Transfer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/11-sim-to-real-transfer/docs/en.md)

模擬裡的地面摩擦、感測雜訊與控制延遲常和現實不同。這堂討論如何讓訓練情境包含不同條件，並透過受控驗證找出策略依賴了哪些只在模擬環境才成立的假設。官方範例使用 Python、TypeScript，搭配[skill-sim2real-planner](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/11-sim-to-real-transfer/outputs/skill-sim2real-planner.md)。

## [第 12 課｜遊戲中的強化學習 · RL for Games](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/12-rl-for-games/docs/en.md)

遊戲提供明確規則和反覆重玩的機會，適合研究探索與利用的平衡。比較不同關卡、初始位置和對手，可以判斷代理學到可轉移的策略，還是只記住某個場景的固定路線。本課可參考的語言有 Python、TypeScript，另可查閱[skill-game-rl-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/09-reinforcement-learning/12-rl-for-games/outputs/skill-game-rl-designer.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
