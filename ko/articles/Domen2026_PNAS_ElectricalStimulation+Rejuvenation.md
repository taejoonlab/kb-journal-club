---
tags:
  - 2026-06
  - date/2026-06-15
  - presenter/TY
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-06.txt
raw_data:
  self_deposited:
    - "PRJNA1219309 (NCBI SRA/BioProject) — B. schlosseri whole-transcriptome sequencing 데이터"
  reused:
    - "GSE104079, GSE27536, GSE120862, GSE83578, GSE111555, GSE99963, GSE144304, GSE28998 (GEO) — 비교에 사용된 포유류 운동/면역대사 데이터셋"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Electrical stimulation promotes longevity and regeneration in a colonial chordate

## Citation (NLM)
Domen J, Voskoboynik Y, Levy T, Domen EM, Ishizuka KJ, Palmeri KJ, Anselmi C, Rolander T, Neff NF, Detweiler AM, Weissman IL, Gandy KL, Sahoo D, Voskoboynik A. Electrical stimulation promotes longevity and regeneration in a colonial chordate. Proc Natl Acad Sci U S A. 2026;123(22):e2610968123. doi:10.1073/pnas.2610968123

**DOI:** [https://doi.org/10.1073/pnas.2610968123](https://doi.org/10.1073/pnas.2610968123)

---

## Background
내인성 생체전기 전류(bioelectric current)는 발생과 재생을 조절하지만, 이것이 개체 수준의 수명 및 줄기세포 매개 복구에 미치는 영향은 잘 알려져 있지 않다. 저자들은 군체성 척삭동물(colonial chordate)인 Botryllus schlosseri를 모델로, 임상적으로 안전한 짧은 박동성 전기 자극(pulsatile electrical current, PEC)이 지속적인 회춘(rejuvenation)을 유도하는지 검증하였다.

B. schlosseri는 인간 단백질 암호화 유전자의 약 70%와 서열 유사성을 가지는 가장 가까운 해양 무척추동물 근연종으로, 유성·무성 생식과 자연적 키메라 형성을 모두 갖춘다. 군체(colony)는 zooid라 불리는 상호 연결된 개충으로 구성되며 매주 무성생식으로 재생되는데, 이 과정에서 분화된 조직은 모두 교체되고 오직 줄기세포만 유지된다. 따라서 군체의 노화는 줄기세포 노화에 의해 직접 구동되며, 이 종은 줄기세포 노화 연구에 탁월한 모델이다.

---

## Key Experiment Methods
1. **PEC 자극 프로토콜**: 임상용 심장 박동조율기 Medtronic 5375로 20 mA, 150 ppm(정상 심박 60–90 bpm보다 빠름), 5분씩 15–20분 간격 3회 자극(일부 초기 실험은 48시간 간격 6회). 전극은 군체 양측에 약 1 cm 간격으로 배치.
2. **표현형·생리 평가**: zooid/bud 수, 생식소(gonad) 유무, 색소침착, 혈관 형태, zooid·ampulla 크기(ImageJ), 심박수를 정기적으로 측정. 젊은 군체(<18개월)와 14년·24년 배양된 노령 군체 비교, 생존율 추적.
3. **유세포 분석**: propidium iodide(사세포 제외), 크기·과립도, alkaline phosphatase(AP) FITC 기질로 줄기세포·면역세포 집단(Rosental et al. gating) 정량.
4. **전체 전사체 시퀀싱**: 젊은(373–465일) 및 노령(약 7,668일) 군체에서 47개 샘플 whole-transcriptome sequencing. 동일 유전자형 클론으로 처리군/대조군 비교, 2h·24h·13/49일·132일(젊은), 24h·41일·93일(노령) 시점 수집. DESeq2로 DEG 분석(P≤0.05, |log2FC|>1).
5. **면역대사 비교 분석**: 338개 유전자 모델(proimmune M1 48개, cell-repair M2 290개)의 상동유전자로 z-score 가중합 점수를 계산하여 포유류 운동 데이터와 비교.

---

## Results
- PEC 처리 군체는 자극 1–2시간 후 심박수가 증가하여 최대 18일까지 지속. 젊은 군체는 처리 후 bud·zooid 생산이 유의하게 증가하였고, 늦가을에 처리군 9개 중 7개에서 생식소가 관찰됨(대조군 9개 중 1개, P=0.0115).
- **생존율 향상**: 처리 12개월 후 자극군 12개 중 9개가 생존한 반면 대조군은 12개 중 2개만 생존(P=0.0123). zooid·ampulla 크기/비율이 유의하게 커져 젊은 개체 표현형과 일치.
- **노령 군체 회춘**: 14년·24년 배양 노령 군체에서 과잉색소 감소, 순환 개선, bud·zooid 수와 zooid 크기 증가. 크기 증가는 24년 군체에서 더 뚜렷.
- **면역세포 집단 변화**: 유세포 분석에서 세포독성(morula cells 포함 population 9 AP+)·식세포·림프구양 세포 집단에 유의한 변화. 단 zooid는 커져도 세포 크기 자체는 변하지 않음.
- **이상성(biphasic) "reboot and rebound" 전사 프로그램**: 젊은 군체는 급성 2시간 "reboot"(237개 하향, 43개 상향; Sox2/Sox11, Crebbp, RNA Pol, Lig3/Prkdc, 미토콘드리아 호흡사슬, 수축·ECM 유전자 억제) 후, 24시간 "rebound"(252개 상향; 전자전달계·TCA, 생합성, 수축기구·ECM 재구축)로 전환. 13–49일 및 132일에는 안정적 항상성 상태로 이행하며 후생유전 안정화(linker histone H1f0 지속 상향).
- 노령 군체는 24시간에 58개 상향/3개 하향의 효율적·건설적 반응(Grn, 항세포사멸 Birc6, Ttn·Sptan1 등 구조 유전자, Ehmt2 등). 젊은·노령 모두 H1f0 상향으로 회춘 유전체를 "잠금".
- **운동 유사 면역대사 전환**: PEC는 2시간에 proimmune 신호, 약 300시간(~약 41일)까지 cell-repair 신호로 전환되어 포유류 운동 후 나타나는 M1→M2 전환을 모사(젊은 군체에서 통계적으로 유의).

---

## Perspective
본 연구는 짧은 박동성 전기 자극이 군체성 척삭동물의 줄기세포 구동 경로에 직접 작용하여 성장·번식·생존·재생을 향상시키고, 노령 개체까지 지속적으로 회춘시킴을 보였다. 전사체 분석은 PEC가 물리적 운동의 비기계적 대리물처럼 작동하여, 급성 스트레스(Nos1, Lphn2 상향) 후 미토콘드리아 생합성·대사 서지, 그리고 미토호르메시스(mitohormesis)를 통한 장기적 미토콘드리아 건강 개선을 유도함을 시사한다. H1f0의 지속 상향은 이질염색질 무결성을 강화하여 회춘 표현형을 안정화하고, 이 종의 프로그램된 노화를 우회할 가능성을 제기한다.

한계 및 향후 과제: bulk RNA-seq는 어떤 세포 유형/조직이 면역대사 전환을 주도하는지 규명하지 못하므로 단일세포·공간 전사체 연구가 필요하다. Botryllus 특이 항체 부재와 순환 줄기세포의 희소성으로 유세포 분석 해상도가 제한된다. 저자들은 관련 생체전기 전략이 포유류의 건강·회복탄력성 개선에 응용될 가능성을 제안한다.

---

## Data Availability
**Self-deposited (본 논문 생성 데이터):**
- PRJNA1219309 (NCBI SRA/BioProject) — B. schlosseri whole-transcriptome sequencing 데이터

**Reused / cited (비교에 사용된 공개 데이터):**
- GSE104079, GSE27536, GSE120862, GSE83578, GSE111555, GSE99963, GSE144304, GSE28998 (GEO) — 포유류 운동/면역대사 관련 데이터셋

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
