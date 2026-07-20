---
tags:
  - 2026-07
  - presenter/TK
extract: 2026-07-20
extract_file: extract/2026-07.txt
log:
  - "2026-07-20 · create · Claude Sonnet 5 (Claude Code)"
---

# Visualizing structure and transitions in high-dimensional biological data

## Citation (NLM)
Moon KR, van Dijk D, Wang Z, Gigante S, Burkhardt DB, Chen WS, Yim K, van den Elzen A, Hirn MJ, Coifman RR, Ivanova NB, Wolf G, Krishnaswamy S. Visualizing structure and transitions in high-dimensional biological data. Nat Biotechnol. 2019 Dec;37(12):1482-1492. doi:10.1038/s41587-019-0336-3

**DOI:** [https://doi.org/10.1038/s41587-019-0336-3](https://doi.org/10.1038/s41587-019-0336-3)

---

## Background
High-dimensional, high-throughput biological data (single-cell transcriptomics, genomic and epigenetic assays) are accumulating rapidly, and faithful low-dimensional visualization is critical for hypothesis generation. Popular dimensionality-reduction methods have complementary weaknesses: PCA preserves global structure but misses fine local structure and does not denoise; t-SNE captures local structure but distorts global relationships; diffusion maps denoise and learn structure but encode it in dimensions not amenable to 2D/3D visualization. Many methods also scale poorly to datasets with hundreds of thousands to millions of cells, or impose a fixed geometry (e.g., forcing data onto a tree or clusters) that can mislead when the assumption is wrong. The authors set out to build a visualization method that simultaneously preserves local and global structure, denoises noisy biological data, and scales to large datasets without strong structural assumptions.

---

## Key Experiment Methods
1. **PHATE algorithm** (Potential of Heat-diffusion for Affinity-based Transition Embedding), a three-step dimensionality-reduction method for visualization: (1) encode local similarities between data points using a tunable α-decay kernel on Euclidean distances; (2) learn global structure by diffusing local affinities through a Markov random-walk process to obtain multistep diffusion probabilities, then compute an information-theoretic **potential distance** (divergence between diffusion-probability distributions) between every pair of points; (3) embed the potential distances into 2-3 dimensions via metric MDS.
2. **DEMaP metric** (denoised embedding manifold preservation), a new benchmark that compares geodesic distances on noiseless simulated ground-truth data to Euclidean distances in the low-dimensional embedding recovered from noisy data, quantifying both structure preservation and denoising ability.
3. **Benchmarking against 12 other dimensionality-reduction methods** (PCA, t-SNE, UMAP, Isomap, diffusion maps, LLE, MDS, Monocle2, force-directed layout, etc.) on 100 Splatter-simulated scRNA-seq datasets (50 with branch structure, 50 with cluster structure) under varying noise, dropout, and subsampling conditions, plus qualitative comparisons on five real single-cell datasets with known trajectory/cluster structure.
4. **Scalable PHATE implementation** using landmark subsampling, sparse matrices, and randomized matrix decompositions, tested on datasets up to 1.3 million cells (2.5 h runtime) and a 1.8-million-node network (12 min).
5. **Branch/branch-point/end-point extraction** from PHATE embeddings using local intrinsic dimensionality (branch points), diffusion-component extrema (end points), and neighbor-distance correlation/anticorrelation (branch assignment).
6. **Application to a newly generated embryoid body (EB) scRNA-seq dataset**: ~31,000 (16,825 analyzed) human embryonic stem cells sampled over a 27-day differentiation time course, with surface-marker-based FACS validation of PHATE-nominated rare subpopulations, plus applications to mass cytometry (CyTOF), Hi-C chromatin conformation, and human gut microbiome data.

---

## Results
PHATE achieved the highest DEMaP score in 22 of 24 benchmark comparisons, outperforming UMAP (the next-best method, top in only 2 of 24) and all other tested methods, and preserved local cluster structure (adjusted Rand index) as well as or better than t-SNE, UMAP, and PCA. Qualitative comparisons on real single-cell datasets showed PHATE producing clean, denoised visualizations in which local branches/clusters remain connected within a coherent global structure, unlike t-SNE (which fragments global structure) or PCA (which obscures fine local structure). Applied to the human EB differentiation dataset, PHATE resolved all expected germ-layer lineages (ectoderm, mesoderm, endoderm) and their branch points directly from scRNA-seq data without prior structural assumptions, and identified three previously undescribed subpopulations, which the authors validated experimentally using surface markers (e.g., cardiac progenitors via CD82/F3, neural crest cells via ITGA4). PHATE also revealed meaningful structure in non-transcriptomic data types: chromosome-scale organization in Hi-C data, individual-level clustering by body site and enterotype in gut microbiome data, and developmental trajectories in iPSC CyTOF data. The scalable implementation processed a 1.3-million-cell dataset in 2.5 hours and a 1.8-million-node network in 12 minutes.

---

## Perspective
PHATE addresses a genuine gap in single-cell visualization by jointly optimizing for local structure preservation, global structure preservation, denoising, and scalability — properties that existing tools (PCA, t-SNE, diffusion maps) each satisfy only partially. The companion *Nature Biotechnology* News & Views commentary (Vallejos, 2019) highlights that PHATE's principal advance over UMAP and t-SNE is its explicit information-geometric denoising step, which is particularly valuable for the high technical noise typical of scRNA-seq data, while noting that head-to-head advantages over UMAP are sometimes narrow (PHATE led in 22/24 DEMaP comparisons but UMAP was competitive). As a general-purpose visualization/exploration tool rather than a formal trajectory-inference method, PHATE is well suited as a first-pass exploratory step in single-cell workflows — e.g., for surfacing candidate rare subpopulations or branch points for downstream validation — and its applicability beyond transcriptomics (Hi-C, CyTOF, microbiome) suggests broader utility across high-dimensional biological data types.

---

*Processed by **Claude Sonnet 5** (Claude Code) on 2026-07-20*
