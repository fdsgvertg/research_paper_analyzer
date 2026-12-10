# AI Research Paper Analyzer

Upload multiple research papers (PDFs), compare their **methodologies**, **findings**, and **limitations** side-by-side, generate an automated **literature review**, and ask follow-up questions that return **citation-backed answers** pointing to specific papers and page sections.

## Tech Stack

| Component        | Library / Tool                          |
|------------------|-----------------------------------------|
| PDF extraction   | **PyMuPDF** (`pymupdf`) – page-aware text + metadata |
| Chunking         | Custom recursive splitter with page/section preservation |
| Embeddings       | **sentence-transformers** (`all-MiniLM-L6-v2`) |
| Vector DB        | **FAISS** (IndexFlatIP, cosine similarity) |
| Orchestration    | LangChain-style patterns (retrieval + synthesis) |
| API              | **FastAPI** + Uvicorn                   |
| Frontend         | Single-page HTML/JS (no build step)     |

## Features

1. **Multi-PDF upload** – drag-and-drop or file picker; each paper is extracted, chunked, embedded, and indexed.
2. **Side-by-side comparison** – dedicated retrieval queries for methodology / findings / limitations per paper.
3. **Automated literature review** – themes, methodological approaches, findings synthesis, research gaps, and supporting citations.
4. **Citation-backed Q&A** – semantic search returns answer + ranked snippets with paper name, page number, and (when detected) section.
5. **Persistent vector store** – FAISS index + metadata saved under `data/vectorstore/`.

## Quick Start

```bash
cd research_paper_analyzer

# (optional) create a virtualenv
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install -r requirements.txt

# Run the API + UI
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open **http://localhost:8000** in your browser.

Interactive API docs: **http://localhost:8000/docs**

## API Endpoints

| Method | Path                      | Description                              |
|--------|---------------------------|------------------------------------------|
| GET    | `/api/status`             | List indexed papers                      |
| POST   | `/api/upload`             | Upload one or more PDFs (`multipart`)    |
| DELETE | `/api/papers/{paper_id}`  | Remove a paper                           |
| DELETE | `/api/clear`              | Clear all papers & index                 |
| GET    | `/api/compare`            | Side-by-side comparison                  |
| GET    | `/api/literature-review`  | Automated literature review              |
| POST   | `/api/query`              | Question → answer + citations            |
| GET    | `/api/papers/{id}/chunks` | Inspect stored chunks for a paper        |

### Example query body

```json
{
  "question": "What evaluation metrics and datasets were used?",
  "top_k": 6
}
```

## How Citations Work

Every retrieved chunk carries:

- `paper_id` / original filename  
- **page number** (1-based)  
- detected **section** title (heuristic)  
- relevance score (cosine similarity)

The Q&A and comparison endpoints surface these fields so users can jump straight to the source page.

## Extending with a Real LLM

The current synthesis is **extractive** (works fully offline, no API key). To add generative answers:

1. Set `OPENAI_API_KEY` (or use any LangChain-compatible chat model).
2. In `analyzer.py` → `answer_question`, replace the template assembly with a prompt that includes the retrieved context and asks the LLM to answer + cite the provided sources.

The same retrieved chunks and citation metadata can be passed unchanged.

## Project Layout

```
research_paper_analyzer/
├── app/
│   ├── main.py           # FastAPI routes
│   ├── pdf_processor.py  # PyMuPDF extraction + chunking
│   ├── embeddings.py     # SentenceTransformer + FAISS
│   ├── analyzer.py       # Comparison, lit-review, Q&A
│   └── models.py         # Pydantic schemas
├── static/index.html     # Web UI
├── data/
│   ├── uploads/          # Stored PDFs
│   └── vectorstore/      # FAISS index + metadata
├── requirements.txt
└── README.md
```

## Notes & Limitations

- Designed for CPU-only environments; the MiniLM model is small (~80 MB).
- Section detection is heuristic – works well on well-structured papers.
- Very large PDFs or dozens of papers will increase indexing time and memory.
- For production, add authentication, rate limiting, and an LLM for fluent generation.

---

Built for the AI Research Paper Analyzer specification.
