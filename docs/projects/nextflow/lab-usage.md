---
layout: default
title: 연구실 내 Nextflow 사용해보기
parent: Nextflow 가이드
nav_order: 3
permalink: /projects/nextflow/lab-usage/
---

# 연구실 내 Nextflow 사용해보기

연구실 서버에서 Nextflow 파이프라인을 처음 돌리는 **이용자**를 위한 안내입니다.
Java, Nextflow, Singularity는 관리자가 서버에 공용으로 설치해 두었으므로, 이용자는 아래 설정만 하면 됩니다.

!!! note "작성 중"
    `TODO` 표시가 있는 곳은 아직 내용이 들어가지 않은 부분입니다.

## 1. 환경 세팅 {#setup}

### 1) 그룹 확인

공용 소프트웨어(`/data/software/`)는 **Student 그룹**만 사용할 수 있다. 내 계정이 그룹에 들어 있는지 확인한다.

```bash
id    # groups=... 1009(Student) 가 보이면 OK
```

Student 그룹이 없으면 관리자에게 추가를 요청한다.

### 2) Java·Nextflow 경로 등록

공용 설치 위치는 다음과 같다.

| 소프트웨어 | 위치 |
|---|---|
| Java 17 | `/data/software/java/jdk-17.0.10-tem` |
| Nextflow | `/data/software/nextflow/bin/nextflow` |

아래 네 줄을 `~/.bashrc`에 추가하고 적용한다. **한 번만** 하면 된다.

```bash
cat >> ~/.bashrc <<'EOF'
export JAVA_HOME=/data/software/java/jdk-17.0.10-tem
export PATH=/data/software/nextflow/bin:$JAVA_HOME/bin:$PATH
export NXF_VER=26.04.2
EOF
source ~/.bashrc
```

- `NXF_VER`는 연구실에서 쓰는 Nextflow 버전을 고정한다. 모두 같은 버전으로 돌려야 결과가 재현된다.

### 3) 설치 확인

```bash
java -version       # 17.0.10
nextflow -version   # 26.04.2 가 나오면 끝
```

!!! info "처음 한 번은 1–2분 걸립니다"
    처음 실행할 때 Nextflow 본체(약 100 MB)를 내 홈의 `~/.nextflow`에 자동으로 내려받는다. 그다음부터는 바로 실행된다.

### 4) Singularity 이미지 캐시 설정

파이프라인은 처음 실행할 때 필요한 컨테이너 이미지를 내려받는다. 특히 QIIME 2 이미지는 용량이 크므로, 캐시 폴더를 정해 두면 다음 분석부터 다시 받지 않는다.

```bash
cat >> ~/.bashrc <<'EOF'
export NXF_SINGULARITY_CACHEDIR=<캐시 경로>
EOF
source ~/.bashrc
mkdir -p "$NXF_SINGULARITY_CACHEDIR"
```

<!-- TODO: 연구실 권장 캐시 경로 확정 (홈 폴더는 용량이 작으므로 /data 아래 권장) -->

!!! tip
    이미지 캐시는 이미지를 다시 받지 않게 해 줄 뿐이다. 끝난 분석 단계를 다시 쓰는 것은 `-resume`이 따로 담당한다.

### 5) 테스트 실행

실제 데이터 없이, 합성 FASTQ로 파이프라인과 컨테이너가 모두 동작하는지 확인한다.

```bash
mkdir -p ~/nf_test && cd ~/nf_test
nextflow run KitHubb/amplicon_16S_qiime_nf -r v0.1.0 \
    -profile test,singularity \
    -c /data/software/singularity/amplicon_16S_qc.config
```

5개 작업(Cutadapt, FastQC, MultiQC, QIIME import, QIIME plugin 확인)이 모두 완료되면 환경 세팅이 끝난 것이다. 결과는 `results/primer-test/`에 생긴다.

### 6) 공용 컨테이너 요청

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

## 2. 파이프라인 소개 {#pipelines}

