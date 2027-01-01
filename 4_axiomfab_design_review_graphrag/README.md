# Part 4: NPI Virtual Design-Review Copilot

**Company:** AxiomFab Systems (fictional semiconductor capital equipment manufacturer)
**Team:** New Product Introduction (NPI)
**Focus:** Knowledge graph, GraphRAG, multimodal (CLIP) drawing retrieval, review agent

Before any hardware is cut for a new tool platform, the design passes through virtual design reviews. Reviewers check fit and interference, BOM accuracy, design for manufacturability and serviceability (DFx), and the consistency of interfaces between modules.

The knowledge behind these reviews is **relational**. A change to one bracket can affect three mating parts across two modules, and a wrong BOM revision can break an interface without anyone noticing. A full platform BOM can exceed 10,000 line items with thousands of relationships. Today engineers trace relationships by hand and search for the right drawing each time, which takes about **25 minutes per question**. Issues that slip through are found after hardware is cut or in the field, where they cost far more to fix.

## Why Plain RAG Is Not Enough

- **The critical questions are about relationships.** Take *"If we change part AXF-10023, what mates with it, which assemblies contain those parts, and which interfaces are at risk?"* Similarity search returns text about the part, not the network of parts connected to it.
- **Some evidence is in images.** The system has to find the right drawing as well as the right paragraph.

## Goals

1. Construct a knowledge graph of the product structure and the engineering relationships.
2. Answer relational review questions through graph-augmented retrieval.
3. Retrieve the relevant assembly drawings through multimodal embeddings.
4. Use a light agent to write a DFx findings report grounded in the graph, the drawings and the standards.

## Architecture

```
+------------------------------------------------------------------------------+
|                    AXIOMFAB VIRTUAL DESIGN-REVIEW COPILOT                    |
+------------------------------------------------------------------------------+
|  INDEXING (offline)                                                          |
|                                                                              |
|  Parts + relationships (csv) --> Clean, normalize --> Knowledge graph        |
|                                                       (nodes: parts;         |
|                                                        edges: typed links)   |
|  DFx and interface docs (txt) --> Chunk, embed -----> Text vector index      |
|  Assembly drawings (png) -------> CLIP embedding ---> Image vector index     |
|                                                                              |
+------------------------------------------------------------------------------+
|  QUERYING (review time)                                                      |
|                                                                              |
|                     Review question / proposed change                        |
|                                     |                                        |
|                                     v                                        |
|                    Router (retrieval strategy by type)                       |
|                                     |                                        |
|              +----------------------+----------------------+                 |
|              v                      v                      v                 |
|       Graph traversal           Text RAG            Drawing retrieval        |
|       (relationships)       (standards, ICD)        (text to image)          |
|              |                      |                      |                 |
|              +----------------------+----------------------+                 |
|                                     v                                        |
|                   Fused context with provenance tags                         |
|                                     |                                        |
|                                     v                                        |
|                   Review agent --> DFx findings report                       |
|                                     |                                        |
|                                     v                                        |
|      Evaluation (graph vs vanilla) > Review console and API > Cost tracking  |
+------------------------------------------------------------------------------+
```

## Project Stages

| Stage | Focus |
|---|---|
| 1 | Problem framing and a retrieval-strategy map |
| 2 | Graph profiling (NetworkX) and drawing coverage |
| 3 | Cleaning and graph normalization: revisions, dangling relationships, relationship types |
| 4 | Graph retrieval (bounded impact traversal) and text retrieval over the standards |
| 5 | Multimodal drawing retrieval with a CLIP image index |
| 6 | Evidence fusion and the design-review agent |
| 7 | Evaluation: graph retrieval compared with vanilla RAG, side by side |
| 8 | Deployment simulation: Gradio review copilot and FastAPI `/review` endpoint |
| 9 | Monitoring, index cost, cost per question and ROI |

Checkpoints follow Stages 3 and 7, with a final checkpoint after Stage 9.

## Targets

| Metric | Target |
|---|---|
| Relational recall, graph retrieval | above 0.85, and clearly above vanilla RAG |
| Multimodal hit rate at k | above 0.80 |
| Findings precision | above 0.80 |

## Files in This Folder

| File | Contents |
|---|---|
| `axiomfab_design_review_graphrag_learnbay.ipynb` | Project notebook: work through it from top to bottom |
| `axiomfab_design_review_graphrag_dataset.csv` | Parts master, about 800 parts across five modules |
| `axiomfab_design_review_graphrag_relationships.csv` | Typed engineering relationships between parts, about 2,000 rows |
| `drawings/` | 120 simplified assembly drawings (PNG), already unzipped |
| `axiomfab_design_review_graphrag_drawing_captions.csv` | One row of metadata and a caption for each drawing |
| `axiomfab_design_review_graphrag_policy.txt` | DFx Virtual Review Standard, STD-ENG-030, Rev Q2-2024, Design Review Edition |
| `axiomfab_design_review_graphrag_interface_control.txt` | Module Interface Control Document, ICD-ENG-014, Rev Q2-2024 |

Keep these files in the same folder as the notebook. The notebook mentions a `drawings.zip`, but the drawings are already unzipped into `drawings/` here, so the image paths in the caption table (`drawings/DRW-0001.png` and so on) work as they are.

## About the Data

AxiomFab Systems and all its parts, modules, drawings and standards are **fictional**. The exports are deliberately untidy, with inconsistent part-number formats, parts listed with more than one revision, dangling relationships and orphan parts, so that cleaning the graph is part of the project.
