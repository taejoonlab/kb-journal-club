---
tags:
  - 2026-03
  - date/2026-03-18
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# MOSAIC: A Structured Multi-level Framework for Probabilistic and Interpretable Cell-type Annotation

## Citation (NLM)
Yang M, Qi J, Lan M, Huang J, Jin S. MOSAIC: A Structured Multi-level Framework for Probabilistic and Interpretable Cell-type Annotation. bioRxiv. 2026. doi:10.64898/2026.01.31.702798

**DOI:** [https://doi.org/10.64898/2026.01.31.702798](https://doi.org/10.64898/2026.01.31.702798)

---

## Background
Accurate cell-type annotation is a foundational task in single-cell RNA sequencing (scRNA-seq) analysis, yet it is fundamentally challenged by cellular heterogeneity, gradual lineage transitions, and technical noise. As single-cell atlases expand in scale and resolution, most existing annotation approaches operate at a single analytical level and encode cell identity as fixed categorical labels, limiting their ability to represent uncertainty, mixed biological states, and population-level structure.

---

## Key Experiment Methods
1. Developed MOSAIC (Multi-level prObabilistic and Structured Adaptive IdentifiCation), integrating cell-level marker evidence with cluster-level population context in a unified probabilistic system.
2. Formulated cell-type assignment as a coordinated multi-level inference process, in which single-cell probabilistic evidence is aggregated, constrained, and refined by population context—rather than as independent per-cell prediction.
3. Combined direction-aware marker scoring, dual-layer probabilistic representation, and adaptive cross-level refinement to quantify and propagate uncertainty across scales.
4. Benchmarked against representative methods (e.g., SingleR) across six real tissues—PBMC, liver, colon, pancreas, lung, retina—using consistent protocols and default parameters.

---

## Results
- MOSAIC yields coherent annotations that preserve fine-grained single-cell variation while maintaining population-level consistency, and quantifies and propagates uncertainty.
- Across the six-tissue benchmark it was compared with major methodological paradigms (reference-based SingleR, pretrained classifiers) and demonstrated the practical benefits of multi-level probabilistic integration.
- It represents mixed biological states and lineage transitions beyond the limits of fixed categorical labels.

---

## Data Availability
Reused/cited public datasets (used for benchmarking; no self-generated raw data):
- Retina: GSE137537
- Colon/pancreas series: GSE81547, GSE116222
- Liver: GSE124395
- Additionally PBMC (Seurat guided clustering tutorial data) and lung (Weizmann Institute 3CA lung atlas; Qian et al., 2020).

---

## Perspective
MOSAIC reframes cell-type annotation as multi-level probabilistic inference, achieving interpretability and uncertainty quantification simultaneously. Coordinating cell-level evidence with population-level context is especially useful in large atlases where gradual lineage transitions and mixed states are common, offering a direction to overcome the limits of fixed-label methods. (This is a bioRxiv preprint and has not yet been peer reviewed.)

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
