---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/DW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  - "PRJEB104886 · ENA (EMBL-EBI) · X. eysoole RNA-seq 및 transcriptome assembly (자체 등록)"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Ploidy-dependent modulation of DNA replication kinetics in Xenopus

## Citation (NLM)
Narrissamprakash H, Haccard O, Li Z, Pollet N, Marheineke K. Ploidy-dependent modulation of DNA replication kinetics in Xenopus. bioRxiv. 2026. doi:10.64898/2026.01.10.698760

**DOI:** [https://doi.org/10.64898/2026.01.10.698760](https://doi.org/10.64898/2026.01.10.698760)

---

## Background
다세포 생물의 DNA 복제는 공간적·시간적으로 엄격하게 조절되는 프로그램을 따른다. *Xenopus laevis* 같은 모델계 연구는 저농도 복제인자(replication factor)의 titration이 이 프로그램에 중요함을 밝혀왔다. 전장유전체 중복(whole genome duplication, WGD)에 의한 배수성(polyploidy)은 복제 조절에 추가적인 복잡성을 도입하지만, 근연 배수체 종 간 복제 프로그램의 비교 연구는 드물다. 본 연구는 배수성이 다른 세 Xenopus 종에서 복제 동역학이 어떻게 조율되는지를 물었다.

---

## Key Experiment Methods
1. **종간 in vitro 복제계**: *X. laevis* 난자 추출물(egg extract)에 배수성이 다른 세 종의 정자 핵(sperm nuclei)을 첨가 — 이배체 *X. tropicalis* (2x, 3.6 pg/핵), 동종사배체 *X. laevis* (4x, 6.35 pg/핵), 십이배체 *X. eysoole* (12x, 16 pg/핵).
2. **복제 동역학 측정**: [³²P]-dCTP incorporation과 (alkaline) gel 전기영동으로 S phase 동안 DNA 합성량과 nascent strand 길이 정량.
3. **DNA combing**: biotin-dUTP / rhodamine-dUTP 표지로 단일 DNA fiber 상의 origin 활성화, 활성 fork 수, eye 길이, eye-to-eye 거리, fork density 분석.
4. **핵 크기 측정**: Hoechst 염색 후 형광현미경으로 종별 sperm 핵 면적 정량.
5. **복제유전자 보존성 분석**: DNA 복제 개시·신장 관련 85개 유전자에 대해 X. tropicalis/laevis ortholog 참조서열 확보, *X. eysoole* ortholog는 RNA-seq 기반 Trinity assembly로 동정, subgenome(L/S) 위치·rediploidization·단백질 서열 보존도 비교.

---

## Results
- 핵 크기는 배수성/염색체 함량 증가에 따라 유의하게 선형적으로 커져 genome size–nuclear scaling 상관을 보였다.
- 이배체 *X. tropicalis*가 사배체 *X. laevis*보다 복제가 빨랐다: 두 종은 유사한 시점에 S phase에 진입했으나 X. tropicalis에서 DNA 합성 기울기가 더 가팔랐고 평균 2.3배 높은 합성량을 보였다.
- DNA combing 결과 mid-S phase에서 X. tropicalis의 활성 fork 수가 3.7배 많았고 eye 길이가 유의하게 길어, 높은 global 개시율(initiation rate)과 겉보기 fork 속도 증가가 복제 가속의 원인임을 시사했다.
- 예상과 달리 십이배체 *X. eysoole*의 복제는 사배체 X. laevis보다 오히려 가속되었다(40·60분에 rhodamine 신호가 각각 11배·4배 높음). 즉 배수성이 높다고 반드시 S phase가 길어지지 않았다.
- 복제 관련 유전자의 약 2/3가 allotetraploidization 이후 rediploidization되었으며, 개시 유전자(Orc1-6, Cdc45, Treslin, Mtbp, MCM10 등)는 주로 단일화된 반면 신장·licensing 인자(PCNA, RPA, Cdc6, Geminin, Cdt1 등)는 양쪽 subgenome에 보존되었다.
- 세 종 간 복제 단백질은 매우 높은 서열 보존도를 보였다(X. laevis vs X. eysoole 중앙값 97.82%, vs X. tropicalis 94.7%), 광범위한 유전체 중복에도 복제 기구에 강한 진화적 제약이 있음을 시사한다.

---

## Perspective
복제유전자가 종 간 고도로 보존되어 있음에도 복제 프로그램이 배수성에 따라 동적으로 조율된다는 점은, 배수성이 단순히 S phase 길이를 늘리는 것이 아니라 유전체 중복에 대한 복제의 진화적 적응력을 보여준다. 종간 난자 추출물계는 배수성과 복제 동역학의 관계를 정량적으로 해부하는 강력한 도구다. 다만 in vitro egg extract계라는 점, X. eysoole 가속의 분자적 기전(핵 크기·인자 titration의 상호작용)이 아직 미규명이라는 한계가 있다.

---

## Data Availability
- **자체 등록**: *X. eysoole* RNA-seq 데이터 및 transcriptome assembly — European Nucleotide Archive (ENA, EMBL-EBI) accession **PRJEB104886** (https://www.ebi.ac.uk/ena/browser/view/PRJEB104886).

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
