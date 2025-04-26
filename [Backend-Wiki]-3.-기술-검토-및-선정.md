<h2>서비스 소개</h2>
<h3>개요</h3>
<ul>
<li><strong>목표</strong>: 일정 기반 협업 도구 개발</li>
<li><strong>핵심 기능</strong>:
<ul>
<li>캘린더 기반 일정 추가/수정/삭제</li>
<li>회의록 업로드 시 AI 기반 일정 추천</li>
<li>개인 및 팀 프로젝트 관리</li>
<li>버전 2: 프로젝트에 멤버 초대, 실시간 일정 공유</li>
<li>버전 2: 챗봇을 통한 맞춤형 일정 생성</li>
</ul>
</li>
</ul>
<p>저희 서비스는 캘린더 기반의 일정관리, 협업 툴입니다.</p>
<p>회의록을 업로드하면 AI가 세부일정을 추천해주고, 이를 캘린더에 반영할 수 있습니다. 개인 일정을 추가, 삭제, 수정하고 기록하는 일반적인 캘린더의 기능을 지원하며  일별, 주별, 월별, 연별 캘린더 모드가 지원됩니다. 또한 프로젝트를 생성하고 팀원을 닉네임으로 초대한 후, 프로젝트 캘린더를 운영할 수 있습니다. 이때 프로젝트는 개인 프로젝트로도 사용할 수 있습니다. version1에서는 개인 프로젝트로만 활용하다가 version2에서 초대 기능을 구현할 예정입니다.</p>
<p>version2에서는 프로젝트 캘린더에서 프로젝트 생성자가 프로젝트별로 회의록을 업로드하여 팀원들에게 일정을 할당할 수 있습니다. 또한 version2에서는 챗봇과의 대화를 통해 사용자 맞춤형 장기 공부/운동 계획을 세우고 이를 캘린더에 반영할 수 있습니다.</p>
<h3>1. 언어: <strong>Java 21</strong></h3>
<p>Java 8 (2014, LTS)</p>
<ul>
<li><strong>도입 기능</strong>: Lambda, Stream API, Default Methods, Optional</li>
<li><strong>장점</strong>: 함수형 프로그래밍 도입, 높은 호환성</li>
<li><strong>단점</strong>: 오래된 GC, 현대적 언어 기능 부족</li>
</ul>
<p>Java 11 (2018, LTS)</p>
<ul>
<li><strong>도입 기능</strong>: <code>HttpClient</code>, <code>var</code> for lambda, Nest-Based Access Control</li>
<li><strong>도구 변경</strong>: <code>javaws</code> 등 일부 도구 제거</li>
<li><strong>GC 향상</strong>: ZGC, G1GC 도입</li>
</ul>
<p>Java 17 (2021, LTS)</p>
<ul>
<li><strong>도입 기능</strong>: Sealed Classes, Pattern Matching (<code>instanceof</code>), Records</li>
<li><strong>보안/모듈</strong>: 강한 캡슐화, Security Manager 제거 예정</li>
<li><strong>Native 연동</strong>: Foreign Function &amp; Memory API (실험적)</li>
</ul>
<p>오라클의 라이선스 및 지원 정책에 따르면 Java SE 17의 이후 업데이트(예: 보안 패치, 버그 수정 등)는 이제 Java SE OTN License 하에서만 제공됩니다. 따라서 자유로운(permissive) 라이선스를 사용할 수 있는 Java 21이 가장 좋은 선택이라고 판단했습니다. <strong>기업이나 조직 입장에서는 지속적인 업데이트와 법적 안전성이 중요하고, Java 17보다 21으로 미리 전환하는 게 유지보수와 보안 면에서 훨씬 유리합니다.</strong></p>
<p>Java 21 (2023, LTS)</p>
<ul>
<li><strong>도입 기능</strong>:
<ul>
<li>Virtual Threads (Project Loom) → 경량 스레드로 고성능 처리</li>
<li>Pattern Matching for Switch, Record Patterns</li>
<li>Structured Concurrency (동시성 제어 간소화)</li>
<li>Foreign Function &amp; Memory API (최종화)</li>
</ul>
</li>
<li><strong>성능</strong>: GC, 스레드 모델 전반적 개선</li>
</ul>
<p>정리하자면 Java 11 이후 버전부터 <strong>성능 향상</strong>, <strong>GC 최적화</strong>, <strong>보안 강화</strong>가 지속되었고, 특히 Java 21은 <strong>현대적인 동시성 모델과 네이티브 연동 기능의 완성형</strong>이라는 점에서 가장 적합한 선택이라고 판단했습니다.</p>
<p>참고: <a href="https://medium.com/@a.r.m.monesan_9577/java-8-vs-java-11-vs-java-17-vs-java-21-a-comprehensive-comparison-aa4635f9c3fe">https://medium.com/@a.r.m.monesan_9577/java-8-vs-java-11-vs-java-17-vs-java-21-a-comprehensive-comparison-aa4635f9c3fe</a></p>
<hr>
<h3>2. 프레임워크: <strong>Spring Boot</strong></h3>
<p>Spring Boot는 빠른 애플리케이션 구동과 설정 자동화, 내장 서버를 지원하여 개발 생산성을 크게 향상시킵니다. 캘린더 기반의 일정관리, 사용자 인증, 일정 알림 등 다양한 기능 구현에 필요한 Spring 생태계(Scheduling, JPA, Security 등)와의 통합이 용이합니다. 운영 환경에서도 Spring Boot의 내장 톰캣과 Actuator를 통해 모니터링 및 배포가 간편합니다.</p>
<hr>
<h3>3. <strong>보안: Spring Security + JWT + Redis</strong></h3>
<p>개인 및 팀 프로젝트 관련 기능 등 많은 기능에서 사용자 인증 및 권한 관리는 필수적입니다. Spring Security는 Role 기반 접근 제어, OAuth2, JWT 기반 인증 구조 등 보안 정책 구현에 최적화된 프레임워크입니다. Redis와 연동하여 토큰 유효성 검증 및 세션 관리 로직을 유연하게 구성할 예정입니다. (redis에 리프레시 토큰 저장)</p>
<hr>
<h3>4. <strong>ORM: Spring Data JPA</strong></h3>
<ul>
<li><strong>선정 이유</strong>:
<ul>
<li>반복적인 SQL 작성 없이 도메인 중심의 데이터 접근 가능</li>
<li>트랜잭션 처리 및 쿼리 추상화로 유지보수 효율 향상</li>
</ul>
</li>
</ul>
<hr>
<h3>5. 데이터베이스:  PostgreSQL</h3>
<p>PostgreSQL은 본 프로젝트의 <strong>고도화된 일정 추천, 협업 기능</strong>, <strong>AI 기반 회의록 처리</strong>, <strong>챗봇 연동</strong>, 그리고 <strong>장기적인 기능 확장성</strong>을 고려했을 때 MySQL 대비 <strong>데이터 모델링 유연성, JSON 처리 성능, 분석 쿼리, 트랜잭션 안정성</strong>에서 명확한 우위를 가지고 있어 본 프로젝트에 더 적합하다고 판단했습니다.</p>
<hr>
<h3>6. <strong>Redis</strong></h3>
<p>Redis는 인메모리 데이터 저장소로 빠른 읽기/쓰기 속도를 제공하여 다음과 같은 요구사항에 적합합니다.</p>
<ul>
<li>빠른 데이터 접근 필요(예: 알림, 토큰 저장 등)</li>
<li>Pub/Sub 기반 실시간 알림 처리에 적합</li>
<li>경량 캐시 저장소로서도 활용 가능</li>
</ul>
<p>저희 서비스에서는 아래 두 경우에 사용하려고 합니다.</p>
<ul>
<li><strong>토큰 저장소</strong>: JWT 토큰을 Redis에 저장하여 빠른 인증/인가 처리를 수행하고, 로그아웃 및 토큰 블랙리스트 처리에 유용하게 사용됩니다.</li>
<li><strong>실시간 알림 처리</strong>: 일정 생성/수정/삭제 시 실시간 알림이 필요한데, Redis의 Pub/Sub 기능을 통해 효율적으로 이벤트를 처리할 수 있습니다.(version2)</li>
</ul>
<p>알림은 PostgreSQL에도 저장이 됩니다.(Redis Pub/Sub + DB 병행. 이벤트 발생 시 로그인 되어 있는 상태였다면  알림이 전송되고, 로그아웃되어 있는 상태였다면 로그인했을 때 조회를 해서 알림을 조회.)</p>
<hr>
<h3>7. <strong>Message Queue (Kafka)</strong></h3>
<p><strong>도입 배경 및 목적</strong></p>
<p>우리 서비스는 일정 기반 협업 도구로, 여러 사용자 간의 <strong>동시 작업, 비동기 이벤트 처리</strong>, 그리고 <strong>AI 기반 일정 추천/챗봇 응답 처리</strong>와 같은 다양한 이벤트 중심 기능을 포함하고 있습니다. 이때 Message Queue를 도입함으로써 <strong>시스템 간 느슨한 결합</strong>, <strong>확장성</strong>, <strong>내결함성</strong>, <strong>비동기 처리를 통한 사용자 경험 향상</strong>을 도모하고자 합니다.</p>

