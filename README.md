<div align="center">

<img src="docs/assets/hero.jpg" alt="Enterprise RAG Knowledge Assistant: ask your PDFs questions and get grounded answers with page-level citations" width="100%"/>

<a href="#-quick-start">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=A78BFA&center=true&vCenter=true&width=720&lines=Upload+a+PDF+%E2%86%92+ask+a+question+%E2%86%92+get+a+cited+answer;Semantic+search+with+Qdrant+%2B+MiniLM+embeddings;Grounded+LLM+answers.+No+citation%2C+no+answer.;AI+topic+discovery+%2B+suggested+questions;FastAPI+%C2%B7+React+19+%C2%B7+TypeScript+%C2%B7+OpenAI" alt="Typing SVG" />
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
<br/>
![Qdrant](https://img.shields.io/badge/Qdrant-Vector_DB-DC244C?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-Structured_Outputs-412991?style=for-the-badge&logo=openai&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Sentence--Transformers-MiniLM-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens)

<br/>

**[✨ Features](#-features)** &nbsp;·&nbsp;
**[🔄 How It Works](#-how-it-works)** &nbsp;·&nbsp;
**[🏗 Architecture](#-architecture)** &nbsp;·&nbsp;
**[🛡 Anti-Hallucination](#-anti-hallucination-design)** &nbsp;·&nbsp;
**[📡 API](#-api-reference)** &nbsp;·&nbsp;
**[🚀 Quick Start](#-quick-start)** &nbsp;·&nbsp;
**[🧠 Engineering](#-engineering-highlights)**

</div>

---

## 💡 The Problem & The Solution

<table>
<tr>
<td width="50%" valign="top">

### 😩 The problem
Company knowledge lives in **PDFs**: handbooks, policies, manuals, guides. Finding one fact means scrolling through dozens of pages.

General-purpose chatbots don't know your documents, and when they don't know something they **confidently make it up**.

</td>
<td width="50%" valign="top">

### ✅ The solution
A **RAG assistant** that answers *only* from your documents:

- 🔎 **Finds** relevant passages with semantic search
- 🤖 **Answers** using only those passages
- 📍 **Cites** the exact file and page
- 🙅 **Refuses** when the answer isn't in the documents

</td>
</tr>
</table>

> [!TIP]
> The repo ships with two sample PDFs, a fictional company knowledge base (*Northstar Enterprise*) and a university student handbook, so you can try it straight away.

---

## 📊 At a Glance

<div align="center">

| 🧩 **9** | 📡 **8** | 🛡️ **7** | 🧬 **384** | ⚡ **~3.4k** |
|:---:|:---:|:---:|:---:|:---:|
| backend services | REST endpoints | hallucination safeguards | embedding dimensions | lines of Python + TypeScript |

</div>

---

## ✨ Features

<table>
<tr>
<td width="33%" valign="top">

### 📄 Smart Ingestion
- PDF validation with **magic-byte**, size (20 MB) and encryption checks
- **Page-aware** extraction (PyMuPDF)
- **Word-safe** overlapping chunks
- **Rollback** if any storage step fails

</td>
<td width="33%" valign="top">

### 🔍 Grounded Q&A
- **Semantic search** over Qdrant
- **Similarity threshold** (≥ 0.30)
- Answers with **file + page citations**
- **3 follow-up questions** per answer

</td>
<td width="33%" valign="top">

### 🗺️ AI Topic Discovery
- Automatic **document summary**
- **3–12 topics** with page references
- **3–5 suggested questions** per topic
- Click a question to **ask it instantly**

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 💬 Chat Experience
- **Multiple conversations** + sidebar
- **Search** conversation history
- **Regenerate** & **copy** answers
- Live **backend health** indicator

</td>
<td width="33%" valign="top">

### 📚 Document Library
- List, inspect and **delete** documents
- **Cascading delete** across PDF, metadata, chunks and vectors
- Upload stats: pages, characters, chunks

</td>
<td width="33%" valign="top">

### 🔐 Security
- **PIN login** with constant-time comparison
- **Signed JWT** sessions (HS256)
- Protected routers via **FastAPI dependencies**
- CORS locked to the frontend origin

</td>
</tr>
</table>

<!--
## 🎬 Demo
Add a GIF or screenshots here, for example:
<div align="center"><img src="docs/assets/demo.gif" width="90%"/></div>
-->

---

## 🔄 How It Works

<div align="center">
<img src="docs/assets/how-it-works.jpg" alt="How it works: Upload and index, Retrieve, Answer and verify" width="100%"/>
</div>

---

## 🏗 Architecture

<div align="center">
<img src="docs/assets/pipeline.svg" alt="Detailed RAG pipeline" width="100%"/>
</div>

<br/>

```mermaid
flowchart LR
    subgraph FE["🖥️ Frontend · React 19 + TS"]
        UI["💬 Chat"]
        LIB["📚 Library"]
        TOP["🗺️ Topic Explorer"]
    end

    subgraph BE["⚡ FastAPI"]
        AUTH["🔑 /auth"]
        GUARD{{"🛡️ JWT Guard"}}
        DOCS["📄 /documents"]
        CHAT["💬 /chat"]
    end

    subgraph SV["🧩 Services"]
        PDF["PyMuPDF"]
        CH["Chunker"]
        EMB["MiniLM-L6-v2"]
        RET["Retriever"]
        LLM["LLM Service"]
        TD["Topic Discovery"]
    end

    subgraph ST["💾 Storage"]
        QD[("Qdrant")]
        JS[("JSON")]
        FS[("PDF files")]
    end

    OAI[["☁️ OpenAI"]]

    UI --> AUTH
    UI & LIB & TOP --> GUARD
    GUARD --> DOCS & CHAT
    DOCS --> PDF --> CH --> EMB --> QD
    DOCS --> TD --> OAI
    DOCS --> JS & FS
    CHAT --> RET --> EMB
    RET --> QD
    CHAT --> LLM --> OAI

    classDef fe fill:#0c4a6e,stroke:#38bdf8,color:#e0f2fe
    classDef be fill:#134e4a,stroke:#2dd4bf,color:#ccfbf1
    classDef sv fill:#312e81,stroke:#818cf8,color:#e0e7ff
    classDef st fill:#4c1d95,stroke:#a78bfa,color:#ede9fe
    classDef ext fill:#831843,stroke:#f472b6,color:#fce7f3
    class UI,LIB,TOP fe
    class AUTH,GUARD,DOCS,CHAT be
    class PDF,CH,EMB,RET,LLM,TD sv
    class QD,JS,FS st
    class OAI ext
```

<details>
<summary><b>📤 Click to see the upload sequence</b></summary>
<br/>

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant API as FastAPI
    participant P as PyMuPDF
    participant T as Topic Discovery
    participant C as Chunker
    participant E as Embedder
    participant Q as Qdrant

    U->>API: Upload PDF
    API->>API: Validate type · magic bytes · size
    API->>P: Extract text page by page
    API->>T: Summary + topics + questions
    Note right of T: Failure here never<br/>blocks the upload
    API->>C: 1000-char chunks, 150 overlap
    C->>E: Encode → 384-dim vectors
    E->>Q: Upsert with uuid5 IDs
    API-->>U: Metadata · topics · chunk count
```
</details>

<details>
<summary><b>💬 Click to see the question-answering sequence</b></summary>
<br/>

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant API as FastAPI
    participant E as Embedder
    participant Q as Qdrant
    participant L as OpenAI

    U->>API: question, top_k
    API->>E: Embed question
    E->>Q: Top-K cosine search
    Q-->>API: Chunks + scores
    API->>API: Keep score ≥ 0.30
    API->>L: Context labelled S1…Sn + JSON schema
    L-->>API: answerable · answer · source_ids · related_questions
    API->>API: Verify IDs, map to file + page
    API-->>U: Answer + citations + follow-ups
```
</details>

---

## 🛡 Anti-Hallucination Design

> [!IMPORTANT]
> **No verified citation, no answer.** Grounding is enforced in the code at several layers, not just asked for in the prompt.

```mermaid
flowchart TD
    Q(["❓ User question"]) --> R["🔎 Retrieve top-K chunks"]
    R --> F{"Any chunk with<br/>score ≥ 0.30?"}
    F -- No --> X["🙅 'I couldn't find relevant information'"]
    F -- Yes --> L["🤖 LLM answers ONLY from S1…Sn<br/>(strict JSON schema)"]
    L --> A{"answerable = true?"}
    A -- No --> X
    A -- Yes --> V{"Do the cited source IDs<br/>actually exist?"}
    V -- None valid --> X
    V -- Yes --> OK["✅ Answer + verified file/page citations"]

    classDef bad fill:#7f1d1d,stroke:#f87171,color:#fee2e2
    classDef good fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef step fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff
    class X bad
    class OK good
    class R,L step
```

| # | Layer | Safeguard |
|:-:|---|---|
| 1 | 🔎 **Retrieval** | A similarity threshold drops weakly related chunks before the LLM sees them |
| 2 | 📝 **Prompt** | Strict rules: answer only from the supplied context, never invent facts or IDs |
| 3 | 🧱 **Structured Output** | A strict JSON schema forces an explicit `answerable` boolean |
| 4 | 🆔 **Source Verification** | Every returned `source_id` is checked against the chunks actually sent |
| 5 | 🚧 **Refusal Gate** | `answerable: false` **or** zero valid sources → no answer, no citations |
| 6 | 🎯 **Citation Filtering** | Only chunks the LLM actually cited are returned, de-duplicated by (file, page) |
| 7 | 📑 **Topic Validation** | Page numbers from topic discovery are checked against the real PDF pages |

---

## 🛠 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,react,ts,vite,css,git&theme=dark" />

</div>

<br/>

| Layer | Technology | Why I chose it |
|---|---|---|
| 🖥️ **Frontend** | React 19 · TypeScript · Vite | Type-safe UI and a fast dev loop |
| ⚡ **API** | FastAPI · Pydantic · Uvicorn | Async, automatic validation, OpenAPI docs for free |
| 📖 **PDF** | PyMuPDF | Fast, accurate, page-level text extraction |
| 🧬 **Embeddings** | `all-MiniLM-L6-v2` | Runs locally: free, fast, private |
| 🗄️ **Vector DB** | Qdrant (embedded) | Production-grade engine with zero infrastructure |
| 🤖 **LLM** | OpenAI Responses API | Structured Outputs give a guaranteed JSON shape |
| 🔐 **Auth** | PyJWT · `secrets` | Stateless sessions, protection against timing attacks |
| ⚙️ **Config** | pydantic-settings | Typed, validated `.env` loading |

<details>
<summary><b>📈 Codebase composition</b></summary>
<br/>

```mermaid
pie showData
    title Lines of code (non-blank)
    "Python (backend)" : 1543
    "TypeScript / TSX (frontend)" : 1887
    "CSS (styling)" : 4132
```
</details>

---

## 🧠 Engineering Highlights

<details>
<summary><b>✂️ Word-safe overlapping chunking</b></summary>
<br/>

Chunks are 1,000 characters with a 150-character overlap. Boundaries snap back to the nearest space (if it's within the last 30%), so words are never cut in half. Chunks never cross a page, so **every citation points to exactly one page**.

```python
if end < text_length:
    boundary = text.rfind(" ", start, end)
    if boundary > start + chunk_size * 0.7:
        end = boundary
```
</details>

<details>
<summary><b>🆔 Verifiable citations with source IDs</b></summary>
<br/>

Each retrieved chunk is labelled `S1…Sn` before it's sent to the LLM. The model returns the IDs it used, and the backend **discards any ID that wasn't actually sent**. Hallucinated citations can't reach the user.

```python
valid_source_ids = {f"S{i}" for i, c in enumerate(retrieved_chunks, 1) if c.get("text")}
verified = [s for s in source_ids if s in valid_source_ids]
if not answerable or not verified:
    return {"answerable": False, "source_ids": [], ...}
```
</details>

<details>
<summary><b>🧱 Strict structured outputs</b></summary>
<br/>

The LLM must return JSON that matches a strict schema (`additionalProperties: false`). That removes fragile free-text parsing and gives a machine-readable `answerable` signal.

```json
{ "answerable": true, "answer": "...", "source_ids": ["S1","S3"], "related_questions": ["...","...","..."] }
```
</details>

<details>
<summary><b>♻️ Rollback on partial failure</b></summary>
<br/>

The upload writes to four places: the PDF file, metadata, chunks and vectors. If any write fails, a best-effort rollback removes everything already written, so the system never ends up half-indexed.
</details>

<details>
<summary><b>💾 Atomic JSON writes</b></summary>
<br/>

Metadata and chunks are written to a temp file and then swapped in with `Path.replace()`, an atomic rename. A crash mid-write can't corrupt the store.
</details>

<details>
<summary><b>🔁 Idempotent vector IDs</b></summary>
<br/>

Qdrant point IDs are derived with `uuid5(NAMESPACE_URL, chunk_id)`, so re-indexing the same chunk overwrites it instead of creating duplicates.
</details>

<details>
<summary><b>🔐 Timing-safe authentication</b></summary>
<br/>

The PIN is compared with `secrets.compare_digest` (constant time), so response timing can't leak how many digits were correct. A successful login returns a signed HS256 JWT with a configurable expiry. Protected routers are guarded once, at registration:

```python
app.include_router(chat.router, prefix="/api/v1/chat",
                   dependencies=[Depends(get_current_user)])
```
</details>

<details>
<summary><b>🧯 Fault-isolated topic discovery</b></summary>
<br/>

Topic discovery is a "nice-to-have" LLM call, so it's wrapped separately. If it fails, the status is recorded as `failed` and the core RAG indexing continues. Long documents are trimmed to about 100k characters **at page boundaries**, so no page is cut mid-sentence.
</details>

---

## 🧩 Challenges & Solutions

| Challenge | Solution |
|---|---|
| LLMs invent answers when context is missing | Explicit `answerable` flag + refusal gate + similarity threshold |
| LLMs invent citations | Opaque `S1…Sn` IDs checked against what was actually retrieved |
| Citations pointing to the wrong page | Page-scoped chunking: a chunk never spans two pages |
| Words split across chunks hurt retrieval | Word-boundary snapping + 150-char overlap |
| Optional AI step could break uploads | Topic discovery isolated with its own error handling |
| Partial writes leave orphaned data | Cascading rollback + atomic file writes |
| Users don't know what to ask | Auto-generated topics, suggested questions, follow-ups |

---

## 📡 API Reference

> [!NOTE]
> Interactive Swagger docs are served at **`http://localhost:8000/docs`**.

| Method | Endpoint | Auth | Description |
|:---:|---|:---:|---|
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | `/api/v1/health` | — | Health check |
| ![POST](https://img.shields.io/badge/POST-3b82f6?style=flat-square) | `/api/v1/auth/verify-pin` | — | Exchange the PIN for a JWT |
| ![POST](https://img.shields.io/badge/POST-3b82f6?style=flat-square) | `/api/v1/documents/upload` | 🔒 | Upload and fully process a PDF |
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | `/api/v1/documents/` | 🔒 | List documents |
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | `/api/v1/documents/{id}` | 🔒 | Details, summary and topics |
| ![DELETE](https://img.shields.io/badge/DELETE-ef4444?style=flat-square) | `/api/v1/documents/{id}` | 🔒 | Delete a document and all its data |
| ![POST](https://img.shields.io/badge/POST-3b82f6?style=flat-square) | `/api/v1/chat/ask` | 🔒 | Ask a grounded question |

<details>
<summary><b>🔑 Example: log in</b></summary>

```bash
curl -X POST http://localhost:8000/api/v1/auth/verify-pin \
  -H "Content-Type: application/json" \
  -d '{"pin": "1234"}'
```
```json
{ "success": true, "access_token": "eyJhbGciOi...", "token_type": "bearer", "expires_in": 43200, "message": "Access granted successfully." }
```
</details>

<details>
<summary><b>📤 Example: upload a PDF</b></summary>

```bash
curl -X POST http://localhost:8000/api/v1/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@Northstar_Enterprise_Fictional_Knowledge_Base.pdf"
```
</details>

<details>
<summary><b>💬 Example: ask a question</b></summary>

```bash
curl -X POST http://localhost:8000/api/v1/chat/ask \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question": "What are the customer support hours?", "top_k": 5}'
```

Response shape (values shortened for illustration):

```json
{
  "question": "What are the customer support hours?",
  "answer": "...",
  "sources": [
    { "filename": "Northstar_Enterprise_Fictional_Knowledge_Base.pdf", "page_number": 4, "similarity_score": 0.71 }
  ],
  "retrieved_chunks": [ "..." ],
  "total_results": 1,
  "related_questions": ["...", "...", "..."]
}
```
</details>

---

## 🚀 Quick Start

**Prerequisites:** Python 3.11+ · Node.js 20+ · an OpenAI API key

```bash
# 1. Clone
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

<table>
<tr>
<td width="50%" valign="top">

**⚡ Backend** (terminal 1)

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your keys
uvicorn app.main:app --reload --port 8000
```

</td>
<td width="50%" valign="top">

**🖥️ Frontend** (terminal 2)

```bash
cd frontend
npm install
npm run dev
```

Then open **http://localhost:5173** 🎉

</td>
</tr>
</table>

> [!NOTE]
> On Windows, activate the virtual environment with `.venv\Scripts\activate`. On the first run, the embedding model (~90 MB) downloads automatically.

### ⚙️ Configuration: `backend/.env`

Copy `backend/.env.example` to `backend/.env` and fill it in:

```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-6-luna
ACCESS_PIN=1234
SESSION_SECRET_KEY=replace-with-a-long-random-string
SESSION_EXPIRY_HOURS=12
```

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `OPENAI_API_KEY` | ✅ | — | OpenAI API key |
| `OPENAI_MODEL` | | `gpt-6-luna` | Model for answers and topic discovery |
| `ACCESS_PIN` | ✅ | — | Shared login PIN |
| `SESSION_SECRET_KEY` | ✅ | — | JWT signing secret |
| `SESSION_EXPIRY_HOURS` | | `12` | Session lifetime |

> [!CAUTION]
> Never commit `.env`. Generate a strong secret with `python -c "import secrets; print(secrets.token_urlsafe(48))"`.

Optional: copy `frontend/.env.example` to `frontend/.env` to change the API URL.

---

## 📁 Project Structure

<details>
<summary><b>Click to expand</b></summary>

```
era/
├── backend/
│   ├── app/
│   │   ├── main.py                      # App, CORS, router registration
│   │   ├── core/
│   │   │   ├── config.py                # Typed settings from .env
│   │   │   └── security.py              # JWT creation & validation
│   │   ├── api/routes/
│   │   │   ├── auth.py                  # PIN → JWT
│   │   │   ├── health.py                # Health check
│   │   │   ├── documents.py             # Upload · list · details · delete
│   │   │   └── chat.py                  # Grounded Q&A
│   │   └── services/
│   │       ├── pdf_service.py           # PyMuPDF extraction
│   │       ├── chunking_service.py      # Word-safe overlapping chunks
│   │       ├── embedding_service.py     # Sentence-Transformers
│   │       ├── vector_store.py          # Qdrant collection & search
│   │       ├── retrieval_service.py     # Query embedding + threshold
│   │       ├── llm_service.py           # Grounded answer generation
│   │       ├── topic_discovery_service.py
│   │       ├── document_service.py      # Metadata store
│   │       └── chunk_store.py           # Chunk store
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── App.tsx                      # Auth, chat, navigation, analytics
│       ├── components/
│       │   ├── chat/ChatWindow.tsx
│       │   └── documents/
│       │       ├── FileUploader.tsx
│       │       └── DocumentLibrary.tsx  # Library + topic explorer
│       ├── services/                    # Typed API clients
│       └── styles/global.css
├── docs/
│   ├── assets/                          # README images
│   └── design/                          # HTML sources for the images
└── *.pdf                                # Sample documents
```
</details>

---

## 🗺 Roadmap

- [x] PDF ingestion with validation and page-aware extraction
- [x] Word-safe chunking + local embeddings
- [x] Qdrant vector search with similarity threshold
- [x] Grounded answers with verified citations
- [x] AI topic discovery and suggested questions
- [x] PIN + JWT authentication
- [x] Multi-conversation chat UI
- [ ] 🔀 Hybrid search (BM25 + vectors) and cross-encoder re-ranking
- [ ] 📏 Retrieval evaluation (precision@k, faithfulness) to calibrate the threshold
- [ ] ⚡ Streaming responses
- [ ] 💾 Persistent chat history and usage analytics
- [ ] 📝 DOCX/TXT support and OCR for scanned PDFs
- [ ] 🐳 Docker Compose and cloud deployment

---

## 🎓 What I Learned

- **RAG is a retrieval problem first.** Answer quality depends mostly on chunking and retrieval, not on the LLM.
- **Prompts aren't guarantees.** Real reliability comes from validating LLM output in code (schemas, ID checks, refusal gates).
- **Citations need structure.** Keeping page boundaries through the whole pipeline is what makes citations trustworthy.
- **Isolate optional AI features**, so one flaky model call can't take down a core workflow.

---

<div align="center">

### 👋 Let's connect

<!-- Replace the links below with your own -->
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/<your-profile>)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/<your-username>)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:<your-email>)

⭐ **If you found this project interesting, please give it a star!** ⭐

<img src="docs/assets/footer.svg" width="100%"/>

</div>
