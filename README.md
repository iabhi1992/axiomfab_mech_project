# AxiomFab Systems: GenAI & Agentic AI Project Series

A five-part project series set at **AxiomFab Systems**, a manufacturer of semiconductor capital equipment. Each part lives in its own folder, with its notebook and data kept together.

| Part | Folder | Topic | Status |
|---|---|---|---|
| 1 | `1_axiomfab_ecn_spec_rag_assistant/` | ECN & specification RAG assistant | Coming soon |
| 2 | [`2_axiomfab_obsolescence_sourcing_agent/`](2_axiomfab_obsolescence_sourcing_agent/) | Obsolescence & alternate-sourcing agent (RAG + tool-calling agent + guardrails) | Available |
| 3 | [`3_axiomfab_ecr_triage_multiagent/`](3_axiomfab_ecr_triage_multiagent/) | ECR triage & impact-assessment multi-agent system | Available |
| 4 | `4_axiomfab_design_review_graphrag/` | Design review with GraphRAG | Coming soon |
| 5 | `5_axiomfab_llmops_production_capstone/` | LLMOps production capstone | Coming soon |

## Part 2: Obsolescence & Alternate-Sourcing Agent

| File | Contents |
|---|---|
| `axiomfab_obsolescence_sourcing_agent_learnbay.ipynb` | Project notebook |
| `axiomfab_obsolescence_sourcing_agent_dataset.csv` | Component master export, about 4,000 parts |
| `axiomfab_obsolescence_sourcing_agent_where_used.csv` | Where-used linkage between parts, assemblies and platforms |
| `axiomfab_obsolescence_sourcing_agent_policy.txt` | Obsolescence Management Policy, POL-SC-021 |
| `axiomfab_obsolescence_sourcing_agent_sourcing_guideline.txt` | Alternate Sourcing Guideline, GDL-SC-034 |

## Part 3: ECR Triage & Impact-Assessment Multi-Agent System

| File | Contents |
|---|---|
| `axiomfab_ecr_triage_multiagent_learnbay.ipynb` | Project notebook |
| `axiomfab_ecr_triage_multiagent_dataset.csv` | ECR intake log, about 2,000 requests (Dec 2023 – Jun 2024) |
| `axiomfab_ecr_triage_multiagent_bom_structure.csv` | Multi-level BOM for the five platforms |
| `axiomfab_ecr_triage_multiagent_cost_sourcing.csv` | Cost and sourcing data for each part and assembly |
| `axiomfab_ecr_triage_multiagent_policy.txt` | Change Compliance and Impact Assessment Policy, POL-QMS-009 |
| `axiomfab_ecr_triage_multiagent_dfx_standard.txt` | DFx Virtual Review Standard, STD-ENG-030 |

Open each notebook from inside its own folder so it finds the data files next to it.
