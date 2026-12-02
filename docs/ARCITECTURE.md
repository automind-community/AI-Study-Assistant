# AI Study Assistant Architecture

This document describes the design, component interactions, data flow, and runtime architecture of the AI Study Assistant.

---

## 1. Architecture Overview

FastAPI serves the browser workspace and keeps uploaded PDFs, their search index, and chat history on local disk. For a PDF question, the app sends the selected excerpts and recent conversation context to Groq to generate an answer.

```text
┌───────────────────────────────────────────────────────────────────────────────────┐
│                               Browser Frontend                                    │
│  ┌───────────────────────────────┐        ┌────────────────────────────────────┐  │
│  │     Chats & Sources Tabs      │        │      Floating Composer Card        │  │
│  │ (Saved Sessions / PDF Status) │        │ (Auto-resize, Shift+Enter, Chips)  │  │
│  └──────────────┬────────────────┘        └─────────────────┬──────────────────┘  │
└─────────────────┼───────────────────────────────────────────┼─────────────────────┘
                  │ HTTP REST API                             │ POST /chat
                  ▼                                           ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│                             FastAPI Application (src/app.py)                      │
│  ┌───────────────────────────────┐        ┌────────────────────────────────────┐  │
│  │    Document / Upload Routes   │        │    Chat and Conversation Routes    │  │
│  │ Upload, list, process, delete │        │       Browser session cookie       │  │
│  └──────────────┬────────────────┘        └─────────────────┬──────────────────┘  │
└─────────────────┼───────────────────────────────────────────┼─────────────────────┘
                  │                                           │
         ┌────────┴────────┐                         ┌────────┴────────┐
         ▼                 ▼                         ▼                 ▼
┌──────────────────┐ ┌──────────────────┐  ┌──────────────────┐ ┌──────────────────┐
│  RAG & Documents │ │  ChromaDB (v2)   │  │    LangGraph     │ │  SQLite Storage  │
│  pypdf, MiniLM   │ │ explicit vectors │  │  Intent Router & │ │  PDF metadata &  │
│  per-page chunks │ │ indexed passages │  │  Groq Inference  │ │  conversations   │
└──────────────────┘ └──────────────────┘  └──────────────────┘ └──────────────────┘
```

---

## 2. Core Components

### 2.1. Frontend (`src/templates/index.html`, `src/static/*`)

- **Aesthetic & Layout**: Inspired by modern AI interfaces (Claude.ai & Google NotebookLM). Uses warm terracotta tokens (`#aa4108`), subtle shadows, and clean typography with system font fallbacks.
- **Floating Composer Card**: Auto-resizing textarea that grows smoothly from a compact 44px up to 180px before displaying a thin scrollbar. Inner textarea borders and outlines are stripped to present a single crisp focus ring on `.composer-card:focus-within`.
- **Segmented Navigation (`Chats` & `Sources`)**:
  - `Chats`: Lists saved conversations with unsaved draft creation ("New chat" initializes a local draft and persists to SQLite only when the first message is sent).
  - `Sources` polls for PDF status and shows stage badges (`Extracting pages`, `Indexing chunks`) and selection checkboxes.
- **Action menus.** Three-dot menus offer Rename and Delete for chats and Delete for PDFs. Escape or a click outside the menu dismisses it.
- **Prompt Starter Chips**: Clickable suggestions in the empty welcome view that populate the composer and set immediate focus.
- **Asset cache-busting.** The template appends each local stylesheet or script's modification time to its URL with `?v={{ static_version('...') }}`.

### 2.2. Backend API (`src/app.py`, `src/chatbot/conversation_routes.py`)

- **FastAPI Endpoints**:
  - `GET /`: Renders `index.html` with dynamic asset cache-busting.
  - `GET /documents`: Lists stored PDF metadata without triggering ingestion.
  - `POST /upload` accepts a multipart `file` and saves the PDF in `data/`. The handler queues background processing when needed and returns `202`. Uploading the same file under the same name returns `200` if its index is already ready.
  - `POST /documents/{document_id}/process` queues processing for an existing PDF, for example when the user selects Process or Retry in Sources. A pending job for the same document is reused.
  - `DELETE /documents/{document_id}` marks the PDF as deleted, removes its indexed chunks, and deletes the file.
  - `POST /chat`: Orchestrates user questions through the LangGraph workflow.
  - `GET /conversations`, `POST /conversations`: Lists and creates session-scoped chat threads.
  - `GET /conversations/{conversation_id}` loads the saved messages and current citation availability.
  - `PATCH /conversations/{conversation_id}` updates the title or selected PDFs. `DELETE /conversations/{conversation_id}` deletes the chat.
  - `POST /conversations/import` imports a legacy browser chat once per session and legacy ID.
  - `GET /status` reports document counts by processing state. `GET /health` reports server reachability.
- **Session Security & Turn Concurrency**:
  - The server identifies each conversation's owner by hashing the opaque `HttpOnly`, `SameSite=Strict` browser cookie. The PDF library is shared across sessions.
  - Within one server process, overlapping sends, updates, or deletes for the same conversation return HTTP 409 while a turn holds its lock.

### 2.3. RAG & Document Pipeline (`src/chatbot/documents.py`, `src/chatbot/rag.py`)

