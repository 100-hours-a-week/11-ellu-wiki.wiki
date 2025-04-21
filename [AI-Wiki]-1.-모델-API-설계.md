## 1. 엔드포인트 목록 및 기능

### 1)  `POST /ai/projects/wiki`

- 기능 설명
    
    사용자가 업로드한 **wiki 정보** 수신
    
- 세부 내용
    - 입력 값: wiki 텍스트, `project_id`
    - 출력 값: “wiki_saved” 응답 메세지
    - **성공 시**: `200` 응답 메세지
    - **오류 시**: `400`(입력값 오류), `500`(서버 내부 오류)

### 2)  `POST /ai/notes`

- **기능 설명**
    
    사용자가 업로드한 **회의록(meeting_note)과 사용자의** 정보를 바탕으로, LLM 모델이 회의록을 요약하여 추천 태스크 목록의 기초 정보 생성
    
- **세부 내용**
    - **입력 값**: 회의록 텍스트, `nickname`, `position`, `project_id`
    - **출력 값**: LLM 모델이 추출한 키워드 배열(`keywords`), 포지션(`position`) 등을 포함한 요약 정보 생성
    - **성공 시**: `200` 추출된 키워드와 포지션 정보 반환
    - **오류 시**: `400`(입력값 오류), `500`(서버 내부 오류)

### 3)  `POST /ai/notes/tasks`

- **기능 설명**
    
    추출된 키워드를 기반으로 AI 모델에게 상세 태스크 생성 비동기 요청
    → 태스크가 하나씩 완성될 때마다 `callback_url` 로 push 하도록 지시
    
- **세부 내용**
    - **입력 값**: `project_id`, `keywords` 배열,  `position`, `callback_url`
    - **출력 값**: “detailed_task_started” 응답 메세지
    - **성공 시**: `200` 응답 메세지 반환
    - **오류 시**: `400`(입력값 오류), `500`(서버 내부 오류)

### 4)  `POST /api/v1/task-stream/{project_id}`

- 기능설명
    
    세부 태스크가 한 건 완료될 때마나 AI서버가 백엔드에 push
    
- 세부 내용
    - **입력 값**: `sequence`, `project_id`, `task_titile`, `detail` 배열, `idempotency_key`
    - **출력 값**: “detailed_task_created” 응답 메세지
    - **성공 시**: `200` 응답 메세지 반환
    - **오류 시**: `400`(입력값 오류), `500`(서버 내부 오류)

---

## 2. API 입력 및 출력 형식 명세서

### 1)  `POST /ai/projects/wiki`

### Request Body

```json
{
	"wiki": "프로젝트명 Looper 프로젝트 개요--, 개발 동기---",
	"project_id": "1"
}
```

| 필드명 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| wiki | String | 필수 | 사용자가 입력한 wiki 내용 |
| project_id | Int | 필수 | 프로젝트 아이디 |

### Response (성공, 200 예시)

```json
{
    "message" : "wiki_saved",
    "data" : null
}
```

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| message | String | 저장 완료 시스템 메세지 |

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

### 2)  `POST /ai/notes`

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
  "message": "keywords_created",
  "keywords": [
    "API 문서 작성", 
    "시스템 테스트"
  ],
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

### 3)  `POST /ai/notes/tasks`

### Request Body

```json
{ 
    "project_id": "1", 
    "keywords": [ 
      "API 문서 작성", 
      "시스템 테스트" 
    ], 
    "position": "BE", 
    "callback_url": "https://backend.looper.com/api/v1/task-stream/{project_id}" 
}
```

| 필드명 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| project_id | Int | 필수 | 프로젝트 아이디 |
| keywords | array | 필수 | 추출된 키워드 목록 (이전 `/ai/notes` 단계에서 받은 키워드) |
| position | array | 필수 | 유저의 포지션 |
| callback_url | String | 필수 | AI서버에서 Backend서버로 push하기 위한 콜벡 url 주소 |

### Response (성공, 200 예시)

```json
{ 
    "message": "detailed_task_started", 
    "data": null
}
```

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| message | string | 응답 메시지  |
| data | String | API 호출에 대한 결과 정보 |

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

### 4)  `POST /api/v1/task-stream/{project_id}`

### Request Body

```json
{
    "sequence": 1, 
    "project_id": "1", 
    "task_title": "API 문서 작성", 
    "detail": [ 
      "API 엔드포인트 설계", 
      "Swagger 문서 작성", 
      "예시 응답 추가" 
    ], 
    "idempotency_key": "{project_id}-1" 
}
```

