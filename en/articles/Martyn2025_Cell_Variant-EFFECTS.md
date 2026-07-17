---
tags:
  - 2026-01
  - date/2026-01-27
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Rewriting regulatory DNA to dissect and reprogram gene expression

## Citation (NLM)
Martyn GE, Montgomery MT, Jones H, Guo K, Doughty BR, Linder J, et al. Rewriting regulatory DNA to dissect and reprogram gene expression. Cell. 2025;188(12):3349-3366. doi:10.1016/j.cell.2025.03.034

**DOI:** [https://doi.org/10.1016/j.cell.2025.03.034](https://doi.org/10.1016/j.cell.2025.03.034)

---

## Background
Regulatory DNA provides a platform for transcription factor (TF) binding that encodes cell-type-specific gene expression, yet the effects and programmability of regulatory sequences remain difficult to map or predict. Existing high-throughput methods have important limitations: massively parallel reporter assays (MPRAs) measure element activity on plasmids or viral integration sites but do not model endogenous genomic context, while CRISPR nucleases and base editing lack the flexibility to precisely reprogram sequences and often produce multiple edits per gRNA, complicating interpretation. A high-throughput approach was needed to introduce arbitrary designed edits into endogenous regulatory DNA and quantify their effects on nearby gene expression.

---

## Key Experiment Methods
1. **Variant-EFFECTS** (variant effects from flow-sorting experiments with CRISPR targeting screens): designed edits are encoded as a library of CRISPR prime-editing guide RNAs (pegRNAs) delivered by lentivirus into cells expressing the PE2 prime editor.
2. **Prime-editing induction**: PE2 is activated via a doxycycline-inducible promoter for 14+ days and then removed for 7+ days so that editing/binding does not itself interfere with regulation at the targeted site.
3. **Expression-based sorting**: target-gene expression is labeled with RNA FlowFISH or a fluorescent antibody; cells are FACS-sorted into expression bins, and genomic DNA from each bin is PCR-amplified and sequenced to measure edit frequencies.
4. **Quantitative analysis workflow**: accounting for editing efficiency and cell ploidy, the frequencies of all possible genotypes (heterozygous and homozygous) are inferred and effect sizes estimated by maximum likelihood estimation, correcting the type 1 and type 2 pitfalls of prior methods.
5. **Application**: three regulatory elements for two genes across two cell types were systematically dissected and reprogrammed using tiling mutagenesis and TF-motif insertions.

---

## Results
- **Proof of concept**: three edits disrupting the first 5' splice donor motif of PPIF in THP-1 monocytes reduced PPIF expression by -80% to -52%, validated by qPCR on homozygous clones.
- **Endogenous binding sites**: revealed endogenous binding sites with effects specific to genomic context, including some missed by reporter assays.
- **Cell-type specificity**: effects of TF-motif insertions into a promoter were modulated by differences in promoter responsiveness across cell types and states.
- **Model limitations**: sequence-based deep learning models had varying (limited) accuracy at predicting the effect sizes of endogenous edits.
- **Tuning expression**: small edits (≤10 bp) designed by a deep-learning-based optimization framework tuned expression over a large range (-86% to +140%), suggesting new therapeutic possibilities for targeting regulatory DNA.

---

## Perspective
Variant-EFFECTS overcomes key technical barriers to high-throughput study of DNA variant effects on gene expression in an endogenous context. It provides a generalizable tool to dissect regulatory DNA, generate gold-standard data to train and evaluate predictive models, and identify genome-editing reagents that tune gene expression—pointing toward prime-editing-based therapeutics that modulate expression in a cell-type-specific fashion.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
