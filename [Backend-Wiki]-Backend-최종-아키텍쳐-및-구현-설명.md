<p>By holly.kim </p>
<h2>1. 아키텍쳐</h2>
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0d46d94a-144c-448d-967b-4b96f0271e29" />

<h2>2. 핵심 기능 유저 플로우</h2>
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/601c9689-c54d-48eb-b64a-a2cff0c9c5f8" />

<h2>3. 기술 스택 선정 이유</h2>
<h3>Kafka: 분산 스트리밍 플랫폼</h3>
<p>저희 서비스에서는 <strong>비동기 메시지 큐</strong> 및 <strong>실시간 챗봇 스트림 처리</strong>를 위해 Apache Kafka를 도입했습니다. Kafka를 선택한 주요 이유는 다음과 같습니다.</p>
<ul>
<li><strong>다중 프로듀서 지원</strong>: Kafka는 여러 프로듀서로부터의 데이터 유입을 효율적으로 처리하여 대규모 프론트엔드 시스템에서 발생하는 다양한 데이터를 수집하고 일관성을 유지하는 데 매우 적합합니다. 예를 들어, 다수의 마이크로서비스를 통해 사용자에게 콘텐츠를 제공하는 환경에서 모든 서비스가 공통 형식으로 페이지 뷰 이벤트를 발행하는 단일 토픽을 가질 수 있으며, 이는 데이터 수집의 복잡성을 크게 줄여줍니다.</li>
<li><strong>다중 컨슈머 지원</strong>: Kafka는 상호 간섭 없이 다수의 컨슈머가 동일한 메시지 스트림을 독립적으로 읽을 수 있도록 설계되었습니다. 이는 하나의 메시지가 하나의 클라이언트에서만 소비되도록 하는 전통적인 큐 시스템과의 중요한 차이점입니다. 여러 Kafka 컨슈머는 컨슈머 그룹의 일원으로 작동하여 하나의 스트림을 병렬로 분산 처리할 수 있습니다.</li>
<li><strong>디스크 기반 메시지 보존</strong>: Kafka는 메시지를 디스크에 지속적으로 저장하여 높은 내구성을 제공합니다. 이는 컨슈머가 실시간으로 데이터를 처리하지 못하거나 트래픽 폭주로 인해 지연되더라도 데이터 유실 위험이 없음을 의미합니다. 또한, 컨슈머가 재시작될 경우 이전에 작업을 중단한 지점부터 유실 없이 데이터를 처리할 수 있어 안정적인 데이터 파이프라인을 구축할 수 있습니다.</li>
<li><strong>뛰어난 확장성</strong>: Kafka 클러스터는 서비스 운영 중에도 시스템 전체의 가용성에 영향을 주지 않으면서 수평적 확장이 가능합니다. 여러 대의 브로커로 구성된 클러스터는 개별 브로커의 장애를 자동으로 처리하며 지속적으로 클라이언트 요청을 처리할 수 있는 고가용성 아키텍처를 제공합니다.</li>
<li><strong>고성능 및 높은 처리량</strong>: Kafka는 고부하 환경에서도 매우 높은 성능을 보여주는 발행/구독 메시지 전달 시스템입니다. 발행된 메시지가 컨슈머에게 전달되는 데 1초 미만의 낮은 지연 시간을 보이며, 프로듀서, 컨슈머, 브로커 모두가 수평적으로 확장되어 매우 큰 메시지 스트림을 효율적으로 처리할 수 있습니다.</li>
</ul>
<h3>Redis Pub/Sub: Pod 간 이벤트 브로드캐스팅</h3>
<p>저희는 현재 서비스 품질 목표를 고려하여 <strong>Pod 간 SSE 및 WebSocket 이벤트 브로드캐스팅 로직</strong>에 Redis Pub/Sub을 활용했습니다. 현 시점에서는 Redis Pub/Sub의 낮은 지연 시간(Latency)이 더 큰 이점을 제공한다고 판단했습니다.</p>
<ul>
<li><strong>초기 선택 이유</strong>: Redis Pub/Sub은 인메모리 기반으로 <strong>서브 밀리초(sub-millisecond) 단위의 매우 낮은 지연 시간</strong>을 제공합니다. 이는 실시간 알림, 챗봇 기능, 실시간 공유 캘린더 기능 등 지연 시간에 민감한 서비스에 필수적인 요소입니다. Kafka를 통한 메시지 발행, 소비, 그리고 다시 다른 Pod로의 HTTP/gRPC 통신 과정에서 발생하는 추가적인 네트워크 홉과 처리 지연보다 훨씬 빠르다는 장점이 있습니다.</li>
<li><strong>향후 확장 고려사항</strong>: 향후 사용자 수가 증가하여 WebSocket 세션이 수천~수만 단위로 확장되고 메시지 트래픽이 많아져 Redis Pub/Sub이 병목 지점이 되거나 메시지 유실이 문제가 되는 시점이 오면, Kafka 기반의 라우팅 방식으로 전환하는 것을 적극적으로 검토할 것입니다. 현재로서는 불필요한 복잡성과 추가적인 인프라 비용을 감수하기보다는, 현재 요구사항을 가장 효율적으로 충족하는 방식을 선택했습니다.</li>
<li><strong>Kafka 기반 라우팅 전환 시나리오</strong>: 시스템이 확장될 경우, Redis Pub/Sub 대신 Kafka 기반의 라우팅 방식으로 전환하는 것이 바람직합니다. Kafka를 사용하면 메시지의 저장 및 재처리가 가능해지고, <code>key</code> 기반으로 파티션을 고정하여 메시지 순서를 보장할 수 있습니다. 또한, 각 Pod은 자신이 처리해야 할 메시지만 수신하도록 라우팅을 제어할 수 있어, 확장성, 안정성, 그리고 운영 모니터링 측면에서 훨씬 유리한 구조로 진화할 수 있습니다.
<ul>
<li><strong>구현 방안</strong>: Kafka에 <code>session-deliveries</code>라는 토픽을 두고, 각 <code>sessionId</code>를 메시지 키로 하여 메시지를 발행합니다. 이를 수신한 Pod은 Redis를 통해 해당 세션이 본인의 Pod에 존재하는지 확인한 후, 자신의 WebSocket 세션으로 직접 메시지를 전송합니다. 만약 해당 세션이 다른 Pod에 존재한다면, Redis에서 해당 세션을 보유한 다른 Pod의 IP나 DNS 이름을 조회하여 HTTP 또는 gRPC를 통해 직접 메시지를 전달하는 방식으로 구현할 수 있습니다. 이 방식은 Kafka의 높은 처리량과 메시지 지속성, 순서 보장 기능을 활용하면서도, 메시지를 정확하게 대상 Pod에만 전달함으로써 시스템 자원을 효율적으로 사용하고, 확장성과 안정성을 모두 확보할 수 있습니다.</li>
</ul>
</li>
</ul>
<h3>SSE (Server-Sent Events) 및 WebSocket (STOMP)</h3>
<p>저희 서비스는 실시간 통신 요구사항에 따라 SSE와 WebSocket을 각각의 특성에 맞게 선택하여 적용했습니다.</p>
<ul>
<li><strong>SSE (Server-Sent Events)</strong>
<ul>
<li><strong>선택 이유</strong>: SSE는 <strong>단방향(Server-to-Client) 통신</strong>에 최적화된 기술입니다. HTTP/1.1 프로토콜 위에 구축되어 있어 구현이 비교적 간단하며, 브라우저에서 자동으로 연결을 재시도하는 기능을 내장하고 있어 네트워크 불안정 상황에서도 안정적인 메시지 전달이 가능합니다. 또한, 표준 HTTP 포트를 사용하므로 방화벽 문제에 덜 민감합니다.</li>
<li><strong>적용 분야</strong>:
<ul>
<li><strong>챗봇-사용자 대화 수신</strong>: 챗봇의 응답은 서버에서 사용자에게 일방적으로 전달되는 형태이므로, SSE는 불필요한 양방향 통신 오버헤드 없이 효율적으로 메시지를 스트리밍하는 데 적합합니다.</li>
<li><strong>알림</strong>: 새로운 알림이 발생했을 때 서버에서 클라이언트로 푸시하는 시나리오에 SSE의 단방향 스트리밍 특성이 잘 부합합니다.</li>
</ul>
</li>
</ul>
</li>
<li><strong>WebSocket (with STOMP)</strong>
<ul>
<li><strong>선택 이유</strong>: WebSocket은 클라이언트와 서버 간의 <strong>양방향(Full-Duplex) 통신</strong>을 위한 프로토콜입니다. 초기 HTTP 핸드셰이크 이후에는 별도의 HTTP 헤더 없이 메시지를 주고받으므로, 지속적인 실시간 상호작용이 필요한 경우 HTTP 폴링이나 SSE보다 훨씬 낮은 오버헤드와 지연 시간을 제공합니다.</li>
<li><strong>STOMP (Simple Text Oriented Messaging Protocol) 적용 이유</strong>: WebSocket 위에 STOMP를 적용하여 메시징 시스템의 복잡성을 관리하고 개발 편의성을 높였습니다. STOMP는 발행/구독(Publish/Subscribe) 모델을 지원하는 프레임 기반의 메시징 프로토콜로, 메시지 유형(CONNECT, SEND, SUBSCRIBE 등)과 헤더를 명확히 정의하여 메시지 파싱 및 라우팅을 용이하게 합니다. 이는 특히 여러 사용자가 특정 주제에 대한 업데이트를 구독하고 메시지를 주고받는 협업 기능에 매우 효과적입니다.</li>
<li><strong>적용 분야</strong>:
<ul>
<li><strong>팀별 실시간 공유 캘린더 기능</strong>: 여러 사용자가 동시에 캘린더 이벤트를 추가, 수정, 삭제하고 이를 실시간으로 공유해야 하는 시나리오에서는 클라이언트와 서버 간의 즉각적인 양방향 통신이 필수적입니다. WebSocket은 이러한 실시간 상호작용을 위한 최적의 선택이며, STOMP는 캘린더 이벤트의 발행 및 구독을 구조화하여 효율적인 메시지 교환을 가능하게 합니다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>4. Redis 캐싱 전략, Jitter, Lock 적용</h2>
<p>저희 서비스는 데이터의 특성과 접근 패턴에 따라 다양한 Redis 캐싱 전략을 적용하여 성능을 최적화하고 데이터베이스 부하를 줄였습니다.</p>
<h3>캐싱 전략</h3>
<ul>
<li><strong>프로젝트 정보 (조회 빈도 높고 변경 거의 없음): Cache Aside + Long TTL + Jitter</strong>
<ul>
<li><strong>Cache Aside</strong>: 애플리케이션이 데이터를 조회할 때 먼저 캐시를 확인하고, 캐시에 데이터가 없으면 데이터베이스에서 데이터를 가져와 캐시에 저장한 후 반환하는 방식입니다. 읽기 작업이 많은 데이터에 적합합니다.</li>
<li><strong>Long TTL (Time-To-Live)</strong>: 데이터 변경이 거의 없으므로 캐시된 데이터의 유효 기간을 길게 설정하여 캐시 히트율을 높이고 데이터베이스 접근을 최소화합니다.</li>
<li><strong>Jitter (무작위 지연)</strong>: Cache Avalanche(캐시 만료 시점에 많은 캐시 엔트리가 동시에 만료되어 데이터베이스에 대량의 요청이 한꺼번에 몰리는 현상)를 방지하기 위해 TTL에 무작위 값을 추가하여 캐시 만료 시점을 분산시킵니다.</li>
</ul>
</li>
<li><strong>알림 (자주 추가되지만 수정/삭제 없음): Write-Through Cache + TTL</strong>
<ul>
<li><strong>Write-Through Cache</strong>: 데이터가 추가되거나 변경될 때마다 캐시와 데이터베이스에 동시에 데이터를 쓰는 방식입니다. 캐시와 데이터베이스 간의 일관성을 즉시 보장해야 하는 쓰기 작업이 많은 데이터에 적합합니다.</li>
<li><strong>TTL</strong>: 캐시 크기를 관리하고, 알림 데이터의 특성상 일정 시간이 지나면 중요도가 낮아지므로 적절한 TTL을 설정하여 캐시를 효율적으로 관리합니다.</li>
</ul>
</li>
</ul>
<h3>캐시 문제 방지 기법</h3>
<ul>
<li><strong>Cache Avalanche 방지 - Jitter 적용</strong>:
<ul>
<li><code>Jitter</code>는 캐시 만료 시간을 고정하지 않고, 일정 범위 내에서 무작위 값을 더하거나 빼서 분산시키는 기법입니다. 이를 통해 많은 캐시 항목이 동시에 만료되어 데이터베이스에 한꺼번에 요청이 몰리는 Cache Avalanche 현상을 효과적으로 방지합니다.</li>
</ul>
</li>
<li><strong>Cache Stampede 방지 - Lock 적용</strong>:
<ul>
<li><code>Lock</code>은 캐시 미스 발생 시 여러 클라이언트가 동시에 데이터베이스에 동일한 데이터를 요청하는 Cache Stampede 현상을 방지하기 위해 사용됩니다. 첫 번째 요청이 데이터베이스에서 데이터를 가져와 캐시에 저장하는 동안, 다른 요청들은 락(Lock)을 통해 대기하거나 이미 진행 중인 작업의 결과를 재사용하도록 하여 데이터베이스 부하를 줄입니다. Redisson으로 Redis의 분산 락(Distributed Lock) 을 구현했습니다.</li>
</ul>
</li>
</ul>
<p><strong>적용된 캐싱 대상</strong>:</p>
<ul>
<li>유저별 프로젝트 목록 정보</li>
<li>단일 프로젝트별 상세 정보</li>
<li>알림</li>
</ul>
<h2>5. 캐싱 적용 전후 성능 향상</h2>
<p>프로젝트 조회 성능 <strong>32.3% 향상(95 percentile), 41.6% 향상(average)</strong></p>
<p>알림의 경우 write-through 방식으로 처리하므로 오버헤드가 증가했지만 cache hit ratio가 높았습니다.</p>
<h2>6. DB 인덱싱 적용 전후 성능 향상</h2>
<p>인덱스 적용 전후의 PostgreSQL <code>EXPLAIN ANALYZE</code> 결과를 비교하면, 전체적으로 쿼리 성능이 개선되었으며 인덱싱의 효과가 성능 향상에 기여함을 확인했습니다.</p>

