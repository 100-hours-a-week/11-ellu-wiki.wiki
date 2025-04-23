# CI 파이프라인 구축 설계

>CI 파이프라인을 통해 기존의 수작업 중심 개발/배포 방식을 벗어나, 보다 안전하고 일관된 자동화 개발 흐름을 확보할 수 있음. 특히, 보안 및 배포 무결성 확보 측면에서 취약점 스캐닝은 운영 환경을 보호하는 핵심 요소로 작용 할 수 있고, 테스트 자동화는 코드 품질을 체계적으로 관리할 수 있는 기반을 제공할 수 있을것으로 예상

## 1. CI 도구 및 설계 

![](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/ci_cli.png)

###  a. GitHub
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

### b. GitHub Actions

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

### c. GitHub Secrets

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

### d. Grype (Vulnerability Scanner)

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

### e. gcloud CLI

Google Cloud Platform CLI툴로 GCP에 존재하는 컴퓨팅 자원을 관리할 수 있는 도구. **Compute Engine**에 대한 SSH 접속, 배포, 리소스 모니터링 등을 자동화할 수 있음

### ✅ 주요 기능 및 장점
- GCP 자원에 대한 CLI 기반 제어 및 자동화
- SSH 터널링을 통한 프라이빗 네트워크 접근
- IAM 인증 기반 안전한 접근 보장
- 스크립트화가 가능하여 CI/CD에서 유용
- Blue-Green 배포와 같은 복잡한 배포 전략 지원 가능

| 항목       | 설명                                      |
|------------|-------------------------------------------|
| 접속 방식  | gcloud compute ssh                        |
| 통합       | GCE, IAM, Storage, VPC 등과 연동 가능     |
| 인증       | OAuth2 및 서비스 계정 기반 인증            |
---


## 2. 설정 및 필요 변수

### 필요 환경 변수 및 시크릿 키

#### 공통 환경 변수
| 환경변수 | 설명 | 예시 |
|---------|------|------|
| `IMAGE_NAME` | 빌드할 이미지 이름 | `frontend-app`, `backend-api` |
| `IMAGE_TAG` | 이미지 태그 (Git SHA 또는 버전) | `v1.2.3`, `${GITHUB_SHA::7}` |
| `GITHUB_TOKEN` | GitHub API 및 레지스트리 접근용 토큰 | GitHub Actions에서 자동 제공됨 |

#### GCP (프로젝트 전체)
| 변수/시크릿 | 설명 | 비고 |
|------------|------|------|
| `GCP_SA_KEY` | GCP 서비스 계정 키 (JSON) | GitHub Secrets에 저장 |
| `GCP_PROJECT_ID` | GCP 프로젝트 ID | `looper-service-123` |
| `GCP_ZONE` | GCP 영역 | `asia-northeast3-a` (서울) |
| `GCP_REGION` | GCP 리전 | `asia-northeast3` (서울) |
| `PROD_INSTANCE_NAME` | GCP 프로덕션 서버 인스턴스 이름 | `looper-prod-1` |
| `STAGING_INSTANCE_NAME` | GCP 스테이징 서버 인스턴스 이름 | `looper-staging-1` |
| `DEV_INSTANCE_NAME` | GCP 개발 서버 인스턴스 이름 | `looper-dev-1` |

#### 선택적 시크릿 (보안 강화)
| 시크릿 | 설명 | 필요 시점 |
|-------|------|----------|
| `COSIGN_PASSWORD` | Cosign 키 비밀번호 | Cosign 키 기반 서명 사용 시 |
| `SLACK_WEBHOOK_URL` | Slack 알림용 웹훅 URL | Slack 알림 사용 시 |
| `DISCORD_WEBHOOK_URL` | Discord 알림용 웹훅 URL | Discord 알림 사용 시 |

## 3. Github 협업 워크플로우 표준 개발 프로세스

1. **이슈 생성**
   - 적절한 템플릿 선택 (기능/버그/리팩토링/유지보수)
   - 이슈 상세 내용 작성
   - Assignees, Labels 지정

2. **브랜치 생성**
   - 이슈 페이지에서 'Create a branch' 선택
   - 브랜치 네이밍 규칙: `<type>/<#issue-number>-<short-description>`
   - 예: `feature/#13-login-api`

