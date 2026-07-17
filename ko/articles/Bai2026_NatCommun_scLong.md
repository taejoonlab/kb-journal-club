---
tags:
  - 2026-05
  - date/2026-05-11
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-05.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# scLong: a billion-parameter foundation model for capturing long-range gene context in single-cell transcriptomics

## Citation (NLM)
Bai D, Mo S, Zhang R, Luo Y, Gao J, Yang JP, et al. scLong: a billion-parameter foundation model for capturing long-range gene context in single-cell transcriptomics. Nat Commun. 2026;17:2380. doi:10.1038/s41467-026-69102-y

**DOI:** [https://doi.org/10.1038/s41467-026-69102-y](https://doi.org/10.1038/s41467-026-69102-y)

---

## Background
단일세포 RNA 시퀀싱(scRNA-seq)은 세포 이질성 연구에 혁신을 가져왔고, 대규모 데이터로 사전학습된 파운데이션 모델은 큰 잠재력을 보였다. 그러나 기존 모델들은 계산 비용을 줄이기 위해 고발현 유전자의 작은 부분집합(예: Geneformer/scFoundation 2048개, scGPT 2000개, UCE 1536개)에만 self-attention을 수행하여, 조절 네트워크에서 중요한 역할을 하는 저발현 유전자(LEG)를 배제한다. 또한 Gene Ontology(GO) 같은 외부 유전자 지식을 통합하지 못해 유전자 기능·조절 상호작용의 맥락을 충분히 포착하지 못한다.

---

## Key Experiment Methods
1. **scLong**: 4,800만 개(48 million) 세포로 사전학습된 10억(billion) 파라미터 파운데이션 모델.
2. 인간 유전체 전체 약 28,000개(최종 27,874개) 유전자에 대해 self-attention 수행 → 저발현·무발현(0 발현) 유전자 포함 전 유전자 간 장거리 의존성 포착.
3. Gene Ontology 지식을 그래프 합성곱 신경망(GCN)으로 통합하여 유전자 기능·관계 맥락 강화.
4. 데이터는 공개 저장소(CELLxGENE, Cell Blast, Human Cell Atlas)에서 수집·필터링(848개 데이터셋).
5. 다운스트림 태스크 평가: 유전적·화학적 섭동에 대한 전사 반응 예측, 암 약물반응 예측, 유전자 조절 네트워크(GRN) 추론.

---

## Results
- scLong은 전체 유전자에 걸친 self-attention으로 저발현 유전자를 포함한 장거리 유전자 의존성을 포착한다.
- 광범위한 평가에서 최신(state-of-the-art) scRNA-seq 파운데이션 모델 및 태스크 특화 모델을 다양한 태스크에서 능가했다.
- 섭동에 대한 전사 반응 예측, 암 약물반응 예측, GRN 추론에서 우수한 성능을 보였다.

---

## Perspective
scLong은 전 유전자 self-attention과 GO 지식 통합을 결합하여 기존 파운데이션 모델의 두 가지 핵심 한계(저발현 유전자 배제, 외부 지식 부재)를 극복한다. 이는 유전자 조절 기전을 더 완전하게 표현하여 개인 맞춤 의학, 약물 발굴, 세포 다양성 이해에 기여할 수 있다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
