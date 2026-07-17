---
tags:
  - 2026-01
  - date/2026-01-21
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-01.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Spatially resolved mapping of cells associated with human complex traits

## Citation (NLM)
Song L, Chen W, Hou J, Guo M, Yang J. Spatially resolved mapping of cells associated with human complex traits. Nature. 2025;641(8062):932-941. doi:10.1038/s41586-025-08757-x

**DOI:** [https://doi.org/10.1038/s41586-025-08757-x](https://doi.org/10.1038/s41586-025-08757-x)

---

## Background
질병 관련 세포의 공간적 분포를 파악하는 것은 질병 병리 이해에 중요하다. 공간 전사체(spatial transcriptomics, ST)는 세포의 원위치(native spatial position)에서 유전자 발현을 프로파일링하지만, 어떤 세포가 복합 형질(complex trait)이나 질병과 가장 관련되는지를 식별하고 그 공간 분포를 지도화하는 데는 큰 지식 공백이 있었다. 기존의 유전학 기반 방법들은 GWAS와 scRNA-seq를 통합해 형질 관련 세포를 찾을 수 있으나, scRNA-seq에는 세포 공간 위치 정보가 없어 공간 분포 지도화가 어렵고, ST 데이터에 그대로 적용하면 공간 좌표 모델링 부재와 높은 기술적 잡음으로 인해 검정력이 제한된다.

---

## Key Experiment Methods
1. **gsMap 개발**: 고해상도 ST 데이터와 GWAS 요약통계를 통합해 복합 형질 관련 세포를 공간적으로 지도화하는 방법(genetically informed spatial mapping of cells for complex traits). 각 spot 근처에서 높게 발현되는 유전자에 위치한 SNP가 형질과의 유전적 연관에 농축되는지를 평가.
2. **공간 정보 통합**: 그래프 어텐션(graph attention) 기반 정보 집계로 focal spot의 유전자 특이성 점수(GSS)를 인접 동질 spot 정보로 보강, 기술적 잡음에 대한 강건성 확보.
3. **P값 집계**: Cauchy combination test로 특정 세포 유형·조직·공간 영역 내 spot들의 P값을 집계.
4. **벤치마킹**: 25개 기관을 아우르는 배아 ST 데이터로 시뮬레이션 및 알려진 형질 연관 세포·영역의 재현으로 특이도·민감도 평가.
5. **뇌 응용**: 대규모 GWAS(평균 n≈315,000)를 갖는 30개 뇌 관련 형질을, 마우스 뇌 ST(보존 영역 중심)와 인간·마카크 피질 ST에 적용.

---

## Results
- gsMap은 시뮬레이션과 여러 기관에서 알려진 연관 재현을 통해 정확하고 강건함이 검증됨.
- 마우스 뇌에서 대부분 형질에 대해 피질(cortex)이 가장 높은 관련성을 보였고(IQ, 조현병(SCZ), 우울증 등), 글루타메이트성 신경세포(Glu-neuron)가 뇌 영역–형질 연관에 가장 크게 기여(중앙값 r=0.73). 파킨슨병은 도파민성 신경세포가 풍부한 흑질/복측피개영역(SN/VTA)과 강하게 연관.
- 인간 뇌 ST에서, 조현병 연관 글루타메이트성 신경세포의 공간 분포가 기분 형질(우울증)보다 인지 형질에 더 가깝게 닮음.
- 조현병 연관 글루타메이트성 신경세포는 배측 해마 부근에 분포하며 칼슘 신호·조절 유전자 발현이 상향 조절, 우울증 연관 신경세포는 심부 내측 전전두피질 부근에 분포하며 신경가소성·정신과 약물 표적 유전자 발현이 상향 조절.

---

## Perspective
gsMap은 GWAS를 ST에 통합하여 복합 형질·질병 관련 세포를 단일세포 해상도로 공간적으로 지도화하는 방법을 제공하며, 형질 관련 세포의 공간 분포와 관련 시그니처 유전자라는 새로운 생물학적 통찰을 가능하게 한다. 향후 다양한 조직·플랫폼의 ST 분석 도구에 통합되어 형질–세포 연관 탐색에 활용될 수 있다.

---

## Data Availability
코드는 [https://github.com/JianYang-Lab/gsMap](https://github.com/JianYang-Lab/gsMap)에서 자유롭게 이용 가능하며, 뇌 형질–세포 공간 연관 지도 결과는 [https://yanglab.westlake.edu.cn/gsmap](https://yanglab.westlake.edu.cn/gsmap)에서 제공된다. 데이터·코드 이용 가능성 진술은 논문 DOI(10.1038/s41586-025-08757-x)에 함께 제공된다. (본 연구는 공개된 ST 및 GWAS 데이터를 재사용하였다.)

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
