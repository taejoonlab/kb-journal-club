---
tags:
  - 2026-01
  - date/2026-01-06
  - presenter/SSY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-01.txt
raw_data:
  - "SRA BioProject PRJNA874842 (next-generation sequencing data)"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Modular, programmable RNA sensing using ADAR editing in living cells

## Citation (NLM)
Kaseniit KE, Katz N, Kolber NS, et al. Modular, programmable RNA sensing using ADAR editing in living cells. Nat Biotechnol. 2023;41(4):482-487. doi:10.1038/s41587-022-01493-x

**DOI:** [https://doi.org/10.1038/s41587-022-01493-x](https://doi.org/10.1038/s41587-022-01493-x)

---

## Background
단일세포 전사체 정보가 늘어나면서 RNA 시그니처는 살아있는 세포를 표적화하는 유망한 기반이 되고 있다. 그러나 세포의 RNA 프로파일에 기반해 세포를 표적화하는 것은 여전히 어렵다. 기존 RNA 감지 기술은 마이크로RNA에 국한되거나, 리보자임·가이드 RNA·IRES 등 기능적 RNA 구조에 대한 세심한 설계가 필요했다. 저자들은 세포의 자연적 dsRNA 편집 반응(ADAR)을 역이용하여 새로운 RNA 센서를 구축하고자 하였다.

---

## Key Experiment Methods
1. RADAR(RNA sensing using ADAR) 센서 설계: 마커 CDS + 표적 RNA(trigger)에 상보적인 센서 서열(중앙 UAG 종결코돈에 C:A 미스매치) + 출력 CDS, 그리고 2A 자가절단 서열로 구성.
2. Trigger RNA와 결합해 dsRNA 형성 시 ADAR이 UAG의 A를 I(이노신)로 편집하여 하류 출력 CDS의 번역을 활성화하는 원리.
3. HEK293 세포에서 프로모터(SFFV 등)·2A 서열 최적화로 baseline 출력 최소화 및 dynamic range 개선.
4. 인간·마우스 전사체와의 호환성 분석, AND 논리 회로 구현, 점돌연변이·융합 등 질병 관련 서열 변이 구별 검증.

---

## Results
- RADAR 센서는 모듈형·프로그래밍 가능하며, 합성 trigger-sensor 쌍으로 개념 증명을 완료하였다.
- 인간 유전자의 57%, 마우스 유전자의 73%가 최소 하나의 3′ UTR 변이에 대한 90-bp trigger 후보를 보유하였다.
- 출력 수준과 dynamic range를 높이는 전략을 확인하였고, 컴팩트한 AND 논리 연산이 가능하였다.
- 전사체 수준뿐 아니라 점돌연변이·융합 같은 질병 관련 서열 변이를 구별하였으며, 다양한 생물종에서 작동할 잠재력을 가진 자기완결형(self-contained) 시스템임을 입증하였다.

---

## Perspective
RADAR는 세포의 내재적 ADAR 편집 반응을 활용하는 모듈형·프로그래밍 가능 RNA 센서로, 특정 세포 유형/상태의 연구와 치료적 개입(예: 암·자가면역 질환 세포의 표적 제거)에 폭넓게 응용될 수 있다. 인간 환자나 비모델 생물에서도 작동할 수 있는 자기완결형 설계가 강점이다. 향후 baseline 원인(잠재적 cryptic splicing) 규명과 다양한 생체 내 환경에서의 검증이 과제로 남는다.

---

## Data Availability
**Self-deposited:**
- SRA BioProject PRJNA874842 — 차세대 시퀀싱 데이터.
- 플라스미드 및 플라스미드 맵은 Addgene에 기탁.
- 사전 생성된 센서 설계: Figshare (마우스 유전자 doi:10.6084/m9.figshare.20740009, 인간 유전자 doi:10.6084/m9.figshare.20740006).

**Reused/reference:** 참조 유전체 GRCm39 및 GRCh38(hg38) 사용. Raw flow cytometry 데이터는 교신저자 요청 시 제공.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
