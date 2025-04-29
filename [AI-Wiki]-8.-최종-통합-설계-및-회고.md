# 1. 최종 통합된 서비스 아키텍처 다이어그램 및 설명
<img width="909" alt="루퍼_전체구조" src="https://github.com/user-attachments/assets/6e33eab4-646c-4243-bc9a-8d4619017e22" />


<h2 data-start="109" data-end="124" class="">1. 인프라 구성 개요</h2>
<ul data-start="126" data-end="317">
<li data-start="126" data-end="201" class="">
<p data-start="128" data-end="201" class=""><strong data-start="128" data-end="140">AWS 클라우드</strong>를 기반으로 <strong data-start="147" data-end="168">Development/Stage</strong> 환경과 <strong data-start="173" data-end="187">Production</strong> 환경을 각각 독립 구성.</p>
</li>
<li data-start="202" data-end="317" class="">
<p data-start="204" data-end="317" class="">**GCP (Google Cloud Platform)**는 대용량 LLM 처리 (LangChain + Fine-tuned LLM) 및 pgvector 기반 벡터 DB를 위한 별도 클라우드 인프라를 구성.</p>
</li>
</ul>
<hr data-start="319" data-end="322" class="">
<h2 data-start="324" data-end="341" class="">2. 세부 구성 요소 설명</h2>
<h3 data-start="343" data-end="385" class="">[AWS - Development/Stage / Production]</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
구성 요소 | 설명
-- | --
VPC (Virtual Private Cloud) | 개발/운영 환경 각각 별도 VPC 분리.
Public Subnet | ALB(Elastic Load Balancer), OpenVPN 서버 배치.
Private Subnet | Application 서버 (Next.js + Spring Boot) 및 Database 서버(PostgreSQL) 배치.
ALB (Elastic Load Balancer) | Public 트래픽을 각 서버로 로드밸런싱.
Auto Scaling Group | Next.js, Spring Boot 서버를 오토스케일링 관리.
PostgreSQL | 개발/운영 모두 독립된 데이터베이스 사용.Production은 Primary/Replica 복제 구조 채택.
OpenVPN Access Server | Private Subnet 접근을 위한 VPN 서버 구성.
TGW (Transit Gateway) Route Table | 개발/운영/외부 인터넷 연결을 모두 통합 관리.
Security Group | 네트워크 접근 제어 (ALB, EC2, Database 각각 별도 규칙).
Monitoring | AWS CloudWatch 및 EKS, ArgoCD, Github Actions 기반 모니터링 및 배포 연동.

</div></div>


# 2. 프로젝트 수행에 대한 회고 및 평가

| 이름        | 역할 및 기여 | 기획 과정에서 느낀 점 | 팀 소통 노력 | 초기 갈등/혼란 해결 | 기획 단계에서 느낀 부족함 |
|-------------|--------------|----------------------|--------------|--------------------|---------------------------|
| Tira Kim    | LangChain, LangGraph 기반 AI 파이프라인 설계<br>AI 모델 API 설계 및 성능 최적화 기획<br>AI, BE, FE, 클라우드 간 일정 조율 | 설계의 중요성 체감<br>빠른 코딩보다 플로우 설계 선행 필요성 느낌 | 다이어그램을 활용한 의견 조율 | - | 사용자 경험(UX) 관점에서 매력 설계 부족 |
| Holly Kim   | 기획/기술 스택 결정<br>역할 분배, 구조 설계 주도 (스프린트 1, 2) | - | - | - | - |
| Rina Kim    | 모델 API 설계<br>LangChain, LangGraph, RAG 구조 설계<br>요약 LLM/상세 LLM 구조 모듈화 | 기획-개발 연결 설계의 중요성 체감<br>명확한 서비스 구조 정의 중요성 인식 | 매일 미팅으로 기능 구조 구체화 및 피드백 교환 | - | 풀스택·클라우드 분야 이해 부족 |
| Shai        | 프론트엔드 아키텍처/스택 결정<br>화면 설계 주도, API 설계 보조 | 설계를 통한 유사개발 경험<br>설계의 중요성 인식 | 회의 조율 및 역할 분배 노력 | - | 화면 설계 디테일(유효성 처리 등) 부족 |
| Ian Lee     | LangChain, LangGraph, RAG 구조 기술 조사<br>RAG 기반 아키텍처 설계 주도<br>Task 추출/상세 생성 LLM 설계 | 초기에 명확한 기획이 복잡도 감소에 중요<br>구체적 기능-기술 연결 경험 | 상대방 우선순위 이해 노력<br>회의 결정사항 요약 및 공유 | RAG 도입 여부 논쟁 → 절충안 도출<br>회의 내용 요약 공유로 혼란 최소화 | RAG 완전 이해 부족<br>설명 시 시각적 표현 필요성 인식 |


# 3. 앞으로의 개선 제안 및 계획 

### 1. 추가 구현 기능

- **STT(Speech-to-Text) 기반 음성 회의록 기능 추가 + 화자 분리 기능 통합**
    - 사용자가 음성 파일(mp3, wav 등)을 업로드하면 자동으로 회의 내용을 텍스트로 변환하고, 이를 요약 및 실행 가능한 테스크로 정리한다. 이때 단순 텍스트 변환을 넘어, **화자(Speaker) 구분까지 지원**하여, 누가 어떤 발언을 했는지 구분된 회의록을 생성한다.
    - **기대 효과:**
        - 음성 기반 회의 기록 자동화 → 비정형 회의나 온라인 미팅에서도 사용 가능
        - 발언자별(Task Owner)로 업무를 배분할 수 있어, **더 정확한 Task 분배 및 추적**이 가능해짐
        - 기업용 B2B 확장성(회의록 작성 대행, 회의 요약 서비스 등) 확보
