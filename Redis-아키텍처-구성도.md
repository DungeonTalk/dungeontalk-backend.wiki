# Redis 아키텍처 구성도

## 🏗️ 전체 시스템 아키텍처

```mermaid
graph TB
    subgraph "DungeonTalk Backend"
        App[Spring Boot Application]
        
        subgraph "Controllers"
            AuthC[AuthController]
            ChatC[ChatController] 
            MatchC[MatchingController]
            AiC[AiGameController]
        end
        
        subgraph "Services"
            AuthS[AuthService]
            ChatS[ChatService]
            MatchS[MatchingService] 
            AiS[AiGameService]
        end
        
        subgraph "Redis Managers"
            AuthRM[AuthRedisManager]
            ChatRM[ChatRoomMemberManager]
            MatchRM[MatchingQueueManager]
            PubSub[RedisPublisher/Subscriber]
        end
    end
    
    subgraph "Redis Infrastructure"
        SessionRedis[(Session Redis<br/>Port: 6379)]
        CacheRedis[(Cache Redis<br/>Port: 6380)]
    end
    
    subgraph "Clients"
        Web[Web Client]
        Mobile[Mobile App]
    end
    
    %% Connections
    Web --> App
    Mobile --> App
    
    AuthC --> AuthS --> AuthRM
    ChatC --> ChatS --> ChatRM
    MatchC --> MatchS --> MatchRM
    AiC --> AiS --> PubSub
    
    AuthRM --> SessionRedis
    ChatRM --> SessionRedis
    MatchRM --> SessionRedis
    PubSub --> SessionRedis
    
    AuthS -.-> CacheRedis
    ChatS -.-> CacheRedis
    MatchS -.-> CacheRedis
    AiS -.-> CacheRedis
```

## 🔄 Redis 데이터 플로우

### 1. 인증 시스템 플로우

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AuthController  
    participant AS as AuthService
    participant AR as AuthRedisManager
    participant R as Session Redis
    
    C->>A: POST /v1/auth/login
    A->>AS: authenticate(credentials)
    AS->>AR: saveRefreshToken(memberId, token)
    AR->>R: SET refresh_token:{memberId} {token}
    R-->>AR: OK
    AR-->>AS: Success
    AS-->>A: LoginResponse + JWT
    A-->>C: 200 OK + Access Token
    
    Note over C,R: 로그아웃 시
    C->>A: POST /v1/auth/logout
    A->>AS: logout(accessToken)
    AS->>AR: addToBlacklist(hashedToken, expiration)
    AR->>R: SETEX blacklist:{hash} {expiration} "true"
    AS->>AR: deleteRefreshToken(refreshToken)
    AR->>R: DEL refresh_token:{memberId}
```

### 2. 실시간 채팅 플로우

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant C2 as Client 2  
    participant CC as ChatController
    participant CS as ChatService
    participant RP as RedisPublisher
    participant R as Session Redis
    participant RS as RedisSubscriber
    participant WS as WebSocket
    
    C1->>CC: POST /v1/chat/room/{roomId}/message
    CC->>CS: sendMessage(message)
    CS->>RP: publish(roomId, message)
    RP->>R: PUBLISH chatroom.{roomId} {message}
    
    R->>RS: Message received
    RS->>WS: convertAndSend("/sub/chat/room/{roomId}", message)
    WS-->>C1: WebSocket message
    WS-->>C2: WebSocket message
```

### 3. 게임 매칭 플로우

```mermaid
sequenceDiagram
    participant P1 as Player 1
    participant P2 as Player 2
    participant P3 as Player 3
    participant MC as MatchingController
    participant MS as MatchingService
    participant QM as QueueManager
    participant R as Session Redis
    
    P1->>MC: POST /v1/match/join
    MC->>MS: joinMatching(memberId, worldType)
    MS->>QM: addToQueue(memberId, worldType) 
    QM->>R: LPUSH matching:queue:FANTASY "player1"
    QM->>R: HSET matching:user:player1 {status: "WAITING"}
    
    P2->>MC: POST /v1/match/join
    QM->>R: LPUSH matching:queue:FANTASY "player2"
    
    P3->>MC: POST /v1/match/join  
    QM->>R: LPUSH matching:queue:FANTASY "player3"
    
    Note over MS,R: 매칭 처리 (자동 또는 수동)
    MS->>QM: extractThreeUsers(FANTASY)
    QM->>R: EVAL lua_script matching:queue:FANTASY
    R-->>QM: ["player1", "player2", "player3"]
    
    MS->>MS: createGameRoom(players)
    MS-->>P1: Matching Complete
    MS-->>P2: Matching Complete  
    MS-->>P3: Matching Complete
```

