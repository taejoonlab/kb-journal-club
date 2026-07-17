---
tags:
  - 2026-03
  - date/2026-03-03
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Proteome-wide model for human disease genetics

## Citation (NLM)
Orenbuch R, Shearer CA, Kollasch AW, et al. Proteome-wide model for human disease genetics. Nat Genet. 2025;57(12):3165-3174. doi:10.1038/s41588-025-02400-1

**DOI:** [https://doi.org/10.1038/s41588-025-02400-1](https://doi.org/10.1038/s41588-025-02400-1)

---

## Background
Missense variants remain a challenge in genetic interpretation because of their subtle, context-dependent effects. Current prediction models perform well in known disease genes, but their scores are not calibrated across the proteome, limiting generalizability. For severe genetic disorders, the task is to find the causal variant among millions in a patient, yet diagnostic yield is low—in some cases only 25% of probands receive a diagnosis. The authors sought an alternative that identifies candidate causal variants directly from a patient's sequencing data without relying on observation frequency in large cohorts.

---

## Key Experiment Methods
1. Developed popEVE, a deep generative model combining evolutionary sequence data and human population data to estimate variant deleteriousness proteome-wide.
2. Calibrated scores across the proteome to enable comparison across genes.
3. Applied the model to a severe developmental disorder cohort to identify candidate genes and variants.
4. Evaluated the ability to prioritize causal variants using only child exomes, without parental sequencing.

---

## Results
- popEVE achieved state-of-the-art performance without overestimating the burden of deleterious variants.
- It identified variants in 442 genes in a severe developmental disorder cohort, including 123 novel candidates.
- These genes were functionally similar to known disease genes, and their variants often localized to critical protein regions.
- popEVE could prioritize likely causal variants using only child exomes, enabling diagnosis even without parental sequencing (singleton cases).

---

## Perspective
popEVE provides a generalizable framework for rare disease variant interpretation, especially for singleton cases lacking parental data. It demonstrates the clinical utility of calibrated, evolution-informed scoring models and enables interpretation of never-before-seen variation without cohort frequency information, broadening the reach of clinical genomics.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
