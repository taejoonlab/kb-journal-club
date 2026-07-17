---
tags:
  - 2026-01
  - date/2026-01-21
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Spatially resolved mapping of cells associated with human complex traits

## Citation (NLM)
Song L, Chen W, Hou J, Guo M, Yang J. Spatially resolved mapping of cells associated with human complex traits. Nature. 2025;641(8062):932-941. doi:10.1038/s41586-025-08757-x

**DOI:** [https://doi.org/10.1038/s41586-025-08757-x](https://doi.org/10.1038/s41586-025-08757-x)

---

## Background
Depicting the spatial distribution of disease-relevant cells is crucial for understanding disease pathology. Spatial transcriptomics (ST) profiles gene expression in cells at their native spatial positions, but a substantial gap remained in identifying which cells are most relevant to complex traits or diseases and mapping their spatial distribution. Existing genetics-informed methods integrate GWAS with scRNA-seq to pinpoint trait-associated cells, but scRNA-seq lacks spatial positional information; applied directly to ST data, they have limited power owing to the absence of spatial-coordinate modeling and high technical noise.

---

## Key Experiment Methods
1. **gsMap development**: genetically informed spatial mapping of cells for complex traits, integrating high-resolution ST data with GWAS summary statistics. It assesses whether SNPs in or near genes highly expressed in a spot are enriched for genetic associations with a trait.
2. **Spatial information integration**: a graph-attention approach aggregates information from homogeneous neighboring spots to compute each focal spot's gene specificity score (GSS), providing robustness to technical noise.
3. **P-value aggregation**: the Cauchy combination test aggregates P values across spots within a cell type, tissue, or spatial region.
4. **Benchmarking**: assessed specificity via simulated GWAS and sensitivity by recapitulating known trait-associated cells/regions using embryonic ST datasets spanning 25 organs.
5. **Brain application**: applied 30 brain-related traits with large GWAS (average n≈315,000) to mouse brain ST (focused on conserved regions) and human/macaque cortical ST.

---

## Results
- gsMap was accurate and robust, validated by simulation and by recapitulating known associations across organs.
- In mouse brain, the cortex showed the highest relevance for most traits (IQ, schizophrenia [SCZ], depression), and glutamatergic neurons (Glu-neurons) contributed most strongly to brain region–trait associations (median r=0.73). Parkinson's disease was strongly associated with the dopaminergic-neuron-rich substantia nigra/ventral tegmental area (SN/VTA).
- In human brain ST, the spatial distribution of SCZ-associated glutamatergic neurons more closely resembled that of cognitive traits than mood traits such as depression.
- SCZ-associated glutamatergic neurons were distributed near the dorsal hippocampus with upregulated calcium signaling/regulation genes, whereas depression-associated neurons were near the deep medial prefrontal cortex with upregulated neuroplasticity and psychiatric drug-target genes.

---

## Perspective
gsMap provides a method to integrate GWAS into ST for spatially resolved, single-cell-resolution mapping of trait- and disease-associated cells, yielding new biological insights such as the spatial distribution of trait-relevant cells and their signature genes. It can be integrated into ST analysis toolkits for exploring trait–cell associations across tissues and platforms.

---

## Data Availability
Code is freely available at [https://github.com/JianYang-Lab/gsMap](https://github.com/JianYang-Lab/gsMap), and the brain trait–cell spatial association maps are available at [https://yanglab.westlake.edu.cn/gsmap](https://yanglab.westlake.edu.cn/gsmap). Statements of data and code availability are provided with the article DOI (10.1038/s41586-025-08757-x). (This study reused publicly available ST and GWAS datasets.)

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
