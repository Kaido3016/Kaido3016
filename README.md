# Ali El-Sayed Ali

### AI Engineer · Generative AI · RAG Systems · AI Evaluation & Reliability

Montreal, Québec, Canada · [LinkedIn](https://www.linkedin.com/in/ali-el-sayed-ali/) · [GitHub](https://github.com/Kaido3016)

I design and build **AI-enabled applications and engineering platforms**—from retrieval-augmented generation (RAG) and tool-using agents to natural-language data access, document intelligence, and privacy-aware systems. I focus on the complete lifecycle: architecture, evaluation, security boundaries, testing, observability, and deployment readiness.

My portfolio emphasizes systems that can be inspected and tested—not just prompts or notebooks. I document what is implemented, what has been tested locally, and what still requires validation in a live cloud environment.

---

## Selected impact

- **250+ users** — QStock inventory intelligence platform used by Scouts Musulmans de Montréal.
- **10,000+ registered items** — inventory domain handled by QStock, as documented in its repository.
- **211/211 tests passed** — local test evidence reported for the AWS GenAI chatbot engineering work; this is not evidence of a live AWS deployment.
- **108 tests** — reported across the GCP GenAI Platform application and MCP-related test suites; live Vertex AI behavior remains a separate verification step.

> Metrics are scoped to the project and verification context described. Test counts indicate test-suite results, not model accuracy or production service-level guarantees.

---

## Featured AI engineering projects

### 1. [QStock — Enterprise Inventory Intelligence Platform](https://github.com/Kaido3016/QStock-Enterprise-Inventory-Intelligence-Platform)

**Real-world application · Natural-language data access · Secure NL→SQL**

An inventory platform used by 250+ users, with 10,000+ registered items. Its AI assistant translates natural-language requests into controlled data operations using intent routing, reusable query templates, an LLM fallback for harder requests, SQL validation, read-only execution, and grounded answers.

**Engineering focus:** Python, FastAPI, PostgreSQL, React/TypeScript, model-provider abstraction, authorization, SQL safety, regression tests, and CI.

### 2. [AzureBot — Enterprise RAG Engineering Platform](https://github.com/Kaido3016/AzureBot)

**Azure AI · Evidence-grounded answers · Evaluation · Security**

An enterprise-oriented RAG platform built around Azure AI Search and Azure OpenAI, with identity-aware retrieval, authorization filters, citation-first generation, insufficient-evidence behavior, prompt-injection defenses, and observability.

**Engineering focus:** retrieval evaluation (Precision@K, Recall@K, MRR), groundedness, citation correctness, authorization-leakage tests, and statistically informed comparison utilities.

*Attribution note: this repository builds on Microsoft's azure-search-openai-demo; upstream attribution and licensing are retained. See the repository for the distinction between upstream components and portfolio engineering work.*

### 3. [GCP GenAI Platform — Vertex AI RAG & Agentic AI](https://github.com/Kaido3016/gcp-genai-platform)

**Gemini · RAG · Agent tools · MCP**

A modular FastAPI platform with a provider abstraction, document ingestion and chunking, embedding-based retrieval, grounded answers with citations, structured outputs, and a bounded tool-calling agent. Includes a real, explicitly scoped JSON-RPC-over-stdio MCP client/server implementation.

**Engineering focus:** retrieval and answer evaluation, schema validation, tool authorization, execution limits, prompt-injection defenses, reproducible tests, and Cloud Run-oriented architecture.

**Verification boundary:** local/mock tests do not substitute for live Vertex AI, managed vector-search, or cloud-deployment validation.

### 4. [GoAnalyze — Enterprise Document Intelligence & Secure RAG](https://github.com/Kaido3016/GoAnalyze---Enterprise-Document-Intelligence-Secure-RAG-Platform)

**Document intelligence · Multi-tenancy · Cloud-native engineering**

A security-first document intelligence platform combining ingestion, semantic retrieval, LLM-assisted analysis, tenant-aware authorization, audit trails, and operational foundations.

**Engineering focus:** RAG pipeline design, RBAC/ABAC boundaries, tenant isolation, Docker, Kubernetes/Helm, Terraform, migrations, observability, and CI quality gates.

### 5. [MediQuery — Privacy-Conscious Medical Report Intelligence](https://github.com/Kaido3016/MediQuery)

**Document AI · Structured extraction · Evidence-first workflows**

A platform for organizing text-based medical PDF reports, extracting structured laboratory findings, preserving page-level evidence, and enforcing authenticated owner isolation.

**Engineering focus:** secure document handling, owner-scoped access, validation, privacy-conscious telemetry, test automation, and synthetic-data-only development. It is not a diagnostic system or a clinically validated medical device.

### 6. [DataGuard Québec — Privacy & PII Engineering](https://github.com/Kaido3016/DataGuard)

**PII discovery · Explainable risk · Privacy workflows**

A privacy automation foundation for sensitive-information discovery, explainable risk assessment, Privacy Impact Assessment workflows, control mapping, tenant-aware boundaries, and auditable evidence.

**Engineering focus:** deterministic detection, optional multilingual NER, precision/recall/F1 evaluation on synthetic fixtures, FastAPI, PostgreSQL, and automated tests.

### 7. [Gandalf — Multimodal AI Agent](https://github.com/Kaido3016/Gandalf)

**LLM agents · Voice · Vision · Desktop automation**

A modular Python assistant exploring the connection between language-model reasoning and real-world tools, including speech, vision endpoints, image generation, and desktop workflows.

**Engineering focus:** provider boundaries, tool orchestration, bounded requests, safer process launching, concurrency, and automated quality checks.

### 8. [CodingResearchAgentAI — Research Agents with LangGraph, LangChain & MCP](https://github.com/Kaido3016/CodingResearchAgentAI)

**Agentic research · Web evidence · Structured outputs**

A developer-research project with two entry points: a LangGraph workflow for source-backed research and a separate MCP-powered Firecrawl assistant.

**Engineering focus:** evidence-aware extraction, source-excerpt checks, structured attributes, bounded input/history, failure handling, and automated tests. Retrieved web content remains untrusted and recommendations require source verification.

### 9. [DeepScene-AI — Generative AI for Scene Analysis](https://github.com/Kaido3016/DeepScene-AI)

**Generative AI · Scene workflows · Model evaluation**

An experimental application for scene analysis and cinematic-content workflows, with ongoing work around real model inference, image-generation validation, evaluation fixtures, and secure deployment.

**Engineering focus:** distinguish heuristic behavior from trained-model inference, test image generation on accessible models/hardware, and expand evaluation beyond small labeled fixtures.

### Additional project

- [AWS GenAI LLM Chatbot](https://github.com/Kaido3016/aws-genai-llm-chatbot) — AWS-oriented RAG platform with evaluation tooling, prompt-injection/RAG-poisoning defenses, citation handling, AI observability, upload validation, and security automation. The repository is based on the AWS sample; see its audit and attribution documents. Local tests are not a claim of live AWS deployment.

---

## New projects — MLOps, cloud ML & computer vision

### [LakeHouse — Azure Databricks to Azure ML](https://github.com/Kaido3016/LakeHouse)

**Azure MLOps · Governed data · Model registry · Managed serving**

An end-to-end Azure reference implementation separating governed feature engineering in Databricks/Unity Catalog from MLflow experiment tracking, Azure ML model registration, quality-gated promotion, and managed online inference. GitHub Actions uses OIDC for Azure authentication.

**Verified deployment evidence (6 August 2026):** the repository documents a successful Databricks Lakeflow run, 569 Unity Catalog feature rows, 114 batch predictions, a registered model passing its quality gate, and an Azure ML managed endpoint with Entra authentication and a successful smoke test. The classifier uses the built-in breast-cancer demonstration dataset and is not for clinical use.

**Engineering focus:** Azure Databricks, Unity Catalog, MLflow, Azure Machine Learning, Bicep, GitHub Actions OIDC, model governance, blue/green deployment, and drift monitoring.

### [Nexus — Production-Oriented Agentic AI Platform](https://github.com/Kaido3016/Nexus)

**LangGraph · RAG + text-to-SQL · pgvector · Kubernetes · AWS-ready**

An internal knowledge and analytics assistant that routes questions between policy-document RAG and guarded read-only SQL, with Redis conversation memory, JWT authentication, response validation, citations, and end-to-end observability.

**Reported evaluation and load-test evidence:** on a 16-question RAG evaluation, faithfulness 0.689, answer relevancy 0.743, context precision 0.724, context recall 0.700, route accuracy 0.812, and citation accuracy 0.750. A fake-LLM platform load test reported 2,387 requests with zero failures at 100 simulated users (54.2 requests/s; p95 190 ms). These load numbers measure platform overhead—not real-model generation latency—and the sample company/data are synthetic.

**Engineering focus:** LangGraph, FastAPI, PostgreSQL/pgvector, guarded SQL, Redis, Prometheus, Grafana, OpenTelemetry, Docker, Kubernetes, Helm, Terraform, and CI evaluation gates.

### [SafetyVision — Computer Vision Safety Monitoring API](https://github.com/Kaido3016/SafetyVision)

**YOLO11 · Object detection · FastAPI · Alerting · Docker**

A computer-vision service that detects mask compliance, persists detections, applies location-based alert rules, and exposes a dashboard and REST API.

**Held-out test-set results reported in the repository:** YOLO11s achieved **0.880 mAP50** and **0.599 mAP50–95**, compared with baseline YOLO11n at 0.819 and 0.561 respectively. Reported inference was about 10 ms on an RTX 4060 Laptop GPU and about 130 ms in a CPU Docker container. The dataset contains 853 images; the rare incorrect-mask class is small, so its results require cautious interpretation.

**Engineering focus:** dataset cleaning, leakage-aware splitting, controlled ablations, per-class error analysis, model serving, persistence, alerting, and containerization.

### [VisionScale — Image Classification as an ML Service](https://github.com/Kaido3016/VisionScale)

**PyTorch · ResNet18 · TorchScript · FastAPI · React**

An image-classification service organized around the ML lifecycle: training, model export, API inference, web UI, containerization, CI/CD, and monitoring. The README describes ImageNet-1K classification, Grad-CAM explainability, batch prediction, and asynchronous jobs.

**Metric discipline:** the README specifies a sub-200 ms p50 CPU-inference target; treat this as a target, not a measured result, unless a reproducible benchmark is published. Add the actual test-set accuracy and deployment evidence before presenting performance claims.

### [MLOpsFlow — News Classification Pipeline](https://github.com/Kaido3016/MLOpsFlow)

**scikit-learn · Hugging Face AG News · DVC · MLflow · FastAPI · Evidently**

A text-classification lifecycle covering dataset validation, reproducible splits, experiment tracking, model selection, API serving, drift monitoring, Docker, and GitHub Actions. The README reports 71 automated tests and an accuracy quality gate above 0.87; publish the measured held-out score and CI run link alongside those claims.

### [ModelOps Forge — Model Lifecycle & Drift Monitoring](https://github.com/Kaido3016/ModelOps-Forge)

**scikit-learn · XGBoost · MLflow · FastAPI · PSI · Docker**

A compact offline pipeline for reproducible training, experiment tracking, immutable model versions, quality-gated registration, API serving, and PSI drift detection.

**Reported local results:** 19 tests passed; ROC-AUC 0.9859 on a 4,000-row synthetic dataset (3,200 train / 800 test). This demonstrates pipeline behavior on synthetic data, not expected performance on a production dataset.

> **Repository provenance check:** some of these new repository READMEs still contain upstream clone URLs, badges, or author metadata naming other GitHub accounts. Before describing every component as independently authored, verify the original sources, preserve required licenses/attribution, and distinguish your own modifications from inherited code.

---

## Technical toolkit

**Languages & APIs:** Python · SQL · TypeScript · FastAPI · REST APIs

**LLMs & GenAI:** RAG · embeddings · vector retrieval · prompt design · structured outputs · tool calling · agent workflows · MCP · NL→SQL

**Evaluation & reliability:** Precision@K · Recall@K · MRR · groundedness · citation correctness · precision/recall/F1 · regression testing · adversarial testing · statistical comparison · error analysis

**Data & application engineering:** PostgreSQL · document processing · authentication · authorization · multi-tenancy · audit trails

**Cloud & delivery:** Azure AI · Azure OpenAI · Google Cloud / Vertex AI · AWS / Bedrock-oriented systems · Docker · Kubernetes · Terraform · GitHub Actions · CI/CD · observability

---

## How I engineer AI systems

1. **Define the task and failure modes** before choosing a model or architecture.
2. **Build measurable workflows** with explicit datasets, reference expectations, and separate retrieval, answer-quality, safety, latency, and cost signals.
3. **Treat model output and retrieved content as untrusted**; validate structured data and constrain tools and data access.
4. **Test the application around the model**—authorization, malformed inputs, failure paths, citations, and regression behavior.
5. **Report evidence honestly**, distinguishing local tests, synthetic evaluations, live-model results, and production deployment verification.

## Contact

- [LinkedIn](https://www.linkedin.com/in/ali-el-sayed-ali/)
- [GitHub repositories](https://github.com/Kaido3016?tab=repositories)

**Focus:** AI Engineer · Applied AI · Generative AI / RAG · AI Platform Engineering · LLM Evaluation & Reliability
