# BrickPhilosopher

AI systems infrastructure, storage & context compression, and deterministic reliability tooling built and benchmarked on bare-metal Linux/AMD ROCm clusters.

## Featured Research & Systems

| Pin | Repository | Focus | Verified Result |
|---:|---|---|---|
| **1** | **[MP.6](https://github.com/BrickPhilosopher/mp6)** | Standalone fluid soaking artifact codec (`.mp6`, AGPL-3.0) | `372.05 KB` bit-exact RGB24 lossless over 60s IDE/agent session (`7,402:1` vs raw) — `43.48x` smaller than lossless 4:4:4 `libx264rgb`, `12.13x` smaller than streaming SVT-AV1 (`-g 60`), `9.96x` smaller than infinite-GOP SVT-AV1 (`-g 9999`), plus `10x–18x` smaller AI-only Bit-0 reads |
| **2** | **[Tessera](https://github.com/BrickPhilosopher/Tessera)** | Visual-token context compression for multimodal LLMs | `1.72x–2.33x` faster triage and `1.38x–2.37x` shorter context at matched accuracy on a 748B local model; deterministic offline encode/decode |
| **3** | **[claude-json-baton](https://github.com/BrickPhilosopher/claude-json-baton)** | Context economics & prompt-cache handoffs | `4.00x` fewer prompt tokens (`243.3k -> 60.9k`), `7.34x` smaller handoff context, `2.37x` faster warm TTFT (`30/30` pass) |
| **4** | **[fsmcheck](https://github.com/BrickPhilosopher/fsmcheck)** | Deterministic workflow & state verification | `10,000` states in `19.5 ms` (`512k states/s`); catches double-sends, lost jobs, and stale approvals in `2–4` steps |
| **5** | **[screenshot-pii-guard](https://github.com/BrickPhilosopher/screenshot-pii-guard)** | Local runtime visual safety for computer-use | `8/8` (`100%`) synthetic PII catch, `0/4` (`0%`) benign false holds, `492 ms` median local OCR + fail-closed redaction |
| **6** | **[agent-guard-eval](https://github.com/BrickPhilosopher/agent-guard-eval)** | Automated preflight/postflight guardrail eval | `13/24 (54.2%) -> 24/24 (100.0%, +11)` offline A/B suite; `0.023 ms/turn` combined gate latency (`1.48 ms` full suite) |

## Confirmed Open-Source Security Disclosures

- **NationalSecurityAgency/skills-service (`GHSA-c7f9-5q2r-9r6f`):** Authenticated JPQL query injection — confirmed and patched on `master` by NSA maintainers.
- **NationalSecurityAgency/skills-service (`GHSA-qqq3-5p3f-rmgw`):** Stored CSS injection via unvalidated custom icon `Content-Type` header — confirmed and patched on `master` by NSA maintainers.

## Deterministic Agent Reliability Stack

```text
  [Visual Input]          [Multi-Stage Context]        [Workflow Transitions]        [Tool Calls & Output]
        |                          |                            |                              |
        v                          v                            v                              v
+------------------+    +----------------------+    +------------------------+    +-------------------------+
| screenshot-pii-  | -> | MP.6 / Tessera /     | -> | fsmcheck               | -> | agent-guard-eval        |
| guard            |    | claude-json-baton    |    | Exhaustive BFS FSM     |    | Pre/Postflight Gates    |
+------------------+    +----------------------+    +------------------------+    +-------------------------+
  Hold/redact PII         Fluid soaking &            512k states/s stdlib;        0.023 ms/turn overhead;
  locally (0 network)     visual/slot compression    shortest counterexample      catches payment, inject,
                                                     traces before deploy         secret & receipt lies
```

## Other Systems & Contributions

- **[civic-permit-pipeline](https://github.com/BrickPhilosopher/civic-permit-pipeline)** — Stdlib-only Python ingestion for municipal ArcGIS, Socrata, and CSV permit exports with fail-closed field allowlists, completeness drift gates, and SHA-256 run receipts.
- **[ai-enablement-workbench](https://github.com/BrickPhilosopher/ai-enablement-workbench)** — Next.js App Router, TypeScript, and PostgreSQL triage workbench for deterministic ROI/feasibility/risk scoring, phased pilot playbooks, and transactional audit logs.
- **[mvschwarz/openrig#4647](https://github.com/mvschwarz/openrig/pull/4647)** — Support `rig seat set-resume-token` for resumable community harnesses with credential redaction and fixture-isolated tests.

## Engineering Principles

- **Empirical verification first:** Cold reproducible benchmarks, receipt-grounded assertions, and hostile-referee audits before shipping.
- **Fail-closed boundaries:** Missing binaries, truncated state searches, unallowlisted fields, and failed tool receipts never degrade into silent passes.
- **Minimal dependencies:** Every public repository verifies offline in seconds with no external API key required.
