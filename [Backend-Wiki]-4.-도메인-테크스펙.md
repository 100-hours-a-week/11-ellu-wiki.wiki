[notion link](https://www.notion.so/1dd177047bee8014a0b0cdf940ab0fc3)

# User 테크 스펙
## **배경 (Background)**

OAuth2 방식의 카카오 로그인 및 회원가입

카카오 로그인을 하여 카카오 id와 이메일을 받아옴. 그 후 닉네임을 사용자로부터 입력받음.

sequence diagram, class diagram

(Optional) 도메인 간 연관 관계 정리 다이어그램

## **목표가 아닌 것 (Non-goals) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

회원탈퇴는 다루지 않음

## **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트를 어떻게 구현할 것인지 구체적인 기술 계획을 담습니다.
- API 명세, 데이터베이스 스키마(ERD), 시스템 구조, 사용 기술 등을 명시하여 개발자들이 참조할 수 있도록 합니다.
- 기술적인 결정과 그 근거를 기록하여 추후 유지보수나 변경 시 참고 자료로 활용됩니다.
</aside>

## **데이터베이스 스키마 (ERD)**

member table

![image](https://github.com/user-attachments/assets/c2e34876-7a64-4452-8c0d-500156dddabe)

DDL

```sql
-- Member table: Stores user information including authentication details
CREATE TABLE `member` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented user ID',
    `nickname` VARCHAR(15) NOT NULL COMMENT 'Unique nickname',
    `email` VARCHAR(255) NULL COMMENT 'User email, can be null, unique if present',
    `provider` VARCHAR(50) NULL COMMENT 'OAuth provider (e.g., kakao, google)',
    `provider_id` VARCHAR(50) NULL COMMENT 'ID from OAuth provider',
    `file_name` TEXT NOT NULL COMMENT 'File name of user profile image stored in S3',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Record creation timestamp',
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Record last update timestamp',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',
    
    -- Constraints
    CONSTRAINT `PK_MEMBER` PRIMARY KEY (`id`),
    CONSTRAINT `UQ_MEMBER_NICKNAME` UNIQUE (`nickname`),
    CONSTRAINT `UQ_MEMBER_EMAIL` UNIQUE (`email`)
);

-- Index on deleted_at for optimized filtering on active users
CREATE INDEX `IDX_MEMBER_DELETED_AT` ON `member` (`deleted_at`);

```

refresh_token table

![image (1)](https://github.com/user-attachments/assets/9c9b9a83-5bc9-4175-a609-5b7d8b3fcc71)

DDL

```sql
-- Refresh Token Table
-- This table temporarily stores refresh tokens for members.
-- ⚠️ Note: Will be migrated to Redis in version 2 for improved performance and scalability.

CREATE TABLE `refresh_token` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented',
    `member_id` BIGINT NOT NULL COMMENT 'Foreign key to member who owns the refresh token',
    `refresh_token` VARCHAR(255) NOT NULL COMMENT 'JWT or opaque token string',
    `token_expires_at` TIMESTAMP NOT NULL COMMENT 'Token expiration timestamp',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Token creation timestamp',

    -- Constraints
    CONSTRAINT `PK_REFRESH_TOKEN` PRIMARY KEY (`id`),
    CONSTRAINT `FK_MEMBER_TO_REFRESH_TOKEN` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`)
);

```

## API 명세 (API Specifications)  
참고: [API 설계](https://www.notion.so/API-1d1177047bee80348377f9745ae24418?pvs=21)

### `POST /auth/token`: 로그인/회원가입

![image (2)](https://github.com/user-attachments/assets/e0c8078e-c12a-4fe4-afb7-02f97e191bfe)

1. 사용자가 로그인 버튼을 클릭하면 카카오 API 서버로 **인가코드** 발급을 요청함.
    
    GET https://kauth.kakao.com/oauth/authorize?client_id=...&redirect_uri=http://localhost:8080/auth/kakao/callback&response_type=code 
    
2. 사용자가 인증, 인가를 완료함
3. 카카오 API 서버가 인가코드를 포함한 Redirect URI로 사용자를 리다이렉트 시킴
    
    Redirect URI: [[http://localhost:8080/auth/kakao/callback?code={authorization_code}](http://localhost:8080/auth/kakao/callback?code=%7Bauthorization_code%7D)](http://localhost:8080/auth/kakao/callback?code=%7Bauthorization_code%7D)
    
4. 백엔드 서버에서 이 **인가코드**로 카카오 API 서버에 토큰 발급 요청 
    
    POST https://kauth.kakao.com/oauth/token
    Content-Type: application/x-www-form-urlencoded
    
    grant_type=authorization_code
    &client_id=YOUR_CLIENT_ID
    &redirect_uri=http://localhost:8080/auth/kakao/callback
    &code=AUTHORIZATION_CODE
    
5. 이 **토큰**으로 사용자 정보(id, email)가져오기 API요청을 하면 카카오 API 서버가 정보를 응답
    
    사용자 정보 가져오기: 
    
    GET https://kapi.kakao.com/v2/user/me
    
    Authorization: Bearer ${ACCESS_TOKEN}
    
    Response: 
    
    ```json
    {
      "id": 100,
      "connected_at": "2025-04-18T02:45:50Z",
      "kakao_account": {
        "has_email": true,
        "email_needs_agreement": false,
        "is_email_valid": true,
        "is_email_verified": true,
        "email": "something@naver.com"
      }
    }
    ```
    
6. 우리 서버에서 id로 기존 회원여부 확인.
7. 기존 회원이면: 
클라이언트에 is_new_user=false 응답 및 로그인 처리
    
    신규 회원이면:
    
    사용자 email, kakao_id를 DB에 저장 및 로그인 처리→클라이언트에 is_new_user=true 응답
    별도의 API(`POST /auth/users/nickname`, nickname입력받음)로 닉네임 입력받아 등록
    
    로그인 처리: JWT 토큰(access token, refresh token) 발급해서 응답 
    

구현 상세:

- 처리로직:
    - 클라이언트로부터 access_token과 provider(kakao)를 전달받음
    - Kakao API로 사용자 정보를 요청해 email, kakao_id를 획득
    - 사용자 email 기준으로 DB에서 회원 존재 여부 확인
        - 존재하지 않으면 신규 회원으로 등록 (`email`, `kakao_id`)
    - `nickname` 값이 없으면 → `is_new_user = true`
    - JWT Access Token / Refresh Token 발급
    - 클라이언트에 토큰과 `is_new_user` 응답
- 트랜잭션 처리:
    - 회원가입 로직(`userRepository.save(...)`)이 트랜잭션 안에서 실행**됨**
    - Spring의 `@Transactional` 어노테이션 사용
    - 참고용 code
        
        ```java
        @Service
        @RequiredArgsConstructor
        public class AuthService {
        
            @Transactional
            public TokenResponse loginWithKakao(String kakaoAccessToken) {
                KakaoUserResponse kakaoUser = kakaoClient.getUserInfo("Bearer " + kakaoAccessToken);
                String email = kakaoUser.getKakao_account().getEmail();
                Long kakaoId = kakaoUser.getId();
        				 
        				boolean isNewUser = false;
                User user = userRepository.findByEmail(email)
                    .orElseGet(() -> {
                        User newUser = new User();
                        newUser.setEmail(email);
                        newUser.setKakaoId(kakaoId);
                        isNewUser = true;
                        return userRepository.save(newUser);
                    });
          
                return new TokenResponse(
                    jwtUtil.generateAccessToken(email),
                    jwtUtil.generateRefreshToken(email),
                    isNewUser
                );
            }
        }
        
        ```
        
        ```java
        @PostMapping("/token")
        public ResponseEntity<?> authenticate(@RequestBody AuthRequest request) {
            if (!"kakao".equals(request.getProvider())) {
                return ResponseEntity.badRequest().body(Map.of("message", "지원하지 않는 로그인 방식입니다."));
            }
        
            TokenResponse token = authService.loginWithKakao(request.getAccess_token());
        
            String message = token.isNewUser() ? "회원가입 완료" : "로그인 성공";
        
            Map<String, Object> response = Map.of(
                "message", message,
                "data", Map.of(
                    "access_token", token.getAccessToken(),
                    "refresh_token", token.getRefreshToken(),
                    "is_new_user", token.isNewUser()
                )
            );
        
            return ResponseEntity.ok(response);
        }
        
        ```
        

### `POST /auth/users/nickname`:닉네임 입력받기

권한: 신규회원(is_new_user=true)로 응답받은 사용자만 접근, jwt access token으로 사용자 인증

구현 상세: 

- 처리로직:
    - JWT Access Token으로 사용자 인증
    - 닉네임을 입력받아 DB에 등록
    - 닉네임이 **1~10자 이내**가 아닐 경우 → `400 Bad Request`
    - DB에 **이미 존재하는 닉네임**일 경우 → `409 Conflict`
    - 유효하고 중복되지 않으면 → 정상 등록 `200 OK`, 등록 완료 후 "닉네임 등록 완료" 응답
- 트랜잭션 처리:
    - 닉네임 등록 로직(`userRepository.save(...)`)이 트랜잭션 안에서 실행**됨**
    - Spring의 `@Transactional` 어노테이션 사용

### `DELETE /auth/token`: 로그아웃

권한: jwt access token으로 사용자 인증

구현 상세: 

- **처리 로직:**
    1. 클라이언트가 `Authorization: Bearer {access_token}` 헤더를 포함하여 요청
    2. 서버는 access token으로 사용자 식별 (이메일)
    3. 해당 사용자의 refresh token을 삭제함
    4. "로그아웃 되었습니다." 응답 반환
- 트랜잭션 처리:
    - 단일 트랜잭션 내에서 refresh token 삭제 처리, 하나의 DELETE쿼리를 실행하므로 다른 요청에 영향 없음
    - 로그아웃은 idempotent, 여러 번 호출해도 같은 결과를 반환함 → 롤백할 작업 없음

### `POST /auth/token/refresh`: access token 재발급

(version1: DB, version2+: Redis에서 사용자별로 관리, rotation 방식으로 refresh token관리)

권한: jwt refresh token 

구현 상세:

- **처리 로직:**
    1. 헤더에서 `refresh_token` 추출하여 JWT 유효성 검사
    2. 이메일 추출하여 DB에서 refresh token조회, 일치 여부/만료여부 확인 
    3. 유효하면 새로운 access token 발급
- **트랜잭션 처리:**
    - version2+: refresh token 갱신까지 한 트랜잭션으로 처리

### `GET /users/me` : 현재 로그인한 사용자의 정보를 조회

구현 상세:

권한: jwt refresh token을 통한 인증 필요

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더 `Authorization: Bearer {access_token}`에서 access token을 추출
        - Spring Security에서 인증된 사용자의 이메일 (`userPrincipal.getEmail()`) 확보
    2. **사용자 정보 조회**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)` 실행
        - 존재하지 않거나 soft-delete된 사용자일 경우 → `404 Not Found` 예외 발생
    3. **S3에서 프로필 이미지 URL 생성**
        - `member.fileName` 값으로 S3에 저장된 파일명을 가져옴
        - S3 버킷이 퍼블릭 읽기 허용되어 있으므로, `"https://{bucket-name}.s3.amazonaws.com/profile-images/{fileName}"` 형식의 고정 URL 생성
    4. **응답 생성**
        - 사용자 닉네임과 presigned URL을 포함하는 `UserInfoResponse` 객체 생성
        - → `200 OK` 응답으로 JSON 형태 반환
- 트랜잭션 처리
    
    `@Transactional(readOnly = true)`로 데이터 읽기 최적화 처리
    

### `PATCH /users/me`:현재 로그인한 사용자의 정보(닉네임)를 수정

구현 상세:

권한: jwt refresh token을 통한 인증 필요

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더 `Authorization: Bearer {access_token}`에서 access token을 추출
        - 인증 객체(`UserPrincipal`)로부터 이메일 확보
    2. **닉네임 유효성 검사**
        - Request Body에서 받은 닉네임이 **1~10자 사이**인지 검사
            - Spring의 `@Valid`, `@Size(min = 1, max = 10)` 어노테이션으로 자동 검증
            - 실패 시 → `400 Bad Request`
    3. **닉네임 중복 여부 확인**
        - `memberRepository.existsByNickname(nickname)` 실행
        - 중복된 닉네임이 있을 경우 → `409 Conflict` 예외 반환
    4. **사용자 정보 로딩**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)`으로 사용자 조회
        - 존재하지 않거나 soft-delete된 경우 → `404 Not Found`
    5. **닉네임 업데이트**
        - `member.updateNickname(newNickname)` 호출하여 사용자 객체 상태 변경
        - 영속성 컨텍스트에 의해 트랜잭션 커밋 시 DB에 자동 반영
    6. **응답 반환**
        - 성공적으로 닉네임이 수정되었음을 알리는 메시지 → `200 OK`
- 트랜잭션 처리
    - `@Transactional`을 사용해 전체 수정 작업을 하나의 트랜잭션으로 처리
    - 중복 체크 + 조회 + 수정까지 모두 atomic하게 수행

## **사용 기술 (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

리프레시 토큰은 확장성과 성능향상을 위해 version2부터 redis로 마이그레이션 할 예정임.

## **이외 고려사항들 (Other Considerations) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

## **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계나 구현 과정에서 아직 결정되지 않았거나, 다른 팀/동료의 의견이 필요한 부분을 명시합니다.
- 협업을 촉진하고, 기술적인 결정에 대한 합의를 이끌어내는 데 도움을 줍니다.
</aside>

## **용어 정의 (Glossary) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>




# Schedule 테크 스펙
## **배경 (Background)**

‘캘린더’ 탭을 누르면 나오는 페이지에서 **유저가 속한 모든 스케줄을 조회**하고(팀 스케줄, 개인 스케줄) **개인 스케줄을 등록**할 수 있습니다. 

version1

‘프로젝트’ 탭에서 프로젝트 목록 중 원하는 프로젝트명을 누르면 **유저가 속한 모든 스케줄(팀 스케줄, 개인 스케줄)을 조회**하고 **회의록을 업로드해서 추천된 스케줄을 추가**하거나 **수동으로 프로젝트 스케줄을 추가**할 수 있습니다.

version2+

‘프로젝트’ 탭에서 프로젝트 목록 중 원하는 프로젝트명을 누르면 **해당 프로젝트의 스케줄을 조회**할 수 있고 유저가 **회의록을 업로드해서 프로젝트 스케줄을 추가**하거나 **수동으로 프로젝트 스케줄을 추가**할 수 있습니다.

세부 스케줄 생성 시 스트리밍 방식을 사용하여 사용자가 기다리는 시간이 줄어들게 됩니다.

## **목표가 아닌 것 (Non-goals) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

프로젝트 스케줄의 색상 표시는 version2이상부터 지원됨

## **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트를 어떻게 구현할 것인지 구체적인 기술 계획을 담습니다.
- API 명세, 데이터베이스 스키마(ERD), 시스템 구조, 사용 기술 등을 명시하여 개발자들이 참조할 수 있도록 합니다.
- 기술적인 결정과 그 근거를 기록하여 추후 유지보수나 변경 시 참고 자료로 활용됩니다.
</aside>

## **데이터베이스 스키마 (ERD)**

schedule table

![image (5)](https://github.com/user-attachments/assets/377c2387-ed57-42bc-83ab-0fecee964d85)

DDL

```java
-- Schedule Table
-- Stores individual schedule entries linked to user plans

