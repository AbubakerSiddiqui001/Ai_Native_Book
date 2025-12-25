---
id: 1
title: Update AI Book Constitution
stage: constitution
date: 2025-12-18
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: Claude User
command: /sp.constitution
labels: [constitution, ai-book, rag-chatbot, setup]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

Project: AI-Native Book with Embedded RAG Chatbot

Purpose:
Create an AI-authored textbook using Claude Code and Spec-Kit Plus, deployed via Docusaurus to GitHub Pages, with an embedded RAG chatbot that answers questions strictly from the book content.

Core Principles:
- Spec-driven, AI-native content generation only
- No hallucinations; answers must be retrieval-grounded
- Minimal viable scope; demo-ready output
- Fully reproducible setup

Deliverables:
1. Book:
- Framework: Docusaurus
- Deployment: GitHub Pages
- Content authored via Claude Code
- Clear, technical, developer-focused writing

2. RAG Chatbot:
- Embedded in the book UI
- Backend: FastAPI
- SDK: OpenAI Agents / ChatKit
- DB: Neon Serverless Postgres
- Vector store: Qdrant Cloud (Free Tier)
- Supports full-book and selected-text Q&A

Standards:
- Markdown-first, version controlled
- Deterministic retrieval (defined chunking, top-k)
- Refuse answers outside retrieved context
- Secure env-based secrets

Constraints:
- Free-tier services only
- No extra UI features
- Token-efficient prompts
- GitHub Pages compatible

Success Criteria:
- Publicly deployed book
- Chatbot answers are verifiable and grounded
- Selected-text Q&A works correctly
- Demo-ready with no manual fixes

End.

## Response snapshot

Updated the constitution file with project-specific details for the AI-Native Book with Embedded RAG Chatbot project. The updated constitution now includes 6 core principles:

1. Spec-driven, AI-native content generation
2. No hallucinations; answers must be retrieval-grounded
3. Minimal viable scope; demo-ready output
4. Fully reproducible setup
5. Free-tier services only
6. Secure environment-based secrets

The constitution also includes Technology Stack Requirements and Development Workflow sections that align with the project requirements, as well as governance rules.

## Outcome

- ✅ Impact: Updated project constitution with specific principles for AI book project
- 🧪 Tests: No tests required for constitution update
- 📁 Files: Modified .specify/memory/constitution.md
- 🔁 Next prompts: Feature specification, planning, and task generation
- 🧠 Reflection: Constitution now properly defines project constraints and principles

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Begin feature specification