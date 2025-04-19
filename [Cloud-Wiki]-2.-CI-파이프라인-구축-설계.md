
# CI 파이프라인 구축 설계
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

### Github 협업 워크플로우 표준 개발 프로세스

<ol>
<li>
<p><strong>이슈 생성</strong></p>
<ul>
<li>적절한 템플릿 선택 (기능/버그/리팩토링/유지보수)</li>
<li>이슈 상세 내용 작성</li>
<li>Assignees, Labels 지정</li>
</ul>
</li>
<li>
<p><strong>브랜치 생성</strong></p>
<ul>
<li>이슈 페이지에서 'Create a branch' 선택</li>
<li>브랜치 네이밍 규칙: <code>&lt;type&gt;/&lt;#issue-number&gt;-&lt;short-description&gt;</code></li>
<li>예: <code>feature/#13-login-api</code></li>
</ul>
</li>
<li>
<p><strong>코드 변경 작업 및 커밋</strong></p>
<ul>
<li>변경 사항을 적절한 단위로 커밋</li>
<li>커밋 메시지 규칙: <code>&lt;type&gt;: &lt;subject&gt; (#Issue Number)</code></li>
<li>예: <code>feat: 로그인 API 구현 (#13)</code></li>
</ul>
</li>
<li>
<p><strong>PR(Pull Request) 생성</strong></p>
<ul>
<li>작업 완료 후 'Compare &amp; pull request' 버튼 클릭</li>
<li>PR 템플릿에 맞게 내용 작성</li>
<li>리뷰어 지정 및 적절한 라벨 설정</li>
</ul>
</li>
<li>
<p><strong>PR 리뷰 및 병합</strong></p>
<ul>
<li>최소 1명의 팀원 리뷰 승인 필요</li>
<li>피드백이 있는 경우 수정 후 재검토 요청</li>
<li>승인 후 'Merge pull request' 클릭하여 develop에 병합</li>
<li>병합 후 feature 브랜치 삭제</li>
</ul>
</li>
<li>
<p><strong>로컬 develop 동기화</strong></p>
<ul>
<li>PR 병합 후 로컬에서 develop 브랜치를 최신 상태로 동기화</li>
<li><code>git checkout develop</code></li>
<li><code>git pull origin develop</code></li>
</ul>
</li>
</ol>
<h2>Staging 및 운영 배포 프로세스</h2>
<ol start="7">
<li>
<p><strong>develop에서 staging으로 PR</strong></p>
<ul>
<li>개발 완료 및 develop 병합 후 staging 환경으로 배포 준비</li>
<li>develop에서 staging 브랜치로 PR 생성</li>
<li>QA 담당자 리뷰어로 지정</li>
</ul>
</li>
<li>
<p><strong>staging 환경 테스트</strong></p>
<ul>
<li>통합 테스트 및 QA 수행</li>
<li>문제 발견 시 이슈 생성 후 수정 작업 진행</li>
<li>테스트 통과 시 다음 단계 진행</li>
</ul>
</li>
<li>
<p><strong>staging에서 main으로 PR</strong></p>
<ul>
<li>staging 테스트 완료 후 main 브랜치로 PR 생성</li>
<li>배포 담당자 승인 필요</li>
</ul>
</li>
<li>
<p><strong>운영 환경 배포</strong></p>
<ul>
<li>main 브랜치 병합 완료 후 자동 또는 수동으로 운영 환경 배포</li>
<li>배포 후 모니터링 및 검증</li>
</ul>
</li>
</ol>
<h2>긴급 수정(Hotfix) 프로세스</h2>
<ol>
<li>
<p><strong>운영 중 긴급 버그 발생</strong></p>
<ul>
<li>이슈 생성 (🐛 Fix 템플릿)</li>
</ul>
</li>
<li>
<p><strong>main에서 hotfix 브랜치 생성</strong></p>
<ul>
<li>브랜치 네이밍: <code>hotfix/&lt;#issue-number&gt;-&lt;description&gt;</code></li>
</ul>
</li>
<li>
<p><strong>수정 및 테스트</strong></p>
<ul>
<li>필요한 최소한의 변경만 적용</li>
<li>철저한 테스트 수행</li>
</ul>
</li>
<li>
<p><strong>main으로 PR 생성 및 병합</strong></p>
<ul>
<li>리뷰어 지정 및 <code>hotfix</code> 라벨 설정</li>
<li>승인 후 main에 직접 병합</li>
</ul>
</li>
<li>
<p><strong>develop과 staging에 체리픽</strong></p>
<ul>
<li>main에 적용된 변경사항을 develop과 staging에도 적용</li>
<li>필요에 따라 PR 또는 직접 체리픽 수행</li>
</ul>
</li>
<li>
<p><strong>로컬 develop 동기화</strong></p>
<ul>
<li>모든 변경사항이 적용된 후 로컬 develop 동기화</li>
</ul>
</li>
</ol>
<h2>브랜치 구조</h2>
<pre><code>main          ← 운영 배포용 브랜치 (prod)
├── staging   ← 테스트/QA용 브랜치
└── develop   ← 개발 통합 브랜치 (default)
    ├── feature/xxx
    ├── fix/xxx
    ├── refactor/xxx
    ├── chore/xxx
</code></pre>
<h2>브랜치 보호 정책</h2>

브랜치 | 규칙
-- | --
main | ✅ PR 없이 직접 push 금지<br>✅ Force push 금지<br>✅ Merge 시 1인 이상의 Reviewer Approve 필수
staging | ✅ PR 없이 직접 push 금지<br>✅ QA 리뷰 필수<br>✅ 테스트 통과 필요
develop | ✅ PR 없이 직접 push 금지<br>✅ 리뷰 필수<br>✅ Merge 시 1인 이상의 Reviewer Approve 필수

</body></html>

### Github 협업 워크플로우 다이어그램

graph TD
    A[새 작업 시작] --> B[1. 이슈 생성]
    B --> C[템플릿 선택: 기능/버그/리팩토링/유지보수]
    C --> D[이슈 상세 내용 작성]
    D --> E[2. 이슈에서 브랜치 생성]
    E --> F[3. 코드 변경 작업 및 커밋]
    
    F --> K[4. develop으로 PR 생성]
    K --> L[PR 템플릿 작성]
    L --> M[리뷰어 지정 & 라벨 설정]
    
    M --> N{PR 리뷰}
    N -->|수정 필요| O[피드백 반영]
    O --> F
    
    N -->|승인됨| P[5. develop에 PR 병합]
    P --> Q[feature 브랜치 삭제]
    Q --> R[6. 로컬 develop 동기화]
    
    R --> S{새 작업?}
    S -->|예| B
    S -->|아니오| T[종료]
    
    %% Staging 배포 흐름
    P --> V[7. develop에서 staging으로 PR]
    V --> W[staging 환경 테스트]
    W --> X{테스트 통과?}
    X -->|통과| Y[8. staging에서 main으로 PR]
    X -->|실패| Z[이슈 생성 및 수정]
    Z --> F
    Y --> AA[9. 운영 환경 배포]
    
    %% Hotfix 경로
    A --> BB[운영 중 긴급 버그 발생]
    BB --> CC[main에서 hotfix 브랜치 생성]
    CC --> DD[수정 & 테스트]
    DD --> EE[main으로 PR]
    EE --> FF[main에 병합]
    FF --> GG[develop과 staging에 체리픽]
    GG --> R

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