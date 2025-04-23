# **1. 도입 배경 및 필요성**

> MVP 단계에서의 빠른 개발-배포 사이클을 위한 **Big Bang 방식 수작업 배포 설계**

Looper 프로젝트는 <u>**회의록 기반 일정 생성이라는 목표를 가진 AI 캘린더 서비스**</u> 서비스입니다.

현재 시점 MVP 초기 단계에 해당하기 때문에 서비스 사용자 수는 부트캠프 내부 소규모(예상 100~150명)로 예상되며, 잦은 배포보다는 <u>빠른 수정/실험, 비용 최적화</u>가 우선시 됩니다.

초기 구조에서는 DevOps 리소스나 CI/CD 환경이 부재한 상황에서, 빠르게 프로덕션을 올리고 실사용 테스트를 시작해야 하기 때문에 <u>**Big Bang 방식의 수작업 배포**</u>를 선택했습니다.

이 방식은 전체 서비스(프론트엔드, 백엔드, AI 서버, 데이터베이스)를 하나의 서버에 구성하고, SSH 및 Git pull, 수동 재시작을 통해 일괄 업데이트를 수행하는 구조입니다.

이는 <u>수작업으로 인한 인적 오류나 롤백 어려움, 전체 중단 가능성 등</u>의 단점이 있지만, 현재 서비스의 **사용량, 팀 규모, 요구 속도**에 비추어 봤을 때 MVP 개발 단계에서 가장 합리적인 선택이라고 판단되어 선정하게 되었습니다.

이 과정을 통해 추후 자동화 전환 시 문제 지점을 명확히 파악하고 개선 포인트를 구체화할 수 있을 것으로 예상됩니다.

<br>

# **2. 현재 아키텍처 구성도 및 기술 요소 명세**

## 2-1. 서비스 아키텍쳐

![](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/architecture_diagram_mvp.png)

### 각 컴포넌트(프론트, 백, AI, DB) 배치와 통신 구조

모든 컴포넌트가 단일 VM(e2-highmem-4) 내에서 운영되므로 로컬 루프백(127.0.0.1) 인터페이스를 통해 지연 시간 없이 빠르게 통신하나, 단일 장애점(Single Point of Failure)이 존재하는 구조입니다.

또한 GCP Cloud DNS와 Cloud NAT를 통해 도메인 관리 및 네트워크 주소 변환을 처리하고 있습니다.

## 2-2. GCP 네트워크 인프라 구성 상세

### 인스턴스 사양, 포트, 네트워크 조건

| 항목 | 내용 | 이유 및 특이사항 |
| --- | --- | --- |
| 인스턴스 종류 | `e2-highmem-4` (GCP) | 추론에 필요한 RAM 확보 (Gemma 7B는 최소 16~32GB 필요), CPU 기반 배포로 비용 절감 |
| 위치 | 서울 리전 (asia-northeast3) | 사용자와 물리적 거리를 최소화하여 latency 감소 |
| OS | Ubuntu 22.04 LTS | 안정성과 패키지 최신화 유지 |
| 포트 설정 | 22, 80, 443, 내부 포트 등 오픈 | SSH, HTTP(S), FastAPI, DB 접근용 |
| 모델 저장 | `/root/.ollama/models` | ollama 캐시를 유지하여 재시작 시 로딩 시간 최소화 |
| 백업 방식 | 없음 (1단계 기준) | 단일 서버라 위험성 내포. 이후 CloudSQL 백업 또는 snapshot 적용 예정 |

> ❗️ 향후 AI 추론 부하 증가, 서비스 안정성 확보를 위해 VM을 "AI 전용 GPU VM"과 "웹 앱 전용 VM"으로 분리할 예정

### 👀 CPU 인스턴스 스펙 선정 기준

