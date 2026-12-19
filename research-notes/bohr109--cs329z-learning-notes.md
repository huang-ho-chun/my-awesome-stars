---
title: "CS 329Z Learning Wiki"
repository: bohr109/cs329z-learning-notes
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f
tested: false
lesson_count: 17
---

# CS 329Z Learning Wiki｜17 單元

[原始目錄](https://github.com/bohr109/cs329z-learning-notes#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

Stanford CS 329Z 的非官方社群導讀。保留原課號，目錄列出 17 講，沒有第 14 和第 16 講。另有 [繁中首頁](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/README.zh-TW.md)，各講導讀為英文，講次內延伸閱讀另列於文末。

## [第 01 講｜代理系統入門](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/01-introduction-to-agentic-systems.md)

從一個代理反覆接收訊息、決定下一步、執行工具再觀察結果的過程，理解代理系統的基本組成。舉例來說，搜尋完成後，系統仍須決定結果夠不夠支持答案。可以逐步標出哪些決定由模型做出、哪些動作由程式執行，以及工作在哪裡結束。

## [第 02 講｜給應用開發者的語言模型基礎](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/02-llms-for-builders.md)

模型讀進一段文字時，文字會先切成較小的單位，再透過模型內部運算取得下一個輸出的機率。這一講從應用角度認識 Transformer、推論和訓練。理解這些差異，有助於解釋同一句指令為何可能出現不同答案，以及長對話為何增加處理負擔。

## [第 03 講｜檢索增強生成與代理](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/03-rag-and-agents.md)

問答助理讀不到公司最新規章時，可以先從文件庫取回相關段落，連同問題一起交給模型。本講介紹檢索與代理決策如何配合，補充材料另談索引和不同候選文件的影響。可比對查詢詞與實際取回的內容，找出答案遺漏條件的原因。

## [第 04 講｜工具使用](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/04-tool-use.md)

模型表示想查詢資料後，還需要有人把這個意圖變成可執行的動作。這一講介紹如何傳遞工具名稱、參數與結果，也能從雙方都會改變環境的評測案例，看出狀態同步的重要性。若使用者已自行改過資料，下一步就得先核對最新內容。

## [第 05 講｜框架與流程編排](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/05-frameworks-and-orchestration.md)

代理工作流程常由數個模型請求、外部工具和分支條件組成。本講介紹框架如何協助管理執行順序和中間狀態。可以把「讀取文件、檢查格式、決定是否需要重做」畫成流程圖，觀察出錯時要回到哪個節點，以及哪些資料可以直接沿用。

## [第 06 講｜代理設計模式與輔助機制](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/06-agent-design-patterns-and-scaffolds.md)

同一個模型放進不同的工作流程，完成任務的能力可能有很大差別。本講介紹規劃、執行、檢查等常見組合，思考哪些環節適合由外部流程提供協助。可把一次產出報告和分段產出後再核對的方式並列，找出新增步驟真正改善的地方。

## [第 07 講｜記憶架構](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/07-agent-memory-architectures.md)

長任務需要保留進度，跨次工作則可能要記住使用者的偏好。這一講介紹代理記憶的組織方式，包含哪些內容值得存下、之後如何找回，以及如何處理不再適用的舊紀錄。可用修改收件地址的例子，檢查助理是否仍會帶入過去的資料。

## [第 08 講｜多代理系統](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/08-multi-agent-systems.md)

將一個大任務分給多個助理，會多出溝通、彙整和解決衝突的工作。本講討論角色之間怎麼協調，哪些資料需要共享，哪些判斷適合分開完成。以兩位助理分別審閱報告為例，若先看到彼此的結論，最後得到相同評價的原因就值得再查。

## [第 09 講｜最佳化](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/09-optimization.md)

代理表現不好時，可以從工作流程、提示內容或模型選擇等不同方向調整。本講帶讀者思考如何先定義觀察指標，再判斷改動是否有用。例如將每次檢索的資料量減半後，除了比較回應速度，也要確認需要跨文件整合的問題是否更容易答錯。

## [第 10 講｜Terminal-Bench 與 Harbor](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/10-evaluating-agents-terminal-bench-and-harbor.md)

代理在終端機裡聲稱完成任務，如何確認檔案真的符合要求？本講從 Terminal-Bench 與 Harbor 介紹可重複的測試環境及結果判定。可以比較模型說出的結論、執行過程和最後留在環境中的狀態，了解哪一種證據最能反映工作是否成功。

## [第 11 講｜代理需要哪些資料](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/11-what-data-do-agents-need.md)

代理學習一項工作時，只有問題和最後答案，可能不足以呈現中間各步如何選擇。這一講介紹任務描述、觀察、動作和結果等不同類型的資料。可以拿一次成功與一次失敗的檔案搜尋來對照，找出在哪個時間點開始出現不同的決策。

## [第 12 講｜資料挑選與品質](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/12-data-selection-and-quality.md)

大量近似的成功案例可能讓資料集看起來很完整，卻漏掉真正困難的少數情境。本講介紹如何從正確性、代表性與重複程度等角度檢視資料。整理客服案例時，可以分開統計常見問題、資訊不足的提問及需要轉交真人的情況，檢查涵蓋程度。

## [第 13 講｜評估基礎與基準設計](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/13-evaluation-fundamentals-and-benchmark-design.md)

要比較兩個代理，需要先定義任務、初始狀態和可接受的結果。這一講介紹如何設計能反映實際需求的基準測試。以整理檔案為例，可以允許不同操作順序，但要確保每個檔案只出現一次，原始內容仍完整，且測試條件對兩個代理相同。

## [第 15 講｜語言模型評審與評估設施](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/15-llm-as-judge-and-evaluation-infrastructure.md)

開放式答案很難只靠文字完全相符來評分。本講介紹讓語言模型依規準判定品質，以及如何保存評測流程所需的輸入與結果。可以交換兩份答案的展示順序，觀察評審偏好是否改變，再抽查人工評分，判斷哪些情況需要額外覆核。

## [第 17 講｜安全與風險](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/17-safety-and-risks.md)

代理接上真實工具之後，一次誤解可能直接改變資料。本講討論如何辨認代理可能犯的錯誤以及外部內容對操作的影響。以整理信件為例，郵件中的指示和使用者交代的任務可能不一致，應能分清何時只需要閱讀，何時必須先暫停確認。

## [第 18 講｜程式設計與軟體代理](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/18-coding-and-software-agents.md)

軟體代理往往要先找出相關檔案，理解現有行為，再提出修改並確認結果。這一講介紹這類任務與單純生成一段程式的差異。即使只打算使用現成工具，也可以學會從修改清單和測試紀錄判斷它完成了哪些工作、哪些功能還沒有受到檢查。

## [第 19 講｜主動式代理](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/19-proactive-agents.md)

有些助理會依時間、事件或使用情境自行提出建議。這一講探討什麼訊號值得觸發行動，何時應該先等候使用者確認。拿行程提醒來說，會議時間改變後，更新提醒可能有幫助，但若同一則通知反覆跳出，就需要重新考慮觸發與取消條件。

### 課內補充閱讀

- [01a history of agents](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/01a-history-of-agents.md)
- [01b reflection and multi agent coordination](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/01b-reflection-and-multi-agent-coordination.md)
- [01c workflow and agent examples](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/01c-workflow-and-agent-examples.md)
- [01d adversarial popups and action validation](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/01d-adversarial-popups-and-action-validation.md)
- [01e privacylens](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/01e-privacylens.md)
- [01f sycophancy and question framing](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/01f-sycophancy-and-question-framing.md)
- [02a transformer worked example](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/02a-transformer-worked-example.md)
- [02b inference and training dry run](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/02b-inference-and-training-dry-run.md)
- [03a rag marginalization](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/03a-rag-marginalization.md)
- [03b indexing](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/03b-indexing.md)
- [04a tau2 bench dual control](https://github.com/bohr109/cs329z-learning-notes/blob/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f/lectures/04a-tau2-bench-dual-control.md)

查核於 2026-12-18 · [目錄版本](https://github.com/bohr109/cs329z-learning-notes/tree/c9d6eb78ffd734813d0eb283cf7623cbb5deeb2f) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
