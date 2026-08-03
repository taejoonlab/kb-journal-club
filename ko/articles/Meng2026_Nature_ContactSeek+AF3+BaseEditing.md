---
tags:
  - 2026-07
  - date/2026-07-27
  - presenter/DW
  - RawDataAvailable
extract: 2026-08-03
extract_file: extract/2026-07.txt
raw_data:
  - "GSA: HRA013626, HRA013767 (BioProject PRJCA046878; dI-profiling raw sequencing data)"
log:
  - "2026-08-03 · create · Claude Sonnet 5 (Claude Code)"
---

# Precise DNA base editing using AlphaFold3-based contact modelling

## Citation (NLM)
Meng H, Lei Z, Yan Y, Wang L, Zhang S, Rao X, et al. Precise DNA base editing using AlphaFold3-based contact modelling. Nature. 2026. doi:10.1038/s41586-026-10794-z

**DOI:** [https://doi.org/10.1038/s41586-026-10794-z](https://doi.org/10.1038/s41586-026-10794-z)

---

## Background

게놈 편집 도구의 특이성(specificity) 향상은 연구와 치료 응용 모두에서 핵심 과제이지만, 기존 전략은 활성-특이성 트레이드오프, 높은 노동 집약도, 낮은 성공률에 제약을 받아왔다. 단백질 언어모델·역폴딩(inverse-folding) 기반 딥러닝 방법들은 단백질의 적합도(fitness)나 활성 최적화에는 성공적이었지만, 온-타깃/오프-타깃 복합체에서 DNA 서열만 달라지는 단백질-DNA-RNA 삼중복합체의 형태적 차이를 포착하지 못해 특이성 개선에는 적용되지 못했다. 저자들은 AlphaFold3(AF3)가 예측하는 접촉확률(contact probability, CP)을 이용해 게놈 편집인자의 특이성을 개선하는 AI 기반 프레임워크 ContactSeek을 개발했다.

---

## Key Experiment Methods

1. **dI-profiling 오프타깃 프로파일링**: ABE(adenine base editor)가 생성하는 탈아미노화 중간체 deoxyinosine(dI)을 Endo V로 인식·닉(nick)하고 Bst 중합효소로 biotin-dU를 도입해 풀다운·시퀀싱함으로써, 유전체 전역의 ABE 오프타깃 부위와 서열을 고신뢰도로 규명(HEK293T 세포 및 조혈모/전구세포(HSPC)에서 ABE8e 등 10개 sgRNA에 적용).
2. **AF3 기반 접촉확률(CP) 모델링**: 온-타깃/오프-타깃 부위의 target-strand DNA(tsDNA)·non-target-strand DNA(ntsDNA)를 가변 입력으로, sgRNA와 SpCas9를 고정 입력으로 하여 AF3의 Pairformer로부터 3D 구조와 CP 행렬을 생성하고, 임베딩 간 코사인 거리로 온-/오프-타깃 상호작용 차이를 정량화.
3. **Consensus contact region(CCR) 도출**: dI-profiling으로 얻은 실측 오프타깃 편집 신호와 CP 값을 상관분석하여, tsDNA·ntsDNA·sgRNA에 대해 일관되게 접촉 변화를 보이는 인접 Cas 잔기 클러스터(CCR)를 식별하고 특이성 결정 잔기를 특정.
4. **모듈형 적용**: TadA8e 탈아미노효소에도 동일한 CP 모델링을 독립적으로 적용해 특이성 결정 잔기를 식별하고, Cas9와 TadA8e 각각의 변이를 조합해 최적 변이체(Cas9(K1020D)-TadA8e(F156D))를 도출.
5. **다각적 검증**: 표적 앰플리콘 시퀀싱, 유전체 전역 오프타깃 프로파일링, R-loop 분석, RNA 시퀀싱을 통해 향상된 특이성을 확인하고, 기존 고신뢰도(high-fidelity) ABE들과 비교. Cas12a 기반 시토신 염기교정효소(CBE)로도 프레임워크를 일반화해 검증.

---

## Results

dI-profiling은 4개 sgRNA에 대해 HEK293T 세포에서 10–1,717개, HSPC에서 6–348개의 오프타깃 부위를 검출했으며, 표적 앰플리콘 시퀀싱과 강한 양의 상관관계(Spearman's ρ = 0.84)를 보여 유효성이 확인되었다. AF3 예측에서 TadA8e를 포함한 전장(full-length) 복합체는 tRNA 앵커루프 선호에 기인한 것으로 추정되는 환각(hallucination) 구조를 보였으나, TadA8e를 제외한 nCas9만으로는 실측 cryo-EM/결정구조와 잘 일치했다(RMSD 0.42–1.02 Å). CP는 예측 3D 구조보다 온-/오프-타깃 간 차이 검출에 더 민감한 지표로 확인되었으며, 이를 기반으로 도출한 최적 변이체 Cas9(K1020D)-TadA8e(F156D)는 기존에 보고된 여러 고신뢰도 ABE보다 우수한 전반적 특이성을 보였다. Cas9, Cas12a, TadA8e, APOBEC3A 등 4개 단백질에 걸쳐 ContactSeek의 특이성 개선 성공률은 약 35.3–77.8%에 달했다.

---

## Perspective

저자들은 AF3의 삼중복합체(단백질-DNA-RNA) 예측 정확도가 단백질 단독 구조 예측에 비해 여전히 낮지만, 상대적으로 저평가되어온 출력값인 CP가 생체분자 간 상호작용을 민감하게 포착할 수 있음을 보였다고 강조한다. 전장 복합체 대신 핵심 Cas-DNA-RNA 복합체와 이원 탈아미노효소-RNA 복합체를 독립적으로 모델링하는 구성요소별(component-wise) 접근은 전장 구조 예측의 한계(성분 오배치)를 우회하는 대안으로 제시된다. ContactSeek은 기존에 적합도·활성 최적화에 초점을 맞춘 AI 프레임워크들과 달리 특이성 개선을 목표로 한 최초의 AI 기반 모델로, 시퀀싱 기반 특이성 측정과 결합해 다양한 DNA·RNA 편집 도구로 폭넓게 확장 적용될 수 있을 것으로 전망된다.

---

## Data Availability

**본 연구가 생성·기탁한 원시 데이터:**
- GSA (Genome Sequence Archive, NGDC): HRA013626, HRA013767 (BioProject PRJCA046878; dI-profiling 원시 시퀀싱 데이터)

**본문에 인용된 기타 accession (외부·재사용 데이터):**
- SRA: PRJNA938578, PRJNA811343 (A3A/TadA8e RNA 오프타깃 평가용 RNA-seq), PRJNA938162 (A3A 변이체 스크리닝용 표적 앰플리콘 시퀀싱)
- ENCODE: ENCFF993NDR, ENCFF480MMN, ENCFF400CMC, ENCFF449FCR, ENCFF567FDM (크로마틴 상태 분석용 ChIP-seq/ATAC-seq)
- GEO: GSM1816075, GSM317585, GSM1816068, GSM1816079, GSM317589, GSM8091609, GSM3762822

---

*Processed by **Claude Sonnet 5** (Claude Code) on 2026-08-03*
