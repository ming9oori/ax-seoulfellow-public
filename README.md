# CAPE-KG: Competency-Question Anchored Procedural Evidence Grounding for Domain Knowledge Graph Construction

> **Status:** Under active development (target: EACL 2027)  
> **Data:** Korean enterprise procedural documents (수주·제안 업무)  
> **Standards:** NCS (National Competency Standards) · PCF (Process Classification Framework)

---

## Overview

This repository showcases the structure of an ongoing research project on **evidence-grounded procedural knowledge graph construction** from long Korean enterprise documents.

The core task: given a domain-specific procedural document (e.g., a proposal/sales process manual), automatically extract a structured knowledge graph where every node and edge is grounded to an evidence span in the source text, and linked to standard competency/process taxonomies (NCS, PCF).

**Key contributions (in progress):**
- CAPE schema: Competency-question Anchored Procedural Evidence grounding
- Two-layer KG architecture (Layer1: standard taxonomy backbone · Layer2: evidence-grounded procedural graph)
- Ablation study across 5 baselines + 5 ablation conditions
- Human review pipeline for task frames, procedure edges, and cross-standard mapping

> Full code, data, and models are in a private repository pending paper submission.

---

## Repository Structure (private repo)

```
AX-seoulfellow/                          # Private repository
│
├── scripts/
│   ├── build_ax_epak_internal_kg.py     # Main AX-EPAK KG pipeline (104 KB)
│   ├── build_cape_kg_eacl_experiment.py # CAPE-KG EACL experiment runner (38 KB)
│   ├── build_cep_onto_kg.py             # CEP-Onto draft KG builder (76 KB)
│   ├── run_cep_onto_llm_extraction.py   # LLM-based extraction runner (23 KB)
│   └── run_ax_epak_on_211.sh            # Shell runner for 211 server
│
├── experiments/
│   ├── cape_kg_eacl_20260627/           # CAPE-KG EACL submission experiment
│   │   ├── 00_plan/                     # Requirements matrix
│   │   ├── 01_data/                     # Evaluation chunks · gold annotations · silver reference
│   │   ├── 02_schema/                   # CAPE ontology schema · SHACL shapes · prompts
│   │   │   └── prompts/                 # B0-B5 baseline prompts · P_cape_kg prompt
│   │   ├── 03_predictions/              # Baseline & ablation prediction outputs (JSONL)
│   │   ├── 04_evaluation/               # Main results · CQ answerability · ontology conformance
│   │   ├── 05_review/                   # Active human review queue
│   │   ├── 06_release/                  # Reproducibility manifest · paper readiness checklist
│   │   └── 07_reports/                  # Error analysis · final experiment report
│   │
│   ├── cep_onto_jaije_20260627/         # CEP-Onto draft (API LLM baseline)
│   │   ├── 00-13: data prep & schema design
│   │   ├── 14-17: ontology TBox · SHACL shapes · tool schemas · predicate registry
│   │   ├── 18-22: Layer1 NCS/PCF nodes & edges
│   │   ├── 23-31: Layer2 procedural graph
│   │   ├── 32-34: alias dict · conflict review queue
│   │   ├── 35-36: gold annotations · experiment config
│   │   ├── 37-43: evaluation & reports
│   │   └── 44: final_graph.ttl          # Full RDF graph (2.9 MB)
│   │
│   └── cep_onto_jaije_20260627_gpu_llm/ # CEP-Onto draft (GPU LLM variant)
│
├── outputs/                             # AX-EPAK internal KG build outputs
│   ├── 00_manifest/                     # Data manifest (28 source files)
│   ├── 01_layer1/                       # NCS nodes (4,109) · PCF nodes (5,301) · edges
│   ├── 02_ocr/                          # OCR sentences (5,009) · chunks (214) · doc structure
│   ├── 03_schema/                       # Allowed predicates · CQs · domain-range constraints
│   ├── 04_task_frames/                  # Task frame candidates · canonical task catalog
│   ├── 05_procedure/                    # Procedure structures · edges
│   ├── 06_triples/                      # Evidence anchors · Layer2 triples (schema-validated)
│   ├── 07_layer2_graph/                 # Layer2 nodes (179) · edges (906) · evidence index
│   ├── 08_mapping/                      # NCS mapping (110) · PCF mapping (110) · review sheet
│   ├── 09_visualization/                # kg_viewer.html · GraphML · Neo4j CSV
│   │                                    #   Visualization: 9,589 nodes · 10,499 edges
│   └── 10_evaluation/                   # CQ answerability · internal review sample · build report
│
└── handoff-hanyang/                     # Source data package (for collaborators)
    ├── 01_ncs/                          # NCS classes (4 levels) · competency units
    ├── 02_pcf/                          # PCF process data · metrics (20 industries)
    ├── 03_onet/                         # O*NET occupations
    ├── 04_jao/                          # JAO ontology spec · schemas · instances
    ├── 05_mappings/                     # Cross-standard mapping edges
    ├── 06_suju_focus/                   # Domain-specific subset (수주·제안)
    ├── ocr_outputs/                     # DeepSeek-OCR page outputs
    └── tools/                           # OCR pipeline tools
```

