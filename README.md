# Pakistan Statutory Law AI Assistant & Legal Intelligence Engine

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![LangChain](https://img.shields.io/badge/Framework-LangChain-1C3C3C?style=flat-square)](https://www.langchain.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=flat-square)](LICENSE)

A high-precision legal intelligence assistant and Retrieval-Augmented Generation (RAG) system specialized in Pakistani statutory law, constitutional articles, provincial enactments, and legal precedent retrieval.

---

## Legal Intelligence Architecture

```mermaid
flowchart TD
    A[Statutory Codebase: PPC, CrPC, CPC, Constitution, Provincial Acts] --> B[Hierarchical Chunking & Section Indexing]
    B --> C[Dense Vector Embedding Model]
    C --> D[Vector Knowledge Store]
    E[Natural Language Legal Query] --> F[Hybrid Search: Semantic + BM25 Keyword]
    D & F --> G[Contextual Statute Retrieval]
    G --> H[LLM Grounded Legal Reasoning]
    H --> I[Citations, Section Clauses & Plain-Language Summary]
```

---

## Corpus Coverage & Statutory Scope

| Statutory Domain | Primary Legal Instruments |
|:---|:---|
| **Criminal Law** | Pakistan Penal Code (PPC 1860), Code of Criminal Procedure (CrPC 1898) |
| **Constitutional Law** | Constitution of the Islamic Republic of Pakistan (1973) & Fundamental Rights |
| **Civil & Procedure** | Code of Civil Procedure (CPC 1908), Specific Relief Act, Contract Act (1872) |
| **Provincial & Regional** | Gilgit-Baltistan Acts, Provincial Service Regulations, Local Government Ordinances |

---

## Technical Features

- **Strict Hallucination Mitigation**: Uses bounded RAG pipelines with direct statute citations, preventing synthetic case references.
- **Section-Level Precision**: Cites specific sub-sections, exceptions, and statutory punishments.
- **Bilingual Legal Synthesis**: Queryable in English and Urdu legal terminology.

---

## Local Setup & Reproduction

```bash
git clone https://github.com/sohailahmed-bsrh/pakistan-law-helper.git
cd pakistan-law-helper
python -m venv venv
venv\Scripts\activate
pip install -r backend/requirements.txt # or root requirements
uvicorn backend.main:app --reload
```
---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #047857;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in predictive analytics, deep neural pipelines, enterprise software, and scalable machine learning systems.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>

  <p>
    <em>Open for collaborative engineering, advanced ML/DL initiatives, and technical leadership roles worldwide.</em>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for academic, enterprise benchmarking, and commercial deployment.
