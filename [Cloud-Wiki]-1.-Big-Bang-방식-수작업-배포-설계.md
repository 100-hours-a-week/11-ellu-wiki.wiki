# 목차 (Table of Contents)

- [1. 도입 배경 및 필요성](#1-도입-배경-및-필요성)
- [2. 현재 아키텍처 구성도 및 기술 요소 명세](#2-현재-아키텍처-구성도-및-기술-요소-명세)
- [3. 배포 절차 설명서](#3-배포-절차-설명서)
- [4. 현 방식의 한계 및 향후 개선 방향](#4-현-방식의-한계-및-향후-개선-방향)

# **1. 도입 배경 및 필요성**

> MVP 단계에서의 빠른 개발-배포 사이클을 위한 **Big Bang 방식 수작업 배포 설계**

Looper 프로젝트는 <u>**회의록 기반 일정 생성이라는 목표를 가진 AI 캘린더 서비스**</u>로 현재 시점 MVP 초기 단계에 해당하기 때문에 서비스 사용자 수는 부트캠프 내부 소규모(예상 100~150명)로 예상되며 잦은 배포 보다는 <u>빠른 수정/실험이 가능한 환경과 비용 최적화</u>의 문제가 우선시 되어 다음과 같은 구조로 설계

초기 구조에서는 DevOps 리소스나 CI/CD 환경이 부재한 상황에서, 빠르게 프로덕션을 올리고 실사용 테스트를 시작해야 하기 때문에 <u>**Big Bang 방식의 수작업 배포**</u>를 선택

이 방식은 전체 서비스(프론트엔드, 백엔드, AI 서버, 데이터베이스)를 하나의 서버에 구성하고, SSH 및 Git pull, 수동 재시작을 통해 일괄 업데이트를 수행하는 구조

이는 <u>수작업으로 인한 인적 오류나 롤백 어려움, 전체 중단 가능성 등</u>의 단점이 있지만, 현재 서비스의 **사용량, 팀 규모, 요구 속도**에 비추어 봤을 때 MVP 개발 단계에서 가장 합리적인 선택이라고 판단되어 선정하게 됨

이 과정을 통해 추후 자동화 전환 시 문제 지점을 명확히 파악하고 개선 포인트를 구체화할 수 있을 것으로 예상

<br>

# **2. 현재 아키텍처 구성도 및 기술 요소 명세**

## 2-1. 서비스 아키텍쳐

![](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/architecture_diagram_mvp.png)

### 각 컴포넌트(프론트, 백, AI, DB) 배치와 통신 구조

모든 컴포넌트가 단일 VM(e2-highmem-4) 내에서 운영되므로 로컬 루프백(127.0.0.1) 인터페이스를 통해 지연 시간 없이 빠르게 통신하나, 단일 장애점(Single Point of Failure)이 존재함

또한 GCP Cloud DNS를 통해 도메인 관리 및 네트워크 주소 변환을 처리하고 있음

## 2-2. GCP 네트워크 인프라 구성 상세

### 인스턴스 사양, 포트, 네트워크 조건

| 항목 | 내용 | 이유 및 특이사항 |
| --- | --- | --- |
| 인스턴스 종류 | `n2-standard-8` (8 vCPU / 32 GB RAM)| 추론에 필요한 RAM 확보 (Gemma 4B 구동을 위한 여유), CPU 기반 배포로 비용 절감 |
| 위치 | 서울 리전 (asia-northeast3) | 사용자와 물리적 거리를 최소화하여 latency 감소 |
| OS | Ubuntu 22.04 LTS | 안정성과 패키지 최신화 유지 |
| 포트 설정 | 22, 80, 443, 내부 포트 등 오픈 | SSH, HTTP(S), FastAPI, DB 접근용 |
| 모델 저장 | `/root/.ollama/models` | ollama 캐시를 유지하여 재시작 시 로딩 시간 최소화 |
| 백업 방식 | 없음 (1단계 기준) | 단일 서버라 위험성 내포. 이후 CloudSQL 백업 또는 snapshot 적용 예정 |

> ❗️ 향후 AI 추론 부하 증가, 서비스 안정성 확보를 위해 VM을 "AI 전용 GPU VM"과 "웹 앱 전용 VM"으로 분리할 예정

### 👀 CPU 인스턴스 스펙 선정 기준

-  AI 모델 추론(FastAPI) 쪽이 가장 많은 성능을 차지함


처리 유형 | CPU (vCPU) | RAM | 응답 시간 | 비고
-- | -- | -- | -- | --
회의록 요약 + 태스크 추출 (Gemma 4B) | 2~3 vCPU | 6~8GB | 2.5~6초 | 가장 무거움
Wiki 요약 | 1~2 vCPU | 4GB | 1~3초 | 상대적으로 가벼움
Vector Embedding + DB insert | 0.5 vCPU | 1~2GB | < 1초 | 단건 처리
LangChain RAG | 1~2 vCPU | 3~4GB | 2~4초 | 외부 API 연동 (Tavily) 포함


항목 | 권장 값
-- | --
VM | ✅ n2-standard-8 (8vCPU / 32GB RAM)
FastAPI workers | ✅ --workers 4
추론 burst 처리 가능량 | 동시 추론 34건, 초당 요청 11.5 처리 가능
LangChain + Embedding 동시 처리 | 문제 없음 (비동기 처리 시 병렬성 높음)


요소 | 설명
-- | --
추론 속도 향상 | Gemma 4B CPU-only 환경에서 vCPU 8개는 추론 시간 감소 효과 있음 (실제 4vCPU 대비 1.4~1.6배 빠름)
메모리 여유 충분 | Java(Spring Boot) Heap + FastAPI 모델 In-Mem + Postgres 캐시까지 안정 운영
초기 실사용자 150명 커버 | 동시 burst 처리에도 안정적 (FastAPI + 모델 로딩 격리 가능)
향후 Docker/K8s 구성에도 유리 | RAM이 넉넉하므로 추후 멀티 컨테이너 구조로 분리하기 쉬움
T4 GPU 확장 준비 OK | GPU 필요 시 n2-standard-8 + T4로 무중단 이전 가능 (같은 N2 시리즈 존에 배치됨)

</div></div>

- ->  **현재 MVP 단계의 AI 서버는 "실시간 챗봇"이 아닌, "회의 종료 후 붙여넣는 burst성 요청"의 방식으로 설계**되었기 때문에 초기 사양에서 큰 무리가 없을 것으로 예상됩니다.

### [참고] 추후 마이그레이션 계획

- 성능 한계(응답시간 7초 초과, 동시 요청 병목 등)에 도달하면 `n1-standard-4 + T4 GPU` 구성으로 이전 예정
- 요구사항 변화로 더 큰 모델(Gemma 7B)이 필요할 경우 GPU 인스턴스로 마이그레이션
- 혹은 사용량이 적고 비용을 더 줄이고자 할 경우, `CloudRun (GPU)` 환경으로 이전하여 모델 추론 서비스는 서버리스 구조로 변경하는 방안도 고려중입니다.

### NGINX 웹 서버 구성

- 버전: NGINX 1.18.0 (Ubuntu)
- 배포 위치: VM 내부 `/etc/nginx/` 경로에 설정
- 포트: 80, 443 (HTTP, HTTPS)
- 프록시 설정: Next.js(3000), Spring Boot(8080), FastAPI(8000)으로 리버스 프록시
- SSL 설정: Let's Encrypt 인증서 수동 갱신 구성
- 설정 파일: `/etc/nginx/sites-available/looper.my`
- 접근 로그: `/var/log/nginx/access.log`
- 오류 로그: `/var/log/nginx/error.log`

#### NGINX 설정 파일 예시

```nginx
server {
    listen 80;
    server_name looper.my www.looper.my;
    
    # HTTP를 HTTPS로 리다이렉트
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name looper.my www.looper.my;

    # SSL 인증서 설정
    ssl_certificate /etc/letsencrypt/live/looper.my/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/looper.my/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    
    # 보안 헤더 설정
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Frame-Options SAMEORIGIN;
    
    # 정적 파일 캐싱 설정
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff|woff2|ttf|eot)$ {
        root /home/looper/frontend/.next;
        expires 7d;
        add_header Cache-Control "public, max-age=604800";
    }
    
    # Next.js 프론트엔드 프록시
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
    
    # Spring Boot 백엔드 API 프록시
    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # FastAPI AI 서비스 프록시
    location /ai/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 300s; # AI 처리 시간이 길어질 수 있으므로 타임아웃 연장
    }
    
    # 상태 확인 엔드포인트
    location /health {
        return 200 'OK';
        add_header Content-Type text/plain;
    }
}
```

### 👀 클라우드 서비스의 관리형 리소스가 아닌 NGINX 선정 이유

1. **비용 최적화**: 관리형 로드밸런서는 월 30-60달러의 기본 비용이 발생하지만, NGINX는 VM 내에서 추가 비용 없이 운영 가능합니다. MVP 단계에서는 이 비용 차이가 크게 작용합니다.

2. **세부 설정 제어**: NGINX는 상세한 설정 파일을 통해 라우팅, 캐싱, 요청 제한, 헤더 조작 등을 정밀하게 제어할 수 있습니다. 이는 실험적 단계에서 다양한 설정 변경을 빠르게 적용하는 데 유리합니다.

3. **학습 및 경험 축적**: 팀원들이 인프라 구성 요소를 직접 관리함으로써 로드밸런싱, SSL 설정, 프록시 개념에 대한 실무 지식을 축적할 수 있습니다.

4. **시스템 종속성 최소화**: 클라우드 제공업체의 관리형 서비스 대신 오픈소스 솔루션을 사용함으로써, 특정 클라우드 환경에 종속되는 것을 방지하고 향후 멀티 클라우드/하이브리드 전략으로의 확장성을 유지할 수 있습니다.

5. **디버깅 용이성**: 문제 발생 시 로그 및 설정 파일에 직접 접근하여 빠르게 원인을 파악하고 해결할 수 있습니다. 관리형 서비스는 내부 동작이 추상화되어 있어 문제 해결이 제한적일 수 있습니다.

6. **빅뱅 배포 철학 일관성**: 수작업 기반의 빅뱅 배포 방식에 맞춰, 인프라 구성 요소도 직접 관리하는 접근법을 일관되게 유지함으로써 단계적 개선 과정의 기준점을 명확히 설정할 수 있습니다.

### SSL 인증서 관리 절차

Let's Encrypt를 통한 SSL 인증서 발급 및 관리 프로세스:

1. **초기 인증서 발급**:
   ```bash
   sudo apt install certbot python3-certbot-nginx
   sudo certbot --nginx -d looper.my -d www.looper.my
   ```

2. **인증서 갱신 테스트**:
   ```bash
   sudo certbot renew --dry-run
   ```

3. **자동 갱신 설정** (실제 자동화 전까지 수동 관리):
   ```bash
   # crontab에 추가하여 월 2회 자동 갱신 시도
   echo "0 0 1,15 * * sudo certbot renew --quiet" | sudo tee -a /etc/crontab
   ```

4. **인증서 상태 확인**:
   ```bash
   sudo certbot certificates
   ```

5. **인증서 백업**:
   ```bash
   sudo cp -r /etc/letsencrypt /home/looper/backups/letsencrypt-$(date +%Y%m%d)
   ```

인증서는 90일 유효기간이며, 만료 30일 전부터 갱신이 가능합니다. MVP 단계에서는 수동으로 갱신을 관리하며, 이후 CI/CD 파이프라인에 통합할 예정입니다.

### NGINX 로그 모니터링 및 분석

현재 MVP 단계에서는 다음과 같은 기본적인 로그 모니터링 방식을 사용합니다:

1. **실시간 로그 모니터링**:
   ```bash
   sudo tail -f /var/log/nginx/access.log
   sudo tail -f /var/log/nginx/error.log
   ```

2. **간단한 로그 분석** (수작업):
   ```bash
   # 가장 많이 접근한 IP 확인
   cat /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -10
   
   # 404 오류 페이지 확인
   grep "HTTP/1.1\" 404" /var/log/nginx/access.log | awk '{print $7}' | sort | uniq -c | sort -nr
   
   # 응답 시간이 긴 요청 확인
   awk '$NF > 1 {print $7, $NF}' /var/log/nginx/access.log | sort -k2 -nr | head -10
   ```

3. **일일 요약 리포트** (수동 실행):
   ```bash
   # GoAccess 설치
   sudo apt install goaccess
   
   # 일일 보고서 생성
   sudo goaccess /var/log/nginx/access.log -o /home/looper/reports/report-$(date +%Y%m%d).html --log-format=COMBINED
   ```

향후 계획:
- CloudWatch 또는 Prometheus/Grafana 기반 로그 중앙화 및 대시보드 구성
- 로그 알림 자동화 (오류 발생, 트래픽 급증 시)
- 주기적 로그 로테이션 및 압축 아카이빙

### Cloud DNS 설정 세부 정보

가비아에서 구매한 'looper.my' 도메인을 GCP Cloud DNS로 관리하여 안정적인 DNS 서비스를 제공합니다:

- **도메인**: looper.my
- **네임서버**: GCP Cloud DNS 네임서버로 위임 (NS 레코드 설정)
  - ns-cloud-a1.googledomains.com
  - ns-cloud-b1.googledomains.com
  - ns-cloud-c1.googledomains.com
  - ns-cloud-d1.googledomains.com
- **A 레코드**: looper.my → VM 인스턴스 공인 IP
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
| Next.js | 3000 | 127.0.0.1 | NGINX → 3000 |
| Spring Boot | 8080 | 127.0.0.1 | NGINX → 8080 |
| FastAPI | 8000 | 127.0.0.1 | NGINX → 8000 |
| PostgreSQL | 5432 | 127.0.0.1 | 내부에서만 접근 가능 |

### 네트워크 보안 구성

MVP 단계에서도 기본적인 보안을 유지하기 위한 설정

- **IAP(Identity-Aware Proxy)**: SSH 접속 시 IAP 터널 사용으로 보안 강화
- **VPC 서비스 컨트롤**: 미적용 (MVP 단계에서는 우선순위 낮음)
- **Cloud Armor**: 미적용 (트래픽 규모가 작아 현재는 불필요)
- **Secret Manager**: API 키 및 인증 정보 관리용으로 사용 중

### NGINX 보안 강화 설정

NGINX 보안을 강화하기 위한 추가 설정:

1. **DDoS 방어 기본 설정**:
   ```nginx
   # 클라이언트 요청 제한
   limit_req_zone $binary_remote_addr zone=one:10m rate=1r/s;
   limit_conn_zone $binary_remote_addr zone=addr:10m;
   
   server {
       # 중요 엔드포인트에 비율 제한 적용
       location /api/auth/ {
           limit_req zone=one burst=5;
       }
       
       # 연결 수 제한
       limit_conn addr 10;
   }
   ```

2. **불필요한 HTTP 메소드 차단**:
   ```nginx
   # 필요한 HTTP 메소드만 허용
   if ($request_method !~ ^(GET|POST|PUT|DELETE)$) {
       return 444;
   }
   ```

3. **민감한 파일 접근 차단**:
   ```nginx
   # 숨겨진 파일 접근 방지
   location ~ /\. {
       deny all;
       access_log off;
       log_not_found off;
   }
   ```

4. **잘못된 User-Agent 차단**:
   ```nginx
   # 악성 봇 차단
   if ($http_user_agent ~* (msnbot|Scrapy|Wget|curl)) {
       return 403;
   }
   ```

5. **버전 정보 숨기기**:
   ```nginx
   # 서버 버전 정보 숨김
   server_tokens off;
   ```

이러한 설정은 기본적인 보안을 제공하며, 추후 트래픽이 증가하면 더 정교한 WAF(Web Application Firewall) 솔루션을 도입할 예정입니다.

## 2-3. 서비스 구성 명세 상세

| 구성 요소 | 역할 | 배포 방식 | 사용 도구 및 명령 | 특이사항 |
| --- | --- | --- | --- | --- |
| 프론트엔드 (Next.js) | 사용자 UI | GitHub → pull 후 로컬 빌드 | `npm install`, `npm run build` | NGINX 연동, 정적 SPA로 빌드됨 |
| 백엔드 (SpringBoot) | API 서버 (유저, 일정) | GitHub → pull 후 jar 재시작 | `./gradlew build`, `systemctl restart backend` | OAuth, JWT 포함, JPA로 PostgreSQL 연동 |
| AI 서버 (FastAPI + Ollama) | LLM 서빙, 일정 추론 | GitHub → pull 후 서비스 재시작 | `git pull origin develop`, `systemctl restart ai-server` | 내부에서 PostgreSQL + pgvector 직접 사용 |
| DB (PostgreSQL + pgvector) | 통합 데이터 저장소 | 시스템 부팅시 자동 실행 | `systemctl status postgresql` | 유저, 일정, 임베딩 벡터 모두 저장, 외부 접속 차단 |
| 소스 관리 | GitHub | Git CLI | `git pull origin develop` | 브랜치 전략 및 [PR 리뷰 기반 운영](https://github.com/100-hours-a-week/11-ellu-wiki/wiki/Convention) |
| 배포 채널 | SSH | GCP VM 접속 | `ssh dev@<ip>` | Cloud Console 또는 Terminal 이용 |
| 웹 서버 | NGINX | 설정 파일 수정 | `nginx -t`, `systemctl restart nginx` | HTTP/HTTPS 처리, 리버스 프록시, 정적 파일 서빙 |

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

### NGINX 설정 업데이트 절차

1. **설정 파일 백업**
   ```bash
   sudo cp /etc/nginx/sites-available/looper.my /etc/nginx/sites-available/looper.my.bak.$(date +%Y%m%d)
   ```

2. **설정 파일 수정**
   ```bash
   sudo nano /etc/nginx/sites-available/looper.my
   ```

3. **설정 문법 검사**
   ```bash
   sudo nginx -t
   ```

4. **NGINX 재시작**
   ```bash
   sudo systemctl reload nginx  # 설정만 변경할 경우 (무중단)
   # 또는
   sudo systemctl restart nginx  # 전체 재시작이 필요한 경우
   ```

5. **상태 확인**
   ```bash
   sudo systemctl status nginx
   ```

6. **로그 모니터링**
   ```bash
   sudo tail -f /var/log/nginx/error.log
   ```

> **소요 시간**: 약 3-5분 (설정 변경 복잡도에 따라 다름)  
> **다운타임**: reload 사용 시 0분, restart 사용 시 약 10-20초

## 3-3. 배포 전후 단계별 시스템 상태 및 사용 도구 명세

| 단계 | 시스템 상태 | 주요 작업 | 사용 도구 및 명령 |
| --- | --- | --- | --- |
| 배포 전 | 정상 운영 중 | 없음 | 모니터링: `htop`, `systemctl status`, `docker ps` |
| 배포 시작 | SSH 접속 → 작업 진입 | SSH 로그인 | `ssh dev@<instance-ip>` |
| NGINX 설정 업데이트 | 설정 변경 전 상태 | 설정 수정 및 검증 | `nano`, `nginx -t`, `systemctl reload nginx` |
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
| 3-4 | NGINX 설정 파일 업데이트 (`cd /etc/nginx/sites-available && sudo nano looper.my`) | Cloud 파트 담당자 | 3-5분 | ☐ |
| **서비스 재시작** |
| 4-1 | NGINX 설정 테스트 및 재시작 (`sudo nginx -t && sudo systemctl restart nginx`) | Cloud 파트 담당자 | 1-2분 | ☐ |
| 4-2 | 백엔드 빌드 및 재시작 (`./gradlew build && systemctl restart backend`) | Cloud 파트 담당자 | 5-7분 | ☐ |
| 4-3 | 백엔드 로그 확인 (`journalctl -u backend -f`) | Cloud 파트 담당자 | 2분 | ☐ |
| 4-4 | 프론트엔드 빌드 (`npm install && npm run build`) | Cloud 파트 담당자 | 3-5분 | ☐ |
| 4-5 | AI 서버 재시작 (`systemctl restart ai-server`) | Cloud 파트 담당자 | 1-2분 | ☐ |
| 4-6 | AI 서버 로그 확인 (`journalctl -u ai-server -f`) | Cloud 파트 담당자 | 2분 | ☐ |
| **서비스 검증** |
| 5-1 | NGINX 상태 확인 (`systemctl status nginx`) | Cloud 파트 담당자 | 1분 | ☐ |
| 5-2 | 백엔드 API 엔드포인트 테스트 (`curl http://localhost:8080/api/health`) | Cloud 파트 담당자 | 2분 | ☐ |
| 5-3 | 프론트엔드 페이지 접속 테스트 (브라우저로 직접 확인) | Cloud 파트 담당자 | 2분 | ☐ |
| 5-4 | AI 서버 응답 테스트 (`curl http://localhost:8000/health`) | Cloud 파트 담당자 | 2분 | ☐ |
| 5-5 | DB 연결 및 상태 확인 (`psql -c "SELECT 1"`) | Cloud 파트 담당자 | 1분 | ☐ |
| **주요 기능 QA** |
| 6-1 | 사용자 로그인/로그아웃 테스트 | QA 담당자 | 3분 | ☐ |
| 6-2 | 일정 생성 및 조회 기능 테스트 | QA 담당자 | 3분 | ☐ |
| 6-3 | 회의록 분석 및 AI 추출 기능 테스트 | QA 담당자 | 5분 | ☐ |
| **배포 완료** |
| 7-1 | 전체 시스템 상태 최종 점검 | Cloud 파트 담당자 | 3분 | ☐ |
| 7-2 | 배포 완료 보고 및 결과 공유 | Cloud 파트 담당자 | 5분 | ☐ |
| 7-3 | 이슈 발생 시 롤백 계획 확인 | Cloud 파트 담당자 | 2분 | ☐ |

> **배포 프로세스 전체 예상 소요 시간**: 약 65-95분 (동시 작업 시 35-45분)
> **서비스 다운타임**: 약 6-12분 (NGINX 및 백엔드 재시작 시간 포함)

> 💡 **참고**: 기본적으로 Cloud 파트 담당자가 배포를 담당하지만, 만일을 대비하여 '파트별 수동 배포 절차' 문서를 보고 각 파트분들도 배포 숙지를 부탁드립니다.

### 문제 해결 가이드

다음은 수작업 배포 중 발생할 수 있는 일반적인 문제와 해결 방법입니다:

1. **NGINX 설정 오류**
   - 증상: `nginx -t` 명령어에서 문법 오류 발생
   - 해결: 백업한 설정 파일로 복원 후 오류 수정
   ```bash
   sudo cp /etc/nginx/sites-available/looper.my.bak.* /etc/nginx/sites-available/looper.my
   sudo nginx -t && sudo systemctl restart nginx
   ```

2. **프론트엔드 빌드 실패**
   - 증상: npm 빌드 오류 또는 백지 화면
   - 해결: node_modules 삭제 후 재설치, 캐시 클리어
   ```bash
   rm -rf node_modules
   npm cache clean --force
   npm install
   npm run build
   ```

3. **백엔드 서비스 시작 실패**
   - 증상: systemctl로 서비스 시작 후 즉시 종료
   - 해결: 로그 확인 및 이전 버전 JAR 파일로 롤백
   ```bash
   journalctl -u backend -n 100
   # 문제 식별 후
   cd /home/looper/backend
   git reset --hard HEAD~1
   ./gradlew build -x test
   sudo systemctl restart backend
   ```

4. **AI 서버 메모리 부족**
   - 증상: 서비스 시작 후 OOM (Out of Memory) 종료
   - 해결: 일시적으로 모델 크기 조정 또는 스왑 메모리 확장
   ```bash
   # 스왑 확장 (긴급 조치)
   sudo fallocate -l 8G /swapfile
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile
   ```

5. **데이터베이스 연결 오류**
   - 증상: 애플리케이션 로그에 DB 연결 실패 메시지
   - 해결: PostgreSQL 서비스 상태 확인 및 재시작
   ```bash
   sudo systemctl status postgresql
   sudo systemctl restart postgresql
   ```

6. **롤백 절차**
   - 심각한 문제 발생 시 전체 롤백 절차
   ```bash
   # 1. 이전 코드 복원
   cd /home/looper/{frontend,backend,ai}
   git reset --hard {이전_커밋_해시}
   
   # 2. 서비스 재시작
   sudo systemctl restart nginx backend ai-server
   
   # 3. 상태 확인
   curl -I http://localhost:8080/api/health
   curl -I http://localhost:8000/health
   ```

<br>

# 4. 현 방식의 한계 및 향후 개선 방향

## 4-1. 현 방식의 한계 (정량적 분석)

| 항목 | 현재 상황 | 예상 임계점 | 예상 영향 |
| --- | --- | --- | --- |
| 동시 사용자 처리 | ~150명 동시 접속 가능 | 200명 초과 시 | 응답 시간 10초 이상으로 증가, CPU 사용률 90%+ |
| AI 모델 응답 시간 | 평균 3-7초 (Gemma 4B) | 동시 요청 15건+ | 메모리 부족으로 OOM 발생 가능성, 응답 시간 15초+ |
| 배포 시간 | 파트별 약 15분 (다운타임 6-12분) | 주 3회 이상 배포 시 | 개발 생산성 저하, 사용자 경험 악화 |
| 데이터 백업 | 없음 | 서비스 데이터 1GB 초과 시 | 복구 불가능한 데이터 손실 위험 증가 |
| NGINX 성능 | 초당 ~100 요청 처리 가능 | 초당 200 요청 초과 시 | 응답 지연, 연결 타임아웃, 502 오류 발생 가능성 |

## 4-2 주요 위험 요소 및 개선 방향

| 항목 | 위험 요소 | 향후 개선 방향 |
|------|------------|----------------|
| DB 단일 장애 | PostgreSQL 프로세스 중단 시 전체 서비스 마비 | CloudSQL 관리형 DB로 이전, 자동 백업, 장애 감지 구성 |
| VM 단일 실패 | 인스턴스 다운 시 전체 서비스 중단 | 최소 2노드 분산 구조, 부하 분산 및 자동 복구 체계 도입 |
| 배포 실수 (Human Error) | 직접 명령어 오타/누락 발생 가능 | CI/CD 자동화로 절차 일관성 확보, 자동 테스트 도입 |
| 모델 로딩 지연 | AI 서버 재시작 시 모델 로딩에 약 3~5분 소요 | 모델 서버 분리, GPU 가속, 캐싱 레이어 구성 |
| NGINX 구성 관리 | 설정 변경 시 수동 관리로 일관성 유지 어려움 | 설정 파일 버전 관리, 템플릿화, IaC 도입 |

## 4-3. NGINX 기반 확장 시나리오

현재의 NGINX를 유지하면서 확장하는 방안:

1. **DNS 라운드 로빈 방식**
   - 여러 VM에 동일한 서비스 구성 (각각 NGINX 포함)
   - DNS에 여러 IP를 등록하여 기본적인 부하 분산
   - 장점: 구현 간단, 추가 비용 없음
   - 단점: 세션 공유 어려움, 장애 감지/제거 기능 없음

2. **NGINX Plus 업그레이드**
   - 상용 NGINX Plus로 업그레이드하여 고급 로드밸런싱 기능 활용
   - 장점: 세션 지속성, 고급 헬스 체크, API 기반 동적 업스트림 관리
   - 단점: 라이센스 비용 발생, 구성 복잡도 증가

3. **두 단계 NGINX 구조**
   - 프론트 NGINX는 로드밸런서 역할만 수행
   - 백엔드 VM에는 애플리케이션과 함께 두 번째 NGINX 배치
   - 장점: 역할 분리로 확장성 개선, 애플리케이션별 캐싱/설정 최적화
   - 단점: 관리 포인트 증가, 추가 VM 비용 발생

4. **NGINX + Keepalived 고가용성 구성**
   - 두 개의 NGINX 서버를 Active-Standby로 구성
   - Keepalived로 상태 모니터링 및 가상 IP 관리
   - 장점: 로드밸런서 단일 장애점 제거, 무중단 유지보수 가능
   - 단점: 리소스 효율성 저하 (대기 서버 유휴), 설정 복잡도 증가

현 단계에서는 복잡한 확장 구조보다 기존 NGINX의 설정 최적화(캐싱, 버퍼 조정, 연결 제한 등)에 집중하고, 트래픽이 실제로 증가하는 시점에 위 옵션들을 단계적으로 도입하는 것이 바람직합니다.

현재 구조의 특성 및 영향:
- **단일 장애점(SPOF)**: 하나의 VM에 모든 컴포넌트가 집중되어 있어 99% 가용성 이상을 보장하기 어려움
- **제한된 확장성**: 최대 동시 사용자 처리 한계가 약 200명으로 추정됨
- **배포 리스크**: 수작업 배포로 인해 평균 6-12분의 다운타임 발생, 작업자 실수 시 복구에 30분+ 소요
- **데이터 유실 위험**: 현재 백업 정책 부재로 장애 시 데이터 영구 손실 가능성 존재
- **설정 관리 어려움**: NGINX, 애플리케이션 설정을 수동으로 관리하여 일관성 유지와 변경 이력 추적이 어려움

## [참고 사항]
~~~
현재 MVP는 하나의 인스턴스에 모든 요소를 수작업으로 일괄 배포하는 Big Bang 방식으로 구성되어 있습니다. 
이는 실험적 기능 테스트, 빠른 피드백 루프, 비용 최소화를 위한 의도적 설계입니다. 
다만 이 구조는 사용자 수가 증가하거나 기능이 분산될 경우, 장애 범위가 전체 서비스로 확산되는 단점을 내포합니다.

이를 체험하고, 이후 단계에서 개선 방향을 도출하기 위해 '불편을 감수하는 실험'의 의도적 선택이며,
각 배포 단계를 수작업으로 명시함으로써 자동화 도입 시 기준점을 확보하고자 합니다.
~~~