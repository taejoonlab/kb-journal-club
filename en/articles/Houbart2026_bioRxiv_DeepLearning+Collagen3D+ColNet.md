---
tags:
  - 2026-07
  - date/2026-07-13
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-07.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Deep learning enables feature extraction of 3D collagen architecture in cleared fibrotic tissues

## Citation (NLM)
Houbart W, Schelfaut L, Vavladeli AD, Borges N, Boelens M, Brenis Gómez CM, et al. Deep learning enables feature extraction of 3D collagen architecture in cleared fibrotic tissues. bioRxiv. 2026. doi:10.64898/2026.02.25.707675

**DOI:** [https://doi.org/10.64898/2026.02.25.707675](https://doi.org/10.64898/2026.02.25.707675)

---

## Background
Light-sheet fluorescence microscopy (LSFM) enables deep optical sectioning of large, cleared tissues, but effective clearing of collagen-rich tissues remains a persistent technical challenge, and standardized workflows integrating 3D imaging with computational analysis of collagen architecture are lacking. Collagens are the most abundant protein family in the body (up to 30% of total protein), providing structural integrity to the extracellular matrix (ECM) and regulating tissue homeostasis; their excessive deposition is linked to fibrotic disorders and cancer progression. Collagen architecture is best analyzed in 3D because 2D methods cannot capture tumor–matrix dynamics.

---

## Key Experiment Methods
1. **Optimized tissue clearing**: DISCO-based clearing incorporating Fast Green FCF for collagen labeling, achieving optical transparency of collagen-dense tissues.
2. **Volumetric light-sheet imaging**: high-resolution volumetric datasets acquired on the Benchtop mesoSPIM platform; multimodal collagen imaging cross-validated by two-photon microscopy with the Schmidt-Voigt objective.
3. **ColNet**: a U-Net model for automated collagen-fiber segmentation of large volumetric datasets, built on the open-source ZeroCostDL4Mic / DL4MicEverywhere frameworks.
4. **Sample types**: experimental desmoid tumors (collagen-dense proxy), human skin biopsies, and fibrotic mouse lung and liver tissues (including FFPE samples).

---

## Results
- DISCO-based clearing with Fast Green FCF achieved optical transparency and full 3D visualization of collagen architecture in desmoid tumors, human skin biopsies, and fibrotic mouse lung and liver (including FFPE).
- Volumetric datasets acquired on mesoSPIM were validated by multimodal two-photon microscopy imaging.
- ColNet segmented collagen fibers automatically and generalized robustly across diverse human and mouse tissues without retraining or hyperparameter adjustment.
- The pipeline quantitatively captured structural features, e.g., a more densely packed collagen network in the tumor microenvironment.

---

## Perspective
The study presents an integrated pipeline combining optimized clearing, volumetric light-sheet imaging, and deep-learning feature extraction, providing a foundation for quantitative assessment of cell–ECM dynamics in fibrotic contexts. ColNet's cross-tissue generalization suggests broad applicability without retraining burden. The work is a preprint (non-peer-reviewed), and extending the biological/clinical interpretation of the quantitative metrics remains future work.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
