# kubeadm 활용한 쿠버네티스 클러스터 설계
## 목차

1. [도입 배경 및 필요성 평가](#1-도입-배경-및-필요성-평가)  
2. [클러스터 아키텍처 설계](#2-클러스터-아키텍처-설계)
3. [구성도 및 명세](#3-클러스터-구성도-및-명세)  
4. [AI 컴포넌트 아키텍쳐 설계](#4-AI-컴포넌트-아키텍쳐-설계)  
5. [설정 예시 및 명령어 정리](#5-설정-예시-및-명령어-정리)  
6. [운영 시나리오 예시 (선택)](#6-운영-시나리오-예시-선택)

---

## 1. 도입 배경 및 필요성 평가

### Docker -> Container Orchestration

현재 Looper 서비스는 VM 기반의 Docker 환경에서 운영중, 마이크로서비스 지향 아키텍처 도입과 함께 트래픽 및 컴포넌트 수 증가하여 확장성, 가용성, 배포 안정성 등에 대한 검토가 필요하다고 판단
특히, 서비스 무중단 배포 및 장애 복구, 자원 효율성 향상에 대한 필요성이 증가하면서 컨테이너 오케스트레이션 도구의 도입이 매우 효과적일 것으로 판단.

### Kubernetes의 필요성

기존 Docker Compose 기반 환경은 단일 호스트 내 자원 관리에 적합하나, 다음과 같은 한계가 존재:

- 노드 확장 시 자동화 및 부하 분산 미지원
- 컨테이너 장애 발생 시 자동 복구 기능 부재
- 무중단 배포(Rolling Update), HPA(수평 자동 확장) 등 고급 기능에 대한 제약
- CI/CD 파이프라인과의 연계에 제약

따라서, 클러스터 수준의 컨테이너 오케스트레이션이 가능한 Kubernetes 환경이 필요하다고 판단.  
- 특히 서비스가 지속적으로 확장하며 기능 추가가 많이 될 것으로 예상
- 구성 요소가 복잡해지고, 각각의 컨테이너가 분산되어 운영되어야 하는 상황
- 중앙집중적인 제어와 무상태 기반의 에플리케이션과 상태 기반의 모니터링/로깅 스택이 모두 배포가 가능한 시스템이 필요

### kubeadm
https://kubernetes.io/docs/reference/setup-tools/kubeadm/

Kubernetes 클러스터 디플로이먼트 툴

 `kubeadm` 선택 이유:

- **직접 제어**: 마스터/워커 노드 구성을 수동으로 제어 가능하여, 클라우드 벤더 종속성 없이 세밀한 커스터마이징 가능
- **표준 구조 준수**: 쿠버네티스 공식 구조를 기반으로 하여 Helm 차트를 활용하여 ArgoCD, Prometheus, Grafana 등 오픈소스 툴 연동에 유리
- **GCP/AWS 멀티클라우드**: AI 추론 모델은 GCP 환경에서 운영을 하지만 에플리케이션 서버는 AWS로 Migration이 필요한 상황, 클라우드 벤더에 종속되지 않고 효율적으로 클러스터를 구성할 수 있음  


## 2. 클러스터 아키텍쳐 설계

### 클라우드 인프라 아키텍쳐

![클러스터 아키텍쳐 다이어그램](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/system-architecture-diagram.png)

**EC2 인스턴스 사양**

| 노드 유형 | 인스턴스 유형 | 수량 | vCPU | 메모리 | 스토리지 | 월 예상 비용 (대당) | 총 예상 비용 |
|-----------|--------------|------|------|--------|----------|-------------------|-------------|
| 컨트롤 플레인 | m7g.large | 1 | 2 | 8 GB | 50 GB (gp3) | $55-65 | $55-65 |
| 워커 노드 | m7g.xlarge | 2 | 4 | 16 GB | 100 GB (gp3) | $110-130 | $220-260 |
| **총 비용** | | 3 | | | | | **$275-325** |

- ArgoCD, 모니터링 스택 등 에플리케이션 관련 파드를 제외하고도 다양한 디프로이먼트들이 상당한 리소스를 소비할 것으로 예상
- ARM 기반 m7g 시리즈 인스턴스를 통해 필요 수준의 비용과 성능 효율성을 모두 충족 
- 고가용성을 위해 2대의 워커노드 구성

### k8s 노드 구성
![클러스터 아키텍쳐 다이어그램](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/k8s-architecture-diagram.png)
| 구성 요소 | 설명 |
|-----------|------|
| Control Plane | API 서버, 컨트롤러 매니저, 스케줄러, etcd 포함 |
| Worker Nodes | 애플리케이션 및 시스템 파드 실행 |
| CNI Plugin | Calico CNI (v.3.29.0) |
| Container Runtime | CRI-O |
| Storage Class | EBS 스토리지|
| External Service | AWS S3 |
| Pod CIDR | 192.168.0.0/16|
| Service CIDR | 10.96.0.0/12(기본값)|

**Calico CNI**

>쿠버네티스 워크로드가 원활하고 안전하게 통신할 수 있게 하는 네트워크 플러그인

- 기본적으로 모든 트래픽을 차잔하고 명시적으로 허용된 통신만 가능하게 하는 제로 트러스트 보안 모델 구현
- 유연한 네트워킹 옵션을 제공해주며 추후 복잡해질 클러스터 내부에서의 트래픽 흐름을 쉽게 제어할 수 있음
- Promethues를 통해 모니터링이 가능하여 네트워크 성능과 보안 정책 효과를 지속적으로 관찰할 수 있음
- 오픈소스, 방대한 유저 베이스 존재, 활발한 커뮤니티 기반으로 관련 자료 및 트러블 슈팅에 용이

참고자료: https://docs.tigera.io/calico/latest/about/

**CRI-O 컨테이너 런타임**
>쿠버네티스 환경을 위해 특별히 설계된 경량의 컨테이너 런타임으로 Runtime, Image Manager, CRI-0 Daemon으로 구성
- runc와 같은 OCI호환 런타임을 사용해 컨테이너 생성, 실행, 종료 등의 라이프사이클 관리
- 파일 I/O 성능, 특히 쓰기 작업에서 containerd보다 성능이 훨씬 높음
- containerd 보다 경량화되어 가볍고 효율적인 아키텍처를 가지고 있음, 클라우드 네이티브 환경을 지향하는 본 프로젝트에 적합하다고 판단

참고자료: https://www.ki-it.com/xml/41154/41154.pdf

## 3. AI 컴포넌트 아키텍쳐 설계

![AI 모델 아키텍쳐 다이어그램](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/model-architecture-diagram.png)

### 프로덕션 환경 (서울 리전)
- **GKE 클러스터 (looper-model-prod)**
  - A 존과 C 존에 각각 GPU 인스턴스 노드 배치
  - 각 노드에는 여러 모델 에플리케이션 서빙 파드(pod) 배포
  - 고가용성을 위한 다중 영역 구성

- **클러스터 구성**:
  - GKE 버전: 1.32 (최신 안정 버전)
  - 리전: asia-northeast3 (서울)
  - 노드 유형: GPU 인스턴스 (NVIDIA L4)
  - 노드 수: AZ 영역당 1-4개 (오토스케일링 설정)

### 개발 환경 (싱가포르 리전)
>현재 GPU 인스턴스를 지원하는 서버리스 서비스는 GCP Cloud Run이 유일, 아직 한국 region은 지원 하지 않아 가장 가까운 싱가폴 region을 사용해야 함

- **Cloud Run (looper-model-dev)**
  - 서버리스 환경에서 모델 서빙
  - Artifact Registry와 연동하여 CI/CD 파이프라인 구축
  - NVIDIA L4 GPU 활용
  - 
- **서비스 구성**:
  - 리전: asia-southeast1 (싱가포르)
  - 메모리: 32GB
  - CPU: 최소 8코어 / CPU 스토틀링 해제
  - GPU: NVIDIA L4
  - 동시성: 4개
  - 오토스케일링: 최소 0 ~ 최대 10 인스턴스
  - 요청 타임아웃 : 150초
  - 사용 하지 않을 경우 인스터스 수 0으로 scale down 가능

### kubeadm 인스턴스 비용

| 노드 유형 | 인스턴스 유형 | 수량 | vCPU | 메모리 | 스토리지 | 월 예상 비용 (대당) | 총 예상 비용 |
|-----------|--------------|------|------|--------|----------|-------------------|-------------|
| 마스터 노드 | n2d-standard-4 | 1 | 4 | 16 GB | 100 GB (pd-ssd) | $125 | $125 |
| GPU 워커 노드 | n2d-standard-8 | 2 | 8 | 32 GB | 100 GB (pd-ssd) | $650 | $1,300 |
| **총 비용** | | 3 | | | | | **$1,425** |

### Cloud Run 비용

| 구성 | 사양 | 사용 패턴 | 비용 요소 | 월 예상 비용 |
|-----|-----|---------|---------|------------|
| Cloud Run 서비스 | 8 vCPU, 32GB 메모리, 1 NVIDIA L4 GPU | 일 2시간 활성 가정, 최대 2개 인스턴스 | vCPU + 메모리 | $80 |
| | | | GPU 비용 | $73 |
| | | 월별 요청 100만 건 | 요청 처리 비용 | $10 |
| **총 비용** | | | | **$163** |

### 모니터링/로깅 인프라
- Grafana: 대시보드 시각화
- Prometheus: 메트릭 수집 및 알림
- Loki Promtail: 각 노드에서 로그 수집 및 저장
- Cloud Revision/Logs: GCP 통합 로깅

### GKE vs Cloud Run 비교

### GKE (Google Kubernetes Engine)

**장점:**
- **세밀한 제어**: 인프라와 배포 구성에 대한 완전한 제어 가능
- **복잡한 아키텍처**: 여러 컴포넌트가 상호작용하는 복잡한 시스템 구성 가능
- **리소스 최적화**: 노드 풀과 파드 배치 전략을 통한 리소스 효율적 사용
- **고급 네트워킹**: 서비스 메시, 인그레스 컨트롤러 등 복잡한 네트워킹 구성
- **스테이트풀 워크로드**: 상태 유지가 필요한 워크로드 지원

**단점:**
- **운영 복잡성**: 클러스터 관리, 업그레이드, 보안 패치 등 운영 오버헤드
- **전문성 요구**: 쿠버네티스 지식 필요
- **초기 설정 시간**: 클러스터 구성과 최적화에 시간 소요
- **최소 비용**: 노드를 항상 실행해야 하므로 최소 비용 발생
- **스케일 제로**: 완전한 스케일 제로 지원 어려움
- **GPU 설정**: GPU 가속화 설정 및 CUDA 설치 등 필요 환경 세팅 필요

### Cloud Run

**장점:**
- **관리 용이성**: 인프라 관리 부담 최소화
- **빠른 배포**: 간단한 설정으로 신속한 배포 가능
- **자동 스케일링**: 트래픽에 따른 자동 확장 및 축소(스케일 제로 포함)
- **비용 효율성**: 사용한 시간에 대해서만 비용 지불 (초 단위)
- **개발자 친화적**: 쉽게 설정 및 배포 가능
- **모니터링**: 기본적인 모니터링 및 로그 확인 서비스 제공 (추가 설정 불필요) 

**단점:**
- **제한된 커스터마이징**: 인프라 및 네트워킹 옵션 제한
- **실행 시간 제한**: 최대 요청 처리 시간 제한 (현재 60분)
- **리소스 제한**: 메모리, CPU에 대한 상한 존재
- **장기 실행 프로세스**: 백그라운드 작업 처리에 덜 적합
- **상태 관리**: 스테이트리스 설계 지향
- **콜드 스타트**: 첫 요청시 콜드 스타트 타임 존재(20~40초) 

### 부하 테스트 시나리오
- **테스트 도구**: k6, Apache JMeter
- **테스트 시나리오**:
  - 점진적 증가: 초당 요청 수를 1에서 1000까지 2분간 증가
  - 일정 부하: 초당 50~100개 요청을 10분간 유지
  - 스파이크 테스트: 갑작스런 트래픽 증가(초당 200개 요청) 후 정상화
  - 장기 실행: 중간 부하(초당 50개 요청)로 1시간 실행
  
### 전략

현재 서비스 계획을 고려할 때, 다음과 같은 전략을 고려중:

1. **개발 및 테스트 환경**: Cloud Run 활용
   - 생산성 향상
   - 빠른 반복 및 테스트 가능
   - 비용 효율적

2. **프로덕션 환경**: GKE, Cloud Run 중 선택

   - 초기 단계에서 Cloud Run을 통해 빠른 배포와 서비스 모니터링 체계 수집, 비용 절감 후 시스템 안정화 단계 지나면 자체 관리가 가능한 쿠버네티스 클러스터로 마이그레이션
   - 계속해서 k8s 기반 클러스터로 Production 환경에서 ai 모델 컴포넌트 배포 및 관리
   - 위 전략 중 팀과 논의 후 선택 필요

## 4. 클러스터 구성도 아키텍처 및 명세

**애플리케이션 네임스페이스 구성요소**

![에플리케이션 구성도 다이어그램](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/k8s_application_workload.png)

| 구성 요소 | 프론트엔드 (Next.js) | 백엔드 (Spring Boot) | 모델 API (FastAPI) |
|-----------|-------------------|-------------------|------------------|
| Namespace | looper-application | looper-application | looper-application |
| Workload Type | Deployment | Deployment | Deployment |
| Service | ✓ | ✓ | ✓ |
| Endpoint | ✓ | ✓ | ✓ |
| EndpointSlice | ✓ | ✓ | ✓ |
| HPA | ✓ | ✓ | ✓ |
| ReplicaSet | ✓ | ✓ | ✓ |
| Pod | Next.js | SpringBoot| FastAPI |
| Replicas| 2 | 2~4 | 2~6 |
| 리소스 요청 (CPU/메모리) | 500m/512Mi | 1000m/1Gi | 1000m/2Gi |
| 리소스 제한 (메모리) | 1Gi | 1.5Gi | 4Gi |

### 모니터링 및 로깅 네임스페이스 구성요소

**모니터링 스택**

![모니티렁 스택 구성도 다이어그램](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/k8s_monitoring_workload.png)

| 구성 요소 | Prometheus | Grafana | Alertmanager |
|-----------|------------|---------|--------------|
| Namespace | looper-monitoring | looper-monitoring | looper-monitoring |
| Workload Type| StatefulSet | Deployment | StatefulSet|
| Service | ✓ | ✓ | ✓ |
| Pod | prometheus-0 | grafana | alertmanager-0 |
| PVC | 15Gi(15일 보존) | 10Gi | 5Gi |
| ConfigMap | - | 대시보드 | - |

**로깅 스택**

![로깅 스택 구성도 다이어그램](https://github.com/100-hours-a-week/11-ellu-wiki/blob/main/images/k8s_logging_workload.png)

| 구성 요소 | Loki Backend | Loki Read | Loki Write | Loki ChunksCache | Loki Gateway | Promtail |
|-----------|-------------|-----------|------------|------------------|--------------|----------|
| Namespace | looper-monitoring | looper-monitoring | looper-monitoring | looper-monitoring | looper-monitoring | looper-monitoring |
| Workload Type | StatefulSet | StatefulSet | StatefulSet | Deployment | Deployment | DaemonSet |
| Service | Loki | Loki | Loki | Loki | Loki Gateway | - |
| Replicas | 2 | 2 | 2 | - | 2 | 노드당 1개 |
| PVC | 10Gi | 10Gi | 10Gi | - | - | - |
| External Storage | S3 버킷 | S3 버킷 | S3 버킷 | - | - | - |
| 리소스 요청 (CPU/메모리) | 100m/128Mi | 100m/128Mi | 100m/128Mi | 200m/512Mi | - | - |
| 리소스 제한 (CPU/메모리) | 500m/512Mi | 500m/512Mi | 500m/512Mi | 500m/1Gi <br> (Chunk Size Limit(1Gi), Memory Limit(512MB))| - | - |

### 데이터 흐름
```mermaid
flowchart LR
    App[애플리케이션 파드] -->|ServiceMonitor| Prom[Prometheus]
    Logs[컨테이너 로그] -->|수집| PT[Promtail]
    PT -->|푸시 API| Loki[Loki]
    Loki -->|장기 저장| S3[S3 버킷]
    Prom -->|메트릭 데이터| Graf[Grafana]
    Loki -->|로그 데이터| Graf
    Prom -->|알림 규칙| AM[Alertmanager]
    AM -->|웹훅| Discord[Discord]
```

| 소스 | 대상 | 설명 |
|------|------|------|
| 애플리케이션 Pods | Prometheus | ServiceMonitor를 통한 메트릭 수집 |
| 컨테이너 로그 | Promtail | 노드에서 실행 중인 모든 컨테이너의 로그 수집 |
| Promtail | Loki | 수집된 로그를 Loki로 전송 (푸시 API) |
| Loki | S3 버킷 | 장기 로그 저장 |
| Prometheus | Alertmanager | 알림 규칙에 따른 알림 전송 |
| Alertmanager | Discord | Web Hook를 통한 알림 전송 |
| Prometheus | Grafana | 메트릭 데이터 시각화 |
| Loki | Grafana | 로그 데이터 쿼리 및 시각화 |

### ArgoCD 네임스페이스 구성요소
| 구성 요소                      | ArgoCD Server | ArgoCD Repo Server | ArgoCD Application Controller | ArgoCD Redis | ArgoCD Dex Server | ArgoCD ApplicationSet Controller | ArgoCD Notifications Controller |
|-------------------------------|---------------|---------------------|-------------------------------|--------------|-------------------|----------------------------------|---------------------------------|
| Namespace                     | argocd        | argocd              | argocd                        | argocd       | argocd            | argocd                           | argocd                          |
| Workload Type                 | Deployment    | Deployment          | StatefulSet                   | Deployment   | Deployment        | Deployment                        | Deployment                      |
| Service                       | ✓             | ✓                   | ✓                             | ✓            | ✓                 | ✓                                | ✓                               |
| Pod                           | argocd-server | argocd-repo-server  | argocd-application-controller-0 | argocd-redis | argocd-dex-server | argocd-applicationset-controller | argocd-notifications-controller |
| Networking                    | UI(443), gRPC(8080) | 내부망(8081, 8084) | 내부망(8082)                  | 내부망(6379) | 내부망(5556, 5557) | 내부망(7000, 8080)                | 내부망(9001)                    |

## 5. 설정 예시 및 명령어 정리

### A. Kubeadm, Helm, EBS CSI Driver 설치
**모든 EC2 노드 공통 사전 준비 스크립트**

```bash
#!/bin/bash
# 최신 버전의 kubectl 다운로드
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
# kubectl 체크섬 파일 다운로드
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"


echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

# kubectl 설치
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# kubectl 실행 권한 부여 및 경로 이동
chmod +x kubectl
mkdir -p ~/.local/bin
mv ./kubectl ~/.local/bin/kubectl

kubectl version --client

# swap 비활성화
sudo swapoff -a

# 부팅 시 로드할 모듈 설정 파일(.conf) 생성
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# 모듈 즉시 로드
sudo modprobe overlay
sudo modprobe br_netfilter

# 필요한 sysctl 설정값 구성 (재부팅 후에도 유지)
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# sysctl 설정 적용
sudo sysctl --system

## CRI-O 런타임 설치
sudo apt-get update -y
sudo apt-get install -y software-properties-common curl apt-transport-https ca-certificates gpg


sudo curl -fsSL https://pkgs.k8s.io/addons:/cri-o:/prerelease:/main/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] https://pkgs.k8s.io/addons:/cri-o:/prerelease:/main/deb/ /" | sudo tee /etc/apt/sources.list.d/cri-o.list


sudo apt-get update -y
sudo apt-get install -y cri-o

# CRI-O 서비스 활성화 및 시작
sudo systemctl daemon-reload
sudo systemctl enable crio --now
sudo systemctl start crio.service

echo "CRI 런타임이 성공적으로 설치되었습니다"

# Kubernetes 저장소 추가 및 필수 패키지 설치
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list


sudo apt-get update -y
sudo apt-get install -y kubelet="1.32.0-*" kubectl="1.32.0-*" kubeadm="1.32.0-*"
sudo apt-get update -y
sudo apt-get install -y jq

# kubelet 서비스 활성화 및 시작
sudo systemctl enable --now kubelet
sudo systemctl start kubelet
```
**Control Plane 노드 Initialize 스크립트**
```bash
 sudo kubeadm config images pull

 sudo kubeadm init

 mkdir -p "$HOME"/.kube
 sudo cp -i /etc/kubernetes/admin.conf "$HOME"/.kube/config
 sudo chown "$(id -u)":"$(id -g)" "$HOME"/.kube/config

 # Calico 네트워크 플러그인 설치
 kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/calico.yaml
```

**Woker Node Join 토큰 발행**

```bash
 kubeadm token create --print-join-command
```

**Worker Node kubeadm 초기화**
```bash
sudo kubeadm reset pre-flight checks
```

**Woker Node join**
```bash
sudo kubectl join <token>
```

**Helm 설치**
```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

**EBS CSI 드라이버 설치 및 드라이버 생성**
```bash
kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.42"

# 스토리지 클래스 생성
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  encrypted: "true"
allowVolumeExpansion: true
EOF
```

### B. 모니터링 및 로깅 스택 구성
**네임스페이스 생성**
```bash
kubectl create namespace monitoring
```

**Prometheus Helm 리포 추가**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

**Grafana Helm 리포 추가**
```bash
helm repo add grafana https://grafana.github.io/helm-charts
```

```bash
helm repo update
```

**Prometheus Helm 차트 Pull**
```bash
helm pull prometheus-community/kube-prometheus-stack --version $prometheus_operator_version
```
**Grafana(Loki, Promtail) Helm 차트 Pull**
```bash
helm pull grafana/loki --version $loki_version
```
```bash
helm pull grafana/promtail --version $promtail_version
```

**차트 Install**
```bash
helm template monitoring prometheus-community/kube-prometheus-stack \
--namespace monitoring \
--values https://raw.githubusercontent.com/100-hours-a-week/11-ellu-k8s-config/main/prometheus-values.yaml \
--version <pormetheus_operator_version>

helm template loki grafana/loki \
--namespace monitoring \
--values https://raw.githubusercontent.com/100-hours-a-week/11-ellu-k8s-config/main/loki-values.yaml \
--version <loki_version>

helm template promtail grafana/promtail \
--namespace monitoring \
--values https://raw.githubusercontent.com/100-hours-a-week/11-ellu-k8s-config/main/promtail-values.yaml \
--version <promtail_version>
```
### C. argoCD 설치
```bash
kubectl create namespace argocd
```

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### D. Application 배포

```bash
kubectl apply -f https://raw.githubusercontent.com/100-hours-a-week/11-ellu-k8s-config/main/application.yaml
```

### E. k8s-config 리포 트리

```bash
k8s-config/
├── application.yaml
├── monitoring/
│   ├── prometheus-values.yaml
│   ├── loki-values.yaml
│   └── promtail-values.yaml
├── dev/
├── staging/
└── main/
    ├── backend/
    │   ├── deployment.yaml
    │   ├── hpa.yaml
    │   └── service.yaml
    ├── frontend/
    │   ├── deployment.yaml
    │   ├── ingress.yaml
    │   └── service.yaml
    └── model-api/
        ├── deployment.yaml
        ├── hpa.yaml
        └── service.yaml
```