---
tags:
  - 2026-03
  - date/2026-03-18
  - presenter/TY
extract: 2026-07-18
extract_file: extract/2026-03.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# CANTAC-seq analysis reveals E2f1 and Otx1 coordinate zygotic genome activation in Xenopus tropicalis

## Citation (NLM)
Cui H, Liang W, Shi Z, Zhang L, Li G, Chen R, Tian C, Gan D, Shi X, Sun Z, Zhu Q, Fang L, Huang H, Hu Y, Chen Y, Chen W. CANTAC-seq analysis reveals E2f1 and Otx1 coordinate zygotic genome activation in Xenopus tropicalis. Nat Commun. 2025;16:10101. doi:10.1038/s41467-025-65146-8

**DOI:** [https://doi.org/10.1038/s41467-025-65146-8](https://doi.org/10.1038/s41467-025-65146-8)

---

## Background
접합자 유전체 활성화(zygotic genome activation, ZGA)는 모계 전사인자에 의한 염색질 접근성(chromatin accessibility) 조절과 밀접하게 연관되어 있다. 염색질 접근성이 어떻게 확립되는지, 그리고 이를 조절하는 핵심 모계 인자가 무엇인지 이해하는 것은 이 과정을 규명하는 데 필수적이다. Xenopus tropicalis(열대발톱개구리)는 풍부한 난자 공급과 조작이 쉬운 배아 덕분에 발생생물학의 고전적 모델이지만, 높은 노른자(yolk) 함량이 transposase 활성을 방해하여 초기 배아, 특히 중기포배전이(mid-blastula transition, MBT) 이전 단계에 대한 ATAC-seq 적용이 사실상 불가능했다. 이에 따라 MBT 이전의 전 유전체 염색질 접근성 지형과 그 분자적 동역학은 잘 알려져 있지 않았다.

---

## Key Experiment Methods
1. **CANTAC-seq 개발**: ConA(concanavalin A) 코팅 자성 비드로 핵을 포획하고 노른자를 제거한 뒤, on-beads tagmentation(Tn5 매개)으로 접근 가능한 염색질을 추출하여 시퀀싱하는 방법.
2. **검증**: mESC 및 인간 K562 세포에서 표준 ATAC-seq와 비교(R=0.99), insert size 분포·TSS 인근 enrichment 확인.
3. **발생 단계별 프로파일링**: stage 7~13(포배~신경배)에서 염색질 접근성 지도 작성, 각 단계 2개 생물학적 반복.
4. **비교 분석**: 공개 DNase-seq/ATAC-seq 및 histone mark ChIP-seq 데이터와 대조.
5. **motif 분석 및 교란(perturbation) 실험**: E2f1, Otx1의 기능을 확인.

---

## Results
- CANTAC-seq는 노른자가 많은 초기 X. tropicalis 배아에서 접근 가능한 염색질을 성공적으로 매핑한 유일한 방법이었다(핵 회수율 약 81~87%).
- stage 7에서는 염색질이 거의 닫혀 있었으나(339개 peak), stage 8에서 급격히 열리고(23,731개) stage 9~13으로 갈수록 점진적으로 증가(최대 47,726개)했다. 초기에 확립된 상당수의 접근 영역이 후기까지 유지되었다.
- E2f binding motif가 ZGA 동안 열리는 promoter 영역에 강하게 농축되었으며, 교란 실험 결과 E2f1은 MBT 이전 열린 염색질 지형 확립을 **억제**하는 repressor 역할을 하였다.
- 전사 활성인자 Otx1이 E2f1과 협력하여 염색질 접근성과 접합자 유전자의 시기적절한 활성화를 조절했다.
- E2f1과 Otx1은 함께 접합자 전사 및 배엽 분화에 필요한 유전자 집합의 발현 시점을 결정한다.

---

## Perspective
CANTAC-seq는 노른자가 많은 저입력 시료에서도 견고한 염색질 프로파일링을 가능하게 하여, MBT 이전 초기 배아의 염색질 조절 지형 연구라는 오랜 기술적 난제를 해결했다. 서열 특이적 전사 억제자(E2f1)가 ZGA 과정의 염색질 변화에 관여한다는 점을 명확히 제시하였고, activator-repressor 협력(Otx1-E2f1)이 접합자 유전자 활성화 타이밍을 결정한다는 개념적 모델을 뒷받침한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
