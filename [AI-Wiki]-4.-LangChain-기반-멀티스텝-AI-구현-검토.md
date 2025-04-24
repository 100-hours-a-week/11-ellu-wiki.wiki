**제출 항목:**

- LangChain이나 유사 프레임워크를 활용하여 설계한 AI 추론 흐름도 (체인의 각 단계와 작동 방식 설명).
- 체인 내에서 사용된 도구나 외부 리소스(예: 위키백과 검색, 계산기 API 등)가 있다면 무엇을 어떻게 활용했는지 명시.
- 실제 구현한 코드의 일부 (프롬프트 구성 또는 LangChain 체인 정의 부분 등) 또는 의사코드.
- 서비스를 위해 멀티스텝 체인을 도입한 경우, **그에 따른 장점** (예: 답변 정확도 향상, 복잡한 작업 자동화 등)과 **서비스 기능과의 연관성**에 대한 설명.
- 체인을 도입하지 않기로 한 경우, **현재 단일 단계 모델 호출로도 서비스 요구를 충족할 수 있는 근거**와, 향후 필요 시 어떻게 확장할 수 있을지에 대한 언급.
***


# 도입 배경
Looper는 회의록에서 실제 수행 가능한 ToDo를 자동 생성하는 AI 기반 서비스이다. 단일 모델 호출로 처리하기에는 다음과 같은 복잡한 추론 흐름이 요구된다:
- 회의록 종류 판별 (일반 vs wiki)
- 각 분기에 따라 요약 방식 결정
- 개인 맞춤형 역할 기반 Task 추출
- wiki 문서 기반 유사 Task 매핑
- 외부 API(Tavily 등)를 통한 정제된 응답 생성

이처럼 분기, 순차 추론, 외부 툴 연동이 필요한 구조에서는 LangGraph 및 LangChain 기반 체인 설계가 필수적이다.

# LangChain을 활용하여 설계한 AI추론 흐름도
(체인의 각 단계와 작동 방식 설명)
## 1. Langraph기반 요약 체인
### 목적: 회의록 분류 및 요약 방식 분기
### 설계 구조: 

```mermaid
graph TD
    A["__start__"] --> B[classify_node]
    B -->|is_wiki| C["LLM(wiki 요약)"]
    B -->|is_meeting_note| D["LLM(회의록 요약)"]
    C --> E[__end__]
    D --> f[__end__]
```
- `classify_node`: 회의록에 "wiki" 언급 여부 확인
- `is_wiki`일 경우: wiki요약 수행 -> **VectorDB에 저장**
- `is_meeting_note`일 경우: 회의 요약 및 task 생성

**해당 과정은 분기 기반 처리에 적합한 LangGraph로 구현됨 (시각적으로 `_start_ -> classify_node -> 요약` 흐름**

## 2. LangChain기반 개인화 task 추론 체인
### 목적: 
### 설계 구조: 
```mermaid
flowchart TD
    A[Start] --> B{입력 task분석 + 
wiki를 통한 흐름파악}
    B --> C[LangChain + Tavily 
-> 유사 문서 검색]
    C --> D[wiki 내용 바탕 상세 Task 작성]
    D --> E[정확한 답변]

    E -->|No| C
    E --> F[End]

```
- `task분석 + wiki 흐름 파악`: 입력된 task 텍스트를 분석하여 wiki기반 맥락 확인 
- `LangChain + Tavily`: 
    - LangChain을 통해 벡터 기반 유사 문서 검색
    - **Tavily** API로 외부 검색 수행
- `wiki 바탕 task 상세 작성`: 검색된 유사 문서를 기반으로 Task를 세부적으로 작성
- `정확한 답변` 판단: 생성된 응답이 충분한지 검증

# 체인 내에서 사용된 도구나 외부 리소스를 어떻게 활용했는지 명시.

|    구성요소    |    활용 방식     | 
|------------|------------|
| **LangGraph** | 상태 기반 분기 처리 (`회의록 종류 -> 요약 분기`) |
| **LangChain** | 연속 추론, 프롬프트 기반 응답 생성, 외부 API 연결 |
| **pgVector(VectorDB)** | wiki 관련 문서 저장 |
| **Tavily API** | wiki 기반 문서 내용 검색 |
| **PromptTemplate + OutputParser** | Task를 JSON 형식으로 정제 |



# 실제 구현한 코드의 일부 
(프롬프트 구성 또는 LangChain 체인 정의 부분 등) 또는 의사코드.


### PromptTemplate + OutputParse
```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM, pipeline
from langchain.prompts import PromptTemplate
from langchain.output_parsers import ResponseSchema, StructuredOutputParser
from langchain.llms import HuggingFacePipeline

hf_pipeline = pipeline("text-generation", model=model, tokenizer=tokenizer, device=0, max_new_tokens=256, return_full_text=False)

llm = HuggingFacePipeline(pipeline=hf_pipeline)

# 프롬프트 템플릿 정의
prompt = PromptTemplate(
    template="""
다음 문장을 읽고 아래 JSON 형식처럼 상세 작업 항목을 만들어줘.

문장: {input}

JSON 예시 형식:
{{"task_title": "...", "detail": ["작업1", "작업2", "작업3"]}}
""",
    input_variables=["input"]
)

# parser 정의
parser = StructuredOutputParser.from_response_schemas([
    ResponseSchema(name="task_title", description="작업의 제목 "),
    ResponseSchema(name="detail", description="작업에 포함된 세부 단계 리스트형태로 예: ['API 엔드포인트 설계', 'Swagger 문서 작성']")
])

chain = prompt | llm | parser

```

### Tavily API 
```python 
### task_input을 be로부터 받아온 상태
from langchain.tools.tavily_search import TavilySearchResults
# tavily api 정의
search = TavilySearchResults(k=3)

# retriever 설정
retriever = vectorstore.as_retriever(search_type="similarity", k=3)
wiki_context = retriever.invoke("task_input")

# prompt 구성
prompt = PromptTemplate(
    input_variables=["task_input", "wiki_context"],
    template="""
할 일(task_input)을 읽고,
wiki_context를 참고해서 더 구체적이고 단계적인 투두 리스트를 만들어줘.

할 일:
{task_input}

참고 문서(wiki 기반):
{wiki_context}

형식은 아래처럼:
- task_title: ...
- detail: ["1단계 작업", "2단계 작업", ...]
"""
)

# output parser
parser =  ... (중략)

# LLM rapper 
llm = ...(중략)

chain = {
    "task_input": RunnablePassthrough(),
    "wiki_context": lambda x: retriever.invoke(x["task_input"])
} | prompt | llm | parser


result = chain.invoke({"task_input": "API 문서 작성하고 테스트코드 만들기"})

``` 

### pgVector(VectorDB) 
```
pip install pgvector psycopg2-binary sqlalchemy langchain
```

```sql
-- pgvector 확장 설치
CREATE EXTENSION IF NOT EXISTS vector;

-- 벡터 테이블 생성 예시
CREATE TABLE wiki_embeddings (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding VECTOR(N)  -- 임베딩 차원 N
);
```

이후 검색
```python 
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})
docs = retriever.get_relevant_documents("Swagger 기반으로 API 작성 어떻게 하죠?")
print([doc.page_content for doc in docs])
```


# 멀티스텝 체인을 도입함에 따른 **장점**과 **서비스 기능과의 연관성**에 대한 설명.
(예: 답변 정확도 향상, 복잡한 작업 자동화 등)