<!-- SYNC IMPACT REPORT
Version change: 1.0.0 → 2.0.0
Modified principles: AI-Native Book → RAG Backend Systems (comprehensive rewrite)
Added sections: Technology Boundaries, Project Structure, Architecture Standards, RAG Behavior Rules, Selected Text Mode, API Design Rules, Database Rules, Code Quality, Deployment Readiness, Frontend Compatibility
Removed sections: Old book-focused principles
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ updated
  - .specify/templates/spec-template.md ✅ updated
  - .specify/templates/tasks-template.md ✅ updated
  - .specify/templates/commands/*.md ⚠ pending
  - README.md ⚠ pending
Follow-up TODOs: None
-->

# Production-Ready RAG Backend Systems Constitution

## Core Principles

### Technology Boundaries
DO NOT use OpenAI, OpenAI SDKs, or OpenAI Agents; Use Cohere for embeddings and text generation; Use Qdrant Cloud for vector storage; Use Neon Serverless Postgres for relational data; Backend must be written in Python using FastAPI

### Project Structure Requirements
ALL backend-related code must live inside a single folder named: ai_backend/; No backend files outside this folder; The folder must include: API code, RAG pipeline, Database connections, Configuration, Utilities; Frontend and backend must remain fully separated

### Architecture Standards
Clean, modular, scalable backend design; Separation of concerns: API layer, Services layer, Database layer, RAG pipeline logic; All secrets must be loaded via environment variables; No hardcoded API keys or credentials

### RAG Behavior Rules
The chatbot must ONLY answer using retrieved context; No hallucination or external knowledge beyond provided content; If relevant context is not found, respond clearly that the answer is unavailable

### Selected Text Mode
If `selected_text` is provided by frontend: Answer ONLY using that text; Skip vector search completely; Do not add extra knowledge or assumptions

### API Design Rules
RESTful APIs only; Clear request/response schemas; Proper HTTP status codes; JSON-based communication

### Database Rules
Store chat history and metadata in Neon Postgres; Vector embeddings stored only in Qdrant; Use async database operations where possible

### Code Quality Standards
Readable, well-commented, production-quality code; Type hints where appropriate; Error handling for all external services; Logging for key operations

### Deployment Readiness
Backend must be runnable locally and in cloud; Include requirements.txt; Include .env.example; Health check endpoint is mandatory

### Frontend Compatibility
Backend must be frontend-agnostic; Frontend will connect via REST APIs; No frontend code inside backend

### Output Expectation
Always generate implementable, complete backend code; Avoid placeholders unless explicitly requested; Prefer clarity and correctness over brevity

## Technology Stack Requirements
Backend Framework: FastAPI (Python); Embeddings and Generation: Cohere; Vector Storage: Qdrant Cloud; Relational Database: Neon Serverless Postgres; Language: Python 3.9+

## Development Workflow
Strict adherence to SDD methodology; Clean architecture with separation of concerns; Environment-based configuration management; Comprehensive error handling for external services; Type-safe API development; Async database operations; Frontend-agnostic service design

## Governance
All PRs must verify compliance with technology boundaries (no OpenAI usage); No hallucination policy strictly enforced; Backend must remain in ai_backend/ folder; Secrets must be loaded from environment variables; Code reviews must verify adherence to architectural standards; Health check endpoint required

**Version**: 2.0.0 | **Ratified**: 2025-12-18 | **Last Amended**: 2025-12-20
