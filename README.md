# GraphRAG-DS Supplementary Materials

This archive accompanies the MethodsX protocol article:

**Evidence-linked, human-reviewed, versioned knowledge graph protocol for persistent agent memory**

## Contents

| File / Folder | Description |
|---------------|-------------|
| **S1/** | Protocol algorithm (pseudocode + notes) – `GraphRAG-DS_Algorithm.md` |
| **S2/** | Python reference implementation, unit tests, `evaluate.py`, Colab notebook, requirements |
| **S3/** | Synthetic fixture (300 sources, 900 facts, 300 reviews, 300 drift records) as CSV + Excel |
| **tables/** | Excel workbooks of the synthetic tables (identical to S3) |

## Running in Google Colab

1. Upload the `S2` folder (or clone the git repo).
2. Open `GraphRAG_DS_Colab.ipynb`.
3. Run all cells. The evaluation reproduces the fault-injection and timing numbers reported in the manuscript.

## Git / reproducibility

- All code is pure Python ≥ 3.9 with zero hard dependencies for the core tests.
- Random seed for synthetic data generation is fixed at 42.
- Source checksums, version hashes and audit records are deterministic given the same inputs.

## Important

The synthetic data and the reference implementation are for **protocol mechanics and software testing only**. They do **not** constitute evidence of retrieval quality, factual accuracy or clinical utility.
