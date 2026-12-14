---
layout: default
title: Nextflow란?
parent: Nextflow 가이드
nav_order: 1
permalink: /projects/nextflow/what-is-nextflow/
---

# Nextflow란?

- 작성자: 김소연
- 원문: [Nextflow 알아보기 (Bioinfo_newbie)](https://bio-kcs.tistory.com/entry/Nextflow-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0)

!!! note "작성 중"
    블로그 원문을 옮기는 중입니다. `TODO` 표시가 있는 곳은 아직 내용이나 이미지가 들어가지 않은 부분입니다.

## 1. Workflow manager가 필요한 이유

<!-- TODO: 블로그 원문 "Nextflow 알아보기"의 도입부 이전 -->

## 2. Nextflow의 특징

**병렬 처리와 분산 컴퓨팅**
: 여러 단계로 이루어진 분석 파이프라인에서, 서로 의존하지 않는 단계는 앞 단계가 끝나기를 기다리지 않고 동시에 실행된다.

**재현성 (Reproducibility)**
: nf-core에 등록된 파이프라인은 컨테이너로 배포되므로 사용자가 도구를 하나하나 설치할 필요가 없고, 어느 서버에서 실행하든 같은 분석은 같은 결과를 내야 한다.

<!-- TODO: 블로그 원문의 나머지 내용(process / channel / workflow 개념, 이미지) 이전 -->

## 3. 왜 Container와 함께 쓰는가?

### Conda vs Container 예시

Conda 환경을 만들어 QIIME2를 설치하는 경우:

```bash
# install conda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh

source ~/.bashrc
conda update conda

# Make qiime2 env
conda create -n qiime2-amplicon -c conda-forge -c bioconda qiime2=2024.10
conda activate qiime2-amplicon
qiime --help
```

Container 이미지를 내려받아 사용하는 경우:

```bash
# download image
apptainer pull qiime2-2024.10.sif \
    docker://quay.io/qiime2/amplicon:2024.10

# run
apptainer exec qiime2-2024.10.sif \
    qiime tools list
```

### Dependency hell

연구를 하다 보면 패키지 A는 numpy 1.21이 필요하고, 패키지 B는 numpy 1.24 이상이 필요한 경우가 생긴다.
같은 환경에 두 패키지를 함께 설치하면 서로 충돌하여 어느 쪽도 제대로 동작하지 않는다.

⇒ 이렇게 패키지들의 의존성이 서로 충돌하는 상황을 **Dependency Hell**이라고 한다.

### 가상화 (Virtualization)

- **배경**: 서버 자원을 효율적으로 쓰기 위해 가상화를 사용한다.
- **정의**: 물리적 서버 하나를 여러 개의 가상 서버로 나누어 활용하는 기술.
- 하드웨어(CPU, Memory 등) 위에서 HW, OS, Application을 통째로 디지털 복제본으로 가상화한 것이 **가상 머신(VM)**이다.
- VM이 요구하는 자원을 더 가볍게 만든 것이 **컨테이너(Container)**로, 애플리케이션 코드와 의존 요소(Library, Runtime 환경)를 하나의 패키지로 묶어 격리된 환경에서 실행한다.
  ([삼성SDS 클라우드 용어사전](https://www.samsungsds.com/kr/cloud-glossary/what-is-a-container.html))

### Container란?

- **Google**: 소프트웨어 서비스를 실행하는 데 필요한 특정 버전의 언어 런타임, 라이브러리 같은 종속 항목과 애플리케이션 코드를 함께 담은 경량 패키지.
- **AWS**: 애플리케이션 코드, 라이브러리, 클라우드에서 실행하는 데 필요한 기타 종속성을 포함한 소프트웨어 코드 패키지.

컨테이너는 **OS + 코드 + 모든 의존성 라이브러리를 하나의 도시락에 담은 것**과 같다.

- 소프트웨어에 필요한 모든 것이 컨테이너 안에 이미 들어 있다.
- 호스트 서버 환경과 독립적으로, 어디서나 실행된다.
- "내 컴퓨터에서는 되는데…" 문제를 없앤다.

Google에 따르면 Gmail, YouTube, Google 검색까지 Google의 모든 제품이 컨테이너 안에서 실행된다
([Google Cloud: 컨테이너란?](https://cloud.google.com/learn/what-are-containers?hl=ko)).
컨테이너를 배포·관리하는 Kubernetes도 오픈소스로 공개되어 있다.

### Virtual Machine vs Container

<!-- TODO: 이미지 - VM vs Container 구조 비교 그림 (img/vm-vs-container.png) -->

| Virtual Machine | Container |
|---|---|
| Host OS + **Guest OS** + Library + App | Host OS + Container engine + Library + App |
| 하드웨어 수준의 가상화 | OS 수준의 가상화 (Host의 커널 공유, Guest OS 불필요) |
| GB 단위 | MB 단위 |

참고: [What are containers in cloud computing (Back4App)](https://blog.back4app.com/what-are-containers-in-cloud-computing/)

### Conda로는 안 될까?

**Conda**: 과학 소프트웨어(주로 Python)를 위한 사용자 수준의 패키지·의존성 관리 도구
([conda tutorial](https://geohackweek.github.io/datasharing/01-conda-tutorial/)).

- Python/R 환경과 패키지 버전을 관리한다.
- 격리된 가상 환경을 지원한다.
- **OS나 시스템 수준 라이브러리는 격리하지 않는다.**

다중 사용자 HPC에서의 한계:

1. **OS 의존성**: 호스트 OS와 시스템 라이브러리(glibc, CUDA)에 의존한다.
2. **재현성 문제**: `environment.yml`이 완전한 재현을 보장하지 않는다. 의존성 해석 결과와 시스템 차이에 영향을 받는다.
3. **환경 난립**: 사용자마다 환경이 빠르게 늘어나 중복되고 관리되지 않는 환경이 쌓인다.
4. **변경 가능한 환경**: Conda 환경은 수정이 가능해서, 공유 환경에서는 한 사용자의 변경이 모든 사용자에게 영향을 준다.
5. **스케줄러 문제 (SLURM)**: 배치 작업에서 Conda가 자동으로 초기화되지 않는다.

!!! tip "그렇다면 Conda는 필요 없을까?"
    그렇지 않다. 단일 도구를 쓸 때 Conda는 빠르고 디버깅이 쉽다.
    다만 Metagenome 분석처럼 여러 도구를 하나의 분석 단위로 묶어 실행할 때는 컨테이너가 적합하다.

### 연구자가 컨테이너를 쓰는 이유

| 목적 | 설명 |
|---|---|
| Reproducibility | 분석 환경을 그대로 보존해 다른 사람이 결과를 재현할 수 있다 |
| Collaboration | 코드뿐 아니라 환경 전체를 공동 연구자와 공유한다 |
| Deployment | 여러 서버에서 재설정 없이 같은 환경을 실행한다 |
| Publication | 일부 저널은 재현 가능한 컨테이너 제출을 권장하거나 요구한다 |

### 일반 서버(Native) vs Container

| 항목 | 일반 서버 (Native) | Container |
|---|---|---|
| 설치 | 서버에 pip, apt, conda로 직접 설치 | 이미지 안에 미리 설치됨 |
| 관리자 권한 | 필요할 때가 있음 | 필요 없음 (Singularity) |
| 환경 충돌 | 발생할 수 있음 | 완전히 격리됨 |
| 지원 OS | 제한 없음 | Linux만 (Mac/Windows 불가) |
| 속도 | 기준 | 빠르고 가벼움 (VM보다 훨씬 효율적) |

## 4. 왜 Singularity인가? {#singularity}

참고 영상: [Singularity introduction (YouTube)](https://www.youtube.com/watch?v=9015kJyMBcw)

### 컨테이너의 종류

<!-- TODO: 이미지 - 컨테이너 종류 비교 (원문: CentOS 7.9에 Singularity 환경 구축 글) -->

자세한 정리: [[Container] CentOS 7.9에 Singularity 환경 구축, 분석 도구 다운로드 및 사용](https://bio-kcs.tistory.com/entry/Container-CentOS-79%EC%97%90-Singularity-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95-%EB%B6%84%EC%84%9D-%EB%8F%84%EA%B5%AC-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EB%B0%8F-%EC%82%AC%EC%9A%A9)

### Docker 대비 Singularity의 장점

- **연구용 HPC 환경을 염두에 두고 만들어졌다.**
- **Root 권한이 필요 없다.**
    - Docker는 sudoer만 쓸 수 있지만, Singularity는 모든 사용자가 쓸 수 있다.
    - HPC에는 관리자가 아닌 사용자가 대부분이다.
    - 일부 기능(예: `build`)은 sudoer 전용이다.
- **호스트 파일시스템과 자연스럽게 연동된다.**
    - 컨테이너 안에서도 '나'로 실행된다.
    - Docker는 완전히 분리된 namespace를 쓴다.
- **bash에 익숙하면 바로 쓸 수 있다.**
    - Singularity 컨테이너는 일반 파일·디렉토리처럼 다룬다.
    - Docker 컨테이너는 전용 CLI로 다뤄야 한다.

### 주요 용어

| 용어 | 설명 |
|---|---|
| `.sif` | Singularity Image Format. OS + 라이브러리 + 도구가 모두 담긴 단일 파일 |
| `singularity exec` | 컨테이너 안에서 명령어 1개를 실행 |
| `-B` (bind) | 호스트 디렉토리를 컨테이너 안으로 마운트 |
| `singularity shell` | 컨테이너 내부 쉘로 진입 (인터랙티브 모드) |
| `singularity pull` | 원격 저장소에서 `.sif` 파일을 내려받기 |
| `singularity build` | 새 컨테이너 이미지 빌드 (관리자용) |

직접 실행해 보는 실습은 [Nextflow 공부하기 › 컨테이너 직접 실행해 보기](study.md#container)를, 연구실 공용 컨테이너 위치와 권한은 [연구실 내 Nextflow 사용해보기 › 환경 세팅](lab-usage.md#setup)을 참고한다.

## 5. nf-core

<!-- TODO: nf-core 소개 -->
