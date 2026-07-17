---
tags:
  - 2026-04
  - date/2026-04-01
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Protenix — Advancing Structure Prediction Through a Comprehensive AlphaFold3 Reproduction

## Citation (NLM)
Chen X, Zhang Y, Lu C, Ma W, Guan J, Gong C, Yang J, Zhang H, Zhang K, Wu S, Zhou K, Yang Y, Liu Z, Wang L, Shi B, Shi S, Xiao W; ByteDance AML AI4Science Team. Protenix — Advancing Structure Prediction Through a Comprehensive AlphaFold3 Reproduction. bioRxiv [Preprint]. 2025 Jan 11. doi:10.1101/2025.01.08.631967

**DOI:** [https://doi.org/10.1101/2025.01.08.631967](https://doi.org/10.1101/2025.01.08.631967)

---

## Background
Understanding the three-dimensional structures of biological molecules has revolutionized our ability to study and manipulate molecular function, yet predicting complex structures involving multiple biomolecules—protein-ligand, protein-nucleic acid, and antibody-antigen interactions—poses additional challenges. AlphaFold 3 (AF3) set a new milestone, but its limited accessibility—absent code and certain ambiguities and typographical errors in the paper—makes it hard to reproduce or improve. Open-source efforts like HelixFold3 and Chai-1 made strides, but the lack of comprehensive training code and preprocessed data remained a barrier. The ByteDance AML AI4Science Team introduces Protenix, a comprehensive AF3 reproduction designed to lower these barriers.

---

## Key Experiment Methods
1. **AF3 reproduction**: Protenix implemented from the AF3 paper's descriptions, refining ambiguous steps, correcting typographical errors, and making targeted adjustments based on observed model behavior.
2. **Training data**: experimental structures from the PDB (cutoff 30 Sep 2021) plus predicted protein-monomer structures from AlphaFold2/OpenFold; a single model was trained (in contrast to AF3's two-cutoff approach) due to resource limitations.
3. **Benchmarks**: comparison against AF3, AlphaFold-Multimer 2.3 (AF2.3), and RoseTTAFold2NA (RF2NA) across ligands (PoseBusters V2), protein interfaces (Low Homology Recent PDB Set), nucleic acids, and RNA (CASP15 RNA).
4. **Inference setup**: 25 predictions per PDB entry (5 model seeds × 5 diffusion samples), ranked by confidence scores.
5. **Open-sourcing**: model weights, inference code, and trainable code released.

---

## Results
- Protenix achieved strong performance across different molecular types.
- Ligands (PoseBusters V2): it slightly outperformed AF3-2019 in both RMSD (≤2Å pocket-aligned) and PB-Valid success rates, suggesting current state-of-the-art for the protein-ligand cofolding task.
- As a fully open-source model, it empowers researchers to generate novel predictions and fine-tune the model for specialized applications.
- By sharing the reproduction experience—refining ambiguous steps and correcting typographical errors—it supports community efforts to build on these improvements.

---

## Perspective
Through a comprehensive reproduction of AF3, Protenix openly provides training code, preprocessed data, and model weights, substantially lowering the barrier to access advanced biomolecular structure-prediction models. It serves as a foundational resource enabling the interdisciplinary community to fully reconstruct, utilize, and improve these models. This is a non-peer-reviewed preprint, and a single model was trained (rather than AF3's dual-cutoff design) owing to resource constraints.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
