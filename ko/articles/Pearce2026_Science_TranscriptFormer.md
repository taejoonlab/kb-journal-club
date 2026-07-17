---
tags:
  - 2026-05
  - date/2026-05-11
  - presenter/TY
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# TranscriptFormer: A generative cell atlas across 1.5 billion years of evolution

## Citation (NLM)
Pearce JD, Simmonds SE, Mahmoudabadi G, Krishnan L, Palla G, Istrate AM, et al. TranscriptFormer: a generative cell atlas across 1.5 billion years of evolution. Science. 2026. doi:10.1126/science.aec8514

**DOI:** [https://doi.org/10.1126/science.aec8514](https://doi.org/10.1126/science.aec8514)

---

## Background
세포별 유전자 발현의 다양성은 단세포 생물의 환경 반응부터 복잡한 조직·기관 형성, 종간 진화적 혁신에 이르기까지 생물학적 복잡성을 이끈다. 수억 개 세포에 이르는 단일세포 전사체 데이터가 폭발적으로 증가했으나, 종 경계를 넘는 데이터 비교·해석은 여전히 어렵다. 기존 대규모 코퍼스 분석은 직교유전자(ortholog) 집합에 의존하는데, 원연종(distantly related species)은 공유 ortholog가 적어 비교 분석 범위가 제한된다. 또한 대부분의 단일세포 파운데이션 모델은 생성형(generative)이 아니거나 zero-shot 예측용으로 설계되지 않아 태스크별 미세조정이 필요하고 대개 인간 데이터에 국한된다.

---

## Key Experiment Methods
1. **TranscriptFormer**: 12개 종, 15.3억 년(1.53 billion years) 진화 역사를 아우르는 최대 1억 1,200만(112 million) 세포로 학습된 생성형 대규모 단일세포 파운데이션 모델 계열.
2. 유전자와 전사체 헤드를 결합한 트랜스포머 구조, 발현 인식(expression-aware) 다중헤드 self-attention, 인과적 마스킹(causal masking), 전사체 수준 변이를 위한 count likelihood.
3. ESM-2 단백질 서열 임베딩 통합으로 종 독립적(species-agnostic) 공유 임베딩 공간에 유전자 매핑.
4. 세 버전 학습: TF-Metazoa(12종 전체), TF-Exemplar(인간+4개 모델생물), TF-Sapiens(인간 전용).
5. 척추동물·무척추동물·진균·원생생물을 포함한 12종 데이터로 out-of-distribution 및 zero-shot 예측 평가.

---

## Results
- TranscriptFormer는 6억 8,500만 년 이상 분기된 종에서도 세포 유형 분류에서 최첨단 성능을 달성했고, 인간 세포에서 zero-shot 질병 상태 식별을 수행했다.
- 발달 궤적, 계통발생 관계, 세포 계층 구조가 명시적 학습 없이도 모델 표현에서 자연스럽게 창발(emerge)했다.
- 종 경계를 넘어 일반화되는 세포·유전자 표현을 학습하면서도 종 특이적 생물학을 보존했다.

---

## Perspective
이 연구는 정량적 단일세포 분석과 비교 세포생물학을 위한 강력한 프레임워크를 확립하며, 세포 조직화의 보편적 원리가 생명의 나무 전반에 걸쳐 학습·예측될 수 있음을 보여준다. 저자들은 이를 생물학적 탐구를 위한 "가상 기기(virtual instruments)"로 제시한다.

---

## Data Availability
자체 생산한 신규 데이터 accession은 보고되지 않았으며, 학습·평가에 사용된 데이터는 재사용(공개) 데이터셋이다.

**재사용/인용 데이터셋 (일부):**
- CZ CELLxGENE (data S1의 dataset ID), GEO **GSE247719** (사전학습 human/mouse)
- *C. elegans* (GSE126954, GSE229022, GSE98561), *Danio rerio* (GSE202639, Zebrahub; 평가: GSE234216, GSE130487), *Gallus gallus* (GSE181577), *Lytechinus variegatus* (GSE184538), *Saccharomyces cerevisiae* (GSE125162), *Spongilla lacustris* (GSE134912), *Xenopus laevis* (GSE195790), *Xenopus tropicalis* (GSE113074)
- *Petromyzon marinus* (E-MTAB-11087), *Stylophora pistillata* (GSE166901), spermatogenesis 데이터셋(E-MTAB-11063~11073), innate immune response (E-MTAB-6773)
- 코드/모델: GitHub(czi-ai/transcriptformer), CZI virtual cells platform, Zenodo 아카이브

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
