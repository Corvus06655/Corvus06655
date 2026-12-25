# Mayank Srivastava

**Software Engineer Intern at Eyroviz Technologies**  
**Former AI/ML Intern at Patanjali** · Bharuwa Solutions Pvt. Ltd.

I build Python APIs and computer vision systems for live video. At Eyroviz, I help cameras reconnect after outages and give operators a way to search recorded footage.

I started in data analytics and moved into machine learning at Patanjali, where I forecast product demand for the week ahead. In my generative AI projects, I build search tools that trace answers to the exact pages and passages that support them.

**B.Tech CSE (Data Science)** · KCC Institute of Technology & Management, AKTU · Expected June 2027  
Greater Noida, India · [LinkedIn](https://www.linkedin.com/in/mayank-srivastava-076020215) · [Email](mailto:im.mayanks57@gmail.com)

[Technical skills](#technical-skills) · [Experience](#experience) · [Selected projects](#selected-projects)

## Technical skills

**Languages and web**  
Python, SQL, TypeScript, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, React

**Machine learning**  
PyTorch, scikit-learn, XGBoost, CatBoost, time-series forecasting, model evaluation

**Computer vision and video**  
OpenCV, YOLO, ByteTrack, YuNet, SFace, AuraFace, RTSP, ONVIF, FFmpeg, HLS

**Retrieval-augmented generation (RAG)**  
Embeddings, ChromaDB, hybrid vector and BM25 search, reciprocal rank fusion (RRF), reranking, parent-child retrieval, metadata filtering, RAG evaluation

**Generative AI and LLMs**  
Prompt engineering, structured outputs, streaming, Ollama, LoRA/QLoRA, guardrails, LLM evaluation

**AI agents**  
LangChain tools and agents, LCEL, LangGraph checkpointing, tool calling, memory, MCP, multi-agent systems

**Data and analytics**  
pandas, NumPy, Power BI, DAX, Power Query, Jupyter, Matplotlib, Seaborn

**Development and testing**  
Git, Docker, pytest, GitHub Actions, Streamlit, PyMuPDF

## Experience

**Eyroviz Technologies** · Software Engineer Intern · Nov 2026 – present

- Added IP camera discovery, onboarding, scheduled recording and automatic stream reconnection to Intelligent-VMS.
- Built visitor logs, alerts and analytics for a multi-camera visitor management system.

**Patanjali (Bharuwa Solutions Pvt. Ltd.)** · AI/ML Intern · Sep – Nov 2026

- Built a Python pipeline that turned daily FMCG sales into seven-day demand forecasts and reorder suggestions for planners.
- Compared model predictions with a baseline on a later period of sales data using MAE, RMSE and R².

**Auspify Technologies** · Data Analysis Using Python Intern · Aug – Sep 2026

Built a four-page Power BI report for Olist. I wrote DAX measures for on-time delivery (93.2%), average delivery time (12.1 days) and repeat customer rate (3.1%). [Dashboard preview](https://github.com/Corvus06655/Olist-Ecommerce-Analytics#dashboard-preview)

**Skillfied Mentor** · Data Analytics Intern · Jun – Jul 2026

Analyzed 41,188 bank marketing records. The term deposit subscription rate was 12.45% for customers contacted once or twice and 3.11% for those contacted 11 or more times. [Notebook](https://github.com/Corvus06655/bank-marketing-campaign-analytics/blob/main/notebooks/Bank_Marketing_Campaign_Analysis.ipynb) · [SQL queries](https://github.com/Corvus06655/bank-marketing-campaign-analytics/blob/main/sql/bank_marketing_analysis.sql)

## Selected projects

### [EvidenceAtlas](https://github.com/Corvus06655/evidenceatlas) · Research with source citations

I used LangGraph to route questions to web search, PDF retrieval or both. ChromaDB retrieves passages, and the answer cites page numbers and passage IDs. Rule-based checks flag conflicting or insufficient evidence.

**231 tests passed** with mocked providers on Python 3.11 and 3.12.  
[Architecture](https://github.com/Corvus06655/evidenceatlas#architecture) · [End-to-end tests](https://github.com/Corvus06655/evidenceatlas/blob/main/tests/test_end_to_end.py) · [CI results](https://github.com/Corvus06655/evidenceatlas/actions/runs/51827631239)

### Interactive demos

**[ApiPulse](https://github.com/Corvus06655/ApiPulse-API-Monitoring-Observability-Dashboard) · API monitoring**  
I built a FastAPI service that checks endpoints every minute and a React dashboard for reviewing failures. In the sample dashboard, select **Checkout** to see two HTTP 503 responses and the recovery that follows.  
[Open ApiPulse](https://apipulse-api-monitoring-observability.onrender.com) · [API routes](https://github.com/Corvus06655/ApiPulse-API-Monitoring-Observability-Dashboard#api-routes)

**[Stockwise](https://github.com/Corvus06655/inventory-ml-engineering) · Inventory and invoice checks**  
I combined a freight cost model with invoice review rules. Choose **Try a workflow** to compare a sample invoice with its purchase order or explore low stock.  
[Open Stockwise](https://stockwise-react-dashboard.onrender.com/) · [How the demo works](https://github.com/Corvus06655/inventory-ml-engineering#try-a-workflow)

### Computer vision

**[TrafficVision AI](https://github.com/Corvus06655/trafficvision-ai)** tracks vehicles with YOLO and ByteTrack, estimates traffic density and exports annotated video. The local dashboard includes a simulated example that runs without an upload.  
[Tracking code](https://github.com/Corvus06655/trafficvision-ai/blob/main/backend/detector.py) · [Run the sample](https://github.com/Corvus06655/trafficvision-ai#try-the-dashboard-without-a-video)

**My work at Eyroviz**

- **Intelligent-VMS** — Implemented object detection, tracking, event monitoring, searchable playback and role-based access.
- **Face recognition and visitor management (FRS)** — Integrated YuNet, SFace and AuraFace to detect and recognize faces across multiple camera feeds.

### Forecasting and classification

- **[FMCG demand forecasting](https://github.com/Corvus06655/fmcg-demand-forecasting-replenishment)** — Compared XGBoost and CatBoost with a 30-day sales baseline. [Forecasting notebook](https://github.com/Corvus06655/fmcg-demand-forecasting-replenishment/blob/main/notebooks/demand_forecasting.ipynb)
- **[Telecom churn](https://github.com/Corvus06655/telecom-customer-churn-ml-analytics)** — Built a FastAPI prediction service around a logistic regression benchmark with a stratified train/test split. [API guide](https://github.com/Corvus06655/telecom-customer-churn-ml-analytics#fastapi-prediction-service)

[All repositories](https://github.com/Corvus06655?tab=repositories)
