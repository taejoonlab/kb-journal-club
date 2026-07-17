---
tags:
  - 2026-06
  - date/2026-06-15
  - presenter/CJW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  self_deposited:
    - "E-MTAB-16605 (ENA) — HeLa GΔP 세포 시스템 raw Nanopore 데이터"
    - "E-MTAB-16775 (ENA) — MEF R26 EYFP 세포 시스템 raw Nanopore 데이터"
    - "E-MTAB-16485 (ENA) — raw DNA-sequencing 데이터"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Site-specific DNA double-strand break induces local transcription in cis and protein expression

## Citation (NLM)
di Lillo A, Tavella S, Iannelli F, Crisafulli G, Gioia U, Trastus LA, Cabrini M, d'Adda di Fagagna F. Site-specific DNA double-strand break induces local transcription in cis and protein expression. Commun Biol. 2026. doi:10.1038/s42003-026-10230-y

**DOI:** [https://doi.org/10.1038/s42003-026-10230-y](https://doi.org/10.1038/s42003-026-10230-y)

---

## Background
DNA 손상 반응(DDR)은 DNA 이중가닥 절단(DSB)을 포함한 손상으로부터 유전체 무결성을 지키기 위해 세포가 활성화하는 복합적 경로 네트워크이다. 저자들을 포함한 여러 그룹은 이미 RNA polymerase II와 전사 개시 전 복합체(PIC) 구성요소가 노출된 DNA 말단으로 모집되어 완전히 기능하는 전사 장치를 조립하고, DDR 활성화에 필요한 손상 유도 긴 비암호화 RNA(dilncRNA)를 합성함을 보고하였다. 즉 DSB는 유전체 위치와 무관하게 기능적 프로모터로 작용할 수 있다.

그러나 프로모터가 없는 열린 해독틀(ORF) 상류에서 DSB가 생성되고 그 뒤에 폴리아데닐화 신호가 있는 경우, 이 DSB가 암호화 RNA의 전사를 유도하고 이후 단백질 산물로 번역될 수 있는지는 알려지지 않았다. 본 연구는 CRISPR/Cas9로 침묵 상태의 리포터 유전자 상류에 서열 특이적 DSB를 유발하여 이 가설을 검증한다.

---

## Key Experiment Methods
1. **HeLa GFPΔPromoter (GΔP) 세포 시스템 구축**: pLenti-CMV-MCS-GFP-SV-puro 플라스미드에서 inverse PCR로 enhancer/promoter를 제거하고 Cas9 인식용 AGG PAM 서열을 삽입, 프로모터 없는 EGFP ORF + poly(A) 구조를 HeLa 세포에 렌티바이러스로 도입(pool 및 clone 1).
2. **MEFs Rosa26 EYFP 시스템**: Rosa26 좌위에 상동재조합으로 단일 카피 삽입된 Lox-Stop-Lox EYFP 리포터(triple polyA로 침묵)를 사용, LTR 배경 전사가 없는 더 정교한 모델.
3. **CRISPR/Cas9 전달**: 렌티바이러스(lentiCRISPRv2, Cas9+sgRNA 동일 backbone)와 사전 조립된 RNP 복합체 전달 두 방식 사용. 음성대조군: scramble sgRNA(scr-C9), CCR5 표적 sgRNA(CCR5-C9), 촉매 불활성 dead Cas9(sg-dC9), mock.
4. **발현 검출**: 유세포 분석으로 단일세포 수준 EGFP/EYFP 형광 정량, RT-qPCR(random 및 oligo dT primer로 폴리아데닐화 확인), 면역형광 및 western blot.
5. **Oxford Nanopore direct cDNA sequencing (ONT)**: MinION/GridION으로 세포질 RNA를 서열분석, DSB 부위를 지나는 기존 LTR 유래 전사체를 계산적으로 제거 후 sg-C9/scr-C9 read 비율(log2)로 신생 전사 정량.
6. **유전체 안정성 검증**: R26 EYFP 좌위 PCR 및 high-depth DNA sequencing으로 indel/대규모 재배열 여부 및 minor-allele frequency 분석.

---

## Results
- HeLa GΔP clone 1에서 sg-C9 감염 4일째부터 최대 약 3.5%의 EGFP 양성 세포가 관찰된 반면, 모든 음성대조군은 배경 수준에 머물렀다(Cas9 발현 수준은 유사). 8일, 12일에도 sg-C9에서만 형광 유도가 지속되었다.
- 렌티바이러스 LTR 유래 배경 전사가 RT-qPCR 신호를 가렸으나, ONT direct cDNA sequencing으로 DSB 부위 근처에서 시작하는 read가 sg-C9에서 증가함을 확인. pool과 clone 모두 유사한 결과로, 삽입 위치와 무관함을 시사.
- MEFs R26 EYFP 시스템(단일 카피, LTR 없음, 배경 전사 20배 낮음)에서도 sg-C9에서만 4일째부터 EYFP 형광이 유도되어 8일째 평균 약 2.5% 양성에서 정점. RT-qPCR로 EYFP RNA 유도 및 oligo dT 기반 폴리아데닐화를 확인, ONT로 polyA 영역에서 시작하는 전사체 검출(scr-C9에는 read 없음).
- RNP 기반 일시적 DSB 유발에서도 형질주입 2일 후부터 EYFP 발현이 유도되어 12일까지 안정적으로 유지. EYFP+ 세포를 sorting 후 WB에서 EYFP 단백질 밴드 확인.
- R26 EYFP 좌위 PCR 및 high-depth sequencing 결과 유의한 구조 변형/대규모 재배열이 없었고, minor-allele frequency는 낮아(<6%) EYFP 발현을 기계적으로 설명할 수 없었다. 즉 DSB 자체가 유전체 재배열 없이 유전자 발현을 재활성화하기에 충분함.

---

## Perspective
세 가지 독립적 실험 모델에서 Cas9로 유발한 DSB가 침묵 리포터 유전자 상류에서 기능적 프로모터로 작용하여 암호화 RNA 전사와 단백질 번역을 유도함을 입증하였다. 이는 DNA 손상이 유전자 발현을 조절하는 추가 기전을 드러낸다. 저자들은 서열 특이적 DSB로 침묵된 종양 억제 유전자 재활성화, 유전질환 보상 유전자 발현 유도 등 치료적 가능성을 제시하며, 방사선 치료(RT) 유래 DSB가 신생항원(neoantigen) 생성을 통해 항종양 면역을 자극할 가능성도 논의한다.

한계 및 향후 과제: DSB를 가진 세포 중 일부만 형광을 보이는데, 이는 전사 활성이 강하지 않고 모든 전사체가 poly(A)까지 연장·수출·번역되지는 않기 때문이다. 또한 초기 DNA 손상이 복구된 후에도 전사가 유지되는 기전(KAP1, PARP 등에 의한 염색질 개방, 활성 염색질 표지의 후생유전적 흔적 가능성)은 규명이 필요하다.

---

## Data Availability
**Self-deposited (본 논문 생성 데이터):**
- E-MTAB-16605 (ENA) — HeLa GΔP 세포 시스템 raw Nanopore 데이터
- E-MTAB-16775 (ENA) — MEF R26 EYFP 세포 시스템 raw Nanopore 데이터
- E-MTAB-16485 (ENA) — raw DNA-sequencing 데이터

Uncropped/unedited blot·gel 이미지는 논문에 함께 제공됨.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
