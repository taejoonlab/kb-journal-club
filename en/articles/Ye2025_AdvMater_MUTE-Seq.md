---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/CJW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  self_deposited:
    - "PRJNA1023721 (NCBI SRA) — sequencing data generated in this study"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# MUTE-Seq: An Ultrasensitive Method for Detecting Low-Frequency Mutations in cfDNA With Engineered Advanced-Fidelity FnCas9

## Citation (NLM)
Ye S, Kim JS, Kim M, Kim KY, Won YH, Park T, An S, Jeong H, Chung HJ, Lee IS, Kang MH, Kang CY, Kim MY, Chung JH, Gim JA, Hwang W, Kim Y, Kim SC, Lee S, Hur JK, Hur JW. MUTE-Seq: an ultrasensitive method for detecting low-frequency mutations in cfDNA with engineered advanced-fidelity FnCas9. Adv Mater. 2025;37(47):e05208. doi:10.1002/adma.202505208

**DOI:** [https://doi.org/10.1002/adma.202505208](https://doi.org/10.1002/adma.202505208)

---

## Background
Cell-free DNA (cfDNA) consists of highly fragmented DNA released from cells into the circulation; the tumor-derived fraction is circulating tumor DNA (ctDNA). In early-stage cancer, ctDNA can be as low as 0.01% of total cfDNA, making detection extremely challenging. Conventional NGS often fails to reliably detect ctDNA below 0.1%.

CRISPR-based ctDNA enrichment methods (CARM, DASH, CUT-PCR, etc.) deplete wild-type (major) alleles to enrich minor mutant alleles, but existing CRISPR systems cannot effectively discriminate single-base mismatches within the sgRNA target, limiting which sequences can be targeted. The authors set out to develop a high-fidelity Cas9 capable of discriminating single-base mismatches at all positions of the sgRNA target.

---

## Key Experiment Methods
1. **Comparing Cas9 variant precision**: in vitro cleavage of a KRAS target with single-base mismatch sgRNAs at all 20 positions, comparing SpCas9-WT, SpCas9-HF1/HF4, eSpCas9(1.0/1.1), and FnCas9-WT.
2. **FnCas9 protein engineering**: structural analysis of FnCas9 (PDB 5B2O) to identify residues contacting the target/non-target strand phosphate backbone; 49 single alanine-substitution variants were made and evaluated. Of the top 11 by specificity score, K1189A and R1241A were most precise.
3. **FnCas9-AF2 optimization**: combinatorial alanine substitutions yielded FnCas9-AF1 (K1189A/R1241A) and FnCas9-AF2 (R785A/K1189A/R1241A), validated with 60 single-mismatch sgRNAs across KRAS and NRAS targets.
4. **Clinically relevant variant targeting**: selective cleavage of wild-type vs mutant DNA for SNVs/indels (EGFR L858R/T790M/C797S, KRAS G12D, MET exon 14 skipping, EGFR exon 19 deletion).
5. **Genome-wide off-target analysis**: Digenome-seq and multiplex Digenome-seq comparing SpCas9 and FnCas9 variants.
6. **MUTE-Seq development and clinical application**: in vitro depletion of wild-type alleles with FnCas9-AF2 followed by Sanger/NGS. Applied to AML patient bone marrow (MRD monitoring, NRAS), and multiplexed on cfDNA from NSCLC and pancreatic cancer patients; limits of detection (LOD) measured with cfDNA reference material.

---

## Results
- FnCas9-WT discriminated single-base mismatches better than SpCas9 and its high-fidelity variants. The engineered FnCas9-AF2 (R785A/K1189A/R1241A) showed markedly reduced cleavage at all mismatch positions and types for both KRAS and NRAS, while preserving on-target activity.
- Against clinically relevant targets, FnCas9-AF2 cleaved wild-type DNA at 96.84% on average but mutant DNA at only 0.21%, demonstrating single-base precision.
- **Off-target**: by Digenome-seq, SpCas9-WT had 654 sites, FnCas9-WT 77, eSpCas9(1.1) 37, SpCas9-HF4 13, FnCas9-AF1 1, and FnCas9-AF2 zero detectable sites. In 5-locus multiplex analysis, SpCas9-HF4 had 383 vs only 6 for FnCas9-AF2.
- **MUTE-Seq (AML)**: in bone marrow from 8 AML patients, wild-type depletion significantly raised NRAS mutant VAFs (Sanger/NGS agreement R²=0.958). In 0.25–2.5% blended samples, VAFs were strongly amplified (e.g., 0.25%→11.1%), extending Sanger's detection limit (R²=0.977).
- **Multiplexed MUTE-Seq**: EGFR exon 19 deletion VAF rose ~23.5-fold and BRAF V600E ~19.2-fold on average. On cfDNA reference material, 1% and 0.1% samples were amplified 34.2- and 66.2-fold. LOD95 was 0.15% for 5 ng and 0.034% for 50 ng input (~0.005% VAF, tens-of-ppm level), close to Poisson theoretical values.
- **Clinical application (NSCLC/pancreatic)**: in cfDNA from 10 NSCLC patients, EGFR mutation sensitivity was 90.9% (control 54.5%), specificity 94.7%, AUC 0.96 (control 0.72), with 100% tissue–plasma concordance at stage I. In 20 pancreatic cancer patients (17 early-stage), 24 of 29 tissue-detected mutations were found in cfDNA (sensitivity 82.8%, specificity 100%).

---

## Perspective
The authors developed the ultra-precise FnCas9-AF2, which discriminates single-base variants at all 20 sgRNA target positions, and used it to build MUTE-Seq, a noise-cancelling enrichment method that depletes wild-type alleles before sequencing. MUTE-Seq achieves a per-locus limit of detection of tens of ppm (~0.005% VAF) without ultra-deep sequencing or UMIs, sharply cutting cost. It works in a multiplexed manner, enabling simultaneous detection of multiple cancer-associated mutations from a single liquid biopsy, with sensitive detection even in early-stage NSCLC and pancreatic cancer.

Clinical significance: MUTE-Seq could support molecular diagnosis, prognosis, and treatment planning, tumor-informed MRD monitoring, continuous tracking of drug-targetable mutations, and multi-cancer early-detection panels, and it can be integrated as a front-end step with existing UMI/digital-PCR pipelines. Given the ~15% false-negative rate of tissue genotyping, negative results should still account for biopsy miss and sub-threshold plasma variants.

---

## Data Availability
**Self-deposited (generated in this study):**
- PRJNA1023721 (NCBI SRA) — sequencing data generated in this study

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
