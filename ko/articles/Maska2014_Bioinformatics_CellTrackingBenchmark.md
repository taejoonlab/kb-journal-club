---
tags:
  - 2026-01
  - date/2026-01-06
  - presenter/CJW
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# A benchmark for comparison of cell tracking algorithms

## Citation (NLM)
Maška M, Ulman V, Svoboda D, et al. A benchmark for comparison of cell tracking algorithms. Bioinformatics. 2014;30(11):1609-1617. doi:10.1093/bioinformatics/btu080

**DOI:** [https://doi.org/10.1093/bioinformatics/btu080](https://doi.org/10.1093/bioinformatics/btu080)

---

## Background
다차원 시간경과(time-lapse) 형광현미경 영상에서 세포를 자동 추적하는 것은 세포 이동 연구를 비롯한 여러 생의학 응용에서 중요한 과제이다. 그러나 기존 세포 추적 알고리즘들은 대개 사적(private) 데이터셋에서 서로 다른 지표로 평가되어, 알고리즘 간 객관적 비교가 거의 이루어지지 않았다. 저자들은 IEEE ISBI 2013 Cell Tracking Challenge를 조직하여 세포 추적 알고리즘의 객관적 평가를 위한 공통 프레임워크(벤치마크)를 확립하였다.

---

## Key Experiment Methods
1. 48개의 시간경과 시퀀스를 학습용·경쟁용으로 균등 분배(각 24개, 실제 현미경 영상 12개 + 컴퓨터 시뮬레이션 12개, 2D/3D 및 다양한 세포 밀도·잡음 수준).
2. 실제 영상은 3개 기관 전문가가 수동 주석(분할 SEG-GT, 추적 TRA-GT)하고 다수결 투표로 최종 정답(ground truth) 생성.
3. 분할 정확도: Jaccard 유사도 지수(SEG) 사용.
4. 추적 정확도(TRA): 계산 그래프를 정답 비순환 유향 그래프로 변환하는 데 필요한 최소 가중 연산 수로 정의한 신규 지표.
5. 시간 소요(TIM)를 공통 워크스테이션에서 측정, SEG·TRA·TIM을 결합한 순위 공식으로 최종 순위 산정.

---

## Results
- 6개 연구팀의 알고리즘이 제출되어, 검출 기반(tracking by detection)과 모델 진화 기반(tracking by model evolution) 두 패러다임을 폭넓게 대표하였다.
- 데이터셋 다양성 때문에 단일 우승자를 선정하지 않고 데이터셋별로 결과를 제시하였다.
- 실제 데이터셋에서는 KTH-SE가 4개 데이터셋에서 최고 성능을 보였고, HEID-GE·PRAG-CZ가 각 1개에서 최고, 시뮬레이션 데이터셋 2개에서는 LEID-NL이 최고였다.
- 핵(nuclear) 표지가 세포질(cytoplasmic) 표지보다 SEG·TRA 정확도가 높았으며, 알고리즘들은 실제 영상보다 시뮬레이션 영상에서 더 높은 추적 정확도를 보였다.

---

## Perspective
본 연구는 공통 영상 데이터 저장소, 표준화된 정답, 분할·추적을 아우르는 객관적 평가 지표, 통합 순위 기준을 갖춘 세포 추적 벤치마크를 제시하여 이후 알고리즘 개발·평가의 기준점이 되었다. 학습·경쟁 데이터셋과 자체 평가 소프트웨어를 공개하고 온라인 제출을 지속 개방함으로써, 세포질 표지 세포 추적, 명시야(brightfield) 등 다른 영상 방식, 고처리량 방식 등 미해결 과제의 지속적 개선을 지원한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
