# Ali El-Sayed Ali

### Applied AI Engineer · Agentic AI · Enterprise RAG · MLOps & AI Reliability

Montreal, Québec, Canada · [LinkedIn](https://www.linkedin.com/in/ali-el-sayed-ali/) · [GitHub](https://github.com/Kaido3016)

I build **AI applications and production-oriented ML platforms**—from enterprise knowledge assistants and natural-language data access to cloud ML pipelines, computer vision services, and privacy engineering. My work spans the engineering lifecycle: architecture, data pipelines, model integration, evaluation, security controls, APIs, observability, and deployment.

I prioritize measurable behavior and transparent engineering evidence. I distinguish real organizational use, cloud deployment, local test results, synthetic benchmarks, and unfinished experiments rather than treating them as interchangeable.

---

## Engineering impact & evidence

- **250+ users** — QStock inventory intelligence platform used by Scouts Musulmans de Montréal.
- **10,000+ registered inventory items** — operational data managed by QStock.
- **Azure ML managed endpoint smoke-tested** — LakeHouse documents an Azure Databricks-to-Azure ML workflow, including 569 Unity Catalog feature rows and 114 batch predictions.
- **0.880 mAP50** — SafetyVision YOLO11s result on its documented held-out test set.
- **19 tests passed; 0.9859 ROC-AUC** — ModelOps Forge local run on a synthetic 4,000-row dataset.
- **2,387 requests; 0 failures at 100 simulated users** — Nexus fake-LLM platform load test; this measures platform overhead, not real LLM generation performance.

*Each result is scoped to the dataset, environment, and test conditions documented by its repository. Synthetic benchmark scores are not claims of real-world model performance.*

---

## Featured projects

### 1. [QStock — Enterprise Inventory Intelligence](https://github.com/Kaido3016/QStock-Enterprise-Inventory-Intelligence-Platform)

**Real organizational use · AI-assisted operations · Secure natural-language data access**

An inventory intelligence platform used by 250+ users and managing 10,000+ registered items. Its assistant translates natural-language questions into controlled database operations using intent routing, reusable query templates, LLM fallback, SQL validation, read-only execution, and grounded responses.

**Stack:** Python, FastAPI, PostgreSQL, React/TypeScript, LLM integration, SQL validation, authentication, CI/testing.

**Evidence:** the reported organizational usage and inventory scale are operational metrics. SQL execution success, semantic correctness, and safety are evaluated separately; test-suite pass rates should not be confused with business-answer accuracy.

### 2. [Nexus — Agentic Enterprise Knowledge & Analytics Platform](https://github.com/Kaido3016/Nexus)

**LangGraph · RAG + text-to-SQL · pgvector · Security · Observability**

An internal assistant that routes questions between policy-document retrieval and guarded read-only SQL. Includes page-level citations, Redis conversation memory, JWT authentication, response validation, tool boundaries, and deployable Kubernetes/AWS infrastructure definitions.

**Stack:** Python, FastAPI, LangGraph, PostgreSQL/pgvector, Redis, Ollama, Prometheus, Grafana, OpenTelemetry, Docker, Kubernetes, Helm, Terraform.

**Reported evaluation:** 16-question RAG set with faithfulness 0.689, answer relevancy 0.743, context precision 0.724, context recall 0.700, route accuracy 0.812, and citation accuracy 0.750. A fake-LLM load test reported 2,387 requests with zero failures at 100 simulated users (54.2 requests/s; p95 190 ms). Sample company data are synthetic; load figures are not real-model latency or a live production SLO.

### 3. [GoAnalyze — Enterprise Document Intelligence & Secure RAG](https://github.com/Kaido3016/GoAnalyze---Enterprise-Document-Intelligence-Secure-RAG-Platform)

**Document intelligence · Secure RAG · Multi-tenancy · Cloud-native deployment**

A document intelligence platform designed around ingestion, OCR/retrieval workflows, grounded analysis, tenant-aware access, auditability, and operational deployment foundations.

**Stack:** Python, FastAPI, document processing, embeddings/vector retrieval, PostgreSQL, Docker, Kubernetes, Helm, Terraform, CI.

**Engineering focus:** tenant isolation, RBAC/ABAC, migrations, observability, security controls, retrieval quality, and deployment readiness. Live provider quality, identity-provider integration, backup/recovery, and independent security validation must be judged against the current deployment evidence in the repository.

### 4. [LakeHouse — Azure Databricks to Azure Machine Learning](https://github.com/Kaido3016/LakeHouse)

**Azure MLOps · Governed data · MLflow · Managed model serving**

An end-to-end cloud ML workflow connecting governed feature engineering in Databricks/Unity Catalog with experiment tracking, model registration, quality-gated promotion, and Azure ML online inference. GitHub Actions uses OIDC for Azure authentication.

**Stack:** Azure Databricks, Unity Catalog, MLflow, Azure Machine Learning, Bicep, GitHub Actions, Python.

**Documented cloud evidence:** a successful Lakeflow run, 569 feature rows, 114 batch predictions, a registered model passing its quality gate, and an Azure ML managed endpoint with Entra authentication and a successful smoke test. The demonstration uses a built-in breast-cancer dataset and is not for clinical use.

### 5. [SafetyVision — Computer Vision Safety Monitoring](https://github.com/Kaido3016/SafetyVision)

**YOLO11 · Object detection · FastAPI · Alerting · Docker**

A computer-vision service that detects mask compliance, records detections, applies location-based alert rules, and exposes REST endpoints and a monitoring dashboard.

**Stack:** Python, YOLO11, PyTorch, FastAPI, SQLite, Streamlit, Docker Compose.

**Held-out test-set results reported in the repository:** YOLO11s achieved 0.880 mAP50 and 0.599 mAP50–95, compared with baseline YOLO11n at 0.819 and 0.561. Reported inference was about 10 ms on an RTX 4060 Laptop GPU and about 130 ms in a CPU Docker container. Dataset size is 853 images; the rare incorrect-mask class is small, so per-class results need cautious interpretation.

### 6. [MLOpsFlow — End-to-End News Classification Pipeline](https://github.com/Kaido3016/MLOpsFlow)

**MLOps · DVC · MLflow · CI/CD · Drift monitoring**

A reproducible AG News text-classification pipeline covering data validation, preprocessing, experiment tracking, model selection, quality gates, API serving, and drift monitoring.

**Stack:** Python, scikit-learn, Hugging Face Datasets, DVC, MLflow, FastAPI, Evidently AI, Docker, GitHub Actions.

**Reported repository evidence:** 71 automated tests and a model-promotion accuracy gate above 0.87. The gate is a configured threshold, not itself a measured test-set accuracy; consult the run artifacts for the actual score.

### 7. [DataGuard — Privacy & PII Engineering](https://github.com/Kaido3016/DataGuard)

**PII discovery · Privacy risk assessment · Explainable workflows**

A privacy automation platform for sensitive-data discovery, explainable risk assessment, Privacy Impact Assessment workflows, control mapping, and auditable evidence.

**Stack:** Python, FastAPI, PostgreSQL, deterministic detection, optional multilingual NER, automated tests.

**Engineering focus:** precision/recall/F1 evaluation on synthetic fixtures, privacy-aware processing, tenant boundaries, and traceable compliance workflows.

### 8. [MediQuery — Medical Report Intelligence](https://github.com/Kaido3016/MediQuery)

**Document AI · Structured extraction · Evidence preservation · Privacy**

A privacy-conscious application for processing text-based medical reports, extracting structured laboratory findings, preserving source evidence, and enforcing authenticated owner isolation.

**Stack:** Python, document/PDF processing, FastAPI, structured extraction, authentication, automated tests.

**Scope:** synthetic-data development; not a diagnostic system, clinically validated model, or medical device.

---

## Additional engineering projects

- **[ModelOps Forge](https://github.com/Kaido3016/ModelOps-Forge)** — offline model lifecycle reference: reproducible training, MLflow tracking, versioned registry, ROC-AUC quality gate, FastAPI serving, and PSI drift detection. Reported local run: 19 tests passed and 0.9859 ROC-AUC on a synthetic 4,000-row dataset; not a real-world performance claim.
- **[CodingResearchAgentAI](https://github.com/Kaido3016/CodingResearchAgentAI)** — source-backed developer research using a LangGraph workflow and a separate MCP-powered Firecrawl assistant; focuses on structured extraction and evidence verification.
- **[Gandalf](https://github.com/Kaido3016/Gandalf)** — multimodal assistant exploring LLM tool orchestration across voice, vision, and desktop workflows; an experimental project.
- **[DeepScene-AI](https://github.com/Kaido3016/DeepScene-AI)** — experimental generative-AI scene analysis and cinematic-content workflows; distinguish heuristic features from validated model inference.

---

## Technical skills

**AI & GenAI:** RAG, embeddings, vector search, agentic workflows, LangGraph, tool calling, MCP, NL-to-SQL, structured generation, document intelligence.

**Machine learning:** PyTorch, scikit-learn, XGBoost, YOLO, model training, experiment tracking, model registry, drift detection, computer vision, NLP.

**Evaluation & reliability:** Precision@K, Recall@K, MRR, faithfulness, citation accuracy, precision/recall/F1, ROC-AUC, mAP, regression testing, adversarial testing, error analysis, load testing.

**Backend & data:** Python, SQL, FastAPI, PostgreSQL, Redis, REST APIs, data pipelines, authentication, authorization, multi-tenancy.

**Cloud & MLOps:** Azure, Azure Databricks, Azure Machine Learning, Docker, Kubernetes, Helm, Terraform, MLflow, DVC, GitHub Actions, CI/CD, Prometheus, Grafana, OpenTelemetry.

---

## Engineering principles

1. **Measure the right thing:** separate model quality, retrieval quality, safety, latency, reliability, and business outcomes.
2. **Secure the whole workflow:** treat user input, retrieved content, and model output as untrusted; constrain tools and data access.
3. **Build beyond the notebook:** package APIs, tests, deployment configuration, observability, and rollback paths.
4. **Make results reproducible:** document datasets, splits, baselines, commands, and evaluation conditions.
5. **Be precise about readiness:** distinguish production use, cloud smoke tests, local tests, synthetic benchmarks, and roadmap items.

## Contact

- [LinkedIn](https://www.linkedin.com/in/ali-el-sayed-ali/)
- [GitHub repositories](https://github.com/Kaido3016?tab=repositories)

**Target roles:** Applied AI Engineer · AI Engineer · Agentic AI Engineer · ML Engineer · MLOps / AI Platform Engineer
