---
tags:
  - 2026-06
  - date/2026-06-15
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Ploidy and neuron size impact nervous system development and function in Xenopus

## Citation (NLM)
Liu X, Wan C, Shah SA, Heald R. Ploidy and neuron size impact nervous system development and function in Xenopus. Cell Rep. 2026;45(2):116969. doi:10.1016/j.celrep.2026.116969

**DOI:** [https://doi.org/10.1016/j.celrep.2026.116969](https://doi.org/10.1016/j.celrep.2026.116969)

---

## Background
Neuron size varies substantially over evolution, contributing to nervous systems of variable complexity, while aberrant neuron size is linked to neurodevelopmental and degenerative diseases. Yet how neuron cell body and neurite size and organization affect nervous system development and function is poorly understood. Most prior work measured only soma size, neglecting the neurite compartment (axon and dendrites) that contributes substantially to cell volume and critically shapes signal propagation and connectivity.

Genome size is one cell-size scaling factor, and amphibians show a positive correlation between neuron cell body size and genome size. Here the authors use triploid Xenopus — which carry a 1.5-fold larger genome than diploids — as a model to systematically link genome size, neuron size, and vertebrate neurodevelopment.

---

## Key Experiment Methods
1. **Generating triploid Xenopus**: cold-shocking eggs shortly after fertilization to block second polar body extrusion, yielding triploid (3n=54) embryos in X. laevis (diploid reference 2n=36) and X. tropicalis. Flow cytometry (Hoechst) and in toto imaging confirmed the 1.5-fold DNA content and nuclear volume increase.
2. **Sparse single-neuron labeling and 3D reconstruction**: microinjecting fluorescent-protein plasmids into brain ventricles with targeted electroporation of periventricular progenitors, then optical clearing, in toto imaging, and 3D reconstruction. HuC/D staining confirmed neuronal identity; Sholl analysis compared morphology.
3. **Size and surface-area profiling**: total volume, cell body and neurite volume, total neurite length, maximum radius, terminal point number, branch level, mean neurite diameter, and surface-area-to-volume ratio.
4. **Brain morphology and cell counting**: imaging-based counting and flow cytometry to compare brain size, regional proportions, and cell number.
5. **Cell-cycle and proliferation analysis**: Hoechst DNA-content cell-cycle analysis combined with PCNA and pH3 staining; caspase staining for cell death.
6. **Neural activity, transcription, and behavior**: pERK/ERK intensity as a global activity readout; brain RNA-seq and RT-PCR for transcriptional comparison; swimming behavior (startle/cruising speed, TRex tracking) and pERK responses in freely swimming tadpoles.

---

## Results
- Triploid neurons have significantly greater total volume (~1.5-fold), with both cell body and neurite volume scaling with the 1.5-fold ploidy change. Triploid neurites are nearly twice as long, yet branching complexity (terminal points, branch levels) is unchanged — the extra length expands the radius, and neurite diameter is slightly decreased.
- The reduced neurite diameter raises the surface-area-to-volume ratio, so total neuronal surface area **superscales** with volume and ploidy (~1.65-fold increase), with neurites contributing a larger share of surface area.
- Triploid brains are morphologically similar (aspect ratio, regional proportions) to diploid brains and only slightly larger, because a ~1.5-fold decrease in cell number offsets the larger neuron size; similar findings in X. tropicalis.
- Triploid brains have a lower G2/M fraction and fewer than half the mitotic cells of diploids (**reduced proliferation**), with no difference in cell death. Transcriptional distribution is remarkably similar to diploids, suggesting physiological differences are largely post-transcriptional.
- Triploid brains show significantly higher pERK/ERK across all three regions (with similar total ERK and mapk1 expression), indicating a **global increase in neural activity**.
- Behavior: triploid tadpoles are more still and swim slower when unstimulated, but during a startle response swim faster than diploids and slower during cruising. Stimulation significantly raised pERK/ERK only in diploids — i.e., increased neuron size affects motor circuit wiring and function.

---

## Perspective
This work establishes a framework linking genome size → neuron size (cell body and neurites) → brain physiology/activity → organismal behavior in the vertebrate brain. Neurons scale volume isometrically with genome content, but neurites grow longer without thickening, sharply increasing the surface-area-to-volume ratio and potentially altering ion channel/synaptic distribution and membrane potential control. Triploid brains do not become much larger because reduced proliferation and cell number offset the size increase.

Limitations: electroporation-based labeling is random and low-throughput, allowing analysis of only relatively small neurons (26 diploid/17 triploid forebrain neurons), potentially missing subtle differences. pERK staining requires fixation and has limited temporal and electrophysiological resolution. Future studies could compare neurite growth rates in primary culture, use calcium imaging, and add electrophysiology.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