CREATE TABLE `schedule` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented schedule ID',
    `member_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the member',
    `plan_id` BIGINT NULL COMMENT 'Foreign key referencing the associated plan',
    `title` VARCHAR(255) NOT NULL COMMENT 'Schedule title',
    `description` VARCHAR(255) NULL COMMENT 'Optional schedule description',
    `is_completed` BOOLEAN NOT NULL DEFAULT FALSE COMMENT 'Whether the schedule is completed',
    `is_ai_recommended` BOOLEAN NOT NULL DEFAULT FALSE COMMENT 'Whether this schedule was suggested by AI',
    `start_time` TIMESTAMP NOT NULL COMMENT 'Start timestamp of the schedule',
    `end_time` TIMESTAMP NOT NULL COMMENT 'End timestamp of the schedule',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Creation timestamp',
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Last update timestamp',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',

    -- Constraints
    CONSTRAINT `PK_SCHEDULE` PRIMARY KEY (`id`),
    CONSTRAINT `FK_MEMBER_TO_SCHEDULE` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`),
    CONSTRAINT `FK_PLAN_TO_SCHEDULE` FOREIGN KEY (`plan_id`) REFERENCES `plan` (`id`)
);

-- Index on deleted_at for soft delete filtering
CREATE INDEX `IDX_SCHEDULE_DELETED_AT` ON `schedule` (`deleted_at`);
-- Index for performance optimization
CREATE INDEX `IDX_SCHEDULE_MEMBER_ID` ON `schedule` (`member_id`);
CREATE INDEX `IDX_SCHEDULE_IS_COMPLETED` ON `schedule` (`is_completed`);
```

project_schedule table

![image (4)](https://github.com/user-attachments/assets/acf93ac8-0a4d-4b33-9df3-84a90ff064f0)

DDL

```java
-- Project Schedule Table
-- Stores schedules associated with collaborative projects

