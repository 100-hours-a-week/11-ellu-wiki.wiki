⏺ Tavily 점수 신뢰성이 떨어지는 이유:

1. 키워드 매칭 중심: "Docker optimization 2024" → 제목에 정확히 매칭되면 0.98점
2. SEO 최적화 편향: 검색 엔진 최적화된 블로그 글들이 높은 점수
3. 내용 품질 무관: 실제 기술적 깊이나 정확성과 점수가 비례하지 않음
4. 상대적 점수: 검색 결과 내에서의 상대적 순위일 뿐

예시:
- Medium 블로그: "Docker Performance Optimization" → 0.98점 (하지만 일반적인 내용)
- 전문가 DB: vLLM 공식 성능 리포트 → 0.623점 (하지만 최신 벤치마크 데이터)

반면 공식 문서 기반 문서는:
- 엄격한 임베딩 기반: 의미적 유사성 측정
- 큐레이션된 데이터: 검증된 공식 문서, 논문
- 보수적 점수: 실제 관련성을 더 정확히 반영



⏺ 도커파일 활용하기

```python
A. 숨겨진 관계 발견: # 의미적으로는 거리가 멀지만, 실제로는 자주 함께 사용
"prometheus" + "grafana"  # 모니터링 스택
semantic_similarity: 0.45 (낮음)
docker_cooccurrence: 89% (매우 높음)
→ 실제로는 강한 연결 관계!

B. 잘못된 연결 필터링: # 의미적으로는 비슷하지만, 실제로는 함께 안 쓰임
"React" + "Angular"
semantic_similarity: 0.78 (높음) - 둘 다 "프론트엔드 프레임워크"
docker_cooccurrence: 2% (매우 낮음) - 실제로는 경쟁 관계
→ 연결 강도 낮춤

C. 컨텍스트별 관계: # 같은 기술이라도 사용 컨텍스트에 따라 다른 관계
"Python" in data_science_context → "jupyter", "pandas", "numpy"
"Python" in web_context → "django", "flask", "nginx"
"Python" in ml_context → "tensorflow", "pytorch", "cuda"

# 도커파일을 활용하면 이런 컨텍스트별 패턴을 학습할 수 있음
```




⏺ 도커파일 사용시 얻게되는 관계성
```python
A. 숨겨진 관계 발견: # 의미적으로는 거리가 멀지만, 실제로는 자주 함께 사용
"prometheus" + "grafana"  # 모니터링 스택
semantic_similarity: 0.45 (낮음)
docker_cooccurrence: 89% (매우 높음)
→ 실제로는 강한 연결 관계!

B. 잘못된 연결 필터링: # 의미적으로는 비슷하지만, 실제로는 함께 안 쓰임
"React" + "Angular"
semantic_similarity: 0.78 (높음) - 둘 다 "프론트엔드 프레임워크"
docker_cooccurrence: 2% (매우 낮음) - 실제로는 경쟁 관계
→ 연결 강도 낮춤

C. 컨텍스트별 관계: # 같은 기술이라도 사용 컨텍스트에 따라 다른 관계
"Python" in data_science_context → "jupyter", "pandas", "numpy"
"Python" in web_context → "django", "flask", "nginx"
"Python" in ml_context → "tensorflow", "pytorch", "cuda"

# 도커파일을 활용하면 이런 컨텍스트별 패턴을 학습할 수 있음
```


#### 도커 파일 서치 -> 공식블로그 -> (내용이 없을 시) tavily
```python
  사용자가 "React 배포"를 물어보면:
  - 현재: React 내용만 검색
  - Docker 추가: React → Docker 배포 → Kubernetes 오케스트레이션까지 연쇄 탐색
```

#### 상세 과정

  1. Docker 파일 분석
```
  FROM node:18-alpine
  RUN npm install
  COPY package.json .
  EXPOSE 3000
  CMD ["npm", "start"]
```
  2. 키워드 매칭으로 연결점 찾기
```
  - node + npm → React 기술과 연결
  - EXPOSE 3000 → 웹 서비스 배포와 연결
  - alpine → 경량화/최적화와 연결
```

  3. 기존 DB에서 관련 청크 찾기
```
  - 기존 공식 React 블로그 크롤링에서 "npm build", "배포" 언급 청크들
  - Kubernetes 블로그에서 "컨테이너", "서비스" 언급 청크들
```

  4. 연결 테이블 생성
```
  청크ID | 연결기술 | 연결강도
  abc123 | Docker   | 0.9     (React 배포 청크)
  def456 | Docker   | 0.7     (K8s 서비스 청크)
```
  5. 쿼리 시 활용
```
  사용자: "React 배포 방법"
  → React 청크 검색 + 연결된 Docker 정보 + 연결된 K8s 정보까지 함께 제공
```



## 검색 개선 효과
현재: "React 배포" 검색 → React 내용만 반환
도커파일 추가: React → Docker 배포 → Kubernetes 오케스트레이션까지 연쇄 탐색




⏺ Tavily는 검색 편의성 위주, 전문가 DB는 내용 품질 위주



