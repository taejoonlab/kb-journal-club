---
tags:
  - 2026-01
  - date/2026-01-06
  - presenter/TK
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Designing synthetic regulatory elements using the generative AI framework DNA-Diffusion

## Citation (NLM)
DaSilva LF, Senan S, Kribelbauer-Swietek JF, et al. Designing synthetic regulatory elements using the generative AI framework DNA-Diffusion. Nat Genet. 2025. doi:10.1038/s41588-025-02441-6

**DOI:** [https://doi.org/10.1038/s41588-025-02441-6](https://doi.org/10.1038/s41588-025-02441-6)

---

## Background
정밀한 유전자 발현 제어를 위해 조절요소(regulatory element)를 체계적으로 설계하는 것은 유전체학과 합성생물학의 핵심 과제이다. 대규모 프로젝트들이 수백만 개의 조절요소를 주석했지만, 원하는 발현을 달성하도록 de novo로 합성하는 것은 여전히 어렵다. 기존 AI 기반 설계법은 활성 수준에 대한 사용자 제어가 부족하고, 세포 유형 간 일관성이 떨어지며, 무엇보다 인공 episomal assay에만 의존해 내인성 유전체 맥락에서 검증되지 않았다.

---

## Key Experiment Methods
1. DNA-Diffusion: 다양한 세포주의 DNA 접근성(DNA accessibility) 데이터로 학습한 조건부 확산(conditional diffusion) 생성 모델로, 세포 유형 특이적 활성을 갖는 200-bp 조절요소 설계.
2. GM12878(B림프구)·K562(백혈병)·HepG2(간세포암) 세 세포주를 대상으로, 세포 유형 특이적 DHS 피크 summit 주변 200-bp 서열 사용, 염색체 기반 분할(1번 test, 2번 validation)로 데이터 누수 방지.
3. 세포 유형별 100,000개 합성 서열 생성 후 서열 고유성, TF 모티프 조성, 예측 접근성, 발현 구동 능력 평가.
4. 5,850-element STARR-seq 라이브러리(3개 세포주)로 기능 검증, EXTRA-seq로 내인성 유전자(AXIN2) 조절 검증.

---

## Results
- DNA-Diffusion은 내인성 전사인자 결합 문법(binding grammar)을 재현하면서도 향상된 세포 유형 특이성을 가진 200-bp 합성 요소를 생성하였다.
- 생성 서열은 학습 데이터를 암기하지 않았다: ≥20 bp 정렬 일치가 4.7%(무작위 유전체 23.1%, test DHS 14.5%보다 현저히 낮음), 반복요소 보정 후 ≥30 bp 기준으로는 0.6%만 학습 세트에 정렬.
- 5,850-element STARR-seq 라이브러리로 세 세포주에서 기능을 검증하였다.
- EXTRA-seq를 이용해 백혈병 보호 유전자 AXIN2를 내인성 유전체 맥락에서 재활성화하는 데 성공하였다.
- 기존 계산 방법들보다 기능적 활성과 세포 유형 특이성의 균형에서 우수하면서도 서열 다양성을 유지하였다.

---

## Perspective
DNA-Diffusion은 컴팩트하고 고도로 특이적인 조절요소를 설계하는 강력한 도구로, 유전자 치료 발전과 유전자 조절 이해에 기여할 수 있다. 특히 인공 episomal assay를 넘어 내인성 유전체 맥락(EXTRA-seq)에서 검증했다는 점이 기존 방법과 차별화된다. 향후 더 많은 세포 유형·질환 맥락으로의 확장과 in vivo 적용 가능성 검증이 과제로 남는다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