CREATE TABLE `project_schedule` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented schedule ID',
    `project_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the related project',
    `member_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the member who created the schedule',
    `title` VARCHAR(255) NOT NULL COMMENT 'Schedule title',
    `description` TEXT NULL COMMENT 'Optional schedule description',
    `position` VARCHAR(15) NOT NULL COMMENT 'Position or role within the project',
    `start_time` TIMESTAMP NOT NULL COMMENT 'Start timestamp of the schedule',
    `end_time` TIMESTAMP NOT NULL COMMENT 'End timestamp of the schedule',
    `is_completed` BOOLEAN NOT NULL DEFAULT FALSE COMMENT 'Whether the schedule is completed',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Record creation timestamp',
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Record update timestamp',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',

    -- Constraints
    CONSTRAINT `PK_PROJECT_SCHEDULE` PRIMARY KEY (`id`),
    CONSTRAINT `FK_PROJECT_TO_PROJECT_SCHEDULE` FOREIGN KEY (`project_id`) REFERENCES `project` (`id`),
    CONSTRAINT `FK_MEMBER_TO_PROJECT_SCHEDULE` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`)
);

-- Indexes for optimized querying
CREATE INDEX `IDX_PROJECT_SCHEDULE_DELETED_AT` ON `project_schedule` (`deleted_at`);
CREATE INDEX `IDX_PROJECT_SCHEDULE_MEMBER_ID` ON `project_schedule` (`member_id`);
CREATE INDEX `IDX_PROJECT_SCHEDULE_IS_COMPLETED` ON `project_schedule` (`is_completed`);
```

assignee table

![image (3)](https://github.com/user-attachments/assets/91757138-5840-41b7-b449-96faa66a0aac)

DDL

```java
-- Assignee Table
-- Maps members to project schedules (many-to-many relationship)

CREATE TABLE `assignee` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented ID',
    `project_schedule_id` BIGINT NOT NULL COMMENT 'Foreign key referencing project_schedule',
    `member_id` BIGINT NOT NULL COMMENT 'Foreign key referencing member',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',

    -- Constraints
    CONSTRAINT `PK_ASSIGNEE` PRIMARY KEY (`id`),
    CONSTRAINT `FK_PROJECT_SCHEDULE_TO_ASSIGNEE` FOREIGN KEY (`project_schedule_id`) REFERENCES `project_schedule` (`id`),
    CONSTRAINT `FK_MEMBER_TO_ASSIGNEE` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`)
);

-- Indexes for efficient querying
CREATE INDEX `IDX_ASSIGNEE_PROJECT_SCHEDULE_ID` ON `assignee` (`project_schedule_id`);
CREATE INDEX `IDX_ASSIGNEE_MEMBER_ID` ON `assignee` (`member_id`);
CREATE INDEX `IDX_ASSIGNEE_DELETED_AT` ON `assignee` (`deleted_at`);
```

## API 명세 (API Specifications)  
참고: [API 설계](https://www.notion.so/API-1d1177047bee80348377f9745ae24418?pvs=21)

### `POST /user/schedules` : 개인 스케줄 생성

권한: jwt access token으로 사용자 인증

구현 상세: 

- **처리 로직:**
1. **Access Token 인증**
    - 요청 헤더의 `Authorization: Bearer {access_token}`에서 토큰 추출
    - Spring Security의 `AuthenticationPrincipal` 또는 SecurityContext를 통해 사용자 이메일 획득
2. **사용자 조회**
    - `memberRepository.findByEmailAndDeletedAtIsNull(email)`을 통해 인증된 사용자의 정보 조회
    - 사용자 존재하지 않거나 soft-delete된 경우 → `403 Forbidden` 예외 반환
3. **요청값 유효성 검사**
    - `title` 필드는 `null` / 빈 문자열이 아니어야 하며, 길이 제한이 있음
    - `start_time`, `end_time`
        - 형식: YYYY-MM-DDThh:mmZ
        - `end_time`은 `start_time` 이후
    - 유효성 실패 시 → `400 Bad Request` + 상세 오류 메시지 반환
4. **스케줄 데이터 생성 및 저장**
    - `Schedule` 엔티티 생성
    - `is_completed`는 기본값 `false`로 저장
    - `is_ai_recommended`는 요청값 그대로 사용
    - `created_at`은 현재 시간으로 자동 저장
    - 연관된 사용자(`Member`) 엔티티와 연결
5. **응답 생성**
    - 저장된 스케줄 정보를 `ScheduleResponseDto`로 변환
    - `201 Created` 상태 코드와 함께 `message: "schedule_created"` 응답
- **트랜잭션 처리**
    
    `@Transactional` 사용해서 스케줄 저장
    

### `PATCH /user/schedules/{id}` : 개인 스케줄 수정

권한: jwt access token으로 사용자 인증

구현 상세: 

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더의 `Authorization: Bearer {access_token}`에서 토큰 추출
        - Spring Security의 AuthenticationPrincipal 또는 SecurityContext를 통해 사용자 이메일 획득
    2. **사용자 조회**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)`을 통해 인증된 사용자의 정보 조회
        - 사용자 존재하지 않거나 soft-delete된 경우 → `403 Forbidden` 예외 반환
    3. **스케줄 조회**
        - `scheduleRepository.findByIdAndMember(id, member)`을 통해 해당 사용자의 스케줄인지 확인
        - 존재하지 않거나 본인의 스케줄이 아닐 경우 → `403 Forbidden`
    4. **요청값 유효성 검사**
        - request body에는 **수정할 필드만 포함**될 수 있음 (partial update)
        - 수정 가능한 필드:
            - `title`, `description`, `is_completed`, `start_time`, `end_time`
        - 수정 불가능한 필드:
            - `is_ai_recommended` (→ 요청에 포함되면 `400 Bad Request` 반환)
        - 유효성 검증:
            - `title` 필드는 `null` / 빈 문자열이 아니어야 하며, 길이 제한이 있음
            - `start_time`, `end_time`형식: YYYY-MM-DDThh:mmZ
            - `end_time`은 `start_time` 이후여야 함
            - 유효성 실패 시 → `400 Bad Request` + 상세 오류 메시지 반환
    5. **스케줄 수정 및 저장**
        - 기존 Schedule 객체의 값들을 수정
        - `updated_at` 필드는 자동으로 갱신됨
    6. 응답 생성
        - 저장된 스케줄 정보를 `ScheduleResponseDto`로 변환
        - `201 Created` 상태 코드와 함께 `message: "schedule_updated"` 응답
- **트랜잭션 처리**
    
    `@Transactional` 사용해서 스케줄 수정을 하나의 트랜잭션으로 처리
    

### `DELETE /user/schedules/{id}` : 개인 스케줄 삭제

권한: jwt access token으로 사용자 인증

기능: 해당 사용자의 스케줄을 소프트 딜리트 방식으로 삭제

