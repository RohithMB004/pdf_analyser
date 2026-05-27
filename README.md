# Novox Chatbot

A local PDF-powered RAG (Retrieval-Augmented Generation) chatbot. Upload a PDF, ask questions in natural language, and get answers extracted from the document — all running locally with no external API calls.

## Features

- **🔒 100% Private & Local** — Everything runs on your machine via Ollama
- **📄 PDF Upload** — Drag-and-drop or browse to upload documents
- **🧠 RAG Pipeline** — Text extraction, chunking, embeddings, vector search, and LLM-powered answering
- **💬 Web UI** — Modern chat interface with real-time streaming indicators
- **🖥️ CLI Mode** — Simple terminal-based interface also available

## Architecture

```
PDF Upload → PyPDFLoader → Text Splitter → Ollama Embeddings → ChromaDB
                                                                    ↓
User Question → Retriever (semantic search) → Llama3 (ChatOllama) → Answer
```

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.ai/) installed and running
- Ollama models: `llama3` and `nomic-embed-text`

```bash
ollama pull llama3
ollama pull nomic-embed-text
```

## Installation

```bash
# Clone the repo
git clone <repo-url>
cd Chatbot

# Create and activate virtual environment
python -m venv venv
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

> **Note:** If no `requirements.txt` exists, install manually:
> ```bash
> pip install fastapi uvicorn langchain langchain-community langchain-ollama chromadb pypdf
> ```

## Usage

### Web UI (Recommended)

```bash
uvicorn app:app --reload
```

Open `http://localhost:8000` in your browser. Upload a PDF via the sidebar, then ask questions in the chat.

### CLI Mode

```bash
python rag.py
```

Enter questions interactively. Type `exit` to quit.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/upload` | Upload a PDF file (multipart form) |
| POST | `/ask` | Ask a question about the uploaded PDF |

### Example (curl)

```bash
# Upload a PDF
curl -X POST -F "file=@document.pdf" http://localhost:8000/upload

# Ask a question
curl -X POST -H "Content-Type: application/json" \
  -d '{"question": "What is this document about?"}' \
  http://localhost:8000/ask
```

## Tech Stack

- **Backend:** FastAPI + LangChain
- **LLM:** Ollama (llama3)
- **Embeddings:** Ollama (nomic-embed-text)
- **Vector Store:** ChromaDB
- **Frontend:** Vanilla HTML/CSS/JS
