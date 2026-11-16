# DietSense 研究提案亮點摘要

> 依據附件《熱量AI提案解析.pdf》與本次對話的亮點整理。此為**提案階段**之研究構想與預期評估，不代表已完成實驗。

## 核心定位

DietSense 是結合自然語言理解、主動式 AI Agent 與多來源營養數據的個人化體重管理系統，目標是將**被動式熱量紀錄**轉為**主動式、可追溯、情境感知的飲食管理**。

## 三大核心創新

1. **Natural Language Interaction（自然語言互動）**：使用 LLM 與食物實體辨識（NER）理解日常飲食敘述，降低手動搜尋與輸入負擔。
2. **Proactive Agentic Interaction（主動式智慧代理互動）**：透過 Planner、Tool Use 與 Clarification Loop，主動追問份量或食材缺漏資訊，並提供持續回饋。
3. **Data-Driven Context Awareness（數據驅動情境感知）**：整合 USDA、台灣食品成分資料、在地料理知識、個人飲食紀錄及 BMR/TDEE，形成個人化分析與建議。

## 十大亮點

1. **Domain AI Agent，不只是 Chatbot**：具備規劃、檢索、計算、決策與回應能力。
2. **台灣在地飲食支援**：聚焦夜市、小吃、便當與複合料理。
3. **LLM + RAG + NER + Tool Use**：語言理解結合可追溯的營養資料。
4. **Clarification Loop**：對模糊份量與缺漏資訊主動追問。
5. **不確定性呈現**：提供熱量估算範圍，而非偽精確單一數值；估算範圍不應未經校準便稱為統計信賴區間。
6. **個人化營養分析**：結合 BMR、TDEE、巨量營養素與使用者目標。
7. **Safety Guardrails**：檢查過度限制飲食及飲食失調相關風險。
8. **八大模組架構**：User/Application、Input Processing、Planner & Reasoning、Data Retrieval、Analytics Engine、Domain Knowledge、Decision/Advice、Output/Interaction。
9. **可評估的實驗設計**：規劃 500 筆台式料理描述、20 位參與者 × 7 天研究，與手動紀錄方式比較。
10. **A2Z 學術結構**：連結 Abstract A–F、Research Gap、Related Work、流程圖、Pseudocode 與 Evaluation。

## 代表性應用情境

使用者說：「我剛剛吃了一碗加蛋的台式牛肉麵，湯喝了一半。」

Agent 依序辨識食物及份量描述、檢索在地營養資料、針對模糊部分主動追問、計算熱量及營養素估算範圍，最後結合每日紀錄與個人目標給予回饋。此為**設計情境**，不是已驗證的系統成果。

## 實驗規劃與預期目標

- **資料集**：500 筆標註台式料理描述（規劃中）。
- **使用者研究**：20 人 × 7 天（規劃中）。
- **熱量估算**：超過 85% 的估算落在參考值 ±20% 範圍內（目標）。
- **紀錄效率**：相較手動輸入，紀錄時間縮短 60%（目標）。
- **可用性**：SUS 分數 > 70（目標）。
- **其他評估**：食品涵蓋率、澄清品質、錯誤處理與安全攔截。

## 學術價值與注意事項

**核心貢獻**：以營養資料檢索與可檢查的計算方法，支援能主動處理模糊輸入的對話式 Domain AI Agent。

**尚待驗證**：
- 整合創新尚不代表已證明優於現有飲食紀錄系統。
- 熱量估算區間需定義方法與驗證涵蓋率，不能直接當作統計信賴區間。
- 部分背景統計、研究文獻及 DOI 仍需查證。
- 所有效能數字均為 proposal-stage targets，非實測結果。

## 一句話研究主張

**English:** DietSense transforms passive calorie logging into proactive, evidence-grounded, and context-aware dietary self-monitoring through natural language understanding, agentic clarification, and multi-source nutrition analytics.

**中文：** DietSense 將傳統被動式熱量紀錄，轉化為結合自然語言理解、主動式代理澄清與多來源營養分析的情境感知飲食管理系統。

## 來源

- 使用者上傳：《熱量AI提案解析.pdf》（4 頁）。
- 本次對話中「DietSense 研究提案：十大亮點」摘要。
