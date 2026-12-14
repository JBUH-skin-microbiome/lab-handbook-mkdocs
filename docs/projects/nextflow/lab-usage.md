---
layout: default
title: 연구실 내 Nextflow 사용해보기
parent: Nextflow 가이드
nav_order: 3
permalink: /projects/nextflow/lab-usage/
---

# 연구실 내 Nextflow 사용해보기

!!! note "작성 중"
    블로그 원문을 옮기는 중입니다. `TODO` 표시가 있는 곳은 아직 내용이나 이미지가 들어가지 않은 부분입니다.

## 1. 파이프라인 소개 {#pipelines}

| 파이프라인 | 데이터 | 위치 |
|---|---|---|
| qiime_amplicon_nf | Amplicon (16S / ITS) | KitHubb GitHub <!-- TODO: 저장소 링크 --> |
| nf-core/mag | Shotgun metagenome (assembly, MAG) | <!-- TODO: 서버 경로 --> |
| nf-core/taxprofiler | Shotgun metagenome (taxonomic profiling) | `/data/software/nextflow/taxprofiler-2.0.1/` |

### qiime_amplicon_nf {#qiime-amplicon-nf}

<!-- TODO: 파이프라인 소개, 단계 그림 -->

### nf-core/mag {#nf-core-mag}