구현 상세:

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더 `Authorization: Bearer {access_token}`에서 Access Token 추출
        - Spring Security의 `@AuthenticationPrincipal` 또는 `SecurityContextHolder`에서 이메일 확인
    2. **사용자 조회**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)`로 현재 사용자 조회
        - 유효하지 않거나 soft-delete된 사용자 → `403 Forbidden`
    3. **스케줄 조회 및 소유자 검증**
        - `scheduleRepository.findByIdAndMemberAndDeletedAtIsNull(id, member)` 조회
        - 존재하지 않거나 이미 삭제된 스케줄인 경우 → `400 Bad Request`
        - 해당 스케줄이 본인 것이 아니면 → `403 Forbidden`
    4. **소프트 딜리트 처리**
        - `schedule.setDeletedAt(LocalDateTime.now())` 방식으로 삭제 처리
        - `scheduleRepository.save(schedule)`로 반영
    5. **응답 처리**
        - 삭제 완료 시 본문 없는 `204 No Content` 응답 반환
- **트랜잭션 처리**

`@Transactional` 사용

- 스케줄 삭제(`deleted_at` 갱신) 작업은 트랜잭션 내에서 수행

### (`GET /user/schedules/daily`, `GET /user/schedules/weekly`, `GET /user/schedules/monthly`, `GET /user/schedules/yearly`): 유저가 속한 모든 스케줄 조회

설명: 현재 로그인한 사용자가 속한 모든 **개인 스케줄**과 **프로젝트 스케줄**을 조회

권한: jwt access token으로 사용자 인증

구현 상세: 

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더 `Authorization: Bearer {access_token}`에서 Access Token 추출
        - Spring Security의 `@AuthenticationPrincipal` 또는 `SecurityContextHolder`에서 이메일 확인
    2. **사용자 조회**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)`로 현재 사용자 조회
        - 유효하지 않거나 soft-delete된 사용자 → `403 Forbidden`
    3. **조회 기간 파라미터 처리**
        - `/daily`, `/weekly`, `/monthly`, `/yearly`에 따라 현재 날짜 기준 조회 범위 계산
        - 예: `/monthly` → 해당 월의 1일부터 마지막 날짜까지 범위 설정
    4. **스케줄 데이터 조회**
        
        StartTimeBetween(start, end): 시작이 기간 안에 들어오는 스케줄만 조회
        
        EndTimeGreaterThanEqualAndStartTimeLessThanEqual: 기간과 겹치는 스케줄 조회
        
        - **개인 스케줄 조회**
            
            `scheduleRepository.findAllByMemberAndDeletedAtIsNullAndStartTimeBetween(...)`
            
            개인 스케줄 중 해당 기간에 해당하는 데이터 필터링
            
        - **프로젝트 스케줄 조회**
            - 사용자가 속한 프로젝트 목록 조회
            - 각 프로젝트 ID에 대해 `projectScheduleRepository.findAllByProjectIdInAndStartTimeBetween(...)` 실행
            - soft-delete 처리된 프로젝트/스케줄은 제외
    5. **응답 포맷 구성**
        - 스케줄 데이터를 날짜별(`YYYY-MM-DD`)로 그룹핑 (`monthly`, `weekly`, `yearly`)
            
            `Map<String, List<ScheduleResponse>>` 형식
            
        - `daily`의 경우 단순 리스트 형태로 반환
        - 각 스케줄에 대해 `is_project_schedule` 필드 포함
            - 개인 스케줄: `false`
            - 프로젝트 스케줄: `true`
        - 필요 시 `description`, `is_ai_recommended`, `is_completed`, `start_time`, `end_time` 포함
    6. **응답 반환**
        - 조회 성공 시  `200 OK`
        - 메시지 필드는 호출한 주기(`daily`, `monthly` 등)에 따라 설정

<aside>

**회의록 업로드 방식으로 프로젝트 스케줄을 생성하는 방식(AI 서버 연동)에 대한 설명**

1. 회의록 등록 (`POST /projects/{project_id}/notes`)
2. 백엔드에서 AI 서버로 회의록 전송 (`POST /ai/notes`), 응답으로 세부 스케줄 반환
3. 그 결과를 프론트에 그대로 전달 : `GET /projects/{project_id}/task`
4. 사용자가 확인 후 확정하면  `POST /projects/{project_id}/schedules` 로 실제 저장
</aside>

### `GET /projects/{project_id}/task`: 프로젝트 세부 스케줄 가져오기

설명: AI가 생성한 세부 스케줄을 프로젝트 내에서 임시로 FE에 전달하는 API로 DB에는 저장되지 않고 사용자 확정 이후에 별도 저장 절차가 진행됨

권한: JWT access token으로 사용자 인증,  **프로젝트 멤버**만 가능

구현 상세: 

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더의 `Authorization: Bearer {access_token}`에서 토큰 추출
        - Spring Security의 `@AuthenticationPrincipal` 또는 `SecurityContextHolder`로 인증된 사용자 이메일 확인
    2. 프로젝트 참여 여부 확인
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)`로 사용자 조회
        - `projectMemberRepository.existsByProjectIdAndMemberId(projectId, memberId)`로 프로젝트 참여 여부 확인
        - 프로젝트에 속하지 않은 경우 → `403 Forbidden` 예외 반환
    3. **AI 서버에서 생성된 세부 스케줄 응답 전달**
        - **`a**iService.requestProjectTasks(projectId)`와 같이 AI 서버에 세부 스케줄 요청
        - 받은 세부 스케줄 결과를 그대로 프론트엔드에 전달 (DB 저장 없음)
    4. **응답 생성**
        - AI 서버에서 받은 세부 스케줄 정보를 JSON 그대로 프론트에 전달
        - message: `keywords_created`, 세부 키워드와 subtasks 포함한 `detail` 리스트 반환

### `POST /projects/{project_id}/schedules`: 여러 프로젝트 스케줄을 한 번에 저장

설명: AI가 추천한 프로젝트 태스크를 사용자가 확정한 뒤 실제 프로젝트 스케줄으로 저장, 한 번에 여러 개 또는 하나의 스케줄도 저장 가능.

권한: JWT access token으로 사용자 인증, 프로젝트 멤버이면서 **프로젝트 생성한 사람만** 스케줄 등록 가능

구현 상세: 

- 처**리 로직:**
    1. **Access Token 인증**
        - 요청 헤더에서 access token 추출
        - 인증된 사용자 이메일 확보
    2. **사용자 및 프로젝트 접근 권한 확인**
        - 이메일로 사용자 조회
        - 프로젝트에 해당 사용자가 속해 있는지 확인
        - 프로젝트 생성한 사람인지 확인(project.member_id와 일치여부 확인)
        - 둘 중 하나라도 아니라면 `403 Forbidden` 예외
    3. **입력 값 검증**
        - 각 스케줄 항목의 필수 필드 (`title`, `start_time`, `end_time`) 검증
        - 과거 시간대에 대한 스케줄 등록은 `400 Bad Request`
    4. **스케줄 저장**
        - 각 프로젝트 스케줄 정보를 `ProjectSchedule` 엔티티로 매핑하여 저장
        - `scheduleRepository.saveAll()` 혹은 루프 내에서 각각 저장 처리
    5. **응답 생성**
        - 저장된 스케줄 정보를 리스트로 포함한 JSON 응답 반환
- **트랜잭션 처리:**
    - `@Transactional`로 스케줄 저장 전반을 하나의 트랜잭션 흐름으로 관리

### `PATCH /projects/{project_id}/schedules/{schedule_id}`: 프로젝트 스케줄 수정

**권한:** JWT access token으로 사용자 인증, 프로젝트 멤버이면서 **해당 프로젝트 스케줄 작성자**만 수정 가능

**구현 상세:**

- **처리 로직:**
    1. `Authorization` 헤더에서 Access Token을 추출하여 사용자 인증
    2. `@AuthenticationPrincipal` 또는 `SecurityContextHolder`를 사용하여 사용자 정보(이메일) 획득
    3. `memberRepository.findByEmailAndDeletedAtIsNull(email)`로 사용자 조회
        
        로그인한 사용자가 프로젝트 생성한 사람인지 확인(project.member_id와 일치여부 확인)
        
        → 둘 중 하나라도 아니면 `403 Forbidden`
        
    4. `projectScheduleRepository.findByIdAndDeletedAtIsNull(scheduleId)`로 스케줄 조회
        
        → 없으면 `400 Bad Request`
        
    5. 해당 스케줄의 프로젝트 ID와 URL의 `{project_id}`가 일치하는지 검증
        
        → 불일치 시 `400 Bad Request` 
        
    6. 필요한 필드만 업데이트할 수 있음, 전달받은 값 중 유효한 필드만 업데이트
        - `title`, `start_time`, `end_time`, `is_completed`
    7. 업데이트 시간(`updated_at`)을 현재 시각으로 설정 후 저장
    8. 수정된 데이터를 포함하여 응답 반환
- **트랜잭션:**
    - `@Transactional` 로 프로젝트 스케줄 수정을 단일 트랜잭션 흐름 내에서 처리

### `DELETE /projects/{project_id}/schedules/{schedule_id}`: 프로젝트 스케줄 삭제

**권한:** JWT access token으로 사용자 인증, **해당 프로젝트 스케줄 작성자**만 삭제 가능

**구현 상세:**

- **처리 로직:**
    1. Access Token으로 인증 및 사용자 확인
    2. `memberRepository.findByEmailAndDeletedAtIsNull(email)`으로 유효한 사용자 조회
    3. `projectScheduleRepository.findByIdAndDeletedAtIsNull(scheduleId)`로 스케줄 조회
    → 없으면 `400 Bad Request`
    4. 스케줄의 소속 프로젝트 ID와 요청 경로의 `{project_id}` 비교
    → 다르면 `400 Bad Request`
    5. 현재 사용자가 프로젝트 생성한 사람인지 검증(project.member_id와 일치여부 확인)→ 아니면 `403 Forbidden`
    6. 실제 삭제 대신 `deleted_at` 필드를 현재 시각으로 업데이트 (soft delete)
    7. 상태 코드 204(No Content) 반환
- **트랜잭션:**
    - soft delete 역시 단일 스케줄 대상이므로, `@Transactional` 사용해 단일 트랜잭션으로 처리

### (`GET /projects/{project_id}/schedules/daily`, `/weekly`, `/monthly`, `/yearly`): 프로젝트 스케줄 조회

권한: jwt access token으로 사용자 인증, 프로젝트 멤버만 조회 가능

구현 상세: 

- **처리 로직:**
    1. `Authorization` 헤더에서 Access Token을 추출하여 사용자 인증
    2. `@AuthenticationPrincipal` 또는 `SecurityContextHolder`를 사용하여 사용자 정보(이메일 또는 ID) 획득
    3. `memberRepository.findByEmailAndDeletedAtIsNull(email)`로 사용자 정보 조회
        
        → 없으면 `403 Forbidden`
        
    4. 사용자가 프로젝트 멤버인지 확인
        - `projectMemberRepository.existsByProjectIdAndMemberId(projectId, memberId)`
            
            → 아니면 `403 Forbidden`
            
    5. 요청한 기간(`daily`, `weekly`, `monthly`, `yearly`)에 맞는 **시작일/종료일 계산**
        - 예: `/monthly?month=2025-04` → `2025-04-01T00:00:00` ~ `2025-04-30T23:59:59`
    6. `projectScheduleRepository.findAllByProjectIdAndStartTimeBetweenAndDeletedAtIsNull(...)` 등을 통해 해당 기간 내의 스케줄 조회
    7. 반환 형식에 맞게 스케줄 데이터를 날짜별로 그룹핑하여 정렬
        - 각 날짜는 `"YYYY-MM-DD"` 키, 스케줄 배열은 해당 날짜에 해당하는 값
    8. `message`는 호출 API에 따라 `daily_schedule`, `monthly_schedule`, `yearly_schedule` 등으로 설정
    9. 최종 응답 반환
- **예외 처리:**
    - `month`, `date`, `year` 등의 Query Parameter가 누락되었거나 포맷이 잘못되었으면 `400 Bad Request` + 적절한 에러 메시지
    

### `GET /reports/weekly` : 주간 개인 스케줄 리포트 데이터를 조회하는 엔드포인트

**권한:** JWT access token으로 사용자 인증

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더의 `Authorization: Bearer {access_token}` 값에서 토큰을 추출하고 사용자 인증
        - 인증 실패 시 `403 Forbidden` 반환
    2. **쿼리 파라미터 유효성 검증**
        - `week_start`는 필수 파라미터이며 `YYYY-MM-DD` 형식이어야 함
        - 형식이 잘못되었거나 누락된 경우 `400 Bad Request` 및 `"invalid_week_start"` 메시지 반환
    3. **주간 범위 계산**
        - `week_end`는 `week_start + 6일`로 계산
        - 예: `week_start`가 2025-04-07이면 `week_end`는 2025-04-13
    4. **사용자 태스크 조회**
        - 인증된 사용자 ID를 기준으로 해당 주간(`week_start ~ week_end`)에 생성된 태스크 전체 개수를 조회
        - 같은 기간 내 완료된 태스크의 개수도 함께 조회
            
            ```java
            taskRepository.countByUserAndDateBetween(userId, weekStart, weekEnd)
            taskRepository.countByUserAndDateBetweenAndStatus(userId, weekStart, weekEnd, COMPLETED)
            ```
            
    5. **응답 데이터 구성**
        - 조회 결과를 기반으로 다음 정보를 포함한 JSON 응답 생성:
            
            ```json
            {
              "message": "weekly_report_success",
              "data": {
                "week_start": "2025-04-07",
                "week_end": "2025-04-13",
                "total_tasks": 10,
                "completed_tasks": 7
              }
            }
            ```
            
    6. **예외 처리**
        - `400 Bad Request`: 쿼리 파라미터 형식 오류 (`invalid_week_start`)
    

## **사용 기술 (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

## **이외 고려사항들 (Other Considerations) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

db 인덱싱을 사용하는 것을 고려했나요?

## **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계나 구현 과정에서 아직 결정되지 않았거나, 다른 팀/동료의 의견이 필요한 부분을 명시합니다.
- 협업을 촉진하고, 기술적인 결정에 대한 합의를 이끌어내는 데 도움을 줍니다.
</aside>

## **용어 정의 (Glossary) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

프로젝트 관리자 == 프로젝트 생성한 사람 == 프로젝트 스케줄 등록할 수 있는 사람 == 프로젝트 스케줄 수정, 삭제할 수 있는 사람


# Project 테크 스펙
## **배경 (Background)**

version1:

개인 프로젝트만 가능

version2+: 

프로젝트 생성 시 팀원 초대, 색상 지정

프로젝트 생성 시 역할 지정: 각 멤버의 포지션(역할)을 지정하여 팀 내 책임과 역할을 명확히 합니다.

## **목표가 아닌 것 (Non-goals) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

## **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트를 어떻게 구현할 것인지 구체적인 기술 계획을 담습니다.
- API 명세, 데이터베이스 스키마(ERD), 시스템 구조, 사용 기술 등을 명시하여 개발자들이 참조할 수 있도록 합니다.
- 기술적인 결정과 그 근거를 기록하여 추후 유지보수나 변경 시 참고 자료로 활용됩니다.
</aside>

## **데이터베이스 스키마 (ERD)**

project table

![image (7)](https://github.com/user-attachments/assets/19d55d3b-cd9c-4781-aa3d-b8d579ba67f1)

DDL

```java
-- Project Table
-- Stores projects created by members