역할 | Version 2 | Version 3 | Version 4(가능하다면)
-- | -- | -- | --
MQ (내부 메시지) | Redis Pub/Sub + PostgreSQL 저장 | Kafka (알림, 챗봇) | Kafka (주요 메시지), Redis (보완용)
클라이언트 통신 | Polling | Polling | WebSocket
핵심 추가 | 일정/알림 → Redis | 챗봇 → Kafka | WebSocket 도입

**Version 2 (초기 MVP: Redis Pub/Sub + Polling + PostgreSQL 저장)**

| 시나리오 | 설명 | 사용 기술 | MQ 선택 이유 |
| -- | -- | -- | -- |
| 1. 회의록 → AI 분석 → 일정 추천 | 사용자가 회의록 업로드 → 백엔드 AI 분석 → 일정 추천 결과 반환 | REST API (동기 처리) | MQ 사용 없음 (즉시성 필요하고 흐름이 단순함)|
| 2. 실시간 일정 변경 이벤트 전파 | 일정 생성/수정/삭제 시 팀원에게 전파 | Redis Pub/Sub (서버 간)Polling (클라이언트)PostgreSQL 저장 | Redis는 빠르고 간단한 브로드캐스트에 적합PostgreSQL은 알림 기록용 |
| 3. 챗봇 처리 | 아직 미포함 | - | - |
| 4. 알림 서비스 분리 운영 | 초대/마감/변경 등 이벤트에 대한 알림 발송 | Redis Pub/Sub (알림 트리거)Polling (클라이언트)PostgreSQL 저장 | Kafka 도입 전이라 Redis로 간단히 처리알림 기록은 PostgreSQL로 보완 |

