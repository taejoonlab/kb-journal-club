---
tags:
  - 2026-03
  - date/2026-03-11
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Genome modelling and design across all domains of life with Evo 2

## Citation (NLM)
Brixi G, Durrant MG, Ku J, et al. Genome modelling and design across all domains of life with Evo 2. Nature. 2026. doi:10.1038/s41586-026-10176-5

**DOI:** [https://doi.org/10.1038/s41586-026-10176-5](https://doi.org/10.1038/s41586-026-10176-5)

---

## Background
All of life encodes information with DNA. Although tools for genome sequencing, synthesis, and editing have transformed biology, we still lack sufficient understanding of the complexity encoded by genomes to predict the effects of many classes of genomic changes or to intelligently compose new biological systems. AI models that learn from genomic sequences across diverse organisms have increasingly advanced prediction and design. The authors previously showed that models trained on prokaryotic genomes can model DNA, RNA, and protein function, and here extend the paradigm to the scale and complexity of eukaryotic genomes.

---

## Key Experiment Methods
1. Developed Evo 2, a biological foundation model trained on 9 trillion DNA base pairs from a highly curated genomic atlas spanning all domains of life.
2. Implemented a 1 million token context window at single-nucleotide resolution.
3. Evaluated prediction of the functional impact of genetic variation without task-specific fine-tuning (noncoding pathogenic mutations, clinically significant BRCA1 variants).
4. Performed mechanistic interpretability analyses to probe learned representations of biological features.
5. Generated mitochondrial, prokaryotic, and eukaryotic sequences at genome scale, and generated chromatin accessibility patterns guided by predictive models and inference-time search.

---

## Results
- Evo 2 accurately predicted the functional impacts of genetic variation—from noncoding pathogenic mutations to clinically significant BRCA1 variants—without task-specific fine-tuning.
- Mechanistic interpretability revealed that Evo 2 learns representations associated with biological features, including exon–intron boundaries, transcription factor binding sites, protein structural elements, and prophage genomic regions.
- Its generative abilities produced mitochondrial, prokaryotic, and eukaryotic sequences at genome scale with greater naturalness and coherence than previous methods.
- When guided by predictive models and inference-time search, Evo 2 generated experimentally validated chromatin accessibility patterns.

---

## Perspective
Evo 2 is a large-scale, genome-based foundation model spanning all domains of life that unifies variant prediction and genome design within a single generalist representation. It is made fully open—model parameters, training and inference code, and the OpenGenome2 dataset—to accelerate exploration and design of biological complexity. Its genome-scale generative design points to broad applications in synthetic biology and variant interpretation.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
