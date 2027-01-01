# Academic Research Paper Assistant

A local AI-powered application that helps students and researchers ask questions about academic research papers using **Traditional RAG and Agentic RAG**, with page-level citations and supporting evidence.

## Overview

Academic Research Paper Assistant allows users to upload academic PDF documents, process them into searchable knowledge, and ask natural-language questions about their content.

The application uses Large Language Models (LLMs), embeddings, and retrieval techniques to generate answers grounded in the uploaded research papers.

It supports both Traditional RAG and Agentic RAG, allowing users to explore different retrieval approaches.

## Key Features

- **PDF Upload and Processing:** Upload and process selectable-text academic PDFs.
- **Traditional RAG:** Retrieve relevant document passages using similarity search, Maximum Marginal Relevance (MMR), and hybrid retrieval.
- **Agentic RAG:** Use an AI agent with retrieval tools to select an appropriate retrieval strategy.
- **Hybrid Retrieval:** Combine BM25 keyword search and vector search using Reciprocal Rank Fusion (RRF).
- **Page-Level Citations:** Provide source-page references to support generated answers.
- **Evidence Validation:** Validate citations against retrieved document pages.
- **Response Length:** Choose between concise and detailed answers.
- **REST API:** Use FastAPI endpoints for document upload, processing, and question answering.
- **Local Execution:** Run the application locally using Ollama without relying on a hosted LLM API.

## Application Screenshots

### Main Application
![Main Application](docs/screenshots/main-application.png)

### Traditional RAG
![Traditional RAG Configuration](docs/screenshots/traditional-rag-configuration.png)

![Traditional RAG Answer](docs/screenshots/traditional-rag-answer.png)

### Agentic RAG
![Agentic RAG Configuration](docs/screenshots/agentic-rag-configuration.png)

![Agentic RAG Answer](docs/screenshots/agentic-rag-answer.png)

### FastAPI Documentation
![FastAPI Swagger UI](docs/screenshots/fastapi-swagger-ui.png)

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| User Interface | Streamlit |
| Backend API | FastAPI, REST API, Pydantic |
| LLM Framework | LangChain |
| RAG Approaches | Traditional RAG, Agentic RAG |
| Retrieval | Similarity Search, MMR, BM25, RRF |
| Vector Database | ChromaDB |
| Embedding Model | Nomic Embed Text |
| Language Model | Qwen3:8B |
| Local LLM Runtime | Ollama |
| Containerization | Docker, Docker Compose |
| Monitoring | LangSmith |
| Testing and Quality | Pytest, Ruff |

## RAG Architecture

### Traditional RAG

1. Upload an academic PDF.
2. Extract text and split it into smaller chunks.
3. Generate embeddings using the Nomic embedding model.
4. Store document embeddings in ChromaDB.
5. Retrieve relevant passages using the selected retrieval strategy.
6. Generate an answer using Qwen3.
7. Validate and display page-level citations.

### Agentic RAG

The Agentic RAG implementation uses a LangChain agent with retrieval tools.

1. Receive the user's research question.
2. The agent evaluates the question and selects an appropriate retrieval tool.
3. Execute the selected retrieval strategy.
4. Collect relevant passages from the research paper.
5. Generate an evidence-based answer.
6. Validate and display page-level citations.

## Evaluation

The application was evaluated using a dataset of 12 research-paper questions.

| Evaluation Metric | Result |
|---|---:|
| Questions evaluated | 12 |
| Answer evaluation | 12/12 passed |
| Citation validation | 12/12 |
| Expected-page retrieval coverage | 92% |

The evaluation dataset and results are available in the `evaluation/` directory.

## Project Structure

```text
academic-research-paper-assistant/
├── src/
│   ├── agent/
│   ├── api/
│   ├── generation/
│   ├── ingestion/
│   ├── retrieval/
│   ├── services/
│   └── app.py
├── tests/
├── evaluation/
│   ├── evaluation_dataset.json
│   ├── evaluation_results.json
│   └── run_evaluation.py
├── docs/
│   └── screenshots/
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
└── uv.lock
```

## Getting Started

### Prerequisites

- Python 3.13+
- Docker Desktop
- Ollama

### 1. Clone the repository

```bash
git clone https://github.com/monalmistry-web/academic-research-paper-assistant.git

cd academic-research-paper-assistant
```

### 2. Install and prepare Ollama models

Install Ollama from [ollama.com](https://ollama.com/).

Download the required models:

```bash
ollama pull qwen3:8b
ollama pull nomic-embed-text
```

Make sure Ollama is running before starting the application.

### 3. Start the application using Docker

```bash
docker compose up --build
```

### 4. Access the application

- **Streamlit Application:** http://localhost:8501
- **FastAPI Documentation:** http://localhost:8000/docs
- **API Health Check:** http://localhost:8000/health

## Limitations

- Supports selectable-text PDF documents; scanned PDFs requiring OCR are outside the current scope.
- Designed for local execution and individual research workflows.
- Requires Ollama and the specified local models.
- Does not provide internet-based research or web search.

## Future Improvements

- Expand the evaluation dataset and automated evaluation metrics.
- Improve retrieval and answer-generation performance.
- Explore additional retrieval strategies and agent capabilities.

## Author

**Monalben Mistry**

Master of Science in Computer Science

[GitHub](https://github.com/monalmistry-web)
