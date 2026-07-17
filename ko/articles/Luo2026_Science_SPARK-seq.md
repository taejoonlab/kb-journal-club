---
tags:
  - 2026-05
  - date/2026-05-06
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# SPARK-seq: A high-throughput platform for aptamer discovery and kinetic profiling

## Citation (NLM)
Luo G, Song J, Fu Y, Jiang Y, Gao Y, Zhong Z, Li L, Wei Y, Jia HR, Guo L, Fu T, Wu Q, Tan W. SPARK-seq: A high-throughput platform for aptamer discovery and kinetic profiling. Science. 2026;391:51. doi:10.1126/science.adv6127

**DOI:** [https://doi.org/10.1126/science.adv6127](https://doi.org/10.1126/science.adv6127)

---

## Background
세포 표면 단백질은 임상적으로 조작 가능한(actionable) 표적의 대부분을 차지하며 세포 간 소통, 신호전달, 항상성에 필수적이다. 그러나 이러한 표적에 대한 압타머(aptamer)와 같은 고친화도 분자 프로브를 생성하는 방법은 여전히 제한적이다. 기존 접근법은 처리량이 낮고 종종 천연 단백질 구조를 손상시켜, 대부분의 표적이 미탐색 상태로 남아 압타머 기반 진단 및 치료제 개발을 저해한다.

---

## Key Experiment Methods
1. **SPARK-seq (single-cell perturbation-driven aptamer recognition and kinetics sequencing)** 개발: CRISPR 기반 유전적 교란과 단일세포 다중오믹스를 결합하여, 하나의 단일세포 내에서 유전적 교란·유전자 발현·단백질 결합을 동시에 프로파일링.
2. Cell-SELEX 4라운드 농축 후, 13개 표면 단백질을 CRISPR 넉아웃한 세포 풀에 대해 압타머 라이브러리 스크리닝.
3. 단일세포 시퀀싱으로 gRNA, 전사체, 압타머 결합 이벤트를 동시 검출.
4. **SPARTA** 계산 파이프라인(single-cell perturbation-aptamer recognition and targeted aptamer-generation algorithm)으로 데이터 분석 — CNN 기반 분류기 및 생성 모듈 포함.
5. 유세포분석(FCM), 표면 플라즈몬 공명(SPR), microscale thermophoresis(MST)를 이용한 직교(orthogonal) 검증.

---

## Results
- 8,466개의 고품질 단일세포를 분석하여 상위 10,000개 고유 압타머 서열을 1,906개 패밀리로 클러스터링하였다.
- 차등 결합 분석으로 8개의 서로 다른 표면 단백질을 표적하는 5,535개 압타머 서열을 확인하였다.
- FCM, SPR, MST 직교 검증으로 표적 특이성과 나노몰(nanomolar) 친화도를 확인하였다. ITGA3/ITGB1을 인식하는 integrin 표적 압타머, 여러 PTPR paralog에 결합하는 단일 압타머 등 복잡한 결합 패턴도 해상하였다.
- SPARK-seq는 느린 해리 속도(k_off)를 갖는 압타머를 우선적으로 농축하였다. 결합 차이(−log2FC)는 k_off와 강하게 상관(R² = 0.8–0.9)했으나 평형 친화도(K_D)와는 상관이 없어, 장기간 표적 결합을 유지하는 압타머를 분리하는 능력을 보였다.
- SPARTA의 CNN 기반 분류기는 PTK7 결합 서열 예측에서 약 97% 정확도를 달성했고, 생성 모듈은 개선된 동역학 프로파일을 갖는 기능성 변이체를 생산하였다.

---

## Perspective
SPARK-seq는 CRISPR 매개 유전적 교란, 단일세포 전사체학, 서열 기반 압타머 프로파일링을 딥러닝 프레임워크 SPARTA로 통합한 플랫폼이다. 저자들은 이 연구가 압타머 결합 특이성과 표적 특성을 대규모·시퀀싱 기반으로 해독하는 다중오믹스 틀인 "Aptomics"의 토대를 확립한다고 제안한다. 수백만 건의 압타머 결합 이벤트를 유전·전사 상태에 앵커링된 고차원 시퀀싱 데이터로 전환함으로써, 저풍부·구조 민감성 표적의 탐지 동적 범위를 확장하고 고특이성 압타머의 신속·확장 가능한 발굴과 합리적 최적화를 지원한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
