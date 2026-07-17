---
tags:
  - 2026-06
  - date/2026-06-15
  - presenter/DW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  - "SRA/BioProject: PRJNA989530"
  - "SRA/BioProject: PRJNA1302562"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Sex-specific functional evolution of Dmrt1 in African clawed frogs (Xenopus), and the importance of genetic tipping points in developmental biology

## Citation (NLM)
Kukoly LM, Porter SR, Jordan DC, Murphy HA, Knytl M, Shaidani N, et al. Sex-specific functional evolution of Dmrt1 in African clawed frogs (Xenopus), and the importance of genetic tipping points in developmental biology. PLoS Genet. 2026;22(1):e1011992. doi:10.1371/journal.pgen.1011992

**DOI:** [https://doi.org/10.1371/journal.pgen.1011992](https://doi.org/10.1371/journal.pgen.1011992)

---

## Background
전사인자 *dmrt1* (doublesex and mab-3 related transcription factor 1)은 후생동물 성분화의 핵심 조절자로, 여러 계통에서 독립적으로 성결정 "트리거"가 되었다. 사배체 아프리카발톱개구리 *Xenopus laevis*에서는 *dmrt1.S* 상동유전자(homeolog)의 부분 중복으로 새로 생겨난 *dm-w*가 암컷 결정 유전자로 작동한다. *X. laevis*는 약 2천만 년 전 이질사배체화(allotetraploidization)로 두 개의 *dmrt1* 상동유전자(*dmrt1.L*, *dmrt1.S*)를 갖게 되었는데, 이들 상동유전자가 중복 이후 어떤 기능적 운명(신기능화·아기능화·위유전자화)을 겪었는지, 그리고 성별에 따라 그 기능이 어떻게 달라졌는지는 불분명했다. 저자들은 *dmrt1*의 기능이 *Xenopus* 종 간에 어떻게 진화했는지 규명하고자 했다.

---

## Key Experiment Methods
1. **CRISPR/Cas9 knockout 계통 제작**: *X. laevis*의 두 상동유전자(*dmrt1.L*, *dmrt1.S*)와 이배체 근연종 *X. tropicalis*의 *dmrt1* 오솔로그 각각에 대해 코딩 영역 초기(10~26번째 코돈)에 frameshift 결실/삽입을 도입해 조기 종결코돈을 유발하는 null 돌연변이를 만들었다.
2. **성 표현형·번식력 평가**: 이형접합/동형접합 null 개체의 성 표현형, 성역전 여부(암컷 특이 유전자 *dm-w* PCR로 유전적 성 확인), 번식력(교배 실험)을 분석했다.
3. **생식샘 조직학**: 야생형과 knockout의 정소(정세관, Sertoli/Leydig 유사세포, 정자세포)와 난소/난관을 해부·조직학적으로 관찰하고, 정자 밀도를 정량하고 주사전자현미경(SEM)으로 정자 형태(머리 길이)를 측정했다.
4. **전사체 분석**: 성분화가 유발되는 올챙이 stage 50의 중신/생식샘(mesonephros/gonad) 복합조직에서 bulk RNA-seq을 수행하고, 동일 수조에서 자란 F2 동기(야생형 vs 동형접합 null) 간 차등발현유전자를 두 가지 분석법으로 비교했다. 야생형의 성편향 전사체 및 90개 성관련 유전자 발현과 교차 분석했다.

---

## Results
- **성역전 없음**: *X. laevis*에서 동형접합 null은 어느 성에서도 성역전을 일으키지 않았다. 유전적 성과 표현형 성이 일치했다.
- **암컷에서의 기능(아기능화)**: *dmrt1.L* 동형접합 null *X. laevis* 암컷과 *X. tropicalis* *dmrt1* null 암컷은 난자를 전혀 만들지 못하고 불임이었다(난관은 존재). 반면 *dmrt1.S* null 암컷은 정상적으로 번식 가능했다. 즉 조상형 *dmrt1*의 암컷 번식·난자형성 필수 기능이 사배체화 후 *dmrt1.S*에서는 상실(아기능화)되었다.
- **수컷에서의 기능(신기능화)**: *dmrt1.L* null 수컷은 성숙 정자가 거의 없고(야생형 대비 ~842배 적음) 정자 머리가 유의하게 짧으며(Cohen's d = 2.55) 불임이었다. 반면 *dmrt1.S* null 수컷은 정자 수·조직학이 정상이고 번식 가능했다. 즉 수컷 번식 필수성은 조상형에는 없었으나 사배체화 후 *dmrt1.L*에서 새로 획득(신기능화)되었다.
- **전사체**: 가장 뚜렷한 전사체 교란은 **수컷 *dmrt1.S* knockout**과 **암컷 *dmrt1.L* knockout**에서 관찰되었다. 차등발현 유전자 중 야생형 성편향 전사체와 겹치는 비율은 낮아, 단순한 여성화/남성화라기보다 성 특이적 조절 교란임을 시사했다. GO 분석에서 수컷 *dmrt1.S* knockout은 GABA 생합성·미토콘드리아 기능, 암컷 *dmrt1.L* knockout은 스테롤/지방산 대사 관련 유전자가 두드러졌다.
- **종합**: *X. laevis*에서 성분화는 이제 양성 모두에서 없어도 되는(dispensable) 유전자 *dmrt1.S*의 성 특이적 중복산물(*dm-w*)에 의해 조율되는 새로운 상태로 "티핑 포인트"를 넘어섰다.

---

## Perspective
이 연구는 유전자 중복 이후 상동유전자의 기능이 **성별에 따라 정반대 방향(암컷에서는 상실, 수컷에서는 획득)** 으로 진화할 수 있음을 실험적으로 보여준 드문 사례다. 특히 *dmrt1*이 대개 수컷 관련 기능과 연결되던 통념과 달리, 조상형 *dmrt1*이 암컷 번식·난자형성에 필수적이었다는 첫 사례를 제시한다. *dm-w*가 양성 모두에서 비필수적인 *dmrt1.S*로부터 파생되어 암컷 결정자가 되었다는 점은, 성결정 시스템이 "발달적 티핑 포인트"를 통해 급격히 재편될 수 있다는 개념을 뒷받침한다. 한계로는 *X. tropicalis*의 표본 수가 적어 일부 결론(수컷 번식력 등)이 잠정적이라는 점이 있다. 향후 다른 *Xenopus* 종으로 확장하면 성결정 트리거 진화의 일반 원리를 더 정교하게 규명할 수 있을 것이다.

---

## Data Availability
- **자가 기탁 (self-deposited):** RNA-seq 데이터가 NCBI SRA에 기탁됨 — BioProject **PRJNA989530**, **PRJNA1302562**.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