## 🗄️ Redis 데이터 구조 상세

### Session Redis 데이터 구조

```
📦 Session Redis (Port: 6379)
├── 🔐 Authentication
│   ├── refresh_token:{memberId} → "JWT_REFRESH_TOKEN"
│   └── blacklist:{hashedToken} → "true" [TTL: token_expiration]
│
├── 💬 Chat Rooms  
│   ├── chat:room:{roomId}:users → Set{"user1", "user2", "user3"}
│   └── chat:room:{roomId}:nicks → Hash{user1: "nickname1", user2: "nickname2"}
│
├── 🎯 Game Matching
│   ├── matching:queue:{worldType} → List["user3", "user2", "user1"] (FIFO)
│   ├── matching:user:{memberId} → Hash{worldType: "FANTASY", status: "WAITING", joinedAt: "2024-01-15T10:00:00"}
│   └── matching:stats:{worldType} → Hash{currentWaiting: 15, totalMatched: 45, lastUpdated: "2024-01-15T10:00:00"}
│
└── 📡 Pub/Sub Channels
    ├── chatroom.{roomId} → 일반 채팅 메시지
    └── aichat.{roomId} → AI 게임 메시지
```

### Cache Redis 데이터 구조

```
📦 Cache Redis (Port: 6380)  
├── 🚀 Spring Cache
│   ├── {cacheName}::{key} → Cached Object [TTL: 30분]
│   └── {cacheName}~keys → Set of cache keys
│
├── 🎮 Game Data Cache
│   ├── character:{characterId} → Character Object
│   ├── world:{worldId} → World Object  
│   └── stats:{characterId} → Calculated Stats
│
└── 🔍 Query Result Cache
    ├── memberInfo:{memberId} → Member Object
    └── roomList:{criteria} → Room List
```

## 🔧 연결 설정 및 관리

### Connection Factory 구성

```java
// Session Redis Connection Factory
@Bean(name = "sessionRedisConnectionFactory")
@Primary
public RedisConnectionFactory sessionRedisConnectionFactory() {
    RedisStandaloneConfiguration config = new RedisStandaloneConfiguration();
    config.setHostName(sessionRedisHost);     // localhost
    config.setPort(sessionRedisPort);         // 6379
    
    LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()
        .commandTimeout(Duration.ofSeconds(10))  // 10초 타임아웃
        .build();
        
    return new LettuceConnectionFactory(config, clientConfig);
}

// Cache Redis Connection Factory  
@Bean(name = "cacheRedisConnectionFactory")
public RedisConnectionFactory cacheRedisConnectionFactory() {
    RedisStandaloneConfiguration config = new RedisStandaloneConfiguration();
    config.setHostName(cacheRedisHost);       // localhost
    config.setPort(cacheRedisPort);           // 6380
    
    return new LettuceConnectionFactory(config);
}
```

### RedisTemplate 구성

| Template | 연결 대상 | 직렬화 방식 | 주요 용도 |
|----------|-----------|-------------|-----------|
| `sessionRedisTemplate` | Session Redis | String ↔ String | 세션, 인증, 매칭 |
| `cacheRedisTemplate` | Cache Redis | String ↔ String | 캐시 키-값 |
| `objectRedisTemplate` | Session Redis | String ↔ JSON | Pub/Sub 메시지 |
| `stringRedisTemplate` | Session Redis | String ↔ String | 단순 문자열 |

## 🎛️ 메시지 리스너 구성

### Pub/Sub 메시지 리스너