CREATE TABLE `project` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented project ID',
    `member_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the creator of the project',
    `title` VARCHAR(15) NOT NULL COMMENT 'Project title',
    `color` VARCHAR(15) NOT NULL COMMENT 'Color tag for project UI',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Timestamp of creation',
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Timestamp of last update',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',

    -- Constraints
    CONSTRAINT `PK_PROJECT` PRIMARY KEY (`id`),
    CONSTRAINT `FK_MEMBER_TO_PROJECT` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`)
);

-- Indexes
-- member_id → to quickly retrieve all projects created by a specific member
CREATE INDEX `IDX_PROJECT_MEMBER_ID` ON `project` (`member_id`);
-- deleted_at → to filter out soft-deleted projects
CREATE INDEX `IDX_PROJECT_DELETED_AT` ON `project` (`deleted_at`);

```

project_member table

![image (6)](https://github.com/user-attachments/assets/17fe6d3d-4f57-4a60-be5d-9af7e65eca4a)

DDL

```java
-- Project Member Table
-- Maps members to projects with their position and role

CREATE TABLE `project_member` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented',
    `project_id` BIGINT NOT NULL COMMENT 'Foreign key to the project',
    `member_id` BIGINT NOT NULL COMMENT 'Foreign key to the member',
    `position` VARCHAR(15) NOT NULL COMMENT 'Member’s position (e.g. developer, designer)',
    `role` VARCHAR(15) NOT NULL COMMENT 'Defines if the member is a project admin',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Timestamp of creation',
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Timestamp of last update',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',

    -- Constraints
    CONSTRAINT `PK_PROJECT_MEMBER` PRIMARY KEY (`id`),
    CONSTRAINT `FK_PROJECT_TO_PROJECT_MEMBER` FOREIGN KEY (`project_id`) REFERENCES `project` (`id`),
    CONSTRAINT `FK_MEMBER_TO_PROJECT_MEMBER` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`)
);

-- Indexes
-- member_id → to find all projects a user is part of
CREATE INDEX `IDX_PROJECT_MEMBER_MEMBER_ID` ON `project_member` (`member_id`);
-- position → useful if querying by member role/position within the project (e.g., filtering all "manager" roles)
CREATE INDEX `IDX_PROJECT_MEMBER_POSITION` ON `project_member` (`position`);
-- deleted_at → for filtering out soft-deleted memberships
CREATE INDEX `IDX_PROJECT_MEMBER_DELETED_AT` ON `project_member` (`deleted_at`);

```

