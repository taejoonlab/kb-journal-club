---
tags:
  - 2026-07
  - presenter/TK
extract: 2026-07-20
extract_file: extract/2026-07.txt
log:
  - "2026-07-20 · create · Claude Sonnet 5 (Claude Code)"
---

# Visualizing structure and transitions in high-dimensional biological data

## Citation (NLM)
Moon KR, van Dijk D, Wang Z, Gigante S, Burkhardt DB, Chen WS, Yim K, van den Elzen A, Hirn MJ, Coifman RR, Ivanova NB, Wolf G, Krishnaswamy S. Visualizing structure and transitions in high-dimensional biological data. Nat Biotechnol. 2019 Dec;37(12):1482-1492. doi:10.1038/s41587-019-0336-3

**DOI:** [https://doi.org/10.1038/s41587-019-0336-3](https://doi.org/10.1038/s41587-019-0336-3)

---

## Background
단일세포 전사체 등 고처리량 기술로 생성되는 고차원 생물학 데이터가 급증하면서, 결과를 직관적으로 해석할 수 있는 충실한 저차원 시각화의 필요성이 커지고 있다. 기존 방법들은 서로 다른 약점을 가진다: PCA는 전역 구조는 보존하지만 미세한 국소 구조를 놓치고 노이즈를 제거하지 못하며, t-SNE는 국소 구조는 잘 잡지만 전역 관계를 왜곡한다. Diffusion map은 구조를 잘 학습하고 노이즈도 제거하지만, 정보가 2~3차원 시각화에 적합하지 않은 고차원에 인코딩된다. 또한 다수의 방법이 수십만~수백만 세포 규모의 데이터에 확장되지 못하거나, 데이터를 트리·클러스터 등 고정된 기하 구조에 강제로 맞춰 잘못된 가정일 경우 오해를 유발할 수 있다. 저자들은 국소·전역 구조를 동시에 보존하고, 노이즈를 제거하며, 강한 구조적 가정 없이 대규모 데이터에도 확장 가능한 시각화 방법을 목표로 개발하였다.

---

## Key Experiment Methods
1. **PHATE 알고리즘**(Potential of Heat-diffusion for Affinity-based Transition Embedding): 3단계로 구성된 시각화용 차원축소 방법. (1) 조정 가능한 α-decay 커널을 유클리드 거리에 적용해 국소 유사도 인코딩, (2) 국소 유사도를 Markov 랜덤워크로 확산시켜 다단계 확산 확률(diffusion probability)을 얻고, 데이터 포인트 쌍 간 정보이론적 **potential distance**(확산 확률 분포 간 divergence) 계산, (3) potential distance를 metric MDS로 2~3차원에 임베딩.
2. **DEMaP(denoised embedding manifold preservation) 지표**: 노이즈 없는 시뮬레이션 정답 데이터의 geodesic distance와, 노이즈가 섞인 데이터에서 복원한 저차원 임베딩의 유클리드 거리를 비교하는 새로운 벤치마크 지표로, 구조 보존과 노이즈 제거 능력을 동시에 정량화.
3. **12개 기존 차원축소 방법과의 벤치마킹**(PCA, t-SNE, UMAP, Isomap, diffusion maps, LLE, MDS, Monocle2, force-directed layout 등)을 Splatter로 시뮬레이션한 scRNA-seq 데이터 100세트(가지형 50, 클러스터형 50)에서 다양한 노이즈·dropout·서브샘플링 조건으로 비교, 알려진 구조를 가진 실제 단일세포 데이터셋 5종에서 정성적 비교도 수행.
4. **확장 가능한 PHATE 구현**: landmark subsampling, sparse matrix, randomized matrix decomposition을 이용해 130만 세포(2.5시간), 180만 노드 네트워크(12분) 규모까지 처리 검증.
5. **가지(branch)/분지점(branch point)/말단점(end point) 추출**: 국소 고유차원(intrinsic dimensionality)으로 분지점을, diffusion component의 극값으로 말단점을, 이웃 거리의 상관/역상관으로 가지 소속을 판정.
6. **신규 배아체(embryoid body, EB) scRNA-seq 데이터 적용**: 27일간의 분화 시간경과에 걸쳐 채취한 인간 배아줄기세포 약 31,000개(분석에는 16,825개 사용)를 대상으로, PHATE가 제안한 희귀 아집단을 표면 마커 기반 FACS로 실험적으로 검증. 그 외 mass cytometry(CyTOF), Hi-C 염색체 구조, 인간 장내 미생물총 데이터에도 적용.

---

## Results
PHATE는 24개 벤치마크 비교 중 22개에서 최고 DEMaP 점수를 기록해, 차순위인 UMAP(24개 중 2개에서만 1위)을 비롯한 모든 비교 방법을 능가했으며, 클러스터 구조 보존(adjusted Rand index) 측면에서도 t-SNE, UMAP, PCA와 동등하거나 더 우수했다. 실제 단일세포 데이터셋에 대한 정성적 비교에서 PHATE는 국소 가지/클러스터가 하나의 일관된 전역 구조 안에 연결된, 깨끗하고 노이즈가 제거된 시각화를 제공한 반면, t-SNE는 전역 구조를 조각내고 PCA는 미세한 국소 구조를 가려버렸다. 인간 EB 분화 데이터셋에 적용한 결과, PHATE는 사전 구조 가정 없이 scRNA-seq 데이터만으로 외배엽·중배엽·내배엽 등 모든 예상 배엽 계통과 분지점을 해석해냈고, 기존에 보고되지 않은 3개 아집단을 새로 발견했으며 이를 표면 마커(예: 심장 전구세포의 CD82/F3, 신경능선세포의 ITGA4)를 이용한 실험으로 검증했다. PHATE는 전사체 데이터가 아닌 데이터 유형에서도 의미 있는 구조를 드러냈다: Hi-C 데이터에서 염색체 단위 조직화, 장내 미생물총 데이터에서 신체 부위·enterotype에 따른 개체 클러스터링, iPSC CyTOF 데이터에서 분화 궤적 등. 확장형 구현은 130만 세포 데이터셋을 2.5시간, 180만 노드 네트워크를 12분 만에 처리했다.

---

## Perspective
PHATE는 국소 구조 보존, 전역 구조 보존, 노이즈 제거, 확장성을 동시에 만족시키는 시각화 방법을 제안함으로써, 기존 도구(PCA, t-SNE, diffusion map)가 각각 일부만 충족하던 문제를 해결한다. 함께 실린 *Nature Biotechnology* News & Views 해설(Vallejos, 2019)은 PHATE가 UMAP·t-SNE 대비 갖는 핵심 강점으로 명시적인 정보기하학적 노이즈 제거 단계를 꼽으며, 이는 scRNA-seq 데이터 특유의 높은 기술적 노이즈를 고려할 때 특히 유용하다고 평가한다. 다만 UMAP 대비 우위가 항상 크지는 않다는 점도 지적한다(DEMaP 24개 비교 중 PHATE가 22개에서 1위였지만 UMAP도 경쟁력을 보임). PHATE는 엄밀한 궤적추론(trajectory inference) 방법이라기보다 범용 시각화·탐색 도구이므로, 단일세포 분석 파이프라인의 초기 탐색 단계 — 예컨대 후속 검증을 위한 희귀 아집단·분지점 후보 발굴 — 에 적합하며, 전사체 이외에도 Hi-C, CyTOF, 미생물총 등 폭넓은 고차원 생물학 데이터 유형에 적용 가능하다는 점에서 활용 범위가 넓다.

---

*Processed by **Claude Sonnet 5** (Claude Code) on 2026-07-20*
