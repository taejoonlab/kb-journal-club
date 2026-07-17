---
tags:
  - 2026-04
  - date/2026-04-15
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Multiple overlapping binding sites determine transcription factor occupancy

## Citation (NLM)
Khetan S, Carroll BS, Bulyk ML. Multiple overlapping binding sites determine transcription factor occupancy. Nature. 2025;646:1001. doi:10.1038/s41586-025-09472-3

**DOI:** [https://doi.org/10.1038/s41586-025-09472-3](https://doi.org/10.1038/s41586-025-09472-3)

---

## Background
Transcription factors (TFs) regulate gene expression by binding DNA in a sequence-specific manner. High-throughput in vitro technologies such as protein-binding microarrays and HT-SELEX have revealed the DNA-binding specificities of hundreds of TFs, but they have a limited ability to reliably identify lower-affinity DNA binding sites. Such lower-affinity sites are increasingly recognized as important for precise spatiotemporal control of gene expression during development. The authors hypothesized that the gap between in vitro binding data and in vivo TF occupancy arises from an inability to reliably detect lower-affinity TF–DNA interactions.

---

## Key Experiment Methods
1. Developed **PADIT-seq** (protein affinity to DNA by in vitro transcription and RNA sequencing), based on a synthetic genetic circuit whose output is directly proportional to TF–DNA binding affinity and specificity. After in vitro transcription/translation (IVTT), an ALFA-tagged DNA-binding domain (DBD) binds candidate sites and recruits T7 RNA polymerase via an ALFA-tag/anti-ALFA nanobody interaction, boosting reporter expression in proportion to binding strength.
2. Constructed a reporter library containing all possible 10-bp DNA sequences (n = 1,048,576) as candidate TF binding sites, randomly associated with barcodes.
3. Comprehensively assayed the binding preferences of six TFs across all 10-bp sequences.
4. Validated the resulting binding model against in vivo TF occupancy data.

---

## Results
- PADIT-seq measured relative DNA affinity at much higher sensitivity than previous high-throughput methods, detecting hundreds of novel, lower-affinity binding sites.
- The expanded repertoire revealed that nucleotides flanking high-affinity sites create overlapping lower-affinity sites that together modulate TF genomic occupancy in vivo.
- The authors propose a model in which TF binding is determined not by individual sites but by the sum of multiple, overlapping binding sites.
- The overlapping-binding model explains how competition between paralogous TFs for shared high-affinity sites is set by flanking nucleotides that create differing numbers of overlapping lower-affinity sites.
- Critically, the model reframes noncoding-variant effects, showing how single-nucleotide changes simultaneously alter multiple overlapping sites to additively influence gene expression and human traits, including disease.

---

## Perspective
This work redefines TF specificity as the quantitative sum of overlapping lower-affinity sites rather than a single motif match. It provides a new quantitative framework for predicting how noncoding variants affect gene expression and phenotype, with direct relevance to interpreting regulatory variants identified by GWAS. The high sensitivity of PADIT-seq positions it to systematically map lower-affinity binding landscapes across diverse TF families.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
