---
tags:
  - 2026-01
  - date/2026-01-27
  - presenter/SSY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
raw_data:
  self_deposited:
    - "NCBI SRA: SRA049159"
---

# Massively parallel functional dissection of mammalian enhancers in vivo

## Citation (NLM)
Patwardhan RP, Hiatt JB, Witten DM, Kim MJ, Smith RP, May D, et al. Massively parallel functional dissection of mammalian enhancers in vivo. Nat Biotechnol. 2012;30(3):265-270. doi:10.1038/nbt.2136

**DOI:** [https://doi.org/10.1038/nbt.2136](https://doi.org/10.1038/nbt.2136)

---

## Background
The functional consequences of genetic variation in mammalian regulatory elements are poorly understood. Although diverse methods predict the effects of protein-coding variants, estimating the functional effects of variation in cis-regulatory elements remains challenging. Understanding the architecture and internal grammar of regulatory elements is essential for elucidating the mechanistic basis of regulatory activity, enabling de novo design of synthetic elements, and predicting the consequences of noncoding variation. The authors' earlier "synthetic saturation mutagenesis" method was successful but limited by synthesis cost, restricted mutation combinations, oligonucleotide length limits (200–300 bp), limited access, and a cell-free in vitro assay that poorly captured biological context.

---

## Key Experiment Methods
1. **MPFD (massively parallel functional dissection)**: each enhancer was assembled by polymerase cycling assembly (PCA) into a library of >100,000 mutant haplotypes with 2–3% divergence from the wild-type sequence.
2. **Tag linkage**: each haplotype was linked to a unique sequence tag embedded within a transcriptional cassette.
3. **In vivo assay**: each enhancer library was introduced into mouse liver, and the relative activities of individual haplotypes were measured en masse by sequencing the transcribed tags.
4. **Effect estimation**: linear regression yielded highly reproducible estimates of the effect of every possible single-nucleotide change on enhancer activity.
5. **Target enhancers**: three mammalian enhancers active in the liver—ALDOB, ECR11, and LTV1.

---

## Results
- The functional consequence of most mutations was modest: ~22% affected activity by >1.2-fold and ~3% by >2-fold.
- Several, but not all, positions with higher effects showed evidence of purifying selection or co-localized with known liver-associated transcription-factor binding sites.
- MPFD generated highly complex libraries in which all possible single-nucleotide substitutions were present on many individual haplotypes and yielded reproducible effect estimates; most co-occurring substitutions affected activity independently of one another.

---

## Perspective
MPFD enables single-nucleotide-resolution dissection of mammalian enhancers in vivo, demonstrating that evolutionary constraint and predicted transcription-factor binding sites are often—but not always—concordant with measured effect sizes, underscoring the value of direct empirical high-resolution functional analysis. The approach could be extended to additional tissues and coupled with other assays.

---

## Data Availability
- **Self-deposited**: raw sequencing reads were submitted to the NCBI Short Read Archive under accession **SRA049159**. A full list of interrogated mutations with effect sizes and P values is provided as Supplementary Data.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
