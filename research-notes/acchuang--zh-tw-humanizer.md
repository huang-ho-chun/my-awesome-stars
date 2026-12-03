# zh-tw-humanizer｜GitHub 專案導覽

> 來源：[專案 README](https://github.com/acchuang/zh-tw-humanizer#readme)（查閱日期 2026-12-03）。

## 1. 這是什麼？

這套 Markdown Skill 針對繁中改寫與台灣用語調整，附用語表、改寫評測案例及可離線執行的 Python 檢查腳本。

## 2. 對我有什麼用？

修整句子後，可以把原稿與成稿交給腳本比對，找出可能遺漏或新增的數字、日期、網址及引文。也能先請 Agent 標註問題，再決定如何改。

## 3. 使用情境

潤飾含版本號和指令的技術文件，或審閱含多個日期、引用的公告草稿。

## 4. 我要怎麼用？

依 README 用 Skills CLI 安裝，或將 repo 放進相容工具的 Skills 目錄。請 Agent 先標問題或直接潤稿，再從專案目錄執行 `python3 scripts/check.py --source 原稿.md 完稿.md` 查看差異。

## 5. 值不值得研究？

若在意改稿的可驗證性，值得試用。腳本適合核對可辨識的字面資訊，主張、因果與語境仍應逐段比對。
