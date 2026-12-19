---
title: "AI Agent Handbook 白皮書"
repository: aliyun/ai-agent-handbook
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 3d47edb0b51955b1dad332794a26e21ed912d453
tested: false
lesson_count: 35
---

# AI Agent Handbook 白皮書｜35 單元

[原始目錄](https://github.com/aliyun/ai-agent-handbook#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

阿里雲白皮書共 30 章，另有 5 個實務專題。依原目錄放在第 29 章及總結之間。多篇合成的章節連到該章資料夾，內含各篇原文。

前言與調查資料　[前言](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/00-preface/00-preface.md) · [智以致用](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/00-preface/%E6%99%BA%E4%BB%A5%E8%87%B4%E7%94%A8%EF%BC%9A%E4%BB%8E%E9%80%A0%E5%87%BA%E6%99%BA%E8%83%BD%EF%BC%8C%E5%88%B0%E7%94%A8%E5%A5%BD%E6%99%BA%E8%83%BD.md) · [11 月調查](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/00-preface/2026-agent-survey-report.md) · [1 至 7 月調查](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/00-preface/2026-original.md)

## [第 01 章｜AI 原生應用的新階段](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/01-architecture/%E7%AC%AC%2001%20%E7%AB%A0%E3%80%80AI%20%E5%8E%9F%E7%94%9F%E5%BA%94%E7%94%A8%E7%9A%84%E6%96%B0%E9%98%B6%E6%AE%B5.md)

面對一項工作，什麼時候只需要問答，什麼時候值得交給代理持續執行？這一章從應用型態和成熟度談起。可以拿客服查詢來比較，解釋退貨規則、查出特定訂單和完成退貨申請，分別需要哪些資料、操作能力與交付結果的確認機制。

## [第 02 章｜代理應用參考架構](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/01-architecture/%E7%AC%AC%2002%20%E7%AB%A0%E3%80%80Agentic%20Application%20%E5%8F%82%E8%80%83%E6%9E%B6%E6%9E%84.md)

本章從整體架構拆解代理應用需要的部分，釐清模型判斷、執行環境、可調用工具與資料來源如何組合。若想了解一個現成工具到底能不能接入自己的工作，可以沿著請求進入、讀取資料、執行動作到交付結果的過程，逐一檢查缺少什麼。

## [第 03 章｜運作框架與責任範圍](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/02-build/%E7%AC%AC%2003%20%E7%AB%A0%E3%80%80%E8%8C%83%E5%BC%8F%EF%BC%9AHarness%20%E7%9A%84%E4%B8%BB%E6%B5%81%E6%9E%84%E5%BB%BA%E6%96%B9%E5%BC%8F%E5%92%8C%E8%B4%A3%E4%BB%BB%E8%BE%B9%E7%95%8C)

當代理的基本執行框架逐漸標準化，仍有些任務規則需要由使用者或團隊明確決定。本章介紹不同的 Harness 建構方式，以及如何劃分責任。可將工作分成由模型選擇下一步、由框架保留紀錄和由人員決定是否核准，看看各自適合哪些環節。

## [第 04 章｜任務編排與長期協作](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/02-build/%E7%AC%AC%2004%20%E7%AB%A0%E3%80%80%E4%BB%BB%E5%8A%A1%EF%BC%9A%E7%BC%96%E6%8E%92%E3%80%81%E9%95%BF%E7%A8%8B%E6%8E%A8%E8%BF%9B%E4%B8%8E%E5%8D%8F%E4%BD%9C%E6%B5%81%E8%BD%AC.md)

持續好幾天的資料整理工作可能遭遇來源暫時無法取得、其他人尚未交件或執行中斷。這一章討論如何拆解任務、安排先後順序與交接進度。可試著替每個階段寫下輸入、完成條件和下一位負責人需要的資料，檢查中途換人能否順利接手。

## [第 05 章｜上下文與可複用能力](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/02-build/%E7%AC%AC%2005%20%E7%AB%A0%E3%80%80%E4%BF%A1%E6%81%AF%EF%BC%9A%E4%B8%8A%E4%B8%8B%E6%96%87%E3%80%81%E7%8A%B6%E6%80%81%E4%B8%8E%E5%8F%AF%E5%A4%8D%E7%94%A8%E8%83%BD%E5%8A%9B%E8%B5%84%E4%BA%A7.md)

代理在某個步驟需要的資訊，不一定要在每次對話開始時全部載入。這章說明上下文、工作狀態與可重複使用的能力如何分開管理。整理不同專案時，可以把共同的格式規範保存為流程，將這次使用的來源清單與進度留在個別任務裡。

## [第 06 章｜受控執行與交付](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/02-build/%E7%AC%AC%2006%20%E7%AB%A0%E3%80%80%E8%A1%8C%E5%8A%A8%EF%BC%9A%E5%8F%97%E6%8E%A7%E6%89%A7%E8%A1%8C%E3%80%81%E9%AA%8C%E8%AF%81%E5%8F%8D%E9%A6%88%E4%B8%8E%E4%BA%A4%E4%BB%98%E5%87%86%E5%A4%87.md)

工作從提出計畫走到真正修改資料時，還需要清楚的動作範圍、驗證方法與結果回報。這一章討論代理如何取得操作回饋並準備交付。以批次改名為例，先列原名和新名對照，再比對實際變動，最後確認數量與連結，才知道哪些項目需要重做。

## [第 07 章｜執行環境與沙箱](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/03-run/%E7%AC%AC%2007%20%E7%AB%A0%E3%80%80Agent%20%E8%BF%90%E8%A1%8C%E6%97%B6%E4%B8%8E%E6%B2%99%E7%AE%B1)

同一個代理放在本機、遠端或隔離環境，能讀取的檔案與保留的資料可能不同。本章介紹執行環境及沙箱的角色。可用處理一份測試文件為例，追蹤資料如何送進環境、哪些工具可以使用，以及工作結束後要怎麼取得成品並清理暫存內容。

## [第 08 章｜狀態儲存與語意資料](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/03-run/%E7%AC%AC%2008%20%E7%AB%A0%E3%80%80Agent%20%E7%8A%B6%E6%80%81%E5%AD%98%E5%82%A8%E4%B8%8E%E8%AF%AD%E4%B9%89%E8%B5%84%E4%BA%A7)

代理重新開始一項工作時，可能需要取得先前進度，也可能需要找出概念相近的歷史文件。本章討論如何保存兩類資訊。可以把精確的任務編號和自然語言搜尋放在一起比較，理解為何查詢完成狀態與尋找相關案例適合採用不同的資料組織方法。

## [第 09 章｜AI 閘道與流量管理](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/03-run/%E7%AC%AC%2009%20%E7%AB%A0%E3%80%80AI%20%E7%BD%91%E5%85%B3%E4%B8%8E%E7%BB%9F%E4%B8%80%E6%B5%81%E9%87%8F%E6%B2%BB%E7%90%86)

多項應用共用模型服務時，請求會經過哪些路徑，何時切換到另一個模型，是管理成本與品質的重要問題。本章介紹集中管理流量的做法，並附模型路由案例。可將固定格式轉換和需要多步分析的問題分開，觀察各自適合哪一種服務。

## [第 10 章｜非同步任務與自動化](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/03-run/%E7%AC%AC%2010%20%E7%AB%A0%E3%80%80Agent%20%E5%BC%82%E6%AD%A5%E4%BB%BB%E5%8A%A1%E4%B8%8E%E8%87%AA%E5%8A%A8%E5%8C%96%E6%B5%81%E7%A8%8B)

處理大量文件時，使用者不一定要一直停在同一個畫面等候結果。這章介紹如何把耗時工作交給背景流程，並在適當時機回報狀態。可以沿著送出任務、取得編號、查詢進度與領取成果等步驟，檢查重複提交或中途取消會造成什麼影響。

## [第 11 章｜多代理合作與編排](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/03-run/%E7%AC%AC%2011%20%E7%AB%A0%E3%80%80Multi-Agent%20%E5%8D%8F%E4%BD%9C%E4%B8%8E%E7%BC%96%E6%8E%92.md)

多個代理合作前，需要決定誰負責分派、誰可以更動共同資料，以及工作完成後如何彙整。本章從任務協調的角度說明多角色合作。可用共同編寫一份產品規格的情境，觀察平行蒐集資料和依序審核內容各需要哪些交接資訊與完成條件。

## [第 12 章｜分散式通訊](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/03-run/%E7%AC%AC%2012%20%E7%AB%A0%E3%80%80Agent%20%E5%88%86%E5%B8%83%E5%BC%8F%E9%80%9A%E4%BF%A1.md)

兩個代理如果分別運作在不同服務上，就要約定訊息如何傳送、回應怎麼辨識，以及某一方暫時沒有回覆時如何處理。本章介紹跨系統協作的通訊問題。拿訂單查詢當例子，可以思考如何用請求編號配對結果，避免較晚回來的舊資料覆蓋新狀態。

## [第 13 章｜可觀測性](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/04-governance/%E7%AC%AC%2013%20%E7%AB%A0%E3%80%80Agent%20%E7%9A%84%E5%8F%AF%E8%A7%82%E6%B5%8B%E6%80%A7.md)

使用者只看到代理回覆很慢，實際原因可能出在模型排隊、查詢資料或等候另一個工具。本章介紹如何從執行紀錄和各步驟的時間資訊了解系統行為。可沿著一次請求的完整路徑，找出耗時最久的環節，並與正常完成的同類工作比較。

## [第 14 章｜代理安全](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/04-governance/%E7%AC%AC%2014%20%E7%AB%A0%E3%80%80Agent%20%E5%AE%89%E5%85%A8.md)

當代理同時能讀外部文件並調用內部服務，就要留意資料與操作指令之間的界線。這章介紹如何從身分、權限與操作紀錄思考防護。可以拿只能查詢指定資料的助理做例子，確認即使外部文字要求它修改其他資料，仍然會遵守原本的工作範圍。

## [第 15 章｜AI 資產管理](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/04-governance/%E7%AC%AC%2015%20%E7%AB%A0%E3%80%80AI%20%E8%B5%84%E4%BA%A7%E7%9A%84%E5%8F%91%E7%8E%B0%E4%B8%8E%E7%AE%A1%E7%90%86.md)

團隊累積了許多模型、工具與技能後，往往不知道應該選哪個版本，也難以判斷誰仍在使用舊項目。本章討論能力的登錄、查找與管理。可以替一個常用工具列出用途、維護人、相依服務和變更紀錄，理解版本更新前需要通知哪些使用者。

## [第 16 章｜行為生成與品質驗證](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/04-governance/%E7%AC%AC%2016%20%E7%AB%A0%E3%80%80Agent%20%E8%A1%8C%E4%B8%BA%E7%94%9F%E6%88%90%E4%B8%8E%E8%B4%A8%E9%87%8F%E9%AA%8C%E8%AF%81.md)

代理正式上線前，可以準備不同問題和環境狀態，觀察它會採取哪些行動。這章介紹如何將模擬情境與驗證規則配合。以訂位工作來說，可以測試名額已滿、日期不明和訂位成功三種情況，確認助理是否只在取得完整確認資料時才回報完成。

## [第 17 章｜模型調校](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2017%20%E7%AB%A0%E3%80%80%E6%A8%A1%E5%9E%8B%E8%B0%83%E4%BC%98)

同樣一批工作反覆出錯時，團隊可能考慮調整模型。這章聚焦模型本身可以改進的部分，適合用來釐清需要準備哪些資料與評估方式。若錯誤其實來自缺漏的文件，先補資料通常更直接；若模型持續混淆固定分類，才值得進一步比較調校效果。

## [第 18 章｜代理調校](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2018%20%E7%AB%A0%E3%80%80Agent%20%E8%B0%83%E4%BC%98%E6%80%BB%E8%A7%88%E5%92%8C%E5%AE%9E%E8%B7%B5)

代理表現由多個環節共同決定，除了模型外，還有指令、工具說明、資料選擇與流程安排。這一章從整體應用角度介紹改善方法。可挑一組容易失敗的任務，每次只調整一個環節，再觀察成功率、工作時間與成本，辨識真正產生改善的因素。

## [第 19 章｜執行軌跡](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2019%20%E7%AB%A0%E3%80%80Agent%20%E8%BD%A8%E8%BF%B9%E6%95%B0%E6%8D%AE.md)

代理從收到要求到最後交件，中間可能反覆查詢、修改與重試。本章介紹如何利用執行軌跡理解這些決策。比較兩筆相同問題的成功與失敗紀錄，可以先找第一個不同的動作，再查當時模型得到什麼輸入，避免只從最後的錯誤訊息猜測原因。

## [第 20 章｜運行資料處理](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2020%20%E7%AB%A0%E3%80%80Agent%20%E8%BF%90%E8%A1%8C%E6%97%B6%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86.md)

來自不同服務的執行紀錄，可能有欄位不一致、時間順序錯亂和相同事件重複出現的問題。這章說明如何把日常運行資料整理成可供分析的材料。可以用任務編號串起前後步驟，檢查缺少回應的動作究竟仍在等待，還是資料收集時漏掉了紀錄。

## [第 21 章｜黃金資料集](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2021%20%E7%AB%A0%E3%80%80Agent%20%E9%BB%84%E9%87%91%E6%95%B0%E6%8D%AE%E9%9B%86.md)

團隊需要一組可信賴的參考案例，才能判斷改版後的效果是否變好。這章討論如何建立有明確預期結果的資料集。可將常見任務、少見例外和以往發生過的錯誤分開保存，為每筆記下判定理由，讓不同評閱者能依相同標準比較新舊版本。

## [第 22 章｜失敗案例分析](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2022%20%E7%AB%A0%E3%80%80Agent%20%E4%BC%98%E5%8C%96%EF%BC%9ABadcase.md)

遇到代理答錯時，除了留下畫面，也要保留當時的問題、環境、使用資料和預期結果。本章從失敗案例出發，說明如何找出能重現的共同原因。若多個問題都指向同一份過期資料，就可以集中修正來源，之後再用原本失敗的問題驗證結果。

## [第 23 章｜受控的自我改進](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2023%20%E7%AB%A0%E3%80%80%E5%8F%97%E6%8E%A7%E8%87%AA%E8%BF%9B%E5%8C%96.md)

代理從歷史表現提出新的指令或工作方法時，需要知道在哪些條件下可以採用這些改動。這章介紹如何為持續改善設下可檢查的範圍。可將新版本先用在一組已知答案的案例上，核對有沒有犧牲原本穩定的表現，並保留回到舊版的方式。

## [第 24 章｜邊緣執行與全球最佳化](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/05-optimization/%E7%AC%AC%2024%20%E7%AB%A0%E3%80%80Agent%20%E8%BE%B9%E7%BC%98%E8%BF%90%E8%A1%8C%E6%97%B6%E4%B8%8E%E5%85%A8%E7%90%83%E4%BC%98%E5%8C%96.md)

不同地區的使用者連到相同服務，等待時間和可取得的運算資源可能差很多。本章討論把部分工作放到接近使用者的位置，以及跨區域調整服務的做法。可以比較本機預處理與遠端集中處理的差異，估算傳輸量、回應速度和版本維護成本。

## [第 25 章｜研發效率案例](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/%E7%AC%AC%2025%20%E7%AB%A0%E3%80%80%E7%A0%94%E5%8F%91%E6%95%88%E8%83%BD)

這一章彙集程式審查、修補驗證、技術問答與多人研發協作等案例。適合從工作交接的角度閱讀，看看哪些環節能先交由代理整理證據，哪些仍需要工程人員判斷。也可比較單次任務省下的時間，與整個團隊真正縮短的交付週期是否一致。

## [第 26 章｜設計工程案例](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/%E7%AC%AC%2026%20%E7%AB%A0%E3%80%80%E8%AE%BE%E8%AE%A1%E5%B7%A5%E7%A8%8B)

本章以意圖驅動設計和生成式介面為例，介紹如何從描述需求走到提供可操作的成果。可以想像要求助理比較三個方案，文字回答之外，還能用什麼介面讓人調整條件、查看差異並選擇下一步。設計時也要確認介面保留了使用者必要的判斷依據。

## [第 27 章｜維運、安全與企業資訊服務](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/%E7%AC%AC%2027%20%E7%AB%A0%E3%80%80%E8%BF%90%E7%BB%B4%E3%80%81%E5%AE%89%E5%85%A8%E4%B8%8E%E4%BC%81%E4%B8%9AIT)

本章收錄不同企業把代理放進日常維運與資訊服務的經驗，包括汽車產業與連鎖門市情境。閱讀時可以沿著異常被發現、資料被收集到處理結果確認的流程，看哪些問題能跨據點共用規則，哪些狀況需要保留現場資訊並由當地人員接手。

## [第 28 章｜客戶、銷售與營運](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/%E7%AC%AC%2028%20%E7%AB%A0%E3%80%80%E5%AE%A2%E6%88%B7%E3%80%81%E9%94%80%E5%94%AE%E4%B8%8E%E8%BF%90%E8%90%A5)

面向客戶的工作往往需要把不同來源的商品、訂單與互動紀錄連起來。本章介紹企業在客服、銷售和營運場景中的代理應用。可比較查詢現況、提出下一步建議和真正更動客戶資料三種工作，觀察各自需要的資訊、人工確認與成效衡量方式。

## [第 29 章｜多代理基礎設施實務](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/%E7%AC%AC%2029%20%E7%AB%A0%E3%80%80GOAI%20Agent%20Infra%20%E8%B5%9B%E9%81%93%EF%BC%9A%E5%A4%9A%20Agent%20%E5%8D%8F%E5%90%8C%E7%9A%84%E5%89%8D%E6%B2%BF%E5%AE%9E%E8%B7%B5%E6%8E%A2%E7%B4%A2.md)

本章收錄 GOAI 相關的多代理協作探索，重點在支撐多個工作角色共同運作的基礎設施。可把一個複雜任務拆成多個小組，再檢查任務如何分配、資訊如何共享，以及部分工作失敗時如何處理，理解擴大協作規模後新增的管理成本。

## [實務專題｜決策模型](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/%E5%86%B3%E7%AD%96%E6%A8%A1%E5%9E%8B%E4%B8%93%E9%A2%98)

專題從結構化決策、模型路由、工單分派與自動評測等案例，說明如何在有限的候選選項中做出選擇。以客服工單為例，可以比較將每筆要求都交給同一模型處理，和依複雜程度分流的差別，觀察分錯類別時需要付出的補救成本。

## [實務專題｜個人代理](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/Personal%20Agent%20%E4%B8%93%E9%A2%98)

這個專題從產品和服務架構兩個角度觀察個人代理，也討論如何延伸到企業環境。可拿日常行程與工作行事曆作比較，思考一個人的偏好、可存取資料和可以代辦的事項，在加入團隊共享設定後有哪些部分需要重新定義，哪些能力能沿用。

## [實務專題｜客戶現場導入工程](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/FDE%20%E4%B8%93%E9%A2%98)

專題以企業導入 AI 程式設計工具的生命週期為背景，觀察現場工程師如何把產品能力接到實際需求。可沿著需求釐清、試用、交付與後續維護，整理出需要客戶提供的資料、負責驗收的人員，以及從小規模成功走向團隊採用時遇到的問題。

## [實務專題｜代理使用經驗](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/Agent%20%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E4%B8%93%E9%A2%98)

一份回答讀起來很流暢，卻可能省略關鍵條件、數字和例外。這個專題討論代理輸出愈來愈抽象的原因，以及可讀性和準確性之間的取捨。可以將一段原始材料與摘要逐句比對，標出哪些具體資訊被省略、哪些概念需要加上例子才能理解。

## [實務專題｜遞迴自我改進](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453/06-case-study/RSI%20%E4%B8%93%E9%A2%98)

專題聚焦持續改進代理時的架構選擇與調校經驗。若一個流程會依照前次結果調整下一次做法，就需要能分辨新策略究竟改善了任務，還是只適應了評分方式。可分開保留開發用案例和獨立驗證案例，追蹤每一次修改帶來的收益與代價。

## [第 30 章｜從代理應用到代理作業系統](https://github.com/aliyun/ai-agent-handbook/blob/3d47edb0b51955b1dad332794a26e21ed912d453/07-conclusion/%E7%AC%AC%2030%20%E7%AB%A0%E3%80%80%E4%BB%8E%20Agentic%20Application%20%E5%88%B0%20Agentic%20OS.md)

最後一章從單一應用延伸到多個代理共享的工作環境，討論未來如何組織工具、資料與工作資源。可以回頭對照前面各章，找出不同代理反覆需要的能力，例如身分管理、任務保存或狀態觀察，思考哪些適合由共同平台統一提供。

查核於 2026-12-18 · [目錄版本](https://github.com/aliyun/ai-agent-handbook/tree/3d47edb0b51955b1dad332794a26e21ed912d453) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
