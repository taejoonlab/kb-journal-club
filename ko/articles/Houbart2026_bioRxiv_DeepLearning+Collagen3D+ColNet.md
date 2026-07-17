---
tags:
  - 2026-07
  - date/2026-07-13
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-07.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Deep learning enables feature extraction of 3D collagen architecture in cleared fibrotic tissues

## Citation (NLM)
Houbart W, Schelfaut L, Vavladeli AD, Borges N, Boelens M, Brenis Gómez CM, et al. Deep learning enables feature extraction of 3D collagen architecture in cleared fibrotic tissues. bioRxiv. 2026. doi:10.64898/2026.02.25.707675

**DOI:** [https://doi.org/10.64898/2026.02.25.707675](https://doi.org/10.64898/2026.02.25.707675)

---

## Background
Light-sheet fluorescence microscopy(LSFM)는 크고 투명화(cleared)된 조직의 깊은 광학 절편(optical sectioning)을 가능하게 한다. 그러나 collagen이 풍부한 조직의 효과적 투명화는 여전히 기술적 난제이며, 3차원 영상과 collagen 구조의 계산적 분석을 통합한 표준화된 워크플로가 부재하다. Collagen은 인체에서 가장 풍부한 단백질군(총 단백질의 최대 30%)으로 세포외기질(ECM)의 구조적 근간이자 조직 항상성 조절자이며, 과도한 침착은 다양한 섬유화(fibrosis) 질환과 암 진행에 관여한다. Collagen 구조는 2D로는 온전히 포착하기 어려워 3D 접근이 필요하다.

---

## Key Experiment Methods
1. **최적화된 조직 투명화**: DISCO 기반 clearing에 Fast Green FCF를 도입하여 collagen을 표지, collagen이 조밀한 조직의 광학적 투명화 달성.
2. **볼륨 light-sheet 영상**: Benchtop mesoSPIM 플랫폼으로 고해상도 volumetric 데이터셋 획득; Schmidt-Voigt objective를 이용한 two-photon 현미경으로 다중모달 collagen 영상 교차검증.
3. **ColNet**: 대용량 volumetric 데이터의 collagen fiber 자동 분할(segmentation)을 위한 U-Net 모델. 오픈소스 ZeroCostDL4Mic / DL4MicEverywhere 기반으로 구축.
4. **적용 표본**: 실험적 desmoid 종양(collagen-dense proxy), 인간 피부 생검, 섬유화된 마우스 폐·간 조직(FFPE 시료 포함).

---

## Results
- Fast Green FCF를 결합한 DISCO 기반 clearing으로 desmoid 종양, 인간 피부 생검, 섬유화 마우스 폐·간(FFPE 포함)에서 collagen 구조의 광학적 투명화와 전체 3D 시각화를 달성했다.
- mesoSPIM으로 획득한 volumetric 데이터는 two-photon 현미경 다중모달 영상으로 검증되었다.
- ColNet은 재학습이나 하이퍼파라미터 조정 없이 다양한 인간·마우스 조직에 걸쳐 견고한 일반화(generalization) 성능을 보이며 collagen fiber를 자동 분할했다.
- 종양 미세환경에서 collagen network가 더 조밀하게 조직화되는 등 구조적 특징을 정량적으로 포착할 수 있었다.

---

## Perspective
본 연구는 최적화된 투명화, volumetric light-sheet 영상, 딥러닝 기반 특징 추출을 통합한 파이프라인을 제시하여, 섬유화 맥락에서 세포-ECM 동역학의 정량적 평가를 위한 기반을 마련한다. ColNet의 조직 간 일반화 능력은 재학습 부담 없이 폭넓은 적용 가능성을 시사한다. Preprint(미동료심사)이며 향후 정량 지표의 임상·생물학적 해석 확장이 과제로 남는다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
