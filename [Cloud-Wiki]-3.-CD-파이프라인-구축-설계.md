# CD 파이프라인 구축 설계

> CD(Continuous Deployment) 파이프라인은 코드 변경사항이 자동화된 테스트를 통과한 후 운영 환경까지 자동으로 배포되는 프로세스를 통해 개발팀은 수동 작업 없이 빠르고 안정적으로 새로운 기능을 출시할 수 있다. CI(Continuous Integration)의 연장선으로, 테스트를 통과한 코드를 자동으로 스테이징 및 프로덕션 환경에 배포하며 Blue-Green 배포와 같은 전략을 활용해 무중단 배포가 가능하다. 문제 발생 시 신속한 롤백 메커니즘을 통해 서비스 안정성을 보장하며 환경별 자동화된 배포 과정은 인적 오류를 줄이고 개발 생산성을 향상시킬수 있다. 지속적인 모니터링을 통해 배포 후 서비스 품질 또한 관리가 가능하다.

## 1. CD 적용 범위 및 브랜치별 전략

### 적용 범위

| 서비스 | 기술 스택 | 배포 환경 |
|-------|---------|---------|
| 프론트엔드 | Next.js | GCP Compute Engine |
| 백엔드 API | Spring Boot | GCP Compute Engine |
| AI 추론 서비스 | FastAPI | GCP Compute Engine |

### 브랜치별 배포 전략

| 브랜치 | 환경 | 배포 방식 | 자동화 수준 | 검증 절차 |
|-------|-----|---------|-----------|----------|
| `feature/*` | 개발자 로컬 | 수동 | - | 로컬 테스트 |
| `develop` | 개발 환경 | 자동 | PR 승인 후 자동 배포 | 단위 테스트, 통합 테스트 |
| `staging` | 스테이징 환경 | 자동 | PR 승인 후 자동 배포 | E2E 테스트, QA 검증 |
| `main` | 운영 환경 | 반자동 | 승인 후 자동 배포 | 스모크 테스트 |
| `hotfix/*` | 운영 환경 | 반자동 | 긴급 승인 후 자동 배포 | 핵심 기능 테스트 |

### 환경별 배포 관리

#### 개발 환경
- **목적**: 개발자들의 코드 통합 및 기능 검증
- **트리거**: `develop` 브랜치에 PR 병합 시 자동 배포
- **승인 프로세스**: 코드 리뷰 승인 (최소 1인)
- **설정 요소**: 디버그 모드 활성화, 테스트 데이터 사용

#### 스테이징 환경
- **목적**: 운영 환경과 동일한 조건에서 최종 검증
- **트리거**: `staging` 브랜치에 PR 병합 시 자동 배포
- **승인 프로세스**: 배포 관리자 승인, QA 승인 필요
- **설정 요소**: 운영 환경과 동일 설정, 실제 데이터와 최대한 유사하게 데이터 사용

#### 운영 환경
- **목적**: 실제 사용자에게 서비스 제공
- **트리거**: `main` 브랜치에 PR 병합 + 수동 승인 시 배포
- **승인 프로세스**: 팀 리더 & 배포 관리자 승인 필요
- **설정 요소**: 프로덕션 설정, 실제 데이터 사용, 모니터링 강화


## 2. 배포 전략: Blue-Green 배포

### Blue-Green 배포 선택 이유

Blue-Green 배포 전략은 새 버전(Green)과 현재 운영 버전(Blue)을 동시에 구성하고, 트래픽을 전환하는 방식입니다.

**장점**

1. **무중단 배포**: 트래픽을 즉시 전환하여 다운타임 없이 배포 가능
2. **빠른 롤백**: 문제 발생 시 기존 환경으로 즉시 전환 가능
3. **검증 용이성**: 실제 환경과 동일한 새 환경에서 사전 검증 가능
4. **단순한 구조**: Canary 배포에 비해 구현 복잡도가 낮음
5. **환경 분리**: 운영/신규 환경이 완전히 분리되어 안전성 확보

특히 Next.js, Spring Boot, FastAPI 기반의 세 서비스가 하나의 GCP 인스턴스에서 운영되는 환경에서는 다음과 같은 이유로 Blue-Green 배포가 적합합니다:

