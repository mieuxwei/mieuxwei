# Hi, I'm Xander 👋

### AI Research & Systems Builder | Artificial Intelligence Graduate-School Applicant

我目前就讀於國立臺北科技大學工業工程與管理系，關注如何將人工智慧應用於可驗證、可重現且具明確使用邊界的實際問題。

I am a B.S. candidate in Industrial Engineering and Management at National Taipei University of Technology. My work focuses on practical AI systems supported by reproducible evaluation, traceable evidence, and clearly stated limitations.

## 🔍 Research Interests

- Trustworthy and Responsible AI
- Generative AI, Retrieval-Augmented Generation, and AI Agents
- Machine Learning, Deep Learning, and Model Evaluation
- Time-Series Analysis and Forecasting
- Computer Vision, Transfer Learning, and Domain Adaptation
- Natural Language Processing and Financial Technology
- Human-AI Collaboration and Human-Centered AI
- Intelligent Transportation and Urban Computing
- Reproducible AI Systems, Data Engineering, and Model Deployment

## 🚀 代表性 AI 研究與實作 | Selected AI Projects

### 📈 [Financial AI Assistant](https://github.com/mieuxwei/financial-ai-assistant)

以台股歷史資料研究次一交易日的「相對波動異常」排序，而非預測股價漲跌或提供投資建議。此作品結合時間序列驗證、金融 NLP、資料 lineage 與受控的公開 Demo。

- **Methods:** rolling-origin evaluation, fold-local preprocessing, Ridge, HistGradientBoosting, financial NLP
- **Evidence:** 20,637 historical out-of-sample rows across seven outer periods; Ridge mean Spearman `0.1940`
- **Stack:** Python, scikit-learn, FastAPI, PostgreSQL, Streamlit, Pytest
- [Public Demo](https://mieuxwei-f6rbk4pvtvxs3rsh3k2zmn.streamlit.app/) · [Architecture](https://github.com/mieuxwei/financial-ai-assistant/blob/main/docs/architecture.md)

### 🅿️ [Cross-Domain Parking Occupancy Detection](https://github.com/mieuxwei/parking-occupancy-detection)

針對已裁切的單一停車格影像進行 `EMPTY` / `OCCUPIED` 分類，研究 CNRPark+EXT 到 PKLot 的跨場域落差、轉移學習與模型穩健性；此作品不負責從完整停車場畫面定位車位。

- **Methods:** transfer learning, domain adaptation, grouped splits, error analysis, precommitted evaluation
- **Evidence:** selected V2-A achieved occupied F1 `0.998912` on a separate 154,669-image fresh-final set
- **Stack:** Python, PyTorch, torchvision, OpenCV, Streamlit
- [Public Demo](https://parking-occupancy-detection-hk9l6wzyvtkrqjr6tkvftc.streamlit.app/) · [Research Summary](https://github.com/mieuxwei/parking-occupancy-detection/blob/main/docs/FINAL_RESEARCH_SUMMARY.md)

### 🗓️ [ShiftMate Web](https://github.com/mieuxwei/shiftmate-web)

為輪班工作者設計的班表與工時輔助系統，整合需人工覆核的班表辨識、確定性工時／薪資試算，以及具頁碼引用和衝突拒答的 RAG。

- **Methods:** human-in-the-loop review, deterministic calculation, RAG evaluation, citation and refusal
- **Engineering:** forced PostgreSQL RLS, owner-scoped read-only MCP tools, versioned evaluation fixtures
- **Stack:** React, TypeScript, FastAPI, PostgreSQL, pgvector, LangGraph, Google Cloud Run
- [Interactive Demo](https://shiftmate-web-fucvnupudq-de.a.run.app/#demo) · [Evaluation Report](https://github.com/mieuxwei/shiftmate-web/blob/main/evals/reports/summary.md) · [Demo Video](https://github.com/mieuxwei/shiftmate-web/releases/download/v1.0.0/shiftmate-demo.mp4)

### 🚲 [YouBike Demand Prediction](https://github.com/mieuxwei/youbike-demand-prediction)

以官方轉乘相關旅次建立高需求 YouBike 站點的每小時借車需求模型，並另行建立即時站點庫存資料管線。調度最佳化為後續規劃，尚未實作或作為現有成果。

- **Methods:** chronological splits, lag and rolling features, rolling-origin validation, feature ablation
- **Evidence:** 7,388,479 official trip records; HGB December holdout MAE `1.575`, R² `0.794`
- **Stack:** Python, pandas, scikit-learn, XGBoost, React, Cloudflare Workers and D1
- [Model Card](https://github.com/mieuxwei/youbike-demand-prediction/blob/main/docs/MODEL_CARD.md) · [Research Summary](https://github.com/mieuxwei/youbike-demand-prediction/blob/main/docs/STAGE_13_TRACK_A_RESEARCH_SUMMARY.md)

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

持續強化機器學習、生成式 AI 與可信任 AI 的研究能力，並申請人工智慧相關研究所，將現有實作經驗延伸為更嚴謹的研究問題。

I am preparing for graduate study in artificial intelligence, with the goal of turning practical project experience into rigorous, reproducible research.
