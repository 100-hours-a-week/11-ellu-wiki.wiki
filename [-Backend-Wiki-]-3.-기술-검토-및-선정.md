<h2>서비스 소개</h2>
<h3>개요</h3>
<ul>
<li><strong>목표</strong>: 일정 기반 협업 도구 개발</li>
<li><strong>핵심 기능</strong>:
<ul>
<li>캘린더 기반 일정 추가/수정/삭제</li>
<li>회의록 업로드 시 AI 기반 일정 추천</li>
<li>실시간 일정 공유</li>
<li>개인 및 팀 프로젝트 관리</li>
<li>버전 2: 챗봇을 통한 맞춤형 일정 생성</li>
</ul>
</li>
</ul>
<p>저희 서비스는 캘린더 기반의 일정관리, 협업 툴입니다.</p>
<p>회의록을 업로드하면 AI가 세부일정을 추천해주고, 이를 캘린더에 반영할 수 있습니다. 개인 일정을 추가, 삭제, 수정하고 기록하는 일반적인 캘린더의 기능을 지원하며  일별, 주별, 월별, 연별 캘린더 모드가 지원됩니다. 또한 프로젝트를 생성하고 팀원을 닉네임으로 초대한 후, 프로젝트 캘린더를 운영할 수 있습니다. 이때 프로젝트는 개인 프로젝트로도 사용할 수 있습니다.</p>
<p>version2에서는 프로젝트 캘린더에서 프로젝트 생성자가 프로젝트별로 회의록을 업로드하여 팀원들에게 일정을 할당할 수 있습니다. 또한 version2에서는 챗봇과의 대화를 통해 사용자 맞춤형 장기 공부/운동 계획을 세우고 이를 캘린더에 반영할 수 있습니다.</p>
<p><strong>자바 버전</strong></p>
<p><strong>왜 kafka, redis여야 하는가.</strong></p>
<h3>1. 언어: <strong>Java 17</strong></h3>
<p>Java는 안정성과 성능 측면에서 백엔드 개발에 적합한 언어로, Spring 생태계와의 높은 호환성을 가지고 있습니다. 특히 Java 17은 LTS(Long-Term Support) 버전으로 안정성이 검증되어 있어 장기적인 유지보수 및 운영에 유리합니다. 최근 JDK에서 제공하는 기능(예: 패턴 매칭, 레코드 등)도 적용 가능하여 코드의 간결성과 가독성을 높일 수 있습니다.</p>
<hr>
<h3>2. 프레임워크: <strong>Spring Boot</strong></h3>
<p>Spring Boot는 빠른 애플리케이션 구동과 설정 자동화, 내장 서버를 지원하여 개발 생산성을 크게 향상시킵니다. 캘린더 기반의 일정관리, 사용자 인증, 일정 알림 등 다양한 기능 구현에 필요한 Spring 생태계(Scheduling, JPA, Security 등)와의 통합이 용이합니다. 운영 환경에서도 Spring Boot의 내장 톰캣과 Actuator를 통해 모니터링 및 배포가 간편합니다.</p>
<hr>
<h3>3. <strong>보안: Spring Security + JWT + Redis</strong></h3>
<p>개인 및 팀 프로젝트에서 사용자 인증 및 권한 관리는 필수적입니다. Spring Security는 Role 기반 접근 제어, OAuth2, JWT 기반 인증 구조 등 보안 정책 구현에 최적화된 프레임워크입니다. Redis와 연동하여 토큰 유효성 검증 및 세션 관리 로직을 유연하게 구성할 수 있습니다.</p>
<hr>
<h3>4. <strong>Redis</strong></h3>
<p>Redis는 인메모리 데이터 저장소로 빠른 읽기/쓰기 속도를 제공하여 다음과 같은 요구사항에 적합합니다.</p>
<ul>
<li>빠른 데이터 접근 필요(예: 알림, 토큰 저장 등)</li>
<li>Pub/Sub 기반 실시간 알림 처리에 적합</li>
<li>경량 캐시 저장소로서도 활용 가능</li>
<li><strong>토큰 저장소</strong>: JWT 토큰을 Redis에 저장하여 빠른 인증/인가 처리를 수행하고, 로그아웃 및 토큰 블랙리스트 처리에 유용하게 사용됩니다.</li>
<li><strong>실시간 알림 처리</strong>: 일정 생성/수정/삭제 시 실시간 알림이 필요한데, Redis의 Pub/Sub 기능을 통해 효율적으로 이벤트를 처리할 수 있습니다.</li>
</ul>
<hr>
<h3>5. <strong>WebSocket</strong></h3>
<p>프로젝트 캘린더에서는 다수의 사용자가 동시 접속하여 일정을 공유하거나 수정할 수 있습니다. HTTP Polling이나 SSE(Server Sent Events)보다 <strong>양방향 통신에 최적화된 WebSocket</strong>을 채택함으로써, 일정 변경사항을 팀원들에게 실시간으로 반영할 수 있습니다. 이는 협업 도구로서의 즉시성 및 사용자 경험을 높이는 핵심 요소입니다.</p>
<hr>
<h3>6. 데이터베이스: MySQL</h3>
<p>MySQL은 다음과 같은 이유로 PostgreSQL 대비 본 프로젝트에 더 적합하다고 판단했습니다:</p>
<ul>
<li><strong>ORM(JPA/Hibernate)과의 호환성</strong>: 일부 기능(예: JSON 필드, 배열 등)에서는 PostgreSQL이 유리하지만, JPA 환경에서 일반적인 CRUD 중심의 구조에는 MySQL이 더 안정적으로 작동하며, 예외 상황도 적습니다.</li>
<li><strong>트랜잭션 처리</strong>: InnoDB 스토리지 엔진을 기반으로 안정적인 트랜잭션 처리를 보장하며, 데이터 무결성과 복구 측면에서도 충분히 검증된 안정성을 갖추고 있습니다.</li>
<li><strong>학습 곡선 및 운영 효율성</strong>:  MySQL에 익숙하여 쿼리 작성, 인덱싱, 트러블슈팅이 빠르게 가능하며 운영 이슈 대응 속도가 빠릅니다. 또한 단일 인스턴스 혹은 소규모 프로젝트 환경에서는 PostgreSQL 대비 관리 및 튜닝이 간단합니다.</li>
</ul>
<hr>
<h3>7. <strong>ORM: Spring Data JPA</strong></h3>
<ul>
<li><strong>선정 이유</strong>:
<ul>
<li>반복적인 SQL 작성 없이 도메인 중심의 데이터 접근 가능</li>
<li>트랜잭션 처리 및 쿼리 추상화로 유지보수 효율 향상</li>
</ul>
</li>
</ul>
<hr>
<h3>8. <strong>Message Queue (Kafka, Redis Streams)</strong></h3>
<p><strong>도입 배경 및 목적</strong></p>
<p>우리 서비스는 일정 기반 협업 도구로, 여러 사용자 간의 <strong>동시 작업, 비동기 이벤트 처리</strong>, 그리고 <strong>AI 기반 일정 추천/챗봇 응답 처리</strong>와 같은 다양한 이벤트 중심 기능을 포함하고 있습니다. 이때 Message Queue를 도입함으로써 <strong>시스템 간 느슨한 결합</strong>, <strong>확장성</strong>, <strong>내결함성</strong>, <strong>비동기 처리를 통한 사용자 경험 향상</strong>을 도모할 수 있습니다.</p>
<hr>
<h3>사용 시나리오 및 역할</h3>

