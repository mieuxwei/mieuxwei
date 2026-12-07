# Hi, I'm Xander 👋

### AI Research & Systems Builder | Artificial Intelligence Graduate-School Applicant

我目前就讀於國立臺北科技大學工業工程與管理系，關注如何將人工智慧應用於可驗證、可重現且具明確使用邊界的實際問題。

I am a B.S. candidate in Industrial Engineering and Management at National Taipei University of Technology. My work focuses on practical AI systems supported by reproducible evaluation, traceable evidence, and clearly stated limitations.

## 🔍 Research Interests

我的研究主軸是「複核即標註」：模型換到新場域後，如何用有限的人工複核同時攔下錯誤、找出標錯的資料，再把複核結果拿來改進模型。

My research direction is *review-as-labeling*: after a vision model moves to a new site, how to spend a limited human-review budget so that it both catches errors and produces labels for adaptation.

- Reliability of visual recognition under domain shift
- Calibration, uncertainty estimation, and selective prediction
- Human-in-the-loop review and label-noise auditing
- Label-efficient domain adaptation

## 🚀 代表性 AI 研究與實作 | Selected AI Projects

### 🅿️ [Cross-Domain Parking Occupancy Detection](https://github.com/mieuxwei/parking-occupancy-detection)

針對已裁切的單一停車格影像進行 `EMPTY` / `OCCUPIED` 分類，研究 CNRPark+EXT 到 PKLot 的跨場域落差、轉移學習與模型穩健性；此作品不負責從完整停車場畫面定位車位。

- **Methods:** transfer learning, domain adaptation, grouped splits, error analysis, precommitted evaluation
- **Evidence:** selected V2-A achieved occupied F1 `0.998912` on a separate 154,669-image fresh-final set
- **Post-freeze analysis (2026-12):** on 358,327 reserved images, reviewing the least-confident 1% catches 61.6% of errors; the 24 most confident errors all turned out to be dataset label errors ([details](https://github.com/mieuxwei/parking-occupancy-detection/blob/main/docs/PRELIMINARY_REVIEW_ANALYSIS.md))
- **Stack:** Python, PyTorch, torchvision, OpenCV, Streamlit
- [Public Demo](https://parking-occupancy-detection-hk9l6wzyvtkrqjr6tkvftc.streamlit.app/) · [Research Summary](https://github.com/mieuxwei/parking-occupancy-detection/blob/main/docs/FINAL_RESEARCH_SUMMARY.md)

### 🚲 [YouBike Demand Prediction](https://github.com/mieuxwei/youbike-demand-prediction)

研究站點每小時的轉乘借車需求、30／60 分鐘後的可用車數，以及固定假設下的靜態調度模擬。保留沒有勝出的模型結果，不把模擬改善當成營運收益。

- **Methods:** chronological splits, past-only features, independent seven-day validation, LSTM comparison, MILP vs greedy simulation
- **Evidence:** 30m HGB did not beat persistence (MAE 1.981 vs 1.950), so persistence was kept; 60m HGB lowered MAE by 1.71% on 1,783 stations; Track A holdout MAE `1.575`
- **Stack:** Python, pandas, scikit-learn, XGBoost, PyTorch, SciPy (HiGHS MILP), React, Cloudflare Workers and D1
- [Model Card](https://github.com/mieuxwei/youbike-demand-prediction/blob/main/docs/MODEL_CARD.md) · [Project Overview](https://github.com/mieuxwei/youbike-demand-prediction/blob/main/docs/PROJECT_OVERVIEW_STATUS_AND_TECHNOLOGY.md)

### 🗓️ [ShiftMate Web](https://github.com/mieuxwei/shiftmate-web)

為輪班工作者設計的班表與工時輔助系統，整合需人工覆核的班表辨識、確定性工時／薪資試算，以及具頁碼引用和衝突拒答的 RAG。

- **Methods:** human-in-the-loop review, deterministic calculation, RAG evaluation, citation and refusal
- **Engineering:** forced PostgreSQL RLS, owner-scoped read-only MCP tools, versioned evaluation fixtures
- **Stack:** React, TypeScript, FastAPI, PostgreSQL, pgvector, LangGraph, Google Cloud Run
- [Interactive Demo](https://shiftmate-web-fucvnupudq-de.a.run.app/#demo) · [Evaluation Report](https://github.com/mieuxwei/shiftmate-web/blob/main/evals/reports/summary.md) · [Demo Video](https://github.com/mieuxwei/shiftmate-web/releases/download/v1.0.0/shiftmate-demo.mp4)

### 📈 [Financial AI Assistant](https://github.com/mieuxwei/financial-ai-assistant)

以台股歷史資料研究次一交易日的「相對波動異常」排序，而非預測股價漲跌或提供投資建議。此作品結合時間序列驗證、金融 NLP、資料 lineage 與受控的公開 Demo。

- **Methods:** rolling-origin evaluation, fold-local preprocessing, Ridge, HistGradientBoosting, financial NLP
- **Evidence:** 20,637 historical out-of-sample rows across seven outer periods; Ridge mean Spearman `0.1940`
- **Stack:** Python, scikit-learn, FastAPI, PostgreSQL, Streamlit, Pytest
- [Public Demo](https://mieuxwei-f6rbk4pvtvxs3rsh3k2zmn.streamlit.app/) · [Architecture](https://github.com/mieuxwei/financial-ai-assistant/blob/main/docs/architecture.md)

### 🐹 天竺鼠體重房 Guinea Pig Weigh Room

我每天使用的 iOS App：為 20 多隻天竺鼠秤重並辨識身分。模型有把握才自動記錄，沒把握就讓我從候選中選，選定的照片成為新的訓練資料。App 程式未公開，只公開唯讀的體重網頁。

- [Public read-only page](https://mieuxwei.github.io/guinea-pig-scale/)

## 🛠️ Technical Toolkit

- **Programming & Data:** Python, TypeScript, SQL, pandas, NumPy
- **AI & Evaluation:** scikit-learn, PyTorch, XGBoost, time-series validation, computer vision, NLP, RAG evaluation
- **Backend & Data Systems:** FastAPI, SQLAlchemy, PostgreSQL, pgvector, Cloudflare Workers, D1
- **Frontend & Demonstration:** React, Vite, Streamlit
- **Engineering:** Git, GitHub Actions, Pytest, Vitest, model and data artifact tracking

## 📜 Certifications

- **Microsoft Certified: Azure AI Fundamentals** — Exam AI-901
- **Google Data Analytics Professional Certificate**
- **Google UX Design Professional Certificate**

## 🎯 Current Goal

申請人工智慧相關研究所，把 Parking 與天竺鼠體重房裡遇到的問題，發展成關於跨場域可信度與人工複核的研究。

I am preparing for graduate study in artificial intelligence, with the goal of turning practical project experience into rigorous, reproducible research.
