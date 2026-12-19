---
title: AI for Beginners
repository: microsoft/AI-For-Beginners
category: 學習資源與教程
tags: [課程教材, 人工智慧]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 46ee499a1a394a39e0dede586361d477fa982d25
tested: false
lesson_count: 24
supplement_count: 5
---

# AI for Beginners｜微軟人工智慧入門 24 課

[官方目錄](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/README.md) · [繁中目錄](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/README.md) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

正課依英文版編號排列，另列環境準備、12a 選修和 3 篇延伸。正課及第 25 篇連往繁中版，12a 和兩種 Foundry 環境沿用英文講義。

## [準備｜課程環境](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/0-course-setup/setup.md)

這份說明協助選擇閱讀或執行互動筆記本的環境。若只想了解原理，可以先讀講義與既有輸出。需要重跑實驗時，再確認 Python、套件及資料檔是否齊全。尤其同時使用不同機器學習框架時，應先確認目前筆記本採用哪個環境，才容易定位相依問題。

## [第01課｜人工智慧的歷史與定義](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/1-Intro/README.md)

從早期對機器智慧的想像一路看到現代學習系統，這堂課介紹人們怎麼界定電腦是否具備智慧。拿棋局和圖片辨識來對照，前者有明確規則，後者很難逐一寫出外觀條件。兩種問題的差異，有助理解為什麼人工智慧發展出多條不同的研究路線。

## [第02課｜知識表示與專家系統](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/2-Symbolic/README.md)

一套故障排查手冊通常包含許多條件與結論，適合拿來理解符號式人工智慧。這堂介紹如何表示事實、建立規則並根據已知條件做推論。沿著一次查詢回查用到的規則，可以看到專家系統容易解釋的地方，也能發現規則彼此矛盾時需要人工整理。

## [第03課｜感知器](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/3-NeuralNetworks/03-Perceptron/README.md)

假設只用重量與大小判斷水果類別，可以把每顆水果畫在平面上，試著找一條線將兩組分開。這堂用感知器說明輸入、權重、偏差與分類結果之間的關係。當兩組資料互相交錯時，再怎麼移動直線也無法完全分開，便能理解單層模型的限制。

## [第04課｜多層感知器與自製框架](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/3-NeuralNetworks/04-OwnFramework/README.md)

把多個神經元接成數層，再加入非線性轉換，模型就能描述彎曲的分類邊界。本課介紹資料如何向前傳遞、預測誤差如何反向影響各層參數。透過小型教學框架拆解訓練流程，能看清楚每一層保存哪些中間結果，以及更新權重時為什麼需要它們。

## [第05課｜深度學習框架與過度擬合](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/3-NeuralNetworks/05-Frameworks/README.md)

使用 PyTorch 或 TensorFlow 時，框架可以代為處理許多運算，模型是否真的學會仍要靠額外資料驗證。這堂介紹如何觀察訓練集和驗證集的表現。若訓練成績持續改善，遇到新資料卻開始退步，就要檢查模型是否記住了只在原資料出現的細節。

## [第06課｜電腦視覺與OpenCV](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/4-ComputerVision/06-IntroCV/README.md)

照片在電腦裡是一組有位置和色彩通道的數值。本課透過 OpenCV 介紹影像表示與常見的處理方式。拿同一張照片比較縮放、裁切或灰階處理前後，可以觀察構圖與資訊如何改變，理解為什麼模型判斷出錯時，也要先回頭看實際送進去的圖片。

## [第07課｜卷積神經網路](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/4-ComputerVision/07-ConvNets/README.md)

同一條邊緣可能出現在圖片左上角或右下角，卷積讓相同的特徵偵測方式能套用到多個位置。這堂介紹卷積核、特徵圖和縮減空間大小的操作。觀察影像通過不同層後的反應，可以理解模型如何從局部線條逐漸組合出較複雜的形狀，再用於分類。

## [第08課｜預訓練網路與遷移學習](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/4-ComputerVision/08-TransferLearning/README.md)

手上只有少量花卉照片時，可以借用已經看過大量圖片的模型，保留它辨認邊緣和紋理的能力，再調整最後的分類部分。這堂介紹如何選用預訓練網路，以及何時讓更多層參與學習。比較不同設定時要使用相同的驗證照片，才能判斷遷移是否有幫助。

