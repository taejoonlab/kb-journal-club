---
tags:
  - 2026-02
  - date/2026-02-24
  - presenter/DW
extract: 2026-07-18
extract_file: extract/2026-02.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Scalable co-sequencing of RNA and DNA from individual nuclei

## Citation (NLM)
Olsen TR, Talla P, Sagatelian RK, Furnari J, Bruce JN, Canoll P, et al. Scalable co-sequencing of RNA and DNA from individual nuclei. Nat Methods. 2025;22(3):477-487. doi:10.1038/s41592-024-02579-x

**DOI:** [https://doi.org/10.1038/s41592-024-02579-x](https://doi.org/10.1038/s41592-024-02579-x)

---

## Background
유전형-표현형 관계를 직접 조사하는 이상적 기술은 RNA와 DNA를 유전체 전반에서 단세포 해상도로 동시에 분석할 수 있어야 한다. 그러나 기존 도구(DR-seq, G&T-seq, Simul-seq, SIDR 등)는 개별 세포를 수작업으로 다뤄 처리량이 낮고, 복잡한 종양·조직의 포괄적 분석에 필요한 규모를 갖추지 못했다. 저자들은 뉴클레오솜 고갈(nucleosome depletion) 후 DNA와 발현을 동시에 프로파일링하는 확장성 높은 방법 DEFND-seq를 제시한다.

---

## Key Experiment Methods
1. **DEFND-seq(DNA and Expression Following Nucleosome Depletion)** — 핵을 lithium diiodosalicylate로 뉴클레오솜 고갈·tagmentation한 뒤 개별 droplet으로 분리하여 mRNA와 gDNA를 각각 바코딩.
2. **10x Genomics 플랫폼 활용** — 뉴클레오솜 고갈 이후 단계를 10x Genomics Multiome/Chromium 상용 키트와 마이크로유체 기술로 수행하여 광범위한 접근성 확보.
3. **성능 벤치마킹** — BJ 섬유아세포에서 TSS enrichment, CV, unique fragment, Lorenz 곡선(GC·Tn5 삽입 편향 보정)으로 DNA 커버리지 균일성 평가.
4. **혼합종(mixed-species) 실험** — 7,900개 핵(2개 lane)을 프로파일링해 crosstalk 및 단핵 순도 평가.
5. **임상 시료 적용** — 세포주, 신선 및 보관 수술 시료에서 라이브러리 제작.

---

## Results
- DEFND-seq의 snDNA-seq 성분은 LAND 처리 대조군과 유사한 TSS enrichment, CV, unique fragment 성능을 보였고, CV(100-kb bins 0.6; 1-Mb bins 0.38)는 기존 단세포 DNA-seq 방법과 유사하되 세포당 리드 수는 200배 이상 적었다.
- DNA 라이브러리의 인트론·엑손·유전자간 영역 조성은 벌크 WGS와 유사했다.
- 혼합종 실험에서 collision rate 5.2%(추정 multiplet rate ~12.4%)를 보였으며, 유전자 발현과 gDNA 분석이 일치했다(인간 리드 비율이 높은 세포는 두 데이터 모두에서 일관).
- 수천 개의 개별 핵에서 고복잡도 mRNA·gDNA 라이브러리를 생성해, 유전자 발현을 copy number 및 단일염기변이(SNV)와 연결했다.

---

## Perspective
DEFND-seq는 널리 보급된 10x Genomics 컨트롤러 위에서 RNA·DNA 동시 프로파일링을 가능하게 하여, 체세포 모자이시즘, 종양 진화, 약물 저항성 등 기초·임상 질문에 폭넓게 적용될 수 있다. 상용 키트 호환성으로 접근성이 높은 반면, multiplet rate는 세포 유형·농도·로딩 밀도에 의존한다는 점이 한계로 남는다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
