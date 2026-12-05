# 🚀 FDE AI 系統架構讀書會

> 本讀書會專為具備前後端工程背景、欲轉型或拓展 **Forward Deployed Engineer (FDE)** 及 **AI Consultant** 視野的夥伴所設計。目標是跳脫「單純呼叫 API」，以工程師熟悉的系統設計思維，共同探索複合式 AI 系統（Compound AI Systems）、Agentic Workflow、企業級 RAG/Tool/MCP 整合、評估體系（Evals）與生產級導入思維。

---

## 📅 讀書會基本資訊

* **週期**：隔週一次（每兩週 1 次），共 12 次讀書會（約 6 個月）。
* **時間**：每次 90 ～ 120 分鐘。
* **核心閱讀**：
  * 🎓 [Stanford CS329Z: Engineering AI Agents (Autumn 2026)](https://www.youtube.com/playlist?list=PLPRcF5HR02_U)（🌐 [課程官網](https://cs329z.stanford.edu/)：課表、指定閱讀、作業與 GitHub repo）
* **選讀**
  * 📘 [《AI Engineering: Building Applications with Foundation Models》— Chip Huyen ](https://online.fliphtml5.com/ceeok/pkdn/#p=1) —— **架構決策與概念對照手冊 （有[中文版]()）**
  * 🎓 [CMU 11-768: AI Agents (Fall 2026)](https://www.youtube.com/playlist?list=PLSN0qpDfUvTM) — Graham Neubig、Daniel Fried（🌐 [課程官網](https://cmu-agents.com)：課表、投影片與指定閱讀，為單頁網站，請直接用瀏覽器開啟）—— **進階補充**

---

## 🤝 讀書會運作機制（RFC / Issue-Driven）

為了讓大家有更深入的交流體驗，並在有限的時間內激盪出高價值的技術與架構觀點，讀書會採用以下**輕鬆、不求完美**的協作模式（氛圍與 AI 讀書法見第四、五點）：

### 📋 流程總覽

| 時間 | 環節 | 主持人 | 成員怎麼參與 |
|---|---|---|---|
| 讀書會前| 閱讀 |  N/A | 閱讀材料（可用 AI 輔助），在 GitHub Issue 留言提問 |
| 讀書會 | ① 導讀 (25 - 30min) | 本場導讀者 | 聆聽、記下疑問 |
| 讀書會 | ② 交流討論 (25 - 30min)| 本場導讀者 | 輕鬆暖場、分享 AI 讀書法，再開放大家回應 Issue 上的提問，或提出想到的問題一起討論 |
| 讀書會| ③ Architecture Jam (25 - 30 min) | 上一場導讀者（協助出題與主持） | 腦力激盪、討論架構取捨 |
| 讀書會後 | 回顧 | 上一場導讀者 | 在 Issue 補充 |

> 三個環節合計約 65～80 分鐘，其餘時間留給開場、休息與自由延伸討論（整體 90～120 分鐘）。

---

### 一、讀書會前：提問與出題

- **本場導讀者**：準備簡報，整理當次 CS329Z 的核心架構概念。
- **上一場導讀者**：在該週 GitHub Issue 公布 Architecture Jam 題目（詳見環節 ③）。
- **成員怎麼參與**：閱讀當次 Core Material（必看），並在該週 GitHub Issue 留言，分享 **至少 1 個思考或疑問**。建議從兩個角度切入：
  1. **工程架構題**：以既有 Web / Backend 架構（API、DB、Cache、Queue），思考這項技術如何串接？有何技術瓶頸？
  2. **實務應用題**：如果要把這項技術包裝成一個功能或產品給企業客戶，最大的痛點或成本會在何處？
- **AI 輔助（鼓勵，非必須）**：歡迎用 AI 輔助閱讀、整理材料，並在 Issue 簡述你的做法，一起交流好用的方法（詳見第五點）。

---

### 二、讀書會當天

#### ① 重點導航（25～30 分鐘）

- **主持人**：本場導讀者。
- **流程細節**：以簡報整理當次 CS329Z 核心架構概念，聚焦在「系統流程圖」、「前後端架構對比」以及「實務導入挑戰」。
- **成員怎麼參與**：聆聽並記下疑問；聽不懂或有想法，隨時舉手插話也沒問題。太長的討論先記下來，留到下一個環節。

#### ② 交流討論（25～30 分鐘）

- **主持人**：本場導讀者。
- **流程細節**：
  1. 暖場（約 5 分鐘，自願）：每人一句「這次最有感或最困惑的一點」，也歡迎順便分享這次怎麼用 AI 讀材料（詳見第五點）。
  2. 整理大家在 Issue 留下的問題與想法，挑出具代表性的幾題（建議 3～5 題）。
  3. 依序請提問者簡述背景，再開放大家回應。
  4. 導讀者從課程內容補充觀點，並引導討論回到架構取捨。
- **成員怎麼參與**：提問者說明自己的疑問與想法；其他人分享過去前端、後端或既有系統的經驗對照。

#### ③ Architecture Jam（15～20 分鐘）

- **主持人**：上一場導讀者（同時是出題者）。本場導讀者擔任課程內容的諮詢角色，可補充說明，但不主導討論。
- **出題**：上一場導讀者於讀書會前 48 小時，在 Issue 公布一個**開放式架構情境**，可從成員留言的「實務應用題」或各 Session 的「💬 Jam 範例」中挑選或改寫；本場導讀者可協助確認題目是否切題。例如：「如果要為電商系統接上 MCP Server，驗證與授權與 Session 狀態該怎麼設計？」
- **流程細節（建議節奏）**：
  1. 約 3 分鐘：說明情境與限制條件。
  2. 10～12 分鐘：自由討論，主持人負責控制時間、點名、整理取捨（Trade-offs）。
  3. 約 3 分鐘：主持人以 3 句話回顧共識與分歧。
- **成員怎麼參與**：大家以 Web 工程師的角度一起腦力激盪，**沒有標準答案，重在思考非確定性 AI 如何融入傳統系統**。
- **出題原則**：本讀書會成員多數不熟悉 AI 框架，題目請以 Web 工程師熟悉的元素（API、DB、權限、CI、容器）拆解，不要出現框架名稱；把 LLM 視為「慢、貴、輸出不確定、只收文字的外部 API」，並給出具體限制（人數、預算、延遲、資料量），問「取捨」而非「用哪個工具」。
- **彈性調整**：並非每場都需要完整 15～20 分鐘。各場範例情境見各 Session 底下的「💬 Jam 範例」，主持人可直接使用、改寫，或從成員 Issue 留言中另選。
- **Session 1 例外**：沒有上一場導讀者，由 Session 12 導讀者負責出題與主持。

---

### 三、讀書會後：回顧

- **上一場導讀者**：將 Jam 的 3 句話回顧貼回該週 Issue。
- **成員**：可在同一則 Issue 補充讀書會後的想法或延伸問題。

---

### 四、🌿 交流氛圍：輕鬆就好

- 這是夥伴一起讀書，不是上課或考試。導讀者是「帶大家一起讀的人」，不是講師，簡報不需要完美，講到哪聊到哪。
- 沒有蠢問題，「這段我還沒看懂」就是很好的討論起點。
- 歡迎插話、開玩笑、聊題外話與實務經驗；時間不夠時，主持人把討論先記下來，留到 Issue 延續。
- 討論架構取捨時不分對錯高下，每個人的 Web 經驗都是有價值的視角。

---

### 五、🤖 與 AI 一起讀書（鼓勵分享）

期待大家善用 AI 輔助閱讀、整理材料，並把好用的方法分享出來，讓整個讀書會一起變得更有效率。

- **做法範例（擇一試試即可）**：
  1. **讀前**：請 AI 協助摘要影片字幕或逐字稿，整理出重點大綱與名詞表，先建立整體概念，再回頭看原始影片。
  2. **讀中**：遇到陌生概念，請 AI 用 Web / 後端的類比來解釋，例如「用快取與資料庫的概念解釋 Agent 記憶」。
  3. **讀後**：請 AI 扮演提問者出幾題自我測驗，或把疑問整理成 Issue 留言草稿。
- **分享方式**：在 Issue 的「AI 輔助心得」欄位（選填）簡述用了什麼工具、怎麼問、哪裡好用或踩雷；也歡迎在環節 ② 的暖場時間口頭分享。
- **小提醒**：AI 的摘要與解釋可能有誤，關鍵觀點請回到原始材料（影片、論文、書）核對。

---

## 🗺️ 12 次讀書會模組與閱讀材料清單

### 【模組一：思維轉換與上下文工程】

#### 📌 Session 1: 從 Web 工程到 AI Engineering & Compound AI Systems
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 1: What Are AI Agents? Agentic Systems Explained](https://www.youtube.com/watch?v=DGI4vucR71w&list=PLPRcF5HR02_U&index=15)
- **Reference & Supplementary（選讀）**:
  - `Book (Chip Huyen)` - Chapter 1: Introduction to Building AI Applications with Foundation Models（重點看 AI Engineering Stack 的轉變）
  - `Stanford CS329Z` - [Fireside Chat with Andrew Ng & Diyi Yang](https://www.youtube.com/watch?v=aDHf1r6ZZRA&list=PLPRcF5HR02_U&index=2)
- 🎯 **架構思考重點**：從確定性（Deterministic）微服務到非確定性（Non-deterministic）複合 AI 系統的典範轉移。
- 💬 **Jam 範例（適合，題目宜小）**：公司客服系統原本是規則引擎加工單 API，要加一個「AI 先回覆」功能。哪些流程保持確定性，哪些交給 LLM？LLM 答錯時怎麼補救？

#### 📌 Session 2: 上下文工程（Context Engineering）與提示最佳化
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 2: LLMs for Agent Builders: Context Engineering](https://www.youtube.com/watch?v=Vr1NzH8bT44&list=PLPRcF5HR02_U&index=14)
- **Reference & Supplementary（選讀）**:
  - `Book (Chip Huyen)` - Chapter 5: Prompt Engineering（重點看 In-Context Learning 限制與防注入攻擊）
  - `CMU 11-768` - [Lec 3: Long Context Modeling for Agents](https://www.youtube.com/watch?v=AiwCCvFW1uE&list=PLSN0qpDfUvTM&index=3)
- 🎯 **架構思考重點**：Token Budget 管理、長上下文注意力遺失（Lost in the middle）與輸出結構化保證（Pydantic / JSON Mode）。
- 💬 **Jam 範例（適合，題目宜小）**：每次呼叫要帶系統指令、使用者歷史和 20 筆訂單資料，上下文快塞不下。哪些資料該放進去、怎麼精簡、怎麼快取？

---

### 【模組二：企業級整合核心 — RAG 與 Tool Use】

#### 📌 Session 3: 企業級檢索與檢索增強生成（Advanced to Agentic RAG）
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 3: RAG Explained: From BM25 to Agentic RAG](https://www.youtube.com/watch?v=psLc-46GqY0&list=PLPRcF5HR02_U&index=13)
- **Reference & Supplementary（選讀）**:
  - `Book (Chip Huyen)` - Chapter 6: RAG and Agents（重點看 Retrieval 架構與 Vector Search 限制）
  - [LlamaIndex: Building Production RAG](https://docs.llamaindex.ai/)
- 🎯 **架構思考重點**：Chunking 切分策略、Embedding 與向量資料庫整合、Hybrid Search（傳統全文檢索 vs. 向量）與 Reranking。
- 💬 **Jam 範例**：公司有 50 萬份內部文件，部分有權限控管。要做「問答搜尋」，你會怎麼設計索引更新與權限過濾？用既有 Elasticsearch 還是另建向量庫？

#### 📌 Session 4: 工具呼叫（Tool Use）與 Model Context Protocol (MCP)
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 4: How AI Agents Use Tools: Function Calling & MCP](https://www.youtube.com/watch?v=s0S38lz6O7M&list=PLPRcF5HR02_U&index=12)
- **Reference & Supplementary（選讀）**:
  - `CMU 11-768` - [Lec 2: Tool Use for Language Model Agents](https://www.youtube.com/watch?v=jXChFB4JSyw&list=PLSN0qpDfUvTM&index=2)
  - [Model Context Protocol (MCP) Specification & Architecture](https://modelcontextprotocol.io)
- 🎯 **架構思考重點**：標準化協議（MCP）與既有 RESTful / GraphQL API 的串接，API 容錯處理與 Agent 自我修復迴圈。
- 💬 **Jam 範例**：電商系統要開放 MCP Server 給 AI 查訂單、下退款。驗證與授權、冪等、Rate limit 怎麼設計？AI 重複呼叫退款 API 怎麼辦？

---

### 【模組三：Agent 設計模式、記憶與多 Agent 協作】

#### 📌 Session 5: Agent 設計模式與主流框架（DSPy vs. LangGraph）
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 5: DSPy vs. LangGraph: AI Agent Frameworks Explained](https://www.youtube.com/watch?v=q0Q-Hy8TTps&list=PLPRcF5HR02_U&index=11)
  - `Stanford CS329Z` - [Lec 6: AI Agent Design Patterns: ReAct, CodeAct & More](https://www.youtube.com/watch?v=JC_pLC5EX_w&list=PLPRcF5HR02_U&index=10)
- **Reference & Supplementary（選讀）**:
  - [Anthropic: Building Effective Agents (2024)](https://www.anthropic.com/research/building-effective-agents)
- 🎯 **架構思考重點**：狀態機模式（LangGraph）與宣告式編譯框架（DSPy）的架構哲學與業務適用場景對比。
- 💬 **Jam 範例（輕量版，可縮短）**：「請假審核」流程有 5 個步驟，其中兩步需要 LLM 判斷。這比較像用工作流程引擎寫死流程，還是讓 AI 自己決定下一步？各自適用什麼情境？

#### 📌 Session 6: Agent 記憶架構（Agent Memory）
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 7: How AI Agent Memory Works: MemGPT & Memory Types](https://www.youtube.com/watch?v=qh5tP6PBZ6U&list=PLPRcF5HR02_U&index=9)
- **Reference & Supplementary（選讀）**:
  - `CMU 11-768` - [Lec 4: Memory and Skills for Agents](https://www.youtube.com/watch?v=6zigF2a-2Pw&list=PLSN0qpDfUvTM&index=4)
- 🎯 **架構思考重點**：記憶分層設計（Short-term / Working / Episodic），以及記憶的儲存、檢索與刪除機制。
- 💬 **Jam 範例**：客服 Agent 要記得客戶上個月的問題。記憶放哪裡（Redis、DB、向量庫）？保存多久？客戶要求刪除資料時怎麼辦？

#### 📌 Session 7: 多 Agent 協作（Multi-Agent Systems）
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 8: Multi-Agent Systems: When More Agents Help or Hurt](https://www.youtube.com/watch?v=TlX_ft_PQIM&list=PLPRcF5HR02_U&index=8)
- **Reference & Supplementary（選讀）**:
  - `CMU 11-768` - [Lec 5: Planning, Task Decomposition, and Multi-Agent Coordination](https://www.youtube.com/watch?v=S8v-dR4s29M&list=PLSN0qpDfUvTM&index=5)
- 🎯 **架構思考重點**：多 Agent 在生產環境中的通訊延遲、費用與錯誤放大，以及什麼情況下單一 Agent 就夠了（When More Agents Help or Hurt）。
- 💬 **Jam 範例**：訂單處理想拆成「查詢」、「退款」、「客服話術」三個 Agent 協作。它們之間怎麼通訊（同步 API、Queue）？一個 Agent 出錯時怎麼避免錯誤擴散？延遲與費用會增加多少？什麼情況下單一 Agent 反而比較好？

---

### 【模組四：顧問核心武器 — 評估、最佳化與資料工程】

#### 📌 Session 8: Agent 評估體系、Benchmark 設計與 LLM-as-a-Judge
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 12: How to Evaluate AI Agents: Benchmark Design](https://www.youtube.com/watch?v=_iVIugwpiUI&list=PLPRcF5HR02_U&index=3)
  - `Stanford CS329Z` - [Lec 13: LLM-as-a-Judge: How to Grade AI Agents](https://www.youtube.com/watch?v=J61-q-mk9y0&list=PLPRcF5HR02_U&index=1)
- **Reference & Supplementary（選讀）**:
  - `Book (Chip Huyen)` - Chapter 3: Evaluation Methodology & Chapter 4: Evaluate AI Systems（精讀評估指標矩陣與 AI Judge 偏差）
  - `Stanford CS329Z` - [Guest Lecture: Terminal-Bench: Evaluating AI Agents](https://www.youtube.com/watch?v=7GW-9ug2nvw&list=PLPRcF5HR02_U&index=6)
- 🎯 **架構思考重點**：如何建立 CI/CD 自動化評估流程，校準 LLM 評審員偏差（Verbosity / Position Bias）。
- 💬 **Jam 範例**：每次改 Prompt 都怕壞掉舊功能。你會怎麼建立像 CI 一樣的迴歸測試？測試集從哪來？由 LLM 當評審時怎麼確認評審可信？

#### 📌 Session 9: 最佳化：Prompt vs. 權重（微調／強化學習）
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 9: Optimizing AI Agents: Prompts vs. Weights (GEPA, GRPO)](https://www.youtube.com/watch?v=e_m99aR7_3Q&list=PLPRcF5HR02_U&index=7)
- **Reference & Supplementary（選讀）**:
  - `Book (Chip Huyen)` - Chapter 7: Finetuning（看何時該用微調即可）
  - `CMU 11-768` - [Lec 8: Supervised Fine Tuning](https://www.youtube.com/watch?v=O3HSU0AoILc&list=PLSN0qpDfUvTM&index=8)
- 🎯 **架構思考重點**：何時該靠 Prompt / RAG，何時該動權重（Fine-tuning / GRPO）？向業務端評估其投資報酬率（ROI）。
- 💬 **Jam 範例（角色扮演版）**：客戶說「我們想微調一個自己的模型」。你要問哪些問題，才能判斷該用 Prompt、RAG 還是微調？怎麼向主管算 ROI？

#### 📌 Session 10: 資料工程（Data for Agents）
- **Core Material（必看）**:
  - `Stanford CS329Z` - [Lec 10: What Data Do AI Agents Need?](https://www.youtube.com/watch?v=HbgZFwWj4vY&list=PLPRcF5HR02_U&index=5) & [Lec 11: Data Selection & Quality](https://www.youtube.com/watch?v=y2cwbmOy12U&list=PLPRcF5HR02_U&index=4)
- **Reference & Supplementary（選讀）**:
  - `Book (Chip Huyen)` - Chapter 8: Dataset Engineering（看資料收集難點即可）
- 🎯 **架構思考重點**：Agent 需要什麼資料？如何挑選資料與控管品質？資料收集的難點與成本。
- 💬 **Jam 範例**：客戶想拿過去的客服對話紀錄來改善 AI 客服。這些資料怎麼清理與去識別化？怎麼挑出好的樣本？誰來標註？怎麼判斷資料「夠好了」可以開始用？

---

### 【模組五：工程實踐、安全防護與系統交付】

#### 📌 Session 11: 垂直領域 Agent 實戰 — 軟體開發與沙盒實踐
- **Core Material（必看）**:
  - `CMU 11-768` - [Lec 6: Agents for Coding and Software Development](https://www.youtube.com/watch?v=1BWeH1oOM7k&list=PLSN0qpDfUvTM&index=6)
  - `CMU 11-768` - [Lec 14: Lessons from Building OpenHands](https://www.youtube.com/watch?v=VAzZkT68h2Q&list=PLSN0qpDfUvTM&index=14)
- **Reference & Supplementary（選讀）**:
  - `Stanford CS329Z` - Lec 18: Coding & Software Agents（SWE-agent、Claude Code、OpenHands 架構與 Scaffold 設計；影片連結待確認，課表見[課程官網](https://cs329z.stanford.edu/)）
  - 延伸：`CMU 11-768` - [Lec 7: Computer Use Agents](https://www.youtube.com/watch?v=jwGluLrrqjQ&list=PLSN0qpDfUvTM&index=7)（電腦操作類 Agent 同樣需要沙盒環境，可與 Jam 的隔離議題對照）
- 🎯 **架構思考重點**：開源專案（OpenHands）在 Docker 沙盒隔離、檔案系統安全操作與自動化 Debug 的實戰陷阱。
- 💬 **Jam 範例**：要讓 AI 在客戶環境執行 AI 產生的程式碼。沙盒怎麼隔離？網路、檔案、執行時間各限制到什麼程度？失敗後怎麼清理？

#### 📌 Session 12: 企業級安全防護、系統架構與交付總結
- **Core Material（必看）**:
  - `CMU 11-768` - [Lec 13: Agentic Safety](https://www.youtube.com/watch?v=Mbonnq-PUGM&list=PLSN0qpDfUvTM&index=13)
- **Reference & Supplementary（選讀）**:
  - 【安全防護】`Book (Chip Huyen)` - Chapter 5: Prompt Engineering 中的 Prompt 攻擊與防禦小節，以及 Chapter 10 的 Guardrails 小節
  - 【效能與成本】`Book (Chip Huyen)` - Chapter 9: Inference Optimization（重點看延遲／成本公式）
  - 【系統架構與交付】`Book (Chip Huyen)` - Chapter 10: AI Engineering Architecture and User Feedback（重點看整體微服務架構圖）

---

## 📝 GitHub Issue 交流範本（自由使用）

```markdown
### 讀書會 Session X 提問與想法交流

- **分享夥伴**：@username
- **參考章節**：[例如：Stanford CS329Z Lec 4]
- **討論切入點**：[ ] 工程架構思考  [ ] 業務／客戶導入評估

#### 想聊聊的背景與問題
（簡述你看到的技術點，以及在實作或概念上有什麼疑問）

#### 我的初步想法 / 過去 Web 開發經驗對照
（從前端、後端或既有系統角度出發，聊聊你覺得可能的做法或目前想不通的瓶頸）

#### AI 輔助心得（選填）
（這次用了什麼工具、怎麼問、哪裡好用或踩雷，歡迎貼上 Prompt 或工作流程）
```