## API 명세 (API Specifications)  
참고: [API 설계](https://www.notion.so/API-1d1177047bee80348377f9745ae24418?pvs=21)

## 프로젝트 관련 엔드포인트

### `POST /projects` : 새로운 프로젝트 생성

**권한:** JWT access token으로 사용자 인증

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더에서 `Authorization: Bearer {access_token}` 값을 추출하여 사용자 인증
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder`에서 로그인한 사용자 정보 조회
    2. **요청값 검증**
        - `added_members` 배열과 로그인 사용자 포함 총 인원이 8명 이하인지 확인
            
            `added_members.size + 1 <= 8` 로 검사
            
            → 초과 시 `400 Bad Request`
            
        - **로그인 사용자는 요청에서 제외되어도 자동으로 추가됨**
            
            → 그러므로 `added_members`에는 없어도 됨.
            
            단, **2명 이상일 경우**엔 로그인 사용자도 `position`을 반드시 제공해야 함. → 누락되면`400 Bad Request`
            
        - 각 멤버의 `nickname`에 해당하는 사용자가 실제 존재하는지 확인 (`memberRepository.existsByNicknameAndDeletedAtIsNull`)
            
            → 존재하지 않으면 `400 Bad Request`
            
        - `added_members`가 빈 배열이 아니라면(전체 인원이 2명 이상이라면) 로그인 사용자의 position 도 필수값으로 검증해야 함.
        - 멤버의 `position` 필드가 비어 있거나 null이면→ `400 Bad Request`
    3. **프로젝트 생성**
        - `projectRepository.save(...)`를 통해 프로젝트 엔티티 생성
        - 색상(`color`), 역할(`position`) 등은 값이 주어졌을 때만 설정 (현재는 선택 필드)
    4. **Project-Member 관계 저장**
        - 생성자 포함, 모든 멤버를 `ProjectMember` 엔티티로 저장 (`projectMemberRepository.saveAll(...)`)
        - 각 멤버별로 프로젝트 내 역할(position)도 함께 저장
    5. **AI 서버에 Wiki 전송**
        - BE 내부적으로 `aiService.saveProjectWiki(projectId, wikiDto)` 로
            
            `POST /ai/projects/wiki` 호출
            
        - wiki 저장 응답은 project 생성 응답에 포함하지 않고 단순 성공 여부만 체크함
    6. **알림 전송** 
        - 생성자를 제외한 초대된 멤버들에게 알림 전송 (`notificationService.sendProjectInvite(memberId, projectId)` 형태로)
        - 알림 전송은 내부 Notification API 호출 → 추후 MQ 방식으로 구성
    7. **응답 반환**
        - 프로젝트가 정상 생성되면 `201 Created` + 메시지 `"project_created"` 반환

**트랜잭션 처리:**

- 프로젝트 생성, 멤버 저장, 알림 전송 등은 모두 하나의 트랜잭션으로 묶어서 처리
    - 하나라도 실패하면 전체 롤백 (`@Transactional` 사용)
- Wiki 저장은 AI 서버로의 네트워크 호출이므로 DB 트랜잭션과는 별도 처리 (네트워크 실패 시 전체 프로젝트 생성은 롤백되지 않음)

### `GET /projects` : 로그인한 사용자가 속한 프로젝트 목록 조회

**권한:** JWT access token으로 사용자 인증

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - `Authorization: Bearer {access_token}`에서 토큰 추출
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder`를 통해 로그인한 사용자의 이메일 또는 식별자 조회
    2. **사용자 조회**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)`로 사용자 조회
        - 존재하지 않거나 탈퇴된 사용자인 경우 → `403 Unauthorized`
    3. **참여한 프로젝트 조회**
        - `projectMemberRepository.findByMemberId(memberId)`를 통해 사용자가 참여한 프로젝트 목록 조회
        - soft delete된 프로젝트 제외 (`project.deletedAt is null` 만 조회)
    4. **프로젝트별 정보 구성**
        - 각 프로젝트에 속한 멤버 리스트 조회 (프로필 이미지, 닉네임 포함)
        - 로그인한 사용자를 포함한 전체 멤버 정보를 구성하여 응답 객체로 매핑
    5. **응답 반환**
        - 프로젝트 목록과 각 프로젝트별 멤버 리스트 포함
        - 응답 형태: `200 OK`, message: `"project_list"`, data: 프로젝트 배열

### `GET /projects/{project_id}`: 특정 프로젝트의 상세 정보 조회

**권한:** JWT access token으로 사용자 인증, **프로젝트 작성자**만 조회 가능

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더에서 `Authorization: Bearer {access_token}` 추출
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder`를 사용해 로그인 사용자 정보 조회
    2. **로그인 사용자 조회**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)`로 사용자 조회
        - 없으면 `403 Unauthorized`
    3. **프로젝트 존재 여부 확인**
        - `projectRepository.findByIdAndDeletedAtIsNull(projectId)`로 프로젝트 조회
        - 없으면 `400 Bad Request`
    4. **작성자 권한 검증**
        - 조회된 프로젝트의 작성자(`project.createdBy`)와 로그인 사용자 ID 비교
        - 불일치 시 403 Forbidden
    5. **프로젝트 멤버 정보 조회**
        - `projectMemberRepository.findByProjectId(projectId)`로 멤버 리스트 조회
        - 각 멤버의 닉네임, 프로필 이미지, 포지션을 포함
    6. wiki 정보 조회
        - 내부 API (`GET /projects/{project_id}/wiki`) 호출하여 wiki 정보도 함께 가져와 응답 데이터에 포함
    7. **응답 객체 구성, 반환**
        - 프로젝트 제목, 프로젝트 멤버 리스트 포함한 DTO 생성
        - `200 OK`  + 메시지 `"project_fetched"`와 함께 프로젝트 정보 목록 반환

### `PATCH /projects/{project_id}`: 프로젝트 정보 수정

**권한:** JWT access token으로 사용자 인증, **프로젝트 작성자만 수정 가능**

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더에서 `Authorization: Bearer {access_token}` 추출
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder`를 통해 로그인한 사용자 정보 조회
    2. **로그인 사용자 및 프로젝트 조회**
        - `memberRepository.findByEmailAndDeletedAtIsNull(email)` → 사용자 조회
        - `projectRepository.findByIdAndDeletedAtIsNull(projectId)` → 프로젝트 존재 확인
        - 로그인한 사용자가 해당 프로젝트의 작성자인지 확인 (project.member_id와 일치하는지 확인)
            
            → 아니면 `403 Forbidden`
            
    3. **요청값 유효성 검증**
        - `title`이 비어있을 경우 → `400 Bad Request`
        - `members` 총 인원이 8명을 초과할 경우 → `400 Bad Request`
        - 모든 `member_id`가 유효한 사용자여야 함 → 존재하지 않으면 `400`
        - 모든 멤버의 `position` 필드가 비어있으면 안 됨
        - 로그인 사용자가 멤버 목록에 포함되어야 함
        - 필요시 기존 멤버에서 제외된 인원은 `projectMember`에서 soft delete 처리
    4. **프로젝트 정보 수정**
        - `title`, `color`, `position` 등의 필드를 업데이트 후 `projectRepository.save(...)`
    5. **멤버 업데이트 처리**
        - 기존 `projectMember` 목록과 비교하여:
            - 새로 추가된 멤버는 추가 저장
            - 제거된 멤버는 soft delete 처리 또는 제외
        - 로그인 사용자의 `position`도 함께 갱신
    6. **Wiki 수정 요청**
        - 요청 바디에 `wiki` 필드가 존재할 경우:
            - 내부적으로 `aiService.updateProjectWiki(projectId, wikiDto)` 호출
            - 실제 호출은 `PATCH /projects/{project_id}/wiki` 내부 API로 진행됨
            - wiki 저장 성공 여부만 확인 (실패 시 rollback 또는 에러 처리 가능)
    7. **응답 반환**
        - 성공 시 `200 OK` + `"project_updated"` 메시지와 함께 수정된 프로젝트 정보 반환
- **트랜잭션 처리:**
    - 프로젝트 수정, 알림 전송 등은 모두 하나의 트랜잭션으로 묶어서 처리
    - 하나라도 실패하면 전체 롤백 (`@Transactional` 사용)
    - Wiki 수정은 AI 서버로의 네트워크 호출이므로 DB 트랜잭션과는 별도 처리 (네트워크 실패 시 전체 프로젝트 생성은 롤백되지 않음)

### `DELETE /projects/{project_id}`: 프로젝트 삭제

