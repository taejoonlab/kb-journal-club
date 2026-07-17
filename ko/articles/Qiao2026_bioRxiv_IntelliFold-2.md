---
tags:
  - 2026-04
  - date/2026-04-01
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# IntelliFold-2: Surpassing AlphaFold 3 via Architectural Refinement and Structural Consistency

## Citation (NLM)
Qiao L, Yan H, Liu G, Guo G, Sun S. IntelliFold-2: Surpassing AlphaFold 3 via Architectural Refinement and Structural Consistency. bioRxiv [Preprint]. 2026 Feb 14. doi:10.64898/2026.02.09.704787

**DOI:** [https://doi.org/10.64898/2026.02.09.704787](https://doi.org/10.64898/2026.02.09.704787)

---

## Background
생체분자 구조와 상호작용의 정확한 예측은 기전 생물학과 치료제 개발의 핵심이며, 특히 항체-항원 상호작용과 단백질-리간드 공동접힘(co-folding)과 같은 도전적 설정에 대한 관심이 커지고 있다. AlphaFold 3(AF3)는 통합 생체분자 구조·상호작용 모델링의 범위와 신뢰성을 크게 확장한 이정표였다. IntelliGen AI 팀은 이전에 IntFold를 공개한 데 이어, 아키텍처 정교화와 다중스케일 구조 일관성을 통해 정확도와 견고성을 개선한 오픈소스 구조 예측 모델 IntelliFold-2를 제시한다.

---

## Key Experiment Methods
1. **Latent Space Scaling**: Pairformer 블록 내 잠재 표현의 차원을 확대하여 표현력과 하드웨어 활용도(MFU)를 향상.
2. **원칙적 다중스케일 구조 표현**: atom attention을 더 원칙적인 형태로 개정하고, 확률적 atomization(stochastic atomization)으로 미세한 원자 수준 상호작용 포착 강화.
3. **정책 유도 diffusion 샘플링**: PPO(Proximal Policy Optimization) 강화학습으로 diffusion 모듈을 미세조정하여 추론 시 샘플링 신뢰성 향상 및 무작위 실패 감소.
4. **난이도 인식 손실 재가중(Difficulty-Aware Loss Reweighting)**: focal-loss 방식으로 어려운 예제(유연한 루프, 모호한 곁사슬)에 더 많은 gradient 신호 배분.
5. **고충실도 데이터 큐레이션**: PDB 데이터 재처리 및 self-distillation 데이터셋 확장.
6. **세 가지 변형 공개**: Flash(효율/미세조정용, 12 Pairformer 블록), v2(48개 확대 블록, 최고 정확도 오픈소스), Pro(서버측 flagship, PPO 강화 샘플링 포함).

---

## Results
- Foldbench에서 IntelliFold-2는 치료적으로 관련성 높은 범주, 특히 항체-항원 도킹과 단백질-리간드 공동접힘에서 AF3 대비 두드러진 정확도 향상을 보이며 새로운 SOTA를 확립했다.
- 비교 지표(Table 1): protein monomer LDDT에서 IntelliFold-2가 0.89(AF3 0.88), protein-RNA에서 68.3%(AF3 62.3%, DockQ>0.23 비율)로 향상. protein-protein은 AF3와 유사(71.9 대 72.9), RNA monomer는 AF3보다 낮음(0.58 대 0.61).
- 항체-항원(ABAG) 및 단백질-리간드 상호작용에서 v2 및 v2-Pro가 AF3 대비 상당한 우위를 나타냈다(성공 기준: ABAG DockQ>0.23; 단백질-리간드 lRMSD<2Å 및 LDDT-PLI>0.8).

---

## Perspective
IntelliFold-2는 확장 가능한 모델 용량과 자기 일관적 다중스케일 표현, 더 신뢰할 수 있는 diffusion 샘플링, 난이도 인식 손실 재가중을 결합하여 오픈소스 생체분자 구조 예측을 발전시켰다. 특히 항체-항원 및 단백질-리간드 과제에서 강한 향상을 보이며, 효율과 정확도의 균형을 맞춘 여러 모델 변형을 제공한다. 다만 본 preprint는 동료평가를 거치지 않았으며, RNA monomer 등 일부 범주에서는 AF3에 미치지 못한다는 한계가 있다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
