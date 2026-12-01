# Offline Voice Booking Agent

A fully local, zero-API-key voice and text appointment booking system. Spoken requests from the browser are streamed over WebSockets, transcribed in-process with Whisper (`@huggingface/transformers`), handled by a local Ollama LLM with persistent PostgreSQL conversation memory, and committed to real appointments.

No audio, transcript, or document leaves the machine—and the API explicitly refuses to start if remote LangSmith/LangChain tracing variables are enabled.

---

## Architecture

```text
Browser (React + Vite)
  │  Mic audio (WebM/Opus) via WS /api/voice/:callId
  ▼
Fastify API (apps/api, :3001)
  ├── ffmpeg-static ──► Local Whisper ONNX (Xenova/whisper-base.en)
  ├── ChatOllama (gemma3) + last 10 turns ──► Reply + structured booking commit
  ├── Optional Tool Agent (BOOKING_AGENT=true, qwen2.5:7b-instruct)
  └── PostgreSQL + Prisma (calls, conversations, appointments, RAG chunks)
```

Alongside the primary voice and booking flow, the monorepo includes:
- **Document Q&A (`apps/api/src/services/rag.service.ts`)**: Local RAG pipeline using LangChain (`RecursiveCharacterTextSplitter`, `OllamaEmbeddings` with `nomic-embed-text`, custom `PrismaVectorStore`, and LCEL retrieval).
- **Terminal Agent CLI (`agent/`)**: Standalone LangChain/LangGraph (`createAgent` and `StateGraph`) coding assistant confined to `AGENT_ROOT` with human approval before file writes.

---

## Core Capabilities

- **End-to-End Local Voice Pipeline**: Captures microphone audio in the browser, decodes to 16 kHz mono PCM via bundled `ffmpeg-static`, and transcribes locally with `transformers.js`.
- **Stateful Multi-Turn Booking**: Persists conversations in PostgreSQL so callers can reference earlier turns, confirm slots, or correct their name/contact details after an initial commit.
- **Two Booking Modes**:
  - *Default (`BOOKING_AGENT=false`)*: Fast `gemma3` conversational reply followed by schema-constrained extraction (`withStructuredOutput`) and `chrono-node` slot normalization.
  - *Tool-Calling Agent (`BOOKING_AGENT=true`)*: Opt-in LangChain tool loop (`check_availability`, `book_appointment`) using `qwen2.5:7b-instruct` with transactional slot locking and confirmation guards.
- **Graceful Degradation**: Enforces configurable Ollama timeouts (`OLLAMA_TIMEOUT_MS` / `BOOKING_AGENT_TIMEOUT_MS`) with `AbortSignal` request cancellation and scripted fallback responses.
- **Standalone Voice Harness**: Includes a dependency-free browser test client at `/voice-harness.html` for exercising the WebSocket pipeline and inspecting per-stage latency.

---

## Tech Stack

| Component | Technology |
|---|---|
| Backend API | Fastify, TypeScript, `@fastify/websocket`, `@fastify/multipart` |
| Speech-to-Text | `@huggingface/transformers` (Whisper ONNX), `ffmpeg-static` |
| LLM & Orchestration | Ollama, `@langchain/core`, `@langchain/ollama`, `@langchain/langgraph` |
| Database | PostgreSQL, Prisma ORM |
| Frontend | React 18, Vite, Tailwind CSS, shadcn/ui, TanStack Query |
| Testing | Vitest (offline unit and contract suites) |

---

## Repository Layout

```text
.
├── apps/
│   ├── api/          # Fastify server, voice/booking/RAG services, Prisma schema & tests
│   └── web/          # React + Vite UI (Voice Agent, Booking, RAG Demo, /voice-harness.html)
├── agent/            # Standalone LangChain/LangGraph sandboxed CLI agent
├── docs/             # Architecture notes, LangChain fit assessment, and booking agent design
├── QUICKSTART.md     # Step-by-step setup guide
└── OLLAMA_RAG_README.md
```

---

## Getting Started

### Prerequisites
- **Node.js** 20+
- **PostgreSQL** instance
- **[Ollama](https://ollama.com)** running locally (`ollama serve`)

### 1. Pull Required Models

```bash
ollama pull gemma3
ollama pull nomic-embed-text

# Optional: only required for BOOKING_AGENT=true or the CLI agent in agent/
ollama pull qwen2.5:7b-instruct
```

### 2. Configure & Start the API (`http://localhost:3001`)

```bash
cd apps/api
cp .env.example .env   # Set DATABASE_URL and model/timeout options
npm install
npx prisma migrate dev
npm run dev
```

### 3. Start the Web App (`http://localhost:8080`)

```bash
cd apps/web
cp .env.example .env.development
npm install
npm run dev
```

On first voice transcription, the configured Whisper model (`WHISPER_MODEL`, default `Xenova/whisper-base.en`) is downloaded once from Hugging Face Hub and cached locally.

---

## API Endpoints

```text
GET    /health
GET    /api/voice/quota              # Monthly usage stats
POST   /api/voice/start              # Open a call session (returns callId)
POST   /api/voice/end                # Close call and persist duration/transcript
WS     /api/voice/:callId            # Stream audio in; transcripts, state & bookings out

GET    /api/booking/availability     # Available slots for ?date=YYYY-MM-DD
GET    /api/booking/appointments     # List booked appointments
POST   /api/booking/appointments     # Create an appointment directly
POST   /api/booking/chat             # Text-based booking conversation

POST   /api/rag/upload               # Ingest PDF, DOCX, or TXT document
POST   /api/rag/query                # Query uploaded documents with citations
DELETE /api/rag/documents/:fileId    # Remove an ingested document
```

---

## Further Reading

- [`QUICKSTART.md`](QUICKSTART.md) — Walkthrough for running and testing locally
- [`OLLAMA_RAG_README.md`](OLLAMA_RAG_README.md) — RAG pipeline details and configuration
- [`docs/booking-agent-design.md`](docs/booking-agent-design.md) — Tool-calling booking agent design and latency benchmarks
- [`docs/langchain-architecture.md`](docs/langchain-architecture.md) — LangChain/LangGraph architecture decisions
- [`agent/README.md`](agent/README.md) — Terminal coding agent usage and configuration
