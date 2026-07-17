---
tags:
  - 2026-05
  - date/2026-05-11
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# scLong: a billion-parameter foundation model for capturing long-range gene context in single-cell transcriptomics

## Citation (NLM)
Bai D, Mo S, Zhang R, Luo Y, Gao J, Yang JP, et al. scLong: a billion-parameter foundation model for capturing long-range gene context in single-cell transcriptomics. Nat Commun. 2026;17:2380. doi:10.1038/s41467-026-69102-y

**DOI:** [https://doi.org/10.1038/s41467-026-69102-y](https://doi.org/10.1038/s41467-026-69102-y)

---

## Background
Single-cell RNA sequencing (scRNA-seq) has revolutionized the study of cellular heterogeneity, and foundation models pretrained on large-scale data have shown great promise. However, to save compute, existing models perform self-attention on only a small subset of highly expressed genes (e.g., 2048 in Geneformer/scFoundation, 2000 in scGPT, 1536 in UCE), excluding lowly expressed genes (LEGs) that play essential roles in regulatory networks. They also lack integration of external gene-specific knowledge such as the Gene Ontology (GO), limiting their capture of gene function and regulatory context.

---

## Key Experiment Methods
1. **scLong**: a billion-parameter foundation model pretrained on 48 million cells.
2. Self-attention across the entire set of ~28,000 (final 27,874) human genes, capturing long-range dependencies among all genes including lowly and unexpressed (zero-expression) ones.
3. Integration of Gene Ontology knowledge via a graph convolutional network (GCN) to enrich contextual understanding of gene functions and relationships.
4. Data collected and filtered from public repositories (CELLxGENE, Cell Blast, Human Cell Atlas), yielding 848 datasets.
5. Downstream evaluation: predicting transcriptional responses to genetic and chemical perturbations, forecasting cancer drug responses, and inferring gene regulatory networks (GRNs).

---

## Results
- By performing self-attention over all genes, scLong captures long-range gene dependencies including lowly expressed genes typically excluded by other models.
- In extensive evaluations, scLong surpassed both state-of-the-art scRNA-seq foundation models and task-specific models across diverse tasks.
- It showed strong performance in perturbation response prediction, cancer drug response forecasting, and GRN inference.

---

## Perspective
By combining genome-wide self-attention with GO knowledge integration, scLong overcomes two key limitations of prior foundation models (exclusion of lowly expressed genes and lack of external knowledge), providing more complete representations of gene regulatory mechanisms that can advance personalized medicine, drug discovery, and understanding of cellular diversity.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
