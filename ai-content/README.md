# AI content

Notes and practical guidance for building AI-powered backend systems.

## Topics

- `llm-fundamentals.md` — tokens, context windows, model selection, and inference basics
- `prompt-engineering.md` — prompt structure, templates, and versioning
- `embeddings-and-vector-search.md` — embeddings, similarity search, and vector databases
- `retrieval-augmented-generation.md` — ingestion, chunking, retrieval, and grounded generation
- `ai-application-architecture.md` — integrating model APIs into backend services
- `agents-and-tool-use.md` — tool calling, workflows, and orchestration
- `evaluation-and-observability.md` — quality evaluation, tracing, and monitoring
- `safety-and-security.md` — data privacy, prompt injection, and output validation
- `production-readiness.md` — latency, reliability, caching, and cost management

## Design checklist

When adding an AI feature, define its expected quality and latency, choose an appropriate model, protect sensitive data, validate model output, and provide observability and fallback behavior. Treat model responses as untrusted input and keep authorization and business rules in application code.

## Important concepts to learn next

| Concept | What it does |
| --- | --- |
| System Prompt | Defines AI behavior |
| User Prompt | Provides user instructions |
| Query Rewriting | Makes queries context-aware |
| Query Expansion | Generates alternative search terms |
| Prompt Template | Creates dynamic prompts |
| Conversation Memory | Maintains conversation history |
| RAG | Retrieves relevant external knowledge |
| Tool Calling | Executes real-world operations |
| AI Agent | Coordinates reasoning and tool execution |
