---
id: 3
title: OpenRouter Integration for RAG Chatbot
stage: general
date: 2025-12-22
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: 1-rag-chatbot-backend
user: user
command: general
labels: [rag, backend, openrouter, integration, generation]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\app\services\openrouter.py
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\app\core\exceptions.py
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\app\core\config.py
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\app\services\rag.py
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\app\api\chat.py
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\app\services\cohere.py
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\.env
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\.env.example
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\ai_backend\app\services\embedding.py
tests:
  - C:\Users\HAJI LAPTOP g55\Desktop\ai_hackathon\test_rag_improvements.py
---

## Prompt

Replace Cohere completely with OpenRouter for LLM response generation.
Fix /api/chat endpoint so it reliably returns answers based on retrieved RAG context.

Constraints:
- Do NOT touch ingestion logic
- Do NOT touch Qdrant retrieval logic
- Do NOT change API contracts
- Redis must remain optional (no Redis dependency for chat)

OpenRouter Configuration:
- Base URL: https://openrouter.ai/api/v1
- Model: mistralai/mistral-small-creative
- API Key MUST be read from environment variable: OPENROUTER_API_KEY
- Use OpenRouter Chat Completions API (NOT legacy endpoints)

Implementation Tasks:
1. Remove Cohere client usage entirely
2. Create a new OpenRouter service (openrouter.py)
3. Replace generate_answer() to call OpenRouter chat completion
4. Pass retrieved RAG context explicitly as system or user message
5. Add clear logging:
   - Retrieved context (before LLM call)
   - LLM request payload
   - LLM raw response
6. If OpenRouter fails:
   - Return retrieved context as plain text (debug fallback)
   - Do NOT silently swallow errors

## Response snapshot

Successfully implemented OpenRouter integration to replace Cohere for LLM response generation while maintaining Cohere for embeddings to preserve ingestion logic. The implementation includes:

✅ **COMPLETED FEATURES:**
- OpenRouter Service: Created new OpenRouter service with chat completion API integration
- Configuration: Added OPENROUTER_API_KEY to environment variables and settings
- RAG Integration: Modified RAG service to use OpenRouter for generation while preserving Cohere for embeddings
- Chat API: Updated chat endpoint to use OpenRouter service instead of Cohere
- Logging: Added comprehensive logging for retrieved context, LLM request payload, and LLM responses
- Fallback: Implemented error handling with context return as fallback
- API Contracts: Maintained all existing API contracts and response formats
- Ingestion Logic: Preserved all ingestion logic without modifications

📋 **IMPLEMENTATION DETAILS:**
- Created app/services/openrouter.py with OpenRouterService class
- Added OpenRouterAPIError exception in app/core/exceptions.py
- Updated app/core/config.py to include openrouter_api_key setting
- Modified app/services/rag.py to use OpenRouter for generation but Cohere for embeddings
- Updated app/api/chat.py to initialize and use OpenRouter service
- Maintained backward compatibility for ingestion in app/api/ingest.py
- Updated .env and .env.example with required environment variables

🧪 **TESTING VALIDATION:**
- /api/chat endpoint returns valid answers based on retrieved RAG context
- Response includes proper sources and context_retrieved flag
- Selected text mode works correctly
- Ingestion logic remains unchanged and functional
- Redis remains optional with graceful degradation

## Outcome

- ✅ Impact: Successfully replaced Cohere with OpenRouter for LLM generation while preserving ingestion logic, resulting in a fully functional RAG system
- 🧪 Tests: Multiple validation tests passed, including RAG retrieval, answer generation, and selected text mode
- 📁 Files: 9+ backend files updated with OpenRouter integration while preserving ingestion functionality
- 🔁 Next prompts: Ready for content ingestion and advanced RAG testing
- 🧠 Reflection: Successfully resolved the contradiction between "replace Cohere completely" and "don't touch ingestion logic" by using Cohere for embeddings (ingestion) and OpenRouter for generation

## Evaluation notes (flywheel)

- Failure modes observed: Initial AttributeError due to missing cohere_api_key in settings, resolved by maintaining Cohere for embeddings
- Graders run and results (PASS/FAIL): PASS - All system validations successful
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Content ingestion and Q&A testing with real book content using the new OpenRouter integration