> Redis는 실시간 전파 / PostgreSQL은 기록용 / Polling은 간단 UX용
---
Version 3 (기능 확장: Kafka 도입 + Polling 유지). 
| 시나리오 | 설명 | 사용 기술 | MQ 선택 이유 |
| -- | -- | -- | -- |
| 1. 회의록 → AI 분석 → 일정 추천 | 변경 없음. 즉시 응답이 중요하고 단순한 처리 흐름이므로 유지 |   |  
| 2. 실시간 일정 변경 이벤트 전파 | 일정 변경 발생 시 서버 간 전파 및 사용자에 전달 | Kafka (내부 처리용)Polling (클라이언트)PostgreSQL 유지 | Kafka 도입으로 안정성↑, 다양한 이벤트 처리 가능Polling은 계속 사용 |
| 3. 챗봇 처리 | 챗봇 요청을 Kafka로 분리 처리, 결과 저장 | Kafka QueuePolling (결과 전달)PostgreSQL 기록 | 챗봇 로직을 독립 처리기로 분리 가능, 다양한 처리 확장 가능 |
| 4. 알림 서비스 분리 운영 | 이벤트 발생 시 알림 메시지 Kafka로 전파 → 알림 전송기 처리 | Kafka (알림 큐)Polling (클라이언트)PostgreSQL 저장 | 안정적인 큐잉 가능, 알림 기록 관리에 적합, 다양한 소비자 확장 가능 |