- Gemma 7B의 경우 CPU-only로 구동하기 위한 최소한의 메모리/성능 기준을 충족하며, 비용(약 $122/month) 측면에서도 효율적이라고 판단
- 응답 속도는 5~10초 수준으로, 약간의 지연 가능성 존재
- 초기 사용자가 많지 않고, MVP 단계에서는 비용 측면에서 매우 효율적이라고 판단
- 실시간 서비스가 아닌 회의록 후처리 방식의 사용 시나리오에는 충분히 수용 가능할 것으로 예상

- ->  **현재 MVP 단계의 AI 서버는 "실시간 챗봇"이 아닌, "회의 종료 후 붙여넣는 burst성 요청"의 방식으로 설계**되었기 때문에 초기 사양에서 큰 무리가 없을 것으로 예상됩니다.

### [참고] 추후 마이그레이션 계획

- 성능 한계(응답시간 10초 초과, 동시 요청 병목 등)에 도달하면 `n1-standard-4 + T4 GPU` 구성으로 이전 예정
- 혹은 사용량이 적고 비용을 더 줄이고자 할 경우, `CloudRun (GPU)` 환경으로 이전하여 모델 추론 서비스는 서버리스 구조로 변경하는 방안도 고려중입니다.

### GCP Load Balancer 구성

- 종류: HTTP(S) Load Balancer
- IP 주소: 34.120.156.78 (고정 IP 할당)
- 포트: 80, 443 (HTTP, HTTPS)
- 백엔드 서비스: Compute Engine VM (10.128.0.2)
- 상태 점검: 30초 간격, /health 엔드포인트 모니터링

### 👀 NGINX가 아닌 GCP LB 선정 이유

1. 초기 설정의 간소화: 별도의 웹 서버 구성 및 유지 관리 필요 없이 GCP 콘솔에서 몇 분 만에 설정 가능합니다. NGINX는 설치, 설정 파일 작성, 인증서 관리 등 추가 작업이 필요합니다.
2. SSL 인증서 자동 관리: Let's Encrypt 연동으로 인증서 발급 및 갱신이 자동화되어 있어 별도 관리가 필요 없습니다. NGINX는 인증서 갱신을 위한 cron job 등 추가 구성이 필요합니다.
3. 안정적인 도메인 연결: DNS 설정과 IP 관리가 GCP 내에서 통합적으로 이루어져 도메인 연결의 안정성이 향상됩니다.
4. 확장성을 위한 사전 준비: 현재는 단일 VM 구조이지만, 향후 서비스 확장 시 백엔드 서비스를 추가하는 것만으로 부하 분산이 가능해 마이그레이션 작업이 최소화됩니다.

### Cloud DNS 설정 세부 정보

가비아에서 구매한 'looper.my' 도메인을 GCP Cloud DNS로 관리하여 안정적인 DNS 서비스를 제공합니다:

- **도메인**: looper.my
- **네임서버**: GCP Cloud DNS 네임서버로 위임 (NS 레코드 설정)
  - ns-cloud-a1.googledomains.com
  - ns-cloud-b1.googledomains.com
  - ns-cloud-c1.googledomains.com
  - ns-cloud-d1.googledomains.com
- **A 레코드**: looper.my → 34.120.156.78 (Load Balancer IP)
- **CNAME 레코드**: www.looper.my → looper.my
- **MX 레코드**: Google Workspace 연동 (향후 이메일 서비스 활성화 예정)

### VPC 네트워크 구성

Looper-VPC는 GCP 네트워크의 핵심 구성 요소로, 서비스의 격리된 네트워크 환경을 제공합니다:

- **VPC 이름**: Looper-VPC
- **CIDR 블록**: 10.128.0.0/20 (최대 4,096개 IP 주소)
- **서브넷 구성**: 
  - 서울 리전 기본 서브넷 (10.128.0.0/24)
  - 모든 서비스가 단일 서브넷에 배치됨
- **방화벽 규칙**:
  - 인바운드: SSH(22), HTTP(80), HTTPS(443)만 허용
  - 아웃바운드: 모든 트래픽 허용
  - 내부 통신: 서브넷 내 모든 포트 개방 (10.128.0.0/24)

### Cloud NAT 구성

