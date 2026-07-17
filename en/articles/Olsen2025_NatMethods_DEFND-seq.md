---
tags:
  - 2026-02
  - date/2026-02-24
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-02.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Scalable co-sequencing of RNA and DNA from individual nuclei

## Citation (NLM)
Olsen TR, Talla P, Sagatelian RK, Furnari J, Bruce JN, Canoll P, et al. Scalable co-sequencing of RNA and DNA from individual nuclei. Nat Methods. 2025;22(3):477-487. doi:10.1038/s41592-024-02579-x

**DOI:** [https://doi.org/10.1038/s41592-024-02579-x](https://doi.org/10.1038/s41592-024-02579-x)

---

## Background
An ideal technology for investigating the genotype-phenotype relationship would analyze both RNA and DNA genome-wide at single-cell resolution. However, existing tools (DR-seq, G&T-seq, Simul-seq, SIDR) rely on manual manipulation of individual cells, limiting throughput and precluding comprehensive analysis of complex tumors and tissues. The authors introduce DEFND-seq, a highly scalable method for jointly profiling DNA and expression following nucleosome depletion.

---

## Key Experiment Methods
1. **DEFND-seq (DNA and Expression Following Nucleosome Depletion)** — Nuclei are nucleosome-depleted (lithium diiodosalicylate), tagmented, and separated into individual droplets for parallel mRNA and genomic DNA barcoding.
2. **10x Genomics platform** — After nucleosome depletion, subsequent steps use widely available 10x Genomics Multiome/Chromium microfluidics and commercial kits for broad accessibility.
3. **Performance benchmarking** — In BJ fibroblasts, DNA coverage uniformity was assessed via TSS enrichment, CV, unique fragments, and Lorenz curves (corrected for GC and Tn5 insertion bias).
4. **Mixed-species experiment** — 7,900 nuclei (two lanes) were profiled to assess crosstalk and single-nucleus purity.
5. **Clinical application** — Libraries were produced from cell lines and fresh and archived surgical specimens.

---

## Results
- The snDNA-seq component of DEFND-seq matched LAND-treated controls in TSS enrichment, CV, and unique fragments; its CV (100-kb bins, 0.6; 1-Mb bins, 0.38) is comparable to other single-cell DNA-seq methods despite using >200× fewer reads per cell.
- The DNA library's intronic/exonic/intergenic composition resembled bulk WGS.
- The mixed-species experiment gave a 5.2% collision rate (implied ~12.4% multiplet rate), and gene-expression and gDNA analyses were concordant (cells with high human-read fractions in expression also had high human fractions in gDNA).
- High-complexity mRNA and gDNA libraries from thousands of individual nuclei linked gene expression to both copy number and single-nucleotide variants.

---

## Perspective
DEFND-seq enables joint RNA/DNA profiling on the widely available 10x Genomics platform, making it broadly applicable to questions from somatic mosaicism to tumor evolution and drug resistance. Commercial-kit compatibility gives it high accessibility, though the multiplet rate depends on cell type, concentration, and loading density.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