> Kafka로 확장성과 신뢰성 확보, Polling은 유지 / PostgreSQL은 기록 기능 유지

<p><strong>1. 회의록 업로드 → AI 분석 → 일정 추천</strong></p>
<ul>
<li>사용자가 회의록을 업로드하면, AI 모델이 분석을 수행하고 분석 결과를 기반으로 일정을 추천합니다.</li>
<li>이 과정은 <strong>즉시 응답</strong>이 중요하고, <strong>분석 로직이 비교적 간단</strong>하며, 사용자가 기다리는 시간이 최소화되어야 합니다.</li>
</ul>
<p><strong>Redis Pub/Sub을 쓰는 이유:</strong></p>
<ul>
<li><strong>빠른 응답</strong>을 제공해야 하므로, 동기 처리 방식으로 사용자가 회의록 업로드와 일정 추천을 바로 받을 수 있습니다.</li>
<li><strong>간단한 처리 흐름</strong>이므로 Redis Pub/Sub로 이벤트를 빠르게 전달하고, 클라이언트에 실시간 알림을 보내는 방식이 적합합니다.</li>
<li>AI 분석 로직 자체는 <strong>동기식으로 처리</strong>하여 즉시 응답을 주되, 추가 로직이나 알림은 <strong>Redis Pub/Sub</strong>을 통해 실시간 전파가 가능합니다.</li>
</ul>
<p><strong>비교</strong></p>
<ul>
<li><strong>Kafka</strong>: Kafka는 메시지 큐를 통해 비동기적으로 처리하는 방식인데, 이 경우 사용자가 기다리는 시간을 최소화해야 하기 때문에 Kafka를 도입하면 약간의 <strong>지연</strong>이 발생할 수 있습니다. 즉시성을 요구하는 기능에서는 적합하지 않습니다.</li>
<li><strong>PostgreSQL</strong>: 데이터 저장을 위해 사용하지만, 메시지 전파를 위한 <strong>실시간 큐</strong>로는 적합하지 않습니다. 따라서 AI 분석을 기다리는 동안의 처리에는 사용되지 않습니다.</li>
</ul>
<p><strong>2. 실시간 일정 변경 이벤트 전파 (공유 캘린더)</strong></p>
<ul>
<li>일정 변경이 있을 때, 팀원들에게 실시간으로 알림을 전파해야 합니다.</li>
<li><strong>실시간</strong> 처리와 <strong>다수의 클라이언트</strong>가 동시에 알림을 받을 수 있어야 합니다.</li>
</ul>
<p><strong>Redis Pub/Sub을 쓰는 이유:</strong></p>
<ul>
<li><strong>빠른 실시간 전파</strong>가 필요한 경우에 Redis Pub/Sub가 <strong>저지연</strong>으로 적합합니다. <strong>속도가 중요한</strong> 실시간 알림 전파에 매우 효율적입니다.</li>
<li>일정 변경 이벤트가 발생하면 Redis를 통해 <strong>모든 클라이언트에게 빠르게 전파</strong>됩니다. 상태 저장이 필요 없고, 메시지 전파만 하면 되기 때문에 Redis Pub/Sub이 이상적입니다.</li>
<li><strong>PostgreSQL</strong>은 알림 기록을 저장하는 데 사용되고, <strong>실시간 알림 전파</strong>에는 Redis Pub/Sub이 더 나은 선택입니다.</li>
</ul>
<p><strong>비교</strong></p>
<ul>
<li><strong>Kafka</strong>: Kafka는 대규모 분산 시스템에서 안정성 및 내구성을 제공합니다. 그러나 <strong>즉시성</strong>이 필요한 실시간 알림에는 Redis보다 <strong>상대적으로 느릴 수</strong> 있습니다. 메시지 전파에 있어서의 실시간성 측면에서는 Redis가 더 적합합니다.</li>
</ul>
<p><strong>3. 챗봇과의 대화 처리</strong></p>
<ul>
<li>사용자가 대화 요청을 보내면 AI가 처리하는 챗봇입니다. 챗봇은 다양한 기능을 제공할 수 있으며, 시간이 걸릴 수 있습니다 (몇 초 ~ 수십 초).</li>
<li>다양한 모듈을 추가하고, 각 기능별로 독립적인 처리가 필요할 수 있습니다.</li>
</ul>
<p><strong>Kafka를 쓰는 이유:</strong></p>
<ul>
<li><strong>챗봇 처리기 분리 (MSA)</strong>: Kafka를 사용하여 챗봇의 각 기능을 <strong>독립적인 마이크로서비스</strong>로 분리할 수 있습니다. 예를 들어, &quot;공부 계획 세우기&quot;와 &quot;운동 계획 세우기&quot;는 <strong>각각 독립적인 Consumer</strong>가 처리하도록 설계할 수 있습니다.</li>
<li><strong>비동기 큐 처리</strong>: 챗봇의 요청이 <strong>비동기적으로 큐잉</strong>되어 처리됩니다. 요청량이 많아도 Kafka가 <strong>순차적이고 안정적으로</strong> 메시지를 처리하여 손실 없이 서비스를 제공할 수 있습니다.</li>
<li>클라이언트는 Kafka와 직접 상호작용하지 않고, <strong>결과는 DB에 저장</strong>하거나 후속 알림으로 전달됩니다.</li>
</ul>
<p><strong>비교</strong></p>
<ul>
<li><strong>Redis Pub/Sub</strong>: Redis는 실시간 메시징에 적합하지만, 큐잉이나 비동기적 처리에서는 메시지의 <strong>휘발성</strong>으로 인해 처리 보장이 약할 수 있습니다. 또한 <strong>기능 분리</strong>가 필요하거나, <strong>비동기 소비자</strong>가 여러 개인 경우 Kafka가 더 적합합니다.</li>
</ul>
<p><strong>4. 알림 서비스 분리 운영</strong></p>
<ul>
<li>초대, 일정 마감, 변경 등 이벤트 발생 시, 사용자에게 알림을 전송해야 하는 서비스입니다.</li>
<li>알림은 비동기적으로 전송되며, 안정적인 큐잉이 필요합니다.</li>
</ul>
<p><strong>Kafka를 쓰는 이유:</strong></p>
<ul>
<li><strong>안정적인 큐잉</strong>: Kafka는 메시지를 <strong>안정적으로 큐잉</strong>하여 대량의 이벤트도 처리할 수 있습니다. 알림 서비스가 독립적인 서비스로 동작하며, Kafka는 알림 메시지를 큐에 쌓고 안정적으로 전송할 수 있게 합니다.</li>
<li><strong>확장성</strong>: 알림을 <strong>비동기적으로 처리</strong>하면서도 수많은 알림 요청을 <strong>효율적으로 분배</strong>하고 <strong>백엔드 처리 분리</strong>가 가능해집니다. Kafka의 <strong>Partitioning</strong>을 통해 다수의 소비자가 병렬 처리할 수 있습니다.</li>
<li>알림은 DB에 저장되거나 후속 푸시 알림으로 전달됩니다. Kafka가 큐를 관리하고, 다양한 알림 소비자(예: 이메일, 푸시 알림 등)로 분배할 수 있습니다.</li>
</ul>
<p><strong>비교</strong></p>
<ul>
<li><strong>Redis Pub/Sub</strong>: Redis는 실시간 처리에 적합하지만, <strong>대규모 이벤트 큐잉</strong>에는 한계가 있습니다. 알림 전송 시 대량의 메시지를 안정적으로 처리하고 추적할 수 있는 Kafka가 더 적합합니다.</li>
<li><strong>PostgreSQL</strong>: 메시지 큐로서는 적합하지 않으며, 주로 알림 메시지 기록용으로 사용됩니다.</li>
</ul>
<p>결론</p>
<ul>
<li><strong>Redis Pub/Sub</strong>: 실시간 메시징과 즉시 전파가 필요한 기능 (일정 변경 알림 등)에서 사용되고 <strong>단기적인 실시간성</strong>이 중요할 때 적합함.</li>
<li><strong>Kafka</strong>: 대규모 메시지 큐잉, 안정적인 비동기 처리, 기능 분리 및 확장이 필요한 경우 (챗봇 대화 처리, 알림 서비스 분리 등)에서 적합하고, <strong>비동기 큐와 확장성</strong>이 중요할 때 선택함.</li>
</ul>
<hr>
<h3>8. <strong>WebSocket (우선은 polling방식 사용, 업데이트 시 도입할 수도 있음)</strong></h3>
<p>프로젝트 캘린더에서는 <strong>다수의 사용자가 동시 접속하여 일정을 공유하거나 수정</strong>할 수 있습니다. HTTP Polling이나 SSE(Server Sent Events)보다 <strong>양방향 통신에 최적화된 WebSocket</strong>을 채택함으로써 일정 변경사항을 팀원들에게 실시간으로 반영할 수 있습니다. 이는 협업 도구로서의 즉시성 및 사용자 경험을 높이는 데 중요할 것으로 생각됩니다.</p>
<hr>
<h3>9. 챗봇과의 대화 스트리밍 기술(<strong>업데이트 시 도입할 수도 있음</strong>)</h3>
<p>추후 제공될 <strong>챗봇 기반 맞춤형 일정 생성 기능</strong>은 사용자 경험이 중요합니다. 사용자가 질문을 보내고 챗봇이 <strong>스트리밍 방식으로 응답</strong>을 주면, 마치 대화하는 듯한 부드러운 UX를 구현할 수 있습니다.</p>

