---
tags:
  - 2026-02
  - date/2026-02-24
  - presenter/CJW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-02.txt
raw_data:
  - "GEO: GSE195654 (self-deposited)"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Profiling RNA at chromatin targets in situ by antibody-targeted tagmentation

## Citation (NLM)
Khyzha N, Henikoff S, Ahmad K. Profiling RNA at chromatin targets in situ by antibody-targeted tagmentation. Nat Methods. 2022;19(11):1383-1392. doi:10.1038/s41592-022-01618-9

**DOI:** [https://doi.org/10.1038/s41592-022-01618-9](https://doi.org/10.1038/s41592-022-01618-9)

---

## Background
Techniques to map chromatin-bound proteins are well developed, but mapping chromatin-associated RNAs remains a challenge. Existing immunoprecipitation-based methods (RIP, CLIP, PIRCh-seq, ChRIP-seq, MeRIP-seq) require large sample inputs and optimization of cross-linking conditions. There is a need for sensitive in situ technologies that capture endogenous RNA interactions without relying on cross-linking or immunoprecipitation.

---

## Key Experiment Methods
1. **RT&Tag (Reverse Transcribe and Tagment)** — Adapts the CUT&Tag framework to RNA: an antibody targets RNAs associated with a chromatin epitope, followed by tethering of a protein A-Tn5 transposome.
2. **Localized reverse transcription and tagmentation** — Localized reverse transcription generates RNA/cDNA hybrids that Tn5 tagments for downstream sequencing.
3. **Application in Drosophila S2 nuclei** — Applied to the dosage compensation complex, polycomb domains, and m6A RNA modification.
4. **m6A targeting and Pol II pausing analysis** — Detection of m6A-modified mRNAs and analysis of RNA Pol II promoter pausing at genes producing methylated transcripts.

---

## Results
- RT&Tag captured the noncoding RNA roX2 with the dosage compensation complex and maturing transcripts associated with silencing histone modifications.
- It detected N6-methyladenosine (m6A)-modified mRNAs and found that genes producing methylated transcripts are characterized by extensive RNA Pol II promoter pausing.
- Relative to RIP-based methods, RT&Tag captured interactions within intact nuclei using fewer cells and fewer sequencing reads.

---

## Perspective
The high efficiency of in situ antibody tethering and tagmentation makes RT&Tag especially suitable for rapid, low-cost profiling of chromatin-associated RNAs. By capturing endogenous RNA interactions without cross-linking or immunoprecipitation, it enables diverse RNA-chromatin studies even from small sample inputs.

---

## Data Availability
**Self-deposited:** GEO GSE195654 (single-end/paired-end fastq files).

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
