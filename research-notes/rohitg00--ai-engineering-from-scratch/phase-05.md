---
title: AI Engineering from Scratch · Phase 05
repository: rohitg00/ai-engineering-from-scratch
category: 學習資源與教程
resource_type: course
research_template: course
research_template_version: '3.0'
last_reviewed: '2026-12-18'
reviewed_commit: ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9
tested: false
phase: 5
lesson_count: 29
---

# AI Engineering from Scratch｜階段 05．自然語言處理（29 課）

[返回全課程](../rohitg00--ai-engineering-from-scratch.md) · [官方目錄](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/README.md)

## [第 01 課｜文字前處理 · Text Processing: Tokenization, Stemming, Lemmatization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/01-text-processing/docs/en.md)

英文單字可能因時態或複數形式產生變化。這堂比較切詞、去除字尾和還原詞形的目的，幫助判斷搜尋時哪些變化可以合併，哪些專有名詞則應保留原樣。想對照實作時，可看 Python、TypeScript 範例，配套文件有[prompt-preprocessing-advisor](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/01-text-processing/outputs/prompt-preprocessing-advisor.md)。

## [第 02 課｜詞袋與詞頻權重 · Bag of Words, TF-IDF & Text Representation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md)

把文章轉成字詞出現次數，再降低常見詞的影響，可以找出區分文件的代表性字詞。用兩句只有詞序不同的話做比較，便能看見單純計數容易遺失的資訊。這堂的程式示例採用 Python、TypeScript，延伸材料有[prompt-vectorization-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/outputs/prompt-vectorization-picker.md)。

## [第 03 課｜從零認識詞向量 · Word Embeddings: Word2Vec from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md)

Word2Vec 利用目標詞與鄰近詞的關係建立向量。查看一個詞附近有哪些候選，可以觀察語意相近和常出現在相似環境中的差別，了解反義詞為何有時也靠得很近。依官方目錄，本課使用 Python、Julia，隨課附上[skill-embedding-probe](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/outputs/skill-embedding-probe.md)。

## [第 04 課｜全域共現與子詞向量 · GloVe, FastText & Subword Embeddings](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md)

GloVe 利用語料中的整體共現統計，FastText 則能從單字內部的片段取得資訊。比較常用詞、罕見字與新拼法，可以看出不同表示如何處理詞彙不足的情形。教材列出的練習語言包括 Python、TypeScript，另附[skill-embeddings-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/outputs/skill-embeddings-picker.md)。

## [第 05 課｜情緒分析 · Sentiment Analysis](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md)

一句「價格合理，可惜等太久」同時包含肯定與抱怨。這堂介紹從文字判斷情緒傾向的問題，並可比較整段只給一個標籤和針對不同面向分別評估會得到什麼結果。官方範例使用 Python、TypeScript，搭配[prompt-sentiment-baseline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/outputs/prompt-sentiment-baseline.md)。

## [第 06 課｜命名實體辨識 · Named Entity Recognition (NER)](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md)

從新聞中找出人物、機構與地點，需要辨認名稱起訖位置和所屬類別。以含地名的機構為例，若只截取前半段，即使每個字都讀對，最後建立的索引仍可能錯誤。本課可參考的語言有 Python、TypeScript，另可查閱[skill-ner-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/outputs/skill-ner-picker.md)。

## [第 07 課｜詞性與句法分析 · POS Tagging & Syntactic Parsing](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md)

同一個詞在不同句子可以擔任不同角色。這堂從判斷名詞、動詞等詞性出發，再分析修飾和依存關係，幫助理解長句中的主詞、受詞及否定範圍為何容易混淆。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-grammar-pipeline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/outputs/skill-grammar-pipeline.md)。

## [第 08 課｜神經網路文字分類 · Text Classification — CNNs & RNNs for Text](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/docs/en.md)

卷積網路適合找出局部詞組，循環網路則依序累積前文。比較短標題和包含轉折的長篇評論，可以觀察關鍵片語及出現順序對判斷類別各有多少影響。這堂的程式示例採用 Python、TypeScript，延伸材料有[prompt-text-encoder-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/outputs/prompt-text-encoder-picker.md)。

## [第 09 課｜序列轉序列模型 · Sequence-to-Sequence Models](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md)

一段輸入文字和目標輸出不必等長。這堂介紹編碼器如何整理來源資訊，解碼器如何逐步生成結果，並用翻譯或改寫理解輸入過長時固定長度表示可能漏掉哪些內容。依官方目錄，本課使用 Python、TypeScript，隨課附上[prompt-seq2seq-design](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/outputs/prompt-seq2seq-design.md)。

## [第 10 課｜注意力機制 · Attention Mechanism — The Breakthrough](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/10-attention-mechanism/docs/en.md)

