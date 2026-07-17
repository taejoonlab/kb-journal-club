---
tags:
  - 2026-04
  - date/2026-04-15
  - presenter/DW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-04.txt
raw_data:
  self_deposited:
    - "GEO: GSE278775, GSE278776, GSE278777"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Single-cell nascent transcription reveals sparse genome usage and plasticity

## Citation (NLM)
Ma S, Hong Y, Chen J, Xu J, Shen X. Single-cell nascent transcription reveals sparse genome usage and plasticity. Cell. 2025;188(24):6873-6891. doi:10.1016/j.cell.2025.09.003

**DOI:** [https://doi.org/10.1016/j.cell.2025.09.003](https://doi.org/10.1016/j.cell.2025.09.003)

---

## Background
In higher eukaryotes, a single genome gives rise to hundreds of distinct cell types, a diversity driven by transcription that converts coding and regulatory elements into RNA. Protein-coding mRNAs account for only ~2% of the mammalian genome, while the noncoding majority produces a vast array of noncoding RNAs (ncRNAs) that are often lowly expressed, unstable, and nucleus-retained. Transcription in individual cells is inherently stochastic and influences cell-fate decisions, yet this variability remains poorly characterized due to technical limitations: bulk RNA-seq averages signals across populations, conventional scRNA-seq relies on polyadenylated RNA capture (detecting mainly stable mRNAs), and existing nascent RNA-seq typically requires extended labeling (~2 h), biasing detection toward stable RNAs.

---

## Key Experiment Methods
1. **Development of scFLUENT-seq**: single-cell full-length EU-labeled nascent RNA sequencing, using brief 10-min metabolic labeling (5-EU) to capture genome-wide nascent transcription at single-cell resolution.
2. **Application across cell types**: from splenic lymphocytes to pluripotent stem cells.
3. **Transcription kinetics analysis**: comparing kinetics and regulation of mRNA versus proximal and distal ncRNA.
4. **Chromatin-compartment analysis**: assessing stochasticity of intergenic/heterochromatin transcription.
5. **RNA synthesis–decay coupling**: evaluating coordination of mRNA transcription and decay at single-cell level.

---

## Results
- Individual cells transcribed only ~0.02%–3.1% of the genome (versus >80% in bulk), revealing limited genome engagement and profound cell-type and cell-to-cell heterogeneity.
- Intergenic transcription, especially from heterochromatin, was pervasive and stochastic.
- Promoter-associated antisense and genic transcription rarely co-occurred in the same cell.
- Proximal intergenic transcription involved both gene readthrough and independent initiation, while distal intergenic transcription was largely independent of neighboring genes and correlated with increased transcriptional diversity—a hallmark of cellular plasticity.
- Although global RNA synthesis and turnover were coupled in bulk, individual mRNA transcription and decay were poorly coordinated in single cells, suggesting noise-buffering mechanisms.
- mRNA/ncRNA transcriptional diversity preceded fate commitment, signaling cellular plasticity.

---

## Perspective
scFLUENT-seq sensitively captures genome-wide nascent transcription with only 10 min of metabolic labeling, revealing single-cell dynamics of lowly expressed, short-lived, and noncoding transcripts missed by prior methods. The study establishes the concept of "sparse genome usage"—that individual cells use only a small fraction of the genome—and shows that coding and noncoding transcriptional diversity underlies single-cell heterogeneity and state transitions.

---

## Data Availability
**Self-deposited:**
- Sequencing data: GEO accessions **GSE278775**, **GSE278776**, **GSE278777**.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
