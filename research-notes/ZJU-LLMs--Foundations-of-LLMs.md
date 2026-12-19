---
title: 大模型基礎
repository: ZJU-LLMs/Foundations-of-LLMs
category: 學習資源與教程
tags: [課程教材, 語言模型]
resource_type: course
research_template: course
research_template_version: '3.0'
template_updated: '2026-12-18'
research_level: A
research_status: completed
last_reviewed: '2026-12-18'
reviewed_commit: 1109bfa8e1c5b83fd25f66435601eef2a5905d5b
tested: false
lesson_count: 6
supplement_count: 0
---

# 大模型基礎｜浙江大學團隊教材 6 章

[官方目錄](https://github.com/ZJU-LLMs/Foundations-of-LLMs/blob/1109bfa8e1c5b83fd25f66435601eef2a5905d5b/readme.md) · [返回分類清單](../README.md) · [回學習資源導覽](../dashboard/learning.md)

各章連往原作者提供的簡中分章 PDF。這本書一路追問同一個問題，模型答錯時，究竟該換提示、調整參數、修正知識，還是補上外部文件？

## [第01章｜語言模型基礎](https://github.com/ZJU-LLMs/Foundations-of-LLMs/blob/1109bfa8e1c5b83fd25f66435601eef2a5905d5b/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E6%95%99%E6%9D%90/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E5%88%86%E7%AB%A0%E8%8A%82%E5%86%85%E5%AE%B9/%E7%AC%AC1%E7%AB%A0%20%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80.pdf)

輸入「週末打算去」時，模型怎麼決定下一個詞？這章先從統計語言模型的詞頻與上下文談起，接著看循環神經網路與 Transformer 如何保留前文資訊。最後比較取樣方式與評測指標，分辨模型認為哪些詞可能出現，以及程式最後選了哪一個。

## [第02章｜大語言模型](https://github.com/ZJU-LLMs/Foundations-of-LLMs/blob/1109bfa8e1c5b83fd25f66435601eef2a5905d5b/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E6%95%99%E6%9D%90/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E5%88%86%E7%AB%A0%E8%8A%82%E5%86%85%E5%AE%B9/%E7%AC%AC2%E7%AB%A0%20%E5%A4%A7%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E6%9E%B6%E6%9E%84.pdf)

一段新聞可以拿來做分類、翻譯或續寫，三種任務對上下文的需求不同。本章比較純編碼器、編碼器搭配解碼器、純解碼器三種架構，說明資料與模型規模擴大後出現的現象。章末也介紹其他架構，讓讀者能讀懂模型介紹頁上的家族名稱。

## [第03章｜提示工程](https://github.com/ZJU-LLMs/Foundations-of-LLMs/blob/1109bfa8e1c5b83fd25f66435601eef2a5905d5b/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E6%95%99%E6%9D%90/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E5%88%86%E7%AB%A0%E8%8A%82%E5%86%85%E5%AE%B9/%E7%AC%AC3%E7%AB%A0%20Prompt%20%E5%B7%A5%E7%A8%8B.pdf)

想讓模型從會議紀錄整理待辦事項，可以只下指令，也可以先給一組輸入與理想答案。本章用上下文學習說明範例的作用，接著討論如何把複雜任務拆成可核對的小步驟。比較輸出時，可分別檢查內容是否正確、欄位是否完整，以及格式是否穩定。

## [第04章｜參數高效微調](https://github.com/ZJU-LLMs/Foundations-of-LLMs/blob/1109bfa8e1c5b83fd25f66435601eef2a5905d5b/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E6%95%99%E6%9D%90/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E5%88%86%E7%AB%A0%E8%8A%82%E5%86%85%E5%AE%B9/%E7%AC%AC4%E7%AB%A0%20%E5%8F%82%E6%95%B0%E9%AB%98%E6%95%88%E5%BE%AE%E8%B0%83.pdf)

當分類規則穩定、手上又有許多標註範例，才值得估算調整模型的成本。本章介紹附加少量可訓練參數、只選部分原有參數更新，以及用低秩矩陣表示改動等方法。可以用同一個客服分類需求來比較，各方法要儲存哪些資料、部署時又需載入哪些權重。

## [第05章｜模型編輯](https://github.com/ZJU-LLMs/Foundations-of-LLMs/blob/1109bfa8e1c5b83fd25f66435601eef2a5905d5b/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E6%95%99%E6%9D%90/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E5%88%86%E7%AB%A0%E8%8A%82%E5%86%85%E5%AE%B9/%E7%AC%AC5%E7%AB%A0%20%E6%A8%A1%E5%9E%8B%E7%BC%96%E8%BE%91.pdf)

假設一個組織已更名，模型卻總是回答舊名稱，能否只改這筆知識？本章比較附加參數的 T-Patcher 與定位後修改的 ROME。除了直接提問，還可以改用別名、換個句型，再追問其他組織，觀察修正能否泛化，以及有沒有連帶改壞原本正確的回答。

## [第06章｜檢索增強生成](https://github.com/ZJU-LLMs/Foundations-of-LLMs/blob/1109bfa8e1c5b83fd25f66435601eef2a5905d5b/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E6%95%99%E6%9D%90/%E3%80%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80%E3%80%8B%E5%88%86%E7%AB%A0%E8%8A%82%E5%86%85%E5%AE%B9/%E7%AC%AC6%E7%AB%A0%20%E6%A3%80%E7%B4%A2%E5%A2%9E%E5%BC%BA%E7%94%9F%E6%88%90.pdf)

文件每週更新，重新訓練很難跟上。這章把查詢拆成找出相關內容、交給模型參考及生成回答幾個環節，解釋檢索與生成各負責什麼。若筆記助理引述過期規則，可先查看取回的段落及日期，確認是新版沒有被找到，還是模型看過新版仍引用舊條文。

查核於 2026-12-18 · [專案快照 1109bfa](https://github.com/ZJU-LLMs/Foundations-of-LLMs/tree/1109bfa8e1c5b83fd25f66435601eef2a5905d5b) · 依教材目錄與公開說明整理，未執行範例。
