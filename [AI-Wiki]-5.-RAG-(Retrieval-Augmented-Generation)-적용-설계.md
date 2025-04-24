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
import numpy as np
from model.utils import pytorch_cos_sim
from data.dataloader import convert_to_tensor, example_model_setting


def main():
    model_ckpt = './output/nli_checkpoint.pt'
    model, transform, device = example_model_setting(model_ckpt)

    # Corpus with example sentences
    corpus = ['한 남자가 음식을 먹는다.',
              '한 남자가 빵 한 조각을 먹는다.',
              '그 여자가 아이를 돌본다.',
              '한 남자가 말을 탄다.',
              '한 여자가 바이올린을 연주한다.',
              '두 남자가 수레를 숲 속으로 밀었다.',
              '한 남자가 담으로 싸인 땅에서 백마를 타고 있다.',
              '원숭이 한 마리가 드럼을 연주한다.',
              '치타 한 마리가 먹이 뒤에서 달리고 있다.']

    inputs_corpus = convert_to_tensor(corpus, transform)

    corpus_embeddings = model.encode(inputs_corpus, device)

    # Query sentences:
    queries = ['한 남자가 파스타를 먹는다.',
               '고릴라 의상을 입은 누군가가 드럼을 연주하고 있다.',
               '치타가 들판을 가로 질러 먹이를 쫓는다.']

    # Find the closest 5 sentences of the corpus for each query sentence based on cosine similarity
    top_k = 5
    for query in queries:
        query_embedding = model.encode(convert_to_tensor([query], transform), device)
        cos_scores = pytorch_cos_sim(query_embedding, corpus_embeddings)[0]
        cos_scores = cos_scores.cpu().detach().numpy()

        top_results = np.argpartition(-cos_scores, range(top_k))[0:top_k]

        print("\n\n======================\n\n")
        print("Query:", query)
        print("\nTop 5 most similar sentences in corpus:")

        for idx in top_results[0:top_k]:
            print(corpus[idx].strip(), "(Score: %.4f)" % (cos_scores[idx]))


```

```
Query: 한 남자가 파스타를 먹는다.

Top 5 most similar sentences in corpus:
한 남자가 음식을 먹는다. (Score: 0.6146)
한 남자가 빵 한 조각을 먹는다. (Score: 0.4922)
한 남자가 말을 탄다. (Score: 0.0797)
한 남자가 담으로 싸인 땅에서 백마를 타고 있다. (Score: 0.0183)
한 여자가 바이올린을 연주한다. (Score: 0.0041)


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


