# Docker 컨테이너화 배포 설계

> Docker 컨테이너화를 통해 애플리케이션과 인프라의 일관성 있는 배포 환경을 구축하고, 환경 간 이식성을 높여 개발-테스트-운영 과정의 효율성을 극대화 하기위해 설계, 이를 통해 멀티 클라우드 환경(AWS와 GCP)에서 서비스를 안정적으로 운영할 수 있음

## 목차

- [1. 도입 배경 및 필요성](#1-도입-배경-및-필요성)
- [2. 현재 아키텍처 구성도 및 기술 요소 명세](#2-현재-아키텍처-구성도-및-기술-요소-명세)
- [3. Docker 컨테이너 구성 및 배포 전략](#3-docker-컨테이너-구성-및-배포-전략)
- [4. AI 서비스 특화 설계](#4-ai-서비스-특화-설계)
- [5. 배포 파이프라인 및 프로세스](#5-배포-파이프라인-및-프로세스)
- [6. 컨테이너 보안 및 최적화 전략](#6-컨테이너-보안-및-최적화-전략)
- [7. 모니터링 및 로깅 전략](#7-모니터링-및-로깅-전략)
- [8. 실행 계획 및 마이그레이션 전략](#8-실행-계획-및-마이그레이션-전략)
- [9. 비용 분석 및 최적화 전략](#9-비용-분석)

## **1. 도입 배경 및 필요성**

기존 프로세스의 한계

1. **환경 일관성 문제**: 개발, 스테이징, 운영 환경 간 차이로 인한 "내 컴퓨터에서는 작동하는데" 문제 발생
2. **확장성 제약**: 단일 VM 기반 구조로 사용자 증가에 따른 유연한 확장이 어려움
3. **자원 효율성 저하**: 단일 서버에 모든 서비스를 통합 운영하여 리소스 낭비 발생
4. **배포 복잡성**: 각 컴포넌트 간 의존성 관리와 버전 충돌 위험 증가
5. **AI 모델 관리 어려움**: 대용량 AI 모델 파일 배포 및 버전 관리의 어려움

## **2. 현재 아키텍처 구성도 및 기술 요소 명세**

### 2-1. 멀티 클라우드 아키텍처 구성

![제목 없는 다이어그램 drawio](https://github.com/user-attachments/assets/dc004629-5f8f-494b-838f-9d83bf3d9477)

- **AWS**: 프론트엔드, 백엔드 API, 데이터베이스 서비스 호스팅
- **GCP**: AI 추론 서비스 및 모델 서빙 전용 환경

### 2-2. AWS 인프라 구성 상세

| 구성 요소 | 유형 | 역할 | 특징 |
|---------|------|------|------|
| VPC | 10.1.0.0/16 | 네트워크 격리 환경 | 개발/운영 환경별 독립 VPC 구성 |
| 퍼블릭 서브넷 | 10.1.x.0/24 | ALB, NAT 게이트웨이 배치 | 각 가용 영역별 배치 (A 존, C 존) |
| 프라이빗 서브넷 | 10.1.y.0/24 | 애플리케이션 컨테이너 및 DB 배치 | 직접 외부 접근 차단 |
| ALB (ELB) | 애플리케이션 로드 밸런서 | 트래픽 분산 및 SSL 종료 | 헬스 체크 및 자동 라우팅 |
| Auto Scaling Group | EC2 오토스케일링 | Next.js 및 Spring Boot 컨테이너 실행 환경 | CPU 사용률 기반 자동 확장 |
| PostgreSQL | 자체 호스팅 데이터베이스 | 관계형 데이터베이스 | Docker 컨테이너로 배포, 프라이빗 서브넷에 위치 |
| S3 | 객체 스토리지 | CI/CD 아티팩트 저장 | 배포 파일 및 백업 저장 |
| OpenVPN | VPN 액세스 서버 | 관리자 접속용 | 프라이빗 리소스 안전한 접근 |
| Route 53 | DNS 서비스 | 도메인 관리 및 라우팅 | AWS/GCP 간 트래픽 라우팅 |

### 2-3. GCP 인프라 구성 상세

| 구성 요소 | 유형 | 역할 | 특징 |
|---------|------|------|------|
| VPC | 10.2.0.0/16 | AI 서비스 네트워크 격리 | AWS와의 통신을 위한 방화벽 규칙 구성 |
| VM 인스턴스 | Nvidia L4 GPU 지원 | AI 모델 실행 환경 | GPU 가속을 통한 추론 성능 향상 |
| Docker | 컨테이너 런타임 | FastAPI 및 AI 모델 실행 환경 | GPU 패스스루 지원 |
| PostgreSQL + pgvector | 자체 호스팅 벡터 DB | 임베딩 저장 및 검색 | AI 서비스용 Docker 컨테이너로 배포 |
| Artifact Registry | 컨테이너 레지스트리 | Docker 이미지 저장 | AI 서비스 이미지 관리 |
| Cloud Storage | 객체 스토리지 | AI 모델 파일 저장 | 대용량 모델 파일 저장 및 버전 관리 |

## **3. Docker 컨테이너 구성 및 배포 전략**

### 3-1. 컨테이너 구성 요소

#### **프론트엔드 (Next.js)**

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/next.config.js ./
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

EXPOSE 3000
CMD ["npm", "start"]
```

#### **백엔드 (Spring Boot)**

```dockerfile
FROM eclipse-temurin:17-jdk AS builder
WORKDIR /app
COPY gradlew build.gradle settings.gradle ./
COPY gradle/ gradle/
RUN chmod +x ./gradlew
COPY src/ src/
RUN ./gradlew bootJar --no-daemon

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

#### **AI 서비스 (FastAPI)**

```dockerfile
FROM pytorch/pytorch:2.0.0-cuda11.7-cudnn8-runtime
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade -r requirements.txt

COPY app/ app/
COPY models/ models/

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 3-2. 서비스 구성 및 네트워크 연결

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8080
      - NEXT_PUBLIC_AI_API_URL=http://ai-service:8000
    depends_on:
      - backend
    networks:
      - looper-network

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/looper
      - SPRING_DATASOURCE_USERNAME=${DB_USER}
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD}
      - AI_SERVICE_URL=http://ai-service:8000
    depends_on:
      - db
    networks:
      - looper-network

  ai-service:
    build: ./ai-service
    ports:
      - "8000:8000"
    environment:
      - MODEL_PATH=/app/models/gemma-4b
      - DB_CONNECTION_STRING=postgresql://${DB_USER}:${DB_PASSWORD}@db:5432/looper
    volumes:
      - ai-model-data:/app/models
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    networks:
      - looper-network

  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=looper
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - looper-network

networks:
  looper-network:
    driver: bridge

volumes:
  postgres-data:
  ai-model-data:
```

### 컨테이너 기반 아키텍처 선택 이유

1. **환경 일관성**: 
   - 개발, 테스트, 운영 환경 간 일관된 실행 환경 보장
   - "내 컴퓨터에서는 작동하는데" 문제 해소

2. **격리성**: 
   - 각 서비스를 독립적인 컨테이너로 분리하여 의존성 충돌 방지
   - 서비스별 리소스 할당 및 모니터링 용이

3. **확장성**: 
   - 컨테이너 단위 수평 확장으로 트래픽 대응 용이
   - 오토스케일링 그룹과 연계한 자동 확장 구현 가능

4. **이식성**: 
   - AWS, GCP 등 클라우드 환경 간 손쉬운 이전 가능
   - 로컬 개발 환경과 클라우드 환경의 일관성 확보

5. **리소스 효율성**: 
   - VM 대비 가벼운 컨테이너로 리소스 활용도 향상
   - 빠른 시작/종료로 동적 리소스 관리 효율화

6. **Kubernetes 전환 용이성**: 
   - 향후 쿠버네티스 전환 시 컨테이너 정의 재사용 가능
   - 점진적 마이그레이션 경로 확보

### 멀티 스테이지 빌드 패턴 적용 이유

1. **이미지 크기 최적화**: 
   - 빌드 단계의 의존성을 최종 이미지에서 제외
   - Next.js의 경우 빌드 도구 제외 시 수백 MB 절감

2. **보안 강화**: 
   - 최종 이미지에는 필요한 실행 파일만 포함하여 공격 표면 감소
   - 소스 코드나 빌드 도구 노출 방지

3. **캐시 활용 최적화**: 
   - 레이어 캐싱을 통한 빌드 속도 향상
   - 소스 코드 변경 시에도 의존성 레이어 재사용

4. **표준화된 빌드 환경**: 
   - 로컬과 CI/CD 파이프라인에서 동일한 빌드 프로세스 보장
   - 개발자 환경에 의존하지 않는 일관된 빌드 결과

## **4. AI 서비스 특화 설계**

### 4-1. AI 모델 서빙 전략

| 옵션 | 설명 | 장단점 |
|------|------|--------|
| 1. 이미지 내장 | 모델 파일을 Docker 이미지에 포함 | (+) 독립적 배포<br>(+) 단순한 구성<br>(-) 대용량 이미지<br>(-) CI/CD 시간 증가 |
| 2. 외부 스토리지 연동 | GCS/S3에 모델 저장 후 컨테이너 시작 시 마운트 | (+) 이미지/모델 분리 관리<br>(+) 이미지 크기 최적화<br>(+) 모델 버전 관리 용이<br>(-) 초기 로딩 지연 |
| **3. Hugging Face Hub 통합** | **Hugging Face API로 모델 로드** | **(+) 모델 관리 용이**<br>**(+) 간단한 코드 통합**<br>**(-) 외부 의존성 발생**<br>**(-) 네트워크 지연 가능성** |

### 4-2. 모델 파일 관리 방식 - Hugging Face 활용

```mermaid
graph TD
    A[학습된 모델] --> B[Hugging Face Hub에 push]
    B --> C[FastAPI에서 from_pretrained로 로드]
    C --> D[컨테이너 내 캐싱]
    D --> E[추론 서비스 제공]
    F[모델 버전 지정] --> C
```

모델 푸시 및 활용 워크플로우:

1. Colab이나 학습 서버에서 모델 학습 완료
2. `model.push_to_hub()`로 Hugging Face Hub에 모델 업로드
3. FastAPI 코드에서 `from_pretrained("your_user/model-name")` 형태로 모델 로드
4. 모델 업데이트 시 FastAPI 서버만 재시작하여 최신 모델 적용

이러한 방식은 별도의 모델 파일(.pt/.pkl) 저장이나 Docker 이미지에 직접 모델 포함 없이도 효과적으로 모델을 관리할 수 있게 합니다.

### 4-3. GCP GPU 인스턴스 구성

| 항목 | 내용 | 선택 이유 |
|------|------|----------|
| 인스턴스 유형 | g2-standard-4 (L4 GPU, 24GB VRAM) | 비용 대비 성능 최적화, Gemma 7B 모델 서빙에 적합 |
| GPU 수 | 1 | 현재 트래픽 규모에 충분, 필요시 확장 가능 |
| vCPU / RAM | 4 vCPU / 16GB | FastAPI 실행 및 모델 로딩에 충분한 사양 |
| 리전 | asia-northeast3 (서울) | 백엔드 서버와의 지연 시간 최소화 |
| 디스크 | 100GB SSD (boot) + 500GB SSD (data) | 모델 파일 및 캐시 저장 공간 확보 |

### 👀 AI 서비스 구성 선택 이유

AI 인프라 및 모델 서빙 방식에 대한 구체적인 선택 이유:

1. **Hugging Face Hub 기반 모델 관리**: 
   - 대용량 모델 파일을 Git 저장소에 직접 포함시키지 않고 효율적으로 관리
   - 모델 버전 관리와 롤백이 용이하며, 코드와 모델 분리로 배포 간소화
   - `from_pretrained()` 방식으로 모델 로드 시 자동 캐싱으로 재시작 성능 개선

2. **L4 GPU 선택 (g2-standard-4)**: 
   - Gemma 7B 모델 서빙에 필요한 최소 14-16GB VRAM 요구사항 충족
   - T4 대비 우수한 성능으로 추론 지연시간 감소 및 동시 처리 능력 향상
   - 비용 효율적인 옵션으로 초기 스타트업 단계에 적합

3. **FastAPI + Docker 구성**: 
   - 경량 웹 프레임워크로 AI 모델 서빙에 최적화된 비동기 처리 지원
   - GPU 패스스루를 통해 컨테이너 내에서 CUDA 가속 활용 가능
   - 확장 및 모니터링이 용이한 구조로 성능 병목 파악 용이

## **5. 배포 파이프라인 및 프로세스**

### 5-1. 클라우드별 배포 파이프라인

#### AWS 배포 파이프라인 (Next.js/Spring Boot)

```mermaid
graph TD
    A[코드 변경] --> B[GitHub Actions CI]
    B --> C[Unit/Integration Tests]
    C --> D[Docker 이미지 빌드]
    D --> E[취약점 스캔]
    E --> F[DockerHub/GitHub Container Registry 이미지 푸시]
    F --> G[EC2 배포]
    G --> H[docker-compose pull & up -d]
```

#### GCP 배포 파이프라인 (AI 서비스)

```mermaid
graph TD
    A[AI 코드 변경] --> B[GitHub Actions CI]
    B --> C[AI 테스트]
    C --> D[Docker 이미지 빌드]
    D --> E[취약점 스캔]
    E --> F[Artifact Registry 푸시]
    F --> G[VM에 SSH로 배포]
    G --> H[docker-compose pull & up -d]
```


### 5-2. 컨테이너 레지스트리 선택 및 관리 전략

#### Amazon ECR
- `staging`, `prod` 이미지 저장소로 사용  
- Production 환경에 적합한 보안 및 안정성 제공  
  - IAM 기반 접근 제어  
  - AWS 서비스(ECS, CodeBuild 등)와의 연동 최적화  
  - 고정 인프라 구성으로 안정적인 운영 가능

#### GitHub Container Registry (GHCR)
- `develop` 환경에서 사용  
- 빠른 빌드 및 테스트 반복에 최적화  
  - GitHub Actions 기반의 간편한 이미지 관리  
  - 퍼블릭 설정 가능 → 외부 테스트 및 디버깅에 용이  
  - 비용 부담 없이 반복 테스트 가능


---

### 5-3. 레포지토리 구조 및 CI/CD 전략

| 레포지토리 | 역할 | CI/CD 도구 | 배포 방식 |
|------------|------|-------------|-------------|
| frontend | Next.js | GitHub Actions | Docker build → GHCR → EC2 |
| backend | Spring Boot | GitHub Actions | Docker build → GHCR → EC2 |
| ai | FastAPI | GitHub Actions | Docker 이미지 푸시 → GCP VM |
| infra | IaC/배포 구성 | 수동 또는 자동화 스크립트 | docker-compose.yml 기반 관리 |

---

### 5-4. 환경별 선택적 활성화 전략

| 환경 | 용도 | 활성화 시점 | 관리 방식 |
|-------|-------|----------------|----------------|
| Development | 개발자 테스트 환경 | 개발 중 | 개발 완료 시 비활성화하여 리소스 회수 |
| Stage | QA/사용자 검증 환경 | 개발 완료 후 | Development 비활성화 후 Stage 활성화 |
| Production | 실제 서비스 운영 환경 | 상시 운영 | Stage 검증 후 배포 진행 |

---

### 선택적 활성화 전략을 선택한 이유

**비용 효율성**  
- 개발, 스테이징, 운영 환경을 동시에 유지하지 않아 비용 최소화  
- 필요 시점에만 자원을 사용해 클라우드 비용 절감

**리소스 효율성**  
- 사용하지 않는 자원의 회수를 통해 GPU 등 고비용 리소스에 집중  
- 리소스 운영 효율 극대화

**운영 단순화**  
- 동시에 관리할 환경 수를 줄여 운영 복잡도 감소  
- 보안 패치 및 모니터링 범위 축소

**환경 간 완전한 분리**  
- 개발/테스트 환경 간 간섭 방지  
- 테스트 환경의 불필요한 네트워크 트래픽 차단


## **6. 컨테이너 보안 및 최적화 전략**

### 6-1. 컨테이너 보안 강화 방안

| 영역 | 적용 방안 | 도구/기술 |
|------|----------|----------|
| 이미지 보안 | - 최소 기본 이미지 사용<br>- 취약점 스캔 자동화<br>- 신뢰할 수 있는 이미지만 사용 | - Docker Slim<br>- Grype<br>- ECR/Artifact Registry 스캔 |
| 런타임 보안 | - 비루트 사용자로 실행<br>- 읽기 전용 파일시스템<br>- 필요한 기능만 허용 | - SecurityContext 설정<br>- AppArmor 프로필<br>- 불변 컨테이너 |
| 네트워크 보안 | - 서비스 간 통신 암호화<br>- 최소 권한 네트워크 정책<br>- 외부 노출 최소화 | - TLS 적용<br>- 보안 그룹 제한<br>- 내부 서비스 메시 |
| 비밀 관리 | - 하드코딩된 비밀 제거<br>- 클라우드 비밀 관리 서비스 활용<br>- 동적 비밀 주입 | - AWS Secrets Manager<br>- GCP Secret Manager<br>- 환경 변수 주입 |

## **7. 모니터링 및 로깅 전략**

### 7-1. 컨테이너 모니터링 구성

| 모니터링 영역 | 도구/서비스 | 핵심 지표 |
|------------|------------|---------|
| 컨테이너 상태 | Prometheus + Grafana, GCP Cloud Monitoring | CPU/메모리 사용률, 컨테이너 상태, 재시작 횟수 |
| 애플리케이션 성능 | Prometheus + Grafana | 응답 시간, 처리량, 오류율, 사용자 세션 |
| AI 모델 추론 | Custom Metrics, GCP AI Platform | 추론 지연 시간, GPU 활용도, 정확도 변화 |
| 인프라 상태 | CloudWatch, Cloud Monitoring | 네트워크 트래픽, 디스크 I/O, 가용성 |

### 7-2. 중앙화된 로깅 시스템

클라우드 간 일관된 중앙 집중화 로깅:

```mermaid
graph TD
    A[애플리케이션 로그] --> B[Promtail]
    C[컨테이너 로그] --> B
    D[인프라 로그] --> B
    B --> E[Loki
    E --> F[Grafana]
```

주요 로그 수집 및 분석 요소:
- **수집 에이전트**: Promtail (컨테이너 최적화)
- **저장 및 검색**: Loki
- **시각화**: Grafana
- **알림**: AlertManager + Discord 연동

### 7-3. 알림 및 인시던트 대응 체계

| 알림 유형 | 조건 | 대응 절차 |
|----------|-----|----------|
| 심각 (Critical) | - 서비스 중단<br>- 5xx 에러 급증<br>- 보안 침해 감지 | 즉시 알림, 온콜 담당자 자동 호출, 롤백 고려 |
| 경고 (Warning) | - 응답 시간 임계치 초과<br>- 리소스 사용률 85% 이상<br>- 배포 실패 | 근무 시간 내 알림, 분석 후 대응 |
| 정보 (Info) | - 배포 성공<br>- 일일 성능 보고서<br>- 모델 버전 변경 | 일상적 모니터링, 정기 검토 |

### 멀티 클라우드 모니터링 통합

1. **통합 가시성**: 
   - 단일 대시보드에서 양쪽 클라우드 환경의 상태 확인 가능
   - 서비스 종단간 성능 관측 및 병목 현상 식별 용이

2. **일관된 알림 체계**: 
   - 클라우드 제공자에 관계없이 통일된 알림 기준 적용
   - 단일 채널(디스코드)로 알림 통합으로 대응 지연 방지

3. **상관 관계 분석**: 
   - 클라우드 간 연계된 문제의 근본 원인 파악 가능
   - 예: "AWS 백엔드 지연이 GCP AI 서비스 타임아웃에 미치는 영향" 등

4. **비용 최적화 분석**: 
   - 환경 간 리소스 사용 패턴 비교 분석을 통한 최적화 기회 발견
   - 전체 시스템 관점의 비용 효율성 평가 가능

## **8. 실행 계획 및 마이그레이션 전략**

### 8-1. 기존 환경에서 컨테이너 환경으로의 마이그레이션 전략

1. **단계적 서비스 전환**:
   - 우선순위 낮은 서비스부터 컨테이너화
   - 성공적 검증 후 핵심 서비스 전환

2. **병렬 운영 기간**:
   - 기존 VM 환경과 컨테이너 환경 병행 운영
   - 점진적 트래픽 전환으로 위험 분산

3. **데이터 일관성 유지**:
   - RDS는 그대로 유지하며 연결 문자열만 변경
   - 데이터 손실 없는 마이그레이션 보장

4. **롤백 계획**:
   - 각 마이그레이션 단계별 롤백 시나리오 문서화
   - 문제 발생 시 즉시 기존 환경으로 복귀 가능한 구조 유지

### 8-2. 위험 요소 및 대응 방안

| 위험 요소 | 영향도 | 발생 가능성 | 완화 전략 |
|----------|-------|------------|----------|
| 컨테이너 성능 이슈 | 높음 | 중간 | - 철저한 성능 테스트<br>- 리소스 제한 최적화<br>- 튜닝 가이드라인 수립 |
| 멀티 클라우드 통신 장애 | 높음 | 낮음 | - 서비스 분리로 부분 기능 유지<br>- 대체 통신 경로 구성<br>- 통신 상태 모니터링 강화 |
| 데이터 일관성 문제 | 높음 | 낮음 | - 트랜잭션 경계 명확화<br>- 일관성 검증 테스트<br>- 백업 및 복구 계획 |
| 팀 기술 격차 | 중간 | 높음 | - Docker/클라우드 교육 강화<br>- 단계적 복잡성 도입<br>- 외부 전문가 지원 |

## **9. 비용 분석**

### 9-1. 예상 월별 클라우드 비용

| 항목 | AWS 비용 | GCP 비용 | 총액 |
|------|---------|---------|------|
| 컴퓨팅 (EC2, GCE) | $180 | $120 | $300 |
| 데이터베이스 (RDS) | $120 | - | $120 |
| 네트워킹 | $50 | $30 | $80 |
| 스토리지 | $40 | $60 | $100 |
| 기타 서비스 | $30 | $20 | $50 |
| **월 예상 총액** | **$420** | **$230** | **$650** |

### 9-2. 비용 및 성능 고려사항

#### 실제 개발/운영 중 **비용 절감**을 위해 변경 가능한 구성

- **NAT Gateway → NAT Instance**  
  트래픽 규모가 작을 경우, 고정 요금이 발생하는 NAT Gateway 대신 NAT 인스턴스를 활용하여 비용 절감

#### **성능/안정성 확보**를 위해 변경 가능한 구성

- **Self-hosted Docker → Cloud Run / RDS**  
  자체 호스팅된 컨테이너 기반 서비스가 운영 관리 및 확장성에 한계가 있을 경우  
  → Cloud Run, RDS 등 관리형 서비스로 전환하여 확장성 및 안정성 확보