## [第09課｜自編碼器與變分自編碼器](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/4-ComputerVision/09-Autoencoders/README.md)

把一張圖壓縮成少量數字，再要求模型還原原圖，能觀察哪些特徵被保留下來。這堂先介紹編碼器和解碼器的分工，再說明變分自編碼器如何學習可取樣的分布。沿著兩張圖的表示逐步移動，可以理解影像重建和產生新樣本兩種目標的關聯。

## [第10課｜生成對抗網路與風格轉換](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/4-ComputerVision/10-GANs/README.md)

照片如何變成帶有特定筆觸的畫？這堂介紹讓生成器與判別器相互學習的方式，也談如何結合一張圖的內容和另一張圖的風格。比較結果時可以分開觀察原圖中的物體位置、輪廓，以及顏色和紋理的改變，了解視覺上像某種畫風究竟包含哪些因素。

## [第11課｜物件偵測](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/4-ComputerVision/11-ObjectDetection/README.md)

圖片分類只能告訴你畫面中是否有車，物件偵測還要指出每輛車的位置。這堂介紹如何用方框標記物件，並同時評估類別和位置。拿擁擠街景為例，可能出現同一台車被框兩次，或遠處小車完全漏掉的情況，這些都需要分開檢查才能了解模型表現。

## [第12課｜語意分割與U-Net](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/4-ComputerVision/12-Segmentation/README.md)

想把照片中的道路範圍完整標出，矩形框很難貼合彎曲邊界。這堂將分類深入到每一個像素，介紹 U-Net 如何結合大範圍的場景資訊與細部位置。可以把預測遮罩疊回原圖，檢查細長區域、轉角與相鄰物體的交界處，找出整體分數不易呈現的錯誤。

## [選修12a｜用MAI模型生成與編輯圖片](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/lessons/4-ComputerVision/X1-MAIVision/README.md)

這篇英文選修提供以文字生成圖片及修改既有圖片的入口。拿產品宣傳圖為例，從空白描述建立新構圖，和只更換背景但保留商品外觀，對輸入材料與驗收方式的要求不同。執行前先查看講義列出的模型服務與帳戶條件，另行確認可用地區與費用。

## [第13課｜詞袋與TF-IDF](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/13-TextRep/README.md)

如何把一篇文章變成能計算相似程度的數字？這堂先用詞袋記錄字詞出現次數，再透過 TF-IDF 降低到處都出現的詞所占的比重。比較幾篇同領域文章，可以看出罕見專有名詞為何有助找出特定主題，也能發現只看頻率會漏掉詞序和否定語意。

## [第14課｜詞向量與語意關係](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/14-Embeddings/README.md)

本課介紹 Word2Vec 與 GloVe 如何利用詞彙出現的環境建立向量表示。若兩個詞常與相近的字詞一起出現，模型可能把它們放在相近位置。查詢某個詞的鄰近詞時，可以觀察同義詞、相關概念甚至反義詞都可能靠得很近，理解相似度的解讀限制。

## [第15課｜語言模型與訓練詞向量](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/15-LanguageModeling/README.md)

接續前一課，這堂將詞向量放進預測文字的任務，說明上下文如何提供學習訊號。想了解某個縮寫在公司文件裡的意思，可以比較一般語料和專業文件所學到的鄰近詞。當資料太少或特定用法很少出現時，也能觀察詞向量為什麼容易偏向常見解釋。

## [第16課｜循環神經網路](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/16-RNN/README.md)

句子的意思常取決於前面讀過什麼，例如「原本很好用，更新後卻經常當機」。這堂介紹循環神經網路如何逐步接收詞元，並以隱藏狀態保留前文。對照短句與長段落，可以理解早期訊息經過多次更新後為何可能被沖淡，以及保留長距離資訊有多困難。

## [第17課｜用循環網路生成文字](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/17-GenerativeNetworks/README.md)

模型可以先閱讀一段開頭，預測下一個字，再將選出的字送回去繼續生成。本課介紹這種反覆取樣的過程。固定起始文字，改變每一步選字的隨機程度，便能觀察輸出如何在重複與多樣之間變化，也能看出早期一次不合適的選擇如何影響後面整段內容。

## [第18課｜Transformer與BERT](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/18-Transformers/README.md)