- **단일 인스턴스 활용**: 제한된 리소스에서도 효율적으로 배포 가능
- **빠른 전환**: 모놀리식 구조에서는 신속한 전체 서비스 전환이 가능
- **일관성 유지**: 세 서비스 간의 버전 일관성 보장
- **운영 복잡도 최소화**: Canary에 비해 트래픽 분배 및 모니터링 부담 감소

### Blue-Green 배포 구현 방식

NGINX를 활용한 Blue-Green 배포 구현

### 두 개의 서비스 디렉토리 구성

- **Blue 서비스 세트**: 현재 운영 환경 (`/app/blue/`)  
- **Green 서비스 세트**: 신규 배포 환경 (`/app/green/`)

---

### NGINX 설정 구성

- **단일 NGINX 인스턴스**를 통해 트래픽 라우팅 관리
- **심볼릭 링크 전환**을 통한 무중단 배포 구현
- **업스트림 설정**을 통해 서비스 포트 관리

### Blue-Green 전환 방식

1. Blue 환경이 현재 운영 중일 때, Green 환경에 새 버전 배포  
2. Green 환경에서 테스트 완료 후, NGINX 설정 업데이트 및 리로드를 통해 트래픽 전환  
3. 문제 발생 시 원래 NGINX 설정으로 복원하여 즉시 롤백  

### 배포 인프라 구성

```mermaid
graph LR
  User[사용자]
  NGINX[NGINX 웹 서버]
  Blue[Blue 서비스 그룹]
  Green[Green 서비스 그룹]

  User --> NGINX
  NGINX --> Blue
  NGINX --> Green

  Blue --> BlueFE[Next.js 서비스]
  Blue --> BlueBE[Spring Boot 서비스]
  Blue --> BlueAI[FastAPI 서비스]

  Green --> GreenFE[Next.js 서비스]
  Green --> GreenBE[Spring Boot 서비스]
  Green --> GreenAI[FastAPI 서비스]
```

### NGINX 블루-그린 설정 예시

```nginx
# upstream 정의 - Blue 환경
upstream frontend_blue {
    server 127.0.0.1:3001;
}

upstream backend_blue {
    server 127.0.0.1:8081;
}

upstream inference_blue {
    server 127.0.0.1:8001;
}

# upstream 정의 - Green 환경
upstream frontend_green {
    server 127.0.0.1:3002;
}

upstream backend_green {
    server 127.0.0.1:8082;
}

upstream inference_green {
    server 127.0.0.1:8002;
}

# 현재 활성 환경 설정 (심볼릭 링크로 관리)
upstream frontend_active {
    server 127.0.0.1:3001;  # 초기값은 Blue
}

upstream backend_active {
    server 127.0.0.1:8081;  # 초기값은 Blue
}

upstream inference_active {
    server 127.0.0.1:8001;  # 초기값은 Blue
}

server {
    listen 80;
    server_name looper.my;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name looper.my;

    ssl_certificate /etc/letsencrypt/live/looper.my/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/looper.my/privkey.pem;
    
    # 프론트엔드 서비스 라우팅
    location / {
        proxy_pass http://frontend_active;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # 백엔드 API 라우팅
    location /api/ {
        proxy_pass http://backend_active;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # AI 서비스 라우팅
    location /ai/ {
        proxy_pass http://inference_active;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 300s;  # AI 요청은 타임아웃 연장
    }
}
```

### Blue-Green 디렉토리 구조 

```mermaid
graph TD
  A[/app/] --> B[current/]
  A --> C[blue/]
  A --> D[green/]
  A --> E[scripts/]

  C --> C1[frontend/]
  C --> C2[backend/]
  C --> C3[inference/]

  D --> D1[frontend/]
  D --> D2[backend/]
  D --> D3[inference/]

  E --> E1[deploy.sh]
  E --> E2[switch.sh]
  E --> E3[rollback.sh]
```

### Canary 배포와의 비교

| 고려 요소 | Blue-Green 배포 | Canary 배포 |
|----------|----------------|------------|
| 다운타임 | 없음 | 없음 |
| 리소스 사용량 | 높음 (2개 환경 필요) | 보통 (부분 확장) |
| 구현 복잡도 | 낮음 | 높음 (트래픽 분배 로직) |
| 위험 관리 | 전체 전환 (All or Nothing) | 점진적 전환 |
| 롤백 속도 | 빠름 (즉시 전환) | 빠름 (점진적 롤백) |
| 적합한 상황 | 단일 인스턴스, 모놀리식 구조 | 대규모 분산 시스템, MSA |

