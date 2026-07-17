---
tags:
  - 2026-03
  - date/2026-03-18
  - presenter/TY
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# CANTAC-seq analysis reveals E2f1 and Otx1 coordinate zygotic genome activation in Xenopus tropicalis

## Citation (NLM)
Cui H, Liang W, Shi Z, Zhang L, Li G, Chen R, Tian C, Gan D, Shi X, Sun Z, Zhu Q, Fang L, Huang H, Hu Y, Chen Y, Chen W. CANTAC-seq analysis reveals E2f1 and Otx1 coordinate zygotic genome activation in Xenopus tropicalis. Nat Commun. 2025;16:10101. doi:10.1038/s41467-025-65146-8

**DOI:** [https://doi.org/10.1038/s41467-025-65146-8](https://doi.org/10.1038/s41467-025-65146-8)

---

## Background
Zygotic genome activation (ZGA) is tightly linked to the modulation of chromatin accessibility by maternal transcription factors. Understanding how accessible chromatin is established and identifying the key maternal regulators are crucial for comprehending this process. Xenopus tropicalis is a classical developmental-biology model owing to its abundant egg supply and easily manipulated embryos, but its high yolk content interferes with transposase activity, making ATAC-seq essentially impossible on early whole embryos—particularly before the mid-blastula transition (MBT). Consequently, the genome-wide chromatin accessibility landscape and its dynamics prior to the MBT remained poorly understood.

---

## Key Experiment Methods
1. **Development of CANTAC-seq**: concanavalin A (ConA) bead-based nucleus capture, yolk removal, and optimized on-beads Tn5 tagmentation followed by sequencing of accessible chromatin.
2. **Validation**: comparison with standard ATAC-seq in mESCs and human K562 cells (R=0.99), matched insert-size distribution and TSS enrichment.
3. **Stage-resolved profiling**: chromatin accessibility mapped across stages 7–13 (blastula to neurula), two biological replicates per stage.
4. **Comparative analysis**: cross-referencing with published DNase-seq/ATAC-seq and histone-mark ChIP-seq data.
5. **Motif analysis and perturbation experiments**: to interrogate E2f1 and Otx1 function.

---

## Results
- CANTAC-seq was the only method able to successfully map accessible chromatin in yolk-rich early X. tropicalis embryos (approximately 81–87% nuclei recovered).
- Chromatin was almost inaccessible at stage 7 (339 peaks) but opened drastically at stage 8 (23,731 peaks) and increased progressively to stages 9–13 (up to 47,726 peaks); a substantial fraction of early accessible regions was maintained through later stages.
- E2f binding motifs were highly enriched at promoters opened during ZGA; perturbation showed that E2f1 acts as a **repressor**, inhibiting the establishment of the open chromatin landscape prior to the MBT.
- The transcriptional activator Otx1 coordinates with E2f1 to regulate chromatin accessibility and the timely activation of zygotic genes.
- Together, E2f1 and Otx1 determine the timing of expression of a subset of genes required for zygotic transcription and germ-layer differentiation.

---

## Perspective
CANTAC-seq enables robust chromatin profiling from yolk-rich, low-input samples, solving a long-standing technical barrier for studying the chromatin regulatory landscape of early embryos before the MBT. The study establishes that a sequence-specific transcriptional repressor (E2f1) participates in chromatin changes during ZGA and supports a conceptual model in which activator–repressor coordination (Otx1–E2f1) sets the timing of zygotic gene activation.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
