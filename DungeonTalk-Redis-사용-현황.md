# DungeonTalk Redis 사용 현황

## 📋 개요

DungeonTalk 백엔드에서는 **Valkey** (Redis 호환) 서버를 사용하여 다양한 기능을 구현하고 있습니다. 실제로는 Redis와 동일한 프로토콜과 API를 사용하지만, 오픈소스 Valkey를 채택했습니다.

## 🏗️ 아키텍처 구성

### 듀얼 Redis 설정

DungeonTalk는 **2개의 별도 Redis 인스턴스**를 사용합니다:

| 타입 | 용도 | 주요 기능 | 포트 |
|------|------|-----------|------|
| **Session Redis** | 세션 관리 및 실시간 통신 | 인증, WebSocket 메시징, 채팅방 관리 | 6379 (기본) |
| **Cache Redis** | 캐싱 시스템 | Spring Cache, 성능 최적화 | 6380 (별도) |

## 📊 Redis 사용 영역별 분석

### 1. 🔐 인증 시스템 (Session Redis)

| 기능 | 키 패턴 | 데이터 타입 | TTL | 설명 |
|------|---------|-------------|-----|------|
| **리프레시 토큰** | `refresh_token:{memberId}` | String | 무제한 | 사용자별 리프레시 토큰 저장 |
| **토큰 블랙리스트** | `blacklist:{hashedToken}` | String | AccessToken 만료시간 | 로그아웃된 토큰 무효화 |

**주요 클래스:**
- `AuthRedisManager` - 인증 토큰 관리
- `JwtRedisService` - JWT 토큰 Redis 연동
- `BruteForceManager` - 브루트포스 공격 방지

### 2. 💬 실시간 메시징 시스템 (Session Redis)

#### Pub/Sub 채널 구조

| 채널 패턴 | 용도 | 구독자 | 발행 위치 |
|-----------|------|--------|----------|
| `chatroom.{roomId}` | 일반 플레이어 채팅 | `RedisSubscriber` | `RedisPublisher` |
| `aichat.{roomId}` | AI 게임 채팅 | `AiChatRedisSubscriber` | `RedisPublisher` |

#### WebSocket 메시징 플로우
```
[Client] → [STOMP] → [Controller] → [Service] → [RedisPublisher] 
                                                        ↓
[WebSocket] ← [STOMP] ← [MessageTemplate] ← [RedisSubscriber] ← [Redis Pub/Sub]
```

### 3. 🏠 채팅방 멤버 관리 (Session Redis)

| 키 패턴 | 데이터 타입 | 용도 | 예시 |
|---------|-------------|------|------|
| `chat:room:{roomId}:users` | Set | 채팅방 참여자 ID 목록 | SADD/SREM으로 입장/퇴장 |
| `chat:room:{roomId}:nicks` | Hash | 참여자 ID → 닉네임 매핑 | HSET으로 닉네임 저장 |

**특징:**
- **멱등성 보장**: 중복 입장/퇴장 처리 안전
- **실시간 온라인 상태**: SET 크기로 현재 인원 확인
- **닉네임 동기화**: 최신 닉네임 자동 업데이트

### 4. 🎯 게임 매칭 시스템 (Session Redis)

#### 매칭 큐 구조

| 키 패턴 | 데이터 타입 | 용도 | 설명 |
|---------|-------------|------|------|
| `matching:queue:{worldType}` | List | 매칭 대기열 | FIFO 순서로 플레이어 관리 |
| `matching:user:{memberId}` | Hash | 사용자 매칭 상태 | 매칭 정보 및 상태 저장 |
| `matching:stats:{worldType}` | Hash | 매칭 통계 | 대기자 수, 매칭 통계 등 |

#### Lua 스크립트 활용
- **원자성 보장**: 3명 동시 추출 시 race condition 방지
- **트랜잭션 처리**: 복잡한 매칭 로직을 원자적으로 처리