VM이 외부 IP 없이도 인터넷에 접근할 수 있도록 Cloud NAT을 설정했습니다:

- **NAT 게이트웨이**: looper-nat-gateway
- **할당 방식**: 자동 할당
- **최소 포트 수**: 64 (기본값)
- **타임아웃**: TCP 30분, UDP 5분 (기본값)
- **로깅**: 활성화 (NAT 트래픽 모니터링 용도)

### 내부 네트워크 구성

단일 VM 내에서 각 서비스는 다음과 같은 포트 및 설정으로 통신합니다:

| 서비스 | 내부 포트 | 내부 IP | 접근 경로 |
|--------|-----------|---------|-----------|
| Next.js | 3000 | 127.0.0.1 | Load Balancer → 3000 |
| Spring Boot | 8080 | 127.0.0.1 | 내부에서만 접근 가능 |
| FastAPI | 8000 | 127.0.0.1 | 내부에서만 접근 가능 |
| PostgreSQL | 5432 | 127.0.0.1 | 내부에서만 접근 가능 |

### 네트워크 보안 구성

MVP 단계에서도 기본적인 보안을 유지하기 위한 설정

- **IAP(Identity-Aware Proxy)**: SSH 접속 시 IAP 터널 사용으로 보안 강화
- **VPC 서비스 컨트롤**: 미적용 (MVP 단계에서는 우선순위 낮음)
- **Cloud Armor**: 미적용 (트래픽 규모가 작아 현재는 불필요)
- **Secret Manager**: API 키 및 인증 정보 관리용으로 사용 중

## 2-3. 서비스 구성 명세 상세

