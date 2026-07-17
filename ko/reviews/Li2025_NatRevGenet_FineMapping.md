---
tags:
  - 2026-01
  - date/2026-01-14
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Towards improved fine-mapping of candidate causal variants

## Citation (NLM)
Li Z, Zhou X. Towards improved fine-mapping of candidate causal variants. Nat Rev Genet. 2025;26(12):847-861. doi:10.1038/s41576-025-00869-4

**DOI:** [https://doi.org/10.1038/s41576-025-00869-4](https://doi.org/10.1038/s41576-025-00869-4)

---

## Overview
전장유전체 연관분석(GWAS)에서 파인매핑(fine-mapping)은 연관불평형(linkage disequilibrium, LD)으로 인해 서로 강하게 상관된 후보 변이들 가운데 실제 인과 변이(causal variant)를 식별하는 것을 목표로 한다. 대부분의 파인매핑 방법은 유전형과 표현형의 관계를 다중회귀 틀로 모델링하되, 변이 효과 크기의 분포에 관한 가정과 추론 알고리즘을 달리한다. 모델링 유연성과 추론적 진술의 용이성 때문에 이들 방법은 대체로 베이지안(Bayesian) 접근이다. 이 리뷰는 최근의 방법론적 발전을 정리한다.

---

## Key Topics
1. **일반 워크플로와 기본 통계 출력**: 데이터 전처리·품질관리, 유전좌위 정의(보통 ±1 MB), 사후포함확률(PIP)과 credible set 등.
2. **파인매핑 접근법**: 베이지안 프레임워크를 중심으로 한 방법들과 그 모델링 가정·추론 알고리즘의 차이.
3. **추가 정보의 통합을 통한 개선**: 변이 기능 주석(functional annotation), 다중 유전 조상(multiple ancestries), 상관 형질(correlated traits), 유전자 발현 연구의 활용.
4. **남은 도전 과제**: 요약통계(summary statistics) 기반 분석, 개인정보 보호 제약, 확장 가능한 계산 알고리즘.

---

## Key Findings
- 강하게 상관된 변이 그룹을 식별하고 각 그룹 내 인과 변이 존재 여부와 개별 변이의 인과 가능성에 확률적 척도를 부여하는 전략이 LD로 인한 모호성을 다루는 데 효과적이다.
- 최근 방법들은 기능 주석·다중 조상·상관 형질 등 다양한 정보를 통합하고, GWAS 요약통계와 호환되도록 설계되어 적용성과 해상도를 크게 높였다.
- 계산 효율과 파인매핑 해상도를 개선하는 확장 가능한 알고리즘의 발전이 두드러진다.

---

## Perspective
저자들은 베이지안 파인매핑이 모델링 가정과 통합 정보의 선택에 따라 성능이 좌우됨을 강조하며, 여전히 미해결된 핵심 분석적 과제들(예: 정확한 LD 참조, 다중 형질·조상 통합의 일반화)을 지적한다.

---

## Key References
- SuSiE, FINEMAP 등 베이지안 파인매핑 방법
- 기능 주석 통합 파인매핑
- 다중 조상 및 요약통계 기반 파인매핑

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
