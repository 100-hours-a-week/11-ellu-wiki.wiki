<html>
<body>
<!--StartFragment--><html><head></head><body><p>아래는 마크다운(Markdown) 형식으로 정리한 <strong>RAG 기반 개인화 일정 추천 시스템 설계 문서</strong>입니다. 바로 Notion, Wiki 등에 붙여서 활용 가능합니다.</p>
<hr>
<h1>📌 RAG 기반 개인화 일정 추천 시스템 설계 문서</h1>
<hr>
<h2>1. 🔄 전체 데이터 흐름도</h2>
<pre><code class="language-mermaid">flowchart TD
    A[사용자 질의 입력] --&gt; B[쿼리 임베딩 (KoSimCSE)]
    B --&gt; C[벡터 DB 검색 (Wiki 기반)]
    C --&gt; D[관련 문단 추출]
    D --&gt; E[LLM 프롬프트 구성]
    E --&gt; F[LLM 응답 생성 (GPT 기반)]
    F --&gt; G[사용자에게 응답 전달]
</code></pre>
<hr>
<h2>2. 📚 사용 지식 소스 및 선정 이유</h2>
<h3>✅ 사용 지식 소스 구성</h3>

구성 요소 | 설명
-- | --
문서 원본 | 사용자 개인 Wiki 문서
벡터 DB | Chroma (또는 FAISS, Weaviate)
임베딩 모델 | KoSimCSE-roberta-multitask
검색 방식 | Cosine Similarity 기반 dense vector search
LLM 모델 | GPT-4 또는 GPT-3.5-turbo (OpenAI API 활용)


<h3>✅ 검증 계획</h3>
<ul>
<li>
<p><strong>A/B 테스트</strong> 실시</p>
</li>
<li>
<p>동일한 사용자 질문에 대해 <strong>RAG 적용 전/후 성능 비교</strong></p>
</li>
<li>
<p>평가 지표: 응답 만족도, 정답률, 응답 시간 등</p>
</li>
</ul>
<hr>
<h2>5. 🎯 서비스 목표와의 정합성</h2>
<ul>
<li>
<p>✅ <strong>정확도 향상</strong>: 사용자 문맥에 기반한 응답으로 정보 일치도 상승</p>
</li>
<li>
<p>✅ <strong>개인화 강화</strong>: 진행 상태에 맞춘 응답으로 <strong>실질적 도움 제공</strong></p>
</li>
<li>
<p>✅ <strong>최신 정보 반영</strong>: 지속적으로 업데이트되는 Wiki 내용 기반</p>
</li>
<li>
<p>✅ <strong>업무 도구 추천의 실용성 향상</strong>: 단계별 최적화된 도구 제안 가능</p>
</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>