항목 | 인덱싱 전 | 인덱싱 후 | 효과
-- | -- | -- | --
Scan Type | 대부분 Seq Scan | 대부분 Index Scan | 접근 비용 감소
Filter | Filter 조건 많음 | Filter 최소화 | 정확도 향상
Rows Removed | 수천 ~ 수만 rows | 수십 rows 이하 | 탐색 효율 증가
Execution Time | 상대적으로 느림 | 대폭 단축 | 성능 최적화
N+1 문제 | 존재 가능 | fetch join 및 인덱스 병행 적용 | 쿼리 수 감소


<p>모든 도메인에서 인덱스를 적용하여 쿼리 성능을 확연히 개선했으며, 특히 <code>Seq Scan → Index Scan</code>으로의 전환, <code>Filter</code> 최소화, <code>execution time</code>의 명확한 감소가 관찰되었습니다. 또한 복합 인덱스 활용과 패턴 검색에 특화된 인덱스(pg_trgm)도 적용하여 최적화를 완료했습니다.</p>
<p>참고: latency(95 percentile) 비교</p>
<p>version2</p>
<p><img src="attachment:65ead27f-2b12-41b5-bacb-bccab649de89:image.png" alt="image.png"></p>
<p>version3 이후</p>
<p>(사진)</p>
<h2>7. Role &amp; Responsibility</h2>
<p>backend 아키텍쳐 설계, 기술 선정</p>
<p>api 설계 및 구현, erd설계</p>
<p>tech spec 문서 작성</p>
<!-- notionvc: 3a640850-30f0-4283-a2a0-0e0060030e34 -->