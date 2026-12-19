---
title: Agents From Scratch
repository: langchain-ai/agents-from-scratch
category: 學習資源與教程
tags: [課程教材, AI代理]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 20e94486a11e1dd94ddc601d63b0395a275fc592
tested: false
lesson_count: 4
supplement_count: 3
---

# Agents From Scratch｜從信箱分流到記住偏好的 4 堂課

[官方目錄](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/README.md) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

LangChain 用同一位郵件助理串起四本實作筆記。課前環境、LangGraph 導讀與課後 Gmail 串接另列。正課用模擬信箱與行事曆，模型和評測服務仍需另行設定。

## [課前準備｜執行環境](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/README.md#environment-setup)

範例需要 Python 3.11 以上，官方分別列出用 uv 或 pip 安裝套件的方式。先確認是在同一個環境開啟筆記本，再依說明設定 OpenAI 與 LangSmith 所需的環境變數。若只想讀懂設計，可直接看流程圖，無須讓程式存取自己的信箱。

## [導讀｜LangGraph入門](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/notebooks/langgraph_101.ipynb)

先比較固定流程和會自己選工具的代理。以信箱為例，確認來信類別可以是固定步驟，是否要查行事曆則取決於信中需求。這份導讀介紹聊天模型、工具呼叫、節點、連線和記憶，並說明如何在 LangGraph Studio 觀察每一步收到的內容。

## [第01課｜建立郵件助理](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/notebooks/agent.ipynb)

一封促銷信與一封約時間的信進入信箱後，並不需要相同的處理。第一堂從郵件分流開始，接著讓代理決定如何回應，必要時搭配模擬工具。沿著圖上的路徑看，可以分辨哪些信在第一步就結束，哪些信會交給助理繼續處理，以及錯誤可能出在哪一步。

## [第02課｜評估回覆與工具選擇](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/notebooks/evaluation.ipynb)

信件寫得有禮貌，日期卻可能排錯。這堂用既有郵件資料集分開檢驗分流決策、工具呼叫和回信內容，介紹 Pytest 與 LangSmith 的評估方式。模型可以協助評閱文字，具體日期與操作仍可逐項核對，方便比較修改提示詞前後究竟改善了哪一部分。

## [第03課｜把重要操作交給人確認](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/notebooks/hitl.ipynb)

代理能先擬好內容，等到即將寄信或建立會議時再停下來請人檢查。本課介紹如何在指定工具呼叫前插入人工審核，並透過 Agent Inbox 查看待處理事項。以改期邀請為例，可在送出前核對時區、收件人和會議長度，避免一封看似合理的回覆造成誤約。

## [第04課｜讓助理記住偏好](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/notebooks/memory.ipynb)

如果每次都要重新提醒助理不要在週五下午安排會議，單次審核只能處理眼前這封信。本課用 LangGraph Store 保存從使用者回饋整理的偏好，讓後續工作也能取用。可比較一次性請假和長期排程習慣，思考哪些修正值得沿用、哪些應隨對話結束。

## [課後延伸｜Gmail串接與部署](https://github.com/langchain-ai/agents-from-scratch/blob/20e94486a11e1dd94ddc601d63b0395a275fc592/src/email_assistant/tools/gmail/README.md)

前面四堂使用模擬工具，這份補充說明才涉及 Google API 憑證與實際郵件服務，並提供部署到 LangGraph Platform 的說明。閱讀時先確認哪個帳戶提供資料、哪些動作會真的送出，以及人工審核設在哪裡，才能判斷是否需要把練習搬到線上。

查核於 2026-12-18 · [專案快照 20e9448](https://github.com/langchain-ai/agents-from-scratch/tree/20e94486a11e1dd94ddc601d63b0395a275fc592) · 依教材目錄與公開說明整理，未執行範例。
