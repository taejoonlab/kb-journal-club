---
tags:
  - 2026-04
  - date/2026-04-15
  - presenter/AH
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-04.txt
raw_data:
  self_deposited:
    - "European Genome-Phenome Archive (EGA): EGAS00001000860, EGAS00001000515, EGAS00001000603"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# High burden and pervasive positive selection of somatic mutations in normal human skin

## Citation (NLM)
Martincorena I, Roshan A, Gerstung M, Ellis P, Van Loo P, McLaren S, Wedge DC, Fullam A, Alexandrov LB, Tubio JM, Stebbings L, Menzies A, Widaa S, Stratton MR, Jones PH, Campbell PJ. High burden and pervasive positive selection of somatic mutations in normal human skin. Science. 2015;348(6237):880-886. doi:10.1126/science.aaa6806

**DOI:** [https://doi.org/10.1126/science.aaa6806](https://doi.org/10.1126/science.aaa6806)

---

## Background
정상 세포에서 체세포 돌연변이가 어떻게 축적되는지는 암 발생을 이해하는 데 핵심이지만 잘 알려져 있지 않았다. 종양 진화의 표준 모델은 암 유전자에 driver 돌연변이가 축적되어 점차 무질서한 클론의 팽창이 일어난다고 본다. 이 모델의 핵심 전제는 형질전환 이전에 정상 세포에 무작위 분포한 체세포 돌연변이가 축적된다는 것이나, 정상 조직의 다클론성(polyclonal) 구성 때문에 이를 직접 관찰하기는 어려웠다. 정상 세포의 돌연변이 부하, 작동하는 돌연변이 과정, 클론 간 양성 선택의 정도, 최초 driver 돌연변이가 유발하는 클론 팽창 패턴 등이 미해결 과제로 남아 있었다. 저자들은 햇빛에 노출된 정상 피부(안검 표피)에 초점을 맞춰 이를 규명하고자 했다.

---

## Key Experiment Methods
1. **초심층 시퀀싱(ultradeep sequencing)**: 정상 피부 소형 생검(0.79~4.71 mm²)에서 74개 암 관련 유전자의 coding exon을 평균 유효 커버리지 500×로 시퀀싱.
2. **시료**: bilateral blepharoplasty를 받은 4명(여 3, 남 1, 55~73세)의 햇빛 노출 안검 표피 234개 생검.
3. **전장 유전체 시퀀싱(WGS)**: 우세 클론이 발견된 한 생검에 대해 ~147× 깊이로 수행.
4. **변이 검출 알고리즘**: 염기별 배경 시퀀싱 오류 모델을 구축하여 1% 정도로 낮은 세포 분율의 subclonal 변이 검출.
5. **선택 분석**: 문맥 의존적 돌연변이 스펙트럼을 반영한 dN/dS 모델로 각 유전자의 양성 선택 및 driver 돌연변이 수 정량.

---

## Results
- 234개 생검에서 총 3,760개 체세포 돌연변이를 식별했으며, 돌연변이 부하는 세포당 megabase당 평균 2~6개로 많은 암과 유사했다.
- 돌연변이 패턴은 자외선(UV) 노출의 특징적 시그니처(특히 pyrimidine 뒤의 C>T, CC>TT 이중치환)를 보였고, 비전사 가닥에서 더 빈번하여 전사 연계 복구(transcription-coupled repair)와 일치했다.
- 정상 피부에서도 여러 암 유전자가 강한 양성 선택 하에 있었으며, 6개 유전자가 단백질 변경 치환의 유의한 초과를 보였다(NOTCH1이 가장 빈번히 돌연변이됨). 이는 대부분의 피부 편평세포암 주요 driver를 포함한다.
- 양성 선택된 돌연변이는 정상 피부 세포의 18~32%에서 발견되었고, cm²당 약 140개 driver 돌연변이 밀도에 해당했다.
- 즉, 노화된 햇빛 노출 피부는 수천 개의 진화하는 클론의 patchwork이며, 4분의 1 이상의 세포가 암 유발 돌연변이를 지니면서도 표피의 생리적 기능을 유지한다.

---

## Perspective
이 연구는 생리적으로 정상인 조직에서도 암 유발 돌연변이의 양성 선택과 클론 팽창이 광범위하게 진행됨을 직접 보여준다. 이는 종양 진화의 초기 단계에 대한 이해를 재정립하며, "정상" 조직과 암 사이 경계에 대한 근본적 질문을 제기한다. 개인 간 driver 지형과 유전자별 클론 팽창 크기의 변이도 관찰되었다.

---

## Data Availability
**Self-deposited:**
- 시퀀싱 데이터: European Genome-Phenome Archive (EGA) accession **EGAS00001000860**, **EGAS00001000515**, **EGAS00001000603**.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