현재 프로젝트 상황(단일 인스턴스, 세 개의 서비스)에서는 구현 복잡도가 낮고 롤백이 빠른 Blue-Green 배포가 더 적합합니다.

## 3. CD 파이프라인 설계

### 전체 CD 파이프라인 흐름도

```mermaid
graph TD
    A[코드 병합] --> B{CI 파이프라인}
    B -->|실패| C[알림 및 중단]
    B -->|성공| D[아티팩트 생성]
    D --> E{환경 분기}
    
    E -->|develop| F[개발 환경 자동 배포]
    F --> G[자동 테스트]
    
    E -->|staging| H[스테이징 환경 자동 배포]
    H --> I[자동 테스트]
    I --> J[QA 검증]
    
    E -->|main| K[배포 승인 요청]
    K --> L{승인 여부}
    L -->|승인| M[Green 환경 구성]
    M --> N[Green 환경 배포]
    N --> O[스모크 테스트]
    O -->|성공| P[NGINX 트래픽 전환]
    P --> Q[안정성 모니터링]
    Q -->|이상 감지| R[롤백]
    Q -->|정상| S[배포 완료]
    
    L -->|거부| T[배포 중단]
    O -->|실패| R
```

### 배포 단계별 상세 프로세스

1. **아티팩트 준비 단계**
  * 소스코드 빌드 및 패키징 (frontend, backend, inference)
  * 정적 코드 분석 및 취약점 스캔
  * 빌드 결과물 아카이브 생성 (.zip)

2. **환경 준비 단계**
  * 비활성 환경(Blue/Green) 확인 및 선택
  * 신규 배포를 위한 디렉토리 구조 준비
  * 환경별 설정 파일 적용

3. **배포 실행 단계**
  * 서비스별 소스코드 업로드
  * 필요한 의존성 설치 (npm, pip 등)
  * PM2/Systemd를 통한 서비스 시작

4. **검증 단계**
  * 각 서비스 헬스체크 엔드포인트 확인
  * 스모크 테스트 실행 (주요 API/기능 검증)
  * 통합 기능 동작 확인

5. **전환 단계**
  * NGINX 설정 업데이트 (업스트림 전환)
  * NGINX 리로드를 통한 무중단 전환
  * 전환 후 에러율 및 응답시간 모니터링

6. **사후 관리 단계**
  * 이전 환경(Blue/Green) 대기 상태 유지 (빠른 롤백 대비)
  * 배포 이력 로깅 및 문서화
  * 모니터링 알림 설정 및 확인

## 4. 워크플로우 구성 명세

### 개발 환경 배포 워크플로우 (develop.yml)

```yaml
name: Deploy to Development Environment

on:
  push:
    branches: [ develop ]

jobs:
  deploy-dev:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        
      - name: Set up GCP Auth
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}
          
      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2
        
      - name: Deploy to development environment
        run: |
          # 개발 환경 배포 스크립트
          gcloud compute ssh ${{ secrets.DEV_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="cd /app && ./deploy_dev.sh"
            
      - name: Run smoke tests
        run: |
          # 개발 환경 테스트 실행
          curl -f http://${{ secrets.DEV_INSTANCE_IP }}/health
          
      - name: Notify Slack on Success
        if: success()
        uses: rtCamp/action-slack-notify@v2
        env:
          SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_TITLE: 'Dev Deploy Successful'
          SLACK_COLOR: 'good'
```

### 스테이징 환경 배포 워크플로우 (staging.yml)

```yaml
name: Deploy to Staging Environment

on:
  push:
    branches: [ staging ]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        
      - name: Set up GCP Auth
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}
          
      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2
        
      - name: Deploy to staging environment
        run: |
          # 스테이징 환경 배포 스크립트
          gcloud compute ssh ${{ secrets.STAGING_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="cd /app && ./deploy_staging.sh"
            
      - name: Run integration tests
        run: |
          # 스테이징 환경 통합 테스트
          ./run_e2e_tests.sh ${{ secrets.STAGING_INSTANCE_IP }}
          
      - name: Update QA status
        run: |
          curl -X POST https://api.github.com/repos/${{ github.repository }}/issues/create \
            -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \
            -H "Accept: application/vnd.github.v3+json" \
            -d '{"title":"Ready for QA - Staging Deployed","body":"Staging deployment complete. Ready for QA testing."}'
```

