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

- **출처**: 원본 이미지가 올라와 있는 저장소. `연구실 자체 빌드`는 연구실에서 직접 만든 이미지입니다.
- **사용 분석**: 이 이미지를 쓰는 연구실 파이프라인·분석.
- 필요한 이미지가 없으면 [공용 컨테이너 요청](lab-usage.md#setup)으로 관리자에게 요청합니다.

## 1. QC·전처리 {#qc}

| 도구 | 버전 | 이미지 / Tag | 출처 | 서버 파일 | 사용 분석 |
|---|---|---|---|---|---|
| FastQC | 0.12.1 | `fastqc:0.12.1--hdfd78af_0` | quay.io/biocontainers | `quay.io-biocontainers-fastqc-0.12.1--hdfd78af_0.img` | 16S V1V5, V3V4 |
| MultiQC | 1.27 | `multiqc:1.27--pyhdfd78af_0` | quay.io/biocontainers | `quay.io-biocontainers-multiqc-1.27--pyhdfd78af_0.img` | 16S V1V5, V3V4 |
| Cutadapt | 5.2 | `cutadapt:5.2--py311hc303176_2` | quay.io/biocontainers | `quay.io-biocontainers-cutadapt-5.2--py311hc303176_2.img` | 16S V1V5, V3V4 |

## 2. Amplicon 분석 {#amplicon}

| 도구 | 버전 | 이미지 / Tag | 출처 | 서버 파일 | 사용 분석 |
|---|---|---|---|---|---|
| QIIME 2 | 2025.7 (DADA2 1.30.0, scikit-learn 1.4.2) | `amplicon:2025.7` | quay.io/qiime2 | `qiime2_amplicon_2025.7.sif` | 16S V1V5, V3V4 |
| q2-sidle | 2021.2.dev0 (QIIME 2 2021.4, dask 2022.02.1) | `q2_sidle_2021.4_35589ef` | 연구실 자체 빌드 (2026-12-07, q2-sidle commit `35589ef`) | `q2_sidle_2021.4_35589ef.sif` | 16S V1V5 (SIDLE) |

## 3. Taxonomy 분류 {#taxonomy}

| 도구 | 버전 | 이미지 / Tag | 출처 | 서버 파일 | 사용 분석 |
|---|---|---|---|---|---|
| BLAST+ | 2.16.0 (TaxonKit 0.18.0, procps 추가) | `blast_taxonomy_2026-06_procps` | 연구실 자체 빌드 (2026-12-08, 원본 `blast:2.16.0--hc155240_3`) | `qiime_blast/blast_taxonomy_2026-06_procps.sif` | 16S V1V5 (분류 벤치마크) |
| Kraken2 | 2.1.5 | `kraken2:2.1.5--pl5321h077b44d_0` | quay.io/biocontainers | `kraken2_2.1.5--pl5321h077b44d_0.sif` | 16S V1V5, Shotgun |
| Bracken | 3.1 | `bracken:3.1--h9948957_0` | quay.io/biocontainers | `bracken_3.1--h9948957_0.sif` | Shotgun |

Kraken2 DB 위치는 [Reference 및 Singularity 위치](lab-usage.md#locations)를 참고합니다.

## 4. Shotgun 기능 분석 (nf-core/funcscan) {#funcscan}

이 이미지들은 아직 공용 폴더가 아니라 `/data/software/cache/singularity/ksy/`에 있습니다.

| 도구 | 버전 | DB | 사용 분석 |
|---|---|---|---|
| ABRicate | 1.0.1 | VFDB | MAG 독성인자 (VF) |
| AMRFinderPlus | 4.0.23 | AMRFinderPlus DB | MAG 항생제 내성 (ARG) |
| RGI | 6.0.5 | CARD | MAG 항생제 내성 (ARG) |
| hAMRonization | 1.1.9 | – | 결과 표준화 |

<!-- TODO: funcscan 이미지 파일 이름, 공용 폴더로 옮길지 결정 -->

## 5. Nextflow에서 연구실 이미지 쓰기 {#use}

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