| 시나리오 | 설명 | 적합한 MQ 기술 |
| -- | -- | -- |
| 1. 회의록 업로드 → AI 분석 → 일정 추천 | 회의록 파일 업로드 후 AI 모델이 백그라운드에서 분석을 수행하고, 분석 결과를 캘린더에 반영하는 구조 | Kafka→ 대용량 메시지 처리와 AI 분석 서비스 간 비동기 통신 | 
| 2. 실시간 일정 변경 이벤트 전파 | 캘린더에 일정이 생성/수정/삭제될 때, 팀원들에게 실시간으로 알림 전파 | Redis Pub/Sub→ 빠른 실시간 전파에 적합
| 3. 챗봇과의 대화 처리 | 사용자의 챗봇 요청(예: 공부 계획 생성 등)을 별도 처리기로 위임하고, 완료 후 응답 | Kafka 또는 Redis Streams→ 챗봇 백엔드 분리 가능, 처리 지연 없이 응답 관리
| 4. 알림 서비스 분리 운영 | 일정 마감, 변경 등 이벤트에 대한 알림 전송을 MQ를 통해 별도 서비스에서 처리 | Kafka (또는 Redis Streams)
| 5. 로깅/분석 이벤트 전송 | 유저 액션, 챗봇 요청 등 트래픽 데이터 수집 후 로그 분석 | Kafka


<hr>
<p><strong>Kafka:</strong> AI 분석, 알림 전파, 챗봇 처리 등 <strong>비동기 처리 및 시스템 분리</strong></p>
<p><strong>Redis Pub/Sub:</strong> 실시간 일정 공유, 토큰 저장소 등 <strong>빠른 응답이 필요한 작업</strong></p>
<p><strong>SSE + WebFlux</strong>를 통해 챗봇 응답을 <strong>스트리밍 방식으로 자연스럽게 제공</strong></p>
<!-- notionvc: 3556cf77-429c-4ad4-9d86-79c6b8f8c7dc -->