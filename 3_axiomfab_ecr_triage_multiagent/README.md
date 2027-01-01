# Part 3: ECR Triage & Impact-Assessment Multi-Agent System

**Company:** AxiomFab Systems (fictional semiconductor capital equipment manufacturer)
**Team:** Change Control Board (CCB) office
**Focus:** Multi-agent crew, orchestration and delegation, conflict resolution, human sign-off

Every engineering change to a shipping tool platform starts as an **Engineering Change Request (ECR)** and passes through the CCB. Before the board can decide, it needs an impact assessment from several disciplines. Today each ECR goes to four or five reviewers in sequence: a manufacturing-engineering approver, a component and cost analyst, a compliance reviewer and a documentation owner.

AxiomFab handles about **900 ECRs a quarter**. Gathering the assessments takes **9 to 14 business days**, before any decision is made. About **20 percent** of ECRs bounce back for missing information, and the clock starts again. Reviewers also weigh cost, risk and manufacturability differently, so results vary from one reviewer to the next.

Most ECRs need answers to four questions:

1. **BOM impact.** Which assemblies and platforms use the affected parts?
2. **Cost and sourcing.** What does the change cost or save, and is there a supply risk?
3. **Compliance and DFx.** Does the change respect RoHS and REACH limits, safety classification and the design-for-excellence rules?
4. **Manufacturing feasibility.** Can it be built, inspected and serviced as described?

## Goals

Build a multi-agent system that mirrors the human review. For each ECR it must:

1. Turn the intake record and its free-text description into a clean, structured brief.
2. Assign specialist agents to assess BOM impact, cost and sourcing, compliance and DFx, and manufacturing feasibility.
3. Detect disagreements between the agents and reconcile them according to policy.
4. Combine the findings into a single CCB decision brief with a recommended disposition.
5. **Leave the final approval to the human CCB in every case.**

## Architecture

```
+--------------------------------------------------------------------------------+
|                     AXIOMFAB ECR TRIAGE MULTI-AGENT SYSTEM                     |
+--------------------------------------------------------------------------------+
|   ECR intake (csv)    BOM structure (csv)    Cost table (csv)   Policies (txt) |
|          |                     |                     |                |        |
|          +----------+----------+---------------------+                |        |
|                     v                                                 v        |
|       Cleaning and structured ECR summary               Chunk, embed, index    |
|                     |                                                 |        |
|                     +-----------------+-------------------------------+        |
|                                       v                                        |
|                     LEAD / ORCHESTRATOR AGENT (plans, delegates)               |
|                                       |                                        |
|          +------------------+---------+--------+------------------+            |
|          v                  v                  v                  v            |
|     BOM Impact       Cost & Sourcing    Compliance/DFx     Mfg Feasibility     |
|       Agent               Agent              Agent              Agent          |
|     (where-used,      (cost, lead       (RoHS/REACH,       (buildability,      |
|      roll-up)          time, source)     safety, DFx)       DFx checklist)     |
|          |                  |                  |                  |            |
|          +------------------+---------+--------+------------------+            |
|                                       v                                        |
|                   Shared context / message passing                             |
|                                       |                                        |
|                                       v                                        |
|                   Guardrail and conflict resolution                            |
|              (no approval issued; disagreements reconciled)                    |
|                                       |                                        |
|                                       v                                        |
|                REPORT-WRITER AGENT --> CCB decision brief                      |
|                                       |                                        |
|                                       v                                        |
|       Evaluation (agent and system) > CCB console and API > Cost tracking      |
+--------------------------------------------------------------------------------+
```

The crew has six agents: an orchestrator, four specialists and a report writer.

## Project Stages

| Stage | Focus |
|---|---|
| 1 | Crew design: configuration, agent responsibility contract and crew authority envelope |
| 2 | Exploratory analysis of the ECR portfolio, with a manual cycle-time baseline |
| 3 | Cleaning and ECR normalization, including a structured summary from free text |
| 4 | Shared language model, retrieval chains and agent tools |
| 5 | Building the crew, with a guardrail and conflict-resolution layer (LangGraph supervisor optional) |
| 6 | End-to-end runs on designed ECR scenarios |
| 7 | Evaluation for each agent and for the whole system, on 12 labelled ECRs |
| 8 | Deployment simulation: Gradio CCB console and FastAPI `/review` endpoint |
| 9 | Monitoring, cost per agent and ROI |

Checkpoints follow Stages 3 and 7, with a final checkpoint after Stage 9.

## Targets

| Metric | Target |
|---|---|
| Assessment completeness | above 0.90 |
| Disposition agreement with a reviewer panel | above 0.80 |
| Conflict-resolution quality | above 0.80 |
| Grounding and citation rate | above 0.90 |

## Files in This Folder

| File | Contents |
|---|---|
| `axiomfab_ecr_triage_multiagent_learnbay.ipynb` | Project notebook: work through it from top to bottom |
| `axiomfab_ecr_triage_multiagent_dataset.csv` | ECR intake log, about 2,000 requests (December 2023 – June 2024) |
| `axiomfab_ecr_triage_multiagent_bom_structure.csv` | Multi-level BOM for the five platforms |
| `axiomfab_ecr_triage_multiagent_cost_sourcing.csv` | Cost and sourcing data for each part and assembly |
| `axiomfab_ecr_triage_multiagent_policy.txt` | Change Compliance and Impact Assessment Policy, POL-QMS-009, Rev Q2-2024 |
| `axiomfab_ecr_triage_multiagent_dfx_standard.txt` | DFx Virtual Review Standard, STD-ENG-030, Rev Q2-2024 |

Keep these files in the same folder as the notebook. All exports were taken on **28 June 2024**. Use that as the current date whenever a date comparison is needed.

## About the Data

AxiomFab Systems and all its ECRs, parts, platforms and policies are **fictional**. The exports are deliberately untidy, with repeated requests, mixed date formats, several spellings of each platform and category, and free-text descriptions, so that normalizing them is part of the project.
