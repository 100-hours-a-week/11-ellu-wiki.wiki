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