---
tags:
  - 2026-05
  - date/2026-05-11
  - presenter/SSY
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Rapid directed evolution guided by protein language models and epistatic interactions

## Citation (NLM)
Tran VQ, Nemeth M, Bartie LJ, Chandrasekaran SS, Fanton A, Moon HC, et al. Rapid directed evolution guided by protein language models and epistatic interactions. Science. 2026;392:eaea1820. doi:10.1126/science.aea1820

**DOI:** [https://doi.org/10.1126/science.aea1820](https://doi.org/10.1126/science.aea1820)

---

## Background
단백질 기능은 길이 N의 아미노산 서열에 의해 결정되며, 단일 돌연변이가 기능을 향상시킬 수 있고 여러 돌연변이는 양성·음성 효과가 예측하기 어렵게 조합된다(에피스타시스). 단백질 공학은 20^N 규모의 방대한 서열 공간을 탐색해야 한다. 전통적 유도진화(directed evolution)는 느린 단계적 실험적 돌연변이 축적을 필요로 하고, 기존 머신러닝 기반 방법은 복잡한 에피스타시스를 정확히 모델링하려면 광범위한 변이체 스크리닝과 여러 공학 라운드가 필요하며, 대부분 비용이 크고 길이 제한이 있는 유전자 합성에 의존한다.

---

## Key Experiment Methods
1. **MULTI-evolve**(Model-guided, Universal, Targeted installation of multimutants): ML 기반 엔드투엔드 프레임워크.
2. 단백질 언어모델(PLM) 앙상블(ESM2-3B, ESMC-6B 등)로 기능 향상 돌연변이 발굴.
3. 이중 돌연변이(double mutants)와 신경망을 이용한 에피스타시스 모델링으로 다중 돌연변이 외삽(extrapolation).
4. **MULTI-assembly** 다중부위 돌연변이 도입: 최대 9개 돌연변이를 최대 70% 효율로 합성.
5. 단일 라운드 ML 유도진화("lab-in-the-loop") 및 73개(발굴)·12개(외삽) 단백질 데이터셋 계산 벤치마킹.

---

## Results
- PLM 앙상블 접근이 73개 단백질 데이터셋에서 기능 향상 돌연변이 발굴을 개선했고, 신경망 기반 다중 돌연변이 외삽이 12개 데이터셋에서 표준 방법을 능가했다.
- 세 가지 단백질에 적용: 대두 ascorbate peroxidase(APEX) 촉매 활성을 100배 이상, CRISPR-Cas13d의 trans-splicing 활성을 10배 향상.
- anti-CD122 항체의 다목적 최적화로 발현을 6배, 결합 친화도를 3배 동시 개선.
- 단일 라운드 ML 유도진화만으로 복잡한 다중 돌연변이를 빠르게 설계·합성했다.

---

## Perspective
MULTI-evolve는 임의의 단백질에 대해 복잡한 다중 돌연변이를 신속히 설계·합성하는 새로운 단백질 공학 패러다임을 제시한다. 치료적으로 중요한 특성의 다목적 최적화가 가능하며, PLM과 단백질-리간드 상호작용 예측 계산 오라클의 발전과 결합하면 방대한 서열 공간에서 초고기능 단백질을 발굴하는 능력이 더욱 강화될 것이다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
