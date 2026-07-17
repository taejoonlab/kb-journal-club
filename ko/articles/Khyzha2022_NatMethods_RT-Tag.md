---
tags:
  - 2026-02
  - date/2026-02-24
  - presenter/CJW
  - RawDataAvailable
extract: 2026-07-18
extract_file: extract/2026-02.txt
raw_data:
  - "GEO: GSE195654 (self-deposited)"
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# Profiling RNA at chromatin targets in situ by antibody-targeted tagmentation

## Citation (NLM)
Khyzha N, Henikoff S, Ahmad K. Profiling RNA at chromatin targets in situ by antibody-targeted tagmentation. Nat Methods. 2022;19(11):1383-1392. doi:10.1038/s41592-022-01618-9

**DOI:** [https://doi.org/10.1038/s41592-022-01618-9](https://doi.org/10.1038/s41592-022-01618-9)

---

## Background
염색질 결합 단백질을 매핑하는 기법은 잘 발달해 있으나, 염색질 연관 RNA를 매핑하는 것은 여전히 어렵다. 기존 면역침강 기반 방법(RIP, CLIP, PIRCh-seq, ChRIP-seq, MeRIP-seq 등)은 많은 시료 투입과 가교(cross-linking) 조건 최적화를 요구한다. 가교나 면역침강에 의존하지 않고 내인성 RNA 상호작용을 포착하는 민감한 in situ 기술이 필요했다.

---

## Key Experiment Methods
1. **RT&Tag(Reverse Transcribe and Tagment)** — CUT&Tag 틀을 RNA에 맞게 변형. 항체로 염색질 에피토프에 결합한 RNA를 표적한 뒤 protein A-Tn5 트랜스포좀을 테더링.
2. **국소 역전사 및 tagmentation** — 국소 역전사로 RNA/cDNA 하이브리드를 생성하고, Tn5가 이를 tagmentation하여 시퀀싱 라이브러리 제작.
3. **Drosophila S2 핵 적용** — 선량 보상 복합체(dosage compensation complex), polycomb 도메인, m6A RNA 변형 등 다양한 RNA·염색질 의존 과정에 적용.
4. **m6A 표적화 및 Pol II 정지 분석** — m6A 변형 mRNA 검출 및 해당 유전자의 RNA Pol II 프로모터 정지(promoter pausing) 분석.

---

## Results
- RT&Tag는 선량 보상 복합체와 함께 있는 비코딩 RNA roX2, 그리고 침묵성 히스톤 변형과 연관된 성숙 전사체를 포착했다.
- N6-메틸아데노신(m6A) 변형 mRNA를 검출할 수 있었으며, 메틸화 전사체를 생산하는 유전자는 RNA Pol II의 광범위한 프로모터 정지가 특징임을 발견했다.
- RIP 기반 방법 대비 더 적은 세포 수와 시퀀싱 리드로 온전한 핵 내 상호작용을 포착했다.

---

## Perspective
in situ 항체 테더링과 tagmentation의 높은 효율 덕분에 RT&Tag는 염색질 연관 RNA를 빠르고 저비용으로 프로파일링하는 데 특히 적합하다. 가교·면역침강 없이 내인성 RNA 상호작용을 포착함으로써 소량 시료에서도 다양한 RNA·염색질 상호작용 연구를 가능하게 한다.

---

## Data Availability
**자체 기탁(self-deposited):** GEO GSE195654 (single-end/paired-end fastq).

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
