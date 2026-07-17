---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/SY
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Cell division during Xenopus gastrulation influences neuroectoderm patterning

## Citation (NLM)
Velloso I, Araujo R, Horb M, Abreu JG. Cell division during Xenopus gastrulation influences neuroectoderm patterning. Front Cell Dev Biol. 2026;14:1798565. doi:10.3389/fcell.2026.1798565

**DOI:** [https://doi.org/10.3389/fcell.2026.1798565](https://doi.org/10.3389/fcell.2026.1798565)

---

## Background
방향성 세포 분열(oriented cell division)은 조직 신장과 축 형성을 이끄는 근본적 형태형성 기전으로 부상하고 있다. *Xenopus laevis* 배아는 세포 분열 없이도 원장형성(gastrulation)과 신경배형성(neurulation)을 완료할 수 있다고 알려졌으나, 원장형성 시기 유사분열(mitosis)이 신경판(neural plate) 형성과 전후축(anterior–posterior, A–P) 패터닝에 기여하는 바는 명확하지 않았다. 저자들은 원장형성 초기 단계에 초점을 맞추어 세포 분열이 신경판 형성과 배축 패터닝에서 하는 역할을 체계적으로 규명하고자 했다.

---

## Key Experiment Methods
1. **세포 분열 차단**: Hydroxyurea + Aphidicolin(HUA)으로 DNA 합성을 억제. 서로 다른 발생 시기에 처리 — stage 9.5–12.5(원장형성), stage 13–25(신경배·꼬리싹 시기), stage 9.5–11.5. 대조군은 0.5% DMSO.
2. **표지 유전자 in situ hybridization**: xnot(축중배엽/척삭), myoD(측판중배엽), sox2(신경외배엽), bf1(전뇌 표지), krox20(후뇌 표지)로 배아 영역 패터닝 분석.
3. **면역세포화학**: Histone H2B, Phospho-Histone H3(Ser10)로 분열 세포 검출.
4. **핵-GFP 시간경과 영상(time-lapse)**: 형질전환 계통 NXR_0139 Xla.Tg(CMV:hist2h2be-GFP; CMV:mRFP)를 Zeiss light-sheet 7 현미경으로 3분 간격 10시간 촬영. 분열 방향 각도를 Fiji로 측정하여 rose plot, 평균 각도, 원형 표준편차, V-score(signed polarity index)를 산출.
5. **Keller explant**: 등쪽 변연대(DMZ) 샌드위치 외식편을 제작해 DIMZ와 DNIMZ의 세포 분열 방향성을 비교.

---

## Results
- 원장형성 시기(stage 9.5–12.5) HUA 처리는 원장형성·신경배형성 자체를 막지 않았으나(척삭·측판중배엽·신경관 형성 정상), 17개 중 14개 배아에서 신경 주름이 덜 두드러지고 신경 고랑이 얕은 비정상 신경배형성을 보였다.
- 원장형성 시기 세포 분열 차단은 stage 25 이후 심각한 머리·몸통 결함(좁은 머리, 짧은 몸통)을 90% 이상(n=34)에서 유발했다. 반면 stage 13–25(신경배·꼬리싹 시기) 차단은 머리·몸통 발생에 거의 영향을 주지 않아, 세포 분열의 필요성이 **원장형성 시기에 특이적**임을 보였다.
- stage 13 in situ에서 HUA 처리 배아는 sox2 영역의 전방부 형성이 저해되고, 전방 표지 bf1 발현이 감소하며 krox20이 100%(n=4) 소실되었다 — 전뇌·중뇌·후뇌 영역이 제대로 패터닝되지 않음. 반면 xnot(척삭)과 myoD(측판중배엽)는 정상이어서, 결함이 조직 형성 자체가 아닌 **신경 영역화(regionalization)**에 있음을 시사했다.
- 시간경과 영상에서 원장형성 외배엽 전반에 걸쳐 세포 분열이 풍부했고(총 6,081건 측정), 분열 속도는 원장형성이 진행되며 감소, 신경배형성에서 급감했다. 유사분열은 전 외배엽에서 강한 A–P 방향성을 보였으며(V-test p < 0.0001), 등쪽 영역의 A–P 정렬 강도가 좌·우 복부보다 유의하게 높았다(등쪽 vs 좌복부 p = 0.0049, 등쪽 vs 우복부 p < 0.0001). 등쪽 후방부가 가장 강한 정렬(0.83 vs 0.72, p < 0.0001)을 보여 등쪽-후방 편향이 확인됐다.
- Keller 외식편에서 DIMZ는 54회, DNIMZ는 141회 분열했고 DNIMZ가 훨씬 높은 A–P 정렬을 보여, 방향성 분열이 비함입 외배엽에서 두드러짐을 확인했다.

---

## Perspective
이 연구는 A–P 방향성 세포 분열을 척추동물 발생에서 신경판 신장과 전방 신경 패터닝에 필요한, 그동안 과소평가된 보존된 기전으로 제시한다. 세포 분열은 조직 형성 그 자체보다 초기 신경 영역화에 필수적이며, 이 초기 결함은 신경관 폐쇄에는 영향을 주지 않지만 꼬리싹·유생 시기에 뇌 기형으로 뒤늦게 드러난다. 미세뇌증(microcephaly) 관련 유전자들(ASPM, BRIT1, Cep215, NDE1)이 중심체·유사분열 기능과 연관된다는 점에서, *Xenopus* 신경판 형태형성은 뇌 기형의 세포 기전을 탐구할 매력적인 발생 창(window)이 될 수 있다. 저자들은 등쪽 배순(blastopore lip)의 Wnt/PCP 신호가 등쪽-후방 방향성 분열을 유도할 가능성을 제안하며, 방향성 분열이 신경판 신장을 A–P 방향으로 특이적으로 유도한다는 가설을 향후 검증 과제로 남겼다. 원 데이터는 요청 시 제공된다고 명시되었다(별도 등록번호 없음).

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
