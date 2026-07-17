---
tags:
  - 2026-04
  - date/2026-04-15
  - presenter/DW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-04.txt
raw_data:
  self_deposited:
    - "GEO: GSE278775, GSE278776, GSE278777"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Single-cell nascent transcription reveals sparse genome usage and plasticity

## Citation (NLM)
Ma S, Hong Y, Chen J, Xu J, Shen X. Single-cell nascent transcription reveals sparse genome usage and plasticity. Cell. 2025;188(24):6873-6891. doi:10.1016/j.cell.2025.09.003

**DOI:** [https://doi.org/10.1016/j.cell.2025.09.003](https://doi.org/10.1016/j.cell.2025.09.003)

---

## Background
고등 진핵생물에서는 하나의 유전체로부터 수백 가지 서로 다른 세포 유형이 만들어지며, 이 다양성은 코딩·조절 요소를 RNA로 전환하는 전사(transcription)에 의해 구동된다. 단백질 코딩 mRNA는 포유류 유전체의 약 2%에 불과하고, 나머지 비코딩 대다수는 방대한 비코딩 RNA(ncRNA)를 생성한다. 이들은 종종 발현량이 낮고 불안정하며 핵에 잔류한다. 개별 세포에서 전사는 본질적으로 확률적(stochastic)이며 이는 세포 운명 결정에 영향을 미치지만, 기술적 한계로 이러한 전사 변이성은 잘 규명되지 못했다. bulk RNA-seq는 집단 신호를 평균하고, 기존 scRNA-seq는 polyadenylated RNA에 의존하여 안정적 mRNA만 주로 검출하며, 기존 nascent RNA-seq는 긴 표지 시간(~2시간)으로 안정적 RNA에 편향되는 한계가 있었다.

---

## Key Experiment Methods
1. **scFLUENT-seq 개발**: single-cell full-length EU-labeled nascent RNA sequencing. 짧은 10분 대사 표지(5-EU)로 유전체 전반의 신생 전사를 포착하는 단일세포 nascent RNA 시퀀싱 방법.
2. **다양한 세포 유형 적용**: 비장 림프구부터 다능성 줄기세포까지.
3. **전사 동역학 분석**: mRNA와 근위(proximal)·원위(distal) ncRNA의 전사 kinetics와 조절 비교.
4. **염색질 구획 분석**: intergenic/heterochromatin 유래 전사의 확률성 평가.
5. **RNA 합성-분해 커플링 분석**: 단일세포 수준에서 mRNA 전사와 붕괴의 조율(coordination) 평가.

---

## Results
- 개별 세포는 유전체의 오직 약 0.02%~3.1%만 전사했으며(bulk에서는 >80%), 이는 제한적 유전체 참여(genome engagement)와 세포 유형·세포 간 심대한 이질성을 드러냈다.
- Intergenic 전사, 특히 heterochromatin 유래 전사가 광범위하고 확률적으로 일어났다.
- Promoter 연관 antisense 전사와 genic 전사는 같은 세포에서 거의 동시에 일어나지 않았다.
- 근위 intergenic 전사는 gene readthrough와 독립적 개시를 모두 포함한 반면, 원위 intergenic 전사는 인접 유전자와 대체로 독립적이며 전사 다양성 증가(세포 가소성의 특징)와 상관되었다.
- bulk에서는 전체 RNA 합성과 turnover가 결합되어 있으나, 개별 세포에서 mRNA 전사와 분해는 잘 조율되지 않아 노이즈 완충(noise-buffering) 기전을 시사했다.
- mRNA/ncRNA 전사 다양성은 세포 운명 결정(fate commitment)에 앞서 나타나 세포 가소성을 신호했다.

---

## Perspective
scFLUENT-seq는 단 10분의 대사 표지로 유전체 전반의 신생 전사를 민감하게 포착하여, 기존 방법이 놓치던 저발현·단수명 및 비코딩 전사체의 단일세포 동역학을 밝혔다. 이 연구는 개별 세포가 유전체의 극히 일부만 사용한다는 "sparse genome usage" 개념을 제시하고, 코딩·비코딩 전사 다양성이 단일세포 이질성과 상태 전이(state transition)의 기저를 이룸을 보여준다.

---

## Data Availability
**Self-deposited:**
- Sequencing 데이터: GEO accession **GSE278775**, **GSE278776**, **GSE278777**.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
