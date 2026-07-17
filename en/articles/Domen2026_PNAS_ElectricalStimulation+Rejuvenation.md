---
tags:
  - 2026-06
  - date/2026-06-15
  - presenter/TY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  self_deposited:
    - "PRJNA1219309 (NCBI SRA/BioProject) — B. schlosseri whole-transcriptome sequencing data"
  reused:
    - "GSE104079, GSE27536, GSE120862, GSE83578, GSE111555, GSE99963, GSE144304, GSE28998 (GEO) — mammalian exercise/immunometabolic datasets used for comparison"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Electrical stimulation promotes longevity and regeneration in a colonial chordate

## Citation (NLM)
Domen J, Voskoboynik Y, Levy T, Domen EM, Ishizuka KJ, Palmeri KJ, Anselmi C, Rolander T, Neff NF, Detweiler AM, Weissman IL, Gandy KL, Sahoo D, Voskoboynik A. Electrical stimulation promotes longevity and regeneration in a colonial chordate. Proc Natl Acad Sci U S A. 2026;123(22):e2610968123. doi:10.1073/pnas.2610968123

**DOI:** [https://doi.org/10.1073/pnas.2610968123](https://doi.org/10.1073/pnas.2610968123)

---

## Background
Endogenous bioelectric currents regulate development and regeneration, but their influence on organismal longevity and stem-cell-mediated repair is poorly understood. The authors test whether a brief, clinically safe pulsatile electrical current (PEC) produces lasting rejuvenation in the colonial chordate Botryllus schlosseri.

B. schlosseri is our closest living marine invertebrate relative, sharing sequence similarity with ~70% of human protein-coding genes, and has both sexual and asexual reproduction plus natural chimera formation. Each colony consists of interconnected individuals (zooids) that regenerate weekly by asexual budding; during this process all differentiated tissues are replaced while only stem cells persist. Colony aging is therefore driven directly by stem cell aging, making the species an exceptional model for stem cell aging.

---

## Key Experiment Methods
1. **PEC stimulation protocol**: a clinical cardiac pulse generator (Medtronic 5375) delivering 20 mA, 150 ppm (faster than the normal 60–90 bpm heart rate), 5 min each, repeated 3× at 15–20 min intervals (some early experiments used 6× at 48 h intervals). Electrodes were placed ~1 cm apart on either side of the colony.
2. **Phenotypic/physiological assessment**: zooid/bud counts, gonad presence, pigmentation, blood vessel morphology, zooid/ampulla size (ImageJ), and heart rate measured regularly. Young colonies (<18 mo) were compared with 14- and 24-year-old aged colonies, and survival was tracked.
3. **Flow cytometry**: quantifying stem-cell and immune-cell populations (Rosental et al. gating) using propidium iodide (dead-cell exclusion), scatter, and a FITC alkaline phosphatase (AP) substrate.
4. **Whole-transcriptome sequencing**: 47 samples from young (373–465 d) and old (~7,668 d) colonies. Treated vs control were compared within identical genotypes at 2 h, 24 h, 13/49 d, 132 d (young) and 24 h, 41 d, 93 d (old). DEGs identified by DESeq2 (P≤0.05, |log2FC|>1).
5. **Immunometabolic comparison**: a 338-gene model (proimmune M1, 48 genes; cell-repair M2, 290 genes) mapped to Botryllus homologs and scored by weighted z-scores, compared with mammalian exercise data.

---

## Results
- PEC-treated colonies showed an increased heart rate 1–2 h after stimulation that persisted up to 18 d. Young colonies produced significantly more buds/zooids, and 7 of 9 treated colonies developed gonads late in the fall vs 1 of 9 controls (P=0.0115).
- **Improved survival**: at 12 months, 9 of 12 stimulated colonies survived vs only 2 of 12 controls (P=0.0123). Zooid/ampulla size and ratios were significantly larger, matching younger phenotypes.
- **Rejuvenation of aged colonies**: 14- and 24-year-old colonies showed reduced hyperpigmentation, improved circulation, and increased bud/zooid numbers and zooid size, with a more pronounced size increase in the 24-year colony.
- **Immune cell shifts**: flow cytometry revealed significant changes in cytotoxic (population 9 AP+, containing morula cells), phagocytic, and lymphocyte-like populations, though cell size itself did not change despite larger zooids.
- **Biphasic "reboot and rebound" transcriptional program**: young colonies undergo an acute 2-h "reboot" (237 down, 43 up; suppression of Sox2/Sox11, Crebbp, RNA Pol, Lig3/Prkdc, mitochondrial respiratory chain, contractile and ECM genes), then a 24-h "rebound" (252 up; electron transport chain/TCA, biosynthesis, contractile apparatus and ECM rebuilding), transitioning to a high-fidelity homeostatic state by 13–49 and 132 d with sustained upregulation of the linker histone H1f0.
- Old colonies mount an efficient constructive response at 24 h (58 up, 3 down; Grn, anti-apoptotic Birc6, structural genes Ttn/Sptan1, Ehmt2). Both ages sustain H1f0 upregulation, "locking" the rejuvenated genome.
- **Exercise-like immunometabolic shift**: PEC induced a proimmune signature at 2 h that transitioned to a cell-repair signature by ~300 h (~41 d), mirroring the M1→M2 shift seen after mammalian exercise (statistically significant in young colonies).

---

## Perspective
A brief pulsatile electrical current acts directly on stem-cell-driven pathways in a colonial chordate to enhance growth, reproduction, survival, and regeneration, and to durably rejuvenate even aged colonies. Transcriptomics suggest PEC functions as a non-mechanical surrogate for exercise: an acute stress phase (Nos1, Lphn2 upregulation) is followed by a mitochondrial biogenesis/metabolic surge and long-term mitochondrial health via mitohormesis. Sustained H1f0 upregulation may reinforce heterochromatin integrity to stabilize the rejuvenated phenotype and potentially bypass programmed senescence in this species.

Limitations and future work: bulk RNA-seq cannot resolve which cell types/tissues orchestrate the immunometabolic shift, so single-cell or spatial transcriptomics is needed. The lack of Botryllus-specific antibodies and the rarity of circulating stem cells limit flow cytometry resolution. The authors propose that related bioelectrical strategies may improve health and resilience in mammals.

---

## Data Availability
**Self-deposited (generated in this study):**
- PRJNA1219309 (NCBI SRA/BioProject) — B. schlosseri whole-transcriptome sequencing data

**Reused / cited (public datasets used for comparison):**
- GSE104079, GSE27536, GSE120862, GSE83578, GSE111555, GSE99963, GSE144304, GSE28998 (GEO) — mammalian exercise/immunometabolic datasets

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
