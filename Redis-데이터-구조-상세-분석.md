# Redis 데이터 구조 상세 분석

## 📊 데이터 구조 개요

DungeonTalk에서 사용하는 Redis 데이터 구조들을 기능별로 상세히 분석합니다.

## 🔐 1. 인증 시스템 (Authentication)

### 리프레시 토큰 저장

```redis
키 패턴: refresh_token:{memberId}
데이터 타입: String
TTL: 무제한 (수동 삭제)
예시: refresh_token:member-uuid-123 → "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

**사용 시나리오:**
```java
// 저장
String key = "refresh_token:" + memberId;
sessionRedisTemplate.opsForValue().set(key, refreshToken);

// 조회  
String storedToken = sessionRedisTemplate.opsForValue().get(key);

// 삭제 (로그아웃 시)
sessionRedisTemplate.delete(key);
```

### 토큰 블랙리스트

```redis
키 패턴: blacklist:{hashedToken}
데이터 타입: String
TTL: AccessToken 만료 시간과 동일
예시: blacklist:a1b2c3d4e5... → "true"
```

**토큰 해싱 및 저장:**
```java
// SHA-256 해시 생성
String hashedToken = DigestUtils.sha256Hex(accessToken);
String key = "blacklist:" + hashedToken;

// 토큰의 남은 만료 시간 계산
Long remainingExpiration = calculateRemainingExpiration(accessToken);

// TTL과 함께 저장
sessionRedisTemplate.opsForValue().set(key, "true", 
    remainingExpiration, TimeUnit.MILLISECONDS);
```

**블랙리스트 확인:**
```java
public boolean isTokenBlacklisted(String token) {
    String hashedKey = DigestUtils.sha256Hex(token);
    return sessionRedisTemplate.hasKey("blacklist:" + hashedKey);
}
```

## 💬 2. 채팅방 관리 (Chat Room Management)

### 채팅방 참여자 관리

#### 참여자 ID 집합
```redis
키 패턴: chat:room:{roomId}:users
데이터 타입: Set
TTL: 없음 (채팅방 수명과 동일)
예시: chat:room:room-123:users → {"user1", "user2", "user3"}
```

#### 참여자 닉네임 매핑
```redis
키 패턴: chat:room:{roomId}:nicks
데이터 타입: Hash  
TTL: 없음
예시: chat:room:room-123:nicks → {user1: "플레이어1", user2: "플레이어2"}
```

**채팅방 입장 처리:**
```java
public boolean addUser(String roomId, String memberId, String nickname) {
    String userSetKey = "chat:room:" + roomId + ":users";
    String nickHashKey = "chat:room:" + roomId + ":nicks";
    
    // Set에 사용자 추가 (중복 방지)
    Long added = redisTemplate.opsForSet().add(userSetKey, memberId);
    
    // 닉네임 매핑 저장/업데이트
    redisTemplate.opsForHash().put(nickHashKey, memberId, 
        nickname != null ? nickname : "");
    
    return added != null && added > 0; // true: 새로 입장, false: 이미 존재
}
```

**채팅방 퇴장 처리:**
```java
public boolean removeUser(String roomId, String memberId) {
    String userSetKey = "chat:room:" + roomId + ":users";
    String nickHashKey = "chat:room:" + roomId + ":nicks";
    
    // Set에서 사용자 제거
    Long removed = redisTemplate.opsForSet().remove(userSetKey, memberId);
    
    // 닉네임 매핑 삭제
    redisTemplate.opsForHash().delete(nickHashKey, memberId);
    
    return removed != null && removed > 0; // true: 실제로 퇴장, false: 없던 사용자
}
```

**온라인 사용자 목록 조회:**
```java
public Map<String, String> getOnlineNickMap(String roomId) {
    String userSetKey = "chat:room:" + roomId + ":users";
    String nickHashKey = "chat:room:" + roomId + ":nicks";
    
    // 온라인 사용자 ID 목록 조회
    Set<String> userIds = redisTemplate.opsForSet().members(userSetKey);
    if (userIds == null || userIds.isEmpty()) {
        return Collections.emptyMap();
    }
    
    // 사용자 ID에 해당하는 닉네임들을 배치 조회
    List<String> ids = new ArrayList<>(userIds);
    List<Object> nicknames = redisTemplate.opsForHash().multiGet(nickHashKey, ids);
    
    // ID와 닉네임 매핑
    Map<String, String> result = new LinkedHashMap<>();
    for (int i = 0; i < ids.size(); i++) {
        Object nickname = (nicknames != null && i < nicknames.size()) 
            ? nicknames.get(i) : null;
        result.put(ids.get(i), nickname != null ? String.valueOf(nickname) : "");
    }
    
    return result;
}
```

## 🎯 3. 게임 매칭 시스템 (Game Matching)

### 매칭 큐 (FIFO Queue)

```redis
키 패턴: matching:queue:{worldType}
데이터 타입: List
TTL: 없음
예시: matching:queue:FANTASY → ["user3", "user2", "user1"] (가장 오래된 순서)
```

**큐 작업 패턴:**
```java
// 큐에 사용자 추가 (FIFO를 위해 leftPush 사용)
redisTemplate.opsForList().leftPush("matching:queue:FANTASY", "user1");

