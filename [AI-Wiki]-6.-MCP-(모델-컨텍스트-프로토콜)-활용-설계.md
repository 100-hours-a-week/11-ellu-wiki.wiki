## MCP 활용 방안

### 📁 File System

- 파일 시스템 작업을 위한 MCP(Model Context Protocol)를 구현하는 Node.js 서버
- **주요 기능**  
  - 파일 읽기/쓰기  
  - 디렉토리 생성/나열/삭제  
  - 파일/디렉토리 이동  
  - 파일 검색  
  - 파일 메타데이터 가져오기

**서비스 사용 예시**
- 로컬 컴퓨터에 있는 파일(위키, 회의록 등)을 가져오고 상세 태스크 생성 가능
- 학습을 위한 개인 파일을 가져와서 상세 일정 추천 가능

---

### 🛠 Git, GitHub

- GitHub 저장소를 관리하고 파일 작업과 검색 기능을 활성화하며, 원활한 협업 소프트웨어 개발을 위해 GitHub API와 통합하는 도구
- **주요 기능**  
  - 파일 업데이트 및 푸시를 위한 자동 브랜치 생성  
  - 명확한 메시지를 통한 포괄적인 오류 처리  
  - 작업 중 Git 기록 보존  
  - 배치 파일 작업 지원  
  - 저장소, 이슈 및 사용자 전반에 걸친 고급 검색 기능

**서비스 사용 예시**
- 위키 불러올 때 MCP를 활용하여 사용자가 원하는 부분 불러오기 가능
- 회의록 업로드 시 위키 페이지에 자동 업로드 연동

---

### 📅 Apple Calendar, Google Calendar

- Google 캘린더와 상호 작용하여 이벤트 나열, 회의 생성, 여유 시간대 찾기 등의 기능을 사용
- **주요 기능**  
  - `list_events`: 일정 나열  
  - `create_event`: 일정 생성  
  - `update_event`: 일정 수정  
  - `delete_event`: 일정 삭제  
  - `find_free_time`: 가능한 시간대 찾기

**서비스 사용 예시**
- 사용자가 변경하거나 생성한 태스크를 외부 캘린더와 연동
- 타 캘린더의 기존 일정을 반영하여 Looper 서비스에 연동

---

### ✅ Google Tasks

- Google Tasks와 통합되어 작업 나열, 읽기, 검색, 생성, 업데이트, 삭제 가능
- **주요 기능**  
  - 찾기, 만들기, 삭제, 완료된 작업 지우기

**서비스 사용 예시**
- 생성된 테스크를 Google Tasks와 연동하여 생성
- Google Tasks의 목록을 불러와 Looper 캘린더에 자동 반영

---

### 🧠 Notion

- LLM이 페이지 및 데이터베이스를 검색, 읽기, 생성 및 업데이트하는 표준화된 도구를 통해 Notion 작업 공간과 상호 작용
- **주요 기능**  
  - Notion 작업 공간 검색  
  - 마크다운 콘텐츠로 새 페이지 생성  
  - 페이지 콘텐츠 읽기  
  - 페이지 업데이트  
  - 댓글 추가  
  - 블록 수준 작업(업데이트, 삭제)

**서비스 사용 예시**
- Notion의 회의록, 데일리 스크럼을 기반으로 태스크 생성

---

### 💬 Discord

- LLM이 Discord 채널과 상호작용할 수 있도록 MCP 서버 구현
- **주요 기능**  
  - 메시지 보내기  
  - 최근 메시지 읽기  
  - 자동 서버 및 채널 검색  
  - 채널명 및 ID 지원  
  - 오류 처리 및 검증

**서비스 사용 예시**
- Discord 공지사항을 Looper에 연동해 알림 및 캘린더 등록
- 추천된 태스크를 팀 디스코드에 공지사항 형태로 등록 가능

---

## 1. MCP를 도입한 설계도 예시

```mermaid
sequenceDiagram
    participant User
    participant LLM
    participant MCP_Server
    participant GoogleCalendar
    participant GitHub
    participant FileSystem

    User->>LLM: "이번 주 회의 일정 알려줘"
    LLM->>MCP_Server: request(find_free_time)
    MCP_Server->>GoogleCalendar: GET /free-time
    GoogleCalendar-->>MCP_Server: response(free time slots)
    MCP_Server-->>LLM: response(context)
    LLM-->>User: "수요일 오후 3시에 회의 가능합니다."

    User->>LLM: "회의록 GitHub에 업로드해줘"
    LLM->>MCP_Server: request(push_to_github)
    MCP_Server->>GitHub: PUT /repos/files
    GitHub-->>MCP_Server: response(success)
    MCP_Server-->>LLM: response(context)
    LLM-->>User: "업로드 완료했습니다."

    User->>LLM: "내 컴퓨터 회의록 불러와줘"
    LLM->>MCP_Server: request(read_file)
    MCP_Server->>FileSystem: GET /files/meeting_notes.md
    FileSystem-->>MCP_Server: response(file content)
    MCP_Server-->>LLM: response(context)
    LLM-->>User: "회의록을 불러왔어요. 분석을 시작할게요."
```

---

## 2. MCP 연동 도구 및 목적

| MCP 도구 | 연동 목적 |
|----------|------------|
| **Google Calendar** | 사용자 일정 확인 및 태스크 등록/조정 |
| **GitHub** | 회의록/위키 자동 업로드, 협업 및 버전 관리 |
| **File System** | 로컬 파일 기반 분석 및 태스크 추론 |

---

## 3. MCP 메시지 포맷 예시

### 📩 요청 메시지

```json
{
  "tool": "google_calendar",
  "function": "find_free_time",
  "parameters": {
    "start_time": "2025-04-23T09:00:00Z",
    "end_time": "2025-04-26T18:00:00Z"
  }
}
```

### 📨 응답 메시지

```json
{
  "tool": "google_calendar",
  "function": "find_free_time",
  "result": {
    "available_slots": [
      "2025-04-24T15:00:00Z",
      "2025-04-25T10:00:00Z"
    ]
  }
}
```

---

## 4. MCP 적용 이점과 극복 방안

| 기대 이점 | 적용상의 어려움 / 극복 방안 |
|------------|-----------------------------|
| 도구 연동 표준화 → 개발 부담 감소 | MCP 컴포넌트 초기 구현 비용 발생 |
| 도구 변경 시 LLM 구조 변경 최소화 | 각 도구별 인증/보안 요구 대응 필요 |
| LLM이 API 호출 내재화 필요 없음 | MCP 메시지 포맷 설계 학습 필요 |
| 다중 도구 호출로 사용자 요청 확장 | 호출 순서/실패 대응 설계 필요 |

---

## 5. 장기적 확장성과 영향

- **Google Calendar**: Looper의 핵심 일정 기능과 직접 연결됨 → **강력 추천**
- **GitHub**: 회의록/위키 버전 관리 및 협업 효율성 향상 → **추천**
- **File System MCP**: 개인 데이터 기반 태스크 분석 기능 확장을 위한 기반 → **중장기적으로 유용**

📌 따라서, **우선 적용 대상**은 다음과 같음:
1. **Google Calendar**
2. **GitHub**
3. **File System**

이들 MCP 연동은 유지보수 효율, 확장성, 통합 관리 측면에서 Looper 서비스에 장기적으로 큰 이점을 제공할 수 있음.
