---
title: "Learn Claude Code"
repository: shareAI-lab/learn-claude-code
category: 學習資源與教程
tags: [AI 代理, Agent 專業]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 448c75bb596917ad196cc1fb7558f459c5c50fdd
tested: false
lesson_count: 17
---

# Learn Claude Code｜17 單元

[原始目錄](https://github.com/shareAI-lab/learn-claude-code#readme) · [回到收藏](../README.md) · [回學習資源導覽](../dashboard/learning.md)

採用首頁目前列出的 17 課，連到各課中文說明。舊版 docs/zh 保留的 12 課與這份編號不同。課程以教學用代理示範各項機制。

## [第 01 課｜代理迴圈](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s01_agent_loop/README.zh.md)

使用者問「哪份文件昨天更新過？」模型需要先請求查詢，等工具把日期帶回來才能回答。本課把這段互動拆成訊息、工具請求、回傳結果和結束條件。閱讀時可以沿著同一份訊息紀錄，找出助理為何繼續工作，或為何在某一步停下。

## [第 02 課｜選用工具](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s02_tool_use/README.zh.md)

能讀取文字和能改寫檔案是兩種不同的能力。這一課介紹如何依工具名稱把工作交給對應的處理程序，並把結果交還模型。當助理一次請求多項動作時，可以觀察哪些查詢能同時進行，哪些操作得等上一項工作確認完成後才適合開始。

## [第 03 課｜權限判斷](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s03_permission/README.zh.md)

一個任務可能先查看資料夾，接著提出修改檔案的要求。本課介紹操作規則和核准流程，讓讀者理解為什麼某個動作能直接進行，另一個則需要先詢問。可比較只讀任務與修改任務的差異，判斷畫面上的確認訊息實際涵蓋哪些操作。

## [第 04 課｜執行前後的掛鉤](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s04_hooks/README.zh.md)

有些檢查每次使用工具都得做，例如執行前確認目標檔案，結束後記下變更範圍。本課把檢查放在工具執行前後兩個時間點，介紹如何接上固定規則。可以想像只允許改動指定筆記的工作，分辨哪些問題需先擋下，哪些適合事後比對。

## [第 05 課｜規劃待辦事項](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s05_todo_write/README.zh.md)

長任務常有數個看似簡單卻容易遺漏的步驟。這一課介紹如何讓助理先列出待辦事項，再隨處理結果修改進度。拿批次轉檔來說，列出來源、產生檔案和核對數量各有完成條件，就算最後少了核對，也能直接從清單看出還缺哪一步。

## [第 06 課｜委派子任務](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s06_subagent/README.zh.md)

主助理需要查閱一批很長的文件，但最後只需要各文件的版本與日期。本課說明如何讓子代理在獨立的訊息空間內處理這部分資料，再回傳精簡結果。可以看出委派時若忘了指定日期格式、出處或查詢範圍，容易在哪些地方需要返工。

## [第 07 課｜按需載入技能](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s07_skill_loading/README.zh.md)

如果每個任務都帶著所有操作手冊，對話很快就會塞滿。這一課介紹如何先保留技能名稱和用途，等實際需要時才取出完整流程。以整理課程為例，助理可先判斷手上是影片還是講義，再選擇適合的整理步驟，減少無關規則造成的干擾。

## [第 08 課｜壓縮上下文](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s08_context_compact/README.zh.md)

一段工具輸出就可能占掉大量對話空間，尤其在查閱許多長文件時更明顯。本課介紹限制回傳量、裁切片段和整理歷史訊息等做法。讀者可以追蹤壓縮前後是否仍保留原始要求、已完成項目與重要證據，判斷哪些內容日後需要重新查閱。

## [第 09 課｜記憶系統](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s09_memory/README.zh.md)

一個人在不同專案可能分別偏好表格或長文。這一課談如何挑出值得記住的訊息、從對話擷取偏好，再合併重複或衝突的紀錄。可拿臨時要求「這次只寫一句」做例子，思考何時應該保留使用範圍，避免之後每次寫作都被這條要求影響。

## [第 10 課｜任務系統](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s10_task_system/README.zh.md)

有些工作得等其他項目完成才能開始。這一課用任務紀錄、相依關係與磁碟保存來說明跨次工作的管理方式。假設必須先取得完整目錄才能檢查缺項，重新啟動後便可以從紀錄看出哪些條件已滿足、哪些工作還得等來源補齊才能繼續。

## [第 11 課｜背景工作](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s11_background_tasks/README.zh.md)

轉檔可能需要一段時間，助理在等待時仍能整理其他文件。本課介紹如何讓耗時工作在背景執行，完成後再透過通知佇列把結果帶回主流程。可注意工作已送出、程序已結束、輸出檔通過檢查這三個時點，避免過早宣稱任務已經完成。

## [第 12 課｜排程器](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s12_cron_scheduler/README.zh.md)

同樣是定時提醒，有些只需要在目前對話期間生效，有些則需要重新啟動後仍然存在。這一課比較暫時觸發與持久排程的使用場合，說明代理如何在時間條件符合時接回工作。閱讀時可對照一次性的進度提醒與每週固定的資料盤點。

## [第 13 課｜代理團隊](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s13_agent_teams/README.zh.md)

多名助理共同處理一批任務時，怎麼避免兩人同時領取同一件工作？本課從持續存在的隊友、領取任務的機制和隔離的工作目錄介紹分工方式。可沿著一筆任務看誰負責、進度如何傳遞，以及交付結果時怎麼確認其他人的工作沒有被覆寫。

## [第 14 課｜MCP 外掛](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s14_mcp_plugin/README.zh.md)

外接服務可能各自提供搜尋或讀取功能，同名工具容易讓助理選錯目標。這一課介紹如何探索服務提供的工具、用名稱區分來源，再整理成當前任務可用的清單。可以拿兩個不同筆記庫的搜尋服務來比較，觀察查詢究竟會送往哪個位置。

## [第 15 課｜整合代理執行環境](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s15_integrated_harness/README.zh.md)

這堂課將前面介紹的工具、執行環境、任務、團隊、排程和外部服務放回同一個工作迴圈。若一項長工作中途收到背景完成通知，可以沿著訊息的流向，辨識哪些資料會更新任務狀態、哪些需要模型重新判斷，以及何時才該回報使用者。

## [第 16 課｜工作流程執行與續跑](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s16_workflow_runtime/README.zh.md)

一項包含讀取、整理與輸出的固定工作若在最後一步中斷，重新從頭跑可能重複產生相同檔案。這堂課介紹如何透過流程編排、生命週期事件和執行日誌識別先前進度。可以把已確認的輸出和仍在等待的項目分開，理解續跑的起點。

## [第 17 課｜目標迴圈](https://github.com/shareAI-lab/learn-claude-code/blob/448c75bb596917ad196cc1fb7558f459c5c50fdd/s17_goal_loop/README.zh.md)

助理交出一份初稿後，怎麼判斷原始要求是否真的完成？最後一課從目標條件、對話檢查與自動接續工作說起。以逐篇整理收藏為例，清單尚有缺口時要能指出漏掉的項目，若來源無法取得，則要區分需要補資料與可以自行繼續的工作。

查核於 2026-12-18 · [目錄版本](https://github.com/shareAI-lab/learn-claude-code/tree/448c75bb596917ad196cc1fb7558f459c5c50fdd) · 依公開教材目錄及說明整理，練習情境供參考，未執行範例。
