---
tags:
  - 2026-01
  - date/2026-01-27
  - presenter/SSY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
raw_data:
  self_deposited:
    - "NCBI SRA: SRA049159"
---

# Massively parallel functional dissection of mammalian enhancers in vivo

## Citation (NLM)
Patwardhan RP, Hiatt JB, Witten DM, Kim MJ, Smith RP, May D, et al. Massively parallel functional dissection of mammalian enhancers in vivo. Nat Biotechnol. 2012;30(3):265-270. doi:10.1038/nbt.2136

**DOI:** [https://doi.org/10.1038/nbt.2136](https://doi.org/10.1038/nbt.2136)

---

## Background
포유류 조절 요소의 유전적 변이가 갖는 기능적 결과는 잘 이해되지 않았다. 단백질 서열을 바꾸는 변이의 기능적 결과를 예측하는 방법은 다양하나, cis-조절 요소 변이의 기능적 효과를 추정하는 것은 여전히 어렵다. 조절 요소의 구조와 내부 문법(grammar)을 이해하는 것은 조절 활성의 기전적 기반 규명, 합성 조절 요소의 de novo 설계, 비암호화 DNA 변이의 기능적·표현형적 결과 예측에 필수적이다. 저자들의 이전 방법인 '합성 포화 돌연변이(synthetic saturation mutagenesis)'는 성공적이었으나 합성 비용, 조합 제한, 올리고 길이 한계(200–300 bp), 접근성, cell-free in vitro 어세이의 생물학적 맥락 결여 등의 한계가 있었다.

---

## Key Experiment Methods
1. **MPFD(massively parallel functional dissection)**: 각 인핸서를 polymerase cycling assembly(PCA)로 합성하여 야생형 대비 2–3% divergence를 갖는 100,000개 이상의 돌연변이 haplotype 라이브러리 생성.
2. **태그 연결**: 각 haplotype을 전사 카세트 내 고유 서열 태그와 연결.
3. **in vivo 어세이**: 각 인핸서 라이브러리를 마우스 간(liver)에 도입하고, 전사된 태그를 시퀀싱하여 개별 haplotype의 상대 활성을 대량 측정.
4. **효과 추정**: 선형 회귀(linear regression) 분석으로 가능한 모든 단일 뉴클레오타이드 변화의 효과를 재현성 있게 추정.
5. **대상 인핸서**: 간에서 활성인 세 포유류 인핸서 — ALDOB, ECR11, LTV1.

---

## Results
- 대부분의 돌연변이의 기능적 결과는 modest했다: 약 22%가 활성을 1.2배 초과, 약 3%가 2배 초과로 변화시켰다.
- 더 큰 효과를 보인 일부(전부는 아님) 위치는 정화 선택(purifying selection)의 증거를 보이거나 알려진 간 관련 전사인자 결합 부위와 공존했다.
- MPFD는 야생형 대비 모든 가능한 단일 뉴클레오타이드 치환이 여러 개별 haplotype에 존재하는 매우 복잡한 인핸서 haplotype 라이브러리를 생성했으며, 치환 효과에 대해 재현 가능한 추정치를 제공했다. 대부분의 공존 치환은 서로 독립적으로 활성에 영향을 미쳤다.

---

## Perspective
MPFD는 포유류 인핸서를 in vivo에서 단일 뉴클레오타이드 해상도로 해부할 수 있는 접근으로, 진화적 제약과 예측된 전사인자 결합 부위가 항상 실측 효과 크기와 일치하지는 않음을 보여 직접적 실험적 특성화의 중요성을 강조한다. 향후 추가 조직으로의 확장 및 다른 어세이 적용 가능성을 제시한다.

---

## Data Availability
- **자체 등록(self-deposited)**: 원시 시퀀싱 리드는 NCBI Short Read Archive에 accession **SRA049159**로 등록됨. 조사된 돌연변이 전체 목록과 효과 크기·P 값은 Supplementary Data로 제공.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
