#  RAG 기반 개인화 일정 추천 시스템 설계 문서

---

## 1.  전체 데이터 흐름도

![RAG (1)](https://github.com/user-attachments/assets/e93a1713-46da-401e-b516-14cfc908592d)


---

## 2.  사용 지식 소스 및 선정 이유

###  사용 지식 소스 구성

| 구성 요소       | 설명                                       |
|----------------|--------------------------------------------|
| 문서 원본      | 사용자 개인 Wiki 문서                      |
| 벡터 DB        | PostgreSQL PGVector            |
| 임베딩 모델    | KoSimCSE-roberta-multitask (임시)       |
| 검색 방식      | Cosine Similarity 기반 dense vector search (임시)|
| LLM 모델       | Gemma3 4B, QWEN2.5 3B |

* KoSimCSE-roberta-multitask : 

한국어 전용 SimCSE 기반으로 **문장 의미 유사도** 표현에 강함
모델 크기(110M)가 작고 추론 속도 빠름
한국어 STS, NLI 데이터로 학습되어 **실제 프로젝트 문장 흐름 파악에 적합**
공개된 오픈소스로 **클라우드 환경에서도 경량화 운영 가능**

* Cosine Similarity 기반 dense vector search : 

**문맥 중심의 의미 검색**에 적합 (질문과 문서 표현이 다르더라도 관련 문장 매칭 가능) 
프로젝트 Wiki의 **문장 흐름이나 상황 맥락을 반영한 검색** 가능
KoSimCSE와의 호환성이 뛰어나며 벡터 DB (Chroma, FAISS 등)에서 쉽게 적용 가능

#### 예시 쿼리

```
# 1. Dense vector 검색 (KoSimCSE)
dense_results = dense_index.search(query_embedding)

# 2. Sparse keyword 검색 (BM25)
sparse_results = bm25_index.search(query_text)

# 3. Score 조합 (예: 0.6 * dense + 0.4 * sparse)
final_results = combine_rankings(dense_results, sparse_results)

```
---

###  검증 계획

- **A/B 테스트** 실시
- 동일한 사용자 질문에 대해 **RAG 적용 전/후 성능 비교**
- 평가 지표: 응답 만족도, 정답률, 응답 시간 등

---

## 5.  서비스 목표와의 정합성

- **정확도 향상**: 사용자 문맥에 기반한 응답으로 정보 일치도 상승
- **개인화 강화**: 진행 상태에 맞춘 응답으로 **실질적 도움 제공**
- **최신 정보 반영**: 지속적으로 업데이트되는 Wiki 내용 기반
- **업무 도구 추천의 실용성 향상**: 단계별 최적화된 도구 제안 가능