### 운영 환경 배포 워크플로우 (production.yml)
```yaml
name: Deploy to Production Environment

on:
  push:
    branches: [ main ]
    
jobs:
  prepare-production-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        
      - name: Request approval
        uses: trstringer/manual-approval@v1
        with:
          secret: ${{ secrets.GITHUB_TOKEN }}
          approvers: tech-lead,deployment-manager
          minimum-approvals: 1
          issue-title: "Deploy to Production Approval"
          issue-body: "Please approve or deny the deployment to production"
          
  deploy-production:
    needs: prepare-production-deploy
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        
      - name: Set up GCP Auth
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}
          
      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2
        
      - name: Build frontend
        run: |
          cd frontend
          npm install
          npm run build
          zip -r frontend-build.zip .next public package.json next.config.js
          
      - name: Build backend
        run: |
          cd backend
          ./gradlew build
          zip -r backend-build.zip build/libs/*.jar src/main/resources
          
      - name: Build inference service
        run: |
          cd inference
          pip install -r requirements.txt
          zip -r inference-build.zip app models requirements.txt
        
      - name: Determine inactive environment
        id: check-env
        run: |
          # SSH 접속하여 현재 활성 환경 확인
          ACTIVE_ENV=$(gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="readlink /app/current | xargs basename")
          
          if [ "$ACTIVE_ENV" == "blue" ]; then
            echo "INACTIVE_ENV=green" >> $GITHUB_ENV
          else
            echo "INACTIVE_ENV=blue" >> $GITHUB_ENV
          fi
          
      - name: Upload to production instance
        run: |
          gcloud compute scp frontend/frontend-build.zip backend/backend-build.zip inference/inference-build.zip \
            ${{ secrets.PROD_INSTANCE_NAME }}:/tmp/ \
            --zone=${{ secrets.GCP_ZONE }}
            
      - name: Deploy to inactive environment
        run: |
          gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="mkdir -p /app/${{ env.INACTIVE_ENV }}/{frontend,backend,inference} && \
                      unzip -o /tmp/frontend-build.zip -d /app/${{ env.INACTIVE_ENV }}/frontend && \
                      unzip -o /tmp/backend-build.zip -d /app/${{ env.INACTIVE_ENV }}/backend && \
                      unzip -o /tmp/inference-build.zip -d /app/${{ env.INACTIVE_ENV }}/inference && \
                      cd /app && ./scripts/deploy.sh ${{ env.INACTIVE_ENV }}"
                      
      - name: Verify deployment
        id: verify
        run: |
          # 배포된 환경 확인
          VERIFY_RESULT=$(gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="cd /app && ./scripts/verify.sh ${{ env.INACTIVE_ENV }}")
          
          if [ "$VERIFY_RESULT" == "success" ]; then
            echo "VERIFY_STATUS=success" >> $GITHUB_ENV
          else
            echo "VERIFY_STATUS=failed" >> $GITHUB_ENV
            exit 1
          fi
          
      - name: Switch traffic to new environment
        if: env.VERIFY_STATUS == 'success'
        run: |
          # NGINX 설정 업데이트 및 리로드
          gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="cd /app && ./scripts/switch.sh ${{ env.INACTIVE_ENV }}"
            
      - name: Monitor after deployment
        run: |
          # 배포 후 5분간 모니터링
          sleep 300
          
          # 에러율 확인
          ERROR_RATE=$(gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="cd /app && ./scripts/check_error_rate.sh")
          
          if (( $(echo "$ERROR_RATE > 1.0" | bc -l) )); then
            echo "Error rate too high: $ERROR_RATE%. Rolling back."
            exit 1
          fi
          
      - name: Rollback if needed
        if: failure()
        run: |
          # 이전 환경으로 롤백
          ACTIVE_ENV=$(gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="readlink /app/current | xargs basename")
          
          if [ "$ACTIVE_ENV" == "blue" ]; then
            OLD_ENV="green"
          else
            OLD_ENV="blue"
          fi
          
          # NGINX 롤백
          gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="cd /app && ./scripts/rollback.sh"
            
      - name: Notify on completion
        if: always()
        run: |
          if [ "${{ job.status }}" == "success" ]; then
            MESSAGE="Production deployment successful! Environment switched to ${{ env.INACTIVE_ENV }}"
            COLOR="good"
          else
            MESSAGE="Production deployment failed. Rolled back to previous environment."
            COLOR="danger"
          fi
          
          curl -X POST -H 'Content-type: application/json' \
            --data "{\"text\":\"$MESSAGE\", \"color\":\"$COLOR\"}" \
            ${{ secrets.SLACK_WEBHOOK_URL }}
```

