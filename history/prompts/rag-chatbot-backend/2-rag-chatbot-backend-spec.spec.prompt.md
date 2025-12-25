---
id: 2
title: RAG Chatbot Backend Spec
stage: spec
date: 2025-12-20
surface: agent
model: claude-sonnet-4-5-20250929
feature: rag-chatbot-backend
branch: 1-rag-chatbot-backend
user: user
command: sp.specify
labels: [spec,rag,chatbot,backend]
links:
  spec: specs/1-rag-chatbot-backend/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/1-rag-chatbot-backend/spec.md
  - specs/1-rag-chatbot-backend/checklists/requirements.md
tests:
  - none
---

## Prompt

```text
OBJECTIVE
Build a production-ready RAG chatbot backend for the AI-Native Book.
The system must use Cohere, Qdrant Cloud, and Neon Postgres and be fully
integrated with the existing frontend chatbot UI.

SCOPE
- Backend only
- ALL code must live inside `ai_backend/`
- No OpenAI usage (strictly forbidden)

TECH STACK
- Python 3.11+
- FastAPI
- Cohere (embeddings + generation)
- Qdrant Cloud (vector DB)
- Neon Serverless Postgres (chat history)

ENVIRONMENT VARIABLES (MANDATORY)
The backend MUST read credentials from environment variables exactly as follows:

DATABASE_URL=postgresql://<user>:<password>@<host>/<db>?sslmode=require
COHERE_API_KEY=your_cohere_api_key_here
QDRANT_URL=https://your-qdrant-cluster-url:6333
QDRANT_API_KEY=your_qdrant_api_key_here

DO NOT hardcode any credentials.
Provide `.env.example` with these variable names only.

CORE FUNCTIONALITY

1. RAG PIPELINE
- Ingest markdown/book content
- Create embeddings using Cohere
- Store embeddings in Qdrant
- Retrieve relevant chunks via similarity search
- Generate answers using Cohere strictly from retrieved context

2. SELECTED TEXT MODE (STRICT)
- If `selected_text` is provided:
  - Skip Qdrant search
  - Answer ONLY using the selected text
  - No external knowledge

3. API ENDPOINTS

POST /chat
- input: user_message, session_id, optional selected_text
- output: answer, sources

POST /ingest
- ingest book/docs content into Qdrant

GET /health
- service health check

4. DATABASE (Neon)
- Store chat sessions
- Store messages
- Store timestamps & metadata
- Use async Postgres client

5. QDRANT
- Auto-create collection if missing
- Use cosine similarity
- Store metadata (source, section, page)

6. PROJECT STRUCTURE

ai_backend/
 ├── app/
 │   ├── main.py
 │   ├
```

## Response snapshot

Created a comprehensive specification for the RAG chatbot backend. The spec includes:
- User stories prioritized by importance (P1-P3)
- Functional requirements (FR-001 to FR-015) covering all core functionality
- Key entities (ChatSession, ChatMessage, DocumentChunk, SourceReference)
- Success criteria with measurable outcomes (SC-001 to SC-007)
- Edge cases and acceptance scenarios

The specification ensures the backend will be built with the required technology stack (FastAPI, Cohere, Qdrant Cloud, Neon Postgres) and follows all constraints (no OpenAI, environment variables for credentials, selected text mode).

## Outcome

- ✅ Impact: Complete feature specification created for RAG chatbot backend
- 🧪 Tests: none
- 📁 Files: Created spec.md and requirements checklist
- 🔁 Next prompts: Ready for planning phase with /sp.plan
- 🧠 Reflection: Spec covers all required functionality with clear acceptance criteria

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): Standard spec creation
- Next experiment (smallest change to try): Begin implementation planning