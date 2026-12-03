# CloudOps Sentinel — Enterprise Incident Response Self-RAG Copilot

A production-style **Self-RAG** demo for cloud operations and incident response. It searches private operational knowledge in Pinecone first, self-grades the retrieved evidence, corrects weak retrieval/generation, and uses **internet search only when the private knowledge base is insufficient**.

The project also demonstrates **LangGraph SQLite persistence memory** so follow-up questions can reuse the same incident context through a stable `thread_id`.

## Architecture

```text
User Incident / Follow-up
        ↓
LangGraph SQLite Memory
        ↓
Contextualize Follow-up
        ↓
Decide Retrieval
        ↓
Private Pinecone Knowledge Base
        ↓
Grade Retrieved Documents
   ┌────┴───────────────┐
Relevant             Weak / Missing
   ↓                      ↓
Generate              Rewrite Query
   ↓                      ↓
IsSUP              Retry Private KB
   ↓                      ↓
Revise if needed   Internet Search Fallback
   ↓                      ↓
IsUSE              Grade Web Evidence
   ↓                      ↓
Final Answer ← Generate → IsSUP → IsUSE
        ↓
SQLite Checkpoint / Memory
```

## Tech stack

- **LangGraph** — Self-RAG workflow, conditional routing, persistent thread state
- **Groq `openai/gpt-oss-120b`** — routing, query rewriting, generation, relevance grading, IsSUP and IsUSE
- **Google EmbeddingGemma 2** — local 768-dimensional embeddings for private operational documents
- **Sentence Transformers** — local embedding inference using PyTorch
- **Pydantic** — native JSON schema structured outputs for reliable grading and query rewriting
- **Pinecone** — private runbooks/SOPs/postmortems knowledge base
- **Tavily** — controlled internet-search fallback
- **SQLite** — LangGraph persistence memory + simple audit database for the demo
- **FastAPI** — application/API backend
- **HTML/CSS/JavaScript** — incident-command-center UI with document upload
- **Docker** — deployment packaging

## Project structure

```text
CloudOps-Sentinel-Enterprise-Incident-Response-Self-RAG-Copilot/
├── app.py
├── data_ingestion.py          # ONE file to build the Pinecone KB
├── src/
│   ├── config.py
│   ├── db.py
│   ├── ingestion.py
│   ├── models.py
│   ├── self_rag.py
│   └── vectorstore.py
├── documents/                 # initial private knowledge documents
│   ├── checkout-api-runbook.md
│   ├── payments-high-cpu-runbook.md
│   └── deployment-rollback-sop.md
├── templates/index.html
├── static/styles.css
├── static/app.js
├── uploads/                   # documents uploaded through the UI
├── data/                      # SQLite persistence files
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

## 1. Setup

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and configure:

```env
GROQ_API_KEY=...
PINECONE_API_KEY=...
TAVILY_API_KEY=...
```

The defaults are:

```env
GROQ_MODEL=openai/gpt-oss-120b

EMBEDDING_MODEL=google/embeddinggemma-2
EMBEDDING_DIMENSION=768

PINECONE_INDEX_NAME=cloudops-sentinel-self-rag
PINECONE_NAMESPACE=incident-runbooks
PINECONE_CLOUD=aws
PINECONE_REGION=us-east-1

TOP_K=5
MAX_SUPPORT_RETRIES=2
MAX_RETRIEVAL_REWRITES=2
MAX_WEB_REWRITES=2
DATABASE_PATH=data/audit.db
```

> The project uses Google EmbeddingGemma 2 for local
> embedding generation. No paid embedding API or Hugging
> Face Inference API is required. The model weights are
> downloaded from Hugging Face on the first execution
> and cached locally for subsequent use.
>
> The Pinecone index must be configured with 768
> dimensions and cosine similarity.

## 2. Build the entire Pinecone knowledge base with ONE command

Put your initial PDF/TXT/MD/DOCX documents inside `documents/`, then run:

```bash
python data_ingestion.py
```

That one file performs the complete ingestion pipeline:

```text
Read .env
  ↓
