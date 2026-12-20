---
title: "MinerU"
repository: opendatalab/MinerU
category: RAG & 知識管理
tags: [文件解析與本機檢索, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: b9dce50fb3e5abd057003d83032cc7728e776df7
tested: false
confidence: 中
feature_count: 13
score: 94
priority: P1
---

# MinerU｜把掃描檔、論文和簡報轉成可搜尋且能回查原頁的資料

**94 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/opendatalab/MinerU) · [分類導覽](../dashboard/rag.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 13 項功能索引</summary>

- [單檔轉 Markdown](#單檔轉-markdown)
- [整理多種檔案](#整理多種檔案)
- [處理長截圖與跨頁內容](#處理長截圖與跨頁內容)
- [依用途選解析品質](#依用途選解析品質)
- [限制頁數與接續讀取](#限制頁數與接續讀取)
- [回查原頁與單一區塊](#回查原頁與單一區塊)
- [搜尋檔案及內文](#搜尋檔案及內文)
- [一次掃描與長期索引](#一次掃描與長期索引)
- [分資料夾管理解析規則](#分資料夾管理解析規則)
- [查看背景作業進度](#查看背景作業進度)
- [管理快取與清理索引](#管理快取與清理索引)
- [設定本機與遠端服務](#設定本機與遠端服務)
- [對接個人索引](#對接個人索引)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/opendatalab/MinerU/blob/b9dce50fb3e5abd057003d83032cc7728e776df7/README.md) · [發行頁](https://github.com/opendatalab/MinerU/releases) |
| 類型 | 文件解析與本機檢索 |
| 平台 | [網頁展示](https://opendatalab.github.io/MinerU/demo/)、Windows、Linux、macOS |
| 費用 | 本機需運算與模型空間，遠端額度另查 |
| 中文 | 可處理中文文件，繁中直排與罕用字需抽驗 |
| 離線 | 初次下載模型，後續可選本機解析 |
| 硬體 | Python 3.11 至 3.14，基本套件支援 CPU，另有 GPU 加速 |
| 維護 | 2026-12-14，可查[變更紀錄](https://github.com/opendatalab/MinerU/commits/b9dce50fb3e5abd057003d83032cc7728e776df7/) |

## 02. 專案介紹

將論文放進個人知識庫後，如果搜尋只找到一段數字，卻不知道它來自哪一欄或哪張表，很難放心引用。MinerU 可以把 PDF 和影像裡的文字、表格、公式及插圖整理成 Markdown 或結構化資料。使用本機文件庫時還能保留頁面與區塊位置，必要時回頭查看那一小塊原圖。

個人使用可先把單篇文件轉檔，驗證繁中用字、雙欄順序和表格完整度。等到要查詢一整批論文，再建立文件庫、設定索引和查詢規則。若已有乾淨的 Markdown 筆記，直接搜尋原文即可，優先把運算資源留給難以直接複製的檔案。

## 03. 功能詳細介紹

### 單檔轉 Markdown

用 `mineru-kit parse document.pdf -o document.md --tier standard` 產出指定檔案，或以 `mineru-kit webui` 開啟視覺介面。先核對標題、本文與圖說是否分開，再連同引用的插圖一起搬到筆記目錄。

### 整理多種檔案

PDF、掃描件和常用點陣圖可選完整解析層級。Office、OpenDocument、RTF、EPUB、OFD、HTML、MHTML 及 CSV、TSV 以本機 flash 處理。EPUB 依書內閱讀順序解析並保留內部連結，純文字則直接讀取。

### 處理長截圖與跨頁內容

4.4 版能先切分過長的網頁截圖和 PDF 頁面，減少整張縮小造成的小字遺失，也改善重複表格框與公式括號配對。檢查時選一個分頁接縫，對照上一頁末欄和下一頁第一列的文字是否連得起來。

### 依用途選解析品質

flash 適合快速建索引，basic 適合資源有限的電腦，standard 用於正式閱讀，advanced 可留給困難頁。PDF 和影像若先用 flash 找到候選資料，引用前再提高品質核對，避免將預覽結果直接當成定稿。

### 限制頁數與接續讀取

在文件庫模式用 `mineru parse "report.pdf" --pages 1-10` 讀指定範圍，頁碼從 1 起算，`r1` 代表最後一頁。長文件依輸出的 Next 指令或游標續讀，`--limit` 控制回傳篇幅，詳見[頁碼語法](https://github.com/opendatalab/MinerU/blob/b9dce50fb3e5abd057003d83032cc7728e776df7/docs/next/page-ranges.md)。

### 回查原頁與單一區塊

從查詢結果複製含 doc、tier、page、block 的定位字串交給 `mineru read`，用 `--context 2` 看前後區塊。表格或公式數值可改用 `--format image`，搭配 `--output` 保存局部圖片，將位置與檔名一起記下。

### 搜尋檔案及內文

只記得檔名時用 `mineru find "report" --ext pdf`，只記得概念則用 `mineru search "檢索"`。可加 `--min-tier basic` 或 `--limit 10` 限制品質和筆數。另用「擷取」「提取」等同義詞比對結果，確認實際收錄範圍。

### 一次掃描與長期索引

`mineru scan` 可接單檔或指定資料夾，適合先測一小批。若確定要持續收錄，再用 `watch add`、`list`、`rescan`、`remove` 管理監看，卸除式磁碟另有 `--removable`。預設監看採 flash。

### 分資料夾管理解析規則

透過 `mineru config parsing-rules` 指定哪些路徑需要完整頁面或較高品質，`exclude-rules` 排除重複輸出和無關檔案。先列出既有規則再調整，避免把已經轉好的副本與原始文件一起重複加入。

### 查看背景作業進度

長檔可用 `--no-wait --json` 取得工作資訊，或以 `--wait 180` 限制等待時間。`mineru list parses` 和 `list scans` 看進行中任務，`show file`、`show doc`、`show parse`、`show scan` 追查單筆狀態。

### 管理快取與清理索引

相同文件和層級可沿用快取。單次重新解析用 `--force`，`invalidate` 可讓後續讀取避開舊結果，但不會立即重跑。整理過期項目時，先查看 forget、cleanup 對已刪檔案、孤立文件及暫存資料的預覽。

### 設定本機與遠端服務

用 `mineru server status --json` 查本機服務，`mineru config show` 查看設定。遠端模式 `--remote` 會上傳文件，私人資料宜留本機。Doclib 預設收集診斷統計，可用 `mineru telemetry preview` 查看或用 `disable` 停用。

### 對接個人索引

命令列加 `--json` 可保留層級、內容和接續資訊。要處理固定資料夾，可依[Python SDK 說明](https://github.com/opendatalab/MinerU/blob/b9dce50fb3e5abd057003d83032cc7728e776df7/README.md)用 DoclibClient 提交任務，等解析完成再取結果。另存原檔位置與區塊編號，方便查詢時回看原圖。

## 04. 實際應用情境

1. 從一篇雙欄論文挑出一張表和兩個公式，轉 Markdown 後以區塊圖片核對欄名、正負號和上下標，決定能否直接引用。
2. 將幾份繁中掃描講義放進測試資料夾，先做一次掃描，用三個已知關鍵字檢查命中頁面，記錄哪些直排字與罕見人名需要人工修正。
3. 把長網頁截圖和原始網址一起歸檔，抽查分頁交界的兩行，將校對後的段落連回原圖，避免日後只找到缺少上下文的文字。

## 05. 安裝與使用方式

1. 公開資料可先用[線上展示](https://opendatalab.github.io/MinerU/demo/)。私人資料改走[本機安裝](https://opendatalab.github.io/MinerU/quick_start/)，第一次需連線取得模型。
2. Windows PowerShell 可在獨立資料夾依序執行 `pip install uv`、`uv venv .mineru --python 3.12`、`.\.mineru\Scripts\Activate.ps1`、`uv pip install -U "mineru>=4.0,<5"`。
3. 先用 `mineru-kit parse document.pdf -o document.md --tier basic` 試一份短檔。一般 CPU 可先用 basic，現代內顯可試 standard。有大量處理需求才評估 [full 套件](https://opendatalab.github.io/MinerU/quick_start/extension_modules/)，官方建議至少 16 GB 記憶體與 8 GB 可用 NVIDIA 顯示記憶體。
4. 需要文件庫才啟動 `mineru server start`，確認服務狀態後執行 `mineru parse "document.pdf" --json`，測試搜尋、回讀和單頁圖像。若找不到預期結果，先檢查已解析的頁數及層級。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Umi-OCR|Windows 上截圖取字或建立雙層 PDF|建立區塊索引要另外處理 |
| Unlimited OCR 2|重點在超長文件的跨頁辨識|自架 GPU 需求較高，仍需另建搜尋介面 |
| 直接搜尋既有 Markdown|來源本來就是乾淨文字|無法直接處理掃描表格或影像中的文字 |

## 07. 綜合評價

**建議優先拿自己的繁中掃描檔和一篇論文測試。** 若能從搜尋結果回到正確頁面及表格區塊，值得作為個人知識庫的文件匯入工具。只想把幾張截圖轉文字時，用桌面 OCR 較快，無須維護整套文件庫。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **94** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/opendatalab/MinerU/blob/b9dce50fb3e5abd057003d83032cc7728e776df7/README.md) · [專案快照 b9dce50](https://github.com/opendatalab/MinerU/tree/b9dce50fb3e5abd057003d83032cc7728e776df7) · [回收藏首頁](../README.md)
