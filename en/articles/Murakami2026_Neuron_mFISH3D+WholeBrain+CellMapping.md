---
tags:
  - 2026-06
  - date/2026-06-01
  - presenter/TY
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Artificial intelligence-driven whole-brain cell mapping with highly multiplexed in situ hybridization

## Citation (NLM)
Murakami TC, Xia M, Maeda Y, Yin Y, Barbano PE, Lin Z, Mano T, Tainaka K, Reiter S, Heintz N. Artificial intelligence-driven whole-brain cell mapping with highly multiplexed in situ hybridization. Neuron. 2026;114(8):1380-1398. doi:10.1016/j.neuron.2025.12.027

**DOI:** [https://doi.org/10.1016/j.neuron.2025.12.027](https://doi.org/10.1016/j.neuron.2025.12.027)

---

## Background
Understanding an organ as an integrated network of distinct cell types is a central challenge in medicine. Three-dimensional single-cell-resolution imaging has begun to link organ-wide and cellular research in development and disease, but two limitations remain: (1) the inability to stain a broad range of molecular markers, and (2) the lack of an analytical scheme to precisely quantify cell populations. mRNA sequencing and spatial transcriptomics lack scalability in thick tissues, producing discontinuous data that appear as gaps upon volumetric reconstruction. The authors set out to build a tool that visualizes many mRNAs and quantifies cells across an intact whole organ.

---

## Key Experiment Methods
1. **mFISH3D**: a highly multiplexed whole-mount staining technique using repeated fluorescence in situ hybridization, visualizing 10 mRNAs in 3D in an intact mouse brain. The FISH reaction chemistry was dissected to optimize and simplify the four steps (delipidation, primary hybridization, HCR amplification, clearing).
2. **Chemical optimization**: high-temperature MeOH delipidation, RNA-protective hybridization conditions, and 0.2% H₂O₂ bleaching to enable multi-round imaging.
3. **ZenCell (AI workflow)**: a deep-learning organ-analysis platform that uses self-supervised pre-training (pre-trained ViT) to achieve accurate cell segmentation with limited manual annotation.
4. **Applications**: demonstrated across mouse brain, embryo, and kidney, squid brain, and archived adult human cortex; Fos mapping after pharmacological perturbation identified cell-type-specific activated populations.

---

## Results
- mFISH3D enabled 10-plex 3D ISH in an intact mouse brain and, through chemical dissection of the reaction, produced faster and improved staining than prior heuristic protocols (e.g., TRISCO).
- Self-supervised pre-training improved segmentation performance under limited manual labels.
- ZenCell analysis of stained mouse brains revealed unique cell populations activated by pharmacological perturbation (Fos mapping with cell-type specificity).
- High-contrast mRNA staining was achieved in archived adult human tissue, demonstrating applicability to human samples.
- The low H₂O₂ concentration (0.2%) caused no observed tissue damage, and staining/bleaching introduced no notable tissue deformation beyond the global shrinkage associated with clearing.

---

## Perspective
By elucidating the chemical basis of the FISH reaction, mFISH3D achieves whole-organ 3D FISH with a simple molecular composition, and its integration with ZenCell AI analysis provides a systematic framework to quantify cellular ecosystems across large tissue volumes. This opens a powerful approach to studying selective cell vulnerability in disease. Because the method still relies on HCR amplification, more sensitive amplification strategies and extension to thicker tissue remain future directions.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