---

## Key Numbers

| Metric | Value |
|--------|-------|
| Source OCR sentences | 5,009 |
| Layer1 NCS nodes | 4,109 |
| Layer1 PCF nodes | 5,301 |
| Layer2 nodes | 179 |
| Layer2 edges | 906 |
| NCS mapping candidates | 110 |
| PCF mapping candidates | 110 |
| Visualization nodes | 9,589 |
| Visualization edges | 10,499 |

### CAPE-KG Experiment Results (EACL submission)

| Condition | Precision | Recall | F1 | Ontology Conformance |
|-----------|-----------|--------|----|----------------------|
| B0 Plain LLM | 0.274 | 0.151 | 0.195 | 0.000 |
| B1 Predicate-constrained | 1.000 | 0.800 | 0.889 | 0.000 |
| B4 Taxonomy-RAG | 1.000 | 0.709 | 0.829 | 1.000 |
| B5 Procedural-prompt | 1.000 | 0.292 | 0.451 | 1.000 |
| **P (CAPE-KG, full)** | **1.000** | **1.000** | **1.000** | **1.000** |
| P - CQ | 1.000 | 0.833 | 0.909 | 1.000 |
| P - Evidence | 1.000 | 1.000 | 1.000 | 1.000 (grounding: 0) |
| P - Validator | 0.973 | 1.000 | 0.986 | 0.952 |

---

## Method Overview

```
Source Document (Korean procedural text)
        |
        v
[OCR + Sentence Segmentation]
        |
        v
[Layer1 Construction]
  NCS taxonomy --+
  PCF taxonomy --+--> Standard backbone nodes & edges
        |
        v
[CQ-Anchored Schema Retrieval]
  Competency Questions -> predicate constraints -> slot definitions
        |
        v
[Layer2 Extraction]
  Task Frame detection -> Procedure edge extraction -> Evidence grounding
        |
        v
[Validation]
  SHACL conformance · Procedural consistency · Hallucination audit
        |
        v
[Standard Bridge]
  Layer2 <--mapping edges--> Layer1 (NCS/PCF/O*NET)
        |
        v
[Output]
  RDF graph (.ttl) · GraphML · Neo4j CSV · Interactive viewer
```

---

## Citation

```bibtex
@inproceedings{cape-kg-2027,
  title     = {CAPE-KG: Competency-Question Anchored Procedural Evidence Grounding
               for Domain Knowledge Graph Construction},
  author    = {},
  booktitle = {Proceedings of EACL 2027},
  year      = {2027},
  note      = {Under review}
}
```

---

*Code and data will be released upon paper acceptance.*