| 파이프라인 | 데이터 | 위치 |
|---|---|---|
| [amplicon_16S_qiime_nf](https://github.com/KitHubb/amplicon_16S_qiime_nf) | 16S rRNA amplicon (V1V3, V3V4) | GitHub `KitHubb/amplicon_16S_qiime_nf` |
| nf-core/mag | Shotgun metagenome (assembly, MAG) | <!-- TODO: 서버 경로 --> |
| nf-core/taxprofiler | Shotgun metagenome (taxonomic profiling) | `/data/software/nextflow/taxprofiler-2.0.1/` |
| nf-core/funcscan | MAG 기능 분석 (ARG, Virulence factor) | `nf-core/funcscan -r 4.0.0` |

### amplicon_16S_qiime_nf {#amplicon-16s-qiime-nf}

연구실에서 만든 Illumina paired-end 16S rRNA(V1V3, V3V4) 분석 파이프라인이다.

**분석 흐름**

```text
FASTQ → FastQC/MultiQC → Cutadapt → FastQC/MultiQC → QIIME 2 import
      → DADA2 (고정 길이 또는 절단 길이 후보 비교) → taxonomy → MAFFT/FastTree → diversity
```

- 도구는 모두 컨테이너로 실행되므로 서버에 따로 설치할 필요가 없다. QIIME 2는 amplicon 2025.7 이미지를 쓴다.
- `trimm_optimal: true`이면 DADA2 forward/reverse 절단 길이 후보를 여러 개 돌려 보고, species 분류 비율 등으로 가장 높은 순위의 조합을 골라 다음 단계로 넘긴다.
- 자세한 옵션은 저장소의 [README (한국어)](https://github.com/KitHubb/amplicon_16S_qiime_nf#korean)를 참고한다.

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

### nf-core/funcscan (ARG·VF) {#nf-core-funcscan}

- 원문: [[Update] nf-core/funscan Setup for ARG and VF Screening (26.11.12)](https://bio-kcs.tistory.com/entry/Update-nf-corefunscan-for-ARG-VF-261112)
- 목적: Skin metagenome의 기능 연구. 항생제 내성 유전자(ARG)와 독성인자(VF)를 찾는다.
- 대상: 고세균과 세균만 해당한다.

!!! warning "입력은 MAG(fasta)만"
    funcscan은 **MAG(assembly 결과 fasta)에만** 적용된다. read 기반 분석은 [nf-core/taxprofiler](#nf-core-taxprofiler)를 사용한다.

**사용 도구**

| 도구 | 버전 | DB | 입력 | 출력 / 특징 |
|---|---|---|---|---|
| ABRicate | 1.0.1 | VFDB | MAG (fasta) | Virulence gene |
| AMRFinderPlus | 4.0.23 | AMRFinderPlus DB | MAG (fasta) | AMR gene, drug class, mutation. 신뢰도가 높은 AMR 분석 도구 |
| RGI | 6.0.5 | CARD | MAG (fasta) / protein | 조금 더 포괄적인 AMR 분석 |
| hAMRonization | 1.1.9 | – | 위 도구 결과 | 전체 결과 표준화 |

컨테이너 이미지 위치: `/data/software/cache/singularity/ksy/`

추가할 수 있는 도구 (아직 이미지를 받지 않음):

- **DeepARG**: 딥러닝 기반 항생제 내성 유전자 예측
- **fARGene**: HMM 기반 신규·원거리 AMR 유전자 탐색
- **CAZyme**: 탄수화물·glycan 분해 효소 탐색
- **InterProScan**: 단백질 domain, family 기반 annotation

**1) Samplesheet**

```csv title="funcscan_samplesheet.csv"
sample,fasta
MAG001,/path/to/MAG001.fasta
MAG002,/path/to/MAG002.fasta
MAG003,/path/to/MAG003.fasta
```

**2) 파라미터 YAML**

```yaml title="params_minimal_pathogenic.yml"
input: "/path/to/funcscan_samplesheet.csv"
outdir: "/path/to/funcscan_results"

# MAG 유전자 예측
annotation_tool: "pyrodigal"
save_annotations: true

# 병원성 및 AMR 분석
run_arg_screening: true

# ABRicate + VFDB
arg_skip_abricate: false
arg_abricate_db_id: "vfdb"
arg_abricate_minid: 80
arg_abricate_mincov: 80

# AMRFinderPlus
arg_skip_amrfinderplus: false
arg_amrfinderplus_db: "/data/Reference/funcscan/4.0.0/amrfinderplus/latest"
arg_amrfinderplus_identmin: -1
arg_amrfinderplus_coveragemin: 0.5
arg_amrfinderplus_translationtable: 11
arg_amrfinderplus_plus: true

# RGI + CARD
arg_skip_rgi: false
arg_rgi_db: "/data/Reference/funcscan/4.0.0/card_rgi"
arg_rgi_alignmenttool: "BLAST"
arg_rgi_includeloose: false
arg_rgi_includenudge: false
arg_rgi_savejson: true

# 우선 제외
arg_skip_deeparg: true
arg_skip_fargene: true

# 통합 결과
arg_hamronization_summarizeformat: "tsv"

# DB를 결과에 중복 복사하지 않음
save_db: false
```

**3) 실행**

```bash
nextflow run nf-core/funcscan \
    -r 4.0.0 \
    -profile singularity \
    -c /path/to/low_resource.config \
    -params-file params_minimal_pathogenic.yml \
    -resume
```

<!-- TODO: low_resource.config 공용 위치 (원문: /data/home2/ksy/260527_BosanJin_Scalp_Shotgun/8_funcscan_pathogenic_setup/low_resource.config) -->

??? tip "도구 하나만 쓰고 싶다면 (예: ABRicate + VFDB만)"

    ```yaml
    input: "/path/to/funcscan_samplesheet.csv"
    outdir: "/path/to/results_abricate_vfdb"

    annotation_tool: "pyrodigal"
    save_annotations: true

    run_arg_screening: true

    arg_skip_abricate: false
    arg_abricate_db_id: "vfdb"
    arg_abricate_minid: 80
    arg_abricate_mincov: 80

    arg_skip_amrfinderplus: true
    arg_skip_rgi: true
    arg_skip_deeparg: true
    arg_skip_fargene: true
    arg_skip_argnorm: true
    ```

## 3. Reference 및 Singularity 위치 {#locations}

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
| FastQC 0.12.1 | `/data/software/singularity/quay.io-biocontainers-fastqc-0.12.1--hdfd78af_0.img` |
| MultiQC 1.27 | `/data/software/singularity/quay.io-biocontainers-multiqc-1.27--pyhdfd78af_0.img` |

amplicon_16S_qiime_nf용 QC 설정 파일: `/data/software/singularity/amplicon_16S_qc.config` (위 FastQC·MultiQC 경로가 들어 있음)

### nf-core/funcscan Database

| DB | 위치 | 버전 / 비고 |
|---|---|---|
| VFDB (ABRicate) | `/data/Reference/funcscan/4.0.0/abricate_vfdb_setA_20261106/` | 2026-11-06 업데이트 (기존 2021), 4,891개 |
| AMRFinderPlus DB | `/data/Reference/funcscan/4.0.0/amrfinderplus/latest/` | 2025-07-16.1 |
| CARD (RGI) | `/data/Reference/funcscan/4.0.0/card_rgi/` | RGI의 AMR 유전자·내성 기전·variant 분석 |

AMRFinderPlus 결과에는 AMR 유전자(bla, tet, erm, mec, van 등), 항생제 계열(beta-lactam, macrolide, tetracycline 등), identity·coverage·검출 방법, point mutation 기반 내성이 들어 있다.

### QIIME 2 Reference

| 종류 | 위치 |
|---|---|
| QIIME 2 2025.7 classifier (Bacteria) | `/data/Reference/QIIME2-2025.7/Bacteria/` |
| QIIME 2 amplicon 2025.7 이미지 | `/data/software/singularity/qiime2_amplicon_2025.7.sif` |

<!-- TODO: 그 밖의 공용 .sif 목록 -->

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

## 4. YAML 파일 작성 및 amplicon_16S_qiime_nf 실행 {#run-amplicon-16s-qiime-nf}

### 1) 입력 준비

**FASTQ**: 샘플마다 R1/R2 한 쌍을 한 폴더에 둔다.

```text
reads/
  S01_1.fastq.gz
  S01_2.fastq.gz
  S02_1.fastq.gz
  S02_2.fastq.gz
```

- 위 파일은 `reads: "/path/to/reads/*_{1,2}.fastq.gz"`로 지정하고, 샘플 ID는 `S01`, `S02`가 된다.
- 파일명이 `_R1_001.fastq.gz` 형태면 `*_{R1,R2}_001.fastq.gz`를 쓴다.
- CSV samplesheet(`--input`)는 쓰지 않는다.

**Metadata**: 첫 열이 `sample-id`인 **탭 구분** 파일. 샘플 ID는 파일명에서 뽑은 ID와 정확히 같아야 한다.

```bash
printf 'sample-id\tgroup\nS01\tcontrol\nS02\ttreatment\n' > metadata.tsv
```

**Classifier**: QIIME 2 amplicon 2025.7과 호환되는 classifier `.qza` (SILVA, GG2 등). 연구실 공용 classifier는 `/data/Reference/QIIME2-2025.7/Bacteria/`에 있다.

### 2) `analysis.yml` 작성

분석마다 폴더를 하나 만들고, 그 안에 `analysis.yml`을 작성한다. 경로는 모두 **절대 경로**로 쓴다.

```yaml title="analysis.yml"
region: V3V4                                   # V1V3 또는 V3V4
reads: "/path/to/reads/*_{1,2}.fastq.gz"
metadata: "/path/to/metadata.tsv"
classifier: "/data/Reference/QIIME2-2025.7/Bacteria/<classifier>.qza"
outdir: "/path/to/results"
run_label: "experiment01"
trimm_optimal: true                            # 절단 길이 후보 비교
taxonomy_label: SILVA
taxonomy_confidence: 0.7
diversity_enabled: true
sampling_depth: 1000                           # 샘플 read 수를 보고 조정

# 연구실 서버의 공용 QC 이미지
fastqc_sif: "/data/software/singularity/quay.io-biocontainers-fastqc-0.12.1--hdfd78af_0.img"
multiqc_sif: "/data/software/singularity/quay.io-biocontainers-multiqc-1.27--pyhdfd78af_0.img"
```

| 영역 | Forward primer (5′→3′) | Reverse primer (5′→3′) |
|---|---|---|
| V1V3 (기본값) | `AGAGTTTGATCCTGGCTCAG` | `ATTACCGCGGCTGCTGG` |
| V3V4 | `CCTACGGGNGGCWGCAG` | `GACTACHVGGGTATCTAATCC` |

다른 primer를 쓰려면 `primer_f`, `primer_r`를 YAML에 추가한다.

### 3) 실행

```bash
cd /path/to/analysis_folder
nextflow run KitHubb/amplicon_16S_qiime_nf -r v0.1.0 \
    -profile singularity \
    -params-file analysis.yml \
    -work-dir /path/to/work \
    -resume
```

- `-r v0.1.0`: 파이프라인 버전을 고정한다. 논문·보고서에는 이 버전을 기록한다.
- 중간에 멈췄다면 **같은 폴더에서 같은 `-work-dir`로** 다시 실행하면 `-resume`이 끝난 단계를 건너뛴다.
- 서버 자원(CPU, 메모리)을 줄이려면 `site.config`를 만들어 `-c site.config`로 넣는다 ([README 6절](https://github.com/KitHubb/amplicon_16S_qiime_nf#ko-resources) 참고).

### 4) 결과 확인

결과는 `outdir` 아래에 단계별로 생긴다.

| 폴더 | 내용 |
|---|---|
| `01_raw_qc/`, `03_clean_qc/` | 필터 전·후 FastQC/MultiQC |
| `02_cutadapt_q20/` | Primer 제거된 FASTQ, trimming 요약 |
| `04_qiime2_import/` | Manifest, paired-end QZA, quality summary |
| `05_dada2/` 또는 `05_trimm_optimal_*/` | DADA2 결과 (최적화 시 후보별 결과와 `selected/`) |
| `06_taxonomy/` | `taxonomy_<LABEL>.qza`, `taxa-bar-plots_<LABEL>.qzv` |
| `07_phylogeny/`, `08_diversity/` | 계통수, 다양성 분석 |

`trimm_optimal: true`로 돌렸다면 `05_trimm_optimal_<LABEL>/selected/`의 `optimal_selection.tsv`에서 선택된 절단 길이를 확인한다.
