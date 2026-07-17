---
tags:
  - 2026-03
  - date/2026-03-18
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# CellChat for systematic analysis of cell–cell communication from single-cell transcriptomics

## Citation (NLM)
Jin S, Plikus MV, Nie Q. CellChat for systematic analysis of cell–cell communication from single-cell transcriptomics. Nat Protoc. 2025;20(1):180-219. doi:10.1038/s41596-024-01045-4

**DOI:** [https://doi.org/10.1038/s41596-024-01045-4](https://doi.org/10.1038/s41596-024-01045-4)

---

## Background
단일세포 시퀀싱 기술의 발전으로 조직 내 세포-세포 통신(cell–cell communication)을 편향을 줄여 체계적으로 탐구할 수 있게 되었다. 핵심 과제는 알려진 분자 상호작용 정보와 측정값을 통합하여 복잡한 세포-세포 통신 네트워크를 식별·분석하는 프레임워크를 만드는 것이다. 저자들은 이전에 단일세포 전사체 데이터로부터 세포-세포 통신 네트워크를 추론·분석하는 계산 도구 CellChat을 개발하였으며, 이를 개선한 CellChat v2를 위한 단계별 프로토콜을 제공한다.

---

## Key Experiment Methods
1. CellChat은 단순화된 질량작용(mass-action) 기반 모델로 두 세포 그룹 간 신호 통신 확률(communication probability)을 정량화 — 리간드–수용체의 핵심 상호작용과 다중서브유닛 구조, 보조인자(cofactor) 조절을 포함.
2. 다양한 정량적 지표와 기계학습 접근으로 세포-세포 통신의 체계적·비교 분석 수행.
3. CellChat v2 개선점: 추가 비교 기능, 확장된 리간드–수용체 쌍 데이터베이스와 풍부한 기능 주석, Interactive CellChat Explorer.
4. 프로토콜: 단일 데이터셋에서의 통신 추론·분석과, 생물학적 조건이 다른 여러 데이터셋 간 변경된 세포간 통신·신호·세포 집단의 식별. R 패키지 및 튜토리얼은 GitHub(jinworks/CellChat)에 공개.

---

## Results
- CellChat v2는 리간드–수용체 쌍 데이터베이스를 확장하고 기능 주석을 강화하였으며, 대화형 탐색 도구(Interactive CellChat Explorer)를 추가하였다.
- 단일 데이터셋 분석과 조건 간 비교 분석(정상 vs 질환 등)을 모두 지원하여, 변경된 세포간 통신·신호 경로·관여 세포 집단을 식별할 수 있다.
- 데이터셋 크기에 따라 통상 약 5분이 소요되며, R과 단일세포 데이터 분석에 대한 기본 이해만 있으면 전문 생물정보학 훈련 없이 사용 가능하다.

---

## Perspective
CellChat v2는 단일세포 전사체 데이터로부터 세포-세포 통신을 체계적으로 추론·정량·시각화하는 접근성 높은 도구로, 조건 간 비교 기능과 확장된 데이터베이스를 통해 조직 항상성·질환·재생 등 다양한 맥락에서 세포 통신 재편(rewiring)을 해석할 수 있게 한다. 재현 가능한 단계별 프로토콜과 공개 소프트웨어는 널리 채택 가능한 표준 워크플로를 제공한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
