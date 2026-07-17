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
Microglia는 뇌 손상에 반응하여 형태학적 재구성(morphological remodeling)을 겪지만, 이러한 변화를 대규모로 정량하는 방법은 제한적이다. 이식형 신경 프로브(neural probe)는 신경과학 연구·임상에 필수적이나, 삽입 자체가 주변 뇌조직을 교란하여 국소 외상성 뇌손상(TBI)과 염증 반응을 유발한다. 저자들은 프로브 삽입에 의한 국소 미세손상(microinjury) 후 microglia 형태 변화를 고처리량으로 정량하는 도구가 필요하다고 보았다.

---

## Key Experiment Methods
1. **MicroFace 파이프라인**: 면역형광 이미지로부터 microglia를 고처리량으로 재구성·형태계측(morphometric profiling)하는 자동 이미지 분석 파이프라인(전처리, illumination 보정, 분할, 형태 파라미터 측정 포함).
2. **미세손상 모델**: 설치류 대뇌피질에 신경 프로브를 삽입하여 국소 microinjury 유도, 회복 과정을 시공간적으로 분석.
3. **대규모 정량**: 총 279,510개 microglia에 대해 형태형(morphotype) 분류 및 공간·시간 궤적 분석.
4. **전사체 통합**: 공개 transcriptomic 데이터셋(마우스 cortical stab wound, GSE226211 등)과 통합하여 형태-전사체 연관 분석.

---

## Results
- MicroFace는 ramified~amoeboid 상태를 아우르는 microglia 형태의 대규모 시공간 연속체(continuum)를 매핑했다.
- microglia 형태는 손상 부위를 기준으로 3개의 공간 zone으로 조직화되었으며, 시간에 따라 진화했다.
- microglia 밀도와 amoeboid 형태는 손상 후 1주(1 WPI)에 정점에 도달한 뒤 정상화되었다.
- 반응(response)은 분기(bifurcated) 양상을 보여, 반응성 transient 세포와 손상 부위 근처에 풍부한 신장된 rod-like microglia 등 서로 다른 중간 형태로 갈라졌다.
- 전사체 데이터 통합 결과 rod-like microglia는 면역조절(immunomodulatory) 기능과 연관된, 형태·전사적으로 구별되는 하위집단으로 나타났다.

---

## Perspective
본 연구는 뇌손상에 대한 microglia 적응이 동적이고 이질적임을 정의하고, 형태를 기능 상태의 핵심 지표로 제시한다. MicroFace는 대규모 형태계측을 자동화하여 신경 인터페이스의 생체적합성 평가와 손상 후 microglia 반응 연구에 활용될 수 있다. rod-like microglia의 기능적 의의 규명이 후속 과제다.

---

## 데이터 이용 가능성
- **자체 등록**: 본 연구에서 생성한 processed morphometric 데이터셋 및 raw 면역형광 이미지 일부·segmentation mask는 Zenodo에 공개. 스크립트와 MicroFace toolbox는 GitHub(https://github.com/Vatsjari/MicroFace, https://github.com/3DBMandNE-Lab/MicroFace)에 공개.
- **재사용/인용**: 분석에 사용한 공개 transcriptomic 데이터 — Gene Expression Omnibus (GEO) accession **GSE226211**, **GSE226208**.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
