---
tags:
  - 2026-01
  - date/2026-01-06
  - presenter/SSY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-01.txt
raw_data:
  - "SRA BioProject PRJNA874842 (next-generation sequencing data)"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Modular, programmable RNA sensing using ADAR editing in living cells

## Citation (NLM)
Kaseniit KE, Katz N, Kolber NS, et al. Modular, programmable RNA sensing using ADAR editing in living cells. Nat Biotechnol. 2023;41(4):482-487. doi:10.1038/s41587-022-01493-x

**DOI:** [https://doi.org/10.1038/s41587-022-01493-x](https://doi.org/10.1038/s41587-022-01493-x)

---

## Background
With the increasing availability of single-cell transcriptomes, RNA signatures offer a promising basis for targeting living cells, yet targeting cells based on their RNA profile remains challenging. Existing RNA-sensing technologies are limited to microRNAs or require careful design around functional RNA structures such as ribozymes, guide RNAs, or IRES elements. The authors instead leverage the cell's natural double-stranded RNA (dsRNA) editing response by ADARs to build novel RNA sensors.

---

## Key Experiment Methods
1. RADAR (RNA sensing using ADAR) sensor design: an optional marker CDS + a sensor sequence reverse-complementary to the target RNA ("trigger") with a central UAG stop codon bearing a C:A mismatch + an output CDS, insulated by 2A self-cleaving sequences.
2. Mechanism: upon trigger binding, dsRNA forms and recruits ADAR to edit the A in UAG to inosine (I), enabling translation of the downstream output CDS.
3. Optimization in HEK293 cells of promoter (e.g., SFFV) and 2A sequences to minimize trigger-independent baseline output and improve dynamic range.
4. Compatibility analysis with human and mouse transcriptomes, implementation of AND logic, and discrimination of disease-relevant sequence variations (point mutations, fusions).

---

## Results
- RADAR sensors are modular and programmable, validated with synthetic trigger–sensor pairs.
- 57% of human and 73% of mouse genes have a 90-bp trigger candidate for at least one reported 3′ UTR variant.
- Strategies were identified to boost output levels and dynamic range, and RADAR enabled compact AND logic.
- Beyond transcript levels, RADAR distinguished disease-relevant sequence alterations such as point mutations and fusions, and functioned as a self-contained system with potential to work in diverse organisms.

---

## Perspective
RADAR is a modular, programmable RNA sensor that exploits the cell's intrinsic ADAR editing response, broadly applicable to studying and therapeutically targeting specific cell types/states (e.g., destroying cancer or autoimmune cells). Its self-contained design that may function in human patients and non-model organisms is a key strength. Remaining tasks include clarifying the source of baseline output (possibly cryptic splicing) and validation across diverse in vivo contexts.

---

## Data Availability
**Self-deposited:**
- SRA BioProject PRJNA874842 — next-generation sequencing data.
- Plasmids and plasmid maps deposited to Addgene.
- Pre-generated sensor designs on Figshare (mouse genes doi:10.6084/m9.figshare.20740009; human genes doi:10.6084/m9.figshare.20740006).

**Reused/reference:** Reference genomes GRCm39 and GRCh38 (hg38). Raw flow cytometry data available from the corresponding author upon request.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