翻譯每一個詞時，可以重新對照來源句不同位置，選擇此刻最相關的資訊。沿著注意力權重對照譯文和原文，便能理解長距離依賴與兩種語言詞序差異帶來的挑戰。教材列出的練習語言包括 Python、TypeScript，另附[prompt-attention-shapes](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/10-attention-mechanism/outputs/prompt-attention-shapes.md)。

## [第 11 課｜機器翻譯 · Machine Translation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md)

譯文流暢仍可能漏掉否定、日期或計量單位。這堂將語言轉換視為保留原意的生成任務，適合對照多種譯法，檢查人名一致性、上下文與慣用語是否一起保留。尤其可留意日期與時區是否在翻譯時意外改動。官方範例使用 Python、TypeScript，搭配[skill-mt-evaluator](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/11-machine-translation/outputs/skill-mt-evaluator.md)。

## [第 12 課｜文字摘要 · Text Summarization](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md)

摘錄原文句子與重新組織成較短的文字，各有不同優缺點。用會議紀錄比較兩種摘要時，可同時檢查重要決議是否涵蓋、數字是否正確，以及提案有沒有被寫成定案。本課可參考的語言有 Python、TypeScript，另可查閱[skill-summary-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/12-text-summarization/outputs/skill-summary-picker.md)。

## [第 13 課｜問答系統 · Question Answering Systems](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md)

給定一段參考文件，系統可以找出包含答案的文字，也可以整合多段內容重新作答。這堂有助分辨答案位置、回答方式和資料不足時應表明無法確認的情況。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-qa-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/13-question-answering/outputs/skill-qa-architect.md)。

## [第 14 課｜資訊檢索與搜尋 · Information Retrieval & Search](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/docs/en.md)

查詢專有名詞需要精確匹配，換句話說的問題則可能需要語意搜尋。比較同一組查詢取回的前幾篇文件，能看出找齊相關資料與把最有用文件排在前面的差別。這堂的程式示例採用 Python、TypeScript、Rust，延伸材料有[skill-retrieval-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/outputs/skill-retrieval-picker.md)。

## [第 15 課｜主題模型 · Topic Modeling: LDA, BERTopic](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/15-topic-modeling/docs/en.md)

數千篇文章缺乏分類時，LDA 可以從詞彙共現估計主題，BERTopic 則利用語意表示與分群。透過代表詞和原文對照，可辨認一個主題是否混合多種不同需求。依官方目錄，本課使用 Python、TypeScript、Julia，隨課附上[skill-topic-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/15-topic-modeling/outputs/skill-topic-picker.md)。

## [第 16 課｜文字生成 · Text Generation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/docs/en.md)

模型在每一步都提供多個可能的下一個詞元。這堂介紹選字方式如何影響連貫性和多樣性，適合固定一段故事開頭，比較每次選最高分與隨機取樣產生的差異。教材列出的練習語言包括 Python、TypeScript，另附[prompt-lm-baseline](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/outputs/prompt-lm-baseline.md)。

## [第 17 課｜聊天機器人 · Chatbots: Rule-Based to Neural](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md)

固定規則容易掌握已知問法，神經模型則能處理較多改寫和上下文。從客服對話出發，可以分辨哪些步驟需要明確規則，哪些地方適合開放式回答或轉交真人。真正涉及帳戶變更時還需另外核對身分。官方範例使用 Python、TypeScript，搭配[skill-chatbot-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/outputs/skill-chatbot-architect.md)。

## [第 18 課｜多語言處理 · Multilingual NLP](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md)

不同語言的斷詞方式、書寫方向與資料量各不相同。這堂討論共用模型處理多種語言的情境，適合對照繁中、英文和混合語句，觀察低資源語言容易被平均分數掩蓋的錯誤。本課可參考的語言有 Python、TypeScript，另可查閱[skill-multilingual-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/outputs/skill-multilingual-picker.md)。

## [第 19 課｜子詞切分方法 · Subword Tokenization: BPE, WordPiece, Unigram, SentencePiece](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/19-subword-tokenization/docs/en.md)

BPE、WordPiece 與 Unigram 對詞表和切分方式採取不同策略，SentencePiece 則提供處理文字的工具。比較同一句中英文的切分數量，能估計上下文空間如何被使用。想對照實作時，可看 Python、TypeScript、Rust 範例，配套文件有[skill-bpe-vs-wordpiece](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/19-subword-tokenization/outputs/skill-bpe-vs-wordpiece.md)。

## [第 20 課｜結構化輸出與解碼限制 · Structured Outputs & Constrained Decoding](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md)

