---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/TY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  - repository: GEO
    accession: GSE326801
    type: bulk RNA-seq (injured spinal cord tissue; fastq + quantified gene counts)
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Astrocyte-microglia crosstalk via CSF1 and IFN-β promotes central nervous system repair

## Citation (NLM)
Cao T, Hemati-Gourabi M, Liu Y, Mills AE, Baur L, Rice EP, Klippel T, Yan Y, Xu X, Fenske WK, Jiang JX, Chen M. Astrocyte-microglia crosstalk via CSF1 and IFN-β promotes central nervous system repair. Cell Rep. 2026;45(6):117418. doi:10.1016/j.celrep.2026.117418

**DOI:** [https://doi.org/10.1016/j.celrep.2026.117418](https://doi.org/10.1016/j.celrep.2026.117418)

---

## Background
거의 모든 형태의 중추신경계(CNS) 병리는 조직학적·신경학적 결과를 좌우하는 신경교세포(glial) 반응을 동반한다. 성상세포(astrocyte)와 미세아교세포(microglia)는 국소 CNS 손상에 독립적으로 빠르게 반응해 조직 손상을 제한한다고 알려져 있으나, 주로 미세아교세포 제거 연구에서 두 세포 간 기능적 상호작용이 시사되었을 뿐, 손상 미세환경을 형성하는 두 세포의 작용을 조율하는 기전은 불완전하게 이해되어 있다. 저자들은 국소 척수손상(spinal cord injury, SCI) 모델에서 성상세포-미세아교세포 crosstalk의 분자 신호를 규명하고자 했다.

---

## Key Experiment Methods
1. **국소 척수손상 모델**: 성체 마우스 흉수 T8 완전 압좌(complete crush) 손상. 유전자 발현을 naive, 7 dpi, 60 dpi에서 RT-qPCR로 측정.
2. **세포 특이적 유전자 결손**: tamoxifen 유도성 성상세포 표적 CSF1 결손(GFAP-CreERT2; CSF1f/f, "Astro-CSF1-KO"). Astro-IFNAR1-KO는 AAV-PHP.eB-GFAP-Cre를 Ifnar1f/f 마우스에 정맥 주입.
3. **면역형광 및 세포 정량**: GFAP(성상세포), IBA1(미세아교세포), SOX9(성상세포 핵), EdU(증식), NF200(축삭), CD45로 병변 경계 세포 수·증식·병변 크기 분석. ACSA2 microbead로 성상세포 분리.
4. **유세포 분석(flow cytometry)**: CD45/CD11b/Ly6G/ACSA2로 미세아교세포·대식세포·성상세포 구분 및 증식 분석.
5. **Bulk RNA 시퀀싱**: 4개 실험군(naive/SCI × control/KO) 손상 척수 조직에서 sPLS-DA, 차등발현유전자(DEG), GO-BP 경로 분석.
6. **운동 기능 평가**: Basso mouse scale(BMS)과 수평 사다리(horizontal ladder)로 8주간 회복 평가.
7. **IFN-β 리포터 및 구제 실험**: Ifnb1-EYFP knockin 리포터로 IFN-β 생산 세포 위치 확인, 재조합 마우스 IFN-β 단백질 투여로 성상세포 소실 구제 시험.

---

## Results
- 손상은 병변 진원지에서 Csf1 전사를 7 dpi에 2배 증가시켰고 60 dpi까지 지속되었다. 면역형광과 ACSA2 분리 성상세포에서 병변 경계 성상세포가 CSF1을 전사·단백질 수준 모두 강하게 상향조절함을 확인(분리 성상세포에서 3배 이상 증가).
- Astro-CSF1-KO 마우스는 병변 주변 IBA1+ 미세아교세포 수 40% 감소, 증식(EdU+IBA1+) 28% 감소를 보였다. 예상외로 SOX9+ 성상세포 수도 36% 감소하고 증식 성상세포는 50% 이상 감소해, **성상세포-미세아교세포 간 양성 피드백** 조절을 드러냈다. 재조합 CSF1은 일차 성상세포 증식에 직접 효과가 없어, 성상세포 소실은 미세아교세포 유래 생존 신호 상실에 기인함을 시사.
- Astro-CSF1-KO는 운동 회복(BMS·수평 사다리) 저하, 병변 진원지 축삭 밀도 약 50% 감소, 병변 크기 31% 증가로 창상 폐쇄 결함을 보였다.
- Bulk RNA-seq에서 손상은 주로 유전자 상향조절을, 성상세포 Csf1 결손은 주로 하향조절을 유발했다. 손상으로 상향·Csf1 결손으로 하향되는 22개 생물학적 과정 중 **"response to IFN-β"**가 최상위 경로로 확인. IFN-β 반응 유전자 35개 중 23개(66%)가 KO에서 손상 유도가 감소했고, 창상 치유(wound healing) 유전자도 55%가 하향조절되었다.
- Ifnb1-EYFP 리포터에서 손상 척수의 IFN-β는 병변 경계부터 원위 보존 조직까지 IBA1+ 미세아교세포가 생산했으며(GFAP+ 성상세포 아님), 병변 경계 성상세포는 IFN-β 수용체 아단위(Ifnar1, Ifnar2)를 상향조절했다. Astro-CSF1-KO에서 IFN-β+ 미세아교세포는 약 50% 감소(주로 미세아교세포 자체 소실 때문).
- 외인성 IFN-β 투여는 Astro-CSF1-KO의 성상세포 소실을 대조군 수준으로 구제했으나 미세아교세포 소실이나 창상 폐쇄·운동 회복은 구제하지 못했다(성상세포 CSF1 결핍 때문으로 추정).
- Astro-IFNAR1-KO는 SOX9+ 성상세포 2배 이상 감소, GFAP 밀도 40% 감소, IBA1 밀도 2배 감소, 창상 폐쇄 손상, 자발적 운동 회복 결여를 보여, **성상세포 IFN 신호가 신경 복구에 필수적**임을 직접 입증했다.

---

## Perspective
이 연구는 병변 경계 성상세포가 미세아교세포 증식과 IFN-β 생산에 필요한 CSF1의 세포 공급원이며, 미세아교세포 유래 IFN-β가 다시 성상세포 생존을 지지하는 **CSF1–IFN-β 양성 피드백 crosstalk**을 규명했다. Csf1 또는 Ifnar1을 성상세포에서 결손시키면 경계 형성 성상세포·미세아교세포 소실, 창상 폐쇄 손상, 운동 결함 악화가 나타나 이 crosstalk의 조직 보호적 기능을 보였다. CSF1R 억제 위주였던 기존 연구와 달리 성상세포 표적 결손을 활용해 세포 간 통신의 방향성을 규명한 점에서, 성상세포-미세아교세포 통신의 기초 생물학과 신경 복구의 치료 표적으로서의 잠재력에 통찰을 제공한다. 다만 IFN-β 단독 투여가 완전한 기능 회복을 이루지 못한 점은 CSF1의 상위 역할을 강조한다.

---

## Data Availability
- **자가 등록(self-deposited)**: Bulk 조직 RNA-seq의 fastq 파일과 정량화된 유전자 카운트가 GEO(Gene Expression Omnibus)에 **GSE326801**로 공개.
- 공개 소프트웨어/알고리즘은 key resources table에 참조. 재분석에 필요한 추가 정보는 lead contact에 요청.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
