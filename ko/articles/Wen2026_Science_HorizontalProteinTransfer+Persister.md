---
tags:
  - 2026-06
  - date/2026-06-29
  - presenter/SSY
extract: 2026-07-18
extract_file: extract/2026-06.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Antibiotics stimulate protein transfer to persister cells

## Citation (NLM)
Wen AX, Bos J, Panda D, Hagstrom KM, Singh S, Mageswaran SK, Wang X, Hu B, Welch KT, Cooke MB, Halliday JA, Deus Ramirez L, Martinez AE, Chang YW, Weitz DA, Herman C. Antibiotics stimulate protein transfer to persister cells. Science. 2026;392:eadx3972. doi:10.1126/science.adx3972

**DOI:** [https://doi.org/10.1126/science.adx3972](https://doi.org/10.1126/science.adx3972)

---

## Background
세균 세포는 DNA나 신호 분자 같은 생물학적 물질을 서로 교환하여 항생제 노출과 같은 스트레스 환경에 적응한다. 수평적 유전자 전달(horizontal gene transfer)이 항생제 내성 유전자를 퍼뜨린다는 사실은 잘 알려져 있으나, 수평적 단백질 전달(horizontal protein transfer, HPT)의 기전과 효과에 대해서는 훨씬 덜 이해되어 있다. 단백질을 함유하는 세균 막소포체(membrane vesicle)가 HPT의 매개체로 제안되었고, 항생제 처리가 소포체 생산을 자극한다는 점에서 소포체가 항생제 생존에 역할을 할 가능성이 제기되었다. 그러나 소포체 매개 단백질 전달의 증거는 간접적·상관적 수준에 머물러 다른 기전을 배제하기 어려웠다. 저자들은 전달 사건을 직접 검출할 수 있는 민감하고 특이적인 방법이 필요하다고 보았다.

---

## Key Experiment Methods
1. **Cre-loxP 유전자 추적 시스템**: *Escherichia coli*에 공여체(donor)와 수용체(recipient) 균주를 구축. 공여체는 galK 결손(Gal−)에 arabinose 유도성 Cre recombinase를 발현하고, 수용체는 반전된 galK가 대향 loxP 부위로 둘러싸여 있어, Cre가 전달되면 loxP 재조합으로 galK가 복원되어 갈락토스 배지에서 성장(Gal+)한다.
2. **항생제 유도**: ciprofloxacin(MAC 8.5 ng/ml)과 carbenicillin(MAC 5 μg/ml) 처리로 전달 빈도 변화 측정. *Pseudomonas putida* → *E. coli* 종간 전달도 시험.
3. **단백질 vs DNA/mRNA 판별**: Cre에 SsrA 분해 태그를 부착(cre-ssrA)하고 ΔclpP 배경에서 복원, 정제 Cre DNA·단백질 처리, 여과 및 세포 접촉 비의존성 검증.
4. **소포체 특성 분석**: 초원심분리와 밀도구배 초원심분리(DG-UC)로 분획(F1–F10) 분리, FM4-64 지질 염색, cryo-ET, cryo-CLEM, SIM, nano-flow cytometry, 질량분석(mass spectrometry), 지질체학(lipidomics).
5. **Psp 스트레스 반응 유전학**: ΔpspA, Δpsp, PspC 과발현, PspF G94E 변이체로 소포체 형성 및 흡수 조절 분석.
6. **단일세포 전사체(scRNA-seq)**: loxP-mScarlet 형광 리포터 수용체를 공여체와 공동배양 후 약 16,000 세포 분석. HipA, HipA7 조작으로 항생제 지속성(persistence) 연관성 검증.

---

## Results
- 공동배양 시 Gal+ 콜로니가 3.4 × 10⁻⁷ 빈도로 출현했고, ciprofloxacin은 전달 빈도를 4000배 이상(~1.4 × 10⁻³), carbenicillin은 약 70배 증가시켰다. 유도 효과는 공여체와 수용체 모두 처리했을 때 시너지를 보였다.
- cre-ssrA 공여체에서 전달이 소실되고 ΔclpP 배경에서 복원되어, 전달되는 것은 DNA/mRNA가 아닌 **Cre 단백질**임을 확인했다. 세포 접촉 없이도(무세포 상등액) 전달이 일어나 접촉 비의존적이었으며, Cre는 100–1000 kDa 사이의 큰 복합체와 결합한 형태였다.
- 전달 활성은 저밀도 분획 F2–F3(부력밀도 1.13–1.16 g/ml)에 집중되었고, cryo-ET로 소포체가 확인되었다. Cre-mVenus 신호는 FM4-64+ 소포체와 배타적으로 공존해 **막소포체 매개 전달**임을 입증했다.
- 질량분석 결과 F2–F3 소포체는 ESCRT-III 초과족 막재형성 단백질 **PspA**를 함유했고, 내막·세포질 단백질을 포함해 단순 외막 출아 소포체와 다른 특성을 보였다. Psp 스트레스 반응(phage shock protein)을 결손(Δpsp)시키면 전달 소포체 생산과 활성이 소실되었다(상등액 전달 8000배 이상 감소).
- 반대로 수용체에서는 Psp 반응이 **억제**되어야 단백질 흡수가 가능했다(ΔpspA 흡수 5000배 이상 감소, Δpsp로 완전 회복). scRNA-seq에서 단백질 수용 능력이 있는 cluster 3 세포는 6S RNA(ssrS), relA/spoT/hipA 등 번역 억제·휴면(dormancy) 표지를 높게 발현하고 리보솜 유전자를 하향조절했다.
- HipA는 (p)ppGpp 매개 번역 억제를 통해 Psp를 억제하여 단백질 수용 능력을 높였고, 단백질을 흡수한 Gal+ 세포는 지연된 세포 분열과 40% 이상의 높은 항생제 지속성(Gal−보다 약 28배)을 보였다.

---

## Perspective
이 연구는 세균 간 막소포체 매개 수평적 단백질 전달의 **직접적 증거**를 처음 제시했다. 항생제는 등유전적(isogenic) 세균 집단을 소포체를 생산하는 공여체와 단백질을 수용하는 지속체(persister)로 분화시키며, 번역이 감소한 지속체가 활발한 이웃으로부터 단백질을 획득해 생존한다는 새로운 기전을 밝혔다. Psp 반응과 HipA가 공여체·수용체에서 상반된 방향으로 작용한다는 점은 세포 상태 분화의 분자 논리를 제공한다. 수평적 단백질 전달을 억제하거나 활용하면 지속체를 제거하는 새로운 전략을 개발할 수 있을 것이다. 다만 RNA-seq은 참조 유전체(NC_000913.3) 정렬 및 코드 저장소만 언급되어 있어, 임상 균주·생체 내 조건으로의 일반화는 후속 검증이 필요하다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
