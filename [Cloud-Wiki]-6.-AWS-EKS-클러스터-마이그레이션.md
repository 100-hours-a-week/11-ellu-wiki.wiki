# Kubernetes (AWS EKS) 기반 배포 자동화 설계

## 목차

1. [도입 배경 및 필요성 평가](#1-도입-배경-및-필요성-평가)  
2. [클러스터 아키텍처 설계](#2-클러스터-아키텍처-설계)
3. [구성도 및 명세](#3-구성도-및-명세)  
4. [Kubernetes 리소스 명세](#4-kubernetes-리소스-명세)  
5. [배포 및 관리 전략](#5-배포-및-관리-전략)  

---

## 1. 도입 배경 및 필요성 평가

### Kubeadm에서 EKS로의 전환 필요성

현재 Looper 서비스는 Kubeadm으로 구성된 클러스터에서 운영 중이지만, 다음과 같은 한계점이 존재:

- **운영 오버헤드**: 컨트롤 플레인 관리, etcd 백업/복구, 보안 패치, 버전 업그레이드 등 관리 작업에 과도한 리소스 소모
- **고가용성 제약**: 단일 마스터 구성으로 컨트롤 플레인 장애 발생 시 전체 클러스터 가용성 위협
- **확장성 한계**: 급격한 트래픽 증가 시 수동 노드 추가 과정의 복잡성
- **관리형 서비스 부재**: 쿠버네티스 API 버전, 네트워크 정책, 보안 설정 등 최적화된 설정을 유지 필요

### AWS EKS 도입으로 해결 가능한 문제점

1. **컨트롤 플레인 자동 관리**
   - AWS에서 관리하는 고가용성 컨트롤 플레인으로 마스터 노드 관리 부담 제거
   - 자동화된 버전 업그레이드 및 보안 패치 적용

2. **서비스 확장성 향상**
   - 자동 노드 그룹 스케일링을 통한 수요 변화 대응
   - 트래픽 증가 시 HPA를 통한 pod의 오토스케일링 뿐만 아니라 노드의 오토스케일링을 통해서도 신속한 용량 확장 가능

3. **AWS 서비스 통합**
   - IAM 역할 기반 인증, VPC 네트워킹, ELB/ALB 통합 등 AWS 네이티브 서비스 활용
   - EBS, EFS, FSx 등 다양한 스토리지 옵션과의 원활한 통합

4. **운영 안정성 향상**
   - 멀티 AZ 배포를 통한 고가용성 구현
   

5. **고급 네트워킹 및 보안 기능**
   - VPC CNI를 통한 네이티브 AWS 네트워킹 통합
   - AWS WAF, Shield와의 연계를 통한 보안 강화

6. **스토리지 분리**
   - Kubeadm 클러스터에서는 단일 EBS 볼륨에 여러 PV 생성 방식이었으나, EBS CSI 드라이버는 각 PVC마다 독립된 EBS 볼륨 생성
   - 볼륨별 성능 격리로 I/O 경합 방지
   - 볼륨별 독립적인 스냅샷 및 백업 지원
   - 워크로드별 최적화된 볼륨 타입 및 성능 구성 가능
   - 동적 볼륨 프로비저닝 및 확장 자동화

마이크로서비스 아키텍처로 전환하면서 서비스 구성요소가 증가하고, 더 복잡한 배포 시나리오가 필요해진 상황에서 관리형 Kubernetes 서비스인 EKS로의 전환은 본 서비스의 개발팀이 인프라 관리보다 비즈니스 로직과 서비스 개선에 집중할 수 있게 할 수 있음

## 2. 클러스터 아키텍처 설계

### EKS 클러스터 구성

#### 클러스터 기본 구성
- **리전**: ap-northeast-2 (서울)
- **Kubernetes 버전**: 1.32
- **컨트롤 플레인**: AWS 관리형
- **VPC 구성**: 프라이빗 서브넷 3개 (2개 AZ × [퍼블릭, 프라이빗])
- **네트워크 모델**: AWS VPC CNI
- **보안 그룹**: EKS 클러스터용, 노드그룹용, 인그레스용 별도 구성

>그 외 인스턴스 타입 및 워크로드는 kubeadm 클러스터와 동일

https://github.com/100-hours-a-week/11-ellu-wiki/wiki/%5BCloud-Wiki%5D-5.-k8s-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0-(kubeadm)-%EC%84%A4%EA%B3%84

## 3. 구성도 및 명세

### 네트워크 흐름

1. 사용자 요청은 AWS WAF를 통해 필터링 된 후 ALB로 라우팅
2. ALB는 AWS Load Balancer Controller에 의해 관리되는 Ingress 리소스를 통해 적절한 서비스로 요청 전달
3. 서비스는 파드로 트래픽 분산
4. 마이크로서비스 간 통신은 서비스를 통해 관리
5. 외부 의존성(RDS, GCP 등)은 별도 보안 그룹 및 Transit Gateway를 통해 연결

graph LR
    User((사용자)) --> WAF[AWS WAF]
    WAF --> ALB[AWS ALB]
    ALB --> IC[Ingress Controller]
    
    subgraph "EKS Cluster"
        IC --> FES[Frontend Service]
        IC --> BES[Backend Service]
        IC --> AIS[AI Model Service]
        
        FES --> FEP[Frontend Pods]
        BES --> BEP[Backend Pods]
        AIS --> AIP[AI Model Pods]
        
        BEP --> AIP
    end
    
    subgraph "External Dependencies"
        BEP --> SG1[보안 그룹] --> RDS[(AWS RDS)]
        AIP --> SG2[보안 그룹] --> TGW[Transit Gateway] --> GCP[GCP Services]
    end
    
    style EKS Cluster fill:#f5f5f5,stroke:#333,stroke-width:1px
    style External Dependencies fill:#f0f0ff,stroke:#333,stroke-width:1px

### 최종 아키텍처
