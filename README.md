# Tejas Vaidya

**AI/ML Engineer · M.S. Data Science & Analytics @ Georgia State University (Dec 2026)**

I build production ML and LLM systems, and the controls that make them safe to ship: evaluation, model governance, and drift monitoring.

- **Graduate Research Assistant, GSU Institute for Insight:** built a multi-agent RAG pipeline and an LLM-as-Judge evaluation framework for client Truist Financial's enterprise AI chatbot (AWS Bedrock).
- **Research Scientist, Shepherd Center (Aug 2026 to present):** clinical outcomes analysis for brain injury rehabilitation.

Open to **Data Science and AI/ML Engineering** full-time roles in the United States.

---

## What I'm building now

- **[ModelGuard](https://github.com/Tejasvaidya10/modelguard):** a policy-as-code release gate that decides whether an ML model may go to production, modeled on bank model risk controls (SR 11-7 style). ModelGuard splits the data by time, trains on the owner's code, computes every metric itself on a holdout the owner never sees, and lets OPA policies allow or deny the release. Fail-closed, with a hash-chained audit log in git.
- **[SentryNet](https://github.com/Tejasvaidya10/SentryNet):** transaction fraud detection on IEEE-CIS. XGBoost with graph-based shared-attribute features and concept drift monitoring (PSI/KS). It is ModelGuard's reference model: AUC 0.887, gated on every merge.

---

## Selected projects

| Project | What it does | Stack |
|---|---|---|
| [**ModelGuard**](https://github.com/Tejasvaidya10/modelguard) | ML model release gate: manifest, independent validation, OPA policies per risk tier, validation report, audit log. Reusable GitHub Actions workflow. | Python, OPA/Rego, MLflow, GitHub Actions, Docker |
| [**SentryNet**](https://github.com/Tejasvaidya10/SentryNet) | Fraud detection with graph features and drift monitoring, gated by ModelGuard in CI. | Python, XGBoost, graph features, MLflow, uv |
| [**ARIA**](https://github.com/Tejasvaidya10/ARIA) · [live demo ↗](https://aria-pi-blond.vercel.app) | GenAI underwriting assistant: PDF → custom NER → XGBoost + SHAP → FAISS retrieval → Claude tool-use synthesis. 4 microservices, 81 tests. | FastAPI, spaCy, XGBoost, SHAP, FAISS, Claude, React, Docker |
| [**VoxVerity**](https://github.com/Tejasvaidya10/VoxVerity) | Audio deepfake detection research: measures the benchmark-to-real-world gap, diagnoses the failure with LLM-based explainability, and reports a pre-registered fix with an honest negative result. | PyTorch, wav2vec2, FastAPI, Claude |
| [**LapLens**](https://github.com/Tejasvaidya10/laplens) | F1 telemetry analytics: lap comparisons, sector analysis, and tire strategy across a race weekend. | React, FastAPI, FastF1, Oracle Cloud, Cloudflare Pages |
| [**MedSift AI**](https://github.com/Tejasvaidya10/MedSift-Ai) *(Hacklytics 2026)* | Privacy-first healthcare conversation intelligence: audio in, SOAP notes, risk score and trial matches out. Fully local, zero cloud APIs. | FastAPI, Whisper, Presidio, Ollama (LLaMA 3.1), Streamlit |
| [**SparkPath**](https://github.com/Tejasvaidya10/spark) *(3rd place, AI for Good hackathon)* | AI-powered youth career discovery: personalized pathways, mentorship matching, wellness tracking. | React, Node.js, AWS Bedrock, DynamoDB, Socket.io |

---

## Certifications

- Microsoft Certified: Machine Learning Operations Engineer Associate (2026)
- Oracle Cloud Data Science Professional

---

## Tech I work with

- **LLMs & GenAI:** RAG pipelines, AWS Bedrock, Claude API, LLM-as-Judge evaluation, embeddings, FAISS
- **ML & Deep Learning:** PyTorch, TensorFlow, scikit-learn, XGBoost, SHAP, ensemble methods, GAMs
- **MLOps & Governance:** MLflow, OPA/Rego, GitHub Actions (CI/CD), Docker, Azure ML, drift monitoring (PSI/KS)
- **Data & Backend:** Python (pandas, NumPy), SQL (MySQL, PostgreSQL), FastAPI, R, uv
- **Cloud:** AWS, Azure, Oracle Cloud
- **Viz:** Tableau, Power BI, matplotlib, Plotly

---

## Connect

- **LinkedIn:** [in/tejasvaidya1903](https://www.linkedin.com/in/tejasvaidya1903/)
- **Email:** vaidyatejas02@gmail.com
- **Portfolio:** [tejas-portfolio-10.vercel.app](https://tejas-portfolio-10.vercel.app)

---

> *"Somewhere, something incredible is waiting to be known."* (Carl Sagan)
