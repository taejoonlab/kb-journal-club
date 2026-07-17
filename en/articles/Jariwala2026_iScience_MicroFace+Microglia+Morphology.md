---
tags:
  - 2026-07
  - date/2026-07-13
  - presenter/TY
extract: 2026-07-18
extract_file: extract/2026-07.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# MicroFace maps microglial morphology remodeling, revealing spatial zones and bifurcated trajectories during brain microinjury recovery

## Citation (NLM)
Jariwala VD, Ponnamma S, Ravi VM, Beck J, Hofmann UG, Joseph K. MicroFace maps microglial morphology remodeling, revealing spatial zones and bifurcated trajectories during brain microinjury recovery. iScience. 2026;29(8):116485. doi:10.1016/j.isci.2026.116485

**DOI:** [https://doi.org/10.1016/j.isci.2026.116485](https://doi.org/10.1016/j.isci.2026.116485)

---

## Background
Microglia undergo morphological remodeling in response to brain injury, yet large-scale quantification of these changes remains limited. Implantable neural probes are indispensable in neuroscience and clinical practice, but their insertion disrupts surrounding brain tissue, causing highly localized traumatic brain injury (TBI) and inflammatory responses. The authors sought a high-throughput tool to quantify microglial morphology changes after probe-induced microinjury.

---

## Key Experiment Methods
1. **MicroFace pipeline**: an automated image-analysis pipeline for high-throughput reconstruction and morphometric profiling of microglia from immunofluorescence images (preprocessing, illumination correction, segmentation, and morphological parameter measurement).
2. **Microinjury model**: neural probe implantation in the rodent cortex to induce localized microinjury, with spatiotemporal analysis of recovery.
3. **Large-scale quantification**: morphotype classification and spatial/temporal trajectory analysis of 279,510 microglia.
4. **Transcriptomic integration**: integration with publicly available transcriptomic datasets (mouse cortical stab wound, GSE226211, etc.) for morphology–transcriptome association.

---

## Results
- MicroFace mapped a large-scale spatiotemporal continuum of microglial morphologies spanning ramified and amoeboid states.
- Microglial morphology was spatially organized into three zones relative to the injury site and evolved over time.
- Microglial density and amoeboid morphology peaked at 1 week post-injury (1 WPI) and then normalized.
- The response was bifurcated, diverging into distinct intermediate morphologies including reactive transient cells and elongated rod-like microglia enriched near the injury.
- Integration with transcriptomic data indicated that rod-like microglia represent a morphologically and transcriptionally distinct subset associated with immunomodulatory functions.

---

## Perspective
The study defines dynamic and heterogeneous microglial adaptations to brain injury and highlights morphology as a key indicator of functional state. By automating large-scale morphometry, MicroFace can support biocompatibility assessment of neural interfaces and studies of post-injury microglial responses. Elucidating the functional role of rod-like microglia is a key next step.

---

## Data Availability
- **Self-deposited**: processed morphometric datasets and a subset of raw immunofluorescence images / segmentation masks generated in this study are available at Zenodo. Scripts and the MicroFace toolbox are available on GitHub (https://github.com/Vatsjari/MicroFace, https://github.com/3DBMandNE-Lab/MicroFace).
- **Reused/cited**: publicly available transcriptomic data analyzed here — Gene Expression Omnibus (GEO) accessions **GSE226211**, **GSE226208**.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