- **Text Extraction**: Uses `pypdf` to extract text page-by-page, preserving physical page numbers for citations.
- **Chunking.** `RecursiveCharacterTextSplitter` splits each page with `chunk_size=1000` and `chunk_overlap=200`. Each chunk ID includes the document ID, revision, physical page number, and chunk number within that page.
- **Thread-Safe Local Embeddings**:
  - Model: `sentence-transformers/all-MiniLM-L6-v2` (384-dimensional dense vectors).
  - A background thread starts loading the model at server startup. The first embedding request can wait for that initialization.
  - Double-checked locking (`threading.Lock`) protects initialization against concurrent live queries.
  - The loader first tries a local snapshot or cached model files. If that fails, it retries by model name, which may require a Hugging Face download when network access is enabled.
- **Vector Storage (`ChromaDB`)**:
  - Uses explicit-vector collection `study_documents_v2` in `chroma_db/study-v2/`.
  - Upserts contain vector embeddings, document text, and metadata (`document_id`, `revision`, `filename`, `page`).
- **Safe Deletion Protocol**:
  - Writes a persistent deletion tombstone in `chroma_db/study-library.sqlite3` before beginning cleanup.
  - In-flight background jobs check this tombstone and discard newly computed vectors.
  - Cascades deletion to remove all matching chunk embeddings from ChromaDB and unlinks the raw file.

### 2.4. Chat Orchestration & Workflow (`src/chatbot/workflow.py`, `src/chatbot/nodes.py`, `src/chatbot/states.py`)

- **LangGraph workflow.** A single `chat_node` handles routing and answering.
  - **Intent classification.** Greetings and source-status questions can be answered locally. Explicit document references and short study requests with selected sources follow routing rules. Other requests use Groq for intent classification.
  - **General chat.** The answer prompt uses recent general chat history. A model response containing a PDF label such as `[S1]` raises a citation error.
  - **Document Retrieval & Grounded Answering**:
    - Queries ChromaDB with filtered document IDs and revision constraints.
    - Sends the retrieved excerpts to Groq with labels such as `[S1]` and `[S2]`.
    - Checks each recognized label against the retrieved passages. An unknown label raises `invalid_citation`. An answer without a label raises `missing_citation` unless it contains a recognized insufficient-evidence phrase.
    - Returns the filename, physical page number, and excerpt for each cited label. Readers can expand **Source passages** to check whether an excerpt supports the answer.

### 2.5. Persistence Layer (`src/chatbot/conversations.py`)

- **SQLite Database**: Managed in `chroma_db/study-conversations.sqlite3`.
- **Tables.** Each `conversations` row is keyed by `(owner, id)`. Its JSON `payload` contains the title, timestamps, selected document IDs, and messages with their text and citation metadata. The `conversation_imports` table records legacy imports.
- **History and model context.** A browser retaining its session cookie can reopen a saved conversation after a server restart. Empty conversations are hidden from the default listing. Old citations remain visible when a source is deleted or changes. When rebuilding model context, the server reuses an earlier document answer only if its selected sources and ready revisions still match.

---

## 3. Data Flow

### 3.1. Ingestion & Indexing Flow

```text
Browser sends PDF file ──► POST /upload
  └── Save to data/ or reuse an identical file under the same name
      ├── Already indexed and ready ──► 200 OK
      └── Processing needed ──► Queue background task if none is pending
                                └── 202 Accepted

Background task: DocumentLibrary.process_document()
  ├── Extract text with pypdf, keeping physical page numbers
  ├── Split each page into chunks and compute normalized MiniLM embeddings
  ├── Upsert vectors, text, and metadata into study_documents_v2
  └── Verify the index and mark the PDF ready in study-library.sqlite3
```

The browser polls `GET /documents` for progress. For a PDF already in the library, Process or Retry sends `POST /documents/{document_id}/process` to queue the same background task.

### 3.2. Chat & RAG Retrieval Flow

```text
User Message -> POST /chat
  │
  ▼
Acquire the in-process turn lock and load history from SQLite
  │
  ▼
LangGraph chat_node
  ├── Greeting or source status ──► Local reply
  ├── General question ───────────► Groq with recent general chat history
  │
  └── Document Query
        │
        ▼
      ChromaDB Retrieval (Filtered by active document_id & revision)
        │
        ▼
      Build Strict Citation Prompt
        │
        ▼
      ChatGroq LLM Generation
        │
        ▼
      Match citation labels to retrieved passages and recheck source revisions
        │
        ▼
      Persist Message & Citations to SQLite ──► Return Grounded Answer to UI
```

---

## 4. Continuous Integration & Testing

- **GitHub Actions Workflow (`.github/workflows/tests.yml`)**:
  - Triggers on `push` and `pull_request` to `main`, plus manual `workflow_dispatch`.
  - Matrix testing across Python `3.11` and `3.12` on `ubuntu-latest`.
  - Caches pip downloads and installs PyTorch from the CPU wheel index before installing `requirements.txt`.
  - Concurrency group cancels redundant in-progress runs on the same branch.
- **Unit Test Suites (`tests/`)**:
  - `tests/test_documents.py`: Ingestion, extraction, chunking, and offline retrieval.
  - `tests/test_document_deletion.py`: Safe deletion, cascading chunk removal, and tombstones.
  - `tests/test_conversations.py`: SQLite persistence, session isolation, turn locking, and draft states.
  - The workflow runs each suite in a separate process with `HF_HUB_OFFLINE=1` and `PYTHONPATH=src`. Their fixtures use temporary storage and replace Groq calls, embeddings, and the vector collection with test doubles. Dependency installation is a separate CI step.
