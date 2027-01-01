# Part 1: Engineering Change & Manufacturing Spec RAG Assistant

**Company:** AxiomFab Systems (fictional semiconductor wafer-fabrication equipment supplier)
**Team:** New Product Introduction (NPI) & Manufacturing Engineering
**Focus:** RAG, prompt engineering, task routing, LLM evaluation

AxiomFab ships highly configurable deposition, etch, CMP and metrology tools. A single platform can carry a bill of materials (BOM) of 8,000–15,000 line items, and the product structure changes constantly through Engineering Change Notices (ECNs). The change-and-spec knowledge is scattered across the PLM system, the ERP system and hundreds of PDFs:

- Manufacturing and field-service engineers raise about **3,500 repetitive questions a month**, such as *"What is the disposition on the ECN for the RF-match module?"*
- The ECR/ECN process SOP, DFx checklists, obsolescence policy and alternate-sourcing guideline run to **200+ pages**, revised every quarter by the Change Control Board (CCB).
- Engineers spend an estimated **35% of their day** navigating PLM and asking senior approvers.
- Keyword search returns document titles, not answers, and never cites the exact clause.

## Goals

Build a RAG-powered assistant that:

1. Answers engineering and process questions **grounded in actual AxiomFab documents**, with no invented dispositions or specs.
2. **Cites the exact ECN number or SOP section** behind every answer, so the CCB can audit it.
3. Routes structured lookups (*"show me ECN-2024-00815"*) differently from open policy questions.
4. Flags low-confidence answers and refuses out-of-scope or unsafe requests.

## Architecture

```
┌───────────────────────────────────────────────────────────────────────┐
│                    AXIOMFAB ENGINEERING SPEC ASSISTANT                 │
│                                                                       │
│  INDEXING (offline, run once)          QUERYING (real-time)           │
│  ───────────────────────────           ────────────────────          │
│  ECN Register (SAP/PLM export)         User Query                     │
│        │                                    │                         │
│        ▼                                    ▼                         │
│  Spec / SOP / DFx PDFs            Intent / Task Router                 │
│        │                          ┌─────────┼──────────┐              │
│        ▼                          ▼         ▼          ▼              │
│  Clean + Chunk               ECN Lookup  Policy Q&A   Refuse /        │
│        │                     (structured) RAG Chain   Redirect        │
│        ▼                          │         │                         │
│  Embedding Model                  │    Vector Search                  │
│        │                          │    (FAISS / Pinecone)             │
│        ▼                          │         │                         │
│  Vector Store  ◄──────────────────┘    Top-K Chunks                   │
│                                         │                             │
│                                    LLM + Context ──► Cited Answer     │
│                                                       │               │
│                                              Eval + Cost + Gradio UI  │
└───────────────────────────────────────────────────────────────────────┘
```

## Project Stages

| Stage | Focus |
|---|---|
| 0 | Environment setup: OpenAI or HuggingFace, FAISS (Pinecone optional), LangSmith tracing |
| 1 | Problem framing and project configuration |
| 2 | Dataset simulation: generate the ECN register and spec documents (see `Data_Gen/`) |
| 3 | Exploratory data analysis and data profiling, with a Data Quality Score |
| 4 | Data cleaning and standardization, with audit logging |
| 5 | LLM setup, system prompt and task routing |
| 6 | RAG pipeline: chunk, embed, index, retrieve, cited answer |
| 7 | Structured ECN lookup tool (light agentic layer) |
| 8 | Evaluation: retrieval quality, faithfulness and hallucination |
| 9 | Deployment simulation: Gradio demo and FastAPI endpoint |
| 10 | Monitoring, cost and ROI |

Checkpoints follow Stages 4 and 8, with a final checkpoint after Stage 10.

## Targets

| Metric | Target |
|---|---|
| Data Quality Score on required fields (after cleaning) | above 90% |
| Faithfulness | above 0.80 |
| Answer relevancy | above 0.75 |
| Retrieval hit rate | above 0.80 |
| Approval and out-of-scope requests refused | 100% |
| Latency | under 3 seconds per query |
| Cost | under ₹0.10 per query |

## Files in This Folder

| File | Contents |
|---|---|
| `main_axiomfab_ecn_spec_rag_assistant.ipynb` | Project notebook |
| `axiomfab_ecn_register_raw.csv` | Simulated ECN / ECR register (raw, deliberately messy) |
| `spec_docs/` | Four spec documents for RAG (see below) |
| `Data_Gen/ECN_ECR_register_data_gen.ipynb` | Notebook that generated the register and spec documents |

**Spec documents in `spec_docs/`:**

| File | Document |
|---|---|
| `SOP-ENG-014_ECR_Process.txt` | ECR/ECN process SOP |
| `SPEC-DFX-007_DFx_Checklist.txt` | DFx checklist |
| `POL-OBS-003_Obsolescence_Policy.txt` | Obsolescence-management policy |
| `GDL-SRC-011_Alternate_Sourcing.txt` | Alternate-sourcing guideline |

The notebook reads `axiomfab_ecn_register_raw.csv` and `spec_docs/` from its own folder, so open it from here. Running the `Data_Gen` notebook writes fresh copies into whatever folder it runs in.

## About the Data

AxiomFab Systems and all its ECNs, parts and documents are **fictional** and generated for learning. The ECN register is deliberately messy, with missing values, duplicates, free-text dispositions and rule violations, so that profiling and cleaning it is part of the project.