| 구성 요소 | 역할 | 배포 방식 | 사용 도구 및 명령 | 특이사항 |
| --- | --- | --- | --- | --- |
| 프론트엔드 (Next.js) | 사용자 UI | GitHub → pull 후 로컬 빌드 | `npm install`, `npm run build` | GCP Load Balancer 연동, 정적 SPA로 빌드됨 |
| 백엔드 (SpringBoot) | API 서버 (유저, 일정) | GitHub → pull 후 jar 재시작 | `./gradlew build`, `systemctl restart backend` | OAuth, JWT 포함, JPA로 PostgreSQL 연동 |
| AI 서버 (FastAPI + Ollama) | LLM 서빙, 일정 추론 | GitHub → pull 후 서비스 재시작 | `git pull origin develop`, `systemctl restart ai-server` | 내부에서 PostgreSQL + pgvector 직접 사용 |
| DB (PostgreSQL + pgvector) | 통합 데이터 저장소 | 시스템 부팅시 자동 실행 | `systemctl status postgresql` | 유저, 일정, 임베딩 벡터 모두 저장, 외부 접속 차단 |
| 소스 관리 | GitHub | Git CLI | `git pull origin develop` | 브랜치 전략 및 [PR 리뷰 기반 운영](https://github.com/100-hours-a-week/11-ellu-wiki/wiki/Convention) |
| 배포 채널 | SSH | GCP VM 접속 | `ssh dev@<ip>` | Cloud Console 또는 Terminal 이용 |

> 전체 구성은 단일 서버 안에서 운영되며, 별도 네트워크 경계 없이 모든 컴포넌트가 로컬 루프백(127.0.0.1)으로 통신함. <br> AI 추론 포함 모든 기능이 한 인스턴스에 집중되어 있음.

### 👀 AI 서버 배포 설계 근거

현재 AI 서버(FastAPI + Gemma)는 다음과 같은 방식으로 배포되고 있습니다:

1. **코드 배포 방식**: 
   - GitHub 레포지토리에서 코드만 Pull 하여 반영
   - `cd /home/looper/ai && git pull origin develop`

2. **모델 관리 방식**:
   - Gemma 모델 및 Ollama 실행환경은 VM 내부에 직접 설치된 상태
   - 모델은 `/root/.ollama/models/` 경로에 위치
   - 초기 설치 이후 모델은 외부 레포/스토리지에서 주기적으로 pull하지 않고 고정 사용
   - 모델 로딩 시간 단축을 위해 ollama 캐시가 유지되는 환경에서 지속 실행

3. **변경 관리 특성**:
   - 일반 배포 시에는 오직 FastAPI 코드만 갱신하고, 모델 자체는 변경하지 않음
   - 모델 버전 변경이나 Ollama 설정 변경이 필요한 경우, VM 내부에 직접 접속하여 수동으로 업데이트 진행
   - 이러한 방식은 MVP 단계에서 모델 안정성을 우선시하고 불필요한 재로딩을 방지하기 위한 선택

> 💡 **참고**: 모델 파일은 크기가 수 GB에 달하므로, 매 배포마다 다운로드하는 것은 비효율적입니다. 현 단계에서는 모델 안정성을 위해 코드와 모델을 분리하여 관리합니다.

### 👀 Database 선정 (PostgreSQL + pgvector) 근거

- 참고 사항: [현재 Vector DB Ranking](https://db-engines.com/en/ranking/vector+dbms)
    
- **검색 엔진 비교**:
  - **Elasticsearch**: "단어 중심 검색을 강화하는 검색 UX + 대시보드"
  - **VectorDB (pgvector 포함)**: "의미 기반으로 Top 3개 문서만 정확하게 뽑아야 하는 RAG에는 더 적합"

- **PostgreSQL 선택 이유**:
  - PostgreSQL은 기본적으로 RDBMS이지만, Secondary database models도 지원합니다. (Document, Key-Value, Graph, Geospatial, Vector 등)
  - `pgvector`, `JSONB`, `PostGIS` 등의 확장을 통해 **벡터 검색, 문서형 저장, 위치 정보 연산** 등 다양한 기능 제공할 수 있습니다.
  - 이러한 범용성은 AI 기반 검색(RAG) 구조에 적합한 인프라 유연성을 제공할 수 있습니다.
  - 단일 DB로 벡터 저장과 관계형 데이터를 함께 관리하여 운영 복잡도가 감소합니다.

### 👀 백엔드 DB, AI Vector DB 통합 근거

**통합 운영의 이점:**

- **개발/운영 복잡도 감소**: FastAPI에서 직접 벡터 임베딩을 저장 및 검색할 수 있으며, 기존 백엔드 시스템(SpringBoot)이 사용하는 DB 인스턴스를 공유함으로써 개발/운영 복잡도를 줄일 수 있습니다.
- **유연한 마이그레이션 경로**: 추후 데이터량 증가 또는 성능 이슈 발생 시, 외부 전용 VectorDB(ChromaDB, Faiss 등)로 분리 이전할 수 있도록 설계한 방식입니다.
- **리스크 감소**: MySQL과 PostgreSQL을 분리해 운영할 경우, 인증/네트워크/쿼리 관리가 이중으로 필요하여 MVP 단계에서는 오히려 데이터 동기화 등의 리스크가 증가할 것으로 예상됩니다.
- **기술 호환성**: PostgreSQL은 ORM(JPA) 연동, JSONB, 트랜잭션 등 백엔드 서비스에도 무리 없이 사용 가능하여 통합에 유리할 것으로 판단됩니다.

> 💡 **결론**: 초기부터 PostgreSQL로 통합하여 운영하며, AI 벡터 정보와 유저 일정 정보를 단일 DB에 저장함으로써 관리 효율성을 극대화합니다.

<br>

# **3. 배포 절차 설명서**

## 3-1. Git Branch 전략

### main (prod) / develop / feature 전략 사용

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

> 참고 : 추후 CI/CD 적용 시 Staging 브랜치 추가 예정

이러한 브랜치 전략은 현재의 Big Bang 방식 수작업 배포에서도 코드 품질 및 버전 관리를 용이하게 하며, 향후 자동화 배포 체계로 전환 시에도 최소한의 변경으로 적용 가능한 기반을 제공합니다.

## 3-2. 파트별 수동 배포 절차

### FrontEnd 수동 배포 절차

1. **개발 환경에서 확인**
   - 로컬에서 최종 변경사항 테스트 완료
   - PR 리뷰 및 승인 후 `develop` 브랜치에 머지

2. **배포 서버 접속**
   ```bash
   ssh dev@<instance-ip>
   ```

3. **소스코드 최신화**
   ```bash
   cd /home/looper/frontend
   git pull origin develop
   ```

4. **의존성 설치 및 빌드**
   ```bash
   npm install
   npm run build
   ```

5. **상태 확인**
   ```bash
   # 빌드 결과 확인
   ls -la .next/
   
   # 정적 파일 정상 생성 확인
   ls -la public/
   ```

6. **배포 완료 확인**
   - 브라우저에서 서비스 페이지 접속하여 동작 확인
   - 개발자 도구로 네트워크 요청 및 리소스 로딩 확인

> **소요 시간**: 약 3-5분 (npm install 및 빌드 시간 포함)  
> **다운타임**: 약 1-2분 (Next.js 서버 프로세스 재시작 필요)

### BackEnd 수동 배포 절차

1. **개발 환경에서 확인**
   - 로컬에서 통합 테스트 완료
   - PR 리뷰 및 승인 후 `develop` 브랜치에 머지

2. **배포 서버 접속**
   ```bash
   ssh dev@<instance-ip>
   ```

3. **소스코드 최신화**
   ```bash
   cd /home/looper/backend
   git pull origin develop
   ```

4. **서비스 중지 및 빌드**
   ```bash
   # 현재 실행 중인 서비스 중지
   sudo systemctl stop backend
   
   # Gradle 빌드 실행
   ./gradlew clean build -x test
   ```

5. **서비스 재시작**
   ```bash
   sudo systemctl start backend
   
   # 로그 확인
   sudo journalctl -u backend -f
   ```

6. **배포 완료 확인**
   ```bash
   # 상태 확인
   sudo systemctl status backend
   
   # API 엔드포인트 테스트
   curl -I http://localhost:8080/api/health
   ```

> **소요 시간**: 약 5-8분 (빌드 및 재시작 시간 포함)  
> **다운타임**: 약 2-3분 (서비스 중지부터 재시작까지)

### AI 서버 수동 배포 절차

1. **개발 환경에서 확인**
   - 로컬에서 추론 성능 및 정확도 테스트 완료
   - PR 리뷰 및 승인 후 `develop` 브랜치에 머지

2. **배포 서버 접속**
   ```bash
   ssh dev@<instance-ip>
   ```

3. **소스코드 최신화**
   ```bash
   cd /home/looper/ai
   git pull origin develop
   ```

4. **서비스 재시작**
   ```bash
   # 현재 실행 중인 FastAPI 서비스 중지
   sudo systemctl stop ai-server
   
   # 서비스 재시작
   sudo systemctl start ai-server
   
   # 로그 확인
   sudo journalctl -u ai-server -f
   ```

5. **모델 상태 확인**
   ```bash
   # Ollama 프로세스 확인
   ps aux | grep ollama
   
   # API 엔드포인트 동작 확인
   curl -I http://localhost:8000/health
   ```

6. **추론 기능 테스트**
   - 간단한 테스트 요청으로 추론 결과 확인
   - 로그에서 오류 메시지 없는지 확인

> **소요 시간**: 약 2-4분 (모델 리로딩이 필요 없는 경우)  
> **다운타임**: 약 1-2분 (FastAPI 서비스 재시작 시간)

> **주의사항**: 모델 자체를 변경하는 경우 약 5-10분의 추가 시간이 소요될 수 있음

## 3-3. 배포 전후 단계별 시스템 상태 및 사용 도구 명세

| 단계 | 시스템 상태 | 주요 작업 | 사용 도구 및 명령 |
| --- | --- | --- | --- |
| 배포 전 | 정상 운영 중 | 없음 | 모니터링: `htop`, `systemctl status`, `docker ps` |
| 배포 시작 | SSH 접속 → 작업 진입 | SSH 로그인 | `ssh dev@<instance-ip>` |
| 프론트 소스 업데이트 | 빌드 전 소스코드 상태 | Git Pull, npm 빌드 | `git pull`, `npm run build` |
| 백엔드 업데이트 | jar 재시작 전 상태 | Gradle 빌드 후 재시작 | `./gradlew build`, `systemctl restart backend` |
| AI 서버 재시작 | 기존 FastAPI 서버 실행 중 | Python 서버 재시작 | `sudo systemctl restart ai-server` |
| DB 상태 점검 | PostgreSQL 가동 중 | 상태 확인 | `systemctl status postgresql`, `psql` |
| 서비스 확인 | 모든 구성요소 새 버전 구동 중 | 기능 smoke test | Postman, 브라우저 직접 확인, `curl` |

## 3-4. 수작업 배포 절차 체크리스트

| 단계 | 작업 내용 | 담당자 | 예상 소요 시간 | 확인 여부 |
| --- | --- | --- | --- | --- |
| **사전 준비** |
| 1-1 | 작업 시간 공지 및 배포 계획 공유 | 각 파트 담당자 | 10분 | ☐ |
| 1-2 | 개발 환경에서 최종 테스트 진행 | 각 파트 담당자 | 15-30분 | ☐ |
| **배포 시작** |
| 2-1 | SSH 접속 확인 (`ssh dev@<instance-ip>`) | Cloud 파트 담당자 | 1분 | ☐ |
| 2-2 | 서버 리소스 상태 확인 (`htop`, `df -h`) | Cloud 파트 담당자 | 2분 | ☐ |
| **코드 업데이트** |
| 3-1 | 프론트엔드 코드 업데이트 (`cd /home/looper/frontend && git pull origin develop`) | Cloud 파트 담당자 | 1-2분 | ☐ |
| 3-2 | 백엔드 코드 업데이트 (`cd /home/looper/backend && git pull origin develop`) | Cloud 파트 담당자 | 1-2분 | ☐ |
| 3-3 | AI 서버 코드 업데이트 (`cd /home/looper/ai && git pull origin develop`) | Cloud 파트 담당자 | 1-2분 | ☐ |
| **서비스 재시작** |
| 4-1 | 백엔드 빌드 및 재시작 (`./gradlew build && systemctl restart backend`) | Cloud 파트 담당자 | 5-7분 | ☐ |
| 4-2 | 백엔드 로그 확인 (`journalctl -u backend -f`) | Cloud 파트 담당자 | 2분 | ☐ |
| 4-3 | 프론트엔드 빌드 (`npm install && npm run build`) | Cloud 파트 담당자 | 3-5분 | ☐ |
| 4-4 | AI 서버 재시작 (`systemctl restart ai-server`) | Cloud 파트 담당자 | 1-2분 | ☐ |
| 4-5 | AI 서버 로그 확인 (`journalctl -u ai-server -f`) | Cloud 파트 담당자 | 2분 | ☐ |
| **서비스 검증** |
| 5-1 | 백엔드 API 엔드포인트 테스트 (`curl http://localhost:8080/api/health`) | Cloud 파트 담당자 | 2분 | ☐ |
| 5-2 | 프론트엔드 페이지 접속 테스트 (브라우저로 직접 확인) | Cloud 파트 담당자 | 2분 | ☐ |
| 5-3 | AI 서버 응답 테스트 (`curl http://localhost:8000/health`) | Cloud 파트 담당자 | 2분 | ☐ |
| 5-4 | DB 연결 및 상태 확인 (`psql -c "SELECT 1"`) | Cloud 파트 담당자 | 1분 | ☐ |
| **주요 기능 QA** |
| 6-1 | 사용자 로그인/로그아웃 테스트 | QA 담당자 | 3분 | ☐ |
| 6-2 | 일정 생성 및 조회 기능 테스트 | QA 담당자 | 3분 | ☐ |
| 6-3 | 회의록 분석 및 AI 추출 기능 테스트 | QA 담당자 | 5분 | ☐ |
| **배포 완료** |
| 7-1 | 전체 시스템 상태 최종 점검 | Cloud 파트 담당자 | 3분 | ☐ |
| 7-2 | 배포 완료 보고 및 결과 공유 | Cloud 파트 담당자 | 5분 | ☐ |
| 7-3 | 이슈 발생 시 롤백 계획 확인 | Cloud 파트 담당자 | 2분 | ☐ |

> **배포 프로세스 전체 예상 소요 시간**: 약 60-90분 (동시 작업 시 30-40분)
> **서비스 다운타임**: 약 5-10분 (백엔드 재시작 시간 포함)

> 💡 **참고**: 기본적으로 Cloud 파트 담당자가 배포를 담당하지만, 만일을 대비하여 '파트별 수동 배포 절차' 문서를 보고 각 파트분들도 배포 숙지를 부탁드립니다.

<br>


# 4. 현 방식의 한계 및 향후 개선 방향

## 4-1. 현 방식의 한계 (정량적 분석)

| 항목 | 현재 상황 | 예상 임계점 | 예상 영향 |
| --- | --- | --- | --- |
| 동시 사용자 처리 | ~150명 동시 접속 가능 | 200명 초과 시 | 응답 시간 10초 이상으로 증가, CPU 사용률 90%+ |
| AI 모델 응답 시간 | 평균 5-10초 | 동시 요청 10건+ | 메모리 부족으로 OOM 발생 가능성, 응답 시간 20초+ |
| 배포 시간 | 파트별 약 15분 (다운타임 5-10분) | 주 3회 이상 배포 시 | 개발 생산성 저하, 사용자 경험 악화 |
| 데이터 백업 | 없음 | 서비스 데이터 1GB 초과 시 | 복구 불가능한 데이터 손실 위험 증가 |

## 4-2 주요 위험 요소 및 개선 방향

| 항목 | 위험 요소 | 향후 개선 방향 |
|------|------------|----------------|
| DB 단일 장애 | PostgreSQL 프로세스 중단 시 전체 서비스 마비 | CloudSQL 관리형 DB로 이전, 자동 백업, 장애 감지 구성 |
| VM 단일 실패 | 인스턴스 다운 시 전체 서비스 중단 | 최소 2노드 분산 구조, 부하 분산 및 자동 복구 체계 도입 |
| 배포 실수 (Human Error) | 직접 명령어 오타/누락 발생 가능 | CI/CD 자동화로 절차 일관성 확보, 자동 테스트 도입 |
| 모델 로딩 지연 | AI 서버 재시작 시 모델 로딩에 약 3~5분 소요 | 모델 서버 분리, GPU 가속, 캐싱 레이어 구성 |

현재 구조의 특성 및 영향:
- **단일 장애점(SPOF)**: 하나의 VM에 모든 컴포넌트가 집중되어 있어 99% 가용성 이상을 보장하기 어려움
- **제한된 확장성**: 최대 동시 사용자 처리 한계가 약 200명으로 추정됨
- **배포 리스크**: 수작업 배포로 인해 평균 5-10분의 다운타임 발생, 작업자 실수 시 복구에 30분+ 소요
- **데이터 유실 위험**: 현재 백업 정책 부재로 장애 시 데이터 영구 손실 가능성 존재


## [참고 사항]
~~~
현재 MVP는 하나의 인스턴스에 모든 요소를 수작업으로 일괄 배포하는 Big Bang 방식으로 구성되어 있습니다. 
이는 실험적 기능 테스트, 빠른 피드백 루프, 비용 최소화를 위한 의도적 설계입니다. 
다만 이 구조는 사용자 수가 증가하거나 기능이 분산될 경우, 장애 범위가 전체 서비스로 확산되는 단점을 내포합니다.

이를 체험하고, 이후 단계에서 개선 방향을 도출하기 위해 '불편을 감수하는 실험'의 의도적 선택이며,
각 배포 단계를 수작업으로 명시함으로써 자동화 도입 시 기준점을 확보하고자 합니다.
~~~