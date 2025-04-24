# 3. 서비스 아키텍처 모듈화


![Looper_설계_4](https://github.com/user-attachments/assets/b48f7872-122d-45c0-b321-72112f4ac76e)


<h3>각 모듈 설명</h3>
<hr>
<h3>FastAPI – 회의록 기반 Task 분리 모듈 (LangGraph 기반)</h3>
<ul>
<li><strong>책임</strong>: 사용자의 회의록 입력으로부터 주요 Task들을 추출하는 기능</li>
<li><strong>기능</strong>
<ul>
<li><code>/ai/notes</code> 엔드포인트에서 회의록 텍스트 수신 및 RDB에 저장</li>
<li>LangGraph를 활용해 회의 내용을 분석하고 역할 기반 Task 분리</li>
</ul>
</li>
<li><strong>분리 이유</strong>: LLM 기반 추론은 연산 자원이 크며, 독립적인 로직 흐름이 필요하므로 Task 추출 로직을 비즈니스 로직과 분리하여 유지보수성과 안정성 확보</li>
</ul>
<hr>
<h3>FastAPI – 역할 기반 맞춤형 ToDo 생성 모듈 (LangChain + RAG 기반)</h3>
<ul>
<li><strong>책임</strong>: 추출된 Task에 대해 사용자의 역할 및 프로젝트 문맥을 반영하여 상세 ToDo 항목을 생성</li>
<li><strong>기능</strong>
<ul>
<li><code>/ai/notes/tasks</code> 엔드포인트에서 Task 리스트 수신</li>
<li>LangChain + Tavily 기반 RAG 검색을 통해 관련 wiki 문서를 참조</li>
<li>Prompt Template 및 LLM을 활용하여 각 Task에 대한 세부 ToDo 생성</li>
</ul>
</li>
<li><strong>분리 이유</strong>: RAG 기반 문서 검색 및 역할 맞춤 생성은 추론 흐름과 구조가 완전히 다르며, 검색 최적화 및 성능 튜닝이 필요하므로 Task 추출 모듈과 분리 설계</li>
</ul>
<hr>
<h3>Embedding → VDB 모듈 (전문가 wiki 기반 문서 검색)</h3>
<ul>
<li><strong>책임</strong>: wiki 입력 문서를 벡터화하여 RAG 검색을 위한 기반 DB 구성</li>
<li><strong>기능</strong>
<ul>
<li><code>/ai/projects/wiki</code> 엔드포인트를 통해 프로젝트 wiki 수신</li>
<li>Embedding 모델을 통해 wiki 내용을 벡터화</li>
<li>벡터 DB(VDB)에 저장되어 LangChain Retriever에서 유사 문서 검색에 활용</li>
</ul>
</li>
<li><strong>분리 이유</strong>: 벡터화는 사전 처리 과정이며, 실시간 추론과는 별개로 동작하므로 ToDo 생성 모듈과 분리하여 효율적인 캐싱 및 저장 구조 유지</li>
</ul>
<hr>
<h3>모듈 간 인터페이스 설계</h3>

인터페이스 | Method | Endpoint | 요청 예시 | 반환 예시
-- | -- | -- | -- | --
회의록 → Task 추출 | POST | /ai/notes | { "meeting_note": "회의 내용 텍스트" } | { "tasks": ["Task1", "Task2", "Task3"] }
Task 리스트 → ToDo 생성 | POST | /ai/notes/tasks | { "tasks": ["API 작성", "DB 설계"], "position": "FE" } | { "todos": ["Swagger 구조 정의", "ERD 설계 정리"] }
프로젝트 wiki 등록 | POST | /ai/projects/wiki | { "project_id": 3, "wiki": "프로젝트 개요 및 기술 스택" } | { "message": "embedding_success" }


<hr>
<h3>모듈화로 기대되는 효과 및 장점</h3>
<ul>
<li><strong>병렬 개발 용이</strong>: Task 추출, ToDo 생성, Embedding 흐름이 분리되어 개발 충돌 없이 각 기능을 독립적으로 개발 가능</li>
<li><strong>AI 모델 교체 용이</strong>: LangGraph 또는 LangChain 기반 추론 모델 교체 시 다른 모듈에 영향을 주지 않음</li>
<li><strong>성능 및 리소스 분리 최적화</strong>: 추론 로직과 검색 로직을 분리하여 리소스 할당을 효율적으로 조절할 수 있음 (예: LLM 추론만 GPU 서버로 분리 배포)</li>
<li><strong>서비스 안정성 향상</strong>: 각 모듈을 FastAPI + Docker로 분리하여 장애 전파 최소화 및 롤백 대응 가능</li>
</ul>
<hr>
<h3>요약</h3>
<ul>
<li>회의록 → Task 분리 → wiki 기반 RAG 검색 → 역할 맞춤형 ToDo 생성까지의 전체 AI 파이프라인을 **3개 주요 모듈(Task 추출, ToDo 생성, Embedding)**로 분리</li>
<li>각 모듈은 FastAPI로 구성되며, Docker 기반으로 완전 분리 배포 가능</li>
<li>이 구조는 팀 단위 병렬 작업, 추론 최적화, 서비스 유지보수의 모든 측면에서 유리한 <strong>모듈형 아키텍처 사례</strong>임</li>
</ul>
<!-- notionvc: 6ccc3dc7-e6fd-4430-bd4f-b3ec9b1ef192 -->
