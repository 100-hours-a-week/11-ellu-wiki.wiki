# 프로젝트 이름 AI Wiki
### 서비스 바로가기
[AI Repository](https://github.com/100-hours-a-week/11-ellu-ai)
<br />
## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [모델 아키텍처](#모델-아키텍처)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |
<br />


<br />

## 모델 아키텍처
> 모델 구조 다이어그램 또는 설명 작성


### API 명세



### 모델 추론 성능
<html>
<body>
<!--StartFragment--><h2>모델 추론 성능 최적화 보고서</h2>
<hr>
<h3>1.  개요 (Why)</h3>
<ul>
<li><strong>서비스 개요 및 현재 모델 사용 방식</strong></li>
</ul>
<blockquote>
<p>본 서비스는 LLM에 Vector DB를 연결하여 RAG 방식을 구현하고 있으며, Vector DB는 전문 지식 DB 로 구성되어 있습니다.</p>
<p>사용자의 회의록이나 스크럼 데이터를 입력받아, Wiki 및 전문 지식을 참고해 개인화된 <code>할 일 목록(To-do list)</code>과 상세 일정을 생성합니다..</p>
</blockquote>
<ul>
<li><strong>추론 지연 및 자원 소모 문제점</strong></li>
</ul>
<blockquote>
<p>복잡한 추론은 아니기 때문에 대형 모델은 불필요하며, 한국어 지원이 필수입니다. 회의록을 분석하고 DB를 탐색한 뒤 상세 일정을 구성하는 과정에서 추론 지연이 발생할 수 있습니다. DB 구축 및 조회 비용 또한 리소스에 부담을 줍니다.</p>
</blockquote>
<ul>
<li><strong>최적화 필요성 및 기대 효과</strong></li>
</ul>
<blockquote>
<p>빠르고 정확한 일정 생성을 위해 추론 속도를 개선해야 하는데 전문성 있는 답변을 유지하면서도 더 많은 요청을 동시에 처리할 수 있는 구조로 개선해야 합니다. 결과적으로 사용자 UX 향상 및 인프라 비용 절감이 기대됩니다.</p>
</blockquote>
<hr>
<h3>2. 📊 기존 모델 성능 분석 (Before)</h3>

모델명 | 평균 추론 시간 | GPU/CPU 사용률 | 메모리 사용량
-- | -- | -- | --
Gemma 3 4b | 약 4~5초 | (측정 필요) | (측정 필요)
Kanana 2b | 약 6초 | (측정 필요) | (측정 필요)
EXAONE 10.8b | 최대 1분 이상 | (측정 필요) | (측정 필요)
Gemma 2 10b | 약 10초 | (측정 필요) | (측정 필요)
Qwen |   |   |  
DeepSeek |   |   |  


<!-- notionvc: 4e6fbed3-1921-4339-9a1e-b21da01b8f51 --><!--EndFragment-->
</body>
</html>


<!-- notionvc: 22b4a2ea-192d-444f-80e1-d053d59dffad --><!--EndFragment-->
</body>
</html>

### 2. 모델 버전 관리
> MLflow, DVC 등을 통한 모델 버전 관리 방법 설명
<br />

## 코드 품질 관리 도구
