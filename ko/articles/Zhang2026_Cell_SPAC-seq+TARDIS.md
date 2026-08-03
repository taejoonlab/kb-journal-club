---
tags:
  - 2026-07
  - date/2026-07-27
  - presenter/AH
  - RawDataAvailable
extract: 2026-08-03
extract_file: extract/2026-07.txt
raw_data:
  - "GSA: CRA023189 (spatial transcriptomics, bulk RNA-seq, Perturb-seq datasets)"
log:
  - "2026-08-03 · create · Claude Sonnet 5 (Claude Code)"
---

# Uncovering spatially resolved functional genomics with CRISPR screen sequencing

## Citation (NLM)
Zhang H, Zhang Z, Wang P, Xu T, Chen X, Zhao Y, et al. Uncovering spatially resolved functional genomics with CRISPR screen sequencing. Cell. 2026;189(17):4594-4618. doi:10.1016/j.cell.2026.04.049

**DOI:** [https://doi.org/10.1016/j.cell.2026.04.049](https://doi.org/10.1016/j.cell.2026.04.049)

---

## Background

공간전사체(spatial transcriptomics)는 조직 맥락 안에서 유전자 발현 패턴, 세포 군집, 세포 간 상호작용을 연구할 수 있게 해주었지만, 유전자 섭동(perturbation)을 공간적 표현형·신호전달 경로와 직접 연결하는 도구는 부족했다. 기존 CRISPR 스크린은 유전자 기능을 세포 성장·생존·마커 발현과 같은 표현형에 연결해 왔고, Perturb-seq/CROP-seq 등 단일세포 CRISPR 스크린이 이를 전사체 수준으로 확장했지만, 공간 정보는 결여되어 있었다. 이미징 기반 방법으로 sgRNA를 공간적으로 검출하려는 시도는 있었으나, 시퀀싱 기반의 고처리량 공간 CRISPR 스크린과 전체 전사체(whole-transcriptome) 판독을 동시에 구현한 사례는 없었다. 저자들은 이 공백을 메우기 위해 시퀀싱 기반 공간 CRISPR 스크린 플랫폼(SPAC-seq)과 이를 분석하기 위한 통계 툴킷(TARDIS)을 개발했다.

---

## Key Experiment Methods

1. **SPACseq 플라스미드 설계**: 레트로바이러스 기반 플라스미드로, GFP 마커·U6 프로모터 기반 sgRNA 카세트를 GFP mRNA 내부에 임베딩하여 별도 바코딩 없이 sgRNA와 발현 정보를 함께 포착하도록 설계.
2. **이중 검출 전략**: (1) mRNA-임베딩 방식(Stereo-seq의 poly(dT) 프로브와 호환) 및 (2) sgRNA 스페이서/스캐폴드에 특이적인 직접 캡처(direct-capture) 프로브 방식(Visium HD와 호환)을 모두 구현해 다양한 공간전사체 플랫폼에 적용 가능하도록 설계.
3. **벤치마킹**: CROP-seq 대비 형질도입 효율, KO 효율(75.19% vs 85.2%), sgRNA 발현량(9.08배 상승), genomic DNA 시퀀싱과의 상관관계(mini-pool 및 9,040-sgRNA 라이브러리에서 Pearson ρ 0.94–0.997)를 비교 검증.
4. **생체 내(in vivo) CRISPR 스크린**: MC38-Cas9 피하 종양 모델에서 735개 유전자·1,520개 sgRNA 라이브러리를 이용한 스크린, 그리고 정맥 주사 후 폐 전이 모델에서의 공간 전이 스크린을 수행.
5. **TARDIS 통계 툴킷 개발**: 공간 sgRNA 리드를 전사체와 정렬하고, 전역 효과 및 국소 섭동 농축(local perturbation enrichment)을 통계적으로 모델링하며, 하위 공간 경로 분석을 수행하는 Python/R 기반 파이프라인.
6. **기능 검증**: sgIcam1 섭동에 따른 면역세포 침윤·GSEA 분석, CD8+ T세포에서 Cd44 KO에 따른 RNA-seq/침윤 분석, in silico 스크린 + Perturb-seq + SPAC-seq를 결합한 Bhlhe40 섭동 검증(체외 살해 분석, 생체 내 종양 성장 모델 포함).

---

## Results

SPAC-seq는 Visium HD와 Stereo-seq 두 플랫폼 모두에서 유전체 sgRNA 카운트와 mRNA-임베딩/직접-캡처 sgRNA 카운트 간 높은 상관관계(ρ = 0.94–0.997)를 보였으며, 1,520개 sgRNA 라이브러리에서 종양 절편당 최대 91.64%의 sgRNA를 회수했다. 단일세포 수준에서도 95.54%의 sgRNA 카운트가 세그먼트된 단일세포 경계에 정확히 할당되었다. 폐 전이 스크린에서는 Icam1 소실이 TME 내 면역억제성 니치(niche) 형성을 통해 종양 전이를 촉진함을 발견했으며, sgIcam1 종양은 대조군 대비 CD3+CD8+ T세포 침윤이 유의하게 감소했다. CD8+ T세포 스크린에서는 Cd44가 대식세포의 Spp1과 상호작용하여 T세포의 공간적 표현형을 조절함을 확인했고, Bhlhe40 섭동이 T세포의 종양 실질 침윤을 감소시켜 항종양 면역을 저해함을 확인했다(기존 벌크 CRISPR 스크린에서 보고된 것과 반대 방향의 결과).

---

## Perspective

SPAC-seq와 TARDIS는 단일세포 해상도에서 공간적으로 분해된(spatially resolved) 기능유전체학 연구를 가능케 하는 확장 가능한 플랫폼으로, 종양미세환경(TME) 내 리간드-수용체 상호작용, 경로 조절, 세포 위치화(localization) 메커니즘을 규명하는 데 유용하다. 저자들은 direct-capture 전략이 CRISPRa/i, ORF 스크린 등 다양한 공간 바코딩 섭동 전략과도 호환될 수 있다고 제안하며, 대식세포 등 다른 면역세포나 다양한 조직·질환 맥락으로 확장 적용될 수 있다고 전망한다. 다만 SPACseq 플라스미드의 KO 효율이 CROP-seq의 이중-sgRNA 설계보다 낮다는 한계가 있어, 향후 KO 효율 개선 연구가 필요하다.

---

## Data Availability

**본 연구가 생성·기탁한 원시 데이터:**
- GSA (Genome Sequence Archive, NGDC): CRA023189 (공간전사체, bulk RNA-seq, Perturb-seq 데이터셋)

**본문에 인용된 기타 accession (외부·재사용 데이터):**
- GEO: GSE123813, GSE117988, GSE118056, GSE120575, GSE115978 (공개 면역치료 scRNA-seq 데이터)

---

*Processed by **Claude Sonnet 5** (Claude Code) on 2026-08-03*
