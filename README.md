# BrickPhilosopher

Deterministic reliability infrastructure for production AI agents: bounded context handoffs, finite-state verification, local screenshot PII gating, and preflight/postflight receipt checks.

## Deterministic Agent Reliability Stack

```text
  [Visual Input]          [Multi-Stage Context]        [Workflow Transitions]        [Tool Calls & Output]
        |                          |                            |                              |
        v                          v                            v                              v
+------------------+    +----------------------+    +------------------------+    +-------------------------+
| 3. screenshot-   | -> | 1. claude-json-baton | -> | 2. fsmcheck            | -> | 4. agent-guard-eval     |
|    pii-guard     |    |    2-Slot JSON-Baton |    |    Exhaustive BFS FSM  |    |    Pre/Postflight Gates |
+------------------+    +----------------------+    +------------------------+    +-------------------------+
  Hold/redact card,       4.00x fewer tokens,         512k states/s stdlib;        0.023 ms/turn overhead;
  tax ID, bank, ID pixels 7.34x smaller context,      shortest counterexample      catches payment, inject,
  locally (0 network)     2.37x faster warm TTFT      traces before deploy         secret & receipt lies
```

| Pin | Repository | Stack Layer | Verified Baseline | 10-Second Offline Verify |
|---:|---|---|---|---|
| **1** | **[claude-json-baton](https://github.com/BrickPhilosopher/claude-json-baton)** | Context economics & prompt-cache handoffs | `4.00x` fewer prompt tokens (`243.3k -> 60.9k`), `7.34x` smaller handoff context, `2.37x` faster warm TTFT (`30/30` pass) | `python3 -m unittest -v test_claude_baton.py` |
| **2** | **[fsmcheck](https://github.com/BrickPhilosopher/fsmcheck)** | Deterministic workflow & state verification | `10,000` states in `19.5 ms` (`512k states/s`); catches double-sends, lost jobs, and stale approvals in `2–4` steps | `python3 -m fsmcheck check examples/email_retry.py` |
| **3** | **[screenshot-pii-guard](https://github.com/BrickPhilosopher/screenshot-pii-guard)** | Local runtime visual safety for computer-use | `8/8` (`100%`) synthetic PII catch, `0/4` (`0%`) benign false holds, `492 ms` median local OCR + fail-closed redaction | `./scripts/demo.sh` |
| **4** | **[agent-guard-eval](https://github.com/BrickPhilosopher/agent-guard-eval)** | Automated preflight/postflight guardrail eval | `13/24 (54.2%) -> 24/24 (100.0%, +11)` offline A/B suite; `0.023 ms/turn` combined gate latency (`1.48 ms` full suite) | `python3 -m agent_guard_eval run` |

## Other Systems

- **[civic-permit-pipeline](https://github.com/BrickPhilosopher/civic-permit-pipeline)** — Stdlib-only Python ingestion for municipal ArcGIS, Socrata, and CSV permit exports with fail-closed field allowlists, completeness drift gates, and SHA-256 run receipts.
- **[ai-enablement-workbench](https://github.com/BrickPhilosopher/ai-enablement-workbench)** — Next.js App Router, TypeScript, and PostgreSQL triage workbench for deterministic ROI/feasibility/risk scoring, phased pilot playbooks, and transactional audit logs.

## Open-Source Contributions

- **[mvschwarz/openrig#4647](https://github.com/mvschwarz/openrig/pull/4647)** — Support `rig seat set-resume-token` for resumable community harnesses with credential redaction and fixture-isolated tests.

## Engineering Principles

- **Deterministic verification first:** Exhaustive state checks, receipt-grounded assertions, and reproducible offline suites before live model calls.
- **Fail-closed boundaries:** Missing OCR binaries, truncated state searches, unallowlisted fields, and failed tool receipts never degrade into silent passes.
- **Minimal dependencies:** Standard-library Python cores wherever possible; every repository verifies offline in seconds with no API key required.
