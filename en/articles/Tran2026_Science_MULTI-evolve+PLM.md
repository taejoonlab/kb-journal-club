---
tags:
  - 2026-05
  - date/2026-05-11
  - presenter/SSY
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Rapid directed evolution guided by protein language models and epistatic interactions

## Citation (NLM)
Tran VQ, Nemeth M, Bartie LJ, Chandrasekaran SS, Fanton A, Moon HC, et al. Rapid directed evolution guided by protein language models and epistatic interactions. Science. 2026;392:eaea1820. doi:10.1126/science.aea1820

**DOI:** [https://doi.org/10.1126/science.aea1820](https://doi.org/10.1126/science.aea1820)

---

## Background
Protein function is determined by an amino acid sequence of length N, where a single mutation can enhance function and multiple mutations combine in hard-to-predict (epistatic) ways. Protein engineering must search a vast 20^N sequence landscape. Traditional directed evolution requires slow, stepwise experimental mutation stacking; conventional ML-guided methods need extensive variant screening and many rounds to model complex epistasis accurately; and many methods rely on costly, length-limited gene synthesis. The authors sought a universal approach for rapid evolution of any protein.

---

## Key Experiment Methods
1. **MULTI-evolve** (Model-guided, Universal, Targeted installation of multimutants): an ML-guided end-to-end framework.
2. Protein language model (PLM) ensemble (e.g., ESM2-3B, ESMC-6B) to discover function-enhancing mutations.
3. Epistatic modeling using double mutants and neural networks to extrapolate to enhanced multimutants.
4. **MULTI-assembly** multisite mutagenesis synthesizing up to nine mutations with up to 70% efficiency.
5. A single round of ML-guided directed evolution ("lab-in-the-loop") plus computational benchmarking across 73 (discovery) and 12 (extrapolation) protein datasets.

---

## Results
- The PLM ensemble increased discovery of function-enhancing mutations across 73 protein datasets, and the neural-network multimutant extrapolation surpassed standard methods across 12 datasets.
- Applied to three proteins: improved soybean ascorbate peroxidase (APEX) catalytic activity >100-fold and CRISPR-Cas13d trans-splicing activity 10-fold.
- Multiobjective optimization of an anti-CD122 antibody simultaneously improved expression sixfold and binding affinity threefold.
- Complex multimutants were rapidly designed and synthesized with a single round of ML-guided directed evolution.

---

## Perspective
MULTI-evolve enables a new protein-engineering paradigm in which complex multimutants can be rapidly designed and synthesized for any protein, including multiobjective optimization of therapeutically relevant properties. With advances in PLMs and computational oracles for protein-ligand interactions, its ability to sift the sequence landscape for hyperfunctional proteins will grow.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
