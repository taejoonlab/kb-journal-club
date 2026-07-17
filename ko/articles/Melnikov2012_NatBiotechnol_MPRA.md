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
    - "GEO: GSE31982"
---

# Systematic dissection and optimization of inducible enhancers in human cells using a massively parallel reporter assay

## Citation (NLM)
Melnikov A, Murugan A, Zhang X, Tesileanu T, Wang L, Rogov P, et al. Systematic dissection and optimization of inducible enhancers in human cells using a massively parallel reporter assay. Nat Biotechnol. 2012;30(3):271-277. doi:10.1038/nbt.2137

**DOI:** [https://doi.org/10.1038/nbt.2137](https://doi.org/10.1038/nbt.2137)

---

## Background
전사 조절 요소가 DNA에 어떻게 암호화되는지에 대한 이해가 개선되면 유전 분석과 공학에 큰 도움이 된다. 진화 분석과 염색질 상태 매핑으로 인간 유전체 전반에서 수많은 조절 요소가 밝혀졌으나, 특정 요소가 왜 특정 세포 유형에서 활성인지 설명하거나 특정 돌연변이의 효과를 예측하는 것은 대체로 불가능했다. 또한 합성 조절 요소는 유전학·고처리량 스크리닝·유전자 치료에 유용하지만, 특히 포유류 시스템에서 이를 공학적으로 설계하는 능력은 제한적이었다(정향 진화 비현실적, 전통적 기능 어세이의 낮은 처리량).

---

## Key Experiment Methods
1. **MPRA(massively parallel reporter assay)**: 마이크로어레이로 수만 개의 올리고뉴클레오타이드를 합성하여 각 조절 요소 변이를 짧은 태그(tag)와 결합.
2. **리포터 구축물 라이브러리**: 각 플라스미드가 하나의 조절 요소, 불변 프로모터(선택적), 임의의 ORF, 식별 서열 태그를 포함하도록 제작.
3. **세포 트랜스펙션 및 판독**: 세포에 공동 트랜스펙션 후 활성 요소가 태그를 3' UTR에 포함하는 mRNA 전사를 유도. 리포터 mRNA와 플라스미드 풀의 태그를 시퀀싱·계수하고 비율을 취해 상대 활성 추정.
4. **적용 대상**: 두 유도성 인핸서 — 합성 cAMP 조절 인핸서(CRE, 'billboard' 구조)와 바이러스 유도성 인간 interferon-β(IFNB) 인핸서('enhanceosome' 구조)의 27,000개 이상 변이 비교.
5. **QSAM 학습**: MPRA 데이터로 유도·비유도 상태의 정량 서열-활성 모델(quantitative sequence-activity model, QSAM) 학습.

---

## Results
- MPRA 데이터는 두 인핸서 모두에서 기능적 전사인자 결합 부위의 지도를 단일 뉴클레오타이드 해상도로 정확하게 정의했다.
- 두 세포 상태(유도/비유도)의 QSAM을 결합하여, 유도 활성을 최대화하면서 기저 활성을 최소화하는 등 상충할 수 있는 목표를 최적화하는 인핸서 변이를 설계할 수 있음을 보였다.
- 이는 조절 요소의 체계적 해부뿐 아니라 목적 지향적 최적화(합성 요소 설계)가 가능함을 입증한다.

---

## Perspective
MPRA는 전사 조절 요소의 체계적 해부와 최적화를 가능하게 하는 고처리량 접근으로, 조절 코드를 "읽고 쓰는" 능력을 발전시킨다. DNA 합성 기술의 유연성 증대와 비용 감소는 이 접근의 확장을 촉진할 것으로 전망된다.

---

## Data Availability
- **자체 등록(self-deposited)**: 분석된 모든 서열 데이터는 NCBI GEO에 accession **GSE31982**로 등록됨.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
