# AxiomFab Systems: GenAI & Agentic AI Project Series

A five-part hands-on project series set at **AxiomFab Systems**, a fictional manufacturer of semiconductor capital equipment (etch, deposition, CMP and metrology tools). Each part tackles a real engineering or supply-chain problem and builds on the one before it, moving from a grounded RAG assistant to a production-ready LLM service.

## Projects

| Part | Project | What you build | Key techniques |
|---|---|---|---|
| 1 | [ECN & Spec RAG Assistant](1_axiomfab_ecn_spec_rag_assistant/) | An assistant that answers engineering-change and process questions from AxiomFab documents, citing the exact ECN or SOP section | RAG, prompt engineering, query routing, LLM evaluation |
| 2 | [Obsolescence & Alternate-Sourcing Agent](2_axiomfab_obsolescence_sourcing_agent/) | An agent that triages end-of-life parts and recommends last-time buy, substitution or redesign, escalating high-risk cases | Tool-calling agent, policy RAG, guardrails, memory |
| 3 | [ECR Triage Multi-Agent System](3_axiomfab_ecr_triage_multiagent/) | A crew of specialist agents that assesses each engineering change request and writes a decision brief for the Change Control Board | Multi-agent orchestration, conflict reconciliation, human-in-the-loop |
| 4 | [NPI Virtual Design-Review Copilot](4_axiomfab_design_review_graphrag/) | A copilot that answers relational design-review questions and writes a DFx findings report grounded in a product graph and drawings | Knowledge graph, GraphRAG, multimodal retrieval |
| 5 | [Production LLMOps Capstone](5_axiomfab_llmops_production_capstone/) | The engineering assistant turned into a versioned, monitored production service | FastAPI, containers, tracing, evaluation gates, PII protection, cost control, canary releases |

Each project folder has its own README with the business problem, goals, architecture, stages, targets and files.

## Repository Structure

```
axiomfab_mech_project/
├── 1_axiomfab_ecn_spec_rag_assistant/
│   ├── main_axiomfab_ecn_spec_rag_assistant.ipynb
│   ├── axiomfab_ecn_register_raw.csv
│   ├── spec_docs/                      # 4 spec documents
│   └── Data_Gen/                       # notebook that generated the data
├── 2_axiomfab_obsolescence_sourcing_agent/
│   ├── axiomfab_obsolescence_sourcing_agent_learnbay.ipynb
│   └── 2 CSV files + 2 policy documents
├── 3_axiomfab_ecr_triage_multiagent/
│   ├── axiomfab_ecr_triage_multiagent_learnbay.ipynb
│   └── 3 CSV files + 2 policy documents
├── 4_axiomfab_design_review_graphrag/
│   ├── axiomfab_design_review_graphrag_learnbay.ipynb
│   ├── drawings/                       # 120 assembly drawings (PNG)
│   └── 3 CSV files + 2 policy documents
└── 5_axiomfab_llmops_production_capstone/
    ├── axiomfab_llmops_production_capstone_learnbay.ipynb
    └── 2 CSV files + 2 policy documents
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/iabhi1992/axiomfab_mech_project.git
   ```
2. Open a part's notebook **from inside its own folder**. Each notebook reads its data files by relative path, so they must stay next to it.
3. Install the packages listed in the notebook's setup cell. Google Colab's free tier is enough for every part.
4. Supply API keys (for example `OPENAI_API_KEY`) through environment variables or Colab secrets. Never hardcode them in a notebook.

## Part Details

### Part 1: Engineering Change & Manufacturing Spec RAG Assistant

| File | Contents |
|---|---|
| `main_axiomfab_ecn_spec_rag_assistant.ipynb` | Project notebook |
| `axiomfab_ecn_register_raw.csv` | Simulated ECN / ECR register (raw) |
| `spec_docs/` | Spec documents for RAG: SOP-ENG-014, SPEC-DFX-007, POL-OBS-003, GDL-SRC-011 |
| `Data_Gen/ECN_ECR_register_data_gen.ipynb` | Notebook that generated the register and spec documents |

### Part 2: Obsolescence & Alternate-Sourcing Agent

| File | Contents |
|---|---|
| `axiomfab_obsolescence_sourcing_agent_learnbay.ipynb` | Project notebook |
| `axiomfab_obsolescence_sourcing_agent_dataset.csv` | Component master export, about 4,000 parts |
| `axiomfab_obsolescence_sourcing_agent_where_used.csv` | Where-used linkage between parts, assemblies and platforms |
| `axiomfab_obsolescence_sourcing_agent_policy.txt` | Obsolescence Management Policy, POL-SC-021 |
| `axiomfab_obsolescence_sourcing_agent_sourcing_guideline.txt` | Alternate Sourcing Guideline, GDL-SC-034 |

### Part 3: ECR Triage & Impact-Assessment Multi-Agent System

| File | Contents |
|---|---|
| `axiomfab_ecr_triage_multiagent_learnbay.ipynb` | Project notebook |
| `axiomfab_ecr_triage_multiagent_dataset.csv` | ECR intake log, about 2,000 requests (Dec 2023 – Jun 2024) |
| `axiomfab_ecr_triage_multiagent_bom_structure.csv` | Multi-level BOM for the five platforms |
| `axiomfab_ecr_triage_multiagent_cost_sourcing.csv` | Cost and sourcing data for each part and assembly |
| `axiomfab_ecr_triage_multiagent_policy.txt` | Change Compliance and Impact Assessment Policy, POL-QMS-009 |
| `axiomfab_ecr_triage_multiagent_dfx_standard.txt` | DFx Virtual Review Standard, STD-ENG-030 |

### Part 4: NPI Virtual Design-Review Copilot

| File | Contents |
|---|---|
| `axiomfab_design_review_graphrag_learnbay.ipynb` | Project notebook |
| `axiomfab_design_review_graphrag_dataset.csv` | Parts master, about 800 parts across five modules |
| `axiomfab_design_review_graphrag_relationships.csv` | Typed engineering relationships between parts, about 2,000 rows |
| `drawings/` | 120 simplified assembly drawings (PNG), already unzipped |
| `axiomfab_design_review_graphrag_drawing_captions.csv` | Metadata and a caption for each drawing |
| `axiomfab_design_review_graphrag_policy.txt` | DFx Virtual Review Standard, STD-ENG-030 (Design Review Edition) |
| `axiomfab_design_review_graphrag_interface_control.txt` | Module Interface Control Document, ICD-ENG-014 |

### Part 5: Production LLMOps Capstone

| File | Contents |
|---|---|
| `axiomfab_llmops_production_capstone_learnbay.ipynb` | Project notebook |
| `axiomfab_llmops_production_capstone_dataset.csv` | Pilot request log, about 8,000 requests (20–28 Jun 2024) |
| `axiomfab_llmops_production_capstone_ecn_register.csv` | ECN register, 620 records |
| `axiomfab_llmops_production_capstone_policy.txt` | Engineering Change and Specification Policy, POL-ENG-012 |
| `axiomfab_llmops_production_capstone_service_standard.txt` | LLM Service Operations Standard, STD-PLT-007 |

## About the Data

All datasets and documents are **simulated** for learning purposes. AxiomFab Systems and its parts, platforms and policies are fictional. The data is deliberately untidy, with inconsistent labels, mixed formats, duplicates and missing values, so that cleaning it is part of each project. Each notebook's "Dataset and Policy Document Description" section lists the issues to expect. Parts 2 and 3 ask you to treat **28 June 2024**, the export date, as the current date for any date comparison.
