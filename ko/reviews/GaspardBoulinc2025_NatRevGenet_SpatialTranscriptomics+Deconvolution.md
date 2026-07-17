---
tags:
  - 2026-01
  - date/2026-01-14
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Cell-type deconvolution methods for spatial transcriptomics

## Citation (NLM)
Gaspard-Boulinc LC, Gortana L, Walter T, Barillot E, Cavalli FMG. Cell-type deconvolution methods for spatial transcriptomics. Nat Rev Genet. 2025;26(12):828-846. doi:10.1038/s41576-025-00845-y

**DOI:** [https://doi.org/10.1038/s41576-025-00845-y](https://doi.org/10.1038/s41576-025-00845-y)

---

## Overview
공간 전사체(spatial transcriptomics)는 세포의 공간적 조직화를 연구하는 강력한 방법이지만, 시퀀싱 기반 공간 전사체는 아직 세포 단위 해상도를 달성하지 못한다(예: 10x Visium은 지름 55 µm 스팟, 중심 간 100 µm). 따라서 각 위치의 세포 유형 기여도를 추론하려면 고급 디컨볼루션(deconvolution) 방법이 필요하다. 본 리뷰는 공간 전사체를 위한 다양한 세포 유형 디컨볼루션 방법을 분류·비교하고, 웹 기반 대화형 표로 정리하여 효율적인 방법 선택을 돕는다.

---

## Key Topics
- 디컨볼루션의 입력과 출력: gene expression count matrix, 선택적 참조로서 주석된 scRNA-seq 데이터, 조직 영상 등 다양한 데이터 유형 활용.
- 참조 기반(reference-based) 디컨볼루션: scRNA-seq를 참조로 사용해 스팟 발현을 단일세포 발현의 혼합으로 모델링하거나 대표 세포 유형 프로파일을 구축.
- 참조 자유(reference-free) 디컨볼루션: 사전 정의된 프로파일 없이 factor decomposition으로 세포 조성을 추정.
- 다중모달 데이터 통합(multimodal data integration), 검증(validation) 및 하류 분석.
- 향후 전망(future perspectives).

---

## Key Findings
- 참조 기반 방법은 선행 지식과 부합하는 결과를 주지만, scRNA-seq 주석의 부정확성을 전파할 수 있고 공간 전사체에만 존재하는 새로운 세포 상태를 탐지하지 못하며, 참조가 공간 데이터의 세포 유형 범위를 완전히 대표하지 못할 수 있다.
- 참조 자유 방법은 scRNA-seq 편향(기술적 차이 등) 도입을 피하고, 단일세포 수준에서 특성화되지 않은 조직이나 새로운 세포 상태 발굴에 유용하나, 세포 유형을 'factor'(유전자 프로그램)로 표현한다는 가정이 데이터베이스 의존적이며 다른 생물학적 과정을 반영할 수 있다.
- 이미지 기반 공간 전사체는 200–1,000개 유전자를 단일·아세포 해상도로 측정하고, 시퀀싱 기반은 전체 유전자를 측정하지만 세포 단위 해상도에 미치지 못한다.
- 방법 선택을 위해 검증 데이터셋·벤치마킹 상태·문서화 링크 등을 포함한 대화형 요약 표와 갱신 폼을 제공한다.

---

## Perspective
세포 유형 디컨볼루션은 공간 전사체 데이터에서 건강·질병 조직 구조를 기술하는 데 핵심적이며, 방법마다 능력과 가정이 달라 연구 맥락에 맞는 선택이 중요하다. 저자들이 제공하는 대화형 표는 방법 선택을 체계화하고 최신성을 유지하도록 돕는다. 히스톨로지 영상 등 가능한 한 많은 데이터 유형을 통합하는 방향과, 표준화된 벤치마킹이 향후 발전의 관건이다.

---

## Key References
- 첫 광범위 채택 공간 전사체 기술(2016) 및 후속 imaging-based/sequencing-based 플랫폼(10x Visium, Slide-seq 등).
- bulk RNA-seq 디컨볼루션 선행 연구(참조 기반 접근의 토대).
- 리뷰에 정리된 참조 기반·참조 자유·다중모달 통합 디컨볼루션 도구들 및 보충 표(Supplementary Tables 1–4)의 방법 목록.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
