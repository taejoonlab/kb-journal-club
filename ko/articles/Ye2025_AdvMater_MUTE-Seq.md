---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/CJW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  self_deposited:
    - "PRJNA1023721 (NCBI SRA) — 본 연구 시퀀싱 데이터"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# MUTE-Seq: An Ultrasensitive Method for Detecting Low-Frequency Mutations in cfDNA With Engineered Advanced-Fidelity FnCas9

## Citation (NLM)
Ye S, Kim JS, Kim M, Kim KY, Won YH, Park T, An S, Jeong H, Chung HJ, Lee IS, Kang MH, Kang CY, Kim MY, Chung JH, Gim JA, Hwang W, Kim Y, Kim SC, Lee S, Hur JK, Hur JW. MUTE-Seq: an ultrasensitive method for detecting low-frequency mutations in cfDNA with engineered advanced-fidelity FnCas9. Adv Mater. 2025;37(47):e05208. doi:10.1002/adma.202505208

**DOI:** [https://doi.org/10.1002/adma.202505208](https://doi.org/10.1002/adma.202505208)

---

## Background
세포유리 DNA(cfDNA)는 세포에서 순환계로 방출되는 고도로 단편화된 DNA이며, 이 중 종양세포 유래분획을 순환 종양 DNA(ctDNA)라 한다. 초기 암에서는 ctDNA가 전체 cfDNA의 0.01%까지 극미량일 수 있어 검출이 매우 어렵다. 기존 NGS는 0.1% 미만의 ctDNA를 안정적으로 검출하지 못하는 민감도 한계를 갖는다.

CRISPR 기반 ctDNA 농축법(CARM, DASH, CUT-PCR 등)은 야생형(major) 대립유전자를 제거하여 소수 변이(minor) 대립유전자를 농축하지만, 기존 CRISPR 시스템은 sgRNA 표적 서열 내 단일염기 불일치를 효과적으로 구별하지 못해 적용 서열이 제한된다. 저자들은 sgRNA 표적의 모든 위치에서 단일염기 불일치를 구별할 수 있는 고정밀 Cas9를 개발하여 이 한계를 극복하고자 하였다.

---

## Key Experiment Methods
1. **Cas9 변이체 정밀도 비교**: KRAS 표적에 20개 위치별 단일염기 불일치 sgRNA로 SpCas9-WT, SpCas9-HF1/HF4, eSpCas9(1.0/1.1), FnCas9-WT의 in vitro 절단 효율 비교.
2. **FnCas9 단백질 공학**: FnCas9(PDB 5B2O) 구조 분석으로 표적/비표적 가닥 인산 골격과 상호작용하는 잔기를 alanine으로 치환한 49개 단일치환 변이체 제작·평가. 특이성 점수 상위 11개 중 K1189A·R1241A가 최고 정밀도.
3. **FnCas9-AF2 최적화**: 조합적 alanine 치환으로 FnCas9-AF1(K1189A/R1241A)과 FnCas9-AF2(R785A/K1189A/R1241A) 도출. KRAS·NRAS 표적의 60개 단일염기 불일치 sgRNA로 특이성 검증.
4. **임상 변이 표적 검증**: EGFR L858R/T790M/C797S, KRAS G12D, MET exon14 skipping, EGFR exon19 deletion 등 SNV·indel에 대한 야생형/변이 DNA 선택적 절단 평가.
5. **Genome-wide off-target 분석**: Digenome-seq 및 multiplex Digenome-seq으로 SpCas9·FnCas9 변이체의 off-target 부위 비교.
6. **MUTE-Seq 개발 및 임상 적용**: FnCas9-AF2로 야생형 대립유전자를 in vitro 제거 후 Sanger·NGS 분석. AML 환자 골수(MRD 모니터링, NRAS 변이), NSCLC·췌장암 환자 cfDNA에 다중화(multiplexed) 적용. cfDNA 참조물질로 검출한계(LOD) 측정.

---

## Results
- FnCas9-WT는 SpCas9 및 고정밀 변이체보다 단일염기 불일치를 잘 구별하는 경향. 단백질 공학으로 도출한 FnCas9-AF2(R785A/K1189A/R1241A)는 KRAS·NRAS 두 표적 모두에서 모든 불일치 위치·유형에 대해 절단이 현저히 감소하면서 on-target 활성은 유지.
- 임상 변이 표적에서 FnCas9-AF2는 야생형 DNA를 평균 96.84% 절단하되 변이 DNA는 평균 0.21%만 절단하여 단일염기 정밀도를 입증.
- **Off-target**: Digenome-seq에서 SpCas9-WT 654개, FnCas9-WT 77개, eSpCas9(1.1) 37개, SpCas9-HF4 13개, FnCas9-AF1 1개인 반면 FnCas9-AF2는 검출 가능한 off-target 0개. 5개 좌위 multiplex 분석에서도 SpCas9-HF4 383개 대비 FnCas9-AF2는 6개.
- **MUTE-Seq (AML)**: AML 환자 8명 골수에서 야생형 제거 후 NRAS 변이의 VAF가 유의하게 상승(Sanger/NGS 일치 R²=0.958). 0.25–2.5% 혼합 샘플에서 VAF가 크게 증폭(예: 0.25%→11.1%)되어 Sanger 검출한계 향상(R²=0.977).
- **다중화 MUTE-Seq**: EGFR exon19 deletion 평균 23.5배, BRAF V600E 평균 19.2배 VAF 상승. cfDNA 참조물질에서 1%·0.1% 샘플에 대해 각각 34.2·66.2배 증폭. LOD95는 5 ng 입력 0.15%, 50 ng 입력 0.034%(약 0.005% VAF, 수십 ppm 수준)로 Poisson 이론값과 근접.
- **임상 적용(NSCLC·췌장암)**: NSCLC 10명 cfDNA에서 EGFR 변이 민감도 90.9%(대조군 54.5%), 특이도 94.7%, AUC 0.96(대조군 0.72), stage I에서 100% 조직-혈장 일치. 췌장암 20명(17명 조기)에서 조직 검출 변이 29개 중 24개를 cfDNA에서 검출(민감도 82.8%, 특이도 100%).

---

## Perspective
저자들은 sgRNA 표적의 모든 20개 위치에서 단일염기 변이를 구별하는 초정밀 FnCas9-AF2를 개발하고, 이를 활용해 시퀀싱 전 야생형 대립유전자를 제거하는 noise-cancelling 농축법 MUTE-Seq를 제시하였다. MUTE-Seq는 ultra-deep sequencing이나 UMI 없이도 좌위당 수십 ppm(~0.005% VAF) 수준의 검출한계를 달성하여 시퀀싱 비용을 크게 낮춘다. 다중화가 가능하여 단일 액체생검으로 다중 암 관련 변이를 동시 검출할 수 있고, 특히 조기 NSCLC·췌장암에서 민감한 검출을 보였다.

임상적 의의: 분자 진단·예후 평가·치료 계획, tumor-informed MRD 모니터링, 임상적 약물표적 변이의 지속적 추적, 다중암 조기 검출 패널 개발에 활용될 수 있다. MUTE-Seq는 UMI·digital PCR 등 기존 파이프라인의 전처리("front-end") 단계로 통합될 수 있다. 다만 조직 유전형 검사의 위음성(약 15%)을 고려하면 음성 결과 해석에는 생검 miss·역치 미만 혈장 변이 가능성을 함께 고려해야 한다.

---

## Data Availability
**Self-deposited (본 논문 생성 데이터):**
- PRJNA1023721 (NCBI SRA) — 본 연구 시퀀싱 데이터

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
