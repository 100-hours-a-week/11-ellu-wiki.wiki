# 1. 빅뱅(수작업) 배포 설계
## 1. 아키텍처 다이어그램

### 서비스 아키텍쳐
![](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/architecture_diagram.png)
![](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/application_diagram.png)


## **2. 배포 절차 설명서**

### Git Branch 전략

1. `main` = 운영 배포와 직접 연결

- **배포는 수작업**이므로 배포 기준이 되는 브랜치를 명확히 구분해야 함
- `main`은 오직 **완전한 기능**과 **안정성이 검증된 코드만 머지**하도록 관리해야 함

2. `develop` = 내부 QA, 테스트용 통합 브랜치

- `main` 직행은 위험 → `develop`에서 팀 단위 통합/테스트
- 이후 `main`에 머지되면 운영 반영
- 향후 CD 자동화 시에도 `develop → staging`, `main → prod` 흐름으로 확장 가능

3. `feature/*` = 파트/기능별 담당자 전용 공간

- 예시: `feature/ai-parsing`, `feature/calendar-ui`, `feature/schedule-api`
- Git PR 기반으로 코드 리뷰 및 협업 유도

- **버전 관리 + 협업**: 각 파트별 브랜치 전략(feature/#), PR 리뷰 가능
- **추후 CI/CD 연동**: GitHub Actions로 빌드 + 배포 자동화 연결이 간편
- **인프라 상태 가시화**: 커밋/태그 기반 배포 내역 추적 가능

### 수동 배포 절차 예시

```bash
# dev 인스턴스 접근
ssh dev@instance-ip
cd /home/looper/backend && git pull origin develop && ./gradlew build && systemctl restart backend
cd /home/looper/frontend && git pull origin develop && npm run build
sudo systemctl restart ai.service
```

> 모든 재시작은 로그 확인 후 수동 검수 [ 배포 절차 체크리스트 참고 ] 필요
> 

### **배포 절차 플로우차트**

### 배포 전후 단계별 시스템 상태 및 사용 도구 명세

| 단계 | 시스템 상태 | 주요 작업 | 사용 도구 및 명령 |
| --- | --- | --- | --- |
| 배포 전 | 정상 운영 중 | 없음 | 모니터링: `htop`, `systemctl status`, `docker ps` |
| 배포 시작 | SSH 접속 → 작업 진입 | SSH 로그인 | `ssh dev@<instance-ip>` |
| 프론트 소스 업데이트 | 빌드 전 정적 파일 존재 | Git Pull, npm 빌드 | `git pull`, `npm run build` |
| 백엔드 업데이트 | jar 재시작 전 상태 | Gradle 빌드 후 재시작 | `./gradlew build`, `systemctl restart backend` |
| AI 서버 재시작 | 기존 추론 컨테이너 실행 중 | 도커 컨테이너 재시작 | `docker restart ai-container` |
| DB 상태 점검 | PostgreSQL 가동 중 | 상태 확인 | `systemctl status postgresql`, `psql` |
| 서비스 확인 | 모든 구성요소 새 버전 구동 중 | 기능 smoke test | Postman, 브라우저 직접 확인, `curl` |

### 수작업 배포 절차 체크리스트

| 단계 | 작업 내용 | 담당자 | 확인 여부 |
| --- | --- | --- | --- |
| 1 | SSH 접속 | 각 파트 담당자 | ☐ |
| 2 | Git Pull (프론트/백엔드) | 각 파트 담당자 | ☐ |
| 3-1 | 백엔드 재시작 | 백엔드 담당자 | ☐ |
| 3-2 | 프론트 static rebuild | 프론트 담당자 | ☐ |
| 3-3 | AI 도커 컨테이너 재시작 | AI 담당자 | ☐ |
| 4 | 포트/로그 확인 | 클라우드 담당자 | ☐ |

## 3. 도입 배경 및 필요성

Looper 프로젝트는 회의록 기반 일정 생성이라는 목표를 가진 AI 캘린더 서비스

현재 시점 MVP 초기 단계에 해당하기 때문에 서비스 사용자 수는 부트캠프 내부 소규모(예상 100~150명)로 예상되며, 잦은 배포보다는 빠른 수정/실험, 비용 최적화가 우선됨

초기 구조에서는 DevOps 리소스나 CI/CD 환경이 부재한 상황에서, 빠르게 프로덕션을 올리고 실사용 테스트를 시작해야 하기 때문에 **Big Bang 방식의 수작업 배포**를 선택했 이 방식은 전체 서비스(프론트엔드, 백엔드, AI 서버, 데이터베이스)를 하나의 서버에 구성하고, SSH 및 Git pull, 수동 재시작을 통해 일괄 업데이트를 수행하는 구조

이는 수작업으로 인한 인적 오류나 롤백 어려움, 전체 중단 가능성 등의 단점이 있지만, 현재 서비스의 **사용량, 팀 규모, 요구 속도**에 비추어 봤을 때 MVP 개발 단계에서 가장 합리적인 선택이라고 판단

이 과정을 통해 추후 자동화 전환 시 문제 지점을 명확히 파악하고 개선 포인트를 구체화할 수 있을 것으로 예상


### 리소스/서비스 구성 요소 및 선정 이유


### 인스턴스 및 리소스 구성요소

| 항목 | 내용 | 이유 및 특이사항 |
| --- | --- | --- |
| 인스턴스 종류 | `e2-highmem-4` (GCP) | 추론에 필요한 RAM 확보 (Gemma 7B는 최소 16~32GB 필요), CPU 기반 배포로 비용 절감 |
| 위치 | 서울 리전 (asia-northeast3) | 사용자와 물리적 거리를 최소화하여 latency 감소 |
| OS | Ubuntu 22.04 LTS | 안정성과 패키지 최신화 유지 |
| 포트 설정 | 22, 80, 443, 내부 포트 등 오픈 | SSH, HTTP(S), FastAPI, DB 접근용 |
| 모델 저장 | `/root/.ollama/models` | ollama 캐시를 유지하여 재시작 시 로딩 시간 최소화 |
| 백업 방식 | 없음 (1단계 기준) | 단일 서버라 위험성 내포. 이후 CloudSQL 백업 또는 snapshot 적용 예정 |

> ❗️ 향후 AI 추론 부하 증가, 서비스 안정성 확보를 위해 VM을 "AI 전용 GPU VM"과 "웹 앱 전용 VM"으로 분리할 예정

### PostgreSQL + pgvector 도입 이유

- 참고 사항 : 현재 Vector DB Ranking
    
    https://db-engines.com/en/ranking/vector+dbms
    
- Elasticsearch:
    > “단어 중심 검색을 강화하는 검색 UX + 대시보드”
- VectorDB (pgvector 포함):
    > “의미 기반으로 Top 3개 문서만 정확하게 뽑아야 하는 RAG에는 더 적합”

- Secondary database models (기본적으로 RDB인데 추가적으로 Document, Key-Value, Graph, Geospatial, Vector 등을 지원하는 DB)
- PostgreSQL은 RDBMS지만, `pgvector`, `JSONB`, `PostGIS` 등의 확장을 통해 **벡터 검색, 문서형 저장, 위치 정보 연산** 등 다양한 secondary 데이터 모델을 지원, 이러한 범용성은 AI 기반 검색(RAG) 구조에 적합한 인프라 유연성을 제공함


### 초기 사양: CPU 인스턴스 스펙 선택 이유

> ✅ e2-highmem-4 (4vCPU / 32GB) 인스턴스를 사용
- Gemma 7B의 경우 CPU-only로 구동하기 위한 최소한의 메모리/성능 기준을 충족하며, 비용(약 $122/month) 측면에서도 효율적이라고 판단
- 응답 속도는 5~10초 수준으로, 약간의 지연 가능성 존재
- 초기 사용자가 많지 않고, MVP 단계에서는 비용 측면에서 매우 효율적이라고 판단
- 실시간 서비스가 아닌 회의록 후처리 방식의 사용 시나리오에는 충분히 수용 가능할 것으로 예상
- **현재 MVP 단계의 AI 서버는 "실시간 챗봇"이 아닌, "회의 종료 후 붙여넣는 burst성 요청"의 방식으로 설계**-

### [참고] 추후 마이그레이션 계획

> ✅ GPU VM 또는 CloudRun(GPU) 기반으로 전환할 예정 
- 성능 한계(응답시간 10초 초과, 동시 요청 병목 등)에 도달하면 `n1-standard-4 + T4 GPU` 구성으로 이전
- 혹은 사용량이 적고 비용을 더 줄이고자 할 경우, `CloudRun (GPU)` 환경으로 이전하여 모델 추론 서비스는 서버리스 구조로 사용 

> ✅ PostgreSQL + pgvector를 사용하여 VectorDB와 RDB를 통합 운영합니다.
- FastAPI에서 직접 벡터 임베딩을 저장 및 검색할 수 있으며, 기존 백엔드 시스템(SpringBoot)이 사용하는 DB 인스턴스를 공유함으로써 개발/운영 복잡도를 줄임
- 추후 데이터량 증가 또는 성능 이슈 발생 시, 외부 전용 VectorDB(ChromaDB, Faiss 등)로 분리 이전할 수 있도록 설계
- MySQL과 PostgreSQL을 분리해 운영할 경우, 인증/네트워크/쿼리 관리가 이중으로 필요하여 MVP 단계에서는 오히려 리스크가 증가 할 것으로 예상
- PostgreSQL은 ORM(JPA) 연동, JSONB, 트랜잭션 등 백엔드 서비스에도 무리 없이 사용 가능하여 통합에 유리 할 것으로 판단

> 초기부터 PostgreSQL로 통합하여 운영하며, AI 벡터 정보와 유저 일정 정보를 저장

## 4. 서비스 구성 요소

### 구성 명세 상세

| 구성 요소 | 역할 | 배포 방식 | 사용 도구 및 명령 | 특이사항 |
| --- | --- | --- | --- | --- |
| 프론트엔드 (Next.js) | 사용자 UI | GitHub → pull 후 로컬 빌드 | `npm install`, `npm run build`, nginx serve | nginx proxy 연동, 정적 SPA로 빌드됨 |
| 백엔드 (SpringBoot) | API 서버 (유저, 일정) | GitHub → pull 후 jar 재시작 | `./gradlew build`, `systemctl restart backend` | OAuth, JWT 포함, JPA로 PostgreSQL 연동 |
| AI 서버 (FastAPI + Ollama) | LLM 서빙, 일정 추론 | Docker 수동 실행 | `docker restart ai-container` | 내부에서 PostgreSQL + pgvector 직접 사용 |
| DB (PostgreSQL + pgvector) | 통합 데이터 저장소 | 시스템 부팅시 자동 실행 | `systemctl status postgresql` | 유저, 일정, 임베딩 벡터 모두 저장, 외부 접속 차단 |
| 소스 관리 | GitHub | Git CLI | `git pull origin develop` | 브랜치 전략 및 PR 리뷰 기반 운영 https://github.com/100-hours-a-week/11-ellu-wiki/wiki/Convention |
| 배포 채널 | SSH | GCP VM 접속 | `ssh dev@<ip>` | Cloud Console 또는 Terminal 이용 |

> 전체 구성은 단일 서버 안에서 운영되며, 별도 네트워크 경계 없이 모든 컴포넌트가 로컬 루프백(127.0.0.1)으로 통신함. AI 추론 포함 모든 기능이 한 인스턴스에 집중되어 있음

## 5. 가용성 및 장애 대응

| 항목 | 위험 요소 | 향후 개선 방향 |
| --- | --- | --- |
| DB 단일 장애 | PostgreSQL 프로세스 중단 시 전체 서비스 마비 | DB 이중화 또는 CloudSQL 이전 고려 |
| VM 단일 실패 | 인스턴스 다운 시 전체 서비스 중단 | 최소 2노드 분산 구조 고려 필요 |
| 배포 실수 | 직접 명령어 오타/누락 발생 가능 | CI/CD 자동화로 절차 일관성 확보 필요 |

- 현재 구조는 수작업 배포 기반으로, 단일 VM에 전체 서비스 컴포넌트를 올려놓은 구조
- PostgreSQL DB 인스턴스에 유저/일정/벡터 임베딩을 통합 저장함으로써, AI 추론과 백엔드 데이터 흐름 직관적으로 이해 할 수 있음
- Big Bang 방식의 수동 배포는 적은 사용자 수와 단일 개발자 구조에서 충분히 유지 가능
- 그러나 추후 **서비스 확장, 사용자 증가, 예측 불가능한 에러 발생**에 대비해 반드시 CI/CD, DB 이중화, 서비스 분리 구조로 발전해 나가야 함


<br>
<br>
<br>
<br>
<br>
<br>

# 2. CI 파이프라인 구축 설계
>CI 파이프라인을 통해 기존의 수작업 중심 개발/배포 방식을 벗어나, 보다 안전하고 일관된 자동화 개발 흐름을 확보할 수 있음. 특히, 보안 및 배포 무결성 확보 측면에서 취약점 스캐닝은 운영 환경을 보호하는 핵심 요소로 작용 할 수 있고, 테스트 자동화는 코드 품질을 체계적으로 관리할 수 있는 기반을 제공할 수 있을것으로 예상



 
## CI 도구 및 설계 

![](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/ci_cli.png)

###  1. GitHub
Git 기반 분산 버전 관리 시스템을 호스팅하는 곳으로, 소스코드를 안전하게 저장하고 브랜치 전략과 PR, 이슈 등을 통해 효율적인 협업이 가능

### ✅ 주요 기능 및 장점
- 소스코드 버전 관리 및 이력 추적 가능
- 브랜치를 활용한 기능 개발 및 병합
- GitHub Actions와 연동하여 자동화 가능
- 오픈소스 및 프라이빗 프로젝트 모두 지원
- 팀 단위 협업에 최적화

| 항목       | 설명                             |
|------------|----------------------------------|
| 유형       | Git 기반 분산 버전 관리 시스템    |
| 주요 기능  | Branch, Pull Request, PR Review |
| 통합       | GitHub Actions, Secrets 등       |

### 2. GitHub Actions

  GitHub에 통합된 CI/CD 플랫폼으로, 별도 리소스 없이 다양한 OS의 Runner에서 코드 변경 시 자동으로 테스트·빌드·배포를 수행할 수 있음

### ✅ 주요 기능 및 장점
- GitHub 내 통합된 CI 플랫폼으로 간편 설정
- Ubuntu/Linux 환경 Runner 무료 제공
- 이벤트 기반 트리거 (`push`, `pull_request`, `schedule` 등)
- 병렬 실행 및 매트릭스 빌드 지원
- 다양한 Marketplace 액션과 연동 가능

| 항목       | 설명                               |
|------------|------------------------------------|
| 실행 환경  | Ubuntu/MacOS/Windows               |
| 트리거     | Push, PR, Schedule 등               |
| 비용       | 퍼블릭 리포 무료, 프라이빗 리포 일부 무료      |

### 3. GitHub Secrets

Github 워크플로우에서 사용하는 민감 정보를 안전하게 저장하고 활용할 수 있는 보안 기능

### ✅ 주요 기능 및 장점
- API 키, 토큰, 비밀번호 등 민감 정보 암호화 저장
- `${{ secrets.SECRET_NAME }}` 형식으로 참조
- 별도 설정 없이 사용 가능 (GitHub 기본 제공)
- 공개 리포지토리에서도 안전하게 작동
- 조직 단위 또는 리포지토리 단위로 설정 가능

| 항목       | 설명                                 |
|------------|--------------------------------------|
| 보안성     | AES 암호화 저장, GitHub에서 자동 관리 |
| 사용 방식  | 워크플로우 내 환경변수로 참조         |
| 통합       | GitHub Actions에서 직접 사용 가능     |

### 4. Grype (Vulnerability Scanner)

컨테이너 이미지와 소스코드의 패키지를 분석하여 **CVE 기반의 보안 취약점**을 탐지하는 도구. 빌드 단계에서 자동으로 스캐닝하고, 심각한 취약점 발견 시 파이프라인을 실패시켜 보안을 강화

### ✅ 주요 기능 및 장점
- 다양한 OS 패키지 및 언어별 의존성 탐지 (Python, Node, Java 등)
- CVE 기반 취약점 탐지로 신뢰성 확보
- Docker 이미지, SBOM 분석 모두 가능
- JSON, 표 형식 리포트 출력 지원
- Syft와 연동해 SBOM 자동 생성 가능

| 항목         | 설명                                  |
|--------------|-----------------------------------------|
| 지원 대상     | Docker 이미지, 소스코드, 패키지 매니저  |
| 탐지 기준     | NVD, GitHub Advisory 등 CVE 데이터 기반 |
| 통합 환경     | GitHub Actions, Jenkins 등과 연동 가능 |

### 5. gcloud CLI

Google Cloud Platform CLI툴로 GCP에 존재하는 컴퓨팅 자원을 관리할 수 있는 도구. **Compute Engine**에 대한 SSH 접속, 배포, 리소스 모니터링 등을 자동화할 수 있음

### ✅ 주요 기능 및 장점
- GCP 자원에 대한 CLI 기반 제어 및 자동화
- SSH 터널링을 통한 프라이빗 네트워크 접근
- IAM 인증 기반 안전한 접근 보장
- 스크립트화가 가능하여 CI/CD에서 유용


| 항목       | 설명                                      |
|------------|-------------------------------------------|
| 접속 방식  | gcloud compute ssh                        |
| 통합       | GCE, IAM, Storage, VPC 등과 연동 가능     |
| 인증       | OAuth2 및 서비스 계정 기반 인증            |
---


## 설정 및 스크립트

### 필요 환경 변수 및 시크릿 키
| 환경변수 | AWS (frontend, backend 리포지토리) | GCP (AI 추론 모델 리포지토리) |
| --- | --- | --- |
| IMAGE_NAME: 빌드할 이미지 이름 | AWS_ACCESS_KEY_ID: AWS 엑세스 키 ID | GCP_SA_KEY: GCP 서비스 계정 키 |
| IMAGE_TAG: 이미지 태그 (Git SHA 또는 버전) | AWS_SECRET_ACCESS_KEY: AWS 시크릿 엑세스 키 | GCP_PROJECT_ID: GCP 프로젝트 ID |
|  | AWS_REGION: AWS 리전 | GCP_REGION: GCP 리전 |
|  | AWS_REGISTRY: ECR 저장소 이름 | GCP_REGISTRY: Artifact Registry 위치 |
|  |  | GCP_REPOSITORY: 레포지토리 이름 |


### Build/Test 스테이지
```yaml
# 예시 ci.yml

build:
    name: Build and Test
    runs-on: ubuntu-22.04
    permissions:
      contents: read
      security-events: write
    steps:
      - name: Checkout source code
        uses: actions/checkout@v4
      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
          cache: gradle
      - name: Build, unit tests and integration tests
        run: |
          chmod +x gradlew
          ./gradlew build
      - name: Code vulnerability scanning
        uses: anchore/scan-action@v3
        id: scan
        with:
          path: "${{ github.workspace }}"
          fail-build: false
          severity-cutoff: high
      - name: Upload vulnerability report
        uses: github/codeql-action/upload-sarif@v3
        if: success() || failure()
        with:
          sarif_file: ${{ steps.scan.outputs.sarif }}
      - name: Setup tools
        uses: alexellis/setup-arkade@v3

        package:

    
```

### Package/Publish 스테이지
```yaml
# 예시 ci.yml
name: Package and Publish
    if: ${{ github.ref == 'refs/heads/main' }}
    runs-on: ubuntu-22.04
    permissions:
        contents: read
    steps:
        - name: Checkout source code
        uses: actions/checkout@v4

        - name: Set up Google Cloud CLI
        uses: google-github-actions/auth@v2
        with:
            credentials_json: ${{ secrets.GCP_SA_KEY }}

        - name: Configure gcloud
        run: |
            gcloud config set project ${{ secrets.GCP_PROJECT_ID }}
            gcloud config set compute/region ${{ secrets.GCP_REGION }}

        - name: Zip source code
        run: zip -r app.zip .

        - name: Copy source code to GCE instance
        run: |
            gcloud compute scp app.zip \
            ${{ env.GCE_INSTANCE_NAME }}:~/app.zip \
            --zone=${{ secrets.GCP_ZONE }}

        - name: SSH into GCE and deploy
        run: |
            gcloud compute ssh ${{ env.GCE_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="unzip -o ~/app.zip -d ~/app && cd ~/app && ./deploy.sh"
```


## CI 도입 예상 효과 및 개선 사항
| **항목** | **기대 효과** |
| --- | --- |
| **자동화된 빌드/배포** | 휴먼에러 가능성 최소화, 일관된 환경에서 빌드 및 배포 진행 |
| **자동 테스트 실행** | 코드 병합 시점에서 즉시 오류 감지 → 버그 발견 시점 앞당김 |
| **취약점 스캔 자동화** | 배포 전 보안 위험 차단, 이미지 안전성 확보 |
| **리포트 자동 생성 및 저장** | PR 코멘트, Github Artifacts, SARIF 업로드 등을 통한 시각화 및 감사 추적 가능 |

| **항목** | **개선 전** | **CI 도입 후** |
| --- | --- | --- |
| 빌드+배포 시간 | 평균 1시간~1시간 30분 (수동) | 평균 10~20분 (자동) |
| 테스트 누락율 | 높음 | 0% (PR마다 테스트 강제 실행) |
| 취약점 발견 시점 | 운영 중 발견 | 빌드 단계에서 사전 차단 |
| 오류 회귀율 | 높음 | 테스트/정적분석 자동화로 감소 |


# 3. CD 파이프라인 설계