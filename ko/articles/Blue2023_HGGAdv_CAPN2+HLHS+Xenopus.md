---
tags:
  - 2026-07
  - date/2026-07-27
  - presenter/SY
extract: 2026-08-03
extract_file: extract/2026-07.txt
log:
  - "2026-08-03 · create · Claude Sonnet 5 (Claude Code)"
---

# Rare variants in CAPN2 increase risk for isolated hypoplastic left heart syndrome

## Citation (NLM)
Blue EE, White JJ, Dush MK, Gordon WW, Wyatt BH, White P, et al. Rare variants in CAPN2 increase risk for isolated hypoplastic left heart syndrome. Hum Genet Genomics Adv. 2023;4(4):100232. doi:10.1016/j.xhgg.2023.100232

**DOI:** [https://doi.org/10.1016/j.xhgg.2023.100232](https://doi.org/10.1016/j.xhgg.2023.100232)

---

## Background

저형성 좌심증후군(hypoplastic left heart syndrome, HLHS)은 좌심실·대동맥 저형성과 대동맥·승모판 협착 또는 폐쇄를 특징으로 하는 중증 선천성 심장기형(CHD)으로, 전체 CHD의 4–8%에 불과하지만 CHD 관련 사망의 25%를 차지한다. HLHS의 70%는 다른 기형이 동반되지 않는 고립형(isolated HLHS, iHLHS)이며 대부분 산발성(simplex)이다. 높은 재발 위험(형제 간 재발 위험 상승, 1촌 친족 상대위험도 37배, 유전율 0.71–0.90)에도 불구하고, NOTCH1·GJA1·MYH6 등 기존 "알려진 유전자"들은 iHLHS 가족의 극히 일부만 설명하며, 대부분의 iHLHS는 멘델리안 단일유전자 모델로는 설명되지 않는 것으로 알려져 왔다. 저자들은 iHLHS의 유전적 기반을 규명하기 위해 대규모 다기관 엑솜 시퀀싱 코호트를 구축하고, 유전자 기반 연관분석과 척추동물 모델(Xenopus laevis)을 이용한 기능 검증을 결합했다.

---

## Key Experiment Methods

1. **코호트 구축**: NBDPS, Nationwide Children's Hospital, Hospital for Sick Children Heart Centre Biobank, Helsinki University Children's Hospital의 4개 독립 코호트에서 iHLHS 331가족(singleton 125, duo 39, trio 159, 기타 8)을 모집하고 엑솜 시퀀싱(ES)을 수행.
2. **멘델리안 모델 기반 분석**: 기존 "알려진 유전자" 58개에 대해 ClinVar LP/P 변이 및 ACMG 기준 predicted-pathogenic(PP) 변이를 탐색하고, de novo/상염색체 우성·열성/X-연관 유전 모델로 가계 내 분리 여부를 필터링.
3. **유전자 기반 연관분석(gene-based association)**: SKAT-O(GENESIS 패키지)를 이용해 199명의 iHLHS 환자와 1,100명의 대조군(성별·주성분 보정) 사이에서 저빈도(maxAAF ≤0.01) 단백질 변형 변이의 유전자별 연관성을 검정, 5,308개 유전자·58,369개 변이 부위를 대상으로 분석.
4. **Xenopus laevis CRISPR-Cas9 기능 검증**: capn2 표적 sgRNA + Cas9 단백질을 심장 발생 운명의 blastomere에 주입해 넉아웃, 야생형(WT) capn2 mRNA 공동주입을 통한 구제(rescue) 실험, 그리고 morpholino 넉다운을 이용한 독립적 검증.
5. **인간 변이 특이적 기능 검증**: 코호트에서 발견된 CAPN2 c.707C>T(p.S236F)와 c.1112C>T(p.A371V) 변이를 Xenopus capn2 오솔로그에 도입한 합성 mRNA를 제작해, WT mRNA 대비 구제능(rescue capacity)을 비교함으로써 저활성(hypomorphic) 대립유전자 여부를 판정.

---

## Results

멘델리안 모델 분석에서는 iHLHS의 90% 이상이 기존에 보고된 대효과(large-effect) 단일 유전자 변이로 설명되지 않았다. 유전자 기반 연관분석에서 CAPN2(세포 접착에 관여하는 칼페인 단백질 유전자)가 iHLHS와 게놈 전체 수준의 유의(suggestive) 연관성(p = 1.8×10⁻⁵)을 보인 유일한 신규 후보 유전자로 확인되었다. Xenopus에서 capn2 CRISPR 넉아웃은 대조군(4.9%, n=125) 대비 훨씬 높은 비율(57.3%, n=185)로 저형성 심실 표현형을 유발했으며, 이는 WT capn2 mRNA 공동주입으로 유의하게 구제되었다(27.1%로 감소, p<0.05). morpholino 넉다운으로도 동일한 표현형이 재현되어 특이성이 확인되었다. 인간 변이 검증에서 c.707C>T mRNA는 WT보다 약한 구제능을 보여 경도의 저활성 대립유전자로, c.1112C>T mRNA는 구제능이 전혀 없어(64%, n=59, p<0.01 vs. WT) 보다 심각한 저활성/기능소실 대립유전자로 판정되었다.

---

## Perspective

이 연구는 iHLHS가 대부분 단일유전자(멘델리안) 질환이 아니라는 점을 확인하는 동시에, CAPN2 희귀변이가 위험을 증가시키는 신규 경로임을 제시했다. Xenopus의 capn2 발현이 심장관 형성 및 심실벽 비후 이전 시기에 최고조에 달한다는 관찰은 CAPN2가 심실 형태형성 초기 단계에서 기능함을 뒷받침한다. 외부발생(external development)이 가능한 Xenopus 모델은 자궁 내 발생으로 직접 관찰이 어려운 포유류 심장발생 연구를 보완하는 유용한 척추동물 플랫폼으로서, 척추동물 간 심장 형태형성 경로의 보존성을 활용한 인간 후보 변이의 기능 검증 전략을 제시한다.

---

*Processed by **Claude Sonnet 5** (Claude Code) on 2026-08-03*