- **사용자 맞춤형 테스크 추천 기능**
    - 사용자의 과거 테스크 이력, 작업 선호도, 일 처리 패턴 등을 분석하여 **개인화된 테스크 추천** 서비스를 구현한다.
    - **추진 방향:**
        - 사용자별 프로필 벡터(embedding) 구축
        - "비슷한 과거 작업 → 추천 작업" 흐름을 학습하는 모델 설계
        - 예시: "과거에 데이터 분석 업무를 선호했던 사용자에게 데이터 관련 Task 우선 추천"
    - **기대 효과:**
        - 사용자 맞춤형 경험 제공 → 재사용률(리텐션) 증가
        - 단순 Task 생성이 아닌 "실행 중심 일정 관리"에 한층 가까운 서비스로 발전

### 2. 최적화 및 고도화 방향

- **LLM 모델 최적화**
    - 현재 시스템에 사용 중인 모델의 파라미터 수와 추론 속도를 분석하여, **INT8 양자화**나 **LoRA 기반 경량 Fine-tuning** 기법 적용을 검토한다.
    - 목적: 시스템 응답 속도 향상, GPU 리소스 절감 → 더 많은 동시 요청 처리 가능
- **RAG(Retrieval-Augmented Generation) 개선**
    - 벡터DB 검색의 정확도를 높이기 위해 **Hybrid Search** (벡터 검색 + 키워드 기반 BM25 병합) 방식을 적용해 Top-K 검색 품질을 향상시킨다.
    - 프로젝트/위키 정보 업데이트 시 자동 재임베딩 파이프라인 구축하여 데이터 일관성 유지
- **LangChain/Graph 구조 최적화**
    - 체인 노드 간 데이터 전달 방식(메모리 공유/컨텍스트 캐시)을 최적화하여 end-to-end 처리 시간을 단축
    - 복수 회의록 또는 멀티프로젝트 환경에서 동시에 RAG 검색이 가능한 **멀티컨텍스트 지원** 검토
---


# 4. 최종 종합 결론: 팀의 AI 모델 서빙 아키텍처 타당성 및 적절성 평가

---

## 1. 모듈화된 AI 추론 파이프라인으로 복잡성 관리와 유지보수성 확보

- Task 분리 → RAG 검색 → ToDo 생성까지의 AI 추론 플로우를 3개 주요 FastAPI 모듈로 분리했다.
- LangGraph 기반 Task 추출, LangChain 기반 역할 맞춤형 ToDo 생성, Embedding 기반 벡터 검색을 각각 독립 운영하여 복잡한 추론 흐름을 구획화하고 병렬 개발과 유지보수를 용이하게 했다.
- 추후 LLM 교체, Embedding 모델 업그레이드 등 변화가 생겨도 타 모듈에 영향을 주지 않고 독립적으로 개선 가능하다.

>  **결론:** 추론 흐름 복잡성과 기능 진화를 고려한 구조로 설계됐다.

---

## 2. LangGraph 및 LangChain 기반 멀티스텝 체인 도입으로 AI 응답 품질 극대화

- 단순 모델 호출이 아닌 회의록 분석 → 문맥 기반 검색 → 역할 기반 세부 항목 생성이라는 다단계 추론 체인을 구성했다.
- 사용자의 현재 프로젝트 맥락과 역할에 최적화된 맞춤형 ToDo를 자동 생성할 수 있다.
- 외부 knowledge source(RAG 기반 wiki 검색)와 연동하여 최신 정보 반영과 문맥 적합성도 강화했다.

>  **결론:** 단순화된 AI가 아닌, 서비스 목적에 최적화된 지능형 추론을 실현했다.

---

## 3. GKE + Cloud Run 이중 인프라 전략으로 비용 효율성과 확장성 동시 확보

- GPU 리소스가 필요한 모델 서빙은 GCP 기반(GKE/Cloud Run)으로 분산하여, AWS 메인 인프라와 분리함으로써 비용 최적화와 서비스 이중화를 달성했다.
- 초기 개발/테스트는 Cloud Run을 활용하고, 안정화 후에는 GKE 클러스터로 이관하는 점진적 확장 전략을 세웠다.
- GPU 리소스 오토스케일링 적용으로 부하 변화에 따라 유연한 확장이 가능하다.

>  **결론:** 서비스 성장 단계에 맞춘 현실적이고 탄력적인 인프라 구성을 설계했다.

---

## 4. 철저한 모니터링 및 신뢰성 확보 체계 구축

- Prometheus + Grafana + Loki를 통해 모델 추론 시간, GPU 사용량, 오류율 등 핵심 지표를 실시간 모니터링할 수 있도록 구성했다.
- 장애 조기 감지, 자원 과다 사용 경고, 성능 튜닝 포인트를 확보할 수 있다.
- 모델 서버의 독립 배포 및 인그레스 트래픽 제어로 서비스 장애 격리 및 빠른 롤백이 가능하다.

>  **결론:** 서비스 신뢰성과 운영 효율성을 뒷받침하는 체계를 사전에 구축했다.

---

## 5. RAG 기반 개인화 추론으로 서비스 차별성 강화

- 사용자의 진행 중인 프로젝트 Wiki 문서, 역할, 현재 스프린트 흐름을 반영하여 "현재 내가 해야 할 세부 일정"을 추천하는 개인화된 AI 비서를 구현했다.
- KoSimCSE 기반 벡터화 및 Cosine Similarity 검색으로 한국어 문맥에 최적화된 정확한 문서 검색이 가능하다.

>  **결론:** 일반적 요약 AI와 차별화된, 개인 맞춤형 생산성 향상 서비스를 지향하고 있다.

---
