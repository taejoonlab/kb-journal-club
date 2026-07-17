---
tags:
  - 2026-03
  - date/2026-03-18
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# MOSAIC: A Structured Multi-level Framework for Probabilistic and Interpretable Cell-type Annotation

## Citation (NLM)
Yang M, Qi J, Lan M, Huang J, Jin S. MOSAIC: A Structured Multi-level Framework for Probabilistic and Interpretable Cell-type Annotation. bioRxiv. 2026. doi:10.64898/2026.01.31.702798

**DOI:** [https://doi.org/10.64898/2026.01.31.702798](https://doi.org/10.64898/2026.01.31.702798)

---

## Background
정확한 세포 유형 주석(cell-type annotation)은 단일세포 RNA 시퀀싱(scRNA-seq) 분석의 기초적 과제이나, 세포 이질성·점진적 계통 전이(lineage transition)·기술적 잡음으로 근본적 도전에 직면한다. 단일세포 아틀라스가 규모와 해상도 면에서 확장됨에 따라, 대부분의 기존 주석 접근은 단일 분석 수준에서 작동하며 세포 정체성을 고정된 범주형 라벨로 인코딩하여 불확실성, 혼합 생물학적 상태, 집단 수준 구조를 표현하는 능력이 제한된다.

---

## Key Experiment Methods
1. MOSAIC(Multi-level prObabilistic and Structured Adaptive IdentifiCation) 개발 — 세포 수준 마커 증거와 클러스터 수준 집단 맥락을 통합 확률 시스템 안에서 결합.
2. 세포 유형 할당을 독립적 세포별 예측이 아닌, 세포 수준 확률 증거가 집단 맥락에 의해 집계·제약·정제되는 협응된 다수준 추론(multi-level inference)으로 정식화.
3. 방향 인지형 마커 스코어링(direction-aware marker scoring), 이중층(dual-layer) 확률 표현, 적응적 교차수준 정제(adaptive cross-level refinement) 통합으로 불확실성 정량화·전파.
4. PBMC, 간, 결장, 췌장, 폐, 망막 6개 실제 조직에서 SingleR 등 대표 주석 방법과 벤치마킹(공통 평가 프로토콜, 기본 파라미터).

---

## Results
- MOSAIC는 미세한 단일세포 변이를 보존하면서 집단 수준 일관성을 유지하는 일관된(coherent) 주석을 산출하고, 불확실성을 정량화·전파할 수 있다.
- 6개 조직 벤치마크에서 참조 기반 방법(SingleR)과 사전학습 분류기 등 주요 방법론 패러다임과 비교되었으며, 다수준 확률 통합의 실질적 이점을 보였다.
- 고정 범주형 라벨의 한계를 넘어 혼합 생물학적 상태와 계통 전이를 표현할 수 있다.

---

## Data Availability
재사용/인용된 공개 데이터셋(벤치마킹에 사용, 자체 생성 원천데이터 없음):
- 망막: GSE137537
- 결장/췌장 계열: GSE81547, GSE116222
- 간: GSE124395
- 추가로 PBMC(Seurat guided clustering 튜토리얼 데이터)와 폐(Weizmann Institute 3CA lung atlas; Qian et al., 2020)를 사용.

---

## Perspective
MOSAIC는 세포 유형 주석을 다수준 확률 추론으로 재정식화하여 해석 가능성과 불확실성 정량화를 동시에 달성한다. 세포 수준 증거와 집단 수준 맥락의 협응은 점진적 계통 전이와 혼합 상태가 흔한 대규모 아틀라스에서 특히 유용하며, 고정 라벨 기반 방법의 한계를 극복하는 방향을 제시한다. (bioRxiv 프리프린트로 아직 동료심사를 거치지 않았다.)

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
