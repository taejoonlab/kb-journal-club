---
tags:
  - 2026-05
  - date/2026-05-11
  - presenter/TY
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# TranscriptFormer: A generative cell atlas across 1.5 billion years of evolution

## Citation (NLM)
Pearce JD, Simmonds SE, Mahmoudabadi G, Krishnan L, Palla G, Istrate AM, et al. TranscriptFormer: a generative cell atlas across 1.5 billion years of evolution. Science. 2026. doi:10.1126/science.aec8514

**DOI:** [https://doi.org/10.1126/science.aec8514](https://doi.org/10.1126/science.aec8514)

---

## Background
Diversity in cellular gene expression drives biological complexity from single-celled organisms to complex tissues and evolutionary innovations across species. Despite an explosion of single-cell transcriptomic data (hundreds of millions of cells), comparing and interpreting data across species boundaries remains challenging: current large-corpus approaches rely on orthologous gene sets, and distantly related species share few orthologs, limiting comparative analysis. Most single-cell foundation models are not generative or built for zero-shot prediction (requiring per-task fine-tuning) and are typically restricted to human data.

---

## Key Experiment Methods
1. **TranscriptFormer**: a family of generative large-scale single-cell foundation models trained on up to 112 million cells spanning 1.53 billion years of evolution across 12 species.
2. A transformer architecture coupling gene and transcript heads, expression-aware multi-head self-attention, causal masking, and a count likelihood for transcript-level variability.
3. Integration of ESM-2 protein-sequence embeddings to map genes into a shared, species-agnostic embedding space.
4. Three versions trained on data subsets: TF-Metazoa (all 12 species), TF-Exemplar (human + 4 model organisms), and TF-Sapiens (human-only).
5. Evaluation on out-of-distribution and zero-shot cell state/type prediction across vertebrates, invertebrates, fungi, and protists.

---

## Results
- TranscriptFormer achieved state-of-the-art cell type classification even for species separated by over 685 million years of evolution, and performed zero-shot disease-state identification in human cells.
- Developmental trajectories, phylogenetic relationships, and cellular hierarchies emerged naturally in its representations without explicit training on those annotations.
- It learned cell and gene representations that generalize across species boundaries while preserving species-specific biology.

---

## Perspective
This work establishes a powerful framework for quantitative single-cell analysis and comparative cellular biology, demonstrating that universal principles of cellular organization can be learned and predicted across the tree of life. The authors frame the models as "virtual instruments" for biological inquiry.

---

## Data Availability
No self-deposited new-data accessions are reported; training and evaluation used reused (public) datasets.

**Reused/cited datasets (selection):**
- CZ CELLxGENE (dataset IDs in data S1), GEO **GSE247719** (human/mouse pretraining)
- *C. elegans* (GSE126954, GSE229022, GSE98561), *Danio rerio* (GSE202639, Zebrahub; evaluation GSE234216, GSE130487), *Gallus gallus* (GSE181577), *Lytechinus variegatus* (GSE184538), *Saccharomyces cerevisiae* (GSE125162), *Spongilla lacustris* (GSE134912), *Xenopus laevis* (GSE195790), *Xenopus tropicalis* (GSE113074)
- *Petromyzon marinus* (E-MTAB-11087), *Stylophora pistillata* (GSE166901), spermatogenesis datasets (E-MTAB-11063–11073), innate immune response (E-MTAB-6773)
- Code/models: GitHub (czi-ai/transcriptformer), CZI virtual cells platform, Zenodo archive

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
