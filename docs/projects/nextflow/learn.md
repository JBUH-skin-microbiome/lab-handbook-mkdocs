---
layout: default
title: Nextflow 배우기
parent: Nextflow 가이드
nav_order: 2
permalink: /projects/nextflow/learn/
---

# Nextflow 배우기

이 페이지 순서대로 보면 됩니다.

1. 용어를 익힌다.
2. 파이프라인의 구성 요소(module, subworkflow, workflow)를 이해한다.
3. local 모듈과 nf-core 모듈의 차이를 안다.
4. 작은 예제로 Nextflow가 어떻게 돌아가는지 본다.
5. 연구실 서버에서 Singularity 컨테이너를 직접 받아 실행해 본다.
6. 공식 튜토리얼로 깊이 공부한다.

## 1. Nextflow 용어 {#terms}

| 용어 | 뜻 |
|---|---|
| **Process** | 분석 한 단계. 입력(`input`), 출력(`output`), 실행할 명령어(`script`)로 이루어진다. 예: FastQC 1번 실행 |
| **Channel** | process 사이로 데이터(파일, 값)를 흘려보내는 통로. 샘플 하나하나가 channel의 원소가 된다 |
| **Operator** | channel을 가공하는 함수. 예: `map`, `filter`, `collect`, `view` |
| **Task** | process가 입력 하나에 대해 실제로 실행된 1회분. 샘플이 10개면 같은 process의 task가 10개 생긴다 |
| **Work directory** | task마다 만들어지는 작업 폴더 (`work/ab/12cd...`). 중간 파일과 로그가 여기 남는다 |
| **Executor** | task를 어디서 실행할지 정하는 것. 예: `local`(현재 서버), `slurm`(클러스터) |
| **Config** | 실행 설정 파일 (`nextflow.config`, `-c my.config`). CPU·메모리, 컨테이너, executor 등을 지정한다 |
| **Profile** | 미리 묶어 둔 설정 세트. `-profile singularity`처럼 골라서 쓴다 |
| **Params** | 사용자가 바꾸는 분석 파라미터. 명령줄(`--input`)이나 YAML/JSON 파일(`-params-file`)로 넣는다 |
| **Container** | 각 process가 실행될 환경. 연구실에서는 Singularity 이미지(`.sif`)를 쓴다 |
| **Samplesheet** | 샘플 이름과 FASTQ 경로를 적은 CSV. 대부분의 nf-core 파이프라인의 `--input` |
| **nf-core** | 커뮤니티가 같은 규칙으로 만들고 검증한 Nextflow 파이프라인 모음 (예: ampliseq, mag, taxprofiler) |

!!! tip "하이픈 하나(`-`) vs 둘(`--`)"
    - `-resume`, `-profile`, `-c`, `-params-file`처럼 **하이픈 하나**는 Nextflow 자체 옵션이다.
    - `--input`, `--outdir`처럼 **하이픈 둘**은 파이프라인 파라미터(params)다.

## 2. 기본적인 구성 요소 이해하기 {#components}

nf-core는 파이프라인을 아래 단위로 나누어 부른다.

| 단위 | 뜻 | 예 |
|---|---|---|
| **Module** | 더 이상 쪼갤 수 없는 기능 단위. 도구 하나를 실행한다 (process 하나에 해당) | FastQC로 품질 검사 |
| **Subworkflow** | 여러 module을 연결한 묶음. 최소 두 개의 module로 이루어진다 | FastQC·MultiQC 품질 검사 + Cutadapt 전처리를 묶은 "NGS 전처리" subworkflow |
| **Component** | module과 subworkflow를 함께 가리키는 말 | |
| **Workflow** | 하나 이상의 입력을 받아 출력까지 이어지는 end-to-end 파이프라인. `.nf` 파일(보통 `main.nf`)에 작성한다 | nf-core/ampliseq, nf-core/mag |

