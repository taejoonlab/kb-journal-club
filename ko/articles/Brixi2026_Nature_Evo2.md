---
tags:
  - 2026-03
  - date/2026-03-11
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Genome modelling and design across all domains of life with Evo 2

## Citation (NLM)
Brixi G, Durrant MG, Ku J, et al. Genome modelling and design across all domains of life with Evo 2. Nature. 2026. doi:10.1038/s41586-026-10176-5

**DOI:** [https://doi.org/10.1038/s41586-026-10176-5](https://doi.org/10.1038/s41586-026-10176-5)

---

## Background
모든 생명은 DNA로 정보를 암호화한다. 유전체 시퀀싱·합성·편집 도구가 생물학 연구를 변혁했음에도, 우리는 유전체가 담은 방대한 복잡성을 충분히 이해하지 못해 다양한 유형의 유전체 변화 효과를 예측하거나 새로운 생물 시스템을 지능적으로 설계하지 못한다. 다양한 생물의 유전체 서열로부터 정보를 학습하는 AI 모델은 예측·설계 능력을 점점 발전시켜 왔다. 저자들은 이전에 원핵생물 유전체로 DNA·RNA·단백질 기능을 모델링할 수 있음을 보였고, 이를 진핵생물 유전체의 규모와 복잡성으로 확장하고자 하였다.

---

## Key Experiment Methods
1. Evo 2 개발 — 전 생물 도메인(all domains of life)에 걸친 고도 큐레이션 유전체 아틀라스에서 9조(9 trillion) DNA 염기쌍으로 훈련한 생물학 기반 모델(foundation model).
2. 단일 뉴클레오타이드 해상도로 100만(1 million) 토큰 문맥 창(context window) 구현.
3. 과제별 미세조정(fine-tuning) 없이 유전 변이의 기능적 영향 예측 능력 평가(비암호화 병원성 변이, 임상적으로 중요한 BRCA1 변이 등).
4. 기계적 해석 가능성(mechanistic interpretability) 분석으로 학습된 생물학적 특징 표상 조사.
5. 미토콘드리아·원핵·진핵 서열의 유전체 규모 생성 및 예측 모델·추론시 탐색(inference-time search)으로 유도된 크로마틴 접근성 패턴 생성.

---

## Results
- Evo 2는 과제별 미세조정 없이 비암호화 병원성 변이부터 임상적으로 중요한 BRCA1 변이까지 유전 변이의 기능적 영향을 정확히 예측하였다.
- 기계적 해석 분석 결과 Evo 2는 엑손–인트론 경계, 전사인자 결합 부위, 단백질 구조 요소, 프로파지(prophage) 유전체 영역 등 생물학적 특징과 연관된 표상을 학습하였다.
- 생성 능력으로 미토콘드리아·원핵·진핵 서열을 유전체 규모로 이전 방법보다 더 자연스럽고 일관되게 생성하였다.
- 예측 모델과 추론시 탐색으로 유도했을 때 실험적으로 검증된 크로마틴 접근성 패턴을 생성하였다.

---

## Perspective
Evo 2는 전 생물 도메인을 아우르는 대규모 유전체 기반 모델로, 유전 변이 예측과 유전체 설계를 하나의 일반주의(generalist) 표상 안에서 통합한다. 모델 파라미터, 훈련·추론 코드, OpenGenome2 데이터셋을 완전히 공개(fully open)하여 생물학적 복잡성의 탐구와 설계를 가속화한다. 유전체 규모의 생성적 설계는 합성생물학과 변이 해석에 광범위한 응용을 제시한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