```java
// 일반 채팅용 리스너
@Bean
public RedisMessageListenerContainer messageListenerAdapter(
    RedisConnectionFactory connectionFactory, 
    RedisSubscriber redisSubscriber) {
    
    RedisMessageListenerContainer container = new RedisMessageListenerContainer();
    container.setConnectionFactory(connectionFactory);
    container.addMessageListener(redisSubscriber, new PatternTopic("chatroom.*"));
    return container;
}

// AI 채팅용 리스너
@Bean  
public RedisMessageListenerContainer aiChatMessageListenerAdapter(
    RedisConnectionFactory connectionFactory,
    AiChatRedisSubscriber aiChatRedisSubscriber) {
    
    RedisMessageListenerContainer container = new RedisMessageListenerContainer();
    container.setConnectionFactory(connectionFactory); 
    container.addMessageListener(aiChatRedisSubscriber, new PatternTopic("aichat.*"));
    return container;
}
```

## 🚦 Redis 상태 모니터링

### 주요 모니터링 지표

| 지표 | 명령어 | 임계값 | 액션 |
|------|--------|--------|------|
| **메모리 사용률** | `INFO memory` | > 80% | 스케일업 또는 데이터 정리 |
| **연결 수** | `INFO clients` | > 1000 | 커넥션 풀 조정 |
| **초당 처리량** | `INFO stats` | < 100 ops/sec | 성능 분석 필요 |
| **키 만료** | `INFO keyspace` | 급격한 증가 | TTL 설정 점검 |

### Health Check 구현

```java
@Component
public class RedisHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        try {
            // Session Redis 상태 확인
            String sessionPong = sessionRedisTemplate.getConnectionFactory()
                .getConnection().ping();
                
            // Cache Redis 상태 확인  
            String cachePong = cacheRedisTemplate.getConnectionFactory()
                .getConnection().ping();
                
            if ("PONG".equals(sessionPong) && "PONG".equals(cachePong)) {
                return Health.up()
                    .withDetail("sessionRedis", "UP")
                    .withDetail("cacheRedis", "UP")
                    .build();
            }
        } catch (Exception e) {
            return Health.down(e)
                .withDetail("error", e.getMessage())
                .build();
        }
        
        return Health.down().build();
    }
}
```

## 🔄 Redis 클러스터링 계획

### 현재 구성 (단일 인스턴스)
```
[Session Redis] ← → [DungeonTalk Backend]
[Cache Redis]   ← → [DungeonTalk Backend]
```

### 향후 구성 (클러스터)
```
[Session Redis Master] ← → [DungeonTalk Backend]
    ↓ (Replication)
[Session Redis Slave]

[Cache Redis Cluster Node 1] ← → [DungeonTalk Backend]  
[Cache Redis Cluster Node 2] ← → [DungeonTalk Backend]
[Cache Redis Cluster Node 3] ← → [DungeonTalk Backend]
```

### 클러스터 전환 시 고려사항

1. **데이터 샤딩**: 키 분산 정책 수립
2. **페일오버**: 자동 장애 복구 설정
3. **클라이언트 설정**: Lettuce 클러스터 모드 활성화
4. **모니터링**: 클러스터 전체 상태 모니터링

## 📊 성능 벤치마크

### 예상 처리량 (단일 인스턴스 기준)

| 작업 유형 | 예상 TPS | Redis 명령어 | 병목 지점 |
|-----------|----------|-------------|-----------|
| 로그인/로그아웃 | 100-200 | GET/SET/DEL | 네트워크 지연 |
| 채팅 메시지 | 1000-2000 | PUBLISH/SUBSCRIBE | 메시지 크기 |
| 매칭 큐 처리 | 50-100 | LPUSH/RPOP | Lua 스크립트 |
| 캐시 조회 | 5000-10000 | GET/MGET | 메모리 대역폭 |

### 최적화 포인트

1. **파이프라이닝**: 여러 명령어 배치 처리
2. **압축**: 큰 객체의 압축 저장
3. **TTL 관리**: 메모리 사용량 최적화  
4. **키 설계**: 효율적인 키 네이밍 규칙