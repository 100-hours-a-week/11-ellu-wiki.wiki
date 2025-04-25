[ERD diagram](https://www.erdcloud.com/d/Z97Aj4oLE4znxHsyL)


[notion link](https://www.notion.so/ERD-1d8177047bee80bb9679e99594b0027b?pvs=4)


# 테이블 설계에 대한 설명

- 원래는 **회원 탈퇴 후 재가입 기능을 고려해, `member` 테이블에만 soft delete를 적용**하고, 나머지 테이블은 hard delete로 처리할 계획이었습니다. `member`와 연관된 엔티티들은 soft delete된 데이터를 제외할 수 있도록 **JPA의 글로벌 필터와 조건 필터**, **하드 딜리트 시 의존 관계 해제** 등의 처리를 하려고 했었습니다. 하지만 테이블 간 매핑 관계가 복잡해지고 테이블 간 매핑이 복잡해지고, soft/hard delete가 혼재되며 생기는 부작용이 있을 것으로 생각합니다. 그래서 현재는 **모든 테이블에 soft delete를 일관되게 적용하는 방향**으로 구조를 변경하려고 합니다. 실무에서는 데이터를 활용하려고 convention으로 soft delete처리를 합니다. 또한 soft delete, hard delete가 혼재되어 있을 때는 이해하기 어려울 수도 있습니다.
- ENUM 대신 VARCHAR로 알림 상태를 관리한 이유
    
    초기 설계 단계에서는 알림 상태를 `Enum`으로 관리하면 타입 안정성이 보장되고 오타나 잘못된 값이 들어가는 실수를 줄일 수 있어 좋아 보였습니다. 하지만 **유지보수, 확장성, 외부 시스템과의 연동의 측면에서** `VARCHAR` 타입으로 관리하는 것이 더 적절하다고 판단하였습니다. 그리고 ORM에서 enum을 사용하기로 하였습니다.
    
- 프로젝트 멤버의 역할/권한/상태에 따른 처리
    
     저희 서비스에서는 프로젝트를 생성한 사람만 프로젝트를 삭제, 프로젝트 수정, 프로젝트 멤버 추가, 삭제, 프로젝트 스케줄 생성이 가능해야 합니다. DB에 role, status 같은 컬럼을 추가하고 이를 기반으로 @PreAuthorize 등을 활용해 서비스 로직에서 권한을 체크하기로 했습니다.

---

## 공통 설계 정책

- **삭제 정책**: 모든 테이블에 `deleted_at` 컬럼을 추가하여 **soft delete**를 일관되게 적용합니다.
- **기본키 정책**: 모든 테이블의 기본키는 `BIGINT` 타입의 `id`이며, `AUTO_INCREMENT`가 부여됩니다.
- **타임스탬프**: `created_at`, `updated_at`을 통해 생성/수정 이력을 관리하며, `updated_at`은 `ON UPDATE CURRENT_TIMESTAMP`를 사용합니다.
- **외래키 관계(FK)**: 명확한 참조 관계를 정의하여 무결성을 확보합니다.
- `deleted_at`처럼 자주 사용되는 경우 데이터베이스 테이블의 검색 속도를 향상시키기 위해 index를 적용할 것입니다.

---

## 1. **member**

**설명**: 사용자 정보를 저장하는 테이블로, 소셜 로그인(OAuth) 기반입니다.

| 컬럼명        | 타입       | 제약조건                        | 설명                                |
| ------------- | ---------- | ------------------------------- | ----------------------------------- |
| id            | BIGINT     | PK                              | 회원 고유 ID                        |
| nickname      | VARCHAR(15)| NOT NULL, UNIQUE                 | 사용자 닉네임                      |
| email         | VARCHAR(255)| UNIQUE                          | 사용자 이메일                      |
| provider      | VARCHAR(50)|                                 | OAuth 제공자 (예: kakao, google)    |
| provider_id   | VARCHAR(50)|                                 | OAuth 제공자 ID                     |
| file_name     | TEXT       | NOT NULL                        | 프로필 이미지 파일명 (S3)           |
| created_at    | TIMESTAMP  | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일시                           |
| updated_at    | TIMESTAMP  | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일시                           |
| deleted_at    | TIMESTAMP  | NULL                            | 소프트 삭제 시각                   |

**기능적 역할**: 인증/인가를 위한 사용자 정보 보관

**설계 이유**:
- UNIQUE 제약: `nickname`, `email`은 중복 방지를 위해 UNIQUE 처리.

---

## 2. **project**

**설명**: 프로젝트 기본 정보

| 컬럼명        | 타입       | 제약조건                        | 설명                                |
| ------------- | ---------- | ------------------------------- | ----------------------------------- |
| id            | BIGINT     | PK                              | 프로젝트 ID                         |
| member_id     | BIGINT     | FK → member(id)                 | 프로젝트 생성자                     |
| title         | VARCHAR(15)| NOT NULL                        | 프로젝트 제목                       |
| color         | VARCHAR(15)| NOT NULL                        | 색상 테마                           |
| created_at    | TIMESTAMP  | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 생성일                              |
| updated_at    | TIMESTAMP  | NOT NULL, ON UPDATE CURRENT_TIMESTAMP | 수정일                              |
| deleted_at    | TIMESTAMP  | NULL                            | 소프트 삭제용                       |

---

## 3. **project_member**

**설명**: 프로젝트에 참여한 사용자와 포지션 정보 매핑. 특정 멤버가 특정 프로젝트에 어떤 포지션으로 소속되는지를 나타내는 매핑 테이블.

| 컬럼명         | 타입        | 제약조건                         | 설명                                        |
| -------------- | ----------  | --------------------------------- | ------------------------------------------- |
| id             | BIGINT      | PK                               | 매핑 ID                                    |
| project_id     | BIGINT      | FK → project(id)                 | 프로젝트 ID                                |
| member_id      | BIGINT      | FK → member(id)                  | 멤버 ID                                    |
| position       | VARCHAR(15) | NOT NULL                         | 포지션 (드롭다운 선택)                     |
| role           | VARCHAR(15) | NOT NULL                         | 프로젝트 관리자(생성자)인지 나타냄        |
| created_at     | TIMESTAMP   | NOT NULL                         | 생성일                                    |
| updated_at     | TIMESTAMP   | NOT NULL                         | 수정일                                    |
| deleted_at     | TIMESTAMP   | NULL                             | 소프트 삭제                                |

- **기능적 역할**: Member와 Project 간의 다대다(N:M) 관계를 정의하는 연결(매핑) 테이블 (하나의 멤버가 여러 프로젝트 참여 가능), 프로젝트 소속 멤버 관리, 포지션 정보 매핑

- **설계 이유**:
    - 추후 역할별 권한 분기 가능성 고려

---

## 4. **plan**

**설명**: 개인이 생성한 플랜 정보

| 컬럼명        | 타입       | 제약조건                        | 설명                                |
| ------------- | ---------- | ------------------------------- | ----------------------------------- |
| id            | BIGINT     | PK                              | 플랜 ID                             |
| member_id     | BIGINT     | FK → member(id)                 | 작성자                              |
| title         | VARCHAR(100)| NOT NULL                        | 제목                                |
| type          | VARCHAR(20)| NOT NULL                        | 분류 (예: 공부, 운동 등)            |
| start_date    | DATE       | NOT NULL                        | 시작 날짜                           |
| end_date      | DATE       | NOT NULL                        | 종료 날짜                           |
| created_at    | TIMESTAMP  | NOT NULL                        | 생성일                              |
| updated_at    | TIMESTAMP  | NOT NULL                        | 수정일                              |
| deleted_at    | TIMESTAMP  | NULL                            | 삭제일시                             |

---

## 5. **notification_template**

**설명**: 알림 메시지 템플릿

| 컬럼명        | 타입       | 제약조건                        | 설명                                |
| ------------- | ---------- | ------------------------------- | ----------------------------------- |
| id            | BIGINT     | PK                              | 템플릿 ID                           |
| template      | TEXT       | NOT NULL                        | 템플릿 메시지                       |
| created_at    | TIMESTAMP  | NOT NULL                        | 생성 시각                           |

---

## 6. **notification**

**설명**: 유저 간 알림 메시지 기록. 사용자 간 초대, 프로젝트 일정 추가 메시지, 변경 메시지 등 알림 정보를 저장

| 컬럼명        | 타입       | 제약조건                        | 설명                                |
| ------------- | ---------- | ------------------------------- | ----------------------------------- |
| id            | BIGINT     | PK                              | 알림 ID                             |
| sender_id     | BIGINT     | FK → member(id)                 | 발신자                              |
| receiver_id   | BIGINT     | FK → member(id)                 | 수신자                              |
| project_id    | BIGINT     | FK → project(id)                | 관련 프로젝트                       |
| template_id   | BIGINT     | FK → notification_template(id)  | 알림 템플릿                         |
| type          | VARCHAR(20)| NOT NULL, UNIQUE                 | 알림 유형 (예: PROJECT_INVITE)      |
| payload       | JSON       | NULL                             | 커스터마이징 데이터 (알림에 필요한 정보) |
| is_processed  | BOOLEAN    | NULL                             | 초대 처리 상태                      |
| invite_status | VARCHAR(20)| NULL                             | 초대 수락 상태                      |
| created_at    | TIMESTAMP  | NOT NULL                         | 생성일                              |
| updated_at    | TIMESTAMP  | NOT NULL                         | 수정일                              |
| deleted_at    | TIMESTAMP  | NULL                             | 소프트 삭제                         |

**payload**는 JSON 형태로 저장되는 **동적 데이터**로, 알림 메시지를 보낼 때 **템플릿에 삽입할 값들**을 여기에 넣도록 설계했습니다.

- default value에 대한 추가 설명:
    - 아래 두 칼럼의 기본값은 초대알림인 경우 아래와 같고, 초대알림이 아닌 경우 NULL입니다.
        - `is_processed` (초대 처리 상태): false
        - `invite_status` (초대 수락 상태): ‘pending’

---

## 7. **schedule**

**설명**: 개인 플랜 하위의 일정 정보

| 컬럼명        | 타입       | 제약조건                        | 설명                                |
| ------------- | ---------- | ------------------------------- | ----------------------------------- |
| id            | BIGINT     | PK                              | 일정 ID                             |
| member_id     | BIGINT     | FK → member(id)                 | 작성자                              |
| plan_id       | BIGINT     | FK → plan(id)                   | 연관 플랜                           |
| title         | VARCHAR(255)| NOT NULL                        | 제목                                |
| description   | VARCHAR(255)| NULL                            | 설명                                |
| is_completed  | BOOLEAN    | NOT NULL, DEFAULT false          | 완료 여부                           |
| is_ai_recommended | BOOLEAN | NOT NULL, DEFAULT false         | AI 추천 여부                        |
| start_time    | TIMESTAMP  | NOT NULL                         | 시작 시각                           |
| end_time      | TIMESTAMP  | NOT NULL                         | 종료 시각                           |
| created_at    | TIMESTAMP  | NOT NULL                         | 생성일                              |
| updated_at    | TIMESTAMP  | NOT NULL                         | 수정일                              |
| deleted_at    | TIMESTAMP  | NULL                             | 소프트 삭제                         |

**설계 이유**:
- BOOLEAN 타입으로 명확한 상태 관리.
- `is_ai_recommended`: AI 추천 일정 별도 관리, 추후 장기 일정 관리를 AI 챗봇으로 생성 시 필요함.

---

## 8. **project_schedule**

**설명**: 프로젝트에 소속된 스케줄 정보

| 컬럼명         | 타입       | 제약조건                        | 설명                                |
| -------------- | ---------- | ------------------------------- | ----------------------------------- |
| id             | BIGINT     | PK                              | 프로젝트 스케줄 ID                  |
| project_id     | BIGINT     | FK → project(id)                | 소속 프로젝트                       |
| member_id      | BIGINT     | FK → member(id)                 | 작성자                              |
| title          | VARCHAR(255)| NOT NULL                        | 제목                                |
| description    | TEXT       | NULL                             | 상세 내용                           |
| position       | VARCHAR(15)| NOT NULL                         | 포지션                              |
| start_time     | TIMESTAMP  | NOT NULL                         | 시작 시각                           |
| end_time       | TIMESTAMP  | NOT NULL                         | 종료 시각                           |
| is_completed   | BOOLEAN    | NOT NULL, DEFAULT false          | 완료 여부                           |
| created_at     | TIMESTAMP  | NOT NULL                         | 생성일                              |
| updated_at     | TIMESTAMP  | NOT NULL                         | 수정일                              |
| deleted_at     | TIMESTAMP  | NULL                             | 소프트 삭제                         |

- `member_id` 를 통해 팀 스케줄 작성자(팀을 생성한 유저만 가능하도록 할 것임) 을 나타냄

---

## 9. **assignee**

**설명**: 프로젝트 스케줄에 배정된 멤버 테이블. `project_schedule`과 `Member` 간 다대다(N:M) 관계를 정의하는 연결 테이블.

| 컬럼명         | 타입       | 제약조건                        | 설명                                |
| -------------- | ---------- | ------------------------------- | ----------------------------------- |
| id             | BIGINT     | PK                              | ID                                  |
| project_schedule_id | BIGINT | FK → project_schedule(id)       | 프로젝트 일정                       |
| member_id      | BIGINT     | FK → member(id)                 | 배정된 사용자                       |
| deleted_at     | TIMESTAMP  | NULL                             | 소프트 삭제                         |

**기능적 역할**: 협업 가능한 작업 할당, 하나의 작업에 여러 사용자를 할당하거나, 사용자에게 여러 작업을 할당할 수 있음.

- 단순 다대다 매핑 외에도 추후 상태 등 추가 컬럼 확장 고려 가능함

---

## 10. **refresh_token**

**설명**: 로그인 유지용 리프레시 토큰 저장 테이블

| 컬럼명         | 타입       | 제약조건                        | 설명                                |
| -------------- | ---------- | ------------------------------- | ----------------------------------- |
| id             | BIGINT     | PK                              | ID                                  |
| member_id      | BIGINT     | FK → member(id)                 | 사용자 ID                           |
| refresh_token  | VARCHAR(255)| NOT NULL                        | 토큰 값                             |
| token_expires_at | TIMESTAMP| NOT NULL                        | 만료 시각                           |
| created_at     | TIMESTAMP  | NOT NULL                        | 생성 시각                           |

---

## 정규화 적용

- 대부분은 정규화를 적용하여 데이터 중복을 최소화하고 관계를 명확하게 표현했습니다.
- 다만 조인 쿼리가 복잡해지는 경우 반정규화를 적용했습니다. (프로젝트 스케줄에 포지션 정보를 같이 보여줘야 하므로, 반정규화로 컬럼을 추가함)

`project_schedule`에 배정된 사람들(`assignee`)의 포지션 정보를 함께 보여주고 싶으면 기존에는 아래와 같이 조회했었습니다.

**반정규화 없이 포지션을 가져오는 방법**:

`project_schedule` ← `assignee` ← `member` ← `project_member` (포지션은 여기에 있음)

조인으로 해결할 수 있음. 그러나 이는 조인 쿼리가 복잡해지고 스케줄 리스트 조회 등에서 성능이 떨어질 수 있음.

```sql
SELECT
    ps.id AS schedule_id,
    m.id AS member_id,
    m.nickname,
    pm.position
FROM project_schedule ps
JOIN assignee a ON ps.id = a.project_schedule_id
JOIN member m ON a.member_id = m.id
JOIN project_member pm ON pm.project_id = ps.project_id AND pm.member_id = m.id
WHERE ps.id = ?
```


## 인덱스 및 키 구성

- 외래키(FK)는 참조 무결성 유지에 중점을 두고자 했습니다.


## 확장성 고려 요소

- `project_member`, `assignee` 등은 역할, 상태, 권한 등의 메타 정보를 추가하기 용이하도록 설계된 확장 가능한 구조입니다.
- `notification` 테이블은 단순 알림 외에도 멘션, 승인 요청, 댓글 알림 등 다양한 커뮤니케이션 기능으로 확장될 수 있도록 설계되었습니다.
```
