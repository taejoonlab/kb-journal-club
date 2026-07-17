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
    - "GEO: GSE31982"
---

# Systematic dissection and optimization of inducible enhancers in human cells using a massively parallel reporter assay

## Citation (NLM)
Melnikov A, Murugan A, Zhang X, Tesileanu T, Wang L, Rogov P, et al. Systematic dissection and optimization of inducible enhancers in human cells using a massively parallel reporter assay. Nat Biotechnol. 2012;30(3):271-277. doi:10.1038/nbt.2137

**DOI:** [https://doi.org/10.1038/nbt.2137](https://doi.org/10.1038/nbt.2137)

---

## Background
Understanding how transcriptional regulatory elements are encoded in DNA would greatly benefit genetic analysis and engineering. Evolutionary analysis and chromatin-state mapping have revealed myriad regulatory elements across the human genome, but we are largely unable to explain why an element is active in a specific cell type or to predict the effect of a given mutation. Furthermore, although synthetic regulatory elements are powerful tools for genetics, high-throughput screening, and gene therapy, our ability to engineer them is limited, particularly in mammalian systems where directed evolution is impractical and traditional functional assays suffer from low throughput.

---

## Key Experiment Methods
1. **MPRA (massively parallel reporter assay)**: tens of thousands of microarray-synthesized oligonucleotides encode a library of regulatory-element variants, each coupled to a short sequence tag.
2. **Reporter library**: oligonucleotides are cloned into plasmids so that each contains one regulatory element, an optional invariant promoter, an arbitrary ORF, and an identifying tag.
3. **Transfection and readout**: plasmids are transfected into cells, where active elements drive transcription of tag-bearing mRNAs; tags in reporter mRNAs and plasmid pools are sequenced and counted, and their ratios estimate relative activity.
4. **Targets**: >27,000 variants of two inducible enhancers—a synthetic cAMP-regulated enhancer (CRE, a "billboard" architecture) and the virus-inducible human interferon-β (IFNB) enhancer (an "enhanceosome" architecture)—were compared in human cells.
5. **QSAMs**: MPRA data were used to train quantitative sequence-activity models (QSAMs) of the induced and uninduced states.

---

## Results
- MPRA data defined accurate maps of functional transcription-factor binding sites in both enhancers at single-nucleotide resolution.
- Combining QSAMs from two cellular states enabled the design of enhancer variants that optimize potentially conflicting objectives, such as maximizing induced activity while minimizing basal activity.
- The approach demonstrates both systematic dissection and purpose-driven optimization (synthetic element design) of regulatory elements.

---

## Perspective
MPRA is a high-throughput approach that enables systematic dissection and optimization of transcriptional regulatory elements, advancing the ability to read and write the regulatory code. Increasing flexibility and decreasing cost of DNA synthesis are expected to further enable this strategy.

---

## Data Availability
- **Self-deposited**: all analyzed sequence data were deposited in NCBI GEO under accession **GSE31982**.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