3. **코드 변경 작업 및 커밋**
   - 변경 사항을 적절한 단위로 커밋
   - 커밋 메시지 규칙: `<type>: <subject> (#Issue Number)`
   - 예: `feat: 로그인 API 구현 (#13)`

4. **PR(Pull Request) 생성**
   - 작업 완료 후 'Compare & pull request' 버튼 클릭
   - PR 템플릿에 맞게 내용 작성
   - 리뷰어 지정 및 적절한 라벨 설정

5. **PR 리뷰 및 병합**
   - 최소 1명의 팀원 리뷰 승인 필요
   - 피드백이 있는 경우 수정 후 재검토 요청
   - 승인 후 'Merge pull request' 클릭하여 develop에 병합
   - 병합 후 feature 브랜치 삭제

6. **로컬 develop 동기화**
   - PR 병합 후 로컬에서 develop 브랜치를 최신 상태로 동기화
   - `git checkout develop`
   - `git pull origin develop`

### Staging 및 운영 배포 프로세스

7. **develop에서 staging으로 PR**
   - 개발 완료 및 develop 병합 후 staging 환경으로 배포 준비
   - develop에서 staging 브랜치로 PR 생성
   - QA 담당자 리뷰어로 지정

8. **staging 환경 테스트**
   - 통합 테스트 및 QA 수행
   - 문제 발견 시 이슈 생성 후 수정 작업 진행
   - 테스트 통과 시 다음 단계 진행

9. **staging에서 main으로 PR**
   - staging 테스트 완료 후 main 브랜치로 PR 생성
   - 배포 담당자 승인 필요

10. **운영 환경 배포**
    - main 브랜치 병합 완료 후 자동 또는 수동으로 운영 환경 배포
    - 배포 후 모니터링 및 검증

### 긴급 수정(Hotfix) 프로세스

1. **운영 중 긴급 버그 발생**
   - 이슈 생성 (Fix 템플릿)

2. **main에서 hotfix 브랜치 생성**
   - 브랜치 네이밍: `hotfix/<#issue-number>-<description>`

3. **수정 및 테스트**
   - 필요한 최소한의 변경만 적용
   - 철저한 테스트 수행

4. **main으로 PR 생성 및 병합**
   - 리뷰어 지정 및 `hotfix` 라벨 설정
   - 승인 후 main에 직접 병합

5. **develop과 staging에 체리픽**
   - main에 적용된 변경사항을 develop과 staging에도 적용
   - 필요에 따라 PR 또는 직접 체리픽 수행

6. **로컬 develop 동기화**
   - 모든 변경사항이 적용된 후 로컬 develop 동기화

## 4. 브랜치 구조

- **main** ← 운영 배포용 브랜치 (prod)  
  ├─ **staging** ← 테스트/QA용 브랜치  
  └─ **develop** ← 개발 통합 브랜치 (default)  
　　├─ `feature/xxx` ← 기능 개발 브랜치  
　　├─ `fix/xxx` ← 버그 수정 브랜치  
　　├─ `refactor/xxx` ← 리팩토링 브랜치  
　　└─ `chore/xxx` ← 기타 작업 브랜치  

---
 **설명**  
- `main`: 실제 운영 배포를 위한 브랜치 
- `staging`: 운영 전 최종 테스트 및 QA를 진행하는 브랜치
- `develop`: 모든 기능 개발 브랜치가 머지되는 기본 브랜치
- `feature/*`: 새로운 기능 개발 시 사용하는 브랜치
- `fix/*`: 버그 수정 작업을 위한 브랜치
- `refactor/*`: 코드 구조 개선 및 리팩토링 작업을 위한 브랜치
- `chore/*`: 문서 수정, 설정 변경 등 기타 작업용 브랜치  

## 5. 브랜치 보호 정책

| 브랜치 | 규칙 |
| --- | --- |
| main | PR 없이 직접 push 금지<br>Force push 금지<br>Merge 시 1인 이상의 Reviewer Approve 필수 |
| staging | PR 없이 직접 push 금지<br>QA 리뷰 필수<br>테스트 통과 필요 |
| develop | 리뷰 필수<br> Merge 시 1인 이상의 Reviewer Approve 필수 |

