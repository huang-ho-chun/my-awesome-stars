---
title: 30u30
repository: Ojhaharsh/30u30
category: 學習資源與教程
tags: [課程教材, 人工智慧論文]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 0edf4bf45fbfb052d5f5760929f28998e1631de3
tested: false
lesson_count: 30
supplement_count: 0
---

# 30u30｜30 天讀懂人工智慧經典研究

[官方目錄](https://github.com/Ojhaharsh/30u30/blob/0edf4bf45fbfb052d5f5760929f28998e1631de3/README.md) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

教材按六個單元排列，包含論文、教學文章與課程筆記。以下依作者的每日目錄連往各單元教材，保留英文原名方便對照，搭配繁中說明理解研究問題。

## [第01天｜從預測文字認識循環網路 · The Unreasonable Effectiveness of RNNs](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/01_Unreasonable_Effectiveness/)

一個只練習預測下一個字元的模型，怎麼會慢慢寫出像對話或文章的片段？本課從循環神經網路保存前文的方式開始，觀察局部的預測任務如何讓模型學到標點、換行和常見句型。讀生成樣本時可以區分表面格式是否合理，以及內容能否前後連貫。

## [第02天｜長短期記憶網路 · Understanding LSTM Networks](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/02_Understanding_LSTM/)

一句很長的話，開頭的人名可能要到結尾才再次派上用場。本課用 LSTM 的記憶狀態與幾道控制資訊流動的閘門，說明模型如何選擇留下哪些舊訊息、加入哪些新資訊。逐字追蹤一個例子，可以看出更新目前輸出和保存長期資訊為何需要分開處理。

## [第03天｜讓循環網路適應新資料 · RNN Regularization](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/03_RNN_Regularization/)

語言模型在訓練文章上表現很好，換一批文章卻常預測錯誤，可能代表模型過度依賴熟悉的細節。這堂討論如何在循環網路加入正則化，特別留意隨機停用部分連線的位置。比較不同設定時，同時看新文章的成績，才知道訓練時增加干擾是否值得。

## [第04天｜用描述長度衡量模型 · Minimizing Description Length](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/04_Minimizing_Description_Length/)

記住所有答案可以把訓練誤差降到很低，代價卻是要保存整份資料。這堂從壓縮角度思考模型選擇，將描述規則需要的空間與記錄例外需要的空間合併考慮。以重複圖案為例，一條簡單規則再補上少數例外，有時比列出每個位置的內容更精簡。

## [第05天｜最小描述長度原理 · MDL Principle Tutorial](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/05_MDL_Principle/)

接續前一天的直覺，這堂更仔細比較不同編碼方式如何影響描述成本。假設有兩個模型，一個規則簡單但常出錯，另一個規則複雜卻能解釋大多數資料。把模型本身與剩餘誤差都換成所需位元數，便能在相同尺度下討論增加複雜度是否值得。

## [第06天｜複雜性如何隨時間改變 · The First Law of Complexodynamics](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/06_Complexodynamics/)

一開始整齊分層的液體與最後混合均勻的液體都很容易描述，中間形成的紋路卻可能非常複雜。本課借用物理系統的演化討論秩序、隨機性與結構的關係。觀察不同時間點的狀態，有助理解混亂程度增加時，可辨認的複雜結構未必也會一直增加。

## [第07天｜咖啡自動機 · The Coffee Automaton](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/07_coffee_automaton/)

這堂把前一天關於混合現象的想法放到簡化的格子世界，在固定規則下觀察局部排列逐漸改變。可以比較起初分離、途中出現紋理和最後接近均勻的狀態，思考用哪種尺度描述最能保留關鍵資訊。教材也藉此引出複雜結構何以出現的研究問題。

## [第08天｜AlexNet與大規模影像分類 · ImageNet Classification (AlexNet)](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/08_alexnet/)

面對大量不同類別的圖片，模型如何靠資料學會辨認外觀？這堂透過 AlexNet 回顧深度卷積網路在 ImageNet 分類任務上的發展，理解卷積、非線性轉換與訓練資源如何配合。看結果時也要注意排名前幾個候選中包含正解，與第一名直接答對有何差異。

## [第09天｜殘差網路 · Deep Residual Learning (ResNet)](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/09_resnet/)

把網路疊得更深，訓練結果有時反而變差。這堂介紹 ResNet 的捷徑連接，讓一個區塊可以保留輸入，再學習需要補上的差異。當某一層暫時不必改變資料時，只要讓補上的部分接近零，就能理解這種設計為什麼有助於訓練很深的模型。

## [第10天｜預先啟動的殘差區塊 · Identity Mappings in ResNets](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/10_resnet_v2/)

同樣保留捷徑，正規化和啟動函數放在加法前後，仍會影響資訊如何通過多個區塊。這堂比較殘差網路不同版本的排列方式。沿著從輸入到輸出的直通路徑檢查每一道運算，可以理解為什麼維持接近原樣的傳遞，對很深的網路尤其重要。

## [第11天｜擴張卷積 · Multi-Scale Context (Dilated Conv)](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/11_dilated_convolutions/)

辨認一個像素屬於道路還是建築，往往需要看到周圍更大的區域。這堂介紹在卷積取樣點之間保留間隔，讓相同數量的權重涵蓋更大範圍。比較不同擴張率時，可以觀察模型一次能看到多遠，以及為何保留原來的空間解析度對細部邊界有幫助。

## [第12天｜隨機停用神經元 · Dropout (Srivastava et al.)](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/12_dropout/)

當幾個神經元總是一起出現，模型可能過度依賴特定組合。這堂介紹 Dropout 如何在訓練期間隨機停用部分神經元，讓剩下的部分也需要提供有效資訊。閱讀實驗時可分開看訓練和推論兩種狀態，了解為什麼正式預測時要切換模型的運作模式。

## [第13天｜自注意力與Transformer · Attention Is All You Need](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/13_attention/)

這堂介紹每個詞元如何向句中其他位置取得資訊，再透過多個注意力頭捕捉不同關係。以翻譯為例，目標詞需要參考的來源位置可能相距很遠。比較自注意力、位置編碼和前饋網路各自的功能，有助理解沒有循環結構時，模型怎麼處理詞序與上下文。

## [第14天｜逐段讀懂Transformer · The Annotated Transformer](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/14_annotated_transformer/)

前一天先看整體設計，這一天透過附註解的教材追蹤一批文字進入模型後的變化。可以沿著詞元表示、遮罩、注意力和預測輸出逐步核對資料形狀。當同一批句子長短不同時，尤其適合觀察哪些位置只是為了對齊長度而補上的空位。

## [第15天｜神經機器翻譯中的注意力 · Bahdanau Attention (NMT)](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/15_bahdanau_attention/)

早期翻譯模型要把整句話壓進固定長度的表示，句子越長，重要細節越容易流失。這堂回到較早的注意力方法，說明產生每一個目標詞時如何重新衡量來源句各位置的重要性。把來源與譯文排成對照表，便能觀察詞序改變時的對應關係。

## [第16天｜集合轉序列時的順序問題 · Order Matters (Pointer Networks)](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/16_order_matters/)

一組地點本身沒有固定先後，但交給循環模型時總得排成某種順序。本課探討不同輸入與輸出排列如何影響學習。將同一批地點改用不同順序列出，再比較模型產生的結果，可以思考哪些變動只來自資料排列，哪些順序才真正具有任務意義。

## [第17天｜神經圖靈機 · Neural Turing Machines](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/17_neural_turing_machines/)

模型若要複製一段長序列，光靠內部狀態可能很難保留所有細節。這堂介紹可讀寫的外部記憶體，以及控制器如何選擇存放和取回資料的位置。以先記錄一串符號、稍後再依序重播為例，可以區分學會操作規則與直接記住每一筆內容的差異。

## [第18天｜指標網路 · Pointer Networks](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/18_pointer_networks/)

如果答案必須從輸入清單選出，而且每次清單長度都不同，固定的輸出字典就不方便使用。這堂介紹用注意力指出輸入位置的方式。拿數字排序來看，模型依序指出原清單裡哪個位置應排在前面，便能用同一套輸出機制處理不同數量的候選項目。

## [第19天｜物件之間的關係 · Relational Reasoning](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/19_relational_reasoning/)

推理題若問「紅球左邊有幾個方塊」，單獨辨認每個物件仍不夠。這堂介紹將物件兩兩配對，先根據問題計算每一對之間的關係，再彙整結果以形成答案。可以分別觀察顏色、形狀和相對位置在推理中扮演的角色，找出答案錯誤的可能來源。

## [第20天｜具有關係記憶的循環網路 · Relational RNNs](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/20_Relational_RNNs/)

讀一段故事時，不同人物的所在地與互動會不斷改變。這堂介紹把記憶分成多個位置，再用自注意力讓各位置交換資訊的做法。當其中一個人物把物品交給另一個人，可以追蹤哪些記憶需要一起更新，理解長期記錄與關係推理如何在同一步驟配合。

## [第21天｜圖神經網路的訊息傳遞 · Neural Message Passing](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/21_Neural_Message_Passing/)

圖形資料由節點和連線構成，每個節點可以根據鄰近節點提供的資訊更新自己的表示。這堂用神經訊息傳遞框架介紹傳送、彙整和讀取結果的過程。拿交通網路來看，多做一輪傳遞便能納入更遠的路口，幫助理解局部資訊如何形成整張圖的表示。

## [第22天｜端對端語音辨識 · Deep Speech 2](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/22_deep_speech_2/)

說話速度有快有慢，錄音中的每一小段也很難事先標出對應文字。這堂以 Deep Speech 2 說明如何從聲音特徵預測文字，並介紹 CTC 如何處理多種可能的時間對齊。比較同一句話的快慢兩種錄音，可以理解音訊長度和文字長度為何不必一致。

## [第23天｜變分有損自編碼器 · Variational Lossy Autoencoder](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/23_variational_lossy_autoencoder/)

解碼器如果只看附近像素就能重建許多細節，可能逐漸忽略編碼器送來的潛在資訊。本課介紹這種現象以及更有彈性的分布表示方式。以照片重建為例，可以思考哪些全局結構需要保存在壓縮表示裡，哪些局部紋理可以交給解碼器自行補足。

## [第24天｜管線平行訓練 · GPipe: Efficient Training of Giant Neural Networks](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/24_gpipe/)

一個模型太大，單張加速卡裝不下時，可以把連續的層分給不同裝置，再把一批資料拆成多個小批次，像生產線一樣輪流處理。這堂以 GPipe 說明裝置之間如何銜接，以及為什麼最慢的一段或等待資料的空檔可能限制整體速度。

## [第25天｜語言模型的規模定律 · Scaling Laws for Neural Language Models](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/25_scaling_laws/)

模型參數、訓練資料量和運算預算都會影響結果，資源有限時該先增加哪一項？這堂介紹研究者如何從多組實驗觀察規模與損失的關係。閱讀曲線時要分辨實際測量範圍和向外推估的部分，也要留意平均損失降低未必代表每項應用都同步改善。

## [第26天｜柯氏複雜度 · Kolmogorov Complexity](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/26_kolmogorov_complexity/)

一長串重複數字只需要很短的規則就能產生，另一串同樣長的數字卻可能很難再壓縮。這堂從能產生指定內容的最短程式談起，介紹描述長度、規律和隨機性的關係。也可以藉此理解一般壓縮軟體提供的大小，為什麼只能當作某一種描述方式的結果。

## [第27天｜機器超智慧 · Machine Super Intelligence](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/27_MSI/)

如何比較兩個系統在多種陌生環境中達成目標的能力？這堂討論智慧的定義、衡量方式以及能力擴大後的安全問題。拿一個在單一遊戲表現優秀的代理和一個能適應多種任務的代理對照，可以思考評估時選了哪些環境，以及目標設定如何左右結論。

## [第28天｜視覺辨識與卷積網路 · CS231n: CNNs for Visual Recognition](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/28_CS231n/)

這堂借用 CS231n 教材回顧卷積網路的主要層次，再以 VGGNet 觀察深度增加後的變化。可以沿著一張圖片逐層記錄寬度、高度、通道數與參數量，看看哪些操作縮小空間、哪些操作增加特徵種類，進而理解不同層各需要多少運算與記憶體。

## [第29天｜近端策略最佳化 · Proximal Policy Optimization (PPO)](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/29_PPO/)

強化學習會根據過往動作的結果調整未來的行為，但一次改得太多，可能把原本學好的策略也破壞掉。這堂介紹 PPO 如何比較新舊策略對同一動作給出的機率，並以裁剪目標控制更新誘因。理解這一步後，就容易銜接語言模型如何利用偏好分數訓練。

## [第30天｜從人類回饋學習 · Deep Reinforcement Learning from Human Feedback](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3/papers/30_RLHF/)

有些動作很難直接寫出評分公式，請人比較兩段表現卻相對容易。最後一堂介紹如何收集這類偏好、訓練預測人類評價的獎勵模型，再讓代理依據預測分數改善行為。也可以思考當代理開始嘗試陌生動作時，原先的偏好資料是否仍足以判斷好壞。

查核於 2026-12-18 · [專案快照 0edf4bf](https://github.com/Ojhaharsh/30u30/tree/0edf4bf45fbfb052d5f5760929f28998e1631de3) · 依教材目錄與公開說明整理，未執行範例。