- 원문: [[Nextflow] 다중사용자를 위한 Shotgun Metagenome의 nf-core/MAG 파이프라인 구축 및 사용 방법 (CentOS 7.9, Singularity)](https://bio-kcs.tistory.com/entry/Nextflow-%EB%8B%A4%EC%A4%91%EC%82%AC%EC%9A%A9%EC%9E%90%EB%A5%BC-Shotgun-Metagenome%EC%9D%98-nf-coreMAG-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EB%B0%8F-%EC%82%AC%EC%9A%A9-%EB%B0%A9%EB%B2%95-CentOS79-Singularity)

<!-- TODO: 블로그 원문 이전 (구축 과정, 컨테이너 캐시 권한 문제, 실행 예시, 이미지) -->

### nf-core/taxprofiler {#nf-core-taxprofiler}

Nextflow에서는 분석 파라미터를 YAML/JSON 파일에 넣을 수도 있고, 명령줄에서 바로 입력할 수도 있다.
아래는 연구실 자체 구축 Kraken2 DB(RefSeq + Fungi + Malassezia + Skin MAG)로 Kraken2·Bracken만 실행한 예시이다.

```bash
nextflow run /data/software/nextflow/taxprofiler-2.0.1/main.nf \
    -profile singularity \
    -c 5_taxprofiler_v4_krakenDB/config/resources.config \
    --input 5_taxprofiler_v4_krakenDB/config/samplesheet_241.csv \
    --databases 5_taxprofiler_v4_krakenDB/config/refseq_fungi_malassezia_skinmag.databases.csv \
    --outdir 5_taxprofiler_v4_krakenDB/results/refseq_fungi_malassezia_skinmag \
    --skip_preprocessing_qc \
    --perform_shortread_qc false \
    --perform_shortread_complexityfilter false \
    --perform_shortread_hostremoval false \
    --perform_longread_hostremoval false \
    --save_analysis_ready_fastqs false \
    --run_kraken2 \
    --run_bracken \
    --bracken_save_intermediatekraken2 \
    --run_metaphlan false \
    --run_profile_standardisation \
    -resume
```

## 2. Reference 및 Singularity 위치 {#locations}

### Kraken2 Database

| DB 이름 | 서버 내부 경로 | 특징 |
|---|---|---|
| pluspf | `/data/Reference/Kraken2/pluspf/` | Standard + fungi + protozoa |
| standard8 | `/data/Reference/Kraken2/standard8/` | 축소 Standard, 8 GB hash |
| standard16 | `/data/Reference/Kraken2/standard16/` | 축소 Standard, 16 GB hash |
| pluspf16 | `/data/Reference/Kraken2/pluspf16/` | 축소 PlusPF, 16 GB hash |
| core_nt | `/data/Reference/Kraken2/core_nt_20251015/` | NCBI 확장판 |
| RefSeq + Fungi | `/data/Reference/Kraken2/refseq_standard_plus_fungi_20261016_k2_2.1.5/` | 자체 구축, RefSeq + Fungi |
| RefSeq + Fungi + Skin MAG | `/data/Reference/Kraken2/refseq_standard_plus_fungi_malassezia_skinMAG_20261022_k2_2.1.5/` | 자체 구축, RefSeq + Fungi + Malassezia + SMGC/ELSG |

??? info "자체 구축 DB 상세 (2026-11-03 업데이트)"

    **(1) RefSeq (2026-10-16 기준; assembly 수 / record 수)**

    | 분류 | Assembly | Record |
    |---|---|---|
    | Archaea | 801 | 1,585 |
    | Bacteria | 75,462 | 181,604 |
    | Viral | 15,849 | 19,576 |
    | Fungi | 674 | 88,947 |
    | Human | 1 | 705 |
    | Plasmid | – | 142,130 |
    | UniVec_Core (cloning vector, adapter, linker 등) | – | 3,155 |

    **(2) RefSeq standard + fungi + Skin MAG + Malassezia**

    - SMGC: Skin Microbial Genome Collection
    - ELSG: Early-Life Skin Genome catalog
    - NCBI Malassezia assemblies

    **MAG filtering**

    1. MAG: Prokaryotic 18,033개, Eukaryotic 866개
    2. 품질 필터 (Completeness ≥ 95%, Contamination < 5%)
        - Prokaryote, CheckM2 → 5,461개 (30.3%)
        - Eukaryote, EukCC → 348개 (40.2%)
    3. GUNC 필터 (chimeric MAG 제거; Eukaryote에는 적용하지 않음)
        - CheckM2 통과 5,461개 → GUNC 통과 5,176개 (285개 제외)
    4. 95% ANI dereplication (dRep + fastANI)
        - Prokaryote 5,176 → 738개
        - Eukaryote 348 → 27개
    5. 최종: SMGC 232 + ELSG 511 + Malassezia assemblies 22 ⇒ Skin MAG 743개
    6. Kraken2 & Bracken DB 빌드

    **DB별 분류율 비교** (데이터셋: 보산진 Shotgun Scalp)

    | Kraken DB | Min (%) | Q1 (%) | Median (%) | Mean (%) | Q3 (%) | Max (%) |
    |---|---|---|---|---|---|---|
    | PlusPF16 | 12.98 | 47.83 | 64.08 | 62.90 | 80.35 | 95.49 |
    | RefSeq + Fungi | 16.68 | 62.93 | 78.66 | 74.38 | 89.60 | 98.65 |
    | Core NT | 17.17 | 71.10 | 82.49 | 79.48 | 91.17 | 98.83 |
    | RefSeq + Fungi + Skin MAG | 17.28 | 74.80 | 88.64 | 83.50 | 95.71 | 99.46 |

    <!-- TODO: 이미지 - DB별 분류율 비교 그래프 (img/kraken2-db-classification.png) -->

### Singularity 이미지

연구실 공용 컨테이너는 `/data/software/singularity/`에 있다.

| 도구 | 이미지 |
|---|---|
| Kraken2 2.1.5 | `/data/software/singularity/kraken2_2.1.5--pl5321h077b44d_0.sif` |
| Bracken 3.1 | `/data/software/singularity/bracken_3.1--h9948957_0.sif` |

<!-- TODO: 그 밖의 공용 .sif 목록, Nextflow 설치 경로 -->

### 참고: Nextflow 없이 Kraken2 / Bracken 실행하기

=== "Singularity"

    ```bash
    KRAKEN_SIF=/data/software/singularity/kraken2_2.1.5--pl5321h077b44d_0.sif
    BRACKEN_SIF=/data/software/singularity/bracken_3.1--h9948957_0.sif
    DB=/data/Reference/Kraken2/refseq_standard_plus_fungi_malassezia_skinMAG_20261022_k2_2.1.5/4_kraken2/database
    SAMPLE=B0924S0005
    R1=${SAMPLE}_R1.fastq.gz
    R2=${SAMPLE}_R2.fastq.gz
    OUT=results/${SAMPLE}

    mkdir -p "$OUT"

    # Kraken2
    singularity exec --bind /data:/data "$KRAKEN_SIF" \
        kraken2 \
        --db "$DB" \
        --threads 16 \
        --paired \
        --gzip-compressed \
        --minimum-hit-groups 2 \
        --report-zero-counts \
        --report "$OUT/${SAMPLE}.kraken2.report.txt" \
        --output "$OUT/${SAMPLE}.kraken2.output.txt" \
        "$R1" "$R2"

    # Bracken (species)
    singularity exec --bind /data:/data "$BRACKEN_SIF" \
        bracken \
        -d "$DB" \
        -i "$OUT/${SAMPLE}.kraken2.report.txt" \
        -o "$OUT/${SAMPLE}.bracken.species.txt" \
        -w "$OUT/${SAMPLE}.bracken.species.report.txt" \
        -r 150 -l S -t 10
    ```

=== "Conda"

    ```bash
    conda create -n kraken2_2.1.5 -c conda-forge -c bioconda kraken2=2.1.5 bracken=3.1
    conda activate kraken2_2.1.5

    DB=/data/Reference/Kraken2/refseq_standard_plus_fungi_malassezia_skinMAG_20261022_k2_2.1.5/4_kraken2/database
    SAMPLE=B0924S0005
    R1=${SAMPLE}_R1.fastq.gz
    R2=${SAMPLE}_R2.fastq.gz
    OUT=results/${SAMPLE}

    mkdir -p "$OUT"

    kraken2 \
        --db "$DB" \
        --threads 16 \
        --paired \
        --gzip-compressed \
        --minimum-hit-groups 2 \
        --report-zero-counts \
        --report "$OUT/${SAMPLE}.kraken2.report.txt" \
        --output "$OUT/${SAMPLE}.kraken2.output.txt" \
        "$R1" "$R2"

    bracken \
        -d "$DB" \
        -i "$OUT/${SAMPLE}.kraken2.report.txt" \
        -o "$OUT/${SAMPLE}.bracken.species.txt" \
        -w "$OUT/${SAMPLE}.bracken.species.report.txt" \
        -r 150 -l S -t 10
    ```

- `--minimum-hit-groups 2`: 기존 분석과 동일한 설정
- `-r 150`: read length 150 bp
- `-l S`: species level (genus는 `-l G`)
- `-t 10`: 최소 read threshold

## 3. 환경 세팅 {#setup}

- 원문: [[LAB/Tutorial] Singularity container for HPC](https://bio-kcs.tistory.com/entry/LABTutorial-Singularity-container-for-HPC)

### 1) 그룹 확인

`/data/software/singularity/`의 컨테이너는 **Student 그룹**에만 사용 권한이 있다. 내 계정이 그룹에 들어 있는지 확인한다.

```bash
whoami   # ksy
id       # uid=1003(ksy) gid=1003(ksy) groups=1003(ksy),10(wheel),1009(Student) ...
```

### 2) 이미지 빌드 & Pull

!!! warning
    root나 labadmin으로 로그인하지 말고, `sudo su`도 실행하지 마세요.
    컨테이너 관리는 관리자만 합니다.

```bash
# 방법 1: library에서 빌드 (관리자 계정 전용; 실행하지 말고 참고만)
$ sudo su labadmin
$ singularity build lolcow.sif library://sylabs-jms/testing/lolcow

# 방법 2: 미리 빌드된 이미지 pull (일반 사용자도 가능)
$ singularity pull library://lolcow
# → 현재 디렉토리에 lolcow_latest.sif 생성
```

### 3) 컨테이너 실행

```bash
# 이미지 직접 실행 (기본 명령어 실행)
$ ./lolcow_latest.sif
 ______________________________
< Tue Apr 21 10:57:08 KST 2026 >
 ------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||

# exec: 컨테이너 안에서 특정 명령어 실행
$ singularity exec lolcow_latest.sif whoami
ksy
# → 컨테이너 안에서도 '나'로 실행된다 (Docker와의 큰 차이점)
```

### 4) 공용 컨테이너 요청

새 소프트웨어가 필요하면 서버에 직접 설치하지 말고 **공용 컨테이너로 요청**한다.
관리자가 검토한 뒤 `/data/software/singularity/`에 세팅해 연구실 전체가 함께 쓴다.

- 현재 관리자: KSY (관리 계정: labadmin)
- 연구실 이메일 또는 Google Chat으로 아래 양식을 보낸다.

```text
[컨테이너 요청 / Container Request]
- 소프트웨어 이름 (Software name): e.g., QIIME2, STAR, DeepVariant
- 버전 (Version): e.g., 2025.7, 2.7.11
- 참고 링크 (Reference/Docker Hub link): e.g., https://hub.docker.com/r/...
- 요청자 (Requester): 이름
```

### 5) Nextflow 실행 환경

<!-- TODO: Nextflow 설치/모듈 경로, Java 버전, NXF_SINGULARITY_CACHEDIR 등 캐시 설정 (nf-core/mag 글의 캐시 권한 문제 내용) -->

## 4. YAML 파일 작성 및 qiime_amplicon_nf 실행 {#run-qiime-amplicon-nf}

<!-- TODO: params.yaml 예시, samplesheet 형식, 실행 명령어, 결과 폴더 구조 -->