表格匯入程式通常期待固定欄位和型別。這堂介紹在生成期間限制可選字詞的思路，幫助區分符合格式、欄位值合理和資訊有原文依據這三種不同的驗收要求。這堂的程式示例採用 Python、TypeScript、Rust，延伸材料有[skill-structured-output-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/outputs/skill-structured-output-picker.md)。

## [第 21 課｜自然語言推論 · NLI & Textual Entailment](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md)

給定一段前提和一句主張，模型要判斷主張可由前提推出、與前提矛盾或資訊不足。用摘要句子回查原文時，這個區分能避免把沒有提到的內容直接判成錯誤。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-nli-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/outputs/skill-nli-picker.md)。

## [第 22 課｜嵌入模型 · Embedding Models Deep Dive](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md)

把句子映射成向量後，可以比較查詢和文件的相關程度。本課聚焦嵌入表示如何形成，適合用關鍵詞相同但意圖不同的問題測試，觀察模型是否抓到真正要找的資訊。教材列出的練習語言包括 Python、TypeScript，另附[skill-embedding-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/outputs/skill-embedding-picker.md)。

## [第 23 課｜檢索用文件切分 · Chunking Strategies for RAG](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/docs/en.md)

按字數、段落或章節切分文件，會改變一次取回的上下文範圍。以條文和附帶例外為例，切得太短可能拆散條件，太長又可能帶入大量不相關的內容。調整重疊範圍可以減少跨段資訊斷裂。官方範例使用 Python、TypeScript，搭配[skill-chunker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/outputs/skill-chunker.md)。

## [第 24 課｜指涉消解 · Coreference Resolution](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md)

「小林把資料交給小王，後者隔天回覆」中的後者指誰？這堂介紹如何連結同一人物的姓名、代名詞與其他稱呼，讓跨句整理事件時，能將動作和責任歸到正確對象。本課可參考的語言有 Python、TypeScript，另可查閱[skill-coref-picker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/24-coreference-resolution/outputs/skill-coref-picker.md)。

## [第 25 課｜實體連結與消歧 · Entity Linking & Disambiguation](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md)

同一個名稱可能指公司、產品或地點。先找出可能對應的資料庫項目，再利用上下文選出合適身分，能減少知識庫裡同名項目被誤合併或同一對象被重複建立的情形。想對照實作時，可看 Python、TypeScript 範例，配套文件有[skill-entity-linker](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/25-entity-linking/outputs/skill-entity-linker.md)。

## [第 26 課｜關係擷取與知識圖譜 · Relation Extraction & Knowledge Graph Construction](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg/docs/en.md)

從「甲公司收購乙公司」擷取兩個實體及有方向的關係，可以建立能跨文件查詢的圖譜。還要保留事件日期與原句，才能區分計畫中、已完成和後來取消的交易。這堂的程式示例採用 Python、TypeScript，延伸材料有[skill-re-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg/outputs/skill-re-designer.md)。

## [第 27 課｜語言模型評估 · LLM Evaluation: RAGAS, DeepEval, G-Eval](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks/docs/en.md)

RAGAS、DeepEval 與 G-Eval 提供不同的評估切入點。把找回的資料是否相關、回答是否依據來源及文字是否清楚分開記錄，有助判斷應調整搜尋還是生成階段。依官方目錄，本課使用 Python、TypeScript，隨課附上[skill-eval-architect](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks/outputs/skill-eval-architect.md)。

## [第 28 課｜長上下文評估 · Long-Context Evaluation: NIAH, RULER, LongBench, MRCR](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/28-long-context-evaluation/docs/en.md)

模型能接收很長的文件，未必能準確找到中段細節。比較單一線索搜尋、多項資訊整合與多輪對話回查，能看出 NIAH、RULER、LongBench 和 MRCR 等測試各自反映的能力。教材列出的練習語言包括 Python、TypeScript，另附[skill-long-context-eval](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/28-long-context-evaluation/outputs/skill-long-context-eval.md)。

## [第 29 課｜對話狀態追蹤 · Dialogue State Tracking](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md)

使用者先指定日期，接著改時間，最後又取消其中一個條件。這堂介紹如何隨對話更新已知欄位，保留仍有效的限制，避免下一輪又把已經撤回的選項當成需求。明確保存尚未回答的欄位也能減少重複詢問。官方範例使用 Python、TypeScript，搭配[skill-dst-designer](https://github.com/rohitg00/ai-engineering-from-scratch/blob/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9/phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/outputs/skill-dst-designer.md)。

查核於 2026-12-18 · [版本 ac1e986](https://github.com/rohitg00/ai-engineering-from-scratch/tree/ac1e9861cb3cac0b9d87db1d2fe21a6322a134d9) · 依官方目錄與教材檔案清單整理，情境供理解概念，未執行範例。
