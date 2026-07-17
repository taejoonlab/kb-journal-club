---
tags:
  - 2026-02
  - date/2026-02-03
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-02.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Computational analysis of DNA methylation from long-read sequencing

## Citation (NLM)
Fu Y, Timp W, Sedlazeck FJ. Computational analysis of DNA methylation from long-read sequencing. Nat Rev Genet. 2025;26(9):620-634. doi:10.1038/s41576-025-00822-5

**DOI:** [https://doi.org/10.1038/s41576-025-00822-5](https://doi.org/10.1038/s41576-025-00822-5)

---

## Overview
DNA 메틸화는 유전자 조절, 발생, 노화, 암을 비롯한 다양한 질환의 발병 등 수많은 생물학적 과정에서 핵심적인 후성유전 기전이다. 메틸화 연구는 점점 단일분자 long-read 시퀀싱 기술을 사용하여 후성유전 상태와 유전체 변이를 동시에 측정하고 있다. 이러한 long-read 데이터셋은 메틸화가 염색질 구조와 유전자 조절을 조절하는 역할에 대한 통찰을 얻기 위한 고급 계산 방법의 지속적 개발을 촉진했다. 이 리뷰는 메틸화 신호 호출, 시료 간 메틸화 대조, 세포 유형 다양성 분석, 추가적 유전체 통찰 확보를 위한 계산 방법과 향후 도구 개발의 과제를 논한다.

---

## Key Topics
- **메틸화 염기 호출(calling methylated bases)**: PacBio(펄스 폭·펄스 간 지속시간)와 ONT(전기신호, HMM/CNN) 기반 직접 검출.
- **메틸화 신호 대조(contrasting methylation signals)**: 시료 간 차등 메틸화 분석.
- **세포 유형 다양성 분석(cell-type diversity)**.
- **추가 유전체 통찰 활용**: 구조 변이(SV), 탠덤 반복(TR) 등 복잡 변이 영역과의 통합.

---

## Key Findings
- 반복 서열이나 탠덤 반복·구조 변이 같은 복잡한 변이는 short-read 기반 접근에서 문제가 되지만 long-read 시퀀싱으로 완화될 수 있다. 마이크로어레이는 저비용이나 인간 유전체의 약 2,800만 CpG 중 약 935,000개만 측정하는 제한된 해상도를 가진다.
- PacBio와 ONT는 별도의 bisulfite 처리 없이 원시 시퀀싱 데이터의 고급 분석을 통해 표준 및 수식 염기를 직접 검출할 수 있게 하여 유전체 변이와 메틸화를 동시에 프로파일링한다.

---

## Perspective
long-read 기반 메틸화 분석은 유전체 변이와 후성유전 상태를 단일 분자에서 통합적으로 포착하는 강력한 접근이다. 정확한 메틸화 호출, 시료 간 강건한 비교, 세포 유형 해상 분석을 위한 계산 도구의 지속적 개발과 표준화가 향후 과제로 남는다.

---

## Key References
- ONT/PacBio 메틸화 호출 도구(HMM 및 CNN 기반 modification 검출).
- long-read 기반 차등 메틸화 및 세포 유형 분석 방법론.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