| 필드명 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| sequence | Int | 선택 | 순서 보존용(Backend에서 순서 정렬) |
| project_id | Int | 필수 | 프로젝트 아이디 |
| task_title | String | 필수 | `keywords`로 받은 주 테스크 |
| detail | Array | 필수 | 생성된 세부 테스크 목록 |
| idempotency_key | Int | 선택 | 중복 삽입 방지 |

### Response (성공, 200 예시)

```json
{ 
    "message": "detailed_task_created", 
    "data": null
}
```

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| message | string | 응답 메시지  |
| data | String | API 호출에 대한 결과 정보 |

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

## 3. 서비스 전체 구조에서의 역할과 연동 관계

1. 사용자가 프론트엔드를 통해 프로젝트 생성 시 프로젝트의 정보가 담긴 **위키(wiki)** 입력 → 백엔드가 해당 내용을 `ai/projects/wiki` 엔드포인트로 프로젝트 아이디와 함께 전송 → AI서버에서 **위키 요약을 수행하고 VDB에 저장**
2. 사용자가 프론트엔드를 통해 **스크럼 회의(meeting_note)** 입력 → 백엔드가 해당 내용을 `/ai/notes` 엔드포인트로 사용자 닉네임, 포지션, 프로젝트 아이디와 함께 전송 → 모델 API는 **텍스트 분석**을 수행하고, 주요 **키워드를 추출**한 뒤 백엔드에 응답 → 백엔드는 받은 키워드를 저장
3. 상세 태스크를 생성을 위해, 백엔드는 `/ai/notes/tasks` 엔드포인트로 추출된 키워드, 프로젝트 아이디, 포지션, 콜백 URL과 함께 비동기 요청 → AI는 키워드별 세부 태스크 한 건 생성  `/api/v1/task-stream/{project_id}` 엔드포인트로 개별 push 진행
4. 백엔드는  태스크 수신 즉시 DB에 저장 및 캘린더와 연동하여 최종 일정을 자동으로 생성하고, 프론트엔드에서 시각화하여 제공

### 기대 효과

- **확장성·유연성 제고**
    - **모델 API**만 업데이트하면 새로운 분석 모델 적용 가능(예: 다양한 언어 지원, 더 정교한 우선순위 산정)
    - 백엔드 또는 모델에 장애가 생겨도 각각 독립적으로 대응 가능(마이크로서비스 아키텍처)
- **협업 구조 강화**
    - 모델 팀은 모델 로직과 배포 파이프라인에 집중할 수 있고, 백엔드 팀은 API 호출과 비즈니스 로직 구현에 전념할 수 있음
    - **명확한 계약(API 스펙)** 아래서 팀 간 소통 비용을 줄이고, 결과적으로 개발 속도를 높임

---

## 4. API 호출 예시와 응답

### 1)  `Post /ai/projects/wiki` 호출 예시

**Request**

```json
POST /ai/projects/wiki HTTP/1.1
Content-Type: application/json

{
	"wiki": "프로젝트명 Looper 프로젝트 개요--, 개발 동기---",
	"project_id": "1"
}
```

**Response (200 OK)**

```json
{
    "message" : "wiki_saved",
    "data" : null
}
```

### 2)  `Post /ai/notes` 호출 예시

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
    "position": "BE"
  }
}
```

### 3)  `Post /ai/notes/tasks` 호출 예시

**Request**

```json
POST /ai/notes/tasks HTTP/1.1\
Host: model.looper.com
Content-Type: application/json

{ 
    "project_id": "1", 
    "keywords": [ 
      "API 문서 작성", 
      "시스템 테스트" 
    ], 
    "position": "BE", 
    "callback_url": "https://backend.looper.com/api/v1/task-stream/{project_id}" 
}
```

**Response (200 OK)**

```json
{ 
    "message": "detailed_task_started", 
    "data": null
}
```

### 4)  `POST /api/v1/task-stream/{project_id}` 호출 예시

**Request**

```json
POST /api/v1/task-stream/{project_id} HTTP/1.1
Host: backend.looper.com
Content-Type: application/json
X-Signature: sha256=8d7c1c0f… //본문 위변조 방지
Idempotency-Key: {project_id}-1 //동일 메세지 중복 방지

{
    "sequence": 1, 
    "project_id": "1", 
    "task_title": "API 문서 작성", 
    "detail": [ 
      "API 엔드포인트 설계", 
      "Swagger 문서 작성", 
      "예시 응답 추가" 
    ], 
    "idempotency_key": "{project_id}-1" 
}
```

**Response (200 OK)**

```json
{ 
    "message": "detailed_task_created", 
    "data": null
}
```