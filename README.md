<div align="center">

# Vineet Kukreti

**AI/ML Engineer · LLM & GenAI · Healthcare AI**

[![Website](https://img.shields.io/badge/vineetkukreti.in-000000?style=flat&logo=safari&logoColor=white)](https://www.vineetkukreti.in/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/vineetkukretii)
[![Kaggle](https://img.shields.io/badge/Kaggle_Expert-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/vineetkukreti)
[![LeetCode](https://img.shields.io/badge/LeetCode_300+-FFA116?style=flat&logo=leetcode&logoColor=black)](https://leetcode.com/u/hereisvineet/)
[![Email](https://img.shields.io/badge/vineetkukreti34@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:vineetkukreti34@gmail.com)
[![Location](https://img.shields.io/badge/Gurugram,_India-FF6B35?style=flat&logo=googlemaps&logoColor=white)](#)

</div>

---

### About

AI/ML Engineer with **3+ years shipping production GenAI in healthcare**. My clinical AI is live in **30 hospitals** — AI medical scribing in **85+ languages** (12,000+ visits), voice dictation, OCR extraction and clinical summaries — served from a multi-tenant FastAPI platform on AWS and Azure with Langfuse observability and RAGAS/DeepEval evaluation. Background in RAG, Neo4j knowledge graphs and biomedical ETL for oncology, dermatopathology and drug discovery.

- 🎓 M.Tech, AI & ML at **BITS Pilani** (WILP, in progress) · B.Tech, Graphic Era Hill University (8.40 CGPA)
- 📄 **3 IEEE papers** · **3 Indian patent applications**

---

### Work

**AI/ML Engineer — [Akhil Systems](https://www.akhilsystems.com/)** *(Jul 2026 – Present · Gurugram)*
<sub>Miracle HIS & Augastam EMR — HIS vendor with 600+ hospital clients</sub>

- **AI medical scribe** live in **30 hospitals**, **12,000+ visits**: transcribes doctor–patient conversations in 85+ languages and fills complaints, vitals, diagnoses and medications into the right EMR sections
- **Voice dictation** into any EMR section; **OCR extraction** of fields and tables from prescriptions and discharge summaries
- Clinical summarisation: visit summaries with red flags, 48-hour inpatient handovers, discharge summaries
- **Care Gaps**, **Smart Lab Reports** over LIMS, natural-language **Q&A over live hospital data**, **FaceGate** face recognition
- Designed the **multi-tenant AI platform** (FastAPI, MCP): rule engines for clinical facts, LLMs for narrative and extraction, doctor review + audit trail on every output
- Deployment on **AWS & Azure ML** (Docker, Redis) with **Langfuse** tracing, **RAGAS/DeepEval** evals and cost dashboards

**AI/ML Engineer — South Guild Tech** *(Feb 2024 – Jul 2026 · Bengaluru)*

- **[PathAssist](https://pathassist.ai/)** (US dermatopathology): LLM + Neo4j knowledge graph, NL-to-Cypher at **98% accuracy** with vector-search RAG
- **[Navya Network](https://www.navyanetwork.com/)** (oncology): LLM pipelines extracting **100+ structured attributes per patient**
- **[Qureator](https://qureator.com/)** (drug discovery): async ETL across Reactome, BioGRID, STRING, OmniPath into a biomedical knowledge graph
- **Pidilite** enterprise RAG over SharePoint (Qdrant) · **Mahajan & Aibara** Excel → 16+ bank formats
- Extraction pipelines **cut manual effort by up to 80%**

**Machine Learning Intern — Teknocrat Services (UK)** *(Oct 2023 – Feb 2024 · Remote)*

---

### Projects

**Healthcare AI (South Guild, production)**

| Project | What it does | Stack |
|---------|-------------|-------|
| **PathAssist** | Clinician-validated dermatopathology retrieval system — NLP-to-Cypher over Neo4j knowledge graphs. **98% accuracy**. Validated by clinicians, presented at a medical conference. | Python, Neo4j, FastAPI, Docker, Claude API, Cohere, OpenAI |
| **Target Discovery ETL** | Unified ETL pipeline for gastric cancer drug-target discovery — models gene–protein–pathway–mutation journeys over **100k+ records**. Improved biomedical data accessibility by **65%**. | Python, Neo4j, PostgreSQL, MongoDB |
| **Navya Medical AI Pipeline** | LLM-assisted oncology pipeline automating patient data extraction, structuring, and classification. **80% reduction** in manual effort across clinical datasets. | Python, Neo4j, MongoDB, AsyncIO, Docker, Claude API |

**Research — Kafal AI** · [Live demo](https://kafal-ai.politesea-ecd27702.uksouth.azurecontainerapps.io/)

Garhwali ↔ Hindi neural machine translation built from scratch for an endangered Himalayan language with no public parallel corpus.
- **12,890-pair** parallel corpus from archival grammar, literature and native-speaker elicitation; zero cross-split leakage, SHA-256 dataset manifests
- **chrF++ 91.7 / BLEU 84.4** on held-out test (mT5-small V4, 85 ms latency); external IndicGenBench eval driving V5
- Fine-tuned mT5, byT5, NLLB-600M and QLoRA adapters · FastAPI + React workspace with annotation studio · 125 tests

**Open Source & Side Projects**

| Project | What it does |
|---------|-------------|
| [**agent-board**](https://github.com/vineetkukreti/agent-board) | Self-hosted AI agent fleet management — Jira for AI agents. Tracks agents, tickets, sprints, and token costs in real time. Built-in Claude Code integration. |
| [**guitar-sikho**](https://github.com/vineetkukreti/guitar-sikho) | Guitar learning app with AI chat, tuner, and Bollywood tabs |
| [**dsa-tracker**](https://github.com/vineetkukreti/dsa-tracker) | AI-powered DSA interview prep tracker — React 19 + FastAPI + SQLite |
| [**sharepoint-rag**](https://github.com/vineetkukreti/sharepoint-rag) | RAG pipeline over SharePoint knowledge bases |
| [**Rajniti**](https://github.com/vineetkukreti/Rajniti) | Know who your vote goes to — political transparency tool for India |
| [**coolkit**](https://github.com/vineetkukreti/coolkit) | CareerKit — job-search automation across 120+ sources: LLM extraction, scoring, auto-apply, outreach |

**Healthcare & Biomedical Research**

| Project | What it does |
|---------|-------------|
| [**healthcare-research-portfolio**](https://github.com/vineetkukreti/healthcare-research-portfolio) | Research portfolio + evaluation framework, incl. an exploratory TCGA cancer-subtype discovery pipeline |
| [**healthcare-and-life-sciences-projects**](https://github.com/vineetkukreti/healthcare-and-life-sciences-projects) | Reference architectures for 14 healthcare AI platforms, plus a Fitterfly-style MVP (FastAPI + React) |
| [**clinical-scores**](https://github.com/vineetkukreti/clinical-scores) | FastAPI service for CURB-65, qSOFA and BMI (educational demo) |
| [**drug-discovery-notes**](https://github.com/vineetkukreti/drug-discovery-notes) | Notes on drug-discovery opportunities and landscape |

**RAG & LLM Apps**

| Project | What it does |
|---------|-------------|
| [**pinecone-rag-application**](https://github.com/vineetkukreti/pinecone-rag-application) | Document RAG with Pinecone, OpenAI and Cohere reranking |
| [**llamaindex-rag-app**](https://github.com/vineetkukreti/llamaindex-rag-app) | Document Q&A app built on LlamaIndex |

**Web & Games**

| Project | What it does |
|---------|-------------|
| [**kidcart**](https://github.com/vineetkukreti/kidcart) | Kids' e-commerce platform — .NET 8 backend, Docker, CI |
| [**japan-tours-website**](https://github.com/vineetkukreti/japan-tours-website) | Next.js 14 travel landing page |
| [**skyrift-unity**](https://github.com/vineetkukreti/skyrift-unity) | Unity 6 (HDRP) flight game in development |
| [**plane-simulation-game**](https://github.com/vineetkukreti/plane-simulation-game) | Browser flight simulator built with Three.js |

---

### Stack

```
GenAI / LLM      LLMs · RAG · AI Agents · LangChain · LangGraph · MCP · Prompt Engineering
                 OpenAI · Claude · Gemini · Cohere

Eval & Obs.      Langfuse · RAGAS · DeepEval · LLM-as-judge · Golden datasets

ML & Speech      PyTorch · Hugging Face · QLoRA · NLP · CV · Speech-to-text · OCR

Data             Qdrant · Pinecone · MongoDB Atlas · Neo4j/Cypher · PostgreSQL · ETL

Backend & Cloud  Python · FastAPI · asyncio · Django · Redis · Docker · CI/CD
                 AWS · Azure ML · GCP

Healthcare       EMR/HIS · Clinical NLP · Clinical documentation · LIMS · Oncology
```

---

### GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=vineetkukreti&show_icons=true&hide_border=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vineetkukreti&layout=compact&hide_border=true" />

</div>

---

### Research & Recognition

- **3 IEEE papers (2023–24)** — [10544571](https://ieeexplore.ieee.org/document/10544571) · [10099565](https://ieeexplore.ieee.org/document/10099565) · [10112145](https://ieeexplore.ieee.org/document/10112145)
- **3 Indian patent applications**, incl. *SUPERB: A Vision Tool for Blind & Low-Vision People* (202211059770 A)
- **Kaggle Notebooks Expert** · built the official website for the **22nd Asian Physics Olympiad** (224 students, 27+ countries)
- **PMSS Scholarship** — Prime Minister's Scholarship Scheme

---

<div align="center">

*Building AI systems that actually work in production.*

</div>
