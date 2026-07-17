---
tags:
  - 2026-01
  - date/2026-01-06
  - presenter/TK
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Designing synthetic regulatory elements using the generative AI framework DNA-Diffusion

## Citation (NLM)
DaSilva LF, Senan S, Kribelbauer-Swietek JF, et al. Designing synthetic regulatory elements using the generative AI framework DNA-Diffusion. Nat Genet. 2025. doi:10.1038/s41588-025-02441-6

**DOI:** [https://doi.org/10.1038/s41588-025-02441-6](https://doi.org/10.1038/s41588-025-02441-6)

---

## Background
Systematically designing regulatory elements for precise gene-expression control is a central challenge in genomics and synthetic biology. Although large-scale projects have annotated millions of regulatory elements, synthesizing them de novo to achieve desired expression remains difficult. Existing AI methods often lack user control over activity levels, perform inconsistently across cell types, and—most critically—have not been validated in native genomic contexts, relying instead on artificial episomal assays.

---

## Key Experiment Methods
1. DNA-Diffusion: a conditional diffusion generative model trained on DNA accessibility data from diverse cell lines to design 200-bp regulatory elements with cell-type-specific activity.
2. Focused on three cell lines—GM12878 (B-lymphocyte), K562 (leukemia), HepG2 (hepatocellular carcinoma)—using 200-bp sequences around cell-type-specific DHS peak summits, with chromosome-based stratified splitting (chr1 test, chr2 validation) to prevent data leakage.
3. Generated 100,000 synthetic sequences per cell type and evaluated sequence uniqueness, TF-motif composition, predicted accessibility, and capacity to drive gene expression.
4. Functional validation with a 5,850-element STARR-seq library across three cell lines and endogenous gene modulation validated via EXTRA-seq.

---

## Results
- DNA-Diffusion generated 200-bp synthetic elements that recapitulate endogenous transcription-factor binding grammar while exhibiting enhanced cell-type specificity.
- Generated sequences did not memorize training data: only 4.7% had a ≥20-bp alignment hit (vs 23.1% for random genomic and 14.5% for test DHSs); after correcting for repeats, only 0.6% aligned at a ≥30-bp threshold.
- Function was validated across three cell lines using the 5,850-element STARR-seq library.
- Using EXTRA-seq, the authors reactivated AXIN2, a leukemia-protective gene, in its native genomic context.
- The approach outperformed existing computational methods in balancing functional activity with cell-type specificity while maintaining sequence diversity.

---

## Perspective
DNA-Diffusion is a powerful tool for engineering compact, highly specific regulatory elements, with relevance to advancing gene therapies and understanding gene regulation. Its validation in the native genomic context (EXTRA-seq), beyond artificial episomal assays, distinguishes it from prior methods. Extension to more cell types and disease contexts and testing of in vivo applicability remain future goals.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
