---
id: 3
title: RAG Chatbot Plan
stage: plan
date: 2025-12-20
surface: agent
model: claude-sonnet-4-5-20250929
feature: rag-chatbot-backend
branch: 1-rag-chatbot-backend
user: user
command: sp.plan
labels: [plan,rag,chatbot,backend]
links:
  spec: specs/1-rag-chatbot-backend/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/1-rag-chatbot-backend/plan.md
  - specs/1-rag-chatbot-backend/research.md
  - specs/1-rag-chatbot-backend/data-model.md
  - specs/1-rag-chatbot-backend/contracts/api-contract.yaml
  - specs/1-rag-chatbot-backend/quickstart.md
tests:
  - none
---

## Prompt

```text
GOAL
Design and implement a scalable RAG chatbot backend inside `ai_backend/`
that answers questions about the AI-Native Book using Cohere, Qdrant, and Neon.

PHASE 1: PROJECT SETUP
- Create `ai_backend/` folder structure
- Configure FastAPI application entry point
- Add requirements.txt
- Add .env.example
- Configure logging and CORS
- Add health check endpoint

PHASE 2: DATABASE (NEON POSTGRES)
- Design schema:
  - chat_sessions (id, created_at)
  - chat_messages (id, session_id, role, content, timestamp, metadata)
- Implement async Postgres connection
- Add database initialization utilities
- Ensure safe connection via DATABASE_URL env var

PHASE 3: VECTOR STORE (QDRANT)
- Connect to Qdrant Cloud using API key
- Auto-create collection if not exists
- Configure vector size based on Cohere embedding model
- Store:
  - embedding vector
  - chunk text
  - metadata (source, section, page)

PHASE 4: INGESTION PIPELINE
- Read book/docs markdown files
- Split text into semantic chunks
- Generate embeddings using Cohere
- Store embeddings + metadata in Qdrant
- Expose POST /ingest endpoint

PHASE 5: RAG QUERY PIPELINE
- Receive user query
- If selected_text is provided:
  - Skip Qdrant retrieval
  - Use selected_text as context
- Else:
  - Embed user query with Cohere
  - Retrieve top-k relevant chunks from Qdrant
- Build grounded prompt from retrieved context
- Generate answer using Cohere
- Return answer + sources

PHASE 6: CHAT API
- POST /chat
  - Inputs: user_message, session_id, optional selected_text
  - Outputs: answer, sources
- Persist conversation history in Neon
- Ensure strict context-only answering

PHASE 7: QUALITY & SAFETY
- Prevent hallucinations
- Handle empty or low-confidence retrieval
- Return fallback response if context not found
- Add structured error handling
- Add request/response validation

PHASE 8: FRONTEND INTEGRATION READINESS
- Enable CORS for frontend
- JSON-only APIs
- Stable response schema
- Backend remains frontend-agnostic

PHASE 9: LOCAL RUN & VALIDATION
- Run backend locally via Uvicorn
- Validate:
  - /health
  - /ingest
  - /chat
- Confirm Neon +
```

## Response snapshot

Completed the implementation planning for the RAG chatbot backend. Created the following artifacts:

1. plan.md: Implementation plan with technical context, constitution check, and project structure
2. research.md: Research findings on technology choices and alternatives
3. data-model.md: Database schema, vector store schema, and API models
4. contracts/api-contract.yaml: API contract specifications
5. quickstart.md: Setup and usage instructions

The plan follows all constitutional requirements (no OpenAI, proper tech stack, project structure in ai_backend/, etc.) and addresses all phases from the original goal. The architecture includes proper separation of concerns with API, services, models, and core components.

## Outcome

- ✅ Impact: Complete implementation plan created with all required artifacts
- 🧪 Tests: none
- 📁 Files: Created plan.md, research.md, data-model.md, API contracts, quickstart.md
- 🔁 Next prompts: Ready for task generation with /sp.tasks
- 🧠 Reflection: Plan covers all phases from original goal with proper architecture

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): Standard plan creation
- Next experiment (smallest change to try): Generate tasks from plan