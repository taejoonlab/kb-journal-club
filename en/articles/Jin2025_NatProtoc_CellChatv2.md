---
tags:
  - 2026-03
  - date/2026-03-18
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# CellChat for systematic analysis of cell–cell communication from single-cell transcriptomics

## Citation (NLM)
Jin S, Plikus MV, Nie Q. CellChat for systematic analysis of cell–cell communication from single-cell transcriptomics. Nat Protoc. 2025;20(1):180-219. doi:10.1038/s41596-024-01045-4

**DOI:** [https://doi.org/10.1038/s41596-024-01045-4](https://doi.org/10.1038/s41596-024-01045-4)

---

## Background
Advances in single-cell sequencing allow systematic, reduced-bias exploration of cell–cell communication in tissues. A key challenge is integrating known molecular interactions and measurements into a framework that identifies and analyzes complex communication networks. The authors previously developed CellChat, a computational tool that infers and analyzes cell–cell communication networks from single-cell transcriptomic data, and here provide a step-by-step protocol for the improved CellChat v2.

---

## Key Experiment Methods
1. CellChat quantifies the signaling communication probability between two cell groups using a simplified mass-action-based model that incorporates ligand–receptor interactions with multisubunit structure and modulation by cofactors.
2. Performs systematic and comparative analysis of communication using various quantitative metrics and machine-learning approaches.
3. CellChat v2 additions: extra comparison functionalities, an expanded database of ligand–receptor pairs with rich functional annotations, and an Interactive CellChat Explorer.
4. Protocol covers inference/analysis from a single dataset and identification of altered intercellular communication, signals, and cell populations across datasets from different biological conditions. The R toolkit and tutorials are available on GitHub (jinworks/CellChat).

---

## Results
- CellChat v2 expands the ligand–receptor pair database, enriches functional annotations, and adds an Interactive CellChat Explorer.
- It supports both single-dataset analysis and cross-condition comparison (e.g., healthy vs disease), enabling identification of altered intercellular communication, signaling pathways, and involved cell populations.
- Analysis typically takes ~5 min depending on dataset size and requires only a basic understanding of R and single-cell analysis, without specialized bioinformatics training.

---

## Perspective
CellChat v2 is an accessible tool to systematically infer, quantify, and visualize cell–cell communication from single-cell transcriptomics; its comparative functionalities and expanded database enable interpretation of communication rewiring across contexts such as tissue homeostasis, disease, and regeneration. The reproducible step-by-step protocol and open software provide a widely adoptable standard workflow.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
