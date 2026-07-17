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

# IntelliFold-2: Surpassing AlphaFold 3 via Architectural Refinement and Structural Consistency

## Citation (NLM)
Qiao L, Yan H, Liu G, Guo G, Sun S. IntelliFold-2: Surpassing AlphaFold 3 via Architectural Refinement and Structural Consistency. bioRxiv [Preprint]. 2026 Feb 14. doi:10.64898/2026.02.09.704787

**DOI:** [https://doi.org/10.64898/2026.02.09.704787](https://doi.org/10.64898/2026.02.09.704787)

---

## Background
Accurate prediction of biomolecular structure and interactions is central to mechanistic biology and therapeutic discovery, with increasing emphasis on challenging settings such as antibody-antigen interactions and protein-ligand co-folding. AlphaFold 3 (AF3) was a landmark that substantially expanded the scope and reliability of unified biomolecular structure and interaction modeling. Following their initial IntFold release, the IntelliGen AI team presents IntelliFold-2, an open-source structure-prediction model that improves accuracy and robustness through architectural refinement and multiscale structural consistency.

---

## Key Experiment Methods
1. **Latent Space Scaling**: increasing the dimensionality of latent representations within Pairformer blocks to enhance expressivity and hardware utilization (MFU).
2. **Principled multiscale structural representations**: revised atom-attention formulation plus stochastic atomization to strengthen fine-grained atomic-interaction capture.
3. **Policy-guided diffusion sampling**: reinforcement learning via Proximal Policy Optimization (PPO) to fine-tune the diffusion module, improving inference-time sampling reliability and reducing random failures.
4. **Difficulty-aware loss reweighting**: a focal-loss–style scheme allocating more gradient signal to hard examples (flexible loops, ambiguous side chains).
5. **High-fidelity data curation**: reprocessed PDB dataset and expanded self-distillation dataset.
6. **Three variants released**: Flash (efficient/fine-tuning, 12 Pairformer blocks), v2 (48 widened blocks, most accurate open-source), and Pro (server-side flagship with PPO-enhanced sampling).

---

## Results
- On Foldbench, IntelliFold-2 established a new state of the art, with particularly strong gains over AF3 in therapeutically relevant categories—antibody-antigen docking and protein-ligand co-folding.
- Comparative metrics (Table 1): IntelliFold-2 reached 0.89 LDDT for protein monomers (AF3 0.88) and 68.3% for protein-RNA (AF3 62.3%, % DockQ>0.23); protein-protein was comparable to AF3 (71.9 vs 72.9) and RNA monomer was lower than AF3 (0.58 vs 0.61).
- For antibody-antigen (ABAG) and protein-ligand interactions, v2 and v2-Pro showed a significant lead over AF3 (success: ABAG DockQ>0.23; protein-ligand lRMSD<2Å with LDDT-PLI>0.8).

---

## Perspective
IntelliFold-2 advances open-source biomolecular structure prediction by combining scalable model capacity with self-consistent multiscale representations, more reliable diffusion sampling, and difficulty-aware loss reweighting, yielding strong gains especially for antibody-antigen and protein-ligand tasks while providing variants that balance efficiency and accuracy. Notably, this is a non-peer-reviewed preprint, and in some categories (e.g., RNA monomer) it does not surpass AF3.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
