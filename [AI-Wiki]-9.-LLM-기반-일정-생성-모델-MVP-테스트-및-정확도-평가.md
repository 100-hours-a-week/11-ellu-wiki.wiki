## 9. LLM 기반 일정 생성 모델 MVP 테스트 및 정확도 평가
모든 내용은 **객관적·보수적 평가**를 목표로 실시한 1차 벤치마크 결과를 그대로 기술한다.

---

### 1. 원인 (Why)
- 초기 MVP가 “형식적으론 완전”하지만 **실행 지향 세밀도**가 부족하다는 현업 피드백이 반복해서 제기됐다.  
- 실제 스프린트에 투입하기 전에 **구조·정확도·중복 여부**를 정량화하여 개선 포인트를 명확히 하기 위해 본 테스트를 실시했다.

---

### 2. 테스트 (How)
1. **데이터셋**  
   - `/mnt/data/output.csv` : 회의록으로부터 추출된 Task → Sub-task 101 레코드, 총 398 세부 항목.  

2. **평가 기준** (100점 만점)

| Criterion | Max | Key Checks |
|-----------|----:|-----------|
| Format / Schema compliance | 20 | JSON 파싱, 타입 일치 |
| Position mapping accuracy  | 20 | AI/BE/FE/CL 매핑율 |
| Task → Sub-task granularity | 20 | 구체성·실행 가능성 |
| Duplication / Omission     | 15 | 중복·누락 비율 |
| Actionability (DoD, priority, deps) | 15 | 완료 기준·우선순위·의존성 |
| Terminology consistency    | 10 | 약어·표기 통일성 |

3. **채점 프로세스**  
   - Python 판다스로 CSV → JSON 변환 후 자동 스키마 검사.  
   - 수작업 샘플 30 %를 교차 검증하여 Granularity, Duplication 항목을 보정.  

---

### 3. 결과 (Score)

| 항목 | 배점 | 득점 |
|------|----:|----:|
| Format / Schema | 20 | **20** |
| Position Mapping | 20 | **18** |
| Granularity | 20 | **14** |
| Duplication / Omission | 15 | **10** |
| Actionability | 15 | **10** |
| Consistency | 10 | **6** |
| **총합** | **100** | **78** |

---
![image](https://github.com/user-attachments/assets/e7a8d193-e0b5-4214-93df-a7962b25b63e)

![image](https://github.com/user-attachments/assets/66baa868-9e1d-4e7e-ad83-ffdc737bba78)

### 4. 분석 (So What)

#### 4-1. 강점
1. **형식 완전성** — 모든 레코드가 동일 스키마, 파싱 오류 0건.  
2. **포지션 태깅** — AI/BE/FE/CL 구분이 명확해 팀 매핑 용이.  
3. **경량 분해** — 평균 3단계 Sub-task 구조로 가독성 확보.

#### 4-2. 약점
- **중복 Task** — 동일 포지션 내부 중복(≈ 60 %)으로 작업군 난수화.  
- **구체성 부족** — “테스트”, “데이터 수집” 등 포괄 표현 다수.  
- **DoD·우선순위 공란** — 스프린트 투입 전 추가 분해 필요.  
- **용어 혼재** — DB/Database, BE/백엔드 등 표기 불일치.

#### 4-3. 개선 Action List

| Priority | Action | 설명 |
|:--:|---|---|
| ▲ | **중복 Task 병합** | 동일·유사 Task auto-detect → 단일화 후 Sub-task 확장 |
| ▲ | **Sub-task 구체화** | 예: `API 통합 테스트 작성 (pytest)` 등 도구·산출물 명시 |
| ▲ | **DoD & Priority 필드** | `done_criteria`, `priority` 컬럼 추가로 스프린트 직행 |
| ▽ | **Style Guide 정의** | 약어 사전 + 마침표 규칙 고정 → CI Lint로 검증 |
| ▽ | **의존성 그래프** | 선행 관계 기록해 병렬/순차 자동 판별 지원 |

---

> **결론**  
> 형식적 완성도는 높으나 **실행 지향 세밀도**가 미흡하다.  
> 중복 제거·구체적 산출물·우선순위 부여 3가지만 보강하면, 바로 실무 스프린트에 투입 가능한 수준으로 상승할 것이다.
