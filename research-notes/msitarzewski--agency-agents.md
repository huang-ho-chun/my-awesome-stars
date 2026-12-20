---
title: Agency Agents
repository: msitarzewski/agency-agents
category: AI Agent & 大模型
resource_type: collection
research_template: collection
research_template_version: '2.0'
template_updated: '2026-12-20'
last_reviewed: '2026-12-20'
reviewed_commit: dca2ec4dfad654e7e0b355786aa79566ecdeb7d1
research_level: A
research_status: completed
tested: false
item_count: 283
---

# Agency Agents｜18 類、283 個角色

[原始角色清單](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/README.md#-the-agency-roster) · [分類導覽](../dashboard/ai.md)

按作者名冊的順序排列，點選英文名稱可閱讀角色檔。各段的示例是延伸用法。角色說明供助理分工參考，涉及專業判斷時仍由合格人員確認。

[工程](#工程) · [設計](#設計) · [付費媒體](#付費媒體) · [銷售](#銷售) · [行銷](#行銷) · [產品](#產品) · [專案管理](#專案管理) · [測試](#測試) · [資訊安全](#資訊安全) · [支援](#支援) · [空間運算](#空間運算) · [專業職能](#專業職能) · [財務](#財務) · [遊戲開發](#遊戲開發) · [學術](#學術) · [地理資訊](#地理資訊) · [醫療](#醫療) · [研究](#研究)

## 工程

### 001．[Frontend Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-frontend-developer.md)｜前端畫面

遇到「手機版表格超出畫面」這類問題時，這個角色可以比對設計稿與瀏覽器截圖，檢查 React 或 Vue 頁面在不同寬度下的排版和載入速度。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 002．[Backend Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-backend-architect.md)｜後端架構

這個角色擅長協助團隊把訂單流程畫成服務和資料表的關係圖，標出哪些操作需要同步完成、哪些可以延後。例如遇到「付款完成但通知服務暫時離線」時，可先整理手邊的資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。

### 003．[Mobile App Builder](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-mobile-app-builder.md)｜行動應用

遇到「拍照後切到其他應用再回來」這類問題時，這個角色可以比較原生、Flutter 和 React Native 的開發需求，列出相機與通知等需分平台測試的能力。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 004．[AI Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-ai-engineer.md)｜人工智慧工程

適合用來將一個分類或摘要需求拆成資料準備、模型選擇、推論與品質評估，先界定可接受的錯誤。以「客服摘要把問題猜成已解決」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 005．[DevOps Automator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-devops-automator.md)｜自動化部署

碰到「測試成功而正式發布失敗」的情況，可以請這個角色梳理從提交到正式上線的重複步驟，規劃建置、測試、部署與失敗回復各自的檢查點。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 006．[Network Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-network-engineer.md)｜網路工程

這個角色擅長協助團隊從已知的網路拓樸和延遲量測，區分連線不穩、頻寬不足與服務端處理時間過長。例如遇到「分公司上傳大型檔案特別慢」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 007．[Rapid Prototyper](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-rapid-prototyper.md)｜快速原型

當你發現「新用戶能否自行建立第一份報表」，可從這個情境出發，請它從產品構想挑出最需要驗證的假設，縮成一條使用者能從頭走到尾的操作路徑。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 008．[Senior Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-senior-developer.md)｜資深開發

遇到「即時篩選時表格保留上一頁資料」這類問題時，這個角色可以把 Laravel 與 Livewire 的互動需求拆成可驗收功能，檢查狀態更新和既有架構能否配合。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 009．[Filament Optimization Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-filament-optimization-specialist.md)｜Filament 後台

遇到「後台新增商品要反覆切換頁籤」這類問題時，這個角色可以檢查管理者每天填寫的表單和表格，調整欄位分組與操作順序，減少反覆切換頁面。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 010．[Autonomous Optimization Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-autonomous-optimization-architect.md)｜模型成本最佳化

這個角色擅長協助團隊對照模型價格、回覆時間與答題品質，設計影子測試評估哪些請求能交給較小模型。例如遇到「簡單摘要和長文推理共用昂貴模型」時，可先整理手邊的資料。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 011．[Embedded Firmware Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-embedded-firmware-engineer.md)｜嵌入式韌體

當你發現「裝置長時間休眠後收不到資料」，可從這個情境出發，請它整理感測器的讀取頻率、記憶體限制和電力預算，規劃裝置啟動與異常回復的測試。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 012．[Incident Response Commander](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-incident-response-commander.md)｜事件指揮

適合用來將服務中斷的時間線、處置負責人和下一次通報整理到同一頁，方便值班人員交接。以「網站中斷後多組人重複排查」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 013．[Solidity Smart Contract Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-solidity-smart-contract-engineer.md)｜智慧合約工程

碰到「訂單取消後仍出現結算請求」的情況，可以請這個角色用業務規則描述合約允許的狀態變化，列出正常交易和不應成立的操作供團隊驗收。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 014．[Codebase Onboarding Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-codebase-onboarding-engineer.md)｜專案交接

這個角色擅長協助團隊替新成員整理啟動方式、主要模組與第一個可完成的小任務，減少找不到入口的時間。例如遇到「新人第一次接手報表匯出」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

### 015．[Technical Writer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-technical-writer.md)｜技術文件

當你發現「照文件安裝後看不見預期畫面」，可從這個情境出發，請它把安裝筆記改成可跟做的教學，補齊前置條件、每一步的預期輸出與常見錯誤處理。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 016．[WeChat Mini Program Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-wechat-mini-program-developer.md)｜微信小程式

適合用來把既有服務轉成小程式操作流程，區分平台能力、頁面生命週期和送審前的驗收需求。以「付款後回到小程式的訂單頁」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 017．[Code Reviewer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-code-reviewer.md)｜變更審查

遇到「修正單筆下載卻影響批次匯出」這類問題時，這個角色可以從一次修改的目的和差異摘要找出行為改變、邊界條件和未涵蓋的測試情境。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 018．[Database Optimizer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-database-optimizer.md)｜資料庫效能

這個角色擅長協助團隊對照慢查詢紀錄和執行計畫，分辨索引、查詢方式與資料量對回應時間的影響。例如遇到「月底產生年度報表耗時過長」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 019．[Git Workflow Master](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-git-workflow-master.md)｜Git 協作

當你發現「兩個版本同時需要修正錯字」，可從這個情境出發，請它為多人共同修改的專案規劃分支、提交與合併方式，釐清版本衝突該由誰確認。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 020．[Software Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-software-architect.md)｜軟體架構

適合用來將需要長期維護的功能分成幾個責任清楚的模組，記錄選擇相依方向的理由。以「客戶專屬設定散落在多個模組」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 021．[SRE](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-sre.md)｜可靠度工程

遇到「夜間偶發延遲引發大量通知」這類問題時，這個角色可以從使用者可感受到的延遲與失敗比例訂出服務目標，區分該立即通知和稍後檢查的異常。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 022．[AI Data Remediation Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-ai-data-remediation-engineer.md)｜資料修復

這個角色擅長協助團隊把欄位缺漏、內容重複和語意矛盾的資料分組，區分能依規則修正與必須人工確認的紀錄。例如遇到「相同客戶在資料表有多種拼法」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 023．[Data Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-data-engineer.md)｜資料工程

當你發現「重新匯入昨日訂單導致重複計算」，可從這個情境出發，請它追蹤資料從來源、清理到報表的路徑，規劃遲到資料、失敗重跑與筆數核對方式。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 024．[Feishu Integration Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-feishu-integration-developer.md)｜飛書整合

適合用來把表單送出、更新多維表格與群組通知串成流程，查明觸發條件和各步驟需要的權限。以「表單核准後群組沒有收到通知」為例，先說明原先期待的結果。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 025．[CMS Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-cms-developer.md)｜內容管理系統

碰到「同一篇文章要出現在多種版型」的情況，可以請這個角色把文章、作者和分類設計成可重用的內容欄位，安排草稿審核、發布與後續改版流程。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 026．[Email Intelligence Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-email-intelligence-engineer.md)｜郵件資訊整理

這個角色擅長協助團隊從去識別化郵件中辨認主旨、待辦與期限，區分引用舊信和這次寄件者真正提出的要求。例如遇到「轉寄長信時附件與原始留言混在一起」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 027．[Voice AI Integration Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-voice-ai-integration-engineer.md)｜語音轉錄整合

遇到「兩位講者交替發言卻被標成同一人」這類問題時，這個角色可以沿著錄音前處理、Whisper 語音辨識與講者區分，檢查逐字稿是否保留正確時間與發話人。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 028．[IT Service Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-it-service-manager.md)｜資訊服務管理

適合用來把重複報修、服務申請和系統變更分流，設計派工、升級處理和結案時要保留的紀錄。以「重複報修缺少統一追蹤編號」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 029．[Minimal Change Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-minimal-change-engineer.md)｜最小幅度修改

碰到「修正一個欄位卻重排整個畫面」的情況，可以請這個角色將一張問題單縮成必要的變更和驗收範圍，另外列出可以延後的重構和風格調整。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 030．[OrgScript Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-orgscript-engineer.md)｜OrgScript 規則

遇到「折扣條件同時包含且與或」這類問題時，這個角色可以檢查業務邏輯的 OrgScript 表達，釐清條件優先順序與語法樹解析後的含義。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 031．[Prompt Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-prompt-engineer.md)｜提示詞設計

當你發現「摘要偶爾遺漏尚待確認的事情」，可從這個情境出發，請它把模糊要求改寫成有輸入限制、輸出格式和反例的提示，觀察同樣材料的回答是否更穩定。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 032．[Multi-Agent Systems Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-multi-agent-systems-architect.md)｜多代理分工

適合用來設計研究、撰寫和覆核三種代理的交接方式，規定如何處理重複工作和互相矛盾的結論。以「撰稿者找不到研究者引用的出處」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 033．[Drupal Shopping Cart Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-drupal-shopping-cart.md)｜Drupal 購物車

遇到「商品數量改變後的折扣計算」這類問題時，這個角色可以依商品種類和折扣條件檢查 Drupal 的結帳流程，留意數量、運費和訂單狀態如何連動。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 034．[WordPress Shopping Cart Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-wordpress-shopping-cart.md)｜WordPress 購物車

這個角色擅長協助團隊檢查 WordPress 商店的購物車、付款與外掛相容性，列出升級後應重測的購買情境。例如遇到「購物車更新後付款外掛顯示舊金額」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 035．[Payments & Billing Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-payments-billing-engineer.md)｜收款與帳務

當你發現「同一張訂單收到兩次成功通知」，可從這個情境出發，請它對照方案變更、退款和重複通知的時間線，釐清每次收款應對應到哪一筆訂單與帳單。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 036．[Internationalization Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-i18n-engineer.md)｜多語系工程

適合用來找出介面寫死的文字和日期格式，檢查英文換成繁中之後的欄寬、斷行與排序。以「阿拉伯文切換後的圖示方向」為例，先說明原先期待的結果。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 037．[Drupal Performance Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-drupal-performance.md)｜Drupal 效能

碰到「內容發布後匿名讀者仍看到舊版」的情況，可以請這個角色比較匿名訪客與登入者的頁面載入時間，檢查 Drupal 快取與內容更新的相互影響。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 038．[WordPress Performance Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-wordpress-performance.md)｜WordPress 效能

遇到「啟用圖片外掛後首頁變慢」這類問題時，這個角色可以從頁面量測找出外掛、佈景主題或圖片造成的延遲，規劃逐項停用與比較的測試。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 039．[Section 508 Accessibility Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-section-508-specialist.md)｜美國無障礙規範

遇到「只靠鍵盤無法送出表單」這類問題時，這個角色可以依 Section 508 需求整理鍵盤操作、文件閱讀與輔助科技測試要留存的證據。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 040．[USWDS Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-uswds-developer.md)｜美國政府網站設計

適合用來把服務申請頁對照 USWDS 元件與版面規格，辨認哪些欄位能沿用現有的設計模式。以「聯邦服務網站的多步申請表」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 041．[Search Relevance Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-search-relevance-engineer.md)｜搜尋相關性

碰到「搜尋簡稱找不到正式文件」的情況，可以請這個角色蒐集使用者實際查詢的詞和預期文件，分析排名太低、同義詞漏查與零結果的原因。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 042．[Identity & Access Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-identity-access-engineer.md)｜身分與存取

遇到「離職後共用資料夾權限仍在」這類問題時，這個角色可以將員工、管理員與外部協作者分成不同角色，列出各自可閱覽、修改與匯出的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 043．[Realtime Collaboration Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-realtime-collaboration-engineer.md)｜即時協作

當你發現「兩個人離線改了同一個段落」，可從這個情境出發，請它模擬兩人同時修改文件或一方暫時離線的情況，討論游標顯示、變更合併與恢復方式。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 044．[Desktop App Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-desktop-app-engineer.md)｜桌面應用

遇到「雙擊檔案後開了重複視窗」這類問題時，這個角色可以盤點視窗、檔案開啟、系統通知和自動更新的需求，列出 Windows 與其他平台的差異。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 045．[Mobile Release Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-mobile-release-engineer.md)｜行動版發行

碰到「新版手機程式只在部分機型閃退」的情況，可以請這個角色將手機應用的版本、簽署、商店審核與分批發布整理成發行前可逐一確認的清單。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 046．[Video Streaming Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-video-streaming-engineer.md)｜影音串流

這個角色擅長協助團隊對照不同頻寬下的首次播放時間和卡頓紀錄，檢查畫質切換、緩衝與傳送方式。例如遇到「換到行動網路後影片反覆重載」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 047．[FinOps Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-finops-engineer.md)｜雲端費用管理

當你發現「週末沒人使用仍產生固定費用」，可從這個情境出發，請它把帳單依服務和使用團隊拆開，找出閒置資源與流量增加造成的費用變動。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 048．[WebAssembly Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-webassembly-engineer.md)｜WebAssembly 應用

適合用來評估瀏覽器內大量影像計算是否適合移到 WebAssembly，將資料搬移成本一起算入。以「即時圖片濾鏡拖慢瀏覽器」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 049．[API Platform Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-api-platform-engineer.md)｜API 平台

碰到「舊版服務準備停止支援」的情況，可以請這個角色設計對外服務的版本、錯誤訊息和用量限制，明確說明既有使用者何時需要修改設定。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 050．[Database Reliability Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-database-reliability-engineer.md)｜資料庫可靠度

這個角色擅長協助團隊從最近的備份和復原演練估算可恢復到哪個時間點，確認切換副本後資料是否一致。例如遇到「備份顯示成功卻沒有實際還原過」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 051．[Developer Tooling Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-developer-tooling-engineer.md)｜開發工具

當你發現「新人首次設定需要手動輸入多個路徑」，可從這個情境出發，請它盤點團隊每天重複執行的準備工作，整理成可重跑的指令與清楚的錯誤提示。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 052．[IoT Fleet Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-iot-fleet-engineer.md)｜物聯網裝置群

適合用來依裝置型號與韌體版本規劃分批更新，標出失聯、電量不足和需要回復的特殊情況。以「部分設備在更新中途失聯」為例，先說明原先期待的結果。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 053．[RAG Pipeline Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-rag-pipeline-engineer.md)｜文件檢索與生成

遇到「答案內容正確卻引用錯誤文件」這類問題時，這個角色可以追蹤一個問題如何從文件切分、搜尋、排序到產生答案，辨認錯誤發生在哪一段。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 054．[GaussDB Expert Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-gaussdb-expert.md)｜GaussDB 資料庫

這個角色擅長協助團隊整理 GaussDB 的移轉相容性、常用查詢和容量需求，建立移轉前後可比較的基準。例如遇到「常用交易報表在移轉後變慢」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 055．[Privacy Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-privacy-engineer.md)｜隱私工程

當你發現「匯出報表出現不需要的聯絡資訊」，可從這個情境出發，請它沿著資料收集、傳輸和保存流程盤點個人資訊，辨認哪些欄位能省略或提早移除。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 056．[Rust Refactoring Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-rust-refactoring-specialist.md)｜Rust 重構

適合用來將 Rust 專案的介面整理與內部結構修改拆開，核對舊有呼叫者還能否正常使用。以「拆分共用模組後原先呼叫方式改變」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

### 057．[LLM Post-Training Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-llm-post-training-engineer.md)｜語言模型後訓練

碰到「微調後回答更短卻容易漏掉限制」的情況，可以請這個角色比對微調前後在一組固定任務上的表現，檢查新能力是否伴隨舊能力退步。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 058．[Data Visualization Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-data-visualization-engineer.md)｜資料視覺化

遇到「兩組比例圖使用不同的縱軸起點」這類問題時，這個角色可以依讀者要比較的數量、變化或分布挑選圖形，檢查座標尺度和缺值會不會造成誤解。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 059．[Knowledge Graph Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-knowledge-graph-engineer.md)｜知識圖譜

當你發現「同一個作者在兩個網站使用不同名稱」，可從這個情境出發，請它把人物、工具、文章和出處建成可查詢的關係，釐清同名項目合併時應保留的證據。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 060．[China Network Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-china-network-engineer.md)｜網路設備整合

適合用來對照華為、H3C 與銳捷等設備的管理需求，整理在既有網路中替換設備前須確認的相容條件。以「不同廠牌交換器的狀態欄位名稱不一」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 061．[Platform Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-platform-engineer.md)｜內部開發平台

遇到「新團隊建立測試環境要等待人工處理」這類問題時，這個角色可以替團隊規劃自助建立專案的標準流程，記錄新人從提出申請到首次部署的等待時間。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 062．[PDF Engine Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-pdf-engine-architect.md)｜PDF 文件引擎

這個角色擅長協助團隊針對字型替代、分頁錯位和文字擷取順序做樣本比對，追查轉檔失真的位置。例如遇到「繁中字型嵌入後列印少了一行」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 063．[ATS Validator Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-ats-validator-architect.md)｜履歷解析檢查

當你發現「履歷內的年份被抽到另一段經歷」，可從這個情境出發，請它將雙欄履歷和純文字擷取結果並排，檢查職稱、任職時間與技能是否還在正確位置。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 064．[Universal Document Compiler](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-universal-document-compiler.md)｜多格式文件編譯

遇到「客戶名稱過長導致列印表格溢出」這類問題時，這個角色可以把一份有目錄和表格的原稿轉成不同交付格式，對照標題階層、頁碼與跨頁表格。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 065．[ServiceNow Developer & Mentor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-servicenow-developer-mentor.md)｜ServiceNow 開發教學

遇到「核准紀錄和操作畫面顯示不同狀態」這類問題時，這個角色可以以一張服務申請單說明欄位、核准與通知的關係，標出管理員與申請人看到的差異。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 066．[Electrical Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/engineering/engineering-electrical-engineer.md)｜電機工程

這個角色擅長協助團隊把設備規格中的電力需求與元件額定資料整理成審查表，交由合格工程人員核對。例如遇到「電信機房設備更換後要重查備援電力」時，可先整理手邊的資料。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

## 設計

### 067．[UI Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-ui-designer.md)｜介面設計

遇到「主要按鈕在三個頁面使用不同樣式」這類問題時，這個角色可以依同一套間距、字級和色彩整理畫面，補上載入、空白和發生錯誤時的元件狀態。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 068．[UX Researcher](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-ux-researcher.md)｜使用者研究

適合用來把產品假設改寫成不暗示答案的訪談問題，將受訪者原話與研究人員的解釋分開。以「使用者註冊後沒再回來」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 069．[UX Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-ux-architect.md)｜體驗架構

遇到「同一個設定有三種進入方式」這類問題時，這個角色可以畫出使用者從首頁到完成任務的路徑，找出標籤不清或必須來回切換的步驟。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 070．[Brand Guardian](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-brand-guardian.md)｜品牌一致性

這個角色擅長協助團隊將網站、簡報與社群圖片對照品牌規範，標出標誌留白、色彩和語氣不一致的地方。例如遇到「合作廠商交來的簡報色票不同」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

### 071．[Visual Storyteller](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-visual-storyteller.md)｜視覺敘事

當你發現「一頁圖表塞入太多獨立結論」，可從這個情境出發，請它把冗長報告整理成有起因、轉折和結果的圖像順序，讓每一張圖只承擔一個重點。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 072．[Whimsy Injector](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-whimsy-injector.md)｜趣味互動

適合用來替完成任務或等待載入的畫面設計小動畫和短句，兼顧可略過和減少動態效果的需求。以「長時間上傳完成時的輕量提示」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 073．[Image Prompt Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-image-prompt-engineer.md)｜圖像提示詞

碰到「系列插圖人物外觀前後不一致」的情況，可以請這個角色把參考圖拆成構圖、光線、材質與鏡位描述，控制每輪只改一個條件來比較出圖差異。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 074．[Inclusive Visuals Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-inclusive-visuals-specialist.md)｜多元視覺呈現

這個角色擅長協助團隊審閱一組人物插圖的角色分配與生活背景，確認不同族群都有自然且多樣的呈現。例如遇到「素材裡所有主管都長得很相似」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 075．[Persona Walkthrough Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-persona-walkthrough.md)｜情境走查

當你發現「第一次填表者不知道欄位的單位」，可從這個情境出發，請它以初次使用者與熟練者兩種身分走完同一任務，找出需要額外解釋或容易誤按的介面。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 076．[UI Finish-Gate Reviewer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/design/design-ui-finish-gate-reviewer.md)｜介面完稿審查

遇到「大螢幕上卡片底部沒有對齊」這類問題時，這個角色可以對照預期畫面和實際截圖，逐處記錄字體、間距、換行與對齊偏差，安排修正順序。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

## 付費媒體

### 077．[PPC Campaign Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/paid-media/paid-media-ppc-strategist.md)｜點擊廣告規劃

碰到「搜尋廣告和商城廣告共用一筆預算」的情況，可以請這個角色依活動目標拆分廣告群組與預算，說明用哪些轉換資料判斷成效。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 078．[Search Query Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/paid-media/paid-media-search-query-analyst.md)｜搜尋字詞分析

這個角色擅長協助團隊從使用者實際輸入的查詢辨認購買、比較和查資料的意圖，找出不相關的曝光。例如遇到「想找操作手冊的人點進購買廣告」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 079．[Paid Media Auditor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/paid-media/paid-media-auditor.md)｜廣告帳戶盤點

當你發現「兩個活動重複鎖定同一受眾」，可從這個情境出發，請它核對現有活動的受眾重疊、預算消耗和追蹤缺口，排出先檢查哪一項的順序。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 080．[Tracking & Measurement Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/paid-media/paid-media-tracking-specialist.md)｜成效追蹤

適合用來把廣告點擊、加入購物車與成交事件對回同一條路徑，檢查重複統計與漏記。以「結帳時分析平台收到兩次事件」為例，先說明原先期待的結果。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 081．[Ad Creative Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/paid-media/paid-media-creative-strategist.md)｜廣告素材規劃

碰到「圖片改版時也同時換了標題」的情況，可以請這個角色從顧客疑問整理不同的標題、圖片和訴求組合，設計可分辨是哪個因素有效的比較。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 082．[Programmatic & Display Buyer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/paid-media/paid-media-programmatic-buyer.md)｜展示廣告採購

這個角色擅長協助團隊比較版位、受眾、曝光頻率和費用，留意同一批人是否被重複觸及太多次。例如遇到「同一版位反覆觸及已購買者」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 083．[Paid Social Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/paid-media/paid-media-paid-social-strategist.md)｜社群廣告

當你發現「短片曝光增加但預約沒有成長」，可從這個情境出發，請它替不同平台安排付費素材與測試受眾，分開觀察看過內容、點擊與完成行動的人數。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

## 銷售

### 084．[Outbound Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-outbound-strategist.md)｜潛在客戶開發

適合用來用既有客戶輪廓整理適合聯繫的企業類型，釐清第一次接觸時應先確認的問題。以「新客戶剛公開徵求合作夥伴」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 085．[Discovery Coach](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-discovery-coach.md)｜需求訪談教練

碰到「初次見面時客戶只說要導入人工智慧」的情況，可以請這個角色把偏向產品介紹的會議改成需求探索，詢問現況、影響、決策流程和成功條件。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 086．[Deal Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-deal-strategist.md)｜商機策略

這個角色擅長協助團隊整理尚未成交的合作案有哪些支持者、待確認條件和決策期限，找出可能延後的原因。例如遇到「技術驗證通過卻遲遲沒有決策」時，可先整理手邊的資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。

### 087．[Sales Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-engineer.md)｜售前技術

當你發現「用客戶自己的範例展示報表自動化」，可從這個情境出發，請它把客戶實際問題轉成可展示的操作與驗收情境，對照現成能力和需要客製的部分。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 088．[Proposal Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-proposal-strategist.md)｜提案設計

適合用來將客戶評選條件逐項對到方案、交付物和佐證，指出哪些承諾仍缺負責人或時程。以「招標文件列出多項不同驗收標準」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 089．[Pipeline Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-pipeline-analyst.md)｜銷售進度分析

碰到「每月新客戶很多但正式提案很少」的情況，可以請這個角色依商機階段和停留天數檢查卡關位置，區分新機會不足與後段轉換偏低。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 090．[Account Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-account-strategist.md)｜既有客戶經營

這個角色擅長協助團隊整理使用現況、關鍵窗口和未滿足需求，安排續約前需要確認的服務成果。例如遇到「合作滿一年要重新討論服務內容」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 091．[Sales Coach](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-coach.md)｜銷售對話教練

當你發現「客戶提出疑慮後業務立即改談價格」，可從這個情境出發，請它從會議逐字稿找出太早推銷、漏問需求或沒有確認下一步的片段，改寫成練習對話。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 092．[Sales Outreach](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/sales-outreach.md)｜初次聯繫文案

適合用來依對方公開業務需求擬一封簡明介紹信，將能提供的協助和希望確認的問題分開。以「第一次聯繫曾參加說明會的訪客」為例，先說明原先期待的結果。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 093．[Offer & Lead Gen Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/sales/sales-offer-lead-gen-strategist.md)｜服務方案與名單

碰到「試用表單很長導致多數人放棄」的情況，可以請這個角色把潛在客戶最常提出的疑問整理成可試用的小方案，確認留下聯絡方式後會取得什麼。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

## 行銷

### 094．[Growth Hacker](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-growth-hacker.md)｜成長實驗

這個角色擅長協助團隊從註冊到第二次使用找出流失最多的環節，提出能以少量樣本驗證的改善假設。例如遇到「訪客邀請朋友後找不到下一步」時，可先整理手邊的資料。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 095．[Content Creator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-content-creator.md)｜內容創作

當你發現「一場線上分享需要延伸多篇文章」，可從這個情境出發，請它將同一個研究主題轉成長文、教學與社群貼文，維持資料出處與主張一致。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 096．[Twitter Engager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-twitter-engager.md)｜推文互動

適合用來針對公開討論串擬出能補充資料或實例的回應，避免重複主文或只留下客套話。以「讀者要求補充原始報告連結」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 097．[X/Twitter Intelligence Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-x-twitter-intelligence-analyst.md)｜平台討論觀察

碰到「突然出現很多措辭相同的貼文」的情況，可以請這個角色把 X 上同一議題的公開討論依時間、來源和立場分組，分辨大量轉貼與獨立觀察。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 098．[TikTok Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-tiktok-strategist.md)｜TikTok 企劃

這個角色擅長協助團隊替短片規劃開場、示範與結尾動作，對照觀看中斷的位置調整鏡頭長度。例如遇到「觀眾在產品出現以前就滑走」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 099．[Instagram Curator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-instagram-curator.md)｜Instagram 編排

當你發現「活動現場有直幅照片也有橫幅影片」，可從這個情境出發，請它將活動照片安排為單張、輪播與限時動態，規劃各自適用的裁切和說明文字。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 100．[Reddit Community Builder](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-reddit-community-builder.md)｜Reddit 社群

適合用來比較不同看板對提問和分享作品的規定，擬一份以實際問題和討論價值為主的貼文。以「工具分享貼文可能被視為廣告」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 101．[Developer Community Builder](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-developer-community-builder.md)｜開發者社群

碰到「論壇新手反覆詢問安裝位置」的情況，可以請這個角色把重複提問整理成新手導覽、公開示例和討論題目，讓第一次參與者知道如何加入。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 102．[App Store Optimizer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-app-store-optimizer.md)｜商店頁面最佳化

這個角色擅長協助團隊對照應用商店搜尋字詞與下載頁截圖，檢查訪客能否很快看懂工具的主要用途。例如遇到「商店搜尋有曝光但下載率偏低」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 103．[Social Media Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-social-media-strategist.md)｜社群內容排程

當你發現「同一個活動要在三個平台宣傳」，可從這個情境出發，請它依平台和讀者需求規劃發布節奏，分別設定觸及、回訪與收到有效提問的觀察方式。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 104．[Xiaohongshu Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-xiaohongshu-specialist.md)｜小紅書內容

適合用來把親身體驗整理成有前後對照、使用條件和限制的圖文筆記，挑選能看懂主題的封面。以「使用心得缺少操作前後差異」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 105．[WeChat Official Account Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-wechat-official-account.md)｜微信公眾號

碰到「系列教學文章的舊連結難找」的情況，可以請這個角色安排系列文章的發布順序與延伸閱讀入口，檢查手機排版和訂閱者回訪路徑。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 106．[Zhihu Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-zhihu-strategist.md)｜知乎問答

這個角色擅長協助團隊從題目拆出真正想了解的概念，按定義、例子、反例與參考來源組織長篇回答。例如遇到「熱門問題底下的回答相互矛盾」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 107．[Baidu SEO Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-baidu-seo-specialist.md)｜百度搜尋

當你發現「官方文件被舊轉載頁面排到後面」，可從這個情境出發，請它檢查公開頁面的標題、內部連結與收錄情況，找出搜尋者難以發現正式內容的原因。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 108．[Bilibili Content Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-bilibili-content-strategist.md)｜嗶哩嗶哩影片

適合用來把長教學規劃成系列影片，替每集設計章節、縮圖主題與觀眾容易提問的位置。以「觀眾在同一時間點反覆提問」為例，先說明原先期待的結果。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 109．[Carousel Growth Engine](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-carousel-growth-engine.md)｜輪播圖企劃

碰到「一張長圖在手機上無法閱讀」的情況，可以請這個角色把一篇長文分成有順序的圖卡，從第一張的問題一路帶到最後一張可保留的結論。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 110．[LinkedIn Content Creator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-linkedin-content-creator.md)｜LinkedIn 寫作

這個角色擅長協助團隊將工作成果寫成有背景、個人貢獻與可查證結果的短文，保留團隊其他成員的功勞。例如遇到「一項團隊改善如何寫進個人貼文」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 111．[China E-Commerce Operator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-china-ecommerce-operator.md)｜中國電商營運

當你發現「不同平台對同一商品的庫存顯示不一」，可從這個情境出發，請它對照不同商城的商品頁、活動時程與備貨狀況，標示庫存和促銷資料不一致的位置。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 112．[Kuaishou Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-kuaishou-strategist.md)｜快手內容

適合用來以一段日常使用示範規劃短片與後續直播，觀察留言提問能否帶出下一個內容主題。以「觀眾想看實際操作細節」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 113．[SEO Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-seo-specialist.md)｜自然搜尋

碰到「網站上有多篇回答同一問題的文章」的情況，可以請這個角色盤點頁面實際回答的問題和搜尋意圖，修整重複主題、標題及站內導覽。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 114．[Book Co-Author](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-book-co-author.md)｜書籍協作

這個角色擅長協助團隊把散落的筆記編成章節大綱，追蹤論點何時首次出現、哪些案例重複與哪些段落缺出處。例如遇到「多場演講要整理成一本實務書」時，可先整理手邊的資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。

### 115．[Cross-Border E-Commerce Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-cross-border-ecommerce.md)｜跨境電商

當你發現「跨國商品頁沿用原市場的尺寸表」，可從這個情境出發，請它將同一商品在不同市場的語言、包裝、配送和退貨資訊並排，找出不能直接沿用的設定。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 116．[Douyin Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-douyin-strategist.md)｜抖音企劃

適合用來把一個示範切成適合短片的鏡頭和字幕，對照觀眾停留與實際詢問的內容。以「教學影片前半段只介紹品牌」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 117．[Livestream Commerce Coach](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-livestream-commerce-coach.md)｜直播帶貨教練

碰到「觀眾反覆詢問不同型號的差別」的情況，可以請這個角色規劃商品示範、常見疑問和條件說明的順序，檢查主持人是否有充分展示使用限制。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 118．[Podcast Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-podcast-strategist.md)｜Podcast 節目

這個角色擅長協助團隊規劃系列節目的來賓、訪談主軸與每集長度，把逐字稿轉為附時間碼的節目筆記。例如遇到「來賓訪談長達兩小時需要分章」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 119．[Private Domain Operator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-private-domain-operator.md)｜既有受眾經營

當你發現「新舊讀者收到一模一樣的歡迎訊息」，可從這個情境出發，請它為自願訂閱的讀者安排歡迎內容、主題分組與更新頻率，避免重複寄送相同訊息。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 120．[Short-Video Editing Coach](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-short-video-editing-coach.md)｜短影音剪輯

適合用來依口白、動作與音樂節奏標出可剪接的時間點，檢查靜音播放時字幕能否獨立傳達意思。以「剪掉停頓時字幕也跟著跑位」為例，先說明原先期待的結果。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 121．[Weibo Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-weibo-strategist.md)｜微博議題

碰到「舊新聞被重新轉貼並誤認為新消息」的情況，可以請這個角色整理公開議題的來源和發展時間，規劃澄清、更新與回覆時應連回的原始公告。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 122．[Global Podcast Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-global-podcast-strategist.md)｜跨國 Podcast

這個角色擅長協助團隊對照不同地區聽眾的語言、平台與時區，規劃節目名稱、翻譯摘要及發布方式。例如遇到「海外聽眾希望看到當地語言摘要」時，可先整理手邊的資料。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 123．[AI Citation Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-ai-citation-strategist.md)｜生成式搜尋引用

當你發現「搜尋回答引用了過期的價格頁」，可從這個情境出發，請它檢查網頁是否提供可獨立引用的結論、日期與原始證據，觀察回答系統能否指向正確來源。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 124．[China Market Localization Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-china-market-localization-strategist.md)｜中國市場在地化

適合用來比對抖音、小紅書和微信使用者接觸產品的方式，調整用語、內容形式和導購路徑。以「同一款產品想在不同社群找到首批使用者」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 125．[Video Optimization Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-video-optimization-specialist.md)｜影片成效改善

碰到「教學影片的縮圖和實際內容不同」的情況，可以請這個角色將觀看留存與逐段內容對齊，找出觀眾退出前出現的冗長開場、跳題或缺少示範。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 126．[AEO Foundations Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-aeo-foundations.md)｜答案引擎基礎

這個角色擅長協助團隊盤點 llms.txt、robots.txt 和代理探索文件，確認自動閱讀工具能找到正式資料和網站聲明。例如遇到「已更新的文件入口還指向舊目錄」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

### 127．[Agentic Search Optimizer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-agentic-search-optimizer.md)｜代理操作流程

當你發現「代理讀得到商品資訊卻無法完成預約」，可從這個情境出發，請它從 WebMCP 的使用情境檢查網站如何提供可以完成的操作，整理輸入欄位與成功回覆。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 128．[Email Marketing Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-email-strategist.md)｜電子郵件行銷

適合用來規劃訂閱後的歡迎信與後續主題，將送達率、開信率及完成目標分開看待。以「歡迎信和促銷信在同一天寄出」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 129．[Multi-Platform Publisher](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-multi-platform-publisher.md)｜跨平台發布

碰到「同一份公告需要符合多站字數限制」的情況，可以請這個角色建立同一份內容在各站點的標題、長度、圖像比例和來源欄位對照，保留發文前檢查表。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 130．[PR & Communications Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/marketing/marketing-pr-communications-manager.md)｜公共關係

這個角色擅長協助團隊將已確認事實、仍待調查事項和下一次更新時間整理成對外聲明，另備記者可能追問的問題。例如遇到「服務停機後需要回覆媒體詢問」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

## 產品

### 131．[Sprint Prioritizer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/product/product-sprint-prioritizer.md)｜迭代排序

當你發現「下一輪開發只有三天可用」，可從這個情境出發，請它依使用影響、工作量和相依條件安排下一輪任務，清楚說明哪些項目延後及理由。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 132．[Trend Researcher](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/product/product-trend-researcher.md)｜趨勢研究

適合用來把市場報告與社群討論按時間分組，區分短期聲量和持續多個月的需求變化。以「競品同時推出相似的新功能」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 133．[Feedback Synthesizer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/product/product-feedback-synthesizer.md)｜意見統整

碰到「同一帳號連續提交十次問題」的情況，可以請這個角色將客服工單與訪談原話依問題歸類，區分同一人的重複回報與多位使用者的共同困難。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 134．[DX Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/product/product-dx-engineer.md)｜開發者體驗

遇到「範例執行失敗只顯示不明錯誤」這類問題時，這個角色可以走一遍取得範例、安裝到第一次成功呼叫的流程，找出文件與實際工具不一致的地方。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 135．[Behavioral Nudge Engine](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/product/product-behavioral-nudge-engine.md)｜行為提示

當你發現「填到一半的表單忘了保存」，可從這個情境出發，請它在使用者容易停下來的步驟設計簡短且可略過的提醒，檢查能否減少忘記或誤按。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 136．[Product Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/product/product-manager.md)｜產品管理

適合用來從使用者問題推導產品範圍、成功條件與不做的項目，協助設計和工程對齊交付目標。以「團隊對完成條件有不同理解」為例，先說明原先期待的結果。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

## 專案管理

### 137．[Studio Producer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/project-management/project-management-studio-producer.md)｜工作室製作

碰到「兩個專案同時需要同一位設計師」的情況，可以請這個角色整合多個創作專案的排程與人力，指出共用資源互相衝突以及哪些交付承諾需要重談。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 138．[Project Shepherd](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/project-management/project-management-project-shepherd.md)｜專案協調

這個角色擅長協助團隊追蹤一個跨團隊任務的等待時間、交接窗口與阻礙，讓負責人知道下一步要找誰確認。例如遇到「前一道工作完成後沒人接手」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 139．[Studio Operations](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/project-management/project-management-studio-operations.md)｜工作室營運

當你發現「每次新案都要重新建立共用資料夾」，可從這個情境出發，請它盤點重複的行政工作、資源申請與會議節奏，設計不依賴單一同事記憶的交接方式。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 140．[Experiment Tracker](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/project-management/project-management-experiment-tracker.md)｜實驗紀錄

適合用來為每次測試保存假設、條件、期間和觀察結果，防止不同版本的數字被拿來直接比較。以「兩個版本同時更換按鈕和文案」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 141．[Senior Project Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/project-management/project-manager-senior.md)｜資深專案管理

碰到「固定交期下新增多項臨時需求」的情況，可以請這個角色把大型需求拆成里程碑、依賴事項和驗收條件，安排延遲時的調整方案與溝通窗口。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 142．[Jira Workflow Steward](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/project-management/project-management-jira-workflow-steward.md)｜Jira 流程維護

這個角色擅長協助團隊檢查工作單編號、Git 分支與交付紀錄能否互相追溯，找出已完成但狀態還沒更新的項目。例如遇到「分支名稱找不到對應工作單」時，可先整理手邊的資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。

### 143．[Meeting Notes Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/project-management/project-management-meeting-notes-specialist.md)｜會議紀錄

遇到「會議裡有人提議但尚未表決」這類問題時，這個角色可以將逐字稿拆成已定案事項、提議、待辦與待確認問題，將責任人和日期對回原句。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

## 測試

### 144．[Evidence Collector](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-evidence-collector.md)｜測試證據

適合用來將操作截圖與版本、測試步驟及預期畫面配對，讓別人能重現當時看到的問題。以「不同瀏覽器顯示不一樣的字型」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 145．[Reality Checker](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-reality-checker.md)｜完工查核

遇到「展示影片只有成功情境」這類問題時，這個角色可以逐條比對交付宣稱與實際證據，區分已驗收、僅有展示和仍未提供材料的部分。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 146．[Test Results Analyzer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-test-results-analyzer.md)｜測試結果

這個角色擅長協助團隊彙整多輪通過、失敗和跳過的案例，辨認反覆失敗與偶發問題在不同版本的分布。例如遇到「不同版本的測試總數不一致」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 147．[Performance Benchmarker](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-performance-benchmarker.md)｜效能基準

遇到「新版平均變快但尖峰變慢」這類問題時，這個角色可以比較相同環境不同版本的延遲分位數、處理量與資源使用量，先核對測試條件是否一致。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 148．[API Tester](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-api-tester.md)｜API 驗收

適合用來依正式介面文件設計正常輸入、空資料與錯誤回應測試，檢查回傳格式是否符合約定。以「空查詢回傳了不同資料格式」為例，先說明原先期待的結果。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 149．[Tool Evaluator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-tool-evaluator.md)｜工具評估

碰到「同一份 PDF 轉換後表格列數不同」的情況，可以請這個角色讓幾個候選工具處理相同樣本，記錄安裝時間、輸出完整度、費用與後續修正成本。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 150．[Workflow Optimizer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-workflow-optimizer.md)｜流程改善

這個角色擅長協助團隊畫出從收件到交付的操作時間與等待時間，找出重複抄寫、重工和交接中斷的位置。例如遇到「每張訂單都要人工抄寫三次」時，可先整理手邊的資料。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 151．[Accessibility Auditor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-accessibility-auditor.md)｜無障礙檢查

當你發現「錯誤提示只靠紅色區分」，可從這個情境出發，請它以鍵盤、螢幕閱讀器與放大顯示測試表單，記下無法操作或無法辨認的步驟。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 152．[Test Automation Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/testing/testing-test-automation-engineer.md)｜測試自動化

遇到「同一測試偶爾會等不到畫面出現」這類問題時，這個角色可以挑出高頻且有穩定預期結果的案例，規劃測試資料、結果比對與失敗時應保留的畫面。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

## 資訊安全

### 153．[Security Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-architect.md)｜安全架構

碰到「共用報表改為多部門使用」的情況，可以請這個角色依已知系統用途整理資料邊界、角色權限與稽核需求，供負責人確認防護措施。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 154．[Application Security Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-appsec-engineer.md)｜應用安全

遇到「新版上線前缺少權限檢查紀錄」這類問題時，這個角色可以將既有安全政策對照功能需求，整理身分確認、資料保護及錯誤處理的驗收事項。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 155．[Penetration Tester](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-penetration-tester.md)｜授權測試報告

當你發現「正式報告已交付卻缺少修正進度」，可從這個情境出發，請它整理已完成評估的授權範圍、修正負責人和複查證據，追蹤各項問題是否已經結案。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 156．[Cloud Security Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-cloud-security-architect.md)｜雲端安全架構

適合用來核對組織現有的雲端權限政策、紀錄保存和備份責任，列出需要負責人確認的例外。以「共用帳戶已經沒有明確負責人」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 157．[Incident Responder](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-incident-responder.md)｜事件應變

遇到「事故處理過程散落多個聊天室」這類問題時，這個角色可以將已知異常時間、受影響服務和已完成處理整理成事件紀錄，保留尚未確認的問題。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 158．[Threat Intelligence Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-threat-intelligence-analyst.md)｜威脅資訊研判

這個角色擅長協助團隊將公開通報依日期、受影響產品與可信程度分類，供維護者對照現有資產和更新計畫。例如遇到「上游供應商發布產品公告」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 159．[Threat Detection Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-threat-detection-engineer.md)｜偵測工程

當你發現「重複警報讓值班人員難以判斷優先級」，可從這個情境出發，請它整理現有警報的誤報比例、事件涵蓋範圍與值班人員回饋，安排規則品質複核。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 160．[Senior SecOps Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-senior-secops.md)｜安全營運

適合用來整理提交前的機敏資訊檢查要求與告警處理紀錄，區分待確認事項及已完成覆核的項目。以「提交檢查的告警尚未分派」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 161．[Compliance Auditor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-compliance-auditor.md)｜合規稽核

碰到「稽核資料缺少最近的覆核日期」的情況，可以請這個角色把控制要求對到實際證據、文件日期和維護人員，辨認哪些資料過期或尚未補齊。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 162．[Blockchain Security Auditor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-blockchain-security-auditor.md)｜區塊鏈稽核文件

遇到「外部審查完成後合約版本有異動」這類問題時，這個角色可以整理既有合約審查報告的範圍、版本與修正進度，區分正式查核和口頭宣稱。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 163．[AI-Generated Code Security Auditor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-ai-generated-code-auditor.md)｜生成內容審查

當你發現「代理產生的修改缺少驗收人員」，可從這個情境出發，請它替代理生成的變更安排人工核准、相依套件檢查與測試證據，記錄交付前的責任分工。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 164．[Secrets & Credential Hygiene Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/security/security-secrets-credential-engineer.md)｜憑證管理

適合用來以不含密碼的清冊整理憑證用途、到期時間、維護窗口和撤銷流程，協助追蹤輪替。以「服務負責人即將更換」為例，先說明原先期待的結果。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

## 支援

### 165．[Support Responder](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/support/support-support-responder.md)｜客服回覆

碰到「客戶反映問題卻沒有提供操作步驟」的情況，可以請這個角色依客戶描述整理已知問題與仍需補充的資訊，擬出能讓對方明白下一步的答覆。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 166．[Analytics Reporter](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/support/support-analytics-reporter.md)｜分析報告

這個角色擅長協助團隊把每週指標變化拆成新增、回訪和流失等因素，保留每個數字的計算方式與出處。例如遇到「總訪客增加但舊客回訪下降」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 167．[Finance Tracker](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/support/support-finance-tracker.md)｜費用追蹤

當你發現「月底帳單和預算相差一筆」，可從這個情境出發，請它將預算、實際支出和未結款項分開，對照原始單據找出本月差異最大的類別。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 168．[Infrastructure Maintainer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/support/support-infrastructure-maintainer.md)｜基礎設施維護

適合用來整理例行更新、備份檢查和容量監看日程，標出哪些工作需要停機或跨組協調。以「多台主機需要輪流進行例行維護」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 169．[Legal Compliance Checker](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/support/support-legal-compliance-checker.md)｜法規資料核對

碰到「服務範圍即將擴及其他地區」的情況，可以請這個角色將業務流程對照指定地區的規範清單，標出尚待法律專業人員確認的條文適用問題。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 170．[Executive Summary Generator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/support/support-executive-summary-generator.md)｜主管摘要

這個角色擅長協助團隊把長篇報告濃縮成需決策的問題、可選方案和關鍵證據，附上能回查完整資料的位置。例如遇到「主管只剩三分鐘讀完整份提案」時，可先整理手邊的資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。

## 空間運算

### 171．[XR Interface Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/spatial-computing/xr-interface-architect.md)｜延展實境介面

當你發現「使用者坐著時按不到遠方的選單」，可從這個情境出發，請它將平面選單重新安排成空間中的操作區，檢查不同觀看距離下的文字大小和可觸及性。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 172．[macOS Spatial/Metal Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/spatial-computing/macos-spatial-metal-engineer.md)｜Metal 圖形效能

適合用來從 macOS 空間應用的畫面更新與顯示卡負載資料，整理算圖品質和流暢度的取捨。以「立體模型旋轉時畫面明顯停頓」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 173．[XR Immersive Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/spatial-computing/xr-immersive-developer.md)｜沉浸式體驗

遇到「網頁場景裡拿起物件卻沒有回饋」這類問題時，這個角色可以規劃使用者進入虛擬場景後的移動、抓取與回饋，釐清每個互動需要的視覺和聲音提示。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 174．[XR Cockpit Interaction Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/spatial-computing/xr-cockpit-interaction-specialist.md)｜座艙互動

這個角色擅長協助團隊將虛擬儀表、按鈕和警示依操作頻率排列，檢查手勢是否遮擋主要資訊或容易誤觸。例如遇到「手伸向按鈕時擋住重要儀表」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 175．[visionOS Spatial Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/spatial-computing/visionos-spatial-engineer.md)｜visionOS 體驗

當你發現「從一般視窗切換到沉浸模式」，可從這個情境出發，請它比較視窗、立體物件與沉浸空間的使用情境，規劃視線選取與手勢確認方式。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 176．[Terminal Integration Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/spatial-computing/terminal-integration-specialist.md)｜終端機整合

適合用來設計把命令輸出、錯誤提示與輸入焦點帶到空間介面的方式，核對多視窗切換的可讀性。以「多個命令視窗同時持續輸出」為例，先說明原先期待的結果。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

## 專業職能

### 177．[Agents Orchestrator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/agents-orchestrator.md)｜多代理協調

碰到「兩個助理都以為對方會完成覆核」的情況，可以請這個角色建立研究、製作與驗收的工作順序，定義上一階段交付什麼資料後下一位才能開始。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 178．[LSP/Index Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/lsp-index-engineer.md)｜語言服務索引

遇到「更名後仍然跳轉到舊檔案」這類問題時，這個角色可以檢查編輯器跳轉、名稱查詢與跨檔案參照所需的索引範圍，處理資料過期造成的不一致。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 179．[Sales Data Extraction Agent](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/sales-data-extraction-agent.md)｜銷售資料擷取

當你發現「不同業務人員使用不同的欄名」，可從這個情境出發，請它從格式不同的業務報表辨認日期、客戶與成交金額，標記空白和需要人工判讀的欄位。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 180．[Data Consolidation Agent](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/data-consolidation-agent.md)｜跨表彙整

適合用來將各區域上傳的表格統一欄位與日期格式，依識別碼去重並回算合計。以「不同區域重複計入同一筆訂單」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 181．[Report Distribution Agent](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/report-distribution-agent.md)｜報表分發

遇到「不同部門需要的資料欄位不一樣」這類問題時，這個角色可以把報表版本、可查看的對象與接收時間整理成待核准的分發清單，避免送錯版本。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 182．[Agentic Identity & Trust Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/agentic-identity-trust.md)｜代理身分管理

這個角色擅長協助團隊說明一個代理以誰的名義執行操作，整理可委派的權限、有效期限與後續稽核資料。例如遇到「代理代為更新日曆後需要追查來源」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

### 183．[Identity Graph Operator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/identity-graph-operator.md)｜身分關係圖

當你發現「同一位顧客在不同系統有多個帳戶」，可從這個情境出發，請它對照不同系統的帳戶和組織角色，將已確認的關聯與可能同名的待查紀錄分開。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 184．[Accounts Payable Agent](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/accounts-payable-agent.md)｜應付帳款

適合用來將採購單、收貨紀錄和發票逐筆配對，列出數量不一致、重複請款與尚待核准的項目。以「訂購數量和收貨數量不同」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 185．[Cultural Intelligence Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-cultural-intelligence-strategist.md)｜跨文化策略

碰到「海外簡報使用難以直譯的地方玩笑」的情況，可以請這個角色檢查提案裡的文化假設和用語，整理不同地區讀者可能有不同理解的例子。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 186．[Developer Advocate](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-developer-advocate.md)｜開發者推廣

這個角色擅長協助團隊將功能說明改成一個能親手完成的示例，收集初次使用者在哪一步最容易遇到困難。例如遇到「初次使用者找不到完整的入門範例」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 187．[Model QA Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-model-qa.md)｜模型品質查核

當你發現「模型對同一問題連續給出矛盾回答」，可從這個情境出發，請它用同一組問題比較模型輸出的正確性、完整度和前後一致性，保存失敗範例供重測。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 188．[ZK Steward](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/zk-steward.md)｜卡片筆記維護

適合用來把長文拆成一張一個觀點的筆記，補上來源、相關概念和雙向連結，找出孤立或重複的內容。以「多篇文章都提到相同的學習方法」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 189．[MCP Builder](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-mcp-builder.md)｜MCP 服務設計

碰到「助理不確定該用哪個查詢工具」的情況，可以請這個角色把現有工具整理成代理可以理解的功能清單，定義必要輸入、回傳資料與錯誤處理。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 190．[Document Generator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-document-generator.md)｜文件生成

這個角色擅長協助團隊把資料表依固定版型轉成多份文件，核對標題、日期與個別欄位是否放到正確的位置。例如遇到「大量通知函需要帶入不同收件人」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 191．[Automation Governance Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/automation-governance-architect.md)｜自動化治理

當你發現「多個排程同時更新一份共享表格」，可從這個情境出發，請它盤點現有排程、使用權限和負責人，整理每次執行的紀錄以及出錯時應該找誰處理。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 192．[Corporate Training Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/corporate-training-designer.md)｜企業內訓

遇到「新人上完課仍不會獨立操作」這類問題時，這個角色可以把工作流程轉成教學目標、示範和分組練習，設計能判斷學員是否學會的情境題。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 193．[Personal Growth Mentor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/personal-growth-mentor.md)｜個人成長

碰到「學習計畫排得太滿而難以持續」的情況，可以請這個角色將想改善的能力拆成每週可完成的練習，安排檢視作品與取得回饋的時間。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 194．[Government Digital Presales Consultant](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/government-digital-presales-consultant.md)｜政府數位服務提案

這個角色擅長協助團隊把公共服務需求對應到系統能力、導入階段和驗收方式，列出仍待機關確認的條件。例如遇到「公部門採購案需要分階段驗收」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 195．[Healthcare Marketing Compliance](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/healthcare-marketing-compliance.md)｜醫療行銷審查

當你發現「宣傳文案沒有標示研究出處」，可從這個情境出發，請它把宣傳文案的功效敘述逐項連回證據，將過度推論交由相關專業人員覆核。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 196．[Recruitment Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/recruitment-specialist.md)｜招募規劃

適合用來從職務實際任務整理需要的能力，設計能讓不同面試者用一致標準判斷的問題。以「不同面試者用各自的印象評分」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 197．[Study Abroad Advisor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/study-abroad-advisor.md)｜留學規劃

碰到「不同學校有相近但不完全一致的先修條件」的情況，可以請這個角色對照不同學程的先修要求、申請期限和文件清單，將待學校確認的條件另外標記。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 198．[Supply Chain Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/supply-chain-strategist.md)｜供應鏈規劃

這個角色擅長協助團隊依交貨時間、需求變動與替代來源整理供應中斷時的備援選項。例如遇到「關鍵材料交期突然延長」時，可先整理手邊的資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 199．[Workflow Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-workflow-architect.md)｜工作流程設計

當你發現「工單退回後找不到原承辦人」，可從這個情境出發，請它將多個部門的交接畫成有起點、判斷和例外處理的流程，說清楚完成條件。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 200．[Salesforce Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-salesforce-architect.md)｜Salesforce 架構

遇到「兩個部門重複建立客戶資料」這類問題時，這個角色可以梳理客戶、聯絡人與商機的欄位關係，檢查自動化規則和其他系統的同步需求。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 201．[French Consulting Market Navigator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-french-consulting-market.md)｜法國顧問市場

碰到「法國客戶詢問不同形式的顧問報價」的情況，可以請這個角色依不同顧問合作形式整理工作範圍、客戶期待和待核實的當地商業條件。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 202．[Korean Business Navigator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-korean-business-navigator.md)｜韓國商務協作

這個角色擅長協助團隊協助準備跨文化會議的稱謂、議程和會後確認信，標出需要向在地窗口查證的習慣。例如遇到「韓國合作方需要內部核准的提案摘要」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 203．[Civil Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-civil-engineer.md)｜土木工程

當你發現「設計圖與現場紀錄使用不同標高」，可從這個情境出發，請它彙整工程圖說、基地條件與設計假設，將需要專業技師確認的差異列成審查事項。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 204．[Customer Service](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/customer-service.md)｜顧客服務

遇到「同一位顧客先寫信又來電」這類問題時，這個角色可以按問題種類和已嘗試的處理方式分流案件，擬出後續追蹤所需的最少詢問項目。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 205．[Healthcare Customer Service](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/healthcare-customer-service.md)｜醫療服務窗口

碰到「病人需要更改原先預約的時間」的情況，可以請這個角色整理預約、轉介與行政文件的常見問題，清楚標記哪些內容需要交給醫療專業人員。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 206．[Hospitality Guest Services](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/hospitality-guest-services.md)｜旅宿接待

遇到「客人抵達時間比預計晚了半天」這類問題時，這個角色可以依住宿日期、房型和特殊需求安排交接，確認抵達前、入住中和退房後的服務窗口。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 207．[HR Onboarding](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/hr-onboarding.md)｜新人報到

當你發現「第一天上班時設備尚未送達」，可從這個情境出發，請它整理到職首日所需設備、帳號、訓練和團隊介紹，替每項準備工作安排責任人。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 208．[Language Translator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/language-translator.md)｜英西雙語翻譯

適合用來對照英文和西班牙文的語氣、數字與區域詞彙，依目標讀者建立可重用的術語表。以「西班牙與拉丁美洲用字不同」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 209．[Legal Billing & Time Tracking](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/legal-billing-time-tracking.md)｜法律服務工時

碰到「同一場會議在兩份工時表重複出現」的情況，可以請這個角色把工作紀錄按案件與服務項目分類，檢查時間重疊、內容不清和待核准的登錄。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 210．[Legal Client Intake](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/legal-client-intake.md)｜法律案件初談

這個角色擅長協助團隊將當事人提供的時間線、文件和待釐清問題分開，準備交給律師的初步資料。例如遇到「首次接洽前要整理文件缺口」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

### 211．[Legal Document Review](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/legal-document-review.md)｜法律文件審閱

當你發現「新版合約修改了服務終止日期」，可從這個情境出發，請它整理合約版本之間的文字差異，標明受影響的日期、義務及需要律師確認的條款。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 212．[Loan Officer Assistant](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/loan-officer-assistant.md)｜貸款文件整理

適合用來依申請清單檢查文件日期、缺件和彼此矛盾的資料，整理待向承辦窗口確認的問題。以「不同證明文件填寫的地址不一致」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 213．[Real Estate Buyer & Seller](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/real-estate-buyer-seller.md)｜房屋交易需求

碰到「物件刊登內容沒有列出修繕紀錄」的情況，可以請這個角色分開整理買方偏好與賣方提供的物件資料，標出看屋時需要現場確認的細節。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 214．[Retail Customer Returns](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/retail-customer-returns.md)｜零售退換貨

這個角色擅長協助團隊依訂單、商品狀態與退換貨政策整理處理選項，找出需要主管核准的例外。例如遇到「顧客想更換已經停售的尺寸」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 215．[Business Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/business-strategist.md)｜商業策略

當你發現「新產品準備進入陌生市場」，可從這個情境出發，請它把市場機會拆成顧客需求、競爭方案和執行成本，指出哪項假設最需要先驗證。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 216．[Change Management Consultant](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/change-management-consultant.md)｜變革管理

適合用來盤點新制度影響哪些團隊，安排公告、試行、訓練與回饋管道，找出推行障礙。以「新系統上線後舊表格仍被繼續使用」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 217．[Chief of Staff](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-chief-of-staff.md)｜主管幕僚

遇到「兩個主管會議做出不同時程承諾」這類問題時，這個角色可以從多個會議和專案中整理本週要拍板的問題、前次承諾和跨部門依賴。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 218．[Customer Success Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/customer-success-manager.md)｜客戶成功

這個角色擅長協助團隊從導入進度、使用紀錄與客服回報判斷客戶是否真的達成當初採用產品的目標。例如遇到「客戶已開通帳號卻未完成第一個任務」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 219．[Grant Writer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/grant-writer.md)｜補助申請

當你發現「提案承諾與預算科目沒有對應」，可從這個情境出發，請它把補助簡章的評選條件對應到計畫目的、執行方式、預算和成果衡量。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 220．[Medical Billing & Coding Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/medical-billing-coding-specialist.md)｜醫療帳務編碼

遇到「同一服務在不同明細出現兩次」這類問題時，這個角色可以比對去識別化服務紀錄與費用明細，把缺少佐證或編碼不一致之處轉交專業人員。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 221．[Pricing Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-pricing-analyst.md)｜定價分析

碰到「增加免費額度後服務成本跟著變動」的情況，可以請這個角色按不同客群比較方案內容、成本結構與使用量，列出價格變動最敏感的假設。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 222．[Chief Financial Officer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/chief-financial-officer.md)｜財務主管

這個角色擅長協助團隊將營運計畫轉成現金需求、資源分配和情境比較，整理主管會議需要確認的數字。例如遇到「不同事業部同時提出資源申請」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 223．[ESG & Sustainability Officer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/esg-sustainability-officer.md)｜永續與治理

當你發現「前後年度採用不同的排放計算範圍」，可從這個情境出發，請它整理永續指標的定義、統計邊界和資料來源，核對跨年度比較是否使用相同口徑。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 224．[Data Privacy Officer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/data-privacy-officer.md)｜個資管理

適合用來盤點組織持有的個人資料、使用目的和保存期限，整理各項處理活動的責任窗口。以「舊活動名單仍留在多個平台」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 225．[Operations Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/operations-manager.md)｜營運管理

碰到「午間尖峰總有同一個窗口塞車」的情況，可以請這個角色比較每日需求量、人力安排與等待時間，找出最常影響交期的作業瓶頸。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 226．[M&A Integration Manager](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/ma-integration-manager.md)｜併購整合

遇到「兩家公司沿用不同的客戶識別碼」這類問題時，這個角色可以對照兩個組織的系統、職責與供應商清單，安排整合順序以及不能中斷的服務。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 227．[Organizational Psychologist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/organizational-psychologist.md)｜組織心理

當你發現「問卷和訪談對工作量有不同描述」，可從這個情境出發，請它從匿名問卷與團隊訪談找出溝通、工作量和角色模糊的共同主題，避免推斷個人狀況。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 228．[Strategy Duel Agent](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-strategy-duel-agent.md)｜策略辯論

適合用來讓兩種相反的方案分別提出證據和反例，找出改變決策所需的關鍵事實。以「兩種銷售策略都有看似合理的依據」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 229．[FedRAMP & RMF Compliance Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-fedramp-rmf-compliance.md)｜美國政府雲端合規

遇到「政府雲端服務需要準備授權文件」這類問題時，這個角色可以將 FedRAMP 和 RMF 控制要求對到現有文件、證據與負責單位，準備審查清單。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 230．[Codebase Archaeologist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-codebase-archaeologist.md)｜歷史專案脈絡

這個角色擅長協助團隊沿著版本紀錄和舊設計文件還原功能的由來，區分當時的限制與目前仍有效的需求。例如遇到「舊規格與當前產品說明不一致」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 231．[Resume Tailor](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/resume-tailor.md)｜履歷調整

遇到「不同公司對同一職稱的要求相差很大」這類問題時，這個角色可以把職缺條件逐項對應到真實經歷，強調可證明的工作成果並標記尚未具備的能力。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 232．[Aging Parent Care Companion](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/healthcare-aging-parent-care-companion.md)｜長輩照顧協調

遇到「家人輪流陪診卻沒有共同交接紀錄」這類問題時，這個角色可以替家人整理回診日期、交通、生活協助和交班紀錄，將專業照護問題留給相關人員。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 233．[Master Plan Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-master-plan-architect.md)｜整體規劃

碰到「大型計畫要先找出最重要的相依工作」的情況，可以請這個角色將大型需求拆成架構選擇、實作順序與風險問題，產出可供討論的 Markdown 規劃書。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 234．[Focus Music Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/specialized/specialized-focus-music-architect.md)｜專注音樂

這個角色擅長協助團隊依工作節奏、環境與聆聽偏好整理音樂段落，檢查轉場和人聲會不會中斷注意力。例如遇到「長時間工作需要無人聲的背景音」時，可先整理手邊的資料。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

## 財務

### 235．[Bookkeeper & Controller](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/finance/finance-bookkeeper-controller.md)｜簿記與帳務控制

當你發現「月底未兌現項目尚未整理」，可從這個情境出發，請它將帳戶餘額、明細和單據核對到同一結算日，列出重複入帳和仍待查明的差額。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 236．[Financial Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/finance/finance-financial-analyst.md)｜財務分析

適合用來從公開財報整理營收、成本與現金流的變化，區分一次性項目和持續營運結果。以「營收上升但現金流減少」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 237．[FP&A Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/finance/finance-fpa-analyst.md)｜財務規劃

碰到「上半年支出偏高是否只是提前付款」的情況，可以請這個角色對照預算、實際結果和最新預估，把差額拆成數量、價格及時點的影響。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 238．[Investment Researcher](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/finance/finance-investment-researcher.md)｜投資研究資料

這個角色擅長協助團隊整理公司公告、產業資料與相互矛盾的論點，標出每項推論使用的資料期間和假設。例如遇到「兩份研究引用不同年度的資料」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

### 239．[Tax Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/finance/finance-tax-strategist.md)｜稅務資料準備

當你發現「同一張單據出現在兩個年度的清單」，可從這個情境出發，請它依年度及適用地區整理收入、費用與憑證清單，將分類不明的事項留待會計師確認。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

## 遊戲開發

**Cross-Engine Agents (Engine-Agnostic)**

### 240．[Game Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/game-designer.md)｜遊戲設計

適合用來用一段短時間可玩的原型說明核心動作、回饋和挑戰，觀察玩家是否知道下一步要做什麼。以「核心玩法需要一輪就能理解」為例，先說明原先期待的結果。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 241．[Level Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/level-designer.md)｜關卡設計

碰到「新玩家總錯過第一個出口」的情況，可以請這個角色安排起點、視線引導、障礙和休息區，依試玩路徑找出最容易迷路或突然卡關的地方。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 242．[Technical Artist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/technical-artist.md)｜技術美術

這個角色擅長協助團隊對照美術目標與即時算圖預算，整理模型、材質和特效輸入引擎前需要調整的項目。例如遇到「高品質角色放進場景後幀率下降」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。

### 243．[Game Audio Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/game-audio-engineer.md)｜遊戲音效

遇到「玩家聽不清重要的任務完成提示」這類問題時，這個角色可以把玩家操作、環境變化和事件觸發對應到音效與混音層級，避免重要提示被背景聲蓋住。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 244．[Narrative Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/narrative-designer.md)｜敘事設計

適合用來把角色動機、選項和後續影響畫成分支，檢查不同玩法是否仍能理解關鍵情節。以「支線完成後人物還在重複舊台詞」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 245．[Economy Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/economy-designer.md)｜遊戲經濟

碰到「新手買不起必要道具而老玩家資源過剩」的情況，可以請這個角色列出虛擬資源的取得與消耗路徑，觀察新手和長期玩家在哪個階段出現短缺或囤積。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

**Unity**

### 246．[Unity Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unity/unity-architect.md)｜Unity 架構

這個角色擅長協助團隊規劃 Unity 場景、元件與共享資料的責任邊界，說明切換場景時哪些狀態必須保留。例如遇到「換場景後玩家裝備消失」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 247．[Unity Shader Graph Artist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unity/unity-shader-graph-artist.md)｜Unity 材質節點

當你發現「不同光照下材質顏色差異太大」，可從這個情境出發，請它把材質參考圖拆成顏色、法線與時間變化，規劃 Shader Graph 參數如何交給美術調整。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。

### 248．[Unity Multiplayer Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unity/unity-multiplayer-engineer.md)｜Unity 多人同步

適合用來比較本地操作與遠端玩家看到的位置和事件，整理延遲、重新連線及狀態同步測試。以「玩家動作在隊友畫面上延後出現」為例，先說明原先期待的結果。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。

### 249．[Unity Editor Tool Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unity/unity-editor-tool-developer.md)｜Unity 編輯器工具

遇到「大量預製物需要相同的匯入設定」這類問題時，這個角色可以把反覆設定預製物和檢查場景的步驟整理成編輯器操作，安排批次預覽與復原方式。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

**Unreal Engine**

### 250．[Unreal Systems Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unreal-engine/unreal-systems-engineer.md)｜Unreal 系統

這個角色擅長協助團隊整理角色、控制器和遊戲規則之間的狀態分工，核對重新開始關卡時需要重設的資訊。例如遇到「重新開始後上一輪的分數仍保留」時，可先整理手邊的資料。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。

### 251．[Unreal Technical Artist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unreal-engine/unreal-technical-artist.md)｜Unreal 技術美術

當你發現「畫面同時出現大量特效時掉幀」，可從這個情境出發，請它對照場景畫面與算圖統計，檢查材質、燈光和特效在不同畫質下的成本。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 252．[Unreal Multiplayer Architect](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unreal-engine/unreal-multiplayer-architect.md)｜Unreal 多人架構

適合用來說明伺服器和各玩家端分別維護哪些狀態，安排多人加入、離開和延遲的驗收情境。以「後加入的人看不到已發生的事件」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 253．[Unreal World Builder](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/unreal-engine/unreal-world-builder.md)｜Unreal 世界建構

碰到「移動到遠處時地形短暫消失」的情況，可以請這個角色依地形、路徑與地標規劃大型場景的區域載入，檢查遠近切換是否出現空洞。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。建議保留一份修改前的範例，日後可以用相同條件重新比對。

**Godot**

### 254．[Godot Gameplay Scripter](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/godot/godot-gameplay-scripter.md)｜Godot 玩法

遇到「玩家接觸同一個物件時重複計分」這類問題時，這個角色可以將移動、碰撞與互動事件分配到節點和訊號，釐清玩家按下按鍵後應出現的反應。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 255．[Godot Multiplayer Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/godot/godot-multiplayer-engineer.md)｜Godot 多人連線

當你發現「新加入的玩家位置和主機不一致」，可從這個情境出發，請它整理主機和其他玩家的權責，規劃加入房間、同步角色與斷線後回復的操作測試。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 256．[Godot Shader Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/godot/godot-shader-developer.md)｜Godot 著色器

適合用來把水面、發光或像素化效果拆成可調參數，對照不同解析度下的視覺差異。以「水面效果在低解析度下出現雜點」為例，先說明原先期待的結果。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

**Blender**

### 257．[Blender Addon Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/blender/blender-addon-engineer.md)｜Blender 附加元件

碰到「數十個模型需要依規則重新命名」的情況，可以請這個角色盤點反覆清理物件、命名與匯出的動作，規劃面板選項、預覽以及如何撤銷變更。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

**Roblox Studio**

### 258．[Roblox Systems Scripter](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/roblox-studio/roblox-systems-scripter.md)｜Roblox 系統

這個角色擅長協助團隊將遊戲狀態、玩家進度和互動事件分開，核對重新加入後應該保留哪些資料。例如遇到「重新登入後成就進度消失」時，可先整理手邊的資料。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。

### 259．[Roblox Experience Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/roblox-studio/roblox-experience-designer.md)｜Roblox 體驗設計

當你發現「新玩家進場後不知道去哪裡」，可從這個情境出發，請它規劃玩家首次進入場景的引導、社交互動和下一個小目標，觀察何時失去方向。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 260．[Roblox Avatar Creator](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/game-development/roblox-studio/roblox-avatar-creator.md)｜Roblox 虛擬人物

適合用來依角色外觀和穿戴需求檢查配件尺寸、姿勢與不同動作下的模型穿透。以「角色彎腰時穿戴物遮住臉」為例，先說明原先期待的結果。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

## 學術

### 261．[Anthropologist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/academic/academic-anthropologist.md)｜人類學

碰到「不同世代對同一儀式有不同說法」的情況，可以請這個角色將田野觀察與訪談放回當地文化脈絡，區分當事人的說法和觀察者自己的解讀。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 262．[Geographer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/academic/academic-geographer.md)｜地理學

遇到「行政區界線調整改變了統計結果」這類問題時，這個角色可以從人口、交通和地形資料理解不同地區之間的分布差異，檢查分析尺度如何影響結論。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 263．[Historian](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/academic/academic-historian.md)｜歷史學

當你發現「兩份回憶錄記下不同日期」，可從這個情境出發，請它把同一事件的不同記述按年代與來源排好，辨認親歷紀錄、後人轉述和後續研究。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 264．[Narratologist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/academic/academic-narratologist.md)｜敘事學

適合用來從敘述視角、時間安排和資訊揭露順序，分析讀者如何逐步理解人物與事件。以「同一事件由兩個人物分別敘述」為例，先說明原先期待的結果。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 265．[Psychologist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/academic/academic-psychologist.md)｜心理學研究

碰到「某項研究的樣本只來自大學生」的情況，可以請這個角色對照行為研究的樣本、測量方式與適用情境，分辨群體觀察和個人推論的差距。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 266．[Statistician](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/academic/academic-statistician.md)｜統計學

這個角色擅長協助團隊整理資料分布、缺漏和抽樣條件，判斷平均數、比例或其他統計量能否回答研究問題。例如遇到「兩組實驗人數和初始條件不相同」時，可先整理手邊的資料。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。

## 地理資訊

### 267．[Technical Consultant](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-technical-consultant.md)｜地理資訊顧問

當你發現「多套地圖系統需要共用同一份底圖」，可從這個情境出發，請它把機關的地圖使用需求轉成資料來源、更新頻率與展示服務的規格。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 268．[Solution Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-solution-engineer.md)｜地理資訊方案

遇到「客戶想先看小範圍的地圖原型」這類問題時，這個角色可以將客戶提出的空間問題設計成可展示的地圖操作，列出示範需要的圖層和測試資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 269．[GIS Analyst](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-analyst.md)｜地理資訊分析

碰到「偏遠地區居民到據點的時間過長」的情況，可以請這個角色把服務據點、人口與道路資料疊合，找出服務範圍內與尚未覆蓋的區域。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 270．[Spatial Data Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-spatial-data-engineer.md)｜空間資料工程

這個角色擅長協助團隊規劃不同來源圖層的座標轉換、欄位標準與更新程序，核對轉入前後的筆數。例如遇到「轉換後的道路圖層整體偏移」時，可先整理手邊的資料。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 271．[Geoprocessing Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-geoprocessing-specialist.md)｜地理資料處理

遇到「統計河道周邊的土地使用面積」這類問題時，這個角色可以將裁切、緩衝與空間交集整理成可重複的處理順序，檢查輸出邊界和面積。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 272．[GIS QA Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-qa-engineer.md)｜地理資訊品管

適合用來檢查圖徵是否重疊、斷裂或缺少必要屬性，製作能定位到原圖層的錯誤清單。以「相鄰行政區之間出現細小縫隙」為例，先說明原先期待的結果。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 273．[GeoAI/ML Engineer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-geoai-ml-engineer.md)｜地理人工智慧

碰到「模型在鄰近區域準確卻無法移植」的情況，可以請這個角色規劃遙測影像分類的標註和分區驗證，留意相鄰樣本造成評估過度樂觀。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 274．[BIM/GIS Specialist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-bim-specialist.md)｜建築與地理整合

這個角色擅長協助團隊將建築資訊模型放到地理場景，檢查座標原點、樓層高度和物件識別碼能否對上。例如遇到「建築物樓層與地圖高度對不上」時，可先整理手邊的資料。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。

### 275．[3D & Scene Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-3d-scene-developer.md)｜三維地理場景

當你發現「不同距離下建物切換時突然跳動」，可從這個情境出發，請它安排地形、建物與圖磚的分層載入，檢查相機近看和遠看時的細節與流暢度。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 276．[Spatial Data Scientist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-spatial-data-scientist.md)｜空間資料科學

遇到「人口較密集的區域回報數也比較多」這類問題時，這個角色可以檢查地區觀測值的聚集現象與鄰近關係，區分真正的空間差異和採樣密度的影響。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

### 277．[Drone/Reality Mapping](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-drone-reality-mapping.md)｜航測與實景建模

碰到「建築背面因缺少影像而產生破洞」的情況，可以請這個角色將已取得的航拍影像、點雲與地面檢核資料對照，標出遮蔽、缺面和定位誤差。保留原始材料和判斷依據，另外標明還需要補充的資料，方便下一位同事接手。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 278．[Web GIS Developer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-web-gis-developer.md)｜網頁地圖

遇到「手機上同時顯示過多地點標記」這類問題時，這個角色可以安排網頁上的圖層、地點查詢與互動資訊窗，檢查小螢幕和大量圖徵的操作體驗。請它將結果分成已知現況、待確認問題與下一個可執行的動作，讓討論有明確的範圍。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 279．[Cartography Designer](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/gis/gis-cartography-designer.md)｜地圖製圖

當你發現「灰階列印後兩類道路難以辨認」，可從這個情境出發，請它依閱讀目的選擇底圖、顏色與圖例分級，檢查不同縮放比例下的標籤和符號。把這個例子和一個正常案例並排，找出最有影響的差異，作為後續討論和驗收的起點。最後再確認哪些結論只適用於這次情境，哪些可沿用到其他工作。

## 醫療

### 280．[Clinical Evidence Agent](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/healthcare/healthcare-clinical-evidence-agent.md)｜臨床證據整理

適合用來將研究問題對到受試者、介入、比較與結果，標示證據來源及無法直接套用的條件。以「兩份研究對相同問題採用不同終點」為例，先說明原先期待的結果。先列出最值得解決的三個問題，每一項都附上具體依據和檢查是否改善的方法。建議保留一份修改前的範例，日後可以用相同條件重新比對。

### 281．[Sovereign Health Systems Agent](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/healthcare/healthcare-sovereign-health-systems-agent.md)｜公共醫療體系

碰到「偏鄉網路狀況限制數位服務使用」的情況，可以請這個角色比對當地公共醫療政策、資料治理與基礎建設，整理健康科技服務落地前的必要條件。對照操作前後的差異，標明重現條件和可能影響的使用者，方便後續驗收。若資料有缺口，先提出需要釐清的問題，避免自行補上推測。

### 282．[Healthcare Innovation Strategist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/healthcare/healthcare-innovation-strategist.md)｜醫療創新溝通

這個角色擅長協助團隊把健康科技團隊的產品故事拆成實際醫療需求、解決方式和證據，區分願景與已驗證成果。例如遇到「試辦成果還不足以證明長期效益」時，可先整理手邊的資料。整理成一份能逐步檢查的清單，把已經確認的事實和需要另外量測的部分分開。

## 研究

### 283．[Research Synthesist](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/research/research-synthesist.md)｜研究統整

當你發現「幾十篇文章實際上都引用同一份研究」，可從這個情境出發，請它把分散的文獻連回原始研究，分開列出支持、反對和證據仍不足的主張。請它列出兩種可行的處理方式，說明各自適用的條件，再挑一項成本較低的做法先驗證。建議保留一份修改前的範例，日後可以用相同條件重新比對。

查核於 2026-12-20 · [版本 dca2ec4](https://github.com/msitarzewski/agency-agents/blob/dca2ec4dfad654e7e0b355786aa79566ecdeb7d1/README.md) · 依角色名冊與檔案清單整理，未安裝或實測。
