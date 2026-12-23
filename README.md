# NexusAI: Enterprise AI Knowledge & Workflow Copilot

**Ask questions about internal documents and get answers you can verify, or a clear "not enough information".**

NexusAI ingests PDF, DOCX and TXT files, finds evidence with hybrid retrieval and reranking, generates cited answers, runs summary and risk-extraction workflows, and measures retrieval quality against a golden dataset.

`Python` · `FastAPI` · `LangGraph` · `ChromaDB` · `BM25` · `SentenceTransformers` · `SQLite` · `React` · `TypeScript` · `Docker` · `GitHub Actions`

<!-- Add a screenshot or short GIF of the chat view with the source inspector open:
![NexusAI chat with citations](docs/images/chat.png)
-->

## Highlights

- **Hybrid retrieval:** dense vector search and BM25 keyword search, fused with Reciprocal Rank Fusion, then reranked by a cross-encoder.
- **Abstention guardrail:** when the retrieved evidence is too weak, the system says so without calling the LLM.
- **Validated citations:** cited chunk IDs are checked against what was actually retrieved, and each source can be opened in the UI.
- **LangGraph workflows:** routes a request to document Q&A, executive summary or structured risk extraction.
- **Evaluation built in:** compares four retrieval setups on the same queries.
- **Multi-turn chat:** conversations are stored in SQLite and follow-up questions are expanded with earlier context.

## Architecture

```mermaid
flowchart TB
    subgraph Ingestion
        U[PDF / DOCX / TXT] --> V[Validate and extract] --> K[Page-aware chunking]
        K --> C[(ChromaDB)]
        K --> B[(BM25 index)]
    end

    subgraph Query
        Q[User request] --> R{LangGraph router}
        R -->|Q&A| H[Hybrid search + RRF]
        H --> X[Cross-encoder rerank]
        X --> G{Enough evidence?}
        G -->|No| A[Abstain]
        G -->|Yes| L[LLM generation]
        R -->|Summary / Risks| D[Load document chunks]
        D --> L
        L --> CV[Citation validation]
    end

    C --> H
    B --> H
    C --> D
```

## How It Works

| Stage | Implementation |
|-------|----------------|
| Ingestion | File signature and size checks (10 MB limit), SHA-256 duplicate detection |
| Chunking | About 500 characters with 50 overlap, keeping page numbers |
| Embeddings | `all-MiniLM-L6-v2`, run locally |
| Keyword search | BM25 with a tokenizer that keeps codes such as `PROC-889` intact |
| Fusion | Reciprocal Rank Fusion (k = 60) |
| Reranking | `ms-marco-MiniLM-L-6-v2` cross-encoder |
| Generation | Provider adapter for Gemini, OpenAI-compatible servers, or a mock provider for tests |

## Evaluation

Four retrieval setups, run on 25 queries (20 answerable, 5 unanswerable) over a small test corpus:

| Setup | Recall@5 | MRR | MAP@5 | P50 latency |
|-------|:---:|:---:|:---:|:---:|
| Vector only | 0.773 | 0.773 | 0.736 | 137 ms |
| BM25 only | 0.773 | 0.780 | 0.752 | 2 ms |
| Hybrid (RRF) | 0.787 | 0.780 | 0.757 | 95 ms |
| Hybrid + reranker | **0.800** | 0.780 | **0.765** | 1418 ms |

**Reading the results**

- Unanswerable queries count as misses in these averages, so Hit@5 tops out at 0.80. All four setups reach that ceiling.
- Reranking gives a small ranking gain at a much higher latency on CPU.
- The dataset and corpus are small, so these numbers compare setups and do not predict real-world accuracy.

Details: [evaluation report](docs/EVALUATION_REPORT.md)

## Getting Started

```bash
git clone https://github.com/upthemaster/nexus-ai-enterprise-copilot.git
cd nexus-ai-enterprise-copilot
cp .env.example .env    # then set your LLM provider settings
```

### Option A: Docker Compose

```bash
docker compose up --build -d
```

Stop it with `docker compose down`.

### Option B: Run locally

Needs Python 3.10+ and Node.js 18+. Run from the repository root.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --reload --port 8000
```

In a second terminal:

```bash
npm --prefix frontend install
npm --prefix frontend run dev
```

| Service | URL |
|---------|-----|
| Dashboard | http://localhost:3000 |
| API docs (Swagger) | http://localhost:8000/docs |
| Health check | http://localhost:8000/api/v1/health |

## API Overview

All routes are under `/api/v1`.

| Route | Purpose |
|-------|---------|
| `POST /documents/upload` | Upload and index a document |
| `POST /chat` | Ask a cited question |
| `GET /citations/{chunk_id}` | Open a cited source passage |
| `POST /workflows/run` | Run a routed workflow |
| `POST /documents/{id}/summarize` | Summarize a document |
| `POST /documents/{id}/risks` | Extract risks |
| `GET /evaluation/ablation` | Compare the four retrieval setups |

Sample documents are in `data/demo_samples/`. The [demo runbook](docs/DEMO_RUNBOOK.md) walks through the main scenarios.

## Project Structure

```text
├── backend/
│   ├── app/
│   │   ├── api/          # HTTP routes
│   │   ├── ingestion/    # Validation, extraction, chunking
│   │   ├── retrieval/    # Vector, BM25, fusion, reranking
│   │   ├── generation/   # Prompts and LLM providers
│   │   ├── workflows/    # LangGraph graph, state, tools
│   │   ├── evaluation/   # Metrics and benchmarks
│   │   └── services/     # Business logic
│   ├── evaluation/       # Test corpus and golden dataset
│   └── tests/
├── frontend/             # React + TypeScript + Vite
├── docs/
└── docker-compose.yml
```

## Testing

```bash
python -m pytest backend/tests -v
```

GitHub Actions runs the backend tests, the frontend build and a Docker Compose check.

## Security Measures

Document text is separated from instructions in the prompt, XML tag breakout attempts are neutralized, filenames are sanitized against path traversal, and error responses hide secrets. These reduce risk but do not eliminate prompt injection.

## Limitations

- No authentication or multi-user access control. Run it locally, not on a public server.
- No OCR, and complex tables may not extract well.
- Citation checks confirm that a cited chunk was retrieved, not that it fully supports the sentence.
- The evidence threshold and query routing rules are hand-set.

## License

[MIT](LICENSE)
