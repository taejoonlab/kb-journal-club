---
tags:
  - 2026-04
  - date/2026-04-01
  - presenter/TY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-04.txt
raw_data:
  self_deposited:
    - "DDBJ BioProject PRJDB19100 (RNA-sequencing data)"
  cited_reused:
    - "DDBJ/DRA DRA009253"
    - "DDBJ/DRA DRA013526 (scRNA-seq of SP fraction, regeneration buds stage 41)"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Putative muscle stem cells promote Xenopus tail regeneration by modifying macrophage function via c1qtnf3

## Citation (NLM)
Kato S, Kubo T, Fukazawa T. Putative muscle stem cells promote Xenopus tail regeneration by modifying macrophage function via c1qtnf3. Proc Natl Acad Sci U S A. 2025;122(47):e2504410122. doi:10.1073/pnas.2504410122

**DOI:** [https://doi.org/10.1073/pnas.2504410122](https://doi.org/10.1073/pnas.2504410122)

---

## Background
양서류는 척추동물 중 높은 재생 능력으로 오랫동안 조직 재생 연구의 모델로 사용되어 왔다. Xenopus laevis 올챙이는 절단 후 약 일주일 이내에 근육, 척삭, 표피, 척수 등 모든 조직 구성요소를 갖춘 꼬리 전체를 재생할 수 있다. 이러한 재생에서 계통 제한적 조직 줄기세포가 분화된 세포를 만들어 재생 조직을 형성하지만, 재생 동안 조직 줄기세포의 행동 동역학은 대부분 알려져 있지 않았다. 저자들은 이전에 side population(SP) 방법으로 재생 bud에서 여러 조직 줄기/전구 세포를 효율적으로 농축할 수 있음을 보고했으며, 본 연구에서는 단일세포 수준에서 이 세포들의 동역학과 분자 기전을 규명하고자 했다.

---

## Key Experiment Methods
1. **단일세포 RNA 시퀀싱 및 궤적 추론(trajectory inference)**: SP 분획의 scRNA-seq 데이터로 분화 궤적을 구축하고 분화 경로를 개시하는 추정 조직 줄기세포 집단 식별.
2. **c1qtnf3 발현 분석**: 보체 c1q 종양괴사인자 관련 단백질 3(c1qtnf3)이 추정 근육 줄기세포(muscle stem cell, MSC)에 특이적으로 발현됨을 확인.
3. **녹다운(KD) 실험**: CRISPR/Cas9 기반 F0 crispant로 c1qtnf3 KD하여 꼬리 재생에서의 필요성 평가.
4. **대식세포(macrophage) 분석**: 절단 부위에서 대식세포 유사 세포 축적 관찰.
5. **구제(rescue) 실험**: 대식세포 유사 세포 특이적으로 neutrophil cytosolic factor 1(NCF1) 강제 발현하여 표현형 회복 검증.

---

## Results
- c1qtnf3는 추정 근육 줄기세포(MSC)에 특이적으로 발현되었으며, KD 실험 결과 꼬리 재생에 필수적이었다.
- c1qtnf3 KD에 의한 재생 손상은 절단 부위에서 대식세포 유사 세포 축적의 소실을 동반했다.
- 이 표현형은 대식세포 유사 세포 특이적 NCF1(골수세포 이펙터 분자 생성 관련 유전자) 강제 발현으로 회복되어, c1qtnf3 KD에 의한 재생 손상이 대식세포 조절 이상에서 기인함을 시사했다.
- 즉, Xenopus에서 추정 MSC는 c1qtnf3 발현을 통해 대식세포 기능을 조절하여 성공적인 꼬리 재생을 가능하게 한다.

---

## Perspective
본 연구는 조직 줄기세포가 면역 반응을 조절함으로써 조직 재생을 간접적으로 촉진하는 분자 기전의 단서를 제공한다. 즉, MSC가 c1qtnf3를 통해 대식세포의 기능 모드를 재생 촉진 상태로 전환한다. 높은 재생 능력을 가진 생물에서 이러한 줄기세포-면역세포 상호작용을 이해하는 것은 척추동물 전반의 조직 재생 기본 원리를 규명하는 중요한 단계이다.

---

## Data Availability
**Self-deposited:**
- RNA-sequencing 데이터: DDBJ BioProject **PRJDB19100**.

**Cited/reused:**
- DDBJ/DRA **DRA009253**.
- DDBJ/DRA **DRA013526** (재생 bud stage 41 SP 분획 scRNA-seq).

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
