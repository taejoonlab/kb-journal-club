---
tags:
  - 2026-06
  - date/2026-06-01
  - presenter/TY
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Artificial intelligence-driven whole-brain cell mapping with highly multiplexed in situ hybridization

## Citation (NLM)
Murakami TC, Xia M, Maeda Y, Yin Y, Barbano PE, Lin Z, Mano T, Tainaka K, Reiter S, Heintz N. Artificial intelligence-driven whole-brain cell mapping with highly multiplexed in situ hybridization. Neuron. 2026;114(8):1380-1398. doi:10.1016/j.neuron.2025.12.027

**DOI:** [https://doi.org/10.1016/j.neuron.2025.12.027](https://doi.org/10.1016/j.neuron.2025.12.027)

---

## Background
장기를 서로 다른 세포 유형의 통합 네트워크로 이해하는 것은 의학의 핵심 과제다. 3차원 단일세포 해상도 영상은 발생·질병 연구에서 장기 수준과 세포 수준을 잇기 시작했으나, (1) 광범위한 분자 마커를 염색하지 못하고 (2) 세포 집단을 정밀하게 정량할 분석 체계가 없다는 한계가 있었다. mRNA sequencing이나 spatial transcriptomics는 두꺼운 조직에서 확장성이 부족해 volume 재구성 시 불연속(gap) 데이터를 만든다. 저자들은 온전한 장기 전체에서 다중 mRNA를 시각화하고 세포를 정량하는 도구를 목표로 했다.

---

## Key Experiment Methods
1. **mFISH3D**: fluorescence in situ hybridization을 반복 적용하는 고다중(highly multiplexed) whole-mount 염색법으로, 온전한 마우스 뇌에서 10종 mRNA를 3D로 시각화. FISH 반응의 화학적 기반을 분해적으로 분석하여 delipidation, primary hybridization, HCR amplification, clearing 4단계를 최적화·단순화.
2. **화학적 최적화**: 고온 MeOH delipidation, RNA 보호형 hybridization 조건, 0.2% H₂O₂ 표백을 통한 다회차(multi-round) 영상 지원.
3. **ZenCell (AI 워크플로)**: self-supervised pre-training(pre-trained ViT)을 활용해 제한된 수동 라벨로도 정확한 세포 분할(segmentation)을 달성하는 딥러닝 기반 장기 전체 분석 플랫폼.
4. **적용 검증**: 마우스 뇌·배아·신장, 오징어(squid) 뇌, 그리고 보관된 성인 인간 대뇌피질 등 다양한 표본에 적용; 약리학적 자극 후 Fos 매핑으로 세포유형 특이 활성 세포 집단 분석.

---

## Results
- mFISH3D는 온전한 마우스 뇌에서 10-plex 3D ISH를 가능하게 했고, 화학적 분해 분석을 통해 기존 heuristic 기반 프로토콜(예: TRISCO)보다 빠르고 향상된 염색을 구현했다.
- Self-supervised pre-training은 제한된 수동 라벨 조건에서 분할 성능을 향상시켰다.
- ZenCell 플랫폼으로 분석한 마우스 뇌에서 약리학적 교란에 의해 활성화되는 고유한 세포 집단을 확인했다(Fos 매핑, 세포유형 특이성).
- 보관된 성인 인간 조직에서도 고대비 mRNA 염색을 산출하여 인간 조직 적용 가능성을 보였다.
- H₂O₂ 농도가 낮아(0.2%) 조직 손상이 관찰되지 않았고, 염색·표백 과정에서 clearing에 따른 전반적 수축 외 뚜렷한 조직 변형이 없었다.

---

## Perspective
mFISH3D는 FISH 반응의 화학적 기반을 규명해 단순한 분자 조성으로 whole-organ 3D FISH를 실현했으며, 여기에 ZenCell AI 분석을 결합해 대용량 조직에서 세포 생태계를 체계적으로 정량하는 틀을 제공한다. 이는 질병에서의 선택적 세포 취약성(selective cell vulnerability) 연구에 강력한 접근을 열어준다. HCR amplification에 여전히 의존하므로 더 민감한 증폭 전략, 더 두꺼운 조직으로의 확장이 향후 과제로 남는다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