```lua
-- 3명 추출 스크립트 예시
local queueKey = KEYS[1]
local queueSize = redis.call('LLEN', queueKey)
if queueSize < 3 then return nil end

local users = {}
for i = 1, 3 do
    local user = redis.call('RPOP', queueKey)
    if user then table.insert(users, user) end
end
return users
```

### 5. 🚀 캐싱 시스템 (Cache Redis)

#### Spring Cache 적용

| 캐시명 | TTL | 적용 영역 | 어노테이션 |
|--------|-----|-----------|-----------|
| 기본 캐시 | 30분 | 전역 기본값 | `@Cacheable` |
| 커스텀 캐시 | 설정별 | 특정 기능별 | `@CacheEvict`, `@CachePut` |

**설정 특징:**
- **JSON 직렬화**: Jackson2JsonRedisSerializer 사용
- **시간 처리**: JavaTimeModule로 LocalDateTime 지원
- **타입 안전성**: Generic 타입 정보 보존

## 🔧 설정 및 구성

### application.properties 설정

```properties
# Session Redis (Valkey)
spring.session.store-type=redis
spring.data.session.host=${SPRING_DATA_SESSION_HOST}
spring.data.session.port=${SPRING_DATA_SESSION_PORT}

# Cache Redis (Valkey)  
spring.cache.type=redis
spring.redis.cache.host=${SPRING_REDIS_CACHE_HOST}
spring.redis.cache.port=${SPRING_REDIS_CACHE_PORT}
```

### Java 설정 클래스

| 클래스 | 역할 | 주요 Bean |
|--------|------|-----------|
| `ValkeyConfig` | 기본 Redis 연결 설정 | ConnectionFactory, RedisTemplate |
| `RedisCacheManagerConfig` | 캐시 매니저 설정 | CacheManager |

## 📈 성능 최적화 전략

### 1. 연결 풀 최적화
- **Lettuce 클라이언트** 사용 (비동기 처리)
- **Connection Timeout**: 10초 설정
- **Command Timeout**: 상황별 차등 적용

### 2. 직렬화 최적화
- **String**: StringRedisSerializer (경량화)
- **Object**: Jackson2JsonRedisSerializer (가독성)
- **Hash**: 필드별 개별 직렬화

### 3. TTL 관리
```java
// 사용자 상태: 10분
redisTemplate.expire(userKey, Duration.ofMinutes(10));

// 매칭 통계: 1일  
redisTemplate.expire(statsKey, Duration.ofDays(1));

// 토큰 블랙리스트: 토큰 만료 시간과 동일
redisTemplate.opsForValue().set(key, "true", expiration, TimeUnit.MILLISECONDS);
```

## 🎮 게임별 Redis 사용 패턴

### AI 게임방
```
aichat.{roomId} → AI 응답 실시간 스트리밍
├── 게임 진행 상황 브로드캐스트  
├── 턴 기반 메시징
└── 게임 상태 동기화
```

### 플레이어 채팅방
```  
chatroom.{roomId} → 일반 채팅 메시지
├── 입장/퇴장 알림
├── 일반 메시지 교환
└── 온라인 상태 관리
```

### 매칭 시스템
```
matching:queue:{worldType} → [user1, user2, user3, ...]
├── FANTASY → 판타지 게임 매칭 큐
├── CYBERPUNK → 사이버펑크 게임 매칭 큐  
└── HORROR → 호러 게임 매칭 큐
```

## 🔍 모니터링 및 디버깅

### 로깅 설정
```properties
# Redis 상세 로깅 (개발환경)
logging.level.org.springframework.data.redis=TRACE

# 매칭 시스템 로깅
logging.level.org.com.dungeontalk.domain.matching=INFO
```

### 주요 모니터링 포인트