### 확인 스크립트 (verify.sh)
```bash
#!/bin/bash
set -e

# 매개변수로 받은 환경(blue 또는 green) 확인
ENV=$1

if [ "$ENV" != "blue" ] && [ "$ENV" != "green" ]; then
  echo "Usage: $0 [blue|green]"
  exit 1
fi

# 포트 설정
if [ "$ENV" == "blue" ]; then
  FRONTEND_PORT=3001
  BACKEND_PORT=8081
  INFERENCE_PORT=8001
else  # green
  FRONTEND_PORT=3002
  BACKEND_PORT=8082
  INFERENCE_PORT=8002
fi

# 각 서비스 확인
echo "Verifying frontend..."
if curl -s http://localhost:$FRONTEND_PORT/api/health | grep -q "ok"; then
  echo "Frontend is healthy"
else
  echo "Frontend verification failed"
  exit 1
fi

echo "Verifying backend..."
if curl -s http://localhost:$BACKEND_PORT/actuator/health | grep -q "UP"; then
  echo "Backend is healthy"
else
  echo "Backend verification failed"
  exit 1
fi

echo "Verifying inference service..."
if curl -s http://localhost:$INFERENCE_PORT/health | grep -q "ok"; then
  echo "Inference service is healthy"
else
  echo "Inference service verification failed"
  exit 1
fi

echo "success"
```

## 5. 보안 및 시크릿 관리

### 시크릿 관리 전략

#### GitHub Secrets

CI/CD 파이프라인에서 사용하는 민감한 정보는 GitHub Secrets에 저장하여 관리합니다:

| 시크릿 이름 | 설명 | 사용 범위 |
|------------|------|----------|
| `GCP_SA_KEY` | GCP 서비스 계정 키 (JSON) | 모든 파이프라인 |
| `GCP_PROJECT_ID` | GCP 프로젝트 ID | 모든 파이프라인 |
| `GCP_ZONE` | GCP 영역 | 모든 파이프라인 |
| `DEV_INSTANCE_NAME` | 개발 환경 인스턴스 이름 | 개발 파이프라인 |
| `STAGING_INSTANCE_NAME` | 스테이징 환경 인스턴스 이름 | 스테이징 파이프라인 |
| `PROD_INSTANCE_NAME` | 운영 환경 인스턴스 이름 | 운영 파이프라인 |
| `PROD_DOMAIN` | 운영 도메인 | 운영 파이프라인 |
| `DB_USER` | 데이터베이스 사용자 | 운영 파이프라인 |
| `DB_PASSWORD` | 데이터베이스 비밀번호 | 운영 파이프라인 |
| `SLACK_WEBHOOK_URL` | Slack 알림 웹훅 | 모든 파이프라인 |

#### 환경별 설정 관리 (.env 파일)

각 환경별 설정은 암호화된 .env 파일로 관리하고, 파이프라인 실행 중에 복호화하여 사용합니다:

```bash
# 환경 변수 파일 암호화 (개발 시)
gpg --symmetric --cipher-algo AES256 production.env

# 파이프라인에서 복호화
gpg --quiet --batch --yes --decrypt --passphrase="$ENV_PASSPHRASE" \
    --output .env production.env.gpg
```

### 보안 강화 조치

#### 최소 권한 원칙

- GCP 서비스 계정에는 필요한 최소한의 권한만 부여
- 개발/스테이징/운영 환경별로 별도의 서비스 계정 사용
- GitHub Actions 워크플로우에도 필요한 권한만 부여

