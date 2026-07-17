---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Confined migration induces non-lethal DNA damage in developing neurons

## Citation (NLM)
Zhang Z, Canela A, Kurisu J, Zou P, Kawaue T, Nakazawa N, Takeda N, Saeki M, Utsunomiya M, Bilgic M, Ishidate F, Grenci G, Furuta T, Kishi Y, Sasanuma H, Kengaku M. Confined migration induces non-lethal DNA damage in developing neurons. Nature. 2026;654:1098-. doi:10.1038/s41586-026-10648-8

**DOI:** [https://doi.org/10.1038/s41586-026-10648-8](https://doi.org/10.1038/s41586-026-10648-8)

---

## Background
Migratory cells tend to have soft, deformable nuclei that let them penetrate narrow spaces. In cancer cells, extensive nuclear deformation during migration can cause nuclear-envelope (NE) rupture and DNA damage, contributing to malignant transformation. Yet the importance of DNA damage in normal, physiological migration is poorly understood.

During brain development, newborn neurons migrate from the germinal layers to their destinations, squeezing their largest cargo — the nucleus — through crowded, narrow spaces. Neurons express very low lamin A, conferring high nuclear deformability and migratory ability, but this may render them vulnerable to mechanical stress and resulting DNA damage. Here the authors ask whether confined migration affects genome integrity in postmitotic neurons during normal brain development.

---

## Key Experiment Methods
1. **Immunofluorescence across developmental stages**: γH2AX (DSB marker), Ki-67 (proliferation), and p27Kip1 (differentiated neurons) in mouse cerebellar cortex (P4–P30) to quantify DSB formation in cerebellar granule neurons (CGNs) during migration; also confirmed in neocortex and Purkinje cells.
2. **Live imaging in situ**: 53BP1-mNeonGreen electroporated into cerebellar slices and cortex to observe formation and resolution of DSB foci during migration in real time.
3. **Microchannel and Transwell migration assays**: 1–5 µm-wide microchannels and 3 µm (confined)/8 µm (permissive)/0.4 µm (non-migrated) Transwell pores to quantify DSBs from nuclear deformation; NE invagination tested with nocodazole, dominant-negative nesprin-1, and ATM inhibition.
4. **NE rupture detection**: mNG-NLS reporter and GFP-cGAS (NE rupture marker), plus lamin B1 and H4K20me3 staining, comparing HeLa cells and CGNs.
5. **TOP2 involvement**: TOP2–DNA cleavage complexes (TOP2cc) measured by CsCl-gradient ultracentrifugation; mechanism dissected with proteasome inhibitor (epoxomicin), TOP2 inhibitors (low-dose 1 nM etoposide, doxorubicin), and TOP1 inhibitor (topotecan).
6. **NHEJ repair pathway**: SCR7 (LIG4) and NU7441 (DNA-PK) inhibitors, RAD51 inhibitor B02, and conditional Lig4-knockout mice (Neurod1-cre and Gabra6-cre drivers).
7. **END-seq and multi-omic profiling**: END-seq to map DSBs at base-pair resolution, with ATAC-seq, ChIP-seq (H3K4me3, H3K9me3, lamin B1), and RNA-seq to classify DSBs by chromatin category; bulk RNA-seq of Lig4-deficient cerebellum plus behavioral tests (footprint, balance beam).

---

## Results
- Postmitotic CGNs (and neocortical and Purkinje neurons) acquire de novo DSBs (γH2AX foci) after the onset of radial migration. In the cerebellum, migration-associated DSBs persist P4–P15 and disappear by P30; narrower channels increase focus formation.
- **DSBs occur without NE rupture**: even severely deformed CGN nuclei showed no NE rupture (unlike HeLa cells). Ku70-centered nanodomains implicate NHEJ, while RAD51 (homologous recombination) foci were absent; TUNEL showed little cell death.
- **TOP2β involvement**: confined migration strongly accumulates TOP2cc (peaking at 8 h, declining by 12 h), a decline blocked by proteasome inhibition. Low-dose (1 nM) etoposide stabilizes mechanically induced TOP2cc and prolongs γH2AX for up to 36 h; the TOP1 inhibitor topotecan had no effect.
- **Repair by NHEJ**: LIG4/DNA-PK inhibition and conditional Lig4 deletion delayed γH2AX resolution after 3-µm migration. Lig4ND1-cre mice (deletion before migration onset) accumulated persistent DSBs in the IGL up to 12 months, whereas Lig4Gabra6-cre (post-migration deletion) accumulated far less — indicating confined migration is a major trigger of juvenile CGN DNA damage. Persistent damage caused no morphological abnormality or cell death.
- **Widespread in inactive chromatin**: END-seq showed DSBs occur without hotspots, are depleted from active promoters, and are most enriched in heterochromatin, especially LADs (fold change 2.42). They overlap more with repetitive DNA (particularly LINE retrotransposons), with no change at gene bodies or CTCF/RAD21 sites — topologically and functionally distinct from typical TOP2β hotspots.
- **Long-term consequences**: 2-month Lig4ND1-cre cerebellum showed 336 DEGs among 50,531 genes (synaptic/neuronal-development genes down, stress/immune genes up). Adult Lig4ND1-cre mice developed mild motor incoordination from 12 months (footprint abnormalities, increased balance-beam slips). The cerebellar IGL was the only brain region with high DSB accumulation.

---

## Perspective
This work shows that confined neuronal migration during normal brain development induces massive DSBs from mechanical stress, but — unlike in cancer cells — these arise without NE rupture, are TOP2β-mediated, and are repaired by NHEJ without cell death. The DSBs are broadly distributed across inactive heterochromatin/LADs and repetitive sequences rather than at specific loci, distinguishing them from classical TOP2β hotspots.

Significance: when these breaks go unrepaired (NHEJ deficiency), they lead to transcriptional changes in synaptic/neuronal-function genes and to mild late-life motor deficits, indicating that DNA damage generated during normal development poses a potential disease risk if left unrepaired. The overlap between the Lig4ND1-cre upregulated gene cluster and genes upregulated in γH2AX-bearing cortical neurons in the CKp25 neurodegeneration model raises a possible link to neurodegenerative conditions.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
