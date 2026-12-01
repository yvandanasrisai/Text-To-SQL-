<div align="center">

# Text-to-SQL RAG Agent

### Ask questions in natural language. Get data-backed answers through a FastAPI service.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MLflow](https://img.shields.io/badge/MLflow-evaluation%20%26%20tracking-0194E2?style=flat-square&logo=mlflow&logoColor=white)](https://mlflow.org/)

**Served 12,000+ users**

</div>

---

## Overview

This project is a retrieval-augmented Text-to-SQL agent that lets users query structured data in natural language. It retrieves relevant database context, uses carefully designed prompts and tool calling to generate SQL, and runs behind a FastAPI backend.

Retrieval grounds SQL generation in the context relevant to a question, helping the agent produce more reliable queries. An MLflow pipeline supports model evaluation, experiment tracking, and monitoring across iterations.

## How it works

```mermaid
flowchart LR
    U[User question] --> API[FastAPI backend]
    API --> R[Retrieve relevant data context]
    R --> P[Prompt and context]
    P --> A[Text-to-SQL agent]
    A --> T[SQL tool call]
    T --> DB[(Structured data)]
    DB --> A
    A --> API
    API --> U
    A -. evaluation and monitoring .-> M[MLflow pipeline]
```

1. A user asks a question in natural language.
2. The service retrieves relevant context to guide SQL generation.
3. Prompt instructions and tool calling direct the agent to produce and run a query.
4. The backend returns the result to the user.
5. MLflow records evaluation and tracking information to support ongoing model monitoring.

## Key capabilities

- **Natural-language data access** — users can ask questions without writing SQL themselves.
- **Context-grounded SQL generation** — retrieval provides relevant context to the agent before it forms a query.
- **Prompt engineering and tool calling** — instructions and tools connect language-model reasoning with data queries.
- **FastAPI backend** — exposes the agent through a service built for application integration.
- **MLflow workflow** — evaluates model behavior, tracks experiments, and supports monitoring.
- **User scale** — served more than 12,000 users.

## Reliability and evaluation

Text-to-SQL quality depends on whether generated queries reflect the user's intent and the relevant data context. Retrieval and prompt design are used to ground generation; the MLflow pipeline provides a repeatable place to evaluate model behavior, track changes, and monitor the system over time.

## Technology

| Area | Technology |
|---|---|
| API backend | FastAPI |
| Agent approach | Retrieval-augmented generation (RAG) |
| Query generation | Prompt engineering and tool calling |
| Model workflow | MLflow for evaluation, tracking, and monitoring |

## Project summary

Built a Text-to-SQL RAG agent with prompt engineering and tool calling over a FastAPI backend, enabling users to query data in natural language and serving 12K+ users. Applied retrieval-augmented generation to ground SQL generation in relevant context and improve query reliability. Engineered an MLflow pipeline for model evaluation, tracking, and monitoring.
