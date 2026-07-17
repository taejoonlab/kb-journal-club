---
tags:
  - 2026-04
  - date/2026-04-01
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Cross-species gene redesign leveraging ortholog information and generative modeling

## Citation (NLM)
Akiyama M, Tashiro M, Huang Y, Uehara M, Kanzaki T, Itaya M, Kataoka M, Miyamoto K, Sakakibara Y. Cross-species gene redesign leveraging ortholog information and generative modeling. Nat Commun. 2026;17:2120. doi:10.1038/s41467-026-69966-0

**DOI:** [https://doi.org/10.1038/s41467-026-69966-0](https://doi.org/10.1038/s41467-026-69966-0)

---

## Background
이종(heterologous) 유전자 발현은 현대 생명공학의 핵심이지만, 서로 다른 생물은 codon usage bias가 다르다는 근본적 문제가 있다. 이를 극복하기 위한 codon optimization은 동의(synonymous) codon 교체에 국한되어 단백질 서열을 고정시키며, mRNA 이차구조·codon context·조절 motif·번역 동역학 등 다른 중요한 서열 특징을 무시하는 경우가 많다. 반면 자연적으로 진화한 오솔로그(ortholog) 유전자는 비동의 돌연변이, 삽입, 결실을 포함하여 서로 다른 숙주 맥락에 대한 기능적 적응을 담고 있다. 예컨대 Bacillus thuringiensis와 B. subtilis 오솔로그를 비교하면 약 43%의 codon이 아미노산 수준에서 다르다. 즉, 자연의 이종 유전자 전달 해법은 동의 codon 교체에 국한되지 않고 필요 시 단백질 서열 자체를 조정한다.

---

## Key Experiment Methods
1. **OrthologTransformer**: 대규모 오솔로그 유전자 데이터셋으로부터 종 간 유전자를 변환하도록 학습된 Transformer 기반 딥러닝 모델(encoder-decoder).
2. **학습 데이터**: OMA 데이터베이스(2138종) 기반 오솔로그 유전자 쌍.
3. **대규모 벤치마크**: OMA와 CodonTransformer(164종)에 모두 포함된 45개 세균 종에 대해 450개 source-to-target 종 조합(종당 10개 source) 평가; codon-level sequence identity를 지표로 사용.
4. **비교 대상**: 빈도 기반 conventional codon optimization 및 딥러닝 기법 CodonTransformer.
5. **개념 검증(proof of concept)**: OrthologTransformer로 재설계한 PETase를 Bacillus subtilis에서 발현시켜 효소 활성·발현량 평가.

---

## Results
- OrthologTransformer는 동의 codon 교체부터 아미노산 변화 돌연변이·indel까지 진화적 차이를 재현하면서 단백질 기능을 보존하는 표적 종 최적화 서열을 예측했다.
- 대규모 벤치마크에서 모든 source-to-target 조합에 대해 conventional codon optimization과 CodonTransformer를 능가했다(대체로 p < 1e-5).
- 유전체 맥락이 크게 다른 종 간 변환에서 표적 서열과의 codon-level identity가 크게 증가했다(예: B. subtilis↔I. sakaiensis에서 0.221→0.424; L. lactis↔T. thermophilus에서 0.157→0.467로 3배 이상).
- BLOSUM 기반 아미노산 유사도도 향상되었으며, 많은 변화가 화학적으로 유사한 보존적 치환이었다.
- 개념 검증에서, 재설계된 PETase는 codon-optimized 효소 대비 약 10배 많은 반응 산물을 생성하고 더 높은 발현 수준을 달성했다.

---

## Perspective
OrthologTransformer는 자연의 진화적 적응 패턴을 학습하여 동의 codon 교체를 넘어선 문맥 인식(context-aware) 유전자 설계를 가능하게 한다. 이는 AI 유도 유전자 설계를 통해 이종 발현 시스템의 효소 성능을 개선할 수 있음을 보여주며, 단백질 서열을 고정하는 기존 codon optimization의 근본적 한계를 극복하는 새로운 접근을 제시한다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
