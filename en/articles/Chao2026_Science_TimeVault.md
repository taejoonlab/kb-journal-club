---
tags:
  - 2026-04
  - date/2026-04-01
  - presenter/SSY
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# A genetically encoded device for transcriptome storage in mammalian cells

## Citation (NLM)
Chao YK, Wu M, Gong Q, Chen F. A genetically encoded device for transcriptome storage in mammalian cells. Science. 2026;391(6740):eadz9353. doi:10.1126/science.adz9353

**DOI:** [https://doi.org/10.1126/science.adz9353](https://doi.org/10.1126/science.adz9353)

---

## Background
Understanding dynamic cellular processes—such as fate decisions, stress adaptation, and drug resistance—requires linking past molecular states to future phenotypic outcomes, but methods like RNA sequencing provide only static snapshots. A system that lets cells "store" their own past gene activity and read it out days later would open new ways to link cause and effect in biology. Inspired by vault particles—large, hollow protein shells that naturally self-assemble in the cytoplasm—the authors engineered these particles to capture and preserve cellular mRNAs, allowing a past cell state to be recovered and analyzed in the future.

---

## Key Experiment Methods
1. **TimeVault design**: polyadenylated transcripts directed—via poly(A)-binding protein—into engineered major vault particles (major vault protein, MVP) to capture cytosolic mRNAs during defined time windows.
2. **Inducible control**: a Dox-inducible system to switch the recording window on and off.
3. **RNase resistance and stability**: RNase digestion assays, 4sU half-life measurement, and inheritance through cell divisions.
4. **RNA-seq recovery**: SMART-Seq2-based library construction, STAR alignment, DESeq2 differential expression, and GSEA.
5. **Applications**: recording transient responses to heat shock and low-oxygen–mimicking stress; recovering persister profiles from drug-naïve EGFR-mutant lung cancer cells treated with osimertinib; functional validation by siRNA knockdown/pharmacological inhibition.

---

## Results
- TimeVault is a genetically encoded "molecular time machine" enabling living mammalian cells to record and store their cytosolic transcriptomes for later retrieval and sequencing.
- Captured RNAs were stable for more than 7 days in live cells and transcriptome-wide profiles were retrieved with high fidelity (captured RNA half-life ~13.5 days versus ~1.1 days for free RNA).
- The system was minimally perturbative, with no measurable impact on cell viability or gene expression, and captured transcripts genome-wide in an unbiased manner.
- In heat-shock and hypoxia-mimicking stress experiments, only genes active during the recording window were recovered later.
- From osimertinib-surviving drug-naïve cells, TimeVault recovered high-quality transcriptomes, revealing primed transcriptional states (early stress response and metabolic remodeling) undetectable by conventional methods.
- Several genes—including FN1, PI3, and AKR1C1/2—were identified exclusively through TimeVault recordings; their knockdown/inhibition combined with osimertinib significantly depleted persister populations, confirming their functional importance.

---

## Perspective
TimeVault provides a general strategy for storing and recovering past transcriptomes in living mammalian cells, directly linking earlier gene-expression states to later outcomes. Owing to its unbiased nature, it should be broadly useful for uncovering hidden cell states that drive development, regeneration, stress adaptation, and therapy resistance.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
