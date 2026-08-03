---
tags:
  - 2026-07
  - date/2026-07-27
  - presenter/SY
extract: 2026-08-03
extract_file: extract/2026-07.txt
log:
  - "2026-08-03 · create · Claude Sonnet 5 (Claude Code)"
---

# Rare variants in CAPN2 increase risk for isolated hypoplastic left heart syndrome

## Citation (NLM)
Blue EE, White JJ, Dush MK, Gordon WW, Wyatt BH, White P, et al. Rare variants in CAPN2 increase risk for isolated hypoplastic left heart syndrome. Hum Genet Genomics Adv. 2023;4(4):100232. doi:10.1016/j.xhgg.2023.100232

**DOI:** [https://doi.org/10.1016/j.xhgg.2023.100232](https://doi.org/10.1016/j.xhgg.2023.100232)

---

## Background

Hypoplastic left heart syndrome (HLHS) is a severe congenital heart defect (CHD) characterized by hypoplasia of the left ventricle and aorta with stenosis or atresia of the aortic and mitral valves. It represents only 4–8% of CHDs but accounts for 25% of CHD-related deaths. Isolated HLHS (iHLHS, no other malformation) accounts for 70% of cases and is mostly simplex. Despite strong evidence of heritability (37-fold relative risk in first-degree relatives, heritability 0.71–0.90), known genes such as NOTCH1, GJA1, and MYH6 explain only a small fraction of iHLHS families, and the condition has largely resisted explanation by single-gene Mendelian models. The authors assembled a large multi-cohort exome-sequencing dataset and combined gene-based association testing with functional validation in a vertebrate model (Xenopus laevis) to identify the genetic basis of iHLHS.

---

## Key Experiment Methods

1. **Cohort assembly**: 331 iHLHS families (125 singletons, 39 duos, 159 trios, 8 additional) aggregated from four independent cohorts (NBDPS, Nationwide Children's Hospital, Hospital for Sick Children Heart Centre Biobank, Helsinki University Children's Hospital) and exome-sequenced (ES).
2. **Mendelian-model-based analysis**: Screened 58 known candidate genes for ClinVar likely-pathogenic/pathogenic (LP/P) variants and ACMG-criteria predicted-pathogenic (PP) variants, filtering under de novo, autosomal-dominant/recessive, and X-linked inheritance models against available familial genotypes.
3. **Gene-based association testing**: SKAT-O (via the GENESIS package) tested rare, protein-altering, low-frequency (maxAAF ≤0.01) variants across 5,308 genes (58,369 variant sites) in 199 cases vs. 1,100 controls, adjusting for sex and ancestry principal components.
4. **Xenopus laevis CRISPR-Cas9 functional validation**: capn2-targeting sgRNA plus Cas9 protein injected into a cardiac-fated blastomere to generate knockouts, rescued with co-injected wild-type (WT) capn2 mRNA, and independently confirmed with morpholino knockdown.
5. **Variant-specific functional testing**: Synthetic Xenopus capn2 mRNAs bearing the orthologous substitutions for human CAPN2 c.707C>T (p.S236F) and c.1112C>T (p.A371V) were tested for their ability to rescue the CRISPR-induced phenotype relative to WT mRNA, classifying each as a hypomorphic allele.

---

## Results

Mendelian-model analysis showed that >90% of iHLHS families were not explained by known large-effect single-gene variants. Gene-based association testing identified CAPN2 — encoding a calpain protein involved in cell adhesion — as the sole novel gene with genome-wide suggestive association with iHLHS (p = 1.8×10⁻⁵). In Xenopus, CRISPR-mediated capn2 knockout produced hypoplastic ventricles far more frequently than controls (57.3%, n=185 vs. 4.9%, n=125), and this was significantly rescued by co-injected WT capn2 mRNA (reduced to 27.1%, p<0.05); morpholino knockdown reproduced the same phenotype, confirming specificity. Variant-specific testing showed that c.707C>T mRNA rescued less effectively than WT (a mildly hypomorphic allele), while c.1112C>T mRNA failed to rescue at all (64%, n=59, p<0.01 vs. WT), indicating a more severely hypomorphic or null allele.

---

## Perspective

The study confirms that iHLHS is largely not a Mendelian, single-gene condition, while identifying CAPN2 rare variants as a novel risk pathway. The observation that Xenopus capn2 expression peaks around linear heart-tube formation, preceding looping and ventricular wall thickening, supports a role for CAPN2 in early ventricular morphogenesis. Xenopus, with its externally developing embryo, offers a valuable complement to mammalian models (whose in utero development limits direct observation) for functionally validating human candidate variants using conserved vertebrate cardiac morphogenesis pathways.

---

*Processed by **Claude Sonnet 5** (Claude Code) on 2026-08-03*