## 6. Github 협업 워크플로우 다이어그램

```mermaid
graph TD
    A[새 작업 시작] --> B[1.이슈 생성]
    B --> C[템플릿 선택: 기능/버그/리팩토링/유지보수]
    C --> D[이슈 상세 내용 작성]
    D --> E[2.이슈에서 브랜치 생성]
    E --> F[3.코드 변경 작업 및 커밋]
    
    F --> K[4.develop으로 PR 생성]
    K --> L[PR 템플릿 작성]
    L --> M[리뷰어 지정 & 라벨 설정]
    
    M --> N{PR 리뷰}
    N -->|수정 필요| O[피드백 반영]
    O --> F
    
    N -->|승인됨| P[5.develop에 PR 병합]
    P --> Q[feature 브랜치 삭제]
    Q --> R[6.로컬 develop 동기화]
    
    R --> S{새 작업?}
    S -->|예| B
    S -->|아니오| T[종료]
    
    %% Staging 배포 흐름
    P --> V[7.develop에서 staging으로 PR]
    V --> W[staging 환경 테스트]
    W --> X{테스트 통과?}
    X -->|통과| Y[8.staging에서 main으로 PR]
    X -->|실패| Z[이슈 생성 및 수정]
    Z --> F
    Y --> AA[9.운영 환경 배포]
    
    %% Hotfix 경로
    A --> BB[운영 중 긴급 버그 발생]
    BB --> CC[main에서 hotfix 브랜치 생성]
    CC --> DD[수정 & 테스트]
    DD --> EE[main으로 PR]
    EE --> FF[main에 병합]
    FF --> GG[develop과 staging에 체리픽]
    GG --> R
```

## 7. Grype 취약점 관리 정책

### 심각도 분류

| 심각도 | 정의 | 대응 시간 | CI/CD 동작 |
|-------|------|----------|-----------|
| **Critical** | 원격 코드 실행, 권한 상승 등 심각한 보안 취약점 | 24시간 이내 | 배포 차단 |
| **High** | 서비스 중단이나 중요 데이터 접근 가능한 취약점 | 3일 이내 | 프로덕션 배포 차단 |
| **Medium** | 제한적 영향을 미치는 보안 취약점 | 1주일 이내 | 경고만 표시 |
| **Low** | 실질적 위험이 낮은 취약점 | 30일 이내 | 정보 제공만 |

### 취약점 관리 워크플로우

1. **취약점 검사 실행**
  - CI 파이프라인에서 Grype를 사용하여 소스코드/이미지 취약점 스캔 수행
  - 개발, 스테이징, 프로덕션 환경별 다른 정책 적용

2. **결과 처리 및 보고**
  - 취약점 발견 시 PR에 자동으로 코멘트 추가
  - 취약점 상세 내용, 심각도, 영향받는 패키지 정보 포함
  - GitHub Actions Artifacts로 전체 보고서 저장

3. **알림 전송**
  - 디스코드/Slack 웹훅을 통해 취약점 결과 자동 전송
  - Critical/High 취약점 발견 시 즉시 알림
  - 주간 취약점 요약 보고서 정기 전송

4. **예외 처리**
  - 특정 취약점에 대한 예외 필요 시 `.grype.yaml` 파일에 등록
  - 모든 예외는 만료일 지정 및 사유 문서화 필수
  - Critical 취약점 예외는 보안 책임자 승인 필요

5. **지속적 모니터링**
  - 모든 PR과 배포 전 자동 스캔
  - 취약점 추세 분석 및 주기적 검토
  - 미해결 취약점 추적 관리


## 8. ci.yaml 파일 (예시)

### Build/Test 스테이지

```yaml
# 예시 ci.yml
name: CI Pipeline

on:
  push:
    branches: [ develop, staging, main ]
  pull_request:
    branches: [ develop, staging, main ]

jobs:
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
          
      - name: Create build artifact
        if: github.event_name == 'push' && (github.ref == 'refs/heads/staging' || github.ref == 'refs/heads/main')
        run: |
          mkdir -p dist
          cp -r build/libs/* dist/
          zip -r build-artifact.zip dist

      - name: Upload build artifact
        if: github.event_name == 'push' && (github.ref == 'refs/heads/staging' || github.ref == 'refs/heads/main')
        uses: actions/upload-artifact@v3
        with:
          name: build-artifact
          path: build-artifact.zip
          retention-days: 5
```