| 지표 | 모니터링 방법 | 임계값 |
|------|---------------|--------|
| **연결 상태** | Health Check | Connection Timeout |
| **메모리 사용량** | Redis INFO 명령 | 80% 이상 시 알림 |
| **큐 크기** | LIST 길이 모니터링 | 월드별 최대 큐 사이즈 |
| **Pub/Sub 지연** | 메시지 처리 시간 | 100ms 이상 시 알림 |

### 디버깅 도구

#### Redis CLI 명령어
```bash
# 현재 매칭 큐 상태 확인
redis-cli LLEN matching:queue:FANTASY

# 채팅방 참여자 확인  
redis-cli SMEMBERS chat:room:room123:users

# Pub/Sub 채널 모니터링
redis-cli MONITOR

# 메모리 사용량 확인
redis-cli INFO memory
```

#### Java 디버깅 코드
```java
// 큐 상태 확인
@GetMapping("/debug/queue/{worldType}")
public Map<String, Object> debugQueue(@PathVariable String worldType) {
    WorldType world = WorldType.valueOf(worldType);
    return Map.of(
        "queueSize", queueManager.getQueueSize(world),
        "stats", queueManager.getQueueStats(world)
    );
}
```

## ⚠️ 주의사항 및 트러블슈팅

### 자주 발생하는 문제

#### 1. 연결 타임아웃
**현상**: `QueryTimeoutException` 발생
**원인**: Redis 서버 과부하 또는 네트워크 지연
**해결**: 
- Connection Timeout 조정
- Redis 서버 리소스 확인
- 쿼리 최적화

#### 2. 메모리 부족
**현상**: Redis 메모리 사용률 90% 초과
**원인**: TTL 미설정 또는 대량 데이터 축적
**해결**:
- TTL 설정 검토
- 불필요한 키 정리
- 메모리 정책 조정

#### 3. Pub/Sub 메시지 유실
**현상**: WebSocket 메시지가 일부 클라이언트에게 전달되지 않음
**원인**: 구독자 연결 문제 또는 메시지 처리 지연
**해결**:
- 구독자 상태 모니터링
- 메시지 처리 로직 최적화
- 재연결 로직 구현

### 성능 최적화 팁

#### 1. 배치 처리 활용
```java
// 여러 키를 한 번에 조회
List<String> values = redisTemplate.opsForValue().multiGet(keys);

// 파이프라인 사용
redisTemplate.executePipelined(new RedisCallback<Object>() {
    public Object doInRedis(RedisConnection connection) {
        // 여러 명령어 배치 실행
        return null;
    }
});
```

#### 2. 적절한 데이터 구조 선택
- **빈번한 조회**: Hash 사용 (O(1))
- **순서가 중요한 큐**: List 사용 (FIFO/LIFO)
- **고유한 집합**: Set 사용 (중복 제거)
- **범위 검색**: Sorted Set 사용 (점수 기반 정렬)

## 🚀 향후 개선 계획

### 1. Redis Cluster 도입
- **고가용성**: 마스터-슬레이브 구성
- **샤딩**: 데이터 분산 저장
- **장애 복구**: 자동 페일오버

### 2. 모니터링 고도화
- **Grafana**: 실시간 메트릭 시각화
- **Prometheus**: 메트릭 수집 및 알림
- **Redis Exporter**: Redis 전용 모니터링

### 3. 캐시 전략 개선
- **계층형 캐시**: L1(로컬) + L2(Redis) 캐시
- **캐시 워밍**: 애플리케이션 시작 시 캐시 사전 로딩
- **인텔리전트 TTL**: 사용 패턴 기반 동적 TTL 조정

---

## 📚 참고 문서

- [Redis 공식 문서](https://redis.io/documentation)
- [Spring Data Redis](https://docs.spring.io/spring-data/redis/docs/current/reference/html/)
- [Lettuce Redis Client](https://lettuce.io/core/release/reference/)
- [Valkey](https://valkey.io/) - Redis 호환 오픈소스