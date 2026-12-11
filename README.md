# SATD_IN_AGENTIC_AI

Data and scripts for the study on Self-Admitted Technical Debt (SATD) in agentic AI frameworks.

## Repository structure

```
SATD_IN_AGENTIC_AI/
├── README.md
├── data/
│   ├── phase1/
│   │   └── phase1_framework_labels.xlsx
│   ├── phase2/
│   │   ├── langchain_client_repos.csv
│   │   ├── llamaindex_client_repos.csv
│   │   ├── metagpt_case_study_repos.csv
│   │   ├── phase2_client_problems.csv
│   │   ├── phase2_standard_satd.csv
│   │   ├── phase2_nofit.csv
│   │   └── phase2_nofit_explicitness.csv
│   └── keywords/
│       ├── SATD_pattern_taxonomy.csv
│       ├── SATD_pattern_evidence.csv
│       └── SATD_excluded_patterns.csv
└── scripts/
    └── figures/
        ├── grey.py
        ├── fig1.py
        └── fig3.py
```

## Contents

| Folder | Description |
|--------|-------------|
| `data/phase1/` | Phase 1 labels from the framework analysis |
| `data/phase2/` | Client repositories (LangChain, LlamaIndex, MetaGPT) and Phase 2 results |
| `data/keywords/` | SATD pattern taxonomy, supporting evidence, and excluded patterns |
| `scripts/figures/` | Scripts that generate the paper figures |