### Package/Publish 스테이지
```yaml
# ci.yml 계속
  package:
    name: Package and Publish
    needs: build
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-22.04
    permissions:
      contents: read
    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Download build artifact
        uses: actions/download-artifact@v3
        with:
          name: build-artifact
          
      - name: Extract build artifact
        run: unzip build-artifact.zip
        
      - name: Set up Google Cloud CLI
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}

      - name: Configure gcloud
        run: |
          gcloud config set project ${{ secrets.GCP_PROJECT_ID }}
          gcloud config set compute/region ${{ secrets.GCP_REGION }}
          gcloud config set compute/zone ${{ secrets.GCP_ZONE }}

      - name: Prepare deployment package
        run: |
          # 백엔드 빌드
          cd backend
          ./gradlew build
          zip -r backend-build.zip build/libs/*.jar src/main/resources
          
          # 프론트엔드 빌드
          cd ../frontend
          npm ci
          npm run build
          zip -r frontend-build.zip .next public package.json next.config.js
          
          # AI 추론 서비스 빌드
          cd ../inference
          pip install -r requirements.txt
          zip -r inference-build.zip app models requirements.txt
          
          # 최종 배포 패키지 준비
          mkdir -p ../deploy-package
          mv backend-build.zip ../deploy-package/
          mv frontend-build.zip ../deploy-package/
          mv inference-build.zip ../deploy-package/
          cd ..
          zip -r app.zip deploy-package

      - name: Copy source code to GCE instance
        run: |
          gcloud compute scp app.zip \
            ${{ secrets.PROD_INSTANCE_NAME }}:/tmp/ \
            --zone=${{ secrets.GCP_ZONE }}

      - name: SSH into GCE and prepare for deployment
        run: |
          gcloud compute ssh ${{ secrets.PROD_INSTANCE_NAME }} \
            --zone=${{ secrets.GCP_ZONE }} \
            --command="mkdir -p /tmp/deploy && unzip -o /tmp/app.zip -d /tmp/deploy"
            
      # 참고: 이 단계에서는 실제 배포는 하지 않습니다.
      # CD 파이프라인에서 Blue-Green 배포 전략을 활용해 배포합니다.
      
      - name: Notify on completion
        if: always()
        uses: rtCamp/action-slack-notify@v2
        env:
          SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_TITLE: "CI Pipeline Completed"
          SLACK_MESSAGE: "Main branch build artifact is ready for deployment"
          SLACK_COLOR: ${{ job.status == 'success' && 'good' || 'danger' }}
```


## 9. CI 도입 예상 효과 및 개선 사항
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

## 10. 다음 단계: CD 파이프라인 구축을 위한 준비

CI 파이프라인 구축을 완료한 후, 다음 단계로 CD(Continuous Deployment) 파이프라인을 구축하여 지속적 배포를 구현할 계획입니다. CD 파이프라인에서는 다음과 같은 주요 기능을 구현할 예정입니다:

1. **Blue-Green 배포 전략 도입**: 
   - 무중단 배포를 위해 Blue/Green 환경을 번갈아가며 사용
   - NGINX를 활용한 트래픽 라우팅 자동화
   - 롤백 메커니즘 구현으로 배포 실패 시 신속 대응

2. **배포 자동화**:
   - 브랜치별 배포 환경 자동 연결 (develop → 개발 환경, staging → 스테이징 환경, main → 운영 환경)
   - 배포 승인 워크플로우 구현
   - 배포 후 자동 검증 단계 추가

3. **모니터링 및 알림 강화**:
   - 배포 후 서비스 상태 자동 모니터링
   - 에러율 증가 시 자동 알림 및 롤백
   - 배포 이력 및 변경사항 추적 시스템 구축

CI 파이프라인은 코드 변경의 품질과 무결성을 보장하는 첫 단계이며, CD 파이프라인을 통해 이러한 검증된 변경사항을 자동으로 운영 환경까지 안전하게 배포하는 완전한 DevOps 워크플로우를 구축할 계획입니다.