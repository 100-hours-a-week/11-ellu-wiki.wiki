# 3. 서비스 아키텍처 모듈화


![Looper_설계_1](https://github.com/user-attachments/assets/25700938-227c-4864-abb0-501546226315)

## 각 모듈 설명
### 1. FastAPI – Task 추출 모듈 (LLM 기반)
<ul data-start="237" data-end="446">
<li data-start="237" data-end="273" class="">
<p data-start="239" data-end="273" class=""><strong data-start="239" data-end="245">책임</strong>: 회의록에서 주요 키워드 및 역할별 할 일을 추출</p>
</li>
<li data-start="274" data-end="375" class="">
<p data-start="276" data-end="285" class=""><strong data-start="276" data-end="285">주요 기능</strong></p>
<ul data-start="288" data-end="375">
<li data-start="288" data-end="320" class="">
<p data-start="290" data-end="320" class=""><code data-start="290" data-end="301">/ai/notes</code> 엔드포인트에서 회의록 텍스트 수신</p>
</li>
<li data-start="323" data-end="355" class="">
<p data-start="325" data-end="355" class="">사전 학습된 LLM을 통해 문장을 분해 및 태스크 분리</p>
</li>
<li data-start="358" data-end="375" class="">
<p data-start="360" data-end="375" class="">추출된 Task 리스트 반환</p>
</li>
</ul>
</li>
<li data-start="377" data-end="446" class="">
<p data-start="379" data-end="388" class=""><strong data-start="379" data-end="388">분리 이유</strong></p>
<ul data-start="391" data-end="446">
<li data-start="391" data-end="446" class="">
<p data-start="393" data-end="446" class="">LLM 추론은 리소스를 많이 사용하므로, 비즈니스 로직과 분리하여 성능 및 유지보수 효율성 향상</p>
</li>
</ul>
</li>
</ul>

### 2. FastAPI – 맞춤형 ToDo 생성 모듈 (LangChain + RAG 기반)
<ul data-start="507" data-end="743">
<li data-start="507" data-end="543" class="">
<p data-start="509" data-end="543" class=""><strong data-start="509" data-end="515">책임</strong>: 추출된 Task에 대해 역할별 맞춤형 작업 제안</p>
</li>
<li data-start="544" data-end="675" class="">
<p data-start="546" data-end="555" class=""><strong data-start="546" data-end="555">주요 기능</strong></p>
<ul data-start="558" data-end="675">
<li data-start="558" data-end="597" class="">
<p data-start="560" data-end="597" class=""><code data-start="560" data-end="576">/ai/notes/task</code> 엔드포인트를 통해 Task 입력 수신</p>
</li>
<li data-start="600" data-end="633" class="">
<p data-start="602" data-end="633" class="">LangChain + 전문가 DB를 통해 관련 문서 검색</p>
</li>
<li data-start="636" data-end="675" class="">
<p data-start="638" data-end="675" class="">Prompt Template + LLM을 통해 맞춤형 ToDo 반환</p>
</li>
</ul>
</li>
<li data-start="677" data-end="743" class="">
<p data-start="679" data-end="688" class=""><strong data-start="679" data-end="688">분리 이유</strong></p>
<ul data-start="691" data-end="743">
<li data-start="691" data-end="743" class="">
<p data-start="693" data-end="743" class="">LangChain, 벡터 검색 로직은 별도의 흐름과 최적화 대상이므로, 독립 모듈화가 필요</p>
</li>
</ul>
</li>
</ul>

### 3. Embedding → VDB (벡터 DB)
<ul data-start="782" data-end="1005">
<li data-start="782" data-end="823" class="">
<p data-start="784" data-end="823" class=""><strong data-start="784" data-end="790">책임</strong>: Wiki 입력 기반 문서를 벡터화하여 검색 가능하게 처리</p>
</li>
<li data-start="824" data-end="940" class="">
<p data-start="826" data-end="835" class=""><strong data-start="826" data-end="835">주요 기능</strong></p>
<ul data-start="838" data-end="940">
<li data-start="838" data-end="863" class="">
<p data-start="840" data-end="863" class="">프로젝트 생성 시 Wiki 입력 정보 등록</p>
</li>
<li data-start="866" data-end="898" class="">
<p data-start="868" data-end="898" class="">Embedding 모델을 통해 벡터화 → VDB에 저장</p>
</li>
<li data-start="901" data-end="940" class="">
<p data-start="903" data-end="940" class="">LangChain의 Retriever를 통해 유사 문서 검색에 활용</p>
</li>
</ul>
</li>
<li data-start="942" data-end="1005" class="">
<p data-start="944" data-end="953" class=""><strong data-start="944" data-end="953">분리 이유</strong></p>
<ul data-start="956" data-end="1005">
<li data-start="956" data-end="1005" class="">
<p data-start="958" data-end="1005" class="">벡터 검색은 LLM, ToDo 생성 로직과 독립된 데이터 흐름 → 별도 관리가 효율적</p>
</li>
</ul>
</li>
</ul>

## 모듈 간 인터페이스 설계

| 인터페이스 명        | Method | Endpoint                                | 요청 예시                                                                 | 응답 예시                                                                 |
|---------------------|--------|-----------------------------------------|---------------------------------------------------------------------------|---------------------------------------------------------------------------|
| 회의록 → Task 분리  | POST   | `/ai/notes`                             | `{ "meeting_note": "회의 내용..." }`                                      | `{ "tasks": ["Task1", "Task2"] }`                                         |
| Task → ToDo 생성    | POST   | `/ai/notes/task`                        | `{ "tasks": ["API 문서 작성"], "role": "FE" }`                            | `{ "todos": ["Swagger 문서 구조 설계", "API 테스트 코드 작성"] }`        |
| 전문가 DB 검색      | GET    | `/ai/experts/search?task=API+문서+작성` | `-`                                                                       | `{ "related_docs": ["FastAPI 문서화 가이드"] }`                          |



</div></div>
<hr data-start="1506" data-end="1509" class="">
<h2 data-start="1511" data-end="1531" class="">모듈화 설계로 기대되는 효과</h2>
<ul data-start="1533" data-end="1813">
<li data-start="1533" data-end="1601" class="">
<p data-start="1535" data-end="1601" class=""><strong data-start="1535" data-end="1547">병렬 개발 가능</strong><br data-start="1547" data-end="1550">
LLM, LangChain, Embedding 모듈 각각 독립적으로 개발 및 테스트 가능</p>
</li>
<li data-start="1603" data-end="1670" class="">
<p data-start="1605" data-end="1670" class=""><strong data-start="1605" data-end="1617">모델 교체 용이</strong><br data-start="1617" data-end="1620">
Prompt 구조 수정 혹은 LLM 교체 시, 다른 기능에 영향 없이 독립적 대응 가능</p>
</li>
<li data-start="1672" data-end="1737" class="">
<p data-start="1674" data-end="1737" class=""><strong data-start="1674" data-end="1695">서비스 안정성 및 유지보수 향상</strong><br data-start="1695" data-end="1698">
특정 모듈 장애 시 전체 시스템에 영향 주지 않도록 격리 운영 가능</p>
</li>
<li data-start="1739" data-end="1813" class="">
<p data-start="1741" data-end="1813" class=""><strong data-start="1741" data-end="1754">성능 최적화 가능</strong><br data-start="1754" data-end="1757">
리소스 사용량에 따라 모듈별 배포 전략 설정 가능 (예: LangChain만 GPU 서버에 할당)</p>
</li>
</ul>
<hr data-start="1815" data-end="1818" class="">
<h2 data-start="1820" data-end="1828" class="">요약</h2>
<ul data-start="1830" data-end="1998">
<li data-start="1830" data-end="1916" class="">
<p data-start="1832" data-end="1872" class="">두 개의 FastAPI를 중심으로 핵심 AI 기능을 <strong data-start="1861" data-end="1872">기능별로 분리</strong></p>
<ul data-start="1875" data-end="1916">
<li data-start="1875" data-end="1891" class="">
<p data-start="1877" data-end="1891" class="">LLM 기반 Task 추출</p>
</li>
<li data-start="1894" data-end="1916" class="">
<p data-start="1896" data-end="1916" class="">LangChain 기반 ToDo 생성</p>
</li>
</ul>
</li>
<li data-start="1917" data-end="1952" class="">
<p data-start="1919" data-end="1952" class="">각 모듈은 완전히 <strong data-start="1929" data-end="1949">독립적으로 배포, 교체, 확장</strong> 가능</p>
</li>
<li data-start="1953" data-end="1998" class="">
<p data-start="1955" data-end="1998" class="">명확한 경계 설정으로 <strong data-start="1967" data-end="1976">협업 효율</strong> 및 <strong data-start="1979" data-end="1990">서비스 확장성</strong>을 동시에 확보</p></li></ul>