Create / validate Pinecone index
  ↓
Load ./documents
  ↓
Split documents into chunks
  ↓
Google EmbeddingGemma 2 (Local Inference)
  ↓
Generate 768-dimensional embeddings
  ↓
Upsert to Pinecone
  ↓
Configured namespace is ready
```

The ingestion uses stable chunk IDs, so rerunning the script updates matching vectors rather than blindly generating a new random ID for every chunk.

## 3. Run the application

Either:

```bash
python app.py
```

or:

```bash
uvicorn app:app --reload
```

Open:

```text
http://127.0.0.1:8000
```

## Add new documents from the UI

The left-side **Runbook Vault** accepts:

- PDF
- TXT
- Markdown
- DOCX

When you click **Add to knowledge base**, the backend
uses the same ingestion layer and locally hosted
EmbeddingGemma 2 model as `data_ingestion.py`..

```text
New UI Document
      ↓
FastAPI /api/upload
      ↓
Document Loader + Chunking
      ↓
EmbeddingGemma 2 (Sentence Transformers)
      ↓
768-dimensional embeddings
      ↓
EXISTING Pinecone Index
      ↓
EXISTING Namespace
```

The knowledge base supports dynamic document ingestion, allowing users to expand operational knowledge without rebuilding the existing vector index.

## LangGraph SQLite persistence memory

Every browser incident session has a persistent `thread_id`. The LangGraph workflow is compiled with a SQLite checkpointer and stores checkpoints in:

```text
data/langgraph_memory.sqlite
```

Example conversation::

**Question 1**

> Our checkout API is returning 502 errors after deployment. What should I check first?

**Question 2**

> What should I check next if that doesn't work?

For the second message, the `contextualize` node uses the persisted incident context and converts the follow-up into a standalone operational question before continuing through Self-RAG.

SQLite is intentionally used for the local demonstration. In a production implementation, you can explain that this persistence layer can be replaced with PostgreSQL or another production-grade LangGraph checkpointer/database.

## Reliable Structured Outputs

The Self-RAG workflow uses Groq's native JSON schema
structured outputs with Pydantic models for:

- Conversation contextualization
- Retrieval decisions
- Document relevance grading
- Internal query rewriting
- Internet search query rewriting
- Answer support verification (IsSUP)
- Answer usefulness evaluation (IsUSE)

All structured-output operations use a shared helper
with `method="json_schema"` instead of forced function
calling.

## Local Embedding Inference

The project uses Google EmbeddingGemma 2 through
Sentence Transformers for local embedding generation.

- Model: `google/embeddinggemma-2`
- Embedding dimension: 768
- Similarity metric: Cosine
- Inference device: CPU
- Normalized embeddings
- Task-specific document and search query prompts
- Locally cached model weights
- No paid embedding API required

Model weights are downloaded on the first execution
and cached for subsequent use. Embedding generation
can run offline, while Groq, Pinecone, and Tavily
require internet connectivity.

## Demo Scenarios

### Demo A — Existing Pinecone knowledge

Ask:

> Our checkout API is returning 502 errors after deployment. What should the on-call engineer check first?

Expected route: **Private Runbooks**. 

### Demo B — Persistent memory

Immediately ask:

> What should I check next if that does not work?

The same `thread_id` should reuse the previous incident context.

### Demo C — Upload new operational knowledge

Upload a new PDF/MD/DOCX from the UI. The status will show how many chunks were added to the existing namespace. Then ask a question whose answer exists only in the newly uploaded document.

### Demo D — Internet-search fallback

Ask about a technical issue that is not covered by any private runbook. Self-RAG first tries the private KB, grades the evidence, rewrites if necessary, and then transitions to **Internet Search** when internal evidence remains insufficient.

## Important Configuration Rule

The application and ingestion script both import
`src/vectorstore.py`. This ensures they use the same:

- EmbeddingGemma 2 embedding model
- Embedding dimension (768)
- Document and query embedding configuration
- Pinecone index
- Pinecone namespace
- Cosine similarity metric

This prevents inconsistencies between offline document
ingestion and runtime semantic retrieval.