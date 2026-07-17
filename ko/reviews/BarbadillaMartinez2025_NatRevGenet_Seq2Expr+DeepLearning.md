---
tags:
  - 2026-01
  - date/2026-01-27
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Predicting gene expression from DNA sequence using deep learning models

## Citation (NLM)
Barbadilla-Martínez L, Klaassen N, van Steensel B, de Ridder J. Predicting gene expression from DNA sequence using deep learning models. Nat Rev Genet. 2025;26(10):666-680. doi:10.1038/s41576-025-00841-2

**DOI:** [https://doi.org/10.1038/s41576-025-00841-2](https://doi.org/10.1038/s41576-025-00841-2)

---

## Overview
유전자 전사는 프로모터, 인핸서 같은 DNA 요소에 의해 조절되며, 이들의 활성은 다시 다수의 전사인자(TF)에 의해 제어된다. 관여하는 조합 논리(combinatorial logic)가 매우 복잡하기 때문에 DNA 서열로부터 유전자 활성을 예측하는 계산 모델을 구축하는 것은 어려웠다. 후성유전체 매핑과 고처리량 리포터 어세이 데이터에 적용된 딥러닝(DL) 기법의 최근 발전은 이 복잡성을 다루는 데 상당한 진전을 이루었다. 이 리뷰는 서열-발현(sequence-to-expression, S2E) 예측 접근법의 원리, 학습 데이터셋 유형, 그리고 여러 접근법의 강점과 한계를 논한다.

---

## Key Topics
- **DL 아키텍처**: DNA 서열의 순차적 특성상 합성곱 신경망(CNN)과 트랜스포머(transformer)가 가장 흔히 사용됨. TFBS, DNA 구조적 유연성, 패턴 간 상호작용을 인식하도록 설계.
- **단일 feature에서 multitask 모델로의 발전**: ChIP–seq, ATAC-seq 등 후성유전체 데이터 예측에서 다중 작업 학습으로 확장.
- **모델 해석("black box" 열기)**: 학습된 조절 문법(regulatory grammar)을 해석하는 방법.
- **확장 가능한 독립 검증 전략**: 모델 예측의 신뢰성 평가.
- **S2E 모델 응용의 최근 진전**.

---

## Key Findings
- 최신 DL 모델은 조절 문법을 뛰어난 정확도로 포착하며, 비암호화(non-coding) 변이 효과 예측, 유전자 조절의 분자 기전 규명, 생명공학용 합성 조절 요소 설계에 큰 가능성을 보인다.
- 현재 S2E 모델은 근본적 한계를 지닌다: 학습 데이터가 제공된 세포 유형과 조건을 벗어나 신뢰할 수 있는 예측을 할 수 있다는 증거가 없다. 예컨대 특정 호르몬으로 처리된 세포 유형의 발현을, 그 조건의 학습 데이터 없이 예측할 수 없다.

---

## Perspective
DL 기반 S2E 모델은 조절 유전체학의 강력한 도구로 부상하고 있으나, 학습 분포를 벗어난 일반화(generalization) 능력의 한계가 핵심 병목으로 남는다. 대규모·다양한 학습 데이터셋 확보와 견고한 독립 검증 전략이 향후 발전의 관건이다.

---

## Key References
- CNN 및 transformer 기반 유전체 서열 모델(예: 후성유전체 예측 모델).
- 고처리량 리포터 어세이(MPRA) 및 비암호화 변이 효과 예측 관련 연구.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
