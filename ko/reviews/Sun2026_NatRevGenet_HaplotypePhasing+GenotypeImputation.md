---
tags:
  - 2026-04
  - date/2026-04-15
  - presenter/CJW
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Advances in haplotype phasing and genotype imputation

## Citation (NLM)
Sun Q, Li Y. Advances in haplotype phasing and genotype imputation. Nat Rev Genet. 2026;27(2):155-169. doi:10.1038/s41576-025-00895-2

**DOI:** [https://doi.org/10.1038/s41576-025-00895-2](https://doi.org/10.1038/s41576-025-00895-2)

---

## Overview
Haplotype phasing(어떤 유전 변이가 같은 염색체에 존재하는지 결정)과 genotype imputation(관측되지 않은 유전형 추론)은 전장유전체연관분석(GWAS) 등 유전체 분석에서 유전체 커버리지를 높이는 필수 단계가 되었다. 전장유전체·엑솜 시퀀싱 비용 하락과 array genotyping 확산으로 유전형 데이터는 급증했으나, 이들은 모두 '위상 미결정(unphased)' 상태이다. 본 리뷰는 비혈연(unrelated) 개인을 대상으로 한 phasing 및 imputation의 최근 방법론적 발전을 정리하고, 도구 선택·품질관리·데이터 프라이버시·참조 패널 선택 등의 실무적 고려사항을 논하며, 장기 서열(long-read) 시퀀싱 시대의 발전과 미래 방향을 다룬다. (혈연 데이터 전용 방법, HLA imputation은 다루지 않는다.)

---

## Key Topics
1. **Haplotype phasing 방법 발전**: HMM(hidden Markov model)과 PAC(product of approximate conditionals) 프레임워크(Li-Stephens)가 여전히 주류. Eagle2, Beagle5, SHAPEIT5가 최신 표준.
2. **계산 효율 개선**: positional Burrows–Wheeler transform(PBWT)이 참조 haplotype 수에 대해 계산 복잡도를 quadratic에서 linear로 낮춘 이정표. Eagle2/Beagle5/SHAPEIT의 서로 다른 PBWT 활용.
3. **희귀 변이 phasing**: Beagle5의 2단계(공통 변이 scaffold 후 희귀 변이), SHAPEIT5의 3단계(공통 변이·비단일 희귀 변이·singleton; singleton은 IBD 공유 패턴 활용).
4. **Genotype imputation 방법**: minimac4, IMPUTE5, Beagle5 등 PAC 기반 HMM. 대규모 imputation 참조 패널 구축과 web 기반 imputation 서버.
5. **실무적 고려사항**: 도구 선택(phasing 정확도/switch error 기반), 품질관리 필터, 데이터 프라이버시, 참조 패널 선택.
6. **Long-read 시대의 phasing/imputation** 및 **미래 전망**.

---

## Key Findings
- HMM+PAC 프레임워크가 현재 사용되는 대부분의 phasing·imputation 방법의 기반을 이루며, 계산 부담은 참조 haplotype 수에 따라 이차적으로 증가하므로 계산 효율 개선이 현대 방법의 핵심 초점이었다.
- PBWT는 haplotype 데이터 압축과 효율적 haplotype matching을 가능하게 하여 현대 phasing/imputation의 확장을 이끈 핵심 알고리즘이다.
- 시퀀싱 데이터 증가로 희귀 변이가 급증하면서, 공통 변이와 다른 접근이 필요해졌고 다단계 phasing 전략(Beagle5, SHAPEIT5)이 이를 해결했다.
- Web 기반 imputation 서버는 참조 패널의 개인 수준 유전형 데이터에 대한 직접 접근 없이 서비스를 제공하여 커뮤니티에 중요한 자원이 된다.
- 장기 서열 시퀀싱 기술은 이 분야에 새로운 기회를 가져오고 방법론적 발전을 이끌 것으로 전망된다.

---

## Perspective
Phasing과 imputation은 array genotyping 기반 대규모 GWAS의 표준 관행으로 자리잡았으며, 최신 도구들은 커지는 샘플 규모와 빠르게 발전하는 시퀀싱 기술에 맞춰 지속적으로 진화해 왔다. 이러한 발전을 충분히 활용하려면 연구자는 도구 선택, 품질관리, 프라이버시, 참조 패널 선택 등 여러 실무적 사항을 신중히 고려해야 한다. 앞으로 long-read 시퀀싱이 새로운 기회를 제공하며 방법론 발전을 견인할 것이다.

---

## Key References
- Li N, Stephens M. HMM+PAC 프레임워크(Li-Stephens 모델) — 현대 phasing/imputation의 이론적 기반.
- Durbin R. Positional Burrows–Wheeler transform (PBWT) — 효율적 haplotype matching의 이정표.
- Eagle2, Beagle5, SHAPEIT5 — 최신 haplotype phasing 표준 도구.
- minimac4, IMPUTE5, Beagle5 — 대표적 genotype imputation 방법.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