```yaml
# GitHub Actions 최소 권한 설정 예시
permissions:
  contents: read
  id-token: write  # Workload Identity Federation 용
  issues: write    # 이슈 생성용
```

#### 인프라 보안

- SSH 접속은 서비스 계정 키 기반 인증만 허용
- 방화벽 규칙으로 필요한 포트만 개방
- VPC를 활용한 네트워크 격리

```yaml
# GCP 방화벽 규칙 예시 (Terraform)
resource "google_compute_firewall" "allow_http" {
  name    = "allow-http"
  network = google_compute_network.vpc_network.name
  
  allow {
    protocol = "tcp"
    ports    = ["80", "443"]
  }
  
  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["web"]
}
```

### 모니터링 및 알림

- 배포 성공/실패 시 Slack 알림 전송
- 주요 보안 이벤트 알림 설정
- Error Budget 기반 배포 중단 기준 설정

```yaml
# Slack 알림 예시
- name: Notify Slack on Deployment
  if: always()
  uses: rtCamp/action-slack-notify@v2
  with:
    webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
    title: "Deployment ${{ job.status }}"
    description: "Version ${{ env.VERSION }} deployment ${{ job.status }}"
    color: ${{ job.status == 'success' && '#36a64f' || '#dc3545' }}
    username: "Deployment Bot"
```

## 6. CD 파이프라인 운영 및 관리

### 배포 모니터링 및 관찰성

- **NGINX 로그 및 상태 모니터링**
  * 액세스 로그 분석을 통한 트래픽 패턴 모니터링
  * 오류 로그를 통한 문제 식별 및 대응
  * NGINX 상태 페이지 활성화로 실시간 연결 정보 확인
  * `ngxtop` 또는 `goaccess`를 활용한 로그 실시간 분석

- **서비스 모니터링**
  * 인스턴스 CPU, 메모리, 디스크 사용량 모니터링
  * 사용자 정의 UpTime 체크로 각 서비스 엔드포인트 가용성 추적
  * 서비스별 맞춤 대시보드 구성 (frontend/backend/inference)

### 롤백 정책 및 기준

| 지표 | 임계값 | 조치 |
|------|--------|------|
| 에러율 | 3% 초과 | 자동 롤백 |
| 응답 시간 | 평균 2초 초과 | 알림 후 수동 결정 |
| CPU 사용률 | 85% 초과 | 알림 후 수동 결정 |
| 메모리 사용률 | 90% 초과 | 알림 후 수동 결정 |
| 5xx 에러 | 10건 이상/분 | 자동 롤백 |

### 비상 대응 체계

1. **자동 롤백 실패 시 절차**
   - 팀 리더 및 클라우드 당담자에게 긴급 알림
   - 수동 롤백 명령 실행: `ssh user@instance "cd /app && ./scripts/emergency_rollback.sh"`
   - 사후 분석 및 개선 방안 도출

2. **배포 동결(Freeze) 기준**
   - 주요 이벤트/프로모션 기간
   - 심각한 장애 발생 후 안정화 기간
   - 업무 시간 외 배포 제한 (특별한 경우 제외)

3. **긴급 NGINX 복구 절차**
   - NGINX 설정 오류 시 백업 설정으로 복원: `cp /etc/nginx/conf.d/upstreams.conf.bak /etc/nginx/conf.d/upstreams.conf`
   - 심각한 오류 시 응급 설정 적용: `cp /etc/nginx/conf.d/emergency.conf /etc/nginx/conf.d/upstreams.conf`
   - NGINX 재시작: `systemctl restart nginx`
   - 또는 설정이 유효한 경우 무중단 리로드: `systemctl reload nginx`

## 7. 배포 관련 스크립트

### Blue-Green 배포 스크립트 (deploy.sh)

