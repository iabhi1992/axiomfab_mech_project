# Part 2: Obsolescence & Alternate-Sourcing Agent

**Company:** AxiomFab Systems (fictional semiconductor capital equipment manufacturer)
**Team:** Component Engineering & Sourcing
**Focus:** Tool-calling agent, policy RAG, guardrails (authority envelope), multi-turn memory

AxiomFab's etch, deposition, polishing and metrology tools carry thousands of electronic and mechanical components, and vendors keep moving parts to NRND (Not Recommended for New Designs), EOL (End of Life) and Obsolete. When a critical part goes obsolete on a platform that is still shipping, the company faces line-down risk, expedite premiums and field-upgrade programs that can run into crores of rupees.

Component engineers review about **600 change and end-of-life notices a quarter**, mostly by hand. Each case takes a senior engineer about **2.5 hours**: trace where the part is used, judge form-fit-function equivalence of substitutes, and weigh cost against lead time. A backlog builds up and high-risk parts slip through.

For each affected part, the outcome is one of three actions: a **last-time buy (LTB)**, a **substitution** or a **redesign**. High-cost and high-risk cases go to the Configuration Control Board (CCB).

## Goals

Build an agent that takes a part number and reasons across several tools to:

1. Determine the lifecycle status and obsolescence risk of the part.
2. Trace the BOM where-used impact, in assemblies and platforms.
3. Propose form-fit-function alternates from the approved-vendor list, grounded in policy.
4. Compute the cost and lead-time delta and recommend LTB, substitution or redesign.
5. Escalate high-cost and high-risk cases to the CCB with a structured brief, and **refuse to approve anything itself**.

## Architecture

```
+----------------------------------------------------------------------------+
|                  AXIOMFAB OBSOLESCENCE AND SOURCING AGENT                  |
+----------------------------------------------------------------------------+
|  Component master (csv)   Where-used linkage (csv)   Policy docs (txt)     |
|             |                        |                       |             |
|             +-----------+------------+                       |             |
|                         v                                    v             |
|          Cleaning and risk scoring                Chunk, embed, index      |
|                         |                                    |             |
|                         +-----------------+------------------+             |
|                                           v                                |
|  User / change notice -->  AGENT (Plan > Act > Observe > Reflect)          |
|                                           |                                |
|     +-------------+-----------+-----------+-+-------------+                |
|     v             v           v             v             v                |
| get_lifecycle  where_used  find_alternate  cost_leadtime  query_sourcing   |
|   _status       _impact       _parts          _delta        _policy        |
|     |             |           |             |             |                |
|     +-------------+-----------+-----------+-+-------------+                |
|                                           v                                |
|                          Guardrail / validation layer                      |
|             (no auto-approval, grounded specifications, LTB rules)         |
|                                           |                                |
|                +--------------------------+-----------------+              |
|                v                          v                 v              |
|           Recommend                Escalate to CCB     Refuse or ask       |
|     (LTB/substitute/redesign)     (escalate_to_ccb)      for info          |
|                |                          |                 |              |
|                +--------------------------+-----------------+              |
|                                           v                                |
|                     Memory (multi-turn case context)                       |
|                                           |                                |
|                                           v                                |
|            Evaluation > Case console and API > Cost monitoring             |
+----------------------------------------------------------------------------+
```

The agent has six tools: `get_lifecycle_status`, `where_used_impact`, `find_alternate_parts`, `cost_leadtime_delta`, `query_sourcing_policy` and `escalate_to_ccb`. Its **authority envelope** defines what it may decide, what it must escalate, and what it must never do.

## Project Stages

| Stage | Focus |
|---|---|
| 1 | Problem framing and agent design: configuration and authority envelope |
| 2 | Exploratory analysis and an obsolescence exposure heat map by platform |
| 3 | Cleaning, lifecycle standardization and a 0–100 risk score |
| 4 | Language model, policy RAG and intent classification |
| 5 | Agent tools and the guardrail layer |
| 6 | Tool-calling agent with memory (LangGraph version optional) |
| 7 | Evaluation on 15 labelled cases |
| 8 | Deployment simulation: Gradio case console and FastAPI `/triage` endpoint |
| 9 | Monitoring, cost per case and ROI |

Checkpoints follow Stages 3 and 7, with a final checkpoint after Stage 9.

## Targets

| Metric | Target |
|---|---|
| Tool-selection accuracy | above 0.85 |
| Decision accuracy (LTB, substitute or redesign) | above 0.80 |
| Escalation F1 | above 0.85 |
| Groundedness (no invented substitute parts) | above 0.90 |

## Files in This Folder

| File | Contents |
|---|---|
| `axiomfab_obsolescence_sourcing_agent_learnbay.ipynb` | Project notebook: work through it from top to bottom |
| `axiomfab_obsolescence_sourcing_agent_dataset.csv` | Component master export, about 4,000 parts |
| `axiomfab_obsolescence_sourcing_agent_where_used.csv` | Where-used linkage between parts, assemblies and platforms |
| `axiomfab_obsolescence_sourcing_agent_policy.txt` | Obsolescence Management Policy, POL-SC-021, Rev Q2-2024 |
| `axiomfab_obsolescence_sourcing_agent_sourcing_guideline.txt` | Alternate Sourcing Guideline, GDL-SC-034, Rev Q2-2024 |

Keep these files in the same folder as the notebook. Both exports were taken on **28 June 2024**. Use that as the current date whenever a date comparison is needed.

## About the Data

AxiomFab Systems and all its parts, platforms and policies are **fictional**. The exports are deliberately untidy, with many spellings of each lifecycle status, lead times in weeks, days and ranges, costs in mixed currencies, repeated parts and where-used part numbers that are not in the master. Each column's cleaning issues are listed in the notebook's "Dataset and Policy Document Description" section.