同一個字放在不同句子裡可能代表完全不同的意思。這堂介紹注意力如何讓每個位置參考其他詞，再以 BERT 說明利用前後文建立表示的方式。可以遮住一句話中的關鍵詞，看看左右兩側分別提供哪些線索，理解補回缺字與從句尾向後續寫的差異。

## [第19課｜命名實體辨識](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/19-NER/README.md)

一則新聞裡可能同時提到人物、組織和地點。這堂把找出名稱的問題拆成逐個位置標記，再把屬於同一名稱的片段接回去。以「臺北市政府」為例，除了判斷它代表哪種實體，還要確認邊界有沒有只截到地名，才能把結果可靠地整理成可查詢的欄位。

## [第20課｜大型語言模型與少樣本提示](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/5-NLP/20-LangModels/README.md)

想把一批留言分成建議、抱怨和詢問，可以先在提示內放幾組已分類的留言，再請模型處理新內容。這堂介紹如何利用指令與少量示範傳達任務規則。比較不同範例順序及容易混淆的案例，可以判斷模型是否理解界線，或只是跟隨最後一個例子的格式。

## [第21課｜基因演算法](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/6-Other/21-GeneticAlgorithms/README.md)

當可能的排列太多，無法逐一嘗試時，可以先保留多組候選解，依表現挑選、組合並加入小幅變動。這堂用演化的概念解釋搜尋過程。以安排一條拜訪多個地點的路線為例，除了總距離，也要確認所有地點都被拜訪，才能設計合理的評分方式。

## [第22課｜深度強化學習](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/6-Other/22-DeepRL/README.md)

代理在環境中選擇動作，收到獎勵後再調整未來的選擇。這堂介紹如何利用神經網路協助估計行動的長期價值。以走迷宮為例，短期離出口更遠的一步可能是繞過障礙的必要動作，這能說明為什麼只追求眼前分數容易錯過真正能完成任務的策略。

## [第23課｜多代理系統](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/6-Other/23-MultiagentSystems/README.md)

多個代理共享同一個環境時，即使每個人都遵循簡單規則，整體仍可能形成複雜行為。這堂介紹合作、競爭與互相影響的情況。想像多台搬運機器人都選擇最近的通道，個別路程雖短，卻可能造成堵塞，因此還需要觀察整體完成時間與協調成本。

## [第24課｜人工智慧倫理與責任](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/7-Ethics/README.md)

當模型協助分配機會或判斷資格，整體準確率無法完整呈現不同群體受到的影響。本課討論公平、透明和責任等議題。以自動篩選申請資料為例，可以分別檢查資料來源、哪些人容易被錯誤排除，以及申請者發現資料有誤時能否要求重新審核。

## [延伸25｜多模態網路、CLIP與VQGAN](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/translations/zh-TW/lessons/X-Extras/X1-MultiModal/README.md)

文字描述和圖片能否放進同一個比較空間？這篇從 CLIP 介紹圖文對應關係，也延伸到結合生成模型的應用。拿同一組照片和幾句描述來配對，可以觀察模型如何衡量相符程度，再分辨從現有圖片找出合適結果和生成新影像各需要哪些能力。

## [延伸X2｜Foundry本機環境](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/lessons/X-Extras/X2-FoundryLocal/README.md)

這篇提供在自己電腦執行模型的課程路線，適合想先了解本機推論條件的讀者。開始前可先確認裝置支援情況、模型下載大小與可用記憶體，再對照講義查看如何呼叫本機服務。模型載入時間與回覆速度各受不同條件影響，評估時可以分開記錄。

## [延伸X3｜Microsoft雲端模型服務](https://github.com/microsoft/AI-For-Beginners/blob/46ee499a1a394a39e0dede586361d477fa982d25/lessons/X-Extras/X3-Foundry/README.md)

這篇介紹選用託管模型時需要準備的雲端環境。與本機練習相比，這條路線需要確認訂閱、模型部署、存取權限及用量費用。若希望在不同裝置上使用同一個服務，可以先了解應用如何指定部署目標，再回查範例依賴的模型版本是否仍能使用。

查核於 2026-12-18 · [專案快照 46ee499](https://github.com/microsoft/AI-For-Beginners/tree/46ee499a1a394a39e0dede586361d477fa982d25) · 依教材目錄與公開說明整理，未執行範例。
