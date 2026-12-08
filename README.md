# OmniForge AI

### Local-first multi-agent intelligence platform

**v1.0.0-rc.1 · Windows x64 release candidate · Public engineering portfolio**

OmniForge AI combines agent orchestration, document intelligence, grounded retrieval and local language models in a single browser-based workstation. The platform is designed to keep documents and AI inference local in the validated profile, with policy checks, traceable evidence and resource-aware task execution.

![Recorded Windows validation summary](assets/validation.png)

[Architecture](docs/ARCHITECTURE.md) · [Validation & security](docs/VALIDATION.md) · [Recorded demo](docs/DEMO.md) · [Machine-readable evidence](evidence/validation-summary.json)

## Capabilities

| Module | Engineering focus |
|---|---|
| Agent orchestration | Specialist workflows, LangGraph, task queue, resource-aware scheduling |
| Document intelligence | Document conversion, redaction, lexical/semantic retrieval and graph assistance |
| Grounded local inference | llama.cpp, LiteLLM, canonical evidence selection and abstention |
| Policy and privacy | OPA, Presidio, constrained model interfaces, local HTTP boundaries |
| Evaluation | pytest, Promptfoo, RapidFuzz reference similarity, contract checks |
| Observability | OpenTelemetry spans, workflow timing and inspectable results |
| Workspace | English/Turkish interface, fixed local dashboard inspection with Chromium |

## Architecture at a glance

```mermaid
flowchart TD
  A[Local workspace] --> B[Task queue and resource guard]
  B --> C[Policy and privacy checks]
  C --> D[Document parsing and redaction]
  D --> E[Semantic and graph-assisted retrieval]
  E --> F[Local LLM evidence selection]
  F --> G[Agent workflow and optional MCP verification]
  G --> H[Evaluation and traces]
  H --> I[Source-linked result]
```

## Recorded validation — 8 December 2026

| Check | Result |
|---|---:|
| Automated regression tests | **556 passed / 0 failed / 1 skipped** |
| Bounded HTTP security checks | **48 passed / 0 failed** |
| Promptfoo policy evaluation | **6/6 passed** |
| OSV dependency scan | **0 affected versions reported / 832 queried** |
| Managed integration suite | **Passed** |

The results are from owner-run local validation, not an external audit or the CI of this showcase. One core test was skipped because RapidFuzz was absent there; its advanced-environment integration passed. The final security audit decision was `MANUAL_REVIEW_REQUIRED`.

## Demonstration

The [recorded synthetic workflow](docs/DEMO.md) shows a source-linked backup-retention answer, privacy masking, actual local model selection, Pydantic AI agreement, MCP verification and cleanup. It is a sanitized record of a completed run, not a live interactive application.

The Windows executable and public live demo are **not yet released**. No paid model API was required for the validated local profile. The current version is a single-user local release candidate, not a production SaaS.

## Technology stack

Python · FastAPI · Pydantic · SQLite · LangGraph · FastEmbed · ONNX Runtime · Qdrant (local) · NetworkX · MarkItDown · Docling · llama.cpp · LiteLLM · Pydantic AI · MCP · OPA · Presidio · spaCy · Playwright · OpenTelemetry · RapidFuzz · pytest · Promptfoo.

Optional integrations are used according to the selected workflow. Tesseract supports optional OCR. See the architecture and validation pages for scope.

## Source and distribution

This is a documentation-only public showcase. The OmniForge application source, implementation files, model weights, private data, local credentials and raw runtime logs are intentionally excluded. This repository does not grant a license to the underlying application. Third-party licensing and distribution rights must be reviewed before a binary release.

**Author:** Yunus Emre Atiklik — [GitHub profile](https://github.com/yunusemreatiklik) · [LinkedIn](https://www.linkedin.com/in/emreatiklik)
