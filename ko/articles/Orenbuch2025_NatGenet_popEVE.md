---
tags:
  - 2026-03
  - date/2026-03-03
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Proteome-wide model for human disease genetics

## Citation (NLM)
Orenbuch R, Shearer CA, Kollasch AW, et al. Proteome-wide model for human disease genetics. Nat Genet. 2025;57(12):3165-3174. doi:10.1038/s41588-025-02400-1

**DOI:** [https://doi.org/10.1038/s41588-025-02400-1](https://doi.org/10.1038/s41588-025-02400-1)

---

## Background
미스센스 변이(missense variant)는 그 효과가 미묘하고 맥락 의존적이어서 유전학적 해석에서 여전히 난제이다. 기존 예측 모델은 알려진 질병 유전자에서는 잘 작동하나, 점수가 전체 프로테옴(proteome)에 걸쳐 보정(calibration)되어 있지 않아 일반화 가능성이 제한된다. 심각한 유전 질환에서는 환자 한 명의 수백만 변이 중 인과 변이를 식별해야 하는데, 진단 수율은 낮아 어떤 경우 프로밴드의 25%만이 유전 진단을 받는다. 저자들은 대규모 코호트의 관찰 빈도에 의존하지 않고 환자 시퀀싱 데이터에서 직접 후보 인과 변이를 식별하는 대안 전략을 제시하고자 하였다.

---

## Key Experiment Methods
1. 진화적 서열 데이터와 인간 집단(population) 데이터를 결합한 심층 생성 모델 popEVE 개발 — 프로테옴 전반에서 변이 유해성(deleteriousness)을 추정.
2. 전체 프로테옴에 걸친 점수 보정(calibration)으로 유전자 간 비교 가능성 확보.
3. 심각한 발달 장애(severe developmental disorder) 코호트에 적용하여 후보 유전자·변이 식별.
4. 부모 시퀀싱 없이 자녀 엑솜(exome)만으로 인과 변이를 우선순위화하는 능력 평가.

---

## Results
- popEVE는 유해 변이의 부담을 과대평가하지 않으면서 최첨단(state-of-the-art) 성능을 달성하였다.
- 심각한 발달 장애 코호트에서 442개 유전자의 변이를 식별하였으며, 이 중 123개는 새로운 후보 유전자였다.
- 이들 유전자는 알려진 질병 유전자와 기능적으로 유사하였고, 변이는 단백질의 결정적 영역(critical region)에 국재하는 경우가 많았다.
- 부모 시퀀싱 없이 자녀 엑솜만으로도 인과 변이를 우선순위화할 수 있어, 싱글톤(singleton) 사례에서도 진단을 가능하게 하였다.

---

## Perspective
popEVE는 희귀질환 변이 해석, 특히 부모 정보가 없는 싱글톤 사례를 위한 일반화 가능한 프레임워크를 제공한다. 보정된 진화 정보 기반 점수 모델이 임상 유전체학에 유용함을 입증하며, 대규모 코호트의 빈도 정보 없이도 결코 본 적 없는 변이(never-before-seen variation)의 해석을 가능하게 한다는 점에서 임상 진단 확대에 기여한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