// 큐 크기 확인
Long queueSize = redisTemplate.opsForList().size("matching:queue:FANTASY");

// 큐에서 사용자 제거 (FIFO를 위해 rightPop 사용)  
String nextUser = redisTemplate.opsForList().rightPop("matching:queue:FANTASY");

// 특정 사용자 제거 (매칭 취소 시)
Long removed = redisTemplate.opsForList().remove("matching:queue:FANTASY", 0, "user2");
```

### 사용자 매칭 정보

```redis
키 패턴: matching:user:{memberId}
데이터 타입: Hash
TTL: 10분 (매칭 타임아웃)
예시: matching:user:member-123 → {
  worldType: "FANTASY",
  status: "WAITING", 
  joinedAt: "2024-01-15T10:30:00",
  sessionId: "uuid-456"
}
```

**사용자 매칭 정보 저장:**
```java
public void addToQueue(String memberId, WorldType worldType) {
    String queueKey = worldType.getQueueKey(); // "matching:queue:FANTASY"
    String userKey = "matching:user:" + memberId;
    
    // 큐에 사용자 추가
    redisTemplate.opsForList().leftPush(queueKey, memberId);
    
    // 사용자 매칭 정보 저장
    Map<String, String> userInfo = Map.of(
        "worldType", worldType.getCode(),
        "status", MatchingStatus.WAITING.name(),
        "joinedAt", Instant.now().toString(),
        "sessionId", UUID.randomUUID().toString()
    );
    
    redisTemplate.opsForHash().putAll(userKey, userInfo);
    
    // TTL 설정 (10분)
    redisTemplate.expire(userKey, Duration.ofMinutes(10));
}
```

### 매칭 통계

```redis  
키 패턴: matching:stats:{worldType}
데이터 타입: Hash
TTL: 1일
예시: matching:stats:FANTASY → {
  currentWaiting: "15",
  totalMatchedToday: "45", 
  averageWaitTime: "120",
  lastUpdated: "2024-01-15T14:30:00"
}
```

**통계 업데이트:**
```java
private void updateQueueStats(WorldType worldType, int delta) {
    String statsKey = worldType.getStatsKey(); // "matching:stats:FANTASY"
    
    // 현재 대기자 수 업데이트
    redisTemplate.opsForHash().increment(statsKey, "currentWaiting", delta);
    
    // 마지막 업데이트 시간 기록
    redisTemplate.opsForHash().put(statsKey, "lastUpdated", 
        Instant.now().toString());
    
    // TTL 설정 (1일)
    redisTemplate.expire(statsKey, Duration.ofDays(1));
}
```

## 📡 4. Pub/Sub 메시징 시스템

### 채널 구조

```redis
일반 채팅 채널: chatroom.{roomId}
AI 게임 채널: aichat.{roomId}
```

**메시지 발행:**
```java
@Component
public class RedisPublisher {
    
