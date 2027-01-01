# Part 5: Production LLMOps Capstone

**Company:** AxiomFab Systems (fictional semiconductor capital equipment manufacturer)
**Team:** Platform Engineering
**Focus:** Versioned API, containers, observability, evaluation gate, cost control, canary release and rollback

A pilot of the Engineering Change and Specification Assistant (the kind built in [Part 1](../1_axiomfab_ecn_spec_rag_assistant/)) has done well. It answers questions about change policy and looks up Engineering Change Notices (ECNs). Leadership now wants it rolled out as a supported internal service to about **1,200 engineers at three sites**: Bangalore, Austin and Singapore.

A pilot is not a product. Before the assistant can carry real engineering traffic, the platform team requires:

- **A versioned, deployable service** with a stable API contract, so the PLM system and engineering portal can integrate with it.
- **Observability.** Every request is traced, and the cost, latency and quality of every answer are logged.
- **Cost control.** Token budgets, caching and a fallback model.
- **Safe rollout.** Prompts and models are versioned, new versions start as a canary, and a bad version can be rolled back quickly.
- **Guardrail monitoring in production.** The assistant must never approve a change and must always cite its source.

Today the pilot has no stable interface, no version history and no release process. Its average cost and latency are above the objectives, and nobody would quickly notice if a new prompt made the answers worse.

## Goals

1. Define the release policy, and build the regression set that enforces it.
2. Profile the pilot traffic to find where time and money are spent.
3. Protect personal data before it reaches logs, traces or evaluation sets.
4. Package the assistant as a versioned API and a container.
5. Add tracing, metrics and an automated evaluation gate.
6. Reduce cost through caching, model routing and token budgets, and make releases safe through canary and rollback.
7. Test the service against its objectives, and hand over an ROI model and an operational runbook.

## Architecture

```
+------------------------------------------------------------------------------+
|           AXIOMFAB ENGINEERING ASSISTANT: PRODUCTION ARCHITECTURE            |
+------------------------------------------------------------------------------+
|   PLM / portal --> API gateway --> FastAPI service (versioned)               |
|                                          |                                   |
|                                          v                                   |
|                                   PII redaction                              |
|                                          |                                   |
|                                          v                                   |
|                                   Semantic cache ------ hit ------+          |
|                                          | miss                   |          |
|                                          v                        |          |
|      Policy (txt) ------>   Assistant core: retrieval,            |          |
|      ECN register (csv) ->  ECN lookup, token budget              |          |
|                                          |                        |          |
|                                          v                        |          |
|                       Model router --> primary model              |          |
|                                    --> fallback model             |          |
|                                          |                        |          |
|                                          v                        v          |
|                       Guardrail monitor (cite source, never approve)         |
|                                          |                                   |
|                                          v                                   |
|                         Response with version metadata                       |
+------------------------------------------------------------------------------+
|   Observability   : traces (OpenTelemetry), metrics, evaluation in CI        |
|   Release control : version registry --> quality gate --> canary             |
|                     --> promote or roll back                                 |
|   Runtime         : Docker container --> Kubernetes with autoscaling         |
|                     (optional self-hosted model on vLLM or TGI)              |
+------------------------------------------------------------------------------+
```

## Project Stages

| Stage | Focus |
|---|---|
| 1 | Versioning and release policy: promote, rollback and canary thresholds |
| 2 | Traffic, latency and cost profiling, including repeated questions |
| 3 | Golden regression set (about 30 items), PII redaction and evaluation cases mined from the log |
| 4 | The assistant as a FastAPI service with a version registry (`/health`, `/ready`, `/version`, `/ask`) |
| 5 | Containerization: Dockerfile, compose file, Kubernetes manifest and a serving-strategy note |
| 6 | Observability (tracing and Prometheus metrics) and an evaluation gate in CI |
| 7 | Cost optimization and safe rollout: semantic cache, model routing, token budget, canary and rollback controller |
| 8 | Load testing against the objectives, and degradation drills |
| 9 | Production cost model, ROI and operational runbook |

Checkpoints follow Stages 3 and 6, with a final checkpoint after Stage 9.

## Service Level Objectives

| Measure | Objective |
|---|---|
| Latency | P95 below 3 seconds, P99 below 6 seconds |
| Cost | Average below ₹0.10 per query, with an enforced monthly budget |
| Quality gate | Faithfulness of at least 0.85 on the regression set before any release |
| Availability | Health checks, and graceful degradation when the model provider is down |
| Guardrail breaches | No approvals and no uncited factual answers reach users |

## Files in This Folder

| File | Contents |
|---|---|
| `axiomfab_llmops_production_capstone_learnbay.ipynb` | Project notebook: work through it from top to bottom |
| `axiomfab_llmops_production_capstone_dataset.csv` | Pilot request log, about 8,000 requests from 20 to 28 June 2024 |
| `axiomfab_llmops_production_capstone_ecn_register.csv` | ECN register, 620 records, exported 28 June 2024. The source for ECN lookups; needs no cleaning |
| `axiomfab_llmops_production_capstone_policy.txt` | Engineering Change and Specification Policy, POL-ENG-012, Rev Q2-2024. The source for policy answers |
| `axiomfab_llmops_production_capstone_service_standard.txt` | LLM Service Operations Standard, STD-PLT-007, Rev Q2-2024. The standard the service must meet |

Keep these files in the same folder as the notebook.

## About the Data

AxiomFab Systems, its engineers, requests and documents are **fictional**. The request log is deliberately untidy, with duplicate requests, mixed timestamp formats and local offsets, several names for each site, missing or wrong query labels, and personal data that must be redacted, so that preparing it is part of the project.
