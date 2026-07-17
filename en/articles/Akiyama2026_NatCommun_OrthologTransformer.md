---
tags:
  - 2026-04
  - date/2026-04-01
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Cross-species gene redesign leveraging ortholog information and generative modeling

## Citation (NLM)
Akiyama M, Tashiro M, Huang Y, Uehara M, Kanzaki T, Itaya M, Kataoka M, Miyamoto K, Sakakibara Y. Cross-species gene redesign leveraging ortholog information and generative modeling. Nat Commun. 2026;17:2120. doi:10.1038/s41467-026-69966-0

**DOI:** [https://doi.org/10.1038/s41467-026-69966-0](https://doi.org/10.1038/s41467-026-69966-0)

---

## Background
Heterologous gene expression is a cornerstone of modern biotechnology, but organisms differ in codon usage bias. Conventional codon optimization is limited to swapping synonymous codons—freezing the protein sequence and often neglecting other critical features such as mRNA secondary structure, codon context, regulatory motifs, and translation kinetics. By contrast, naturally evolved orthologous genes include non-synonymous mutations, insertions, and deletions that confer functional adaptation to different host contexts. For example, only ~57% of codons encode the same amino acid between Bacillus thuringiensis genes and their B. subtilis orthologs. Nature's solution to cross-species gene transfer therefore is not limited to synonymous codon swaps but also adjusts the protein sequence itself when necessary.

---

## Key Experiment Methods
1. **OrthologTransformer**: a Transformer-based (encoder–decoder) deep-learning model that converts orthologous genes between species, trained on large-scale orthologous gene datasets.
2. **Training data**: orthologous gene pairs from the OMA database (2138 species).
3. **Large-scale benchmark**: 45 bacterial species present in both OMA and CodonTransformer's set (164 species), evaluating 450 source-to-target combinations (10 source species per target), using codon-level sequence identity to the target ortholog as the metric.
4. **Baselines**: frequency-based conventional codon optimization and the deep-learning method CodonTransformer.
5. **Proof of concept**: an OrthologTransformer-redesigned PETase expressed in Bacillus subtilis, assessing enzyme activity and expression.

---

## Results
- OrthologTransformer recapitulated evolutionary differences—from synonymous codon swaps to amino-acid-changing mutations and indels—while preserving protein function, predicting target-species-optimized coding sequences.
- In the large-scale benchmark it outperformed conventional codon optimization and CodonTransformer across all source-to-target combinations (typically p < 1e-5).
- Codon-level identity to the target increased substantially for species with markedly different genomic contexts (e.g., B. subtilis↔I. sakaiensis, 0.221→0.424; L. lactis↔T. thermophilus, 0.157→0.467, more than threefold).
- BLOSUM-based amino-acid similarity also improved, with many changes being conservative substitutions.
- As proof of concept, the redesigned PETase produced ~10-fold more reaction product than the codon-optimized enzyme and achieved higher expression.

---

## Perspective
By learning natural evolutionary adaptation patterns, OrthologTransformer enables context-aware gene design that goes beyond synonymous codon substitution. It demonstrates that AI-guided gene design can improve enzyme performance in heterologous expression systems, offering an approach that overcomes the fundamental limitation of conventional codon optimization that freezes the protein sequence.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
