---
tags:
  - 2026-01
  - date/2026-01-27
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Rewriting regulatory DNA to dissect and reprogram gene expression

## Citation (NLM)
Martyn GE, Montgomery MT, Jones H, Guo K, Doughty BR, Linder J, et al. Rewriting regulatory DNA to dissect and reprogram gene expression. Cell. 2025;188(12):3349-3366. doi:10.1016/j.cell.2025.03.034

**DOI:** [https://doi.org/10.1016/j.cell.2025.03.034](https://doi.org/10.1016/j.cell.2025.03.034)

---

## Background
조절 DNA(regulatory DNA)는 전사인자(TF) 결합의 플랫폼을 제공하여 세포 유형 특이적 유전자 발현 패턴을 암호화한다. 그러나 조절 DNA 서열의 효과와 프로그래밍 가능성은 여전히 매핑하거나 예측하기 어렵다. 기존 고처리량 기술은 한계가 있다: MPRA는 플라스미드나 바이러스 통합 부위에서 조절 요소 활성을 측정하지만 내재적 유전체 맥락(endogenous genomic context)을 반영하지 못하고, CRISPR nuclease/base editing은 정밀한 재프로그래밍이 어렵고 gRNA당 다중 편집을 만들어 해석을 어렵게 한다. 저자들은 내재적 조절 DNA에 수백 개의 설계된 편집을 도입하고 유전자 발현에 대한 효과를 정량하는 고처리량 기술이 필요하다고 보았다.

---

## Key Experiment Methods
1. **Variant-EFFECTS** (variant effects from flow-sorting experiments with CRISPR targeting screens): 설계된 편집을 CRISPR prime editing guide RNA(pegRNA) 라이브러리로 인코딩하여 렌티바이러스로 PE2 prime editor 발현 세포에 전달.
2. **Prime editing 유도**: doxycycline 유도성 프로모터로 PE2를 14일 이상 활성화 후 7일 이상 제거하여 편집·결합 자체가 유전자 조절을 방해하지 않도록 함.
3. **발현 기반 분류**: RNA FlowFISH 또는 형광 항체로 표적 유전자 발현을 표지한 뒤 FACS로 발현 수준에 따라 세포를 bin으로 분류하고, 각 bin에서 유전체 DNA를 PCR 증폭·시퀀싱하여 편집 빈도 측정.
4. **정량 분석 워크플로우**: 편집 효율과 세포 배수성(ploidy)을 고려하여 이형접합·동형접합 유전자형 빈도를 추론하고 maximum likelihood estimation으로 각 편집의 효과 크기를 추정(기존 방법의 type 1·type 2 pitfall 보정).
5. **적용**: 2개 세포 유형에서 2개 유전자에 대한 3개 조절 요소를 tiling mutagenesis와 motif insertion으로 체계적으로 해부·재프로그래밍.

---

## Results
- **개념 증명**: THP-1 monocyte에서 PPIF 유전자의 첫 5' splice donor motif를 교란하는 3개 편집을 도입하여 PPIF 발현을 -80%~-52% 감소시켰고, 동형접합 클론의 qPCR로 검증.
- **내재적 결합 부위**: 유전체 맥락에 특이적인 효과를 갖는 내재적 결합 부위를 발견했으며, 이 중 일부는 리포터 어세이가 놓친 것이었다.
- **세포 유형 특이성**: 프로모터에 TF motif를 삽입했을 때의 효과는 세포 유형·상태 간 프로모터 반응성 차이에 의해 조절되었다.
- **모델 한계**: 서열 기반 딥러닝 모델들이 내재적 편집의 효과 크기를 예측하는 정확도가 제한적임을 확인.
- **발현 튜닝**: 딥러닝 기반 최적화 프레임워크로 설계한 작은 편집(≤10 bp)으로 유전자 발현을 -86%~+140% 범위로 조정할 수 있어, 조절 DNA를 표적으로 하는 prime-editing 기반 치료의 새로운 가능성을 시사.

---

## Perspective
Variant-EFFECTS는 내재적 맥락에서 DNA 변이가 유전자 발현에 미치는 효과를 고처리량으로 연구하는 핵심 기술적 장벽을 극복한다. 이 기술은 조절 DNA를 해부하는 일반화 가능한 도구이자, 유전자 발현을 튜닝하는 유전체 편집 시약을 식별하는 수단을 제공한다. 조절 DNA를 예측하는 계산 모델의 학습·평가를 위한 gold-standard 데이터 생성과, 세포 유형 특이적으로 유전자 발현을 조절하는 치료 개발에 활용될 수 있다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