**권한:** JWT access token으로 사용자 인증, **프로젝트 생성자만 삭제 가능**

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더에서 `Authorization: Bearer {access_token}` 값을 추출하여 사용자 인증
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder`를 통해 로그인 사용자 정보 확인
    2. **프로젝트 및 권한 검증**
        - `projectRepository.findByIdAndDeletedAtIsNull(projectId)`로 프로젝트 존재 여부 확인
        - 프로젝트 생성자와 현재 로그인 사용자가 일치하는지 확인
        → 일치하지 않으면 `403 Forbidden`
    3. **프로젝트 소프트 삭제 처리**
        - 프로젝트의 `deletedAt` 필드를 현재 시간으로 설정하여 소프트 딜리트
        - 관련된 `ProjectMember`, 일정 등 연관 데이터도 함께 처리 (필요 시 cascade or 별도 soft-delete 처리)
    4. **알림 전송**
        - 프로젝트 구성원 전체에게 **삭제 알림 전송 이벤트 발행**
        - 메시지 큐 또는 내부 Notification API 사용 (`notificationService.sendProjectDeleted(...)` 등)
    5. **응답 반환**
        - 삭제 성공 시 `204 No Content` 응답 반환 (본문 없음)
- **트랜잭션 처리:**
    - 프로젝트 삭제, 알림 전송 등은 모두 하나의 트랜잭션으로 묶어서 처리, 하나라도 실패하면 전체 롤백 (`@Transactional` 사용)
    

<aside> 

Wiki 관련 처리를 담당하는 backend에서 내부 api들 

(`POST /projects/{project_id}/wiki`, `GET /projects/{project_id}/wiki`, `PATCH /projects/{project_id}/wiki`)

</aside>

### `POST /projects/{project_id}/wiki` : 프로젝트 Wiki 최초 생성

**권한:** JWT access token으로 사용자 인증, **프로젝트 생성자만 가능**

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - `Authorization` 헤더에서 토큰 추출 → 사용자 인증
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder` 사용해 사용자 정보 조회
    2. **프로젝트 검증**
        - `projectRepository.findByIdAndDeletedAtIsNull(...)` 호출하여 프로젝트 유효성 확인
        - 생성자와 요청자 일치 여부 검증 → 불일치 시 `403 Forbidden`
    3. **AI 서버에 Wiki 생성 요청**
        - `aiService.createProjectWiki(projectId, wikiDto)` 호출
        - 요청값 예시:
            
            ```json
            {
              "project_id": 1,
              "content": "프로젝트 개요...",
              "created_at": "2025-04-26T10:00:00"
            }
            ```
            
    4. **응답 처리**
        - AI 서버 응답이 성공이면 `201 Created` 반환
        - 실패 시 적절한 예외 처리 및 에러 응답

### `GET /projects/{project_id}/wiki` : 프로젝트 Wiki 조회

**권한:** JWT access token으로 사용자 인증, **프로젝트 생성자만 가능**

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증 및 사용자 정보 조회**
    2. **프로젝트 접근 권한 검증**
        - 프로젝트 존재 및 생성자 여부 확인
    3. **AI 서버에서 Wiki 조회**
        - `aiService.getProjectWiki(projectId)` 호출
        - 응답값 예시:
            
            ```json
            {
              "content": "프로젝트 개요...",
              "created_at": "2025-04-26T10:00:00"
            }
            
            ```
            
    4. **결과 반환**
        - `200 OK` + wiki 데이터 반환

### `PATCH /projects/{project_id}/wiki` : 프로젝트 Wiki 수정

**권한:** JWT access token으로 사용자 인증, **프로젝트 생성자만 가능**

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증 및 사용자 정보 조회**
    2. **프로젝트 접근 권한 검증**
    3. **AI 서버로 수정 요청 전달**
        - `aiService.updateProjectWiki(projectId, wikiDto)` 호출
        - 요청값 예시:
            
            ```json
            {
              "content": "수정된 위키 내용...",
              "updated_at": "2025-04-26T11:00:00"
            }
            
            ```
            
    4. **결과 처리**
        - AI 서버 응답을 기반으로 `200 OK` 또는 예외 처리

## **사용 기술 (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

## **이외 고려사항들 (Other Considerations) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

인덱스를 사용하는 것을 고려했나요?
페이지네이션을 고려했나요?

## **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계나 구현 과정에서 아직 결정되지 않았거나, 다른 팀/동료의 의견이 필요한 부분을 명시합니다.
- 협업을 촉진하고, 기술적인 결정에 대한 합의를 이끌어내는 데 도움을 줍니다.
</aside>

wiki 저장 실패해도 프로젝트 생성은 성공으로 처리할지, 아니면 실패로 반환할지 정책에 따라 Optional 처리

## **용어 정의 (Glossary) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

# Notification 테크 스펙
## **배경 (Background)**

알림 기능은 version2+부터 추가될 기능입니다.

사용 사례: 프로젝트 초대(및 수락/거절), 프로젝트 스케줄 추가/변경/삭제

## **목표가 아닌 것 (Non-goals) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

현재는 푸시 알림을 구현할 계획은 없습니다.

## **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트를 어떻게 구현할 것인지 구체적인 기술 계획을 담습니다.
- API 명세, 데이터베이스 스키마(ERD), 시스템 구조, 사용 기술 등을 명시하여 개발자들이 참조할 수 있도록 합니다.
- 기술적인 결정과 그 근거를 기록하여 추후 유지보수나 변경 시 참고 자료로 활용됩니다.
</aside>

## **데이터베이스 스키마 (ERD)**

notification table

