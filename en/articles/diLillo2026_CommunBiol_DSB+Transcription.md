---
tags:
  - 2026-06
  - date/2026-06-15
  - presenter/CJW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  self_deposited:
    - "E-MTAB-16605 (ENA) — raw Nanopore data on HeLa GΔP cell system"
    - "E-MTAB-16775 (ENA) — raw Nanopore data on MEF R26 EYFP cell system"
    - "E-MTAB-16485 (ENA) — raw DNA-sequencing data"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Site-specific DNA double-strand break induces local transcription in cis and protein expression

## Citation (NLM)
di Lillo A, Tavella S, Iannelli F, Crisafulli G, Gioia U, Trastus LA, Cabrini M, d'Adda di Fagagna F. Site-specific DNA double-strand break induces local transcription in cis and protein expression. Commun Biol. 2026. doi:10.1038/s42003-026-10230-y

**DOI:** [https://doi.org/10.1038/s42003-026-10230-y](https://doi.org/10.1038/s42003-026-10230-y)

---

## Background
The DNA damage response (DDR) is a complex network of pathways cells activate to safeguard genome integrity after damage, including DNA double-strand breaks (DSBs). The authors and others previously showed that RNA polymerase II together with the preinitiation complex (PIC) is recruited to exposed DNA ends, assembling a competent transcriptional apparatus and synthesizing damage-induced long non-coding RNAs (dilncRNAs) required for full DDR activation. Thus DSBs can act as functional promoters regardless of genomic location.

Whether a DSB generated upstream of a promoter-less open reading frame (ORF) followed by a polyadenylation signal can induce transcription of a coding RNA that is then translated into a protein had remained unknown. Here the authors use CRISPR/Cas9 to induce a sequence-specific DSB upstream of a silent reporter gene to test this hypothesis.

---

## Key Experiment Methods
1. **HeLa GFPΔPromoter (GΔP) cell system**: enhancer/promoter regions were removed from a pLenti-CMV-MCS-GFP-SV-puro plasmid by inverse PCR while inserting an AGG PAM for Cas9, yielding a promoter-less EGFP ORF + poly(A) construct stably integrated in HeLa cells (pool and clone 1).
2. **MEFs Rosa26 EYFP system**: a single-copy Lox-Stop-Lox EYFP reporter (silenced by a triple polyA signal) integrated by homologous recombination at the Rosa26 locus — a cleaner model without confounding LTR-driven background transcription.
3. **CRISPR/Cas9 delivery**: lentiviral (lentiCRISPRv2, Cas9 + sgRNA on the same backbone) and pre-assembled ribonucleoprotein (RNP) transfection. Negative controls: scramble sgRNA (scr-C9), CCR5-targeting sgRNA (CCR5-C9), catalytically dead Cas9 (sg-dC9), and mock.
4. **Expression readouts**: flow cytometry for single-cell EGFP/EYFP fluorescence; RT-qPCR with random and oligo dT primers (to test polyadenylation); immunofluorescence and western blot.
5. **Oxford Nanopore direct cDNA sequencing (ONT)**: cytoplasmic RNA sequenced on MinION/GridION; reads spanning the DSB site (pre-existing LTR-driven) were computationally removed, and de novo transcription quantified as the log2 read ratio of sg-C9 vs scr-C9.
6. **Genomic stability checks**: PCR and high-depth DNA sequencing of the R26 EYFP locus to test for indels/large rearrangements and to assess minor-allele frequencies.

---

## Results
- In HeLa GΔP clone 1, up to ~3.5% EGFP-positive cells appeared from day 4 after sg-C9 infection, while all negative controls stayed at background despite comparable Cas9 levels; induction persisted at days 8 and 12 only in sg-C9.
- LTR-driven background transcription masked the RT-qPCR signal, but ONT direct cDNA sequencing revealed an increase of reads starting near the DSB in sg-C9. Both pool and clone behaved similarly, indicating independence from integration site.
- In the MEFs R26 EYFP system (single copy, no LTR, ~20-fold lower background), EYFP fluorescence was induced only in sg-C9 from day 4, peaking at ~2.5% positive at day 8. RT-qPCR confirmed EYFP RNA induction and oligo-dT-based polyadenylation; ONT detected transcripts starting from the polyA region (no reads in scr-C9).
- Transient RNP-based DSB induction also triggered EYFP expression from 2 days post-transfection, stably maintained up to 12 days; sorting EYFP+ cells confirmed the EYFP protein band by WB.
- PCR and high-depth sequencing of the R26 EYFP locus showed no significant structural alterations or large-scale rearrangements, and minor-allele frequencies were too low (<6%) to explain EYFP expression — i.e., a DSB alone is sufficient to reactivate gene expression without genomic rearrangement.

---

## Perspective
Across three independent models, a Cas9-induced DSB upstream of a silent reporter acts as a functional promoter driving transcription of a coding RNA that is translated into protein, revealing an additional mechanism by which DNA damage regulates gene expression. The authors propose therapeutic implications: reactivating endogenously silenced tumor suppressor genes with sequence-specific DSBs, or inducing compensatory gene expression in genetic disease. They also discuss the possibility that radiotherapy-induced DSBs could generate neoantigens and stimulate anti-tumor immunity.

Limitations and future work: only a fraction of DSB-bearing cells become fluorescent because transcriptional activity is weak and not all transcripts extend to poly(A), are exported, and translated. How transcription is maintained after the initial break is repaired (chromatin decondensation via KAP1/PARP, possible epigenetic memory of an active state) remains to be elucidated.

---

## Data Availability
**Self-deposited (generated in this study):**
- E-MTAB-16605 (ENA) — raw Nanopore data on HeLa GΔP cell system
- E-MTAB-16775 (ENA) — raw Nanopore data on MEF R26 EYFP cell system
- E-MTAB-16485 (ENA) — raw DNA-sequencing data

Uncropped/unedited blot and gel images are provided with the article.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