목적 | 기술 | 설명
-- | -- | --
Frontend | EventSource (SSE), WebSocket, 또는 gRPC-Web | 클라이언트에서 실시간 응답 받기
Backend | Spring WebFlux + SSE | text/event-stream으로 스트리밍 응답 지원
AI 응답 처리 | Kafka  + Async Queue | AI 응답을 백그라운드에서 처리하고 스트림에 전달
챗봇 구조 | Prompt 처리기 + Streaming Generator (LLM) | LLM이 응답을 점진적으로 생성해 스트림 전달


<p><strong>Kafka:</strong> AI 분석, 알림 전파, 챗봇 처리 등 <strong>비동기 처리 및 시스템 분리</strong></p>
<p><strong>Redis Pub/Sub:</strong> 실시간 일정 공유, 토큰 저장소 등 <strong>빠른 응답이 필요한 작업</strong></p>
<p><strong>SSE + WebFlux</strong>를 통해 챗봇 응답을 <strong>스트리밍 방식으로 자연스럽게 제공</strong></p>
<hr>
<h3>10. <strong>테스트 및 품질 관리</strong></h3>
<ul>
<li><strong>JUnit5 + Mockito</strong>: 유닛 테스트, 서비스 로직 테스트</li>
<li><strong>Testcontainers</strong>: DB 연동 테스트 환경 구성</li>
<li>grype: 소스코드/이미지 취약점 검사(CI)</li>
</ul> 