    // 일반 채팅 메시지 발행
    public void publish(String roomId, String message) {
        String channel = "chatroom." + roomId;
        redisTemplate.convertAndSend(channel, message);
    }
    
    // AI 게임 메시지 발행  
    public void publishAiChat(String aiGameRoomId, String message) {
        String channel = "aichat." + aiGameRoomId;
        redisTemplate.convertAndSend(channel, message);
    }
}
```

**메시지 구독 및 처리:**
```java
@Service
public class RedisSubscriber implements MessageListener {
    
    private final SimpMessageSendingOperations messagingTemplate;
    
    @Override
    public void onMessage(Message message, byte[] pattern) {
        String payload = new String(message.getBody());
        String topic = new String(message.getChannel());
        
        // 채널명에서 roomId 추출
        if (topic.startsWith("chatroom.")) {
            String roomId = topic.substring("chatroom.".length());
            
            try {
                // JSON 파싱 후 WebSocket으로 브로드캐스트
                Object messageData = objectMapper.readValue(payload, Object.class);
                messagingTemplate.convertAndSend("/sub/chat/room/" + roomId, messageData);
            } catch (Exception e) {
                // 파싱 실패 시 문자열 그대로 전송
                messagingTemplate.convertAndSend("/sub/chat/room/" + roomId, payload);
            }
        }
    }
}
```

## 🚀 5. 캐싱 시스템 (Spring Cache)

### 기본 캐시 구조

```redis
키 패턴: {cacheName}::{key}
데이터 타입: String (JSON 직렬화)
TTL: 30분 (기본값)
예시: userCache::member-123 → "{\"id\":\"member-123\",\"name\":\"user1\",...}"
```

**Spring Cache 어노테이션 사용:**
```java
@Service
public class MemberService {
    
    // 캐시 저장
    @Cacheable(value = "memberCache", key = "#memberId")
    public Member findById(String memberId) {
        return memberRepository.findById(memberId);
    }
    
    // 캐시 갱신
    @CachePut(value = "memberCache", key = "#member.id")
    public Member updateMember(Member member) {
        return memberRepository.save(member);
    }
    
    // 캐시 삭제
    @CacheEvict(value = "memberCache", key = "#memberId")
    public void deleteMember(String memberId) {
        memberRepository.deleteById(memberId);
    }
}
```

### 커스텀 캐시 설정

```java
@Configuration
public class RedisCacheManagerConfig {
    
    @Bean
    public CacheManager redisCacheManager(RedisConnectionFactory connectionFactory) {
        // JSON 직렬화 설정
        ObjectMapper objectMapper = new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
            
        GenericJackson2JsonRedisSerializer serializer = 
            new GenericJackson2JsonRedisSerializer(objectMapper);
        
        // 기본 캐시 설정
        RedisCacheConfiguration defaultConfig = RedisCacheConfiguration
            .defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(30))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(serializer));
        
        // 커스텀 캐시 설정
        Map<String, RedisCacheConfiguration> cacheConfigurations = new HashMap<>();
        
        // 짧은 TTL 캐시 (5분)
        cacheConfigurations.put("shortCache", defaultConfig
            .entryTtl(Duration.ofMinutes(5)));
            
        // 긴 TTL 캐시 (2시간)  
        cacheConfigurations.put("longCache", defaultConfig
            .entryTtl(Duration.ofHours(2)));
        
        return RedisCacheManager.builder(connectionFactory)
            .cacheDefaults(defaultConfig)
            .withInitialCacheConfigurations(cacheConfigurations)
            .build();
    }
}
```

## 🔄 6. Lua 스크립트 활용

### 원자적 매칭 처리

```lua
-- 3명 동시 추출 스크립트
local queueKey = KEYS[1]
local queueSize = redis.call('LLEN', queueKey)

if queueSize < 3 then
    return nil
end

local users = {}
for i = 1, 3 do
    local user = redis.call('RPOP', queueKey)
    if user then
        table.insert(users, user)
    end
end

return users
```

**Java에서 Lua 스크립트 실행:**
```java
private static final String EXTRACT_USERS_SCRIPT = """
    local queueKey = KEYS[1]
    local queueSize = redis.call('LLEN', queueKey)
    
    if queueSize < 3 then
        return nil
    end
    
    local users = {}
    for i = 1, 3 do
        local user = redis.call('RPOP', queueKey)
        if user then
            table.insert(users, user)
        end
    end
    
    return users
    """;

public List<String> extractThreeUsers(WorldType worldType) {
    String queueKey = worldType.getQueueKey();
    
    List<String> users = redisTemplate.execute(
        new DefaultRedisScript<>(EXTRACT_USERS_SCRIPT, List.class),
        Collections.singletonList(queueKey)
    );
    
    if (users != null && users.size() == 3) {
        // 매칭 완료 처리
        users.forEach(this::markUserAsMatched);
        return users;
    }
    
    return Collections.emptyList();
}
```

## 📈 7. 성능 최적화 패턴

### 배치 처리 (Pipeline)

```java
// 여러 키를 한 번에 조회
public Map<String, String> getMultipleValues(List<String> keys) {
    List<String> values = redisTemplate.opsForValue().multiGet(keys);
    
    Map<String, String> result = new HashMap<>();
    for (int i = 0; i < keys.size(); i++) {
        result.put(keys.get(i), values.get(i));
    }
    
    return result;
}

// 파이프라인을 사용한 배치 처리
public void batchOperations(Map<String, String> keyValues) {
    redisTemplate.executePipelined(new RedisCallback<Object>() {
        @Override
        public Object doInRedis(RedisConnection connection) {
            keyValues.forEach((key, value) -> {
                connection.set(key.getBytes(), value.getBytes());
            });
            return null;
        }
    });
}
```

### 트랜잭션 처리

```java
@Transactional
public void atomicChatRoomOperations(String roomId, String memberId, String nickname) {
    // Redis 트랜잭션 시작
    redisTemplate.multi();
    
    try {
        // 여러 작업을 하나의 트랜잭션으로 묶기
        String userSetKey = "chat:room:" + roomId + ":users";
        String nickHashKey = "chat:room:" + roomId + ":nicks";
        
        redisTemplate.opsForSet().add(userSetKey, memberId);
        redisTemplate.opsForHash().put(nickHashKey, memberId, nickname);
        
        // 트랜잭션 커밋
        redisTemplate.exec();
    } catch (Exception e) {
        // 트랜잭션 롤백
        redisTemplate.discard();
        throw e;
    }
}
```

## 🔍 8. 데이터 구조별 복잡도

| 작업 | String | Hash | List | Set | Sorted Set |
|------|--------|------|------|-----|------------|
| **단일 조회** | O(1) | O(1) | O(n) | O(1) | O(log n) |
| **단일 삽입** | O(1) | O(1) | O(1) | O(1) | O(log n) |
| **단일 삭제** | O(1) | O(1) | O(n) | O(1) | O(log n) |
| **범위 조회** | N/A | O(n) | O(s+n) | N/A | O(log n + m) |
| **전체 크기** | O(1) | O(1) | O(1) | O(1) | O(1) |

**권장 사용처:**
- **String**: 단순한 키-값 매핑, 토큰 저장
- **Hash**: 객체의 필드별 저장, 사용자 정보  
- **List**: 큐/스택, 메시지 히스토리
- **Set**: 고유한 집합, 온라인 사용자 목록
- **Sorted Set**: 순위/점수 기반 데이터, 리더보드

이러한 데이터 구조들을 적절히 조합하여 DungeonTalk의 다양한 실시간 기능들을 효율적으로 구현하고 있습니다.