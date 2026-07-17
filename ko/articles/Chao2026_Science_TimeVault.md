---
tags:
  - 2026-04
  - date/2026-04-01
  - presenter/SSY
extract: 2026-07-18
extract_file: extract/2026-04.txt
log:
  - "2026-07-18 · create · Claude Fable 5 (Claude Code)"
---

# A genetically encoded device for transcriptome storage in mammalian cells

## Citation (NLM)
Chao YK, Wu M, Gong Q, Chen F. A genetically encoded device for transcriptome storage in mammalian cells. Science. 2026;391(6740):eadz9353. doi:10.1126/science.adz9353

**DOI:** [https://doi.org/10.1126/science.adz9353](https://doi.org/10.1126/science.adz9353)

---

## Background
세포의 운명 결정, 스트레스 적응, 약물 저항성과 같은 동적 과정을 이해하려면 과거의 분자 상태를 미래의 표현형 결과와 연결할 수 있어야 한다. 그러나 RNA 시퀀싱과 같은 기존 방법은 정적인 스냅숏만 제공한다. 세포가 자신의 과거 유전자 활성을 "저장"하고 며칠 후에 이를 읽어낼 수 있는 시스템은 생물학에서 원인과 결과를 연결하는 새로운 방법을 열어줄 것이다. 저자들은 세포질에서 자연적으로 조립되는 크고 속이 빈 단백질 껍질인 vault 입자에서 착안하여, 이를 세포 mRNA를 포획·보존하도록 공학적으로 개조함으로써 과거 세포 상태를 미래에 회수·분석할 수 있게 하고자 했다.

---

## Key Experiment Methods
1. **TimeVault 설계**: poly(A)-binding protein를 매개로 폴리아데닐화된 전사체를 공학적으로 개조한 major vault 입자(major vault protein, MVP) 내부로 유도하여, 정의된 시간 창(time window) 동안 세포질 mRNA를 포획.
2. **유도 발현 제어**: Dox 유도 시스템으로 기록(recording) 창을 켜고 끔.
3. **RNase 저항성 및 안정성 검증**: RNase 소화 실험, 4sU 반감기 측정, 세포 분열을 통한 유전(inheritance) 확인.
4. **RNA-seq 회수**: SMART-Seq2 기반 라이브러리 구축, STAR 정렬, DESeq2 차등발현, GSEA.
5. **적용 실험**: 열충격·저산소 모방 스트레스에 대한 일시적 반응 기록; osimertinib 처리된 EGFR 변이 폐암 세포에서 약물 미접촉(drug-naïve) 상태의 지속세포(persister) 프로파일 회수; siRNA 녹다운/약리학적 억제로 기능 검증.

---

## Results
- TimeVault는 살아있는 포유류 세포가 세포질 전사체를 기록·저장하여 이후 회수·시퀀싱할 수 있게 하는 유전자 코딩된 "분자 시간 기계"이다.
- 포획된 RNA는 살아있는 세포 내에서 7일 이상 안정적으로 유지되었으며, 전사체 전반의 프로파일을 높은 충실도로 회수할 수 있었다(포획 RNA 반감기 ~13.5일 대 자유 RNA ~1.1일).
- 시스템은 최소한의 교란만 일으켜 세포 생존력이나 유전자 발현에 측정 가능한 영향이 없었고, 유전체 전반의 전사체를 편향 없이 포획했다.
- 열충격 및 저산소 모방 스트레스 실험에서 기록 창 동안 활성화된 유전자만이 이후 회수되었다.
- osimertinib 처리에서 살아남은 약물 미접촉 세포로부터 고품질 전사체를 회수하여, 기존 방법으로는 감지 불가능한 예비(primed) 전사 상태(초기 스트레스 반응·대사 재편성)를 밝혔다.
- FN1, PI3, AKR1C1/2 등 여러 유전자가 TimeVault 기록으로만 식별되었고, 이들의 녹다운/억제와 osimertinib 병용은 지속세포 집단을 유의하게 고갈시켜 기능적 중요성을 확인했다.

---

## Perspective
TimeVault는 살아있는 포유류 세포에서 과거 전사체를 저장·회수하여 이전 유전자 발현 상태를 이후 결과와 직접 연결하는 일반적 전략을 제공한다. 편향 없는 특성 덕분에 발생, 재생, 스트레스 적응, 치료 저항성을 이끄는 숨겨진 세포 상태를 발굴하는 데 광범위하게 유용할 것으로 기대된다.

---

*Processed by **Claude Fable 5** (Claude Code) on 2026-07-18*
