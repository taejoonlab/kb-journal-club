---
tags:
  - 2026-05
  - date/2026-05-06
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# SPARK-seq: A high-throughput platform for aptamer discovery and kinetic profiling

## Citation (NLM)
Luo G, Song J, Fu Y, Jiang Y, Gao Y, Zhong Z, Li L, Wei Y, Jia HR, Guo L, Fu T, Wu Q, Tan W. SPARK-seq: A high-throughput platform for aptamer discovery and kinetic profiling. Science. 2026;391:51. doi:10.1126/science.adv6127

**DOI:** [https://doi.org/10.1126/science.adv6127](https://doi.org/10.1126/science.adv6127)

---

## Background
Cell surface proteins represent the majority of clinically actionable targets and are vital to cellular communication, signaling, and homeostasis. However, methods for generating high-affinity molecular probes such as aptamers against these targets remain limited. Current approaches are low-throughput and often compromise native protein conformations, leaving most such targets underexplored and hindering aptamer-based diagnostic and therapeutic development.

---

## Key Experiment Methods
1. Developed **SPARK-seq** (single-cell perturbation-driven aptamer recognition and kinetics sequencing), combining CRISPR-based genetic perturbation with single-cell multiomics to concurrently profile genetic perturbations, gene expression, and protein binding within one single cell.
2. After four rounds of Cell-SELEX enrichment, screened the aptamer library against a pooled population of cells subjected to CRISPR knockout of 13 surface proteins.
3. Single-cell sequencing enabled simultaneous detection of gRNAs, transcriptomes, and aptamer binding events.
4. Analysis via the **SPARTA** computational pipeline (single-cell perturbation-aptamer recognition and targeted aptamer-generation algorithm), including a CNN-based classifier and a generative module.
5. Orthogonal validation using flow cytometry (FCM), surface plasmon resonance (SPR), and microscale thermophoresis (MST).

---

## Results
- Analyzed 8,466 high-quality single cells and clustered the top 10,000 unique aptamer sequences into 1,906 families.
- Differential binding analysis identified 5,535 aptamer sequences targeting eight distinct surface proteins.
- Orthogonal validation confirmed target specificity and nanomolar affinities, and resolved complex binding patterns, including an integrin-targeting aptamer recognizing ITGA3/ITGB1 and a single aptamer binding multiple PTPR paralogs.
- SPARK-seq preferentially enriched aptamers with slow dissociation rates (k_off): binding difference (−log2FC) correlated strongly with k_off (R² = 0.8–0.9) but not with equilibrium affinity (K_D), highlighting its capacity to isolate aptamers with prolonged target engagement.
- SPARTA's CNN-based classifier achieved ~97% accuracy in predicting PTK7-binding sequences, and its generative module produced functional variants with improved kinetic profiles.

---

## Perspective
SPARK-seq unites CRISPR-mediated genetic perturbation, single-cell transcriptomics, and sequence-based aptamer profiling with the deep-learning framework SPARTA. The authors propose that this establishes a foundation for "Aptomics," a multi-omics framework for large-scale, sequencing-driven decoding of aptamer binding specificities and target properties. By converting millions of aptamer-binding events into high-dimensional sequencing data anchored to genetic and transcriptional states, SPARK-seq expands the dynamic range for detecting low-abundance and conformation-sensitive targets and supports rapid, scalable discovery and rational optimization of high-specificity aptamers.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
