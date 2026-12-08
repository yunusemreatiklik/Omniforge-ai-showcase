# Architecture and engineering decisions

[Back to overview](../README.md)

OmniForge AI is a Windows-oriented, single-user local AI workspace. It integrates agent workflow and document retrieval components through a central gateway, with optional advanced adapters.

| Layer | Design |
|---|---|
| Workspace | English/Turkish browser interface; local results and task history |
| Orchestration | Native or LangGraph workflows; bounded queue and resource-aware serial fallback |
| Policy & privacy | OPA or native policy screening; Presidio/spaCy redaction where selected |
| Documents | Trusted input conversion via native parsers, MarkItDown or Docling; optional Tesseract OCR |
| Retrieval | BM25/lexical and semantic retrieval, local embeddings and Qdrant, optional NetworkX graph assistance |
| Evidence selection | Local llama.cpp model via a protected proxy; validated evidence IDs and canonical excerpts or abstention |
| Agent integration | AgentForge specialist workflows, optional Pydantic AI agreement and MCP verification |
| Observation | OpenTelemetry tracing, selected step timings and read-only Playwright inspection of fixed local dashboards |
| Evaluation | Deterministic evidence contracts, RapidFuzz reference similarity and separate Promptfoo policy regression |

The validated stack had five managed loopback listeners. This local boundary is not a public authentication or tenant-isolation solution. The model output is not executed as commands. Optional libraries are not necessarily invoked in every request.

## Design trade-offs

- Canonical excerpts rather than unrestricted model-generated factual answers reduce unsupported output, but cannot establish the truth of the source.
- Resource-aware serial fallback prioritizes stability on a constrained workstation. GPU acceleration and parallel speed-up are not established.
- Temporary document cleanup reduces persistence; citations may cease to resolve after cleanup.
- Privacy screening is heuristic, and parsers are not a secure sandbox for hostile documents.

The diagram and descriptions describe the observed design without exposing implementation source or internal credentials.
