# AxiomFab Systems: GenAI & Agentic AI Project Series

A five-part project series set at **AxiomFab Systems**, a manufacturer of semiconductor capital equipment. Each part lives in its own folder, with its notebook and data kept together.

| Part | Folder | Topic | Status |
|---|---|---|---|
| 1 | [`1_axiomfab_ecn_spec_rag_assistant/`](1_axiomfab_ecn_spec_rag_assistant/) | Engineering change & manufacturing spec RAG assistant | Available |
| 2 | [`2_axiomfab_obsolescence_sourcing_agent/`](2_axiomfab_obsolescence_sourcing_agent/) | Obsolescence & alternate-sourcing agent (RAG + tool-calling agent + guardrails) | Available |
| 3 | [`3_axiomfab_ecr_triage_multiagent/`](3_axiomfab_ecr_triage_multiagent/) | ECR triage & impact-assessment multi-agent system | Available |
| 4 | [`4_axiomfab_design_review_graphrag/`](4_axiomfab_design_review_graphrag/) | NPI virtual design-review copilot (GraphRAG + drawings) | Available |
| 5 | [`5_axiomfab_llmops_production_capstone/`](5_axiomfab_llmops_production_capstone/) | Production LLMOps for the engineering assistant (capstone) | Available |

## Part 1: Engineering Change & Manufacturing Spec RAG Assistant

| File | Contents |
|---|---|
| `main_axiomfab_ecn_spec_rag_assistant.ipynb` | Project notebook |
| `axiomfab_ecn_register_raw.csv` | Simulated ECN / ECR register (raw) |
| `spec_docs/` | Four spec documents for RAG: SOP-ENG-014, SPEC-DFX-007, POL-OBS-003, GDL-SRC-011 |
| `Data_Gen/ECN_ECR_register_data_gen.ipynb` | Notebook that generated the register and spec documents |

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

## Part 4: NPI Virtual Design-Review Copilot

| File | Contents |
|---|---|
| `axiomfab_design_review_graphrag_learnbay.ipynb` | Project notebook |
| `axiomfab_design_review_graphrag_dataset.csv` | Parts master, about 800 parts across five modules |
| `axiomfab_design_review_graphrag_relationships.csv` | Typed engineering relationships between parts, about 2,000 rows |
| `drawings/` | 120 simplified assembly drawings (PNG), already unzipped |
| `axiomfab_design_review_graphrag_drawing_captions.csv` | Metadata and a caption for each drawing |
| `axiomfab_design_review_graphrag_policy.txt` | DFx Virtual Review Standard, STD-ENG-030 (Design Review Edition) |
| `axiomfab_design_review_graphrag_interface_control.txt` | Module Interface Control Document, ICD-ENG-014 |

## Part 5: Production LLMOps Capstone

| File | Contents |
|---|---|
| `axiomfab_llmops_production_capstone_learnbay.ipynb` | Project notebook |
| `axiomfab_llmops_production_capstone_dataset.csv` | Pilot request log, about 8,000 requests (20–28 Jun 2024) |
| `axiomfab_llmops_production_capstone_ecn_register.csv` | ECN register, 620 records |
| `axiomfab_llmops_production_capstone_policy.txt` | Engineering Change and Specification Policy, POL-ENG-012 |
| `axiomfab_llmops_production_capstone_service_standard.txt` | LLM Service Operations Standard, STD-PLT-007 |

Open each notebook from inside its own folder so it finds the data files next to it.
