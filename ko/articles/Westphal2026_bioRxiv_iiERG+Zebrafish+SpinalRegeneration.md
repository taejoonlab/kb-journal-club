---
tags:
  - 2026-07
  - date/2026-07-13
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-07.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Spinal injury induces a stem cell-like progenitor state that promotes regenerative neurogenesis via clcf1 in zebrafish

## Citation (NLM)
Westphal M, Branch R, Docampo-Seara A, Cosacak MI, Logvinova E, Bellia M, et al. Spinal injury induces a stem cell-like progenitor state that promotes regenerative neurogenesis via clcf1 in zebrafish. bioRxiv. 2026. doi:10.64898/2026.06.25.734505

**DOI:** [https://doi.org/10.64898/2026.06.25.734505](https://doi.org/10.64898/2026.06.25.734505)

---

## Background
포유류와 달리 zebrafish는 척수 손상 후 재생성 신경발생(regenerative neurogenesis)을 보인다. 이는 ependymo-radial glial cell(ERG)의 손상유도 증식 증가와 이들 전구세포로부터의 신경세포 생성 증가로 특징지어진다. 포유류에서는 척수 전구세포가 손상 후 증식하더라도 반응성 성상세포를 만들어 억제성 glial scar를 형성할 뿐 신경세포를 재생하지 못한다. 저자들은 zebrafish의 재생성 신경발생이 단순히 발생 과정을 재현하는 것인지, 아니면 재생 특이적 기전을 사용하는지를 규명하고자 했다.

---

## Key Experiment Methods
1. **scRNA-seq**: 유충(larval) zebrafish 척수 손상 모델에서 FACS로 분류한 세포에 대해 단일세포 RNA sequencing 수행(각 조건 200마리 pooling).
2. **RNA Velocity 분석**: scRNA-seq 데이터로 세포 상태 전이 궤적 예측.
3. **In vivo 검증**: in situ / 리포터로 세포 상태 마커(lin28a, clcf1 등) 발현을 조직 수준에서 확인.
4. **유전자 교란**: CRISPR 기반 gRNA(각각 exon 2, exon 3 표적)로 lin28a 붕괴, clcf1 및 수용체 il6st 신호 붕괴, clcf1 과발현 실험.

---

## Results
- 척수 손상 시 ERG에 손상 특이적 상태(injury-induced ERG state, **iiERG**)가 출현했으며, 이 상태는 대부분 증식 없이 형성되고 줄기세포 특성(약한 neurogenic 유전자 발현, 강한 stemness 인자 발현, 특히 **lin28a**)을 보였다.
- lin28a는 정상 발생 중 신경발생에서는 검출되지 않아 iiERG에 특이적이었다.
- 손상 후 lin28a를 붕괴시키면 신경분화로 진행하는 ERG와 새로 생성되는 신경세포 수가 증가하는 대신 증식 ERG와 iiERG는 감소하여, lin28a가 iiERG의 stemness를 보존하는 역할을 함을 시사했다.
- iiERG는 재생 특이적 cytokine **clcf1**을 포함한 성장인자를 분비했으며 clcf1 발현은 부분적으로 lin28a에 의존했다.
- clcf1(및 수용체 il6st) 신호 붕괴는 척수 전구세포 증식과 손상유도 신경세포 생성을 저해했으나 iiERG의 출현 자체에는 영향을 주지 않았다. 반대로 clcf1 과발현은 비손상 동물에서 iiERG 상태를 유도하지 않고도 신경발생을 증강시켜, clcf1이 일반적 성장인자로 작용함을 보였다.

---

## Perspective
본 연구는 손상 특이적 줄기세포 유사 ERG 집단(iiERG)이 lin28a를 통해 신경분화를 억제하고 clcf1을 통해 전구세포 증식을 촉진함으로써 재생성 신경발생을 조절함을 제시한다. 즉 zebrafish의 척수 재생은 발생 과정의 단순 재현이 아니라 재생 특이적 기전을 사용한다. Clcf1/Il6st 신호가 신경발생 niche를 조건화한다는 모델은 포유류 척수 재생 유도 전략에 시사점을 준다. 유충 zebrafish 모델·preprint(미동료심사)라는 점은 해석 시 유의해야 한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