참고: [nf-core terminology](https://nf-co.re/docs/community/terminology)

## 3. local 모듈과 nf-core 모듈 {#modules}

Nextflow의 큰 장점은 **nf-core**에 있다.
module을 각자 따로 만드는 대신 공용 module을 공유하므로, 필요한 module을 바로 가져다 쓸 수 있다.
현재 제공되는 module은 [nf-co.re/modules](https://nf-co.re/modules)에서 찾아볼 수 있다.

Nextflow 개발진 세미나에서 권하는 순서는 다음과 같다.

1. 쓰려는 도구를 먼저 **nf-core module에서 찾아본다.** 있으면 `nf-core modules install`로 파이프라인에 추가한다.

    ```bash
    nf-core modules install fastqc
    ```

2. nf-core에 원하는 module이 **없을 때만 local module을 만든다.**

| 구분 | nf-core module | local module |
|---|---|---|
| 만드는 사람 | nf-core 커뮤니티 (검토·테스트됨) | 나 / 연구실 |
| 가져오는 법 | `nf-core modules install <도구>` | 직접 작성 |
| 저장 위치 | `modules/nf-core/` | `modules/local/` |

참고:

- [nf-core bytesize 6: DSL2 – using modules in pipelines](https://nf-co.re/events/2021/bytesize-6-dsl2-using-modules-pipelines/)
- [nf-core: Creating components](https://nf-co.re/docs/developing/components/creating-components)

## 4. Nextflow 기초 {#basics}

### 1) 가장 작은 파이프라인

`hello.nf`

```groovy
params.greeting = 'Hello'

process SAY_HELLO {
    input:
    val name

    output:
    stdout

    script:
    """
    echo '${params.greeting}, ${name}!'
    """
}

workflow {
    names = channel.of('QIIME2', 'Kraken2', 'MetaPhlAn')
    SAY_HELLO(names).view()
}
```

- `channel.of(...)`로 값 3개가 든 channel을 만든다.
- `SAY_HELLO`는 channel의 값마다 한 번씩, 즉 task 3개로 실행된다. 서로 기다리지 않으므로 **병렬로** 돈다.
- `.view()`는 결과를 화면에 출력하는 operator다.

### 2) 실행하기

```bash
nextflow run hello.nf
nextflow run hello.nf --greeting '안녕'      # params를 명령줄에서 바꾸기
```

실행하면 아래가 생긴다.

| 생기는 것 | 내용 |
|---|---|
| `work/` | task별 작업 폴더. 폴더 안의 `.command.sh`(실제 실행된 명령), `.command.log`, `.command.err`로 디버깅한다 |
| `.nextflow.log` | 전체 실행 로그. 에러가 나면 가장 먼저 확인한다 |
| `.nextflow/` | 실행 기록(캐시). `-resume`에 쓰인다 |

### 3) `-resume`: 끝난 단계는 건너뛰기

```bash
nextflow run hello.nf -resume
```

중간에 실패하거나 파라미터를 고쳐 다시 돌릴 때, 입력과 코드가 바뀌지 않은 task는 캐시된 결과를 그대로 쓴다.
큰 metagenome 분석에서는 **항상 `-resume`을 붙여 실행**하는 습관을 들이자.

!!! warning
    `work/` 폴더를 지우면 `-resume`이 동작하지 않는다. 분석이 완전히 끝나고 결과(`--outdir`)를 확인한 뒤에 정리한다.

### 4) 파라미터를 YAML 파일로 넣기

명령줄이 길어지면 params를 YAML 파일에 적어 둔다. 어떤 설정으로 돌렸는지 기록으로도 남는다.

```yaml title="params.yaml"
input: samplesheet.csv
outdir: results
```

```bash
nextflow run <pipeline> -profile singularity -params-file params.yaml -resume
```

## 5. 컨테이너 직접 실행해 보기 {#container}

Nextflow는 `-profile singularity`로 실행하면 각 process를 Singularity 컨테이너 안에서 돌린다.
그 전에 연구실 서버에서 컨테이너를 직접 받아 실행해 보자. 개념은 [Nextflow란? › 왜 Singularity인가?](what-is-nextflow.md#singularity)를 참고한다.

### 1) 이미지 빌드 & Pull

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

### 2) 컨테이너 실행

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

연구실 공용 컨테이너 위치와 권한 확인은 [연구실 내 Nextflow 사용해보기 › 환경 세팅](lab-usage.md#setup)을 참고한다.

## 6. 공식 튜토리얼 {#official-training}

Nextflow 공식 교육 사이트: **[training.nextflow.io](https://training.nextflow.io/latest/)**

- 상단 언어 메뉴에서 **한국어**를 고를 수 있다.
- 실습 환경은 GitHub Codespaces(브라우저에서 바로 실습), 로컬 devcontainer, 직접 설치 중에서 고른다. 처음에는 Codespaces가 가장 편하다.

### 추천 학습 순서

| 순서 | 과정 | 내용 | 누가 |
|---|---|---|---|
| 1 | [Nextflow Run](https://training.nextflow.io/latest/nextflow_run/) | 코드 작성 없이 파이프라인 실행, 결과 확인, 컨테이너, 기본 설정 | 모두 |
| 2 | [Use nf-core](https://training.nextflow.io/latest/nfcore_use/) | nf-core 파이프라인을 찾고, 실행하고, 설정하기 | 모두 |
| 3 | [Configure Execution](https://training.nextflow.io/latest/config_exec/) | 리소스, 재시도, 실행 profile 설정 | 서버에서 직접 돌리는 사람 |
| 4 | [Hello Nextflow](https://training.nextflow.io/latest/hello_nextflow/) | 파이프라인을 처음부터 직접 작성 | 파이프라인을 만들거나 고칠 사람 |
| 5 | [Build with nf-core](https://training.nextflow.io/latest/nfcore_build/) | nf-core 템플릿과 모듈로 파이프라인 개발 | 파이프라인 개발자 |

그 밖에 주제별 미니 과정인 [Side Quests](https://training.nextflow.io/latest/side_quests/)와, 분야별 과정(Genomics, RNAseq 등)이 있다.

### 그 밖의 참고 자료

- [Nextflow 공식 문서](https://www.nextflow.io/docs/latest/)
- [nf-core 파이프라인 목록](https://nf-co.re/pipelines)
- [Harvard_Workflow management introduction_2024](https://informatics.fas.harvard.edu/workshops/short-trainings/workflow-managers/Workflow_managers.pdf)
- [Nextflow tutorial (novice)](https://mahesh-panchal.github.io/nextflow-novice/02-language/index.html)
