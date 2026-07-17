---
tags:
  - 2026-04
  - date/2026-04-15
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Multiple overlapping binding sites determine transcription factor occupancy

## Citation (NLM)
Khetan S, Carroll BS, Bulyk ML. Multiple overlapping binding sites determine transcription factor occupancy. Nature. 2025;646:1001. doi:10.1038/s41586-025-09472-3

**DOI:** [https://doi.org/10.1038/s41586-025-09472-3](https://doi.org/10.1038/s41586-025-09472-3)

---

## Background
전사인자(TF)는 서열 특이적으로 DNA에 결합하여 유전자 발현을 조절한다. protein-binding microarray(PBM), HT-SELEX 등 고처리량 in vitro 기술이 수백 개 TF의 DNA 결합 특이성을 밝혀왔지만, 이들 방법은 저친화도(low-affinity) 결합 부위를 신뢰성 있게 검출하는 능력이 제한적이다. 그러나 저친화도 결합 부위는 발생 과정에서 유전자 발현의 정밀한 시공간적 조절에 점점 더 중요한 것으로 인식되고 있다. 저자들은 in vitro 데이터가 in vivo TF 점유(occupancy)를 완전히 설명하지 못하는 간극이, 저친화도 TF–DNA 상호작용을 신뢰성 있게 검출하지 못하는 데서 비롯된다고 가설을 세웠다.

---

## Key Experiment Methods
1. **PADIT-seq (protein affinity to DNA by in vitro transcription and RNA sequencing)** 개발: TF–DNA 결합 친화도에 직접 비례하는 출력을 내는 합성 유전 회로 기반. IVTT 후 ALFA-태그된 DNA 결합 도메인(DBD)이 후보 결합 부위에 결합하면 ALFA 태그–anti-ALFA nanobody 상호작용을 통해 T7 RNA polymerase를 모집하여 리포터 발현을 증가시킨다.
2. 가능한 모든 10-bp DNA 서열(n = 1,048,576)을 후보 TF 결합 부위로 포함하는 리포터 라이브러리 구축, 바코드와 무작위 연결.
3. 6개 TF에 대해 모든 10-bp 서열의 결합 선호도를 포괄적으로 측정.
4. in vivo TF 점유 데이터와의 비교를 통한 결합 모델 검증.

---

## Results
- PADIT-seq는 기존 고처리량 방법보다 훨씬 높은 민감도로 상대적 DNA 친화도를 측정하여, 수백 개의 신규 저친화도 결합 부위를 검출하였다.
- 확장된 저친화도 결합 부위 레퍼토리는, 고친화도 결합 부위에 인접한 뉴클레오타이드가 중첩되는(overlapping) 저친화도 부위를 만들어 in vivo TF 게놈 점유를 함께 조절함을 밝혔다.
- 저자들은 TF 결합이 개별 결합 부위가 아니라 다수의 중첩 결합 부위의 총합으로 결정된다는 모델을 제안한다.
- 이 중첩 결합 모델은 공유된 고친화도 부위를 놓고 벌이는 paralog TF 간 경쟁이, 서로 다른 수의 중첩 저친화도 부위를 만드는 인접 뉴클레오타이드에 의해 결정됨을 설명한다.
- 결정적으로, 이 모델은 단일 뉴클레오타이드 변화가 여러 중첩 부위를 동시에 변화시켜 유전자 발현과 질병을 포함한 인간 형질에 가산적으로(additively) 영향을 미친다는 점을 드러내어 비암호화(noncoding) 변이 효과에 대한 이해를 전환시킨다.

---

## Perspective
이 연구는 TF 특이성을 단일 모티프 매칭이 아니라 중첩된 저친화도 부위들의 정량적 합으로 재정의한다. 이는 비암호화 유전변이가 유전자 발현과 표현형에 미치는 효과를 예측하는 데 새로운 정량적 틀을 제공하며, GWAS에서 확인된 조절 변이의 기능적 해석에 직접 적용될 수 있다. PADIT-seq의 높은 민감도는 향후 다양한 TF 계열의 저친화도 결합 지형을 체계적으로 지도화하는 데 활용될 수 있을 것이다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
