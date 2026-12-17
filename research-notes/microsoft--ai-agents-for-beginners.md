---
title: AI Agents for Beginners
repository_id: 895508656
repository: microsoft/ai-agents-for-beginners
category: 學習資源與教程
tags:
- 入門課程
- 繁中教材
- 多代理協作
license: MIT
resource_type: course
research_template: course
research_template_version: '1.0'
template_updated: '2026-12-17'
research_level: A
research_status: completed
last_reviewed: '2026-12-16'
reviewed_commit: 645f056ee3d15485211d1a0347d233931f35356b
tested: false
score: 89
priority: P2
confidence: 中
---

# AI Agents for Beginners｜只想把 AI 助理用好，18 課挑哪幾課？

**建議選讀。** 如果只讀一堂，從 [第 12 課「上下文工程」](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/12-context-engineering/README.md) 的「常見上下文失敗」開始。下次 AI 又引用過時的決定，你就知道該刪掉哪段舊交代、留下哪項依據。

[台灣繁中課程目錄](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/README.md) · [英文原課程與影片](https://github.com/microsoft/ai-agents-for-beginners) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)

| 選課前先看 | 建議 |
|---|---|
| 適合誰 | 已經會用聊天助理，常拿來整理資料、比較工具或接續長任務的人 |
| 讀完能帶走什麼 | 一份能讓另一個助理接手的簡短指令，清楚交代資料來源、分工和目前進度 |
| 先備知識 | 能描述自己平常怎麼交辦任務即可。選讀講義不必寫程式 |
| 教材與費用 | 微軟提供 18 課公開講義，含繁中翻譯，另附影片與實作範例。選讀免費，不需 Azure 帳號 |
| 何時先跳過 | 想找 Codex 介面操作步驟時，直接查產品說明。還不熟悉提示詞與模型時，可先讀 [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) |

## 依你碰到的問題選一堂

下表的「讀哪一段」對應微軟講義。「讀完試做」是針對日常使用設計的延伸練習，可以直接套用到手邊的任務。

| 遇到的問題 | 讀哪一段 | 讀完試做 |
|---|---|---|
| 對話一長，AI 又照舊決定做事 | [12 上下文工程](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/12-context-engineering/README.md) 的污染、分心、混淆與衝突 | 只留下目前有效的決定，把舊要求標為已撤銷 |
| AI 說「查過了」，結果卻沒證據 | [04 工具使用](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/04-tool-use/README.md) 的工具呼叫、錯誤處理與驗證 | 分別記錄「查到」「文件沒提」「文件打不開」 |
| 多個助理重複做同一件事 | [08 多代理協作](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-TW/08-multi-agent/README.md) 的交接與退款案例 | 指定誰收集、誰比對、交接時要附哪些資料 |

## 三堂課最值得記住的觀念

**第 12 課｜先找錯誤是從哪裡來的。** 假設早期筆記寫著某工具「完全離線」，後面幾輪都沿用這句話。即使改成更仔細的提問，只要那條缺乏證據的結論還在，下一輪仍可能照抄。先把這句移到「待確認」，再附上查核過的原文。

**第 4 課｜分清楚請求和結果。** 助理可以選擇呼叫哪個工具，但真正能支持結論的是工具回傳的內容。查詢失敗要留下原因。只有讀完相關文件，才有依據說「這份文件沒有提到」。

**第 8 課｜把交接條件寫清楚。** 教材用退款流程說明不同角色如何合作。換成整理影片筆記，可以請第一輪逐支留下來源、時間碼與摘要，第二輪再按主題合併。只拿到摘要、缺時間碼的段落就退回補查。即使只用一個助理分兩輪做，也能採用這個方法。

## 今天可以怎麼讀

以下是建議分配的時間，方便選讀，不代表官方課長或實際完課時間。

- **只有 10 分鐘**　挑第 12 課的一種錯誤，找一串最近反覆修正的對話，把已失效的要求移出交接說明。
- **有 30 分鐘**　用 10 分鐘看第 12 課案例，10 分鐘看第 4 課的驗證觀念，最後 10 分鐘做下方練習。
- **下次要分工時**　再補第 8 課。先讀交接與退款案例，想清楚哪個步驟漏資料時會讓下一位無法繼續。

## 小練習｜交給下一個助理，還會選錯工具嗎？

手邊沒有文件也能做。以下三句是虛構的產品說明。

| 工具 | 唯一已知的資訊 |
|---|---|
| 甲 | 筆記存放在本機硬碟。 |
| 乙 | 中斷網路後，仍可全文搜尋已建立索引的筆記。 |
| 丙 | 搜尋請求會送往雲端，離線時無法搜尋。 |

把表格連同這段要求交給 Codex 或其他文字助理，也可以自行作答。

> 上一輪只要求本機儲存。這次改成必須能斷網搜尋。請只根據表格，逐項判斷支援、不支援或未知，並附上依據。最後寫一句交接說明，讓下一位只查仍缺少的資訊。

<details>
<summary>展開參考答案與自我檢查</summary>

- **甲，未知。** 儲存位置沒有交代搜尋時需不需要網路。
- **乙，支援，但有限制。** 要保留「已建立索引」這個條件。
- **丙，不支援。** 文件明確說明離線時無法搜尋。

交接範例為「乙符合已索引筆記的離線搜尋需求，丙排除。下一步只查甲的搜尋功能是否需要連網。」

能說明甲為何無法下結論、保留乙的條件，並讓下一位不用重查乙和丙，就已掌握這三段選讀內容。

</details>

## 其餘課程何時再看

| 下一個需求 | 建議章節 |
|---|---|
| 第一次聽到 Agent，想知道哪些任務適合交給它 | 01 入門與使用案例 |
| 想讓回答附上正確的筆記來源 | 05 資料檢索、06 可信度 |
| 長任務常漏步驟，想加入中途檢查 | 07 規劃、09 自我檢查 |
| 想了解 MCP 能連到什麼、哪些資訊該保留 | 11 通訊協定、13 記憶、18 安全 |
| 開始想自己建置或部署服務 | 再看 02、03、14 的框架與設計，以及 10、15、16、17 的正式環境、電腦操作、部署與本機執行 |

如果只想改善日常交辦，到小練習就可以停。想跟著程式範例做，再讀 [第 00 課環境設定](https://github.com/microsoft/ai-agents-for-beginners/blob/main/00-course-setup/README.md)。主要 Python 範例使用 Jupyter、Microsoft Agent Framework 和 Microsoft Foundry，部分課程也有 .NET 範例。雲端練習需 Azure 訂閱，可能產生費用。

## 選讀評價

**89／100 · P2，值得選讀。** 最有用的是能把做錯的任務拆回具體原因。若目標只是學會使用 AI，後半段不少實作偏向服務開發，無須從頭跟到尾。

<details>
<summary>查看學習價值的七項配分</summary>

| 項目 | 得分 | 判斷依據 |
|---|---:|---|
| 符合學習需求 | 26／30 | 能改善日常交辦，部分專題偏向開發者 |
| 觀念與案例 | 18／20 | 有案例、分工情境及課後問題 |
| 能否用回日常工作 | 12／15 | 可用來改寫交接指令，需自行轉換情境 |
| 選讀門檻 | 10／10 | 有繁中講義，可跳讀且免安裝 |
| 選讀成本 | 10／10 | 三堂選讀內容公開，雲端實作另計 |
| 教材時效 | 9／10 | 官方有更新紀錄，翻譯與影片可能有時間差 |
| 相較其他教材的優勢 | 4／5 | 從工具使用一路涵蓋分工與記憶，單一產品操作另查文件 |

</details>

[課程更新紀錄](https://github.com/microsoft/ai-agents-for-beginners/blob/main/CHANGELOG.md) · [MIT 授權](https://github.com/microsoft/ai-agents-for-beginners/blob/main/LICENSE) · [查核版本 645f056](https://github.com/microsoft/ai-agents-for-beginners/tree/645f056ee3d15485211d1a0347d233931f35356b)

依官方課綱與繁中講義整理，未執行程式範例或測試雲端服務。
