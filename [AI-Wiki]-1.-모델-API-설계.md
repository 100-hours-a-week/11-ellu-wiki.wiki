# 1. 모델 API 설계
## 1. 엔드포인트 목록 및 기능
<h3 data-start="203" data-end="226" class=""><code data-start="210" data-end="226">POST /ai/notes</code></h3>
<ul data-start="228" data-end="467">
<li data-start="228" data-end="322" class="">
<p data-start="230" data-end="322" class=""><strong data-start="230" data-end="239">기능 설명</strong><br data-start="239" data-end="242">
사용자가 업로드한 <strong data-start="254" data-end="261">회의록</strong>과 <strong data-start="263" data-end="273">사용자 정보</strong>를 바탕으로 LLM 모델이 회의 내용을 분석하고, 주요 <strong data-start="304" data-end="314">키워드 목록</strong>을 생성합니다.</p>
</li>
<li data-start="324" data-end="467" class="">
<p data-start="326" data-end="335" class=""><strong data-start="326" data-end="335">세부 내용</strong></p>
<ul data-start="338" data-end="467">
<li data-start="338" data-end="376" class="">
<p data-start="340" data-end="376" class=""><strong data-start="340" data-end="348">입력 값</strong>: 회의록 텍스트, 닉네임, 포지션, 프로젝트 ID</p>
</li>
<li data-start="379" data-end="417" class="">
<p data-start="381" data-end="417" class=""><strong data-start="381" data-end="389">출력 값</strong>: 추출된 <code data-start="395" data-end="405">keywords</code>와 <code data-start="407" data-end="417">position</code></p>
</li>
<li data-start="420" data-end="440" class="">
<p data-start="422" data-end="440" class=""><strong data-start="422" data-end="430">성공 시</strong>: <code data-start="432" data-end="440">200 OK</code></p>
</li>
<li data-start="443" data-end="467" class="">
<p data-start="445" data-end="467" class=""><strong data-start="445" data-end="453">오류 시</strong>: <code data-start="455" data-end="460">400</code>, <code data-start="462" data-end="467">500</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="469" data-end="472" class="">
<h3 data-start="474" data-end="503" class=""><code data-start="481" data-end="503">POST /ai/notes/tasks</code></h3>
<ul data-start="505" data-end="741">
<li data-start="505" data-end="589" class="">
<p data-start="507" data-end="589" class=""><strong data-start="507" data-end="516">기능 설명</strong><br data-start="516" data-end="519">
이전 단계에서 생성된 <strong data-start="533" data-end="540">키워드</strong>와 <strong data-start="542" data-end="549">포지션</strong>을 기반으로, 해당 키워드에 대한 <strong data-start="568" data-end="581">상세 태스크 목록</strong>을 생성합니다.</p>
</li>
<li data-start="591" data-end="741" class="">
<p data-start="593" data-end="602" class=""><strong data-start="593" data-end="602">세부 내용</strong></p>
<ul data-start="605" data-end="741">
<li data-start="605" data-end="639" class="">
<p data-start="607" data-end="639" class=""><strong data-start="607" data-end="615">입력 값</strong>: <code data-start="617" data-end="627">keywords</code>, <code data-start="629" data-end="639">position</code></p>
</li>
<li data-start="642" data-end="691" class="">
<p data-start="644" data-end="691" class=""><strong data-start="644" data-end="652">출력 값</strong>: <code data-start="654" data-end="666">task_title</code>, <code data-start="668" data-end="676">detail</code>로 구성된 상세 태스크 목록</p>
</li>
<li data-start="694" data-end="714" class="">
<p data-start="696" data-end="714" class=""><strong data-start="696" data-end="704">성공 시</strong>: <code data-start="706" data-end="714">200 OK</code></p>
</li>
<li data-start="717" data-end="741" class="">
<p data-start="719" data-end="741" class=""><strong data-start="719" data-end="727">오류 시</strong>: <code data-start="729" data-end="734">400</code>, <code data-start="736" data-end="741">500</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="743" data-end="746" class="">

## 2. API 입력 및 출력 형식 명세서

### 1)  `POST /ai/notes`

### Request Body

```json
{
  "meeting_note": "회의록 내용...",
  "nickname": "닉네임",
  "project_id": 1,
  "position": "BE"
}
```

| 필드명 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| meeting_note | string | 필수 | 회의록 텍스트 전반 (예: 스크럼 회의 내용) |
| nickname | string | 필수 | 유저 혹은 임시 식별자 |
| project_id | int | 필수 | 프로젝트나 문서를 식별하기 위한 ID |
| position | string | 필수 | 유저의 포지션 |

### Response (성공, 200 예시)

```json
{
  "message": "recommendations_created",
  "keywords": ["API 문서 작성", "시스템 테스트"],
  "position": "BE"
}
```

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| message | string | 응답 메시지 |
| keywords | array | 모델이 추출한 주요 키워드 배열 |
| position | array | 유저의 포지션 |

- **400 응답 예시**

```json
{
  "message": "invalid_request",
  "data": null
}
```

- **500 응답 예시**

