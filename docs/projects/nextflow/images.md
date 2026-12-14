---
layout: default
title: 연구실 지원 이미지
parent: Nextflow 가이드
nav_order: 4
permalink: /projects/nextflow/images/
---

# 연구실 지원 이미지

연구실 서버에 미리 받아 둔 Singularity 이미지 목록입니다. 공용 이미지는 `/data/software/singularity/`에 있습니다.
여기 있는 이미지를 쓰면 분석할 때마다 이미지를 다시 받을 필요가 없고, 모두가 같은 버전으로 분석하게 됩니다.

- 버전이 여러 개인 도구는 `/`로 나누어 적었습니다. 괄호 안은 이미지 tag입니다.
- `자체 빌드`는 연구실에서 직접 만든 이미지입니다.
- 필요한 이미지가 없으면 [공용 컨테이너 요청](lab-usage.md#setup)으로 관리자에게 요청합니다.

## 1. 전처리·QC {#qc}

| 도구 | 버전 | 용도 |
|---|---|---|
| FastQC | 0.12.1 (`0.12.1--hdfd78af_0`) | read 품질 확인 |
| MultiQC | 1.27 (`1.27--pyhdfd78af_0`) / 1.31 / 1.34 | QC 결과 통합 보고서 |
| Cutadapt | 5.2 (`5.2--py311hc303176_2`) | primer·adapter 제거, 품질 trimming |
| fastp | 0.24.0 / 1.0.1 | adapter·품질 trimming, QC |
| SeqKit | 2.9.0 (`2.9.0--h9ee0642_0`) | FASTA/FASTQ 통계·변환 |
| bioawk | 1.0 | 서열 파일용 awk |
| qsv | 5.1.0 | CSV/TSV 처리 |

## 2. 16S / ITS amplicon {#amplicon}

| 도구 | 버전 | 용도 |
|---|---|---|
| QIIME 2 amplicon | 2025.7 (`quay.io/qiime2/amplicon:2025.7`; DADA2 1.30.0, scikit-learn 1.4.2) | amplicon 분석 전체 (DADA2, 분류, 다양성) |
| q2-sidle | 자체 빌드 2개: QIIME 2 2021.4판 (commit `35589ef`), QIIME 2 2025.7판 | 여러 영역 amplicon 통합 (SIDLE) |
| BLAST+ / TaxonKit | 2.16.0 / 0.18.0 (자체 빌드 `blast_taxonomy_2026-06_procps`) | BLAST 기반 taxonomy 분류 |
| VSEARCH | 2.30.6 | 서열 clustering, dereplication, chimera 제거 |
| ITSx | 1.1.3 | ITS 영역 추출 (fungi) |
| HiTaC | – | 계층적 taxonomy 분류 (fungi ITS) |
| PICRUSt2 | 2.6.4 | 16S 기반 기능 예측 |

## 3. Shotgun: 분류·기능 {#shotgun-function}

| 도구 | 버전 | 용도 |
|---|---|---|
| Kraken2 | 2.1.5 (`2.1.5--pl5321h077b44d_0`) | k-mer 기반 taxonomy 분류 |
| Bracken | 3.1 (`3.1--h9948957_0`) | Kraken2 결과로 종 수준 abundance 추정 |
| KrakenTools | 1.2 | Kraken2 결과 처리 |
| MetaPhlAn | 4.1.1 | marker gene 기반 taxonomy profiling |
| HUMAnN | 3.9 | 기능·대사 경로 profiling |
| taxpasta | 0.7.0 | 여러 분류 도구 결과 표준화 |
| MetaContam | 0.0.2 | 오염 확인 |
| eggNOG-mapper | 2.1.15 | 기능 annotation (orthology) |
| KofamScan | 1.3.0 | KEGG Orthology annotation |
| gapseq | 2.1.0 | 대사 경로 예측·대사 모델 |

Kraken2 DB 위치는 [Reference 및 Singularity 위치](lab-usage.md#locations)를 참고합니다.

## 4. Shotgun: 조립·매핑·binning {#assembly}

| 도구 | 버전 | 용도 |
|---|---|---|
| MEGAHIT | 1.2.9 | metagenome assembly |
| SPAdes | 4.1.0 | (meta)genome assembly |
| Bowtie2 | 2.4.2 / 2.5.4 | read mapping |
| SAMtools | 1.11 / 1.21 / 1.22.1 | BAM 처리 |
| MetaBAT2 | 2.15 / 2.17 | binning |
| MaxBin2 | 2.2.7 | binning |
| SemiBin2 | 2.2.0 | binning |
| Prodigal | 2.6.3 | 유전자 예측 |
| QUAST | 5.0.2 | assembly 품질 평가 |

## 5. MAG 품질·분류·pangenome {#mag}

| 도구 | 버전 | 용도 |
|---|---|---|
| CheckM2 | 1.0.2 | MAG 완성도·오염도 (원핵생물) |
| GUNC | 1.1.1 | chimeric MAG 확인 |
| EukCC | `latest` (버전 번호 없음, 이미지 2개) | MAG 완성도·오염도 (진핵생물) |
| BUSCO | 6.0.0 | 유전체 완성도 |
| GTDB-Tk | 2.5.2 / 2.6.1 | GTDB 기반 MAG 분류 |
| CAT/BAT | 6.0.1 | contig·bin 분류 |
| dRep | 3.5.0 | MAG dereplication |
| Panaroo | 1.6.0 (`panaroo.sif`) | pangenome |
| Prokka | 1.14.6 | 원핵생물 유전체 annotation |
| anvi'o | 8 | pangenome·metagenome 시각화 |
| RAxML-NG | 2.0.2 | 계통수 |

<!-- TODO (관리자): Seqera 이미지 15개는 공개 tag 없이 해시 이름만 있어 안에 든 도구·버전으로 적었음. prokka.sif는 버전 미확인(Prokka 1.14.6은 Seqera 이미지). EukCC latest 이미지 2개는 내용이 서로 다름. lolcow.sif 2개(테스트용)는 목록에서 제외. -->

## 참고: Nextflow 자동 캐시 {#auto-cache}

`/data/software/cache/singularity/ksy/`에는 공용 목록 외에 파이프라인(주로 nf-core)이 실행 중에 자동으로 내려받은 이미지가 있습니다.

- **AMR·독성인자 (nf-core/funcscan)**: ABRicate, AMRFinderPlus 4.0.23 / 4.2.7, RGI 6.0.5, argNorm, hAMRonization
- **Binning (nf-core/mag)**: COMEBin, CONCOCT, DAS Tool, MetaBinner 등

## Nextflow에서 연구실 이미지 쓰기 {#use}

**연구실 파이프라인 (amplicon_16S_qiime_nf, amplicon_16S_benchmark_nf)**: 분석 YAML에 이미지 경로를 직접 적습니다. 네 도구를 모두 적으면 다운로드 없이 바로 실행됩니다.

```yaml
fastqc_sif: "/data/software/singularity/quay.io-biocontainers-fastqc-0.12.1--hdfd78af_0.img"
multiqc_sif: "/data/software/singularity/quay.io-biocontainers-multiqc-1.27--pyhdfd78af_0.img"
cutadapt_sif: "/data/software/singularity/quay.io-biocontainers-cutadapt-5.2--py311hc303176_2.img"
qiime_sif: "/data/software/singularity/qiime2_amplicon_2025.7.sif"
```

**nf-core 파이프라인 (taxprofiler, funcscan, mag 등)**: YAML에 경로를 적지 않고, Nextflow가 정해진 이름으로 이미지를 찾습니다.
공용 폴더를 `NXF_SINGULARITY_LIBRARYDIR`로 지정하면 Nextflow가 **이 폴더를 먼저 찾아보고, 없을 때만** 내려받습니다.

```bash
export NXF_SINGULARITY_LIBRARYDIR=/data/software/singularity
```

`quay.io-biocontainers-...img`처럼 `저장소-이름-태그.img` 형식의 파일이 Nextflow가 찾는 이름입니다.
