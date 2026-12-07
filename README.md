# BrickPhilosopher

Building full-stack AI systems, deterministic agent evaluation harnesses, and privacy-first data pipelines.

## Featured Work

- **[claude-json-baton](https://github.com/BrickPhilosopher/claude-json-baton)** — Zero-dependency Python 3 implementation of the 2-Slot JSON-Baton orchestration pattern for Anthropic's Messages API (`cache_control` prefix caching + overlapped warm-up) and `claude-agent-sdk` isolated subagents.
- **[ai-enablement-workbench](https://github.com/BrickPhilosopher/ai-enablement-workbench)** — Next.js App Router, TypeScript, and PostgreSQL workbench for AI enablement triage: deterministic ROI/feasibility/compliance scoring, phased pilot playbooks with exit gates, and transactional Postgres audit logs.
- **[agent-guard-eval](https://github.com/BrickPhilosopher/agent-guard-eval)** — Preflight policy gates and postflight receipt verification for tool-using AI agents, with a reproducible offline A/B benchmark.
- **[civic-permit-pipeline](https://github.com/BrickPhilosopher/civic-permit-pipeline)** — Schema-validated Python ingestion of public municipal building-permit feeds (ArcGIS REST, Socrata SODA, CSV) with a fail-closed field allowlist and verifiable run receipts.
- **[screenshot-pii-guard](https://github.com/BrickPhilosopher/screenshot-pii-guard)** — Offline local OCR screener (Pillow + Tesseract, zero network) that catches payment card, tax ID, banking, and identity patterns before screenshots reach cloud AI tools.
- **[fsmcheck](https://github.com/BrickPhilosopher/fsmcheck)** — Plain-Python finite-state-machine model checker that detects double-sends, lost jobs, and deadlocks with shortest failing traces and Mermaid diagrams.

## Open-Source Contributions

- **[mvschwarz/openrig#4647](https://github.com/mvschwarz/openrig/pull/4647)** — Support `rig seat set-resume-token` for resumable community harnesses with credential redaction and fixture-isolated tests.
- **[tenex-labs/anthropic-claude-code-training-public#147](https://github.com/tenex-labs/anthropic-claude-code-training-public/pull/147)** — Harden CI review workflow quoting, align `/submit` and `/ship-ready` paths, and clean up repository tooling.

## Engineering Principles

- **Deterministic verification:** Real database integration tests, state-machine invariants, and reproducible offline eval suites before shipping code or prompts.
- **Privacy by architecture:** Local-first PII screening, strict field allowlists, and zero sensitive data in public pipelines.
- **Small, auditable systems:** Explicit schemas, minimal dependencies, and repeatable CI gates.