```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 2)  `POST /ai/notes/tasks`

### Request Body

```json
{
  "keywords": ["API 문서 작성", "시스템 테스트"],
  "position": "BE"
}
```

| 필드명 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| keywords | array | 필수 | 추출된 키워드 목록 (이전 `/ai/notes` 단계에서 받은 키워드) |
| position | array | 필수 | 유저의 포지션 |

### Response (성공, 200 예시)

```json
{
  "message": "detailed_tasks_created",
  "data": [
    {
      "task_title": "API 문서 작성",
      "detail": [
        "API 엔드포인트 설계",
        "Swagger 문서 작성",
        "예시 응답 추가"
      ]
    },
    {
      "task_title": "시스템 테스트",
      "detail": [
        "백엔드 테스트 케이스 작성",
        "통합 테스트 자동화 구성"
      ]
    }
  ]
}
```

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| message | string | 응답 메시지  |
| data | array | 생성된 상세 태스크 목록 |
| data[x].task_title | string | 태스크 제목 |
| data[x].detail | array | 구체적으로 진행해야 할 세부 작업 리스트 |

- **400 응답 예시**

```json
{
  "message": "invalid_request",
  "data": null
}
```

- **500 응답 예시**

```json
{
  "message": "internal_server_error",
  "data": null
}
```
<hr data-start="2489" data-end="2492" class="">
<h2 data-start="2494" data-end="2513" class="">3. 전체 구조 및 연동 흐름</h2>
<h3 data-start="2515" data-end="2528" class="">🔄 전체 플로우</h3>
<ol data-start="2530" data-end="2721">
<li data-start="2530" data-end="2565" class="">
<p data-start="2533" data-end="2565" class="">사용자가 프론트에서 회의록 업로드 (<code data-start="2553" data-end="2564">/ai/notes</code>)</p>
</li>
<li data-start="2566" data-end="2601" class="">
<p data-start="2569" data-end="2601" class="">백엔드 → 모델 API: 회의록 전달 및 키워드 추출 요청</p>
</li>
<li data-start="2602" data-end="2616" class="">
<p data-start="2605" data-end="2616" class="">키워드 수신 후 저장</p>
</li>
<li data-start="2617" data-end="2673" class="">
<p data-start="2620" data-end="2673" class="">백엔드 → 모델 API: 키워드를 바탕으로 상세 태스크 요청 (<code data-start="2655" data-end="2672">/ai/notes/tasks</code>)</p>
</li>
<li data-start="2674" data-end="2694" class="">
<p data-start="2677" data-end="2694" class="">상세 태스크 결과 수신 및 저장</p>
</li>
<li data-start="2695" data-end="2721" class="">
<p data-start="2698" data-end="2721" class="">프론트엔드에서 캘린더/태스크로 시각화 제공</p>
</li>
</ol>
<hr data-start="2976" data-end="2979" class="">
<h3 data-start="2981" data-end="2992" class="">✅ 기대 효과</h3>
<ul data-start="2994" data-end="3139">
<li data-start="2994" data-end="3067" class="">
<p data-start="2996" data-end="3012" class=""><strong data-start="2996" data-end="3012">확장성 / 유연성 확보</strong></p>
<ul data-start="3015" data-end="3067">
<li data-start="3015" data-end="3041" class="">
<p data-start="3017" data-end="3041" class="">LLM 모델만 업데이트하면 새로운 분석 가능</p>
</li>
<li data-start="3044" data-end="3067" class="">
<p data-start="3046" data-end="3067" class="">마이크로서비스 기반이라 장애 격리 가능</p>
</li>
</ul>
</li>
<li data-start="3068" data-end="3139" class="">
<p data-start="3070" data-end="3087" class=""><strong data-start="3070" data-end="3087">역할 분리 및 협업 효율</strong></p>
<ul data-start="3090" data-end="3139">
<li data-start="3090" data-end="3114" class="">
<p data-start="3092" data-end="3114" class="">백엔드 ↔ AI 팀 간 명확한 인터페이스</p>
</li>
<li data-start="3117" data-end="3139" class="">
<p data-start="3119" data-end="3139" class="">API 기반 통신으로 책임 구분 가능</p>
</li>
</ul>
</li>
</ul>
<hr data-start="3141" data-end="3144" class="">

## 4. API 호출 예시와 응답

### 1)  `/ai/notes` 호출 예시

**Request**

```json
POST /ai/notes HTTP/1.1
Content-Type: application/json

{
  "meeting_note": "user1: 백엔드 API 문서 작성 및 검토, 시스템 테스트, user2: LLM 모델 서칭, 성능 비교...",
  "nickname": "user1",
  "project_id": 1,
  "position": "BE"
}
```

**Response (200 OK)**

```json
{
  "message": "recommendations_created",
  "data": {
    "keywords": ["API 문서 작성 및 검토", "시스템 테스트"],
    "domains": "BE"
  }
}
```

### 2)  `/ai/notes/tasks` 호출 예시

**Request**

```json
POST /ai/notes/tasks HTTP/1.1
Content-Type: application/json

{
  "keywords": ["API 문서 작성 및 검토", "시스템 테스트"],
  "position": "BE"
}
```

**Response (200 OK)**

```json
{
  "message": "detailed_tasks_created",
  "data": [
    {
      "task_title": "API 문서 작성 및 검토",
      "detail": [
        "API 엔드포인트 설계",
        "Swagger 문서 작성",
        "예시 응답 추가"
      ]
    },
    {
      "task_title": "시스템 테스트 일정 계획",
      "detail": [
        "백엔드 테스트 케이스 작성",
        "통합 테스트 자동화 구성"
      ]
    }
  ]
}
```