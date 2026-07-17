---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/SSY
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Antibiotics stimulate protein transfer to persister cells

## Citation (NLM)
Wen AX, Bos J, Panda D, Hagstrom KM, Singh S, Mageswaran SK, Wang X, Hu B, Welch KT, Cooke MB, Halliday JA, Deus Ramirez L, Martinez AE, Chang YW, Weitz DA, Herman C. Antibiotics stimulate protein transfer to persister cells. Science. 2026;392:eadx3972. doi:10.1126/science.adx3972

**DOI:** [https://doi.org/10.1126/science.adx3972](https://doi.org/10.1126/science.adx3972)

---

## Background
Bacteria exchange biological material such as DNA and signaling molecules to adapt to stresses like antibiotic exposure. While horizontal gene transfer is a well-known route for spreading resistance genes, far less is understood about horizontal protein transfer (HPT). Protein-containing bacterial membrane vesicles have been proposed as HPT mediators, and antibiotics stimulate vesicle production, suggesting a role in antibiotic survival. However, existing evidence for vesicle-mediated protein exchange was indirect and correlative, and could be confounded by co-purifying particles such as bacteriophages, with no known genetic regulators. The authors set out to build a sensitive, trackable method to directly detect protein-transfer events.

---

## Key Experiment Methods
1. **Cre-loxP tracking system**: A donor/recipient pair in *Escherichia coli*. Donors (galK-deleted, Gal−) carry an arabinose-inducible Cre recombinase; recipients carry an inverted galK flanked by opposing loxP sites, so transferred Cre reverts galK and confers galactose growth (Gal+).
2. **Antibiotic induction**: Ciprofloxacin (MAC 8.5 ng/ml) and carbenicillin (MAC 5 μg/ml) treatment; interspecies transfer tested from *Pseudomonas putida* to *E. coli*.
3. **Protein vs DNA/mRNA discrimination**: SsrA degradation tag on Cre (cre-ssrA) with ΔclpP rescue, purified Cre DNA/protein controls, filtration, and cell-free supernatant to test contact independence.
4. **Vesicle characterization**: Ultracentrifugation and density-gradient ultracentrifugation (DG-UC; fractions F1–F10), FM4-64 lipid staining, cryo-ET, cryo-CLEM, SIM, nano-flow cytometry, mass spectrometry, and lipidomics.
5. **Psp stress-response genetics**: ΔpspA, Δpsp, PspC overexpression, and a PspF G94E mutant to dissect vesicle formation and uptake.
6. **Single-cell transcriptomics (scRNA-seq)**: A loxP-mScarlet fluorescent reporter recipient co-incubated with donors (~16,000 cells); HipA and HipA7 manipulations linked protein competence to antibiotic persistence.

---

## Results
- Co-incubation yielded Gal+ colonies at 3.4 × 10⁻⁷; ciprofloxacin boosted transfer >4000-fold (~1.4 × 10⁻³) and carbenicillin ~70-fold, with synergy when both donors and recipients were treated.
- The cre-ssrA donor showed no transfer, restored in the ΔclpP background, establishing that **Cre protein** (not mRNA or DNA) is transferred. Cell-free supernatant transferred as efficiently as intact cells (contact-independent), with Cre associated in a large complex (retained by 100-kDa but passing 1000-kDa filters).
- Transfer activity concentrated in low-density fractions F2–F3 (buoyant density 1.13–1.16 g/ml); cryo-ET confirmed vesicles, and Cre-mVenus colocalized exclusively with FM4-64+ vesicles, proving **membrane-vesicle-mediated transfer**.
- Mass spectrometry showed F2–F3 vesicles contained the ESCRT-III superfamily membrane-remodeling protein **PspA**, along with inner-membrane and cytoplasmic proteins, distinguishing them from classic outer-membrane vesicles. Deleting the phage shock protein (Psp) regulon (Δpsp) abolished transfer-vesicle production and activity (supernatant transfer down >8000-fold).
- Conversely, recipients required Psp **suppression** to take up protein (ΔpspA reduced uptake >5000-fold, fully rescued by Δpsp). scRNA-seq cluster 3 (protein-competent) cells were enriched for 6S RNA (ssrS) and translation inhibitors relA/spoT/hipA, and down-regulated ribosomal genes — signatures of dormancy.
- HipA promoted protein competence by suppressing Psp via (p)ppGpp-mediated translational shutdown. Protein-receiving Gal+ cells showed delayed division and >40% antibiotic persistence (~28-fold greater than Gal−).

---

## Perspective
This work provides the first **direct evidence** of membrane-vesicle-mediated horizontal protein transfer between bacteria. Antibiotics differentiate an isogenic population into vesicle-producing donors and protein-receiving persisters, letting cells with reduced protein synthesis acquire proteins from active neighbors to survive. The opposing roles of the Psp response and HipA in donors versus recipients define a molecular logic for this cell-state differentiation. Inhibiting or hijacking horizontal protein transfer could yield new strategies to eliminate persisters. The transcriptomic analysis relied on reference-genome alignment (NC_000913.3) with code archived in a repository; generalization to clinical strains and in vivo settings warrants further study.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