![image (8)](https://github.com/user-attachments/assets/72a1a347-aa81-4d54-8b57-389e647f916a)


DDL

```sql
-- Notification Table
-- Stores notifications sent to users

CREATE TABLE `notification` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented notification ID',
    `sender_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the sender of the notification',
    `receiver_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the receiver of the notification',
    `project_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the project',
    `template_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the notification template',
    `type` VARCHAR(20) NOT NULL COMMENT 'Notification type (e.g., PROJECT_INVITE, PROJECT_REMOVED)',
    `payload` JSON NULL COMMENT 'Additional information required for the notification (e.g., time, title)',
    `is_processed` BOOLEAN NULL COMMENT 'Indicates if the notification has been processed (NULL for non-invite notifications)',
    `invite_status` VARCHAR(20) NULL COMMENT 'Status of the invitation if applicable (e.g., PENDING, ACCEPTED, REJECTED)',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Timestamp of creation',
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Timestamp of last update',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',

    -- Constraints
    CONSTRAINT `PK_NOTIFICATION` PRIMARY KEY (`id`),
    CONSTRAINT `FK_MEMBER_TO_NOTIFICATION_1` FOREIGN KEY (`sender_id`) REFERENCES `member` (`id`),
    CONSTRAINT `FK_MEMBER_TO_NOTIFICATION_2` FOREIGN KEY (`receiver_id`) REFERENCES `member` (`id`),
    CONSTRAINT `FK_PROJECT_TO_NOTIFICATION` FOREIGN KEY (`project_id`) REFERENCES `project` (`id`),
    CONSTRAINT `FK_NOTIFICATION_TEMPLATE_TO_NOTIFICATION` FOREIGN KEY (`template_id`) REFERENCES `notification_template` (`id`)
);

-- Indexes
-- type → to efficiently query notifications based on type (e.g., invite, schedule)
CREATE INDEX `IDX_NOTIFICATION_TYPE` ON `notification` (`type`);
-- deleted_at → for filtering out soft-deleted notifications
CREATE INDEX `IDX_NOTIFICATION_DELETED_AT` ON `notification` (`deleted_at`);
-- is_processed → to track if notifications have been processed
CREATE INDEX `IDX_NOTIFICATION_IS_PROCESSED` ON `notification` (`is_processed`);
-- invite_status → to filter notifications related to invitation status
CREATE INDEX `IDX_NOTIFICATION_INVITE_STATUS` ON `notification` (`invite_status`);

```

notification_template table

![image (9)](https://github.com/user-attachments/assets/1ac65d8b-ecaa-4fa5-aec6-e96047f54484)


DDL

```sql
-- Notification Template Table
-- Stores predefined notification templates

CREATE TABLE `notification_template` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented template ID',
    `template` TEXT NOT NULL COMMENT 'The template content, e.g., "{start_time}부터 예정된 {title}이 삭제되었습니다."',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Timestamp of template creation',

    -- Constraints
    CONSTRAINT `PK_NOTIFICATION_TEMPLATE` PRIMARY KEY (`id`)
);

-- Indexes
-- created_at → to efficiently query templates based on their creation date
CREATE INDEX `IDX_NOTIFICATION_TEMPLATE_CREATED_AT` ON `notification_template` (`created_at`);
-- template → if you frequently search by the template text
CREATE INDEX `IDX_NOTIFICATION_TEMPLATE_TEMPLATE` ON `notification_template` (`template`);
```

## API 명세 (API Specifications)  
참고: [API 설계](https://www.notion.so/API-1d1177047bee80348377f9745ae24418?pvs=21)

### `GET /notifications`: 사용자의 알림 목록을 조회

**권한:** JWT access token으로 사용자 인증

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더에서 `Authorization: Bearer {access_token}` 값을 추출하여 사용자 인증
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder`에서 로그인한 사용자 정보 조회
        - 사용자가 인증되지 않았거나 알림에 접근할 권한이 없는 경우 → `403 Forbidden`
    2. **알림 목록 조회**
        - `notificationRepository.findByUserIdAndDeletedAtIsNull(userId)`를 호출하여 해당 사용자에게 전송된 알림 목록 조회
        - `is_processed`가 `false`인 알림만 조회
        - 조회된 알림에서 하루 이상 지난 초대 알림은 제외 (매일 새벽 2시에 삭제 작업 수행)
    3. **알림 응답**
        - 알림 목록을 `200 OK`로 반환
        - 예시 응답:
            
            ```json
            {
              "message": "notifications_fetched",
              "data": [
                {
                  "notification_id": 101,
                  "project_id": 12,
                  "sender_nickname": "elon",
                  "message": "Looper 프로젝트에 초대되었습니다.",
                  "is_processed": false,
                  "invite_status": "pending",
                  "created_at": "2025-04-08T10:24:00"
                },
                {
                  "notification_id": 102,
                  "project_id": 13,
                  "sender_nickname": "bob",
                  "message": "2025년 4월 1일에 예정되었던 Networking Day가 취소되었습니다.",
                  "created_at": "2025-04-07T18:10:00"
                }
              ]
            }
            
            ```
            
    4. **삭제 처리**
        - 초대 알림이 아니고 하루 이상 지난 알림은 삭제 처리 (매일 새벽 2시에 자동 삭제)
    5. **예외 처리**
        - `400 Bad Request`: 잘못된 요청 형식 (잘못된 파라미터 등)

### `PATCH /notifications/{notification_id}`: 알림 처리 상태를 업데이트

**권한:** JWT access token으로 사용자 인증

**구현 상세:**

- **처리 로직:**
    1. **Access Token 인증**
        - 요청 헤더에서 `Authorization: Bearer {access_token}` 값을 추출하여 사용자 인증
        - `@AuthenticationPrincipal` 또는 `SecurityContextHolder`에서 로그인한 사용자 정보 조회
    2. **알림 존재 여부 확인**
        - `notificationRepository.findById(notificationId)`를 호출하여 알림이 존재하는지 확인
        - 존재하지 않으면 `400 Bad Request` 또는 `404 Not Found` 반환
    3. **알림 상태 업데이트**
        - 알림 상태(`is_processed`)를 `true`로 업데이트하여 해당 알림이 처리되었음을 표시
        - 예시:
            
            ```json
            {
              "notification_id": 12,
              "project_id": 12,
              "sender_nickname": "elon",
              "message": "'OO프로젝트'에 초대되었습니다.",
              "is_processed": true,
              "invite_status": "pending",
              "created_at": "2025-04-09T12:00:00"
            }
            
            ```
            
        - `notificationRepository.save(notification)`를 통해 상태 변경을 저장
    4. **응답 반환**
        - 상태 업데이트 후 `200 OK`로 응답
        - 알림의 최종 상태를 반환
    5. **예외 처리**
        - `400 Bad Request`: 잘못된 알림 ID 요청
        - `403 Forbidden`: 사용자가 인증되지 않았거나 알림을 처리할 권한이 없는 경우

### 트랜잭션 관리

- **알림 조회 및 상태 업데이트 시 트랜잭션 관리:**
    - 알림을 조회하거나 처리 상태를 업데이트하는 로직은 **단일 트랜잭션** 내에서 처리되어야 합니다.
    - 예를 들어, 알림 상태를 변경하는 `PATCH` 요청 시, `notificationRepository.save(notification)` 호출 전에 트랜잭션이 활성화되어야 하며, 오류가 발생하면 전체 트랜잭션이 롤백됩니다.
    - Spring의 `@Transactional` 어노테이션을 사용하여 트랜잭션을 처리합니다.

## **사용 기술 (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

Kafka

## **이외 고려사항들 (Other Considerations) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

## **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계나 구현 과정에서 아직 결정되지 않았거나, 다른 팀/동료의 의견이 필요한 부분을 명시합니다.
- 협업을 촉진하고, 기술적인 결정에 대한 합의를 이끌어내는 데 도움을 줍니다.
</aside>

## **용어 정의 (Glossary) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

# Plan 테크 스펙

## **배경 (Background)**

version3에 구현할 기능으로, 챗봇과의 대화를 통해 공부/운동에 대한 맞춤형 장기 계획을 세울 수 있습니다. 이를 캘린더에 개인 스케줄에 반영할 수 있습니다.

## **목표가 아닌 것 (Non-goals) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

이전 대화 조회 기능은 계획하고 있지 않습니다.

챗봇과의 대화 처리는 모두 AI(DB 저장, 응답 생성 등)에서 처리합니다. 

## **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트를 어떻게 구현할 것인지 구체적인 기술 계획을 담습니다.
- API 명세, 데이터베이스 스키마(ERD), 시스템 구조, 사용 기술 등을 명시하여 개발자들이 참조할 수 있도록 합니다.
- 기술적인 결정과 그 근거를 기록하여 추후 유지보수나 변경 시 참고 자료로 활용됩니다.
</aside>

## **데이터베이스 스키마 (ERD)**

plan table

![image (10)](https://github.com/user-attachments/assets/35f3f310-6b51-48ba-93f4-9b0d8f316e8f)


DDL

```sql
-- Plan Table
-- Stores plans created by members

CREATE TABLE `plan` (
    `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT 'Primary key, auto-incremented plan ID',
    `member_id` BIGINT NOT NULL COMMENT 'Foreign key referencing the member who created the plan',
    `title` VARCHAR(100) NOT NULL COMMENT 'Title of the plan',
    `type` VARCHAR(20) NOT NULL COMMENT 'Type of plan (e.g., study, exercise, reading)',
    `start_date` DATE NOT NULL COMMENT 'Plan start date',
    `end_date` DATE NOT NULL COMMENT 'Plan end date',
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Timestamp of plan creation',
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Timestamp of last update',
    `deleted_at` TIMESTAMP NULL DEFAULT NULL COMMENT 'Soft delete timestamp',

    -- Constraints
    CONSTRAINT `PK_PLAN` PRIMARY KEY (`id`),
    CONSTRAINT `FK_MEMBER_TO_PLAN` FOREIGN KEY (`member_id`) REFERENCES `member` (`id`)
);

-- Indexes
-- deleted_at → to efficiently filter out soft-deleted plans
CREATE INDEX `IDX_PLAN_DELETED_AT` ON `plan` (`deleted_at`);
-- member_id → to quickly retrieve all plans belonging to a specific member
CREATE INDEX `IDX_PLAN_MEMBER_ID` ON `plan` (`member_id`);
```

## API 명세 (API Specifications)  
참고:[API 설계](https://www.notion.so/API-1d1177047bee80348377f9745ae24418?pvs=21)

개인 스케줄과 동일하게 관리됩니다. 다만 `POST /user/schedules`, `PATCH /user/schedules/{id}`의 response에서 is_ai_recommended=true로 반환됩니다. 


[[Schedule 테크 스펙](https://www.notion.so/Schedule-1de177047bee80268ecee8a301fcf30e?pvs=21)](https://www.notion.so/Schedule-1de177047bee80268ecee8a301fcf30e?pvs=21) 참고

### `POST /user/chats` : 챗봇과의 대화 요청 전송

- **권한**: JWT access token으로 사용자 인증

구현 상세: 

- **처리 로직:**
    1. **Access Token 인증**
    2. **요청값 유효성 검사**
        - message 필수, 길이 제한 등
    3. **AI 서버로 POST 요청 전송**
        - `POST /ai/user/chats`
        - 전달값: 사용자 ID, message
    - **AI 서버로부터 응답 수신**
        - bot_reply 텍스트 수신
    1. **응답 반환**
- 트랜잭션 처리:
    
    BE에서는 별도의 트랜잭션 처리가 필요 없음
    
    모든 저장 및 응답 생성은 AI 서버에서 수행되므로 BE는 단순 프록시 역할을 함
    

### `GET /user/chats` : 챗봇 대화 내용 조회

- **권한**: JWT access token으로 사용자 인증

구현 상세: 

- **처리 로직:**
    1. Access Token 인증
    2. 사용자의 해당 프로젝트 접근 권한 확인
    3. AI 서버에 GET 요청 전송
        - 예: `GET /ai/user/chats`
    4. AI 서버로부터 대화 목록 수신
    5. 응답 형태로 가공하여 반환

## **사용 기술 (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

## **이외 고려사항들 (Other Considerations) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

## **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 설계나 구현 과정에서 아직 결정되지 않았거나, 다른 팀/동료의 의견이 필요한 부분을 명시합니다.
- 협업을 촉진하고, 기술적인 결정에 대한 합의를 이끌어내는 데 도움을 줍니다.
</aside>

## **용어 정의 (Glossary) (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.
- 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>