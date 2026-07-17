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

# Protenix — Advancing Structure Prediction Through a Comprehensive AlphaFold3 Reproduction

## Citation (NLM)
Chen X, Zhang Y, Lu C, Ma W, Guan J, Gong C, Yang J, Zhang H, Zhang K, Wu S, Zhou K, Yang Y, Liu Z, Wang L, Shi B, Shi S, Xiao W; ByteDance AML AI4Science Team. Protenix — Advancing Structure Prediction Through a Comprehensive AlphaFold3 Reproduction. bioRxiv [Preprint]. 2025 Jan 11. doi:10.1101/2025.01.08.631967

**DOI:** [https://doi.org/10.1101/2025.01.08.631967](https://doi.org/10.1101/2025.01.08.631967)

---

## Background
생체분자의 3차원 구조 이해는 분자 기능을 연구·조작하는 능력을 혁신해 왔다. 그러나 단백질-리간드, 단백질-핵산, 항체-항원 상호작용처럼 여러 생체분자가 관여하는 복합체 구조 예측은 추가적인 난제를 제기한다. AlphaFold 3(AF3)는 이 분야에서 새로운 이정표를 세웠으나, 코드 부재와 논문의 모호성·오식(typographical error)으로 인해 재현·개선이 어려웠다. HelixFold3, Chai-1 등 오픈소스 시도가 있었으나 포괄적인 학습 코드와 전처리 데이터의 부재가 여전히 장벽이었다. 이에 저자들(ByteDance AML AI4Science Team)은 이러한 장벽을 낮추기 위해 AF3의 포괄적 재현판인 Protenix를 소개한다.

---

## Key Experiment Methods
1. **AF3 재현 구현**: AF3 논문 기술 내용을 기반으로 Protenix를 구현하고, 모호한 단계 정제·오식 수정·모델 거동 관찰 기반 조정 수행.
2. **학습 데이터**: PDB 실험 구조(cutoff 2021년 9월 30일)와 AlphaFold2/OpenFold로 예측한 단백질 monomer 구조로 학습(단일 모델 학습; AF3의 이중 cutoff 방식과 대비, 자원 제약으로 단일 모델 선택).
3. **벤치마크**: AF3, AlphaFold-Multimer 2.3(AF2.3), RoseTTAFold2NA(RF2NA)와 비교. 리간드(PoseBusters V2), 단백질 인터페이스(Low Homology Recent PDB Set), 핵산, RNA(CASP15 RNA).
4. **추론 설정**: PDB 항목당 5개 모델 seed × seed당 5개 diffusion 샘플로 25개 예측 생성 후 confidence score로 순위화.
5. **오픈소스 공개**: 모델 가중치, 추론 코드, 학습 가능한 코드 제공.

---

## Results
- Protenix는 다양한 분자 유형에 걸쳐 구조 예측에서 강력한 성능을 달성했다.
- 리간드(PoseBusters V2): pocket-aligned ligand RMSD ≤2Å 성공률과 PB-Valid 지표 모두에서 AF3-2019보다 약간 높은 성공률을 보여, 단백질-리간드 공동접힘 과제에서 현 SOTA에 해당함을 시사했다.
- 완전 오픈소스 모델로서, 연구자들이 새로운 예측을 생성하고 특화 응용을 위해 모델을 미세조정할 수 있도록 한다.
- AF3 재현 과정에서 모호한 단계 정제와 오식 수정 경험을 공유하여 커뮤니티의 후속 발전을 지원한다.

---

## Perspective
Protenix는 AF3의 포괄적 재현을 통해 학습 코드·전처리 데이터·모델 가중치를 개방함으로써 고급 생체분자 구조 예측 모델에 대한 접근 장벽을 크게 낮춘다. 이는 학제 간 연구 커뮤니티가 이러한 모델을 완전히 재구성·활용하고 개선을 이어가도록 지원하는 기반 자원이 된다. 다만 본 preprint는 동료평가를 거치지 않았으며, 자원 제약으로 AF3의 이중 cutoff 대신 단일 모델을 학습한 차이가 있다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
