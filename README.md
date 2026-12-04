# 🤖 AI Study Assistant

[![Tests](https://github.com/automind-community/AI-Study-Assistant/actions/workflows/tests.yml/badge.svg)](https://github.com/automind-community/AI-Study-Assistant/actions/workflows/tests.yml)

An open-source AI-powered study assistant built to help students understand, revise, and interact with their study materials.

Upload a PDF, select it in **Sources** once it is ready, and ask a question. Expand **Source passages** below an answer to read the cited excerpts and see their page numbers. Reopen saved conversations from **Chats** in the same browser session.

## 🎯 Vision

Studying often involves working with large amounts of notes, PDFs, textbooks, and other learning material.

The goal of this project is to build an AI assistant that can understand a student's study material and provide useful learning assistance.

These goals guide development.

- 📄 Understand uploaded study material
- 💬 Answer questions about the material
- 📝 Generate summaries
- ❓ Generate quizzes
- 🧠 Explain difficult concepts
- 🗂️ Organize learning material
- 🔄 Help with revision
- 📊 Assist with study progress

---

## 🚀 Features

- 📄 **PDF indexing.** Uploading queues background processing when needed. The server extracts text with `pypdf`, splits each page into chunks of up to 1,000 characters with a target overlap of 200, and stores their vectors in ChromaDB.
- ⚡ **Local embeddings.** The server computes embeddings locally with `sentence-transformers/all-MiniLM-L6-v2`. It tries cached model files first. A first run may need internet access to download the model.
- 💬 **PDF answers with citations.** The LangGraph workflow handles general chat and questions about selected PDFs. For document answers, it checks labels such as `[S1]` against retrieved passages. Each cited passage shows the filename, physical page number, and excerpt.
- 🗂️ **Chat history.** New chats stay as browser drafts until the first message is sent. SQLite stores messages, selected sources, and citations. The browser's session cookie identifies which chats the user can reopen, rename, or delete.
- 🎨 **Web workspace.** The Claude.ai and Google NotebookLM-inspired interface includes a floating, auto-resizing composer, Chats and Sources tabs, and progress indicators that poll the server during PDF processing.
- 🔒 **Safe Source Management**: Dedicated document deletion with persistent tombstone markers and cascading chunk removal from vector storage.

---

## 🛠️ Tech Stack

- **Backend:** FastAPI (Python), Uvicorn, LangChain, LangGraph, ChatGroq.
- **Embeddings & Vector Store:** SentenceTransformers (`all-MiniLM-L6-v2`), ChromaDB (`study_documents_v2`).
- **Storage:** SQLite (`chroma_db/study-conversations.sqlite3`, `chroma_db/study-library.sqlite3`), local `data/` directory.
- **Frontend:** Vanilla modern JavaScript, semantic HTML5, Jinja2 templates, CSS custom properties.
- **CI / Testing:** GitHub Actions (`ubuntu-latest` matrix on Python 3.11 & 3.12), Python standard library `unittest`.

---

## ⚡ Quick Start / Local Setup

### Prerequisites

- Install Git and Python 3.11 or 3.12 to match CI. The minimum declared in `pyproject.toml` is Python 3.11.
- For model-generated answers, you need internet access and a Groq API key. [Groq Console](https://console.groq.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/automind-community/AI-Study-Assistant.git
cd AI-Study-Assistant
```

### 2. Set Up a Virtual Environment

Run the remaining steps from the repository root. Use the commands for your shell.

**Windows (PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

Run these commands in the active virtual environment. On a Linux CPU-only machine, you can optionally run `python -m pip install torch --index-url https://download.pytorch.org/whl/cpu` first to use the same PyTorch wheel source as CI.

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

For a new checkout, copy the environment template for your shell.

**Windows (PowerShell)**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

In `.env`, replace the example value below with your Groq API key.

```env
GROQ_API_KEY=gsk_your_actual_groq_api_key_here
```

The default `GROQ_MODEL` is `openai/gpt-oss-120b`. To override it, set `GROQ_MODEL` in the same file to a Groq model that supports tool calling for intent classification.

### 5. Run the Application

Start the FastAPI development server with Uvicorn.

```bash
python -m uvicorn src.app:app --host 127.0.0.1 --port 8000 --reload
```

Once running, navigate to **[http://127.0.0.1:8000](http://127.0.0.1:8000)** in your browser.

---

## 🧪 Running Tests

The three CI suites use Python's standard library `unittest` runner, temporary storage, and test doubles for model calls, embeddings, and the vector collection. After installing the dependencies, you can run these suites without a Groq API key or a downloaded embedding model. CI sets `HF_HUB_OFFLINE=1` and `PYTHONPATH=src`.

From the repository root, run each suite in its own process as CI does.

```bash
# 1. Document indexing, chunking, extraction, and retrieval (43 tests)
python -B -m unittest discover -s tests -p test_documents.py -v

# 2. Safe document deletion, cascading chunk removal, and tombstone tests (7 tests)
python -B -m unittest discover -s tests -p test_document_deletion.py -v

# 3. Session conversations, SQLite persistence, turn locking, and draft states (15 tests)
python -B -m unittest discover -s tests -p test_conversations.py -v
```

---

## 📂 Project Structure

For the API routes and data flows, see the [architecture guide](docs/ARCHITECTURE.md).

```text
AI-Study-Assistant/
├── .github/
│   └── workflows/
│       └── tests.yml               # GitHub Actions CI workflow (Python 3.11 & 3.12)
├── chroma_db/                      # Created at runtime for vectors, metadata, and chat history
├── data/                           # Created on upload to store PDFs
├── docs/                           # Architecture and design documentation
│   ├── ARCHITECTURE.md             # System design and component interactions
│   ├── CHANGELOG.md                # Project changelog
│   └── VERSIONNOTES.md             # Version release notes
├── src/
│   ├── app.py                      # FastAPI server application and REST endpoints
│   ├── main.py                     # Standalone CLI chat entry point
│   ├── chatbot/
│   │   ├── conversations.py        # SQLite conversation store and turn locking
│   │   ├── conversation_routes.py  # REST API router for conversations
│   │   ├── documents.py            # PDF extraction, chunking, MiniLM embeddings, ChromaDB
│   │   ├── nodes.py                # Chat node for intent classification, retrieval, and answers
│   │   ├── rag.py                  # Batch PDF processing entry point
│   │   ├── states.py               # Typed state schemas for conversation and retrieval
│   │   └── workflow.py             # LangGraph state graphs (web and CLI)
│   ├── static/
│   │   ├── conversations.js        # Chat sidebar, draft states, rename/delete modals
│   │   ├── document-actions.js     # Action popovers (three-dots icon menus) and dialogs
│   │   ├── workspace.css           # Claude / NotebookLM-inspired styling and design tokens
│   │   └── workspace.js            # Workspace logic, PDF polling, auto-resize composer
│   └── templates/
│       └── index.html              # Main application HTML shell with cache-busting
├── tests/
│   ├── test_conversations.py       # Conversation history and session isolation tests
│   ├── test_document_deletion.py   # Document deletion and cascading cleanup tests
│   └── test_documents.py           # Ingestion, extraction, and retrieval regression tests
├── .env.example                    # Template environment variable configuration
├── .gitignore                      # Git ignored files and directories
├── CODE_OF_CONDUCT.md              # Community code of conduct
├── CONTRIBUTING.md                 # Contributor guidelines
├── pyproject.toml                  # Python package metadata and requirements (>=3.11)
├── README.md                       # Project overview and quick start guide
└── requirements.txt                # Python package dependencies
```

---

## 🤝 Contributing

We welcome contributions from students, educators, and developers of all skill levels! Whether you want to improve prompt engineering, add new study capabilities, refine the frontend design, or write tests, please check out [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