```bash
#!/bin/bash
set -e

# 매개변수로 받은 환경(blue 또는 green)에 배포
ENV=$1

if [ "$ENV" != "blue" ] && [ "$ENV" != "green" ]; then
  echo "Usage: $0 [blue|green]"
  exit 1
fi

echo "Deploying to $ENV environment..."

# 환경 변수 설정
source /app/config/env.sh

# Next.js 서비스 시작
cd /app/$ENV/frontend
npm install --production
pm2 start npm --name "frontend-$ENV" -- run start -- -p 300${ENV == "blue" ? 1 : 2}

# Spring Boot 서비스 시작
cd /app/$ENV/backend
nohup java -jar -Dserver.port=808${ENV == "blue" ? 1 : 2} \
  -Dspring.profiles.active=production \
  build/libs/*.jar > /app/logs/backend-$ENV.log 2>&1 &

# FastAPI 서비스 시작
cd /app/$ENV/inference
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
nohup uvicorn app.main:app --host 0.0.0.0 --port 800${ENV == "blue" ? 1 : 2} \
  > /app/logs/inference-$ENV.log 2>&1 &

echo "Deployment to $ENV environment completed"
```

### NGINX 설정 업데이트 스크립트 (switch.sh)

```bash
#!/bin/bash
set -e

# 매개변수로 받은 환경(blue 또는 green)으로 전환
NEW_ENV=$1

if [ "$NEW_ENV" != "blue" ] && [ "$NEW_ENV" != "green" ]; then
  echo "Usage: $0 [blue|green]"
  exit 1
fi

echo "Switching to $NEW_ENV environment..."

# 현재 활성 환경 확인
CURRENT_ENV=$(readlink /app/current | xargs basename)

# 포트 결정
if [ "$NEW_ENV" == "blue" ]; then
  FRONTEND_PORT=3001
  BACKEND_PORT=8081
  INFERENCE_PORT=8001
else
  FRONTEND_PORT=3002
  BACKEND_PORT=8082
  INFERENCE_PORT=8002
fi

# NGINX 설정 업데이트
cat > /etc/nginx/conf.d/upstreams.conf << EOF
# 현재 활성 환경 - $NEW_ENV
upstream frontend_active {
    server 127.0.0.1:${FRONTEND_PORT};
}

upstream backend_active {
    server 127.0.0.1:${BACKEND_PORT};
}

upstream inference_active {
    server 127.0.0.1:${INFERENCE_PORT};
}
EOF

# NGINX 설정 검증
nginx -t

# NGINX 리로드 (무중단)
systemctl reload nginx

# 심볼릭 링크 업데이트
rm -f /app/current
ln -s /app/$NEW_ENV /app/current

# 서비스 상태 확인
echo "Verifying services..."
curl -s http://localhost:${FRONTEND_PORT}/api/health
curl -s http://localhost:${BACKEND_PORT}/actuator/health
curl -s http://localhost:${INFERENCE_PORT}/health

echo "Environment switched to $NEW_ENV"
echo "$(date): Switched to $NEW_ENV" >> /app/logs/deployment_history.log
```

### 롤백 스크립트 (rollback.sh)

```bash
#!/bin/bash
set -e

echo "ROLLBACK INITIATED"

# 현재 활성 환경 확인
CURRENT_ENV=$(readlink /app/current | xargs basename)

# 이전 환경 결정
if [ "$CURRENT_ENV" == "blue" ]; then
  OLD_ENV="green"
  FRONTEND_PORT=3002
  BACKEND_PORT=8082
  INFERENCE_PORT=8002
else
  OLD_ENV="blue"
  FRONTEND_PORT=3001
  BACKEND_PORT=8081
  INFERENCE_PORT=8001
fi

echo "Rolling back from $CURRENT_ENV to $OLD_ENV..."

# NGINX 설정 롤백
cat > /etc/nginx/conf.d/upstreams.conf << EOF
# 롤백 환경 - $OLD_ENV
upstream frontend_active {
    server 127.0.0.1:${FRONTEND_PORT};
}

upstream backend_active {
    server 127.0.0.1:${BACKEND_PORT};
}

upstream inference_active {
    server 127.0.0.1:${INFERENCE_PORT};
}
EOF

# NGINX 설정 검증
nginx -t

# NGINX 리로드 (무중단)
systemctl reload nginx

# 심볼릭 링크 업데이트
rm -f /app/current
ln -s /app/$OLD_ENV /app/current

echo "Rollback completed to $OLD_ENV"
echo "$(date): ROLLBACK to $OLD_ENV" >> /app/logs/deployment_history.log
```