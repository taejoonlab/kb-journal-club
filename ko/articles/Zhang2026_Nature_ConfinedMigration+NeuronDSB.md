---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/AH
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Confined migration induces non-lethal DNA damage in developing neurons

## Citation (NLM)
Zhang Z, Canela A, Kurisu J, Zou P, Kawaue T, Nakazawa N, Takeda N, Saeki M, Utsunomiya M, Bilgic M, Ishidate F, Grenci G, Furuta T, Kishi Y, Sasanuma H, Kengaku M. Confined migration induces non-lethal DNA damage in developing neurons. Nature. 2026;654(8xxx):1098-. doi:10.1038/s41586-026-10648-8

**DOI:** [https://doi.org/10.1038/s41586-026-10648-8](https://doi.org/10.1038/s41586-026-10648-8)

---

## Background
이동하는 세포는 대개 변형이 잘 되는 부드러운 핵을 가져 좁은 공간을 통과할 수 있다. 암세포에서는 이동 중 과도한 핵 변형이 핵막 파열(nuclear envelope rupture)과 DNA 손상을 유발하여 악성 전환에 기여할 수 있다. 그러나 정상적인 생리적 이동에서 DNA 손상이 갖는 중요성은 잘 이해되지 않았다.

발생 중 신생 뉴런은 생성 부위에서 최종 목적지까지 이동하며, 가장 큰 화물인 핵을 좁고 밀집된 공간으로 밀어 넣는다. 뉴런은 lamin A 발현이 매우 낮아 핵 변형성과 이동성이 높지만, 이는 기계적 스트레스와 그로 인한 DNA 손상에 취약할 수 있다. 본 연구는 정상 뇌 발생 과정에서 confined migration(제한된 공간 이동)이 분열후(postmitotic) 뉴런의 유전체 무결성에 영향을 주는지 조사한다.

---

## Key Experiment Methods
1. **면역형광 및 발생 단계별 분석**: 마우스 소뇌 피질(P4–P30)에서 γH2AX(DSB 표지), Ki-67(증식), p27Kip1(분화 뉴런)로 소뇌 과립뉴런(CGN)의 이동 중 DSB 형성을 정량. 신피질·Purkinje 세포에서도 확인.
2. **생체 라이브 이미징**: 53BP1-mNeonGreen을 전기천공한 소뇌 조직절편·피질에서 이동 중 DSB foci의 형성·소멸을 실시간 관찰.
3. **미세채널·Transwell 이동 assay**: 1–5 µm 폭 미세채널 및 3 µm(제한)/8 µm(허용)/0.4 µm(비이동) pore Transwell로 핵 변형에 따른 DSB 발생 정량. 다양한 저해제(노코다졸, dominant-negative nesprin, ATM 저해)로 핵막 함입 기여 검증.
4. **핵막 파열 검출**: mNG-NLS 리포터와 GFP-cGAS(핵막 파열 표지), lamin B1·H4K20me3 염색으로 HeLa 세포와 CGN 비교.
5. **TOP2 관여 규명**: CsCl gradient 초원심분리로 TOP2–DNA 절단 복합체(TOP2cc) 측정, 프로테아좀 저해제(epoxomicin) 및 TOP2 저해제(etoposide 저용량 1 nM, doxorubicin), TOP1 저해제(topotecan)로 기전 분석.
6. **NHEJ 복구 경로 분석**: SCR7(LIG4)·NU7441(DNA-PK) 저해제, RAD51 저해제 B02, 그리고 조건부 Lig4 결손 마우스(Neurod1-cre 및 Gabra6-cre 구동)로 복구 경로 규명.
7. **END-seq 및 다중 유전체 프로파일링**: END-seq로 DSB 위치를 염기쌍 해상도로 지도화, ATAC-seq·ChIP-seq(H3K4me3, H3K9me3, lamin B1)·RNA-seq로 염색질 범주별 DSB 분포 분석. Lig4 결손 소뇌의 bulk RNA-seq로 전사 변화 및 행동(발자국·balance-beam) 검사.

---

## Results
- 분열후 CGN(및 신피질 뉴런, Purkinje 세포)이 방사상 이동 시작 후 de novo DSB(γH2AX foci)를 획득. 소뇌에서 이동 중 DSB는 P4–P15에 지속되다 P30에는 소실. 좁은 채널일수록 foci 형성 빈도 증가.
- **핵막 파열 없이 DSB 발생**: 심하게 변형된 CGN 핵에서도 핵막 파열이 관찰되지 않음(HeLa 세포는 파열됨). Ku70 중심의 나노도메인 형성으로 NHEJ 경로 관여 시사, RAD51(상동재조합) foci는 없음. TUNEL로 세포사멸 거의 없음 확인.
- **TOP2β 관여**: confined migration이 TOP2cc를 강하게 축적(8시간 정점, 12시간 감소)시키며 이 감소는 프로테아좀 저해로 차단됨. 저용량(1 nM) etoposide는 기계적으로 유발된 TOP2cc를 안정화하고 γH2AX 신호를 최대 36시간까지 연장. TOP1 저해제 topotecan은 효과 없음.
- **NHEJ에 의한 복구**: LIG4·DNA-PK 저해 및 Lig4 조건부 결손은 3 µm 이동 후 γH2AX foci 소멸을 지연. Lig4ND1-cre 마우스(이동 시작 전 결손)는 IGL에 DSB가 12개월까지 지속 축적되나, Lig4Gabra6-cre(이동 후 결손)는 축적이 훨씬 적어 confined migration이 juvenile CGN DNA 손상의 주요 유발원임을 시사. 지속적 DNA 손상에도 세포 형태 이상·세포사멸은 없음.
- **비활성 염색질에 광범위 분포**: END-seq 결과 DSB는 특정 hotspot 없이 발생하며 활성 프로모터에서는 결핍되고 이질염색질, 특히 LAD(fold change 2.42)에 가장 크게 농축. 반복 DNA(특히 LINE 레트로트랜스포존)와 더 자주 겹침. 유전자 본체·CTCF/RAD21 결합 부위에는 변화 없음 → 전형적 TOP2β hotspot과 위상적·기능적으로 다름.
- **장기적 영향**: 2개월 Lig4ND1-cre 소뇌에서 50,531 유전자 중 336 DEG(시냅스·뉴런 발달 유전자 하향, 스트레스·면역 반응 유전자 상향). 성체 Lig4ND1-cre 마우스는 12개월부터 경미한 운동 협응 장애(발자국 이상, balance-beam slip 증가). 소뇌 IGL이 뇌 전체에서 DSB 축적이 높은 유일한 영역.

---

## Perspective
본 연구는 정상 뇌 발생 중 뉴런의 confined migration이 기계적 스트레스로 대량의 DSB를 유발하되, 암세포와 달리 핵막 파열 없이 TOP2β 매개로 발생하며 NHEJ로 세포사멸 없이 복구됨을 밝혔다. 이 DSB는 특정 유전자 좌위가 아닌 비활성 이질염색질/LAD·반복 서열에 광범위하게 분포한다는 점에서 기존 TOP2β hotspot과 구별된다.

의의: 복구되지 않은 DSB가 축적되면(NHEJ 결손) 시냅스·뉴런 기능 유전자의 전사 변화와 후기 경미한 운동 장애로 이어져, 정상 발생 중 생성되는 DNA 손상이 복구되지 않을 경우 잠재적 질환 위험이 됨을 시사한다. Lig4ND1-cre의 상향 유전자 클러스터가 CKp25 신경퇴행 모델에서 γH2AX foci를 가진 피질 뉴런의 상향 유전자와 유의하게 겹친 점은 DNA 손상과 신경퇴행 조건의 연결 가능성을 제기한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
