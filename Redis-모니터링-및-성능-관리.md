# Redis 모니터링 및 성능 관리

## 📊 모니터링 개요

DungeonTalk의 Redis 시스템을 효과적으로 모니터링하고 성능을 관리하는 방법을 다룹니다.

## 🔍 핵심 모니터링 지표

### 1. 시스템 리소스 지표

| 지표 | Redis 명령어 | 임계값 | 중요도 | 설명 |
|------|-------------|--------|--------|------|
| **메모리 사용량** | `INFO memory` | > 80% | 🔴 높음 | 메모리 부족 시 성능 저하 |
| **CPU 사용률** | `INFO cpu` | > 70% | 🟡 중간 | 높은 CPU 사용률은 대량 처리 징후 |
| **네트워크 I/O** | `INFO stats` | - | 🟡 중간 | 네트워크 처리량 모니터링 |
| **디스크 I/O** | `INFO persistence` | - | 🟢 낮음 | RDB/AOF 관련 디스크 사용량 |

### 2. 연결 및 클라이언트 지표

| 지표 | Redis 명령어 | 임계값 | 설명 |
|------|-------------|--------|------|
| **연결된 클라이언트 수** | `INFO clients` | > 1000 | 동시 연결 수 모니터링 |
| **블록된 클라이언트** | `INFO clients` | > 10 | BLPOP, BRPOP 등 블로킹 작업 |
| **연결 거부 수** | `INFO stats` | > 0 | `maxclients` 한계 도달 |

### 3. 성능 지표

| 지표 | Redis 명령어 | 설명 |
|------|-------------|------|
| **초당 처리량** | `INFO stats` | `instantaneous_ops_per_sec` |
| **명령어 통계** | `INFO commandstats` | 명령어별 호출 횟수 및 소요 시간 |
| **키스페이스 히트율** | `INFO stats` | `keyspace_hits / (keyspace_hits + keyspace_misses)` |

## 📈 모니터링 구현

### 1. Spring Actuator Health Check

```java
@Component
public class RedisHealthIndicator implements HealthIndicator {
    
    private final StringRedisTemplate sessionRedisTemplate;
    private final StringRedisTemplate cacheRedisTemplate;
    
    @Override
    public Health health() {
        try {
            // Session Redis 연결 확인
            String sessionPong = sessionRedisTemplate.getConnectionFactory()
                .getConnection().ping();
                
            // Cache Redis 연결 확인
            String cachePong = cacheRedisTemplate.getConnectionFactory()
                .getConnection().ping();
            
            // 메모리 사용량 확인
            Properties sessionInfo = sessionRedisTemplate.getConnectionFactory()
                .getConnection().info("memory");
            String usedMemory = sessionInfo.getProperty("used_memory");
            String maxMemory = sessionInfo.getProperty("maxmemory");
            
            if ("PONG".equals(sessionPong) && "PONG".equals(cachePong)) {
                return Health.up()
                    .withDetail("sessionRedis", "UP")
                    .withDetail("cacheRedis", "UP")
                    .withDetail("sessionMemoryUsed", usedMemory)
                    .withDetail("sessionMemoryMax", maxMemory)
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

### 2. 커스텀 메트릭 수집기

```java
@Component
@RequiredArgsConstructor
public class RedisMetricsCollector {
    
    private final StringRedisTemplate sessionRedisTemplate;
    private final StringRedisTemplate cacheRedisTemplate;
    private final MeterRegistry meterRegistry;
    
    @EventListener
    @Async
    public void collectMetrics(RedisCommandEvent event) {
        // 명령어별 실행 시간 측정
        Timer.Sample sample = Timer.start(meterRegistry);
        sample.stop(Timer.builder("redis.command.duration")
            .tag("command", event.getCommand())
            .tag("database", event.getDatabase())
            .register(meterRegistry));
        
        // 연결 수 게이지
        Gauge.builder("redis.connections.active")
            .register(meterRegistry, this, RedisMetricsCollector::getActiveConnections);
    }
    
    private double getActiveConnections() {
        try {
            Properties info = sessionRedisTemplate.getConnectionFactory()
                .getConnection().info("clients");
            return Double.parseDouble(info.getProperty("connected_clients", "0"));
        } catch (Exception e) {
            return 0.0;
        }
    }
}
```

### 3. 매칭 큐 모니터링

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class MatchingQueueMonitor {
    
    private final MatchingQueueManager queueManager;
    private final WorldTypeCompatService worldTypeCompatService;
    
    @Scheduled(fixedDelay = 30000) // 30초마다 실행
    public void monitorQueues() {
        for (WorldType worldType : worldTypeCompatService.values()) {
            int queueSize = queueManager.getQueueSize(worldType);
            Map<Object, Object> stats = queueManager.getQueueStats(worldType);
            
            log.info("매칭 큐 상태 - WorldType: {}, Size: {}, Stats: {}", 
                worldType, queueSize, stats);
                
            // 임계값 초과 시 알림
            if (queueSize > 50) {
                log.warn("매칭 큐 크기 임계값 초과: {} - Size: {}", worldType, queueSize);
                // 알림 시스템 연동 (예: Slack, Email)
                sendAlert("큐 크기 임계값 초과", worldType, queueSize);
            }
        }
    }
    
    private void sendAlert(String message, WorldType worldType, int queueSize) {
        // 알림 로직 구현
        // 예: Slack webhook, 이메일, SMS 등
    }
}
```

### 4. 채팅방 활성도 모니터링

```java
@Component
@RequiredArgsConstructor
public class ChatRoomActivityMonitor {
    
    private final ChatRoomMemberManager memberManager;
    private final RedisTemplate<String, String> sessionRedisTemplate;
    
    @Scheduled(fixedDelay = 60000) // 1분마다 실행
    public void monitorChatRoomActivity() {
        Set<String> roomKeys = sessionRedisTemplate.keys("chat:room:*:users");
        
        if (roomKeys != null) {
            for (String roomKey : roomKeys) {
                String roomId = extractRoomId(roomKey);
                long userCount = memberManager.getUserCount(roomId);
                
                log.debug("채팅방 활성도 - RoomId: {}, UserCount: {}", roomId, userCount);
                
                // 비활성 채팅방 정리 (사용자 0명인 방)
                if (userCount == 0) {
                    cleanupEmptyRoom(roomId);
                }
            }
        }
    }
    
    private String extractRoomId(String roomKey) {
        // "chat:room:room-123:users" -> "room-123"
        String[] parts = roomKey.split(":");
        return parts.length > 2 ? parts[2] : null;
    }
    
    private void cleanupEmptyRoom(String roomId) {
        log.info("빈 채팅방 정리: {}", roomId);
        memberManager.clearRoom(roomId);
    }
}
```

## 🚨 알림 및 경고 시스템

### 1. 임계값 기반 알림

```java
@Component
@RequiredArgsConstructor
public class RedisAlertManager {
    
    private final RedisTemplate<String, String> sessionRedisTemplate;
    private final NotificationService notificationService;
    
    @Scheduled(fixedDelay = 60000) // 1분마다 확인
    public void checkRedisHealth() {
        try {
            // 메모리 사용량 확인
            Properties memInfo = sessionRedisTemplate.getConnectionFactory()
                .getConnection().info("memory");
                
            long usedMemory = Long.parseLong(memInfo.getProperty("used_memory", "0"));
            long maxMemory = Long.parseLong(memInfo.getProperty("maxmemory", "0"));
            
            if (maxMemory > 0) {
                double memoryUsagePercent = (double) usedMemory / maxMemory * 100;
                
                if (memoryUsagePercent > 90) {
                    sendCriticalAlert("Redis 메모리 사용량 위험", 
                        String.format("메모리 사용량: %.2f%%", memoryUsagePercent));
                } else if (memoryUsagePercent > 80) {
                    sendWarningAlert("Redis 메모리 사용량 경고", 
                        String.format("메모리 사용량: %.2f%%", memoryUsagePercent));
                }
            }
            
            // 연결 수 확인
            Properties clientInfo = sessionRedisTemplate.getConnectionFactory()
                .getConnection().info("clients");
            int connectedClients = Integer.parseInt(
                clientInfo.getProperty("connected_clients", "0"));
                
            if (connectedClients > 1000) {
                sendWarningAlert("Redis 연결 수 경고", 
                    String.format("연결 수: %d", connectedClients));
            }
            
        } catch (Exception e) {
            sendCriticalAlert("Redis 모니터링 오류", e.getMessage());
        }
    }
    
    private void sendCriticalAlert(String title, String message) {
        log.error("🔴 CRITICAL: {} - {}", title, message);
        notificationService.sendSlackAlert("🔴 " + title, message);
        notificationService.sendEmail("admin@dungeontalk.com", title, message);
    }
    
    private void sendWarningAlert(String title, String message) {
        log.warn("🟡 WARNING: {} - {}", title, message);
        notificationService.sendSlackAlert("🟡 " + title, message);
    }
}
```

### 2. 성능 저하 감지

```java
@Aspect
@Component
@RequiredArgsConstructor
public class RedisPerformanceMonitor {
    
    private final MeterRegistry meterRegistry;
    
    @Around("execution(* org.springframework.data.redis.core.RedisTemplate.*(..))")
    public Object monitorRedisOperations(ProceedingJoinPoint joinPoint) throws Throwable {
        Timer.Sample sample = Timer.start(meterRegistry);
        String methodName = joinPoint.getSignature().getName();
        
        try {
            Object result = joinPoint.proceed();
            
            sample.stop(Timer.builder("redis.operation.duration")
                .tag("operation", methodName)
                .tag("status", "success")
                .register(meterRegistry));
                
            return result;
            
        } catch (Exception e) {
            sample.stop(Timer.builder("redis.operation.duration")
                .tag("operation", methodName) 
                .tag("status", "error")
                .register(meterRegistry));
            
            // 에러율이 높으면 알림
            checkErrorRate(methodName);
            throw e;
        }
    }
    
    private void checkErrorRate(String operation) {
        // 에러율 계산 및 임계값 확인 로직
    }
}
```

## 📊 모니터링 대시보드

### 1. Grafana 대시보드 구성

```json
{
  "dashboard": {
    "title": "DungeonTalk Redis Monitoring",
    "panels": [
      {
        "title": "Memory Usage",
        "type": "stat",
        "targets": [
          {
            "expr": "redis_memory_used_bytes / redis_memory_max_bytes * 100",
            "legendFormat": "Memory Usage %"
          }
        ]
      },
      {
        "title": "Commands Per Second",
        "type": "graph", 
        "targets": [
          {
            "expr": "rate(redis_commands_total[5m])",
            "legendFormat": "{{command}}"
          }
        ]
      },
      {
        "title": "Matching Queue Sizes",
        "type": "graph",
        "targets": [
          {
            "expr": "matching_queue_size",
            "legendFormat": "{{world_type}}"
          }
        ]
      }
    ]
  }
}
```

### 2. 주요 모니터링 쿼리

```sql
-- 메모리 사용량 트렌드
SELECT 
    time,
    used_memory_bytes / max_memory_bytes * 100 as memory_usage_percent
FROM redis_metrics 
WHERE time > now() - 1h;

-- 명령어별 실행 횟수
SELECT 
    command_name,
    SUM(calls) as total_calls,
    AVG(usec_per_call) as avg_duration_microsec
FROM redis_command_stats
GROUP BY command_name
ORDER BY total_calls DESC;

-- 매칭 큐 대기 시간 분석  
SELECT 
    world_type,
    AVG(wait_time_seconds) as avg_wait_time,
    MAX(wait_time_seconds) as max_wait_time
FROM matching_stats
WHERE created_at > now() - 1h
GROUP BY world_type;
```

## 🛠️ 성능 튜닝

### 1. 메모리 최적화

```bash
# Redis 메모리 정책 설정
CONFIG SET maxmemory-policy allkeys-lru

# 메모리 사용량 확인
INFO memory

# 키별 메모리 사용량 분석
MEMORY USAGE matching:queue:FANTASY

# 만료되지 않은 키 확인
SCAN 0 MATCH * COUNT 1000
```

### 2. 성능 최적화 설정

```properties
# Redis 설정 (redis.conf)
# 메모리 최적화
maxmemory 2gb
maxmemory-policy allkeys-lru
maxmemory-samples 5

# 네트워크 최적화
tcp-keepalive 300
timeout 0

# 클라이언트 연결 최적화  
maxclients 10000

# 저장 최적화 (개발환경에서는 비활성화)
save ""
stop-writes-on-bgsave-error no

# 로그 레벨
loglevel notice
```

### 3. Java 클라이언트 최적화

```java
@Configuration
public class RedisOptimizationConfig {
    
    @Bean
    public LettuceConnectionFactory optimizedConnectionFactory() {
        RedisStandaloneConfiguration config = new RedisStandaloneConfiguration();
        config.setHostName(redisHost);
        config.setPort(redisPort);
        
        // 커넥션 풀 설정
        GenericObjectPoolConfig<StatefulRedisConnection<String, String>> poolConfig = 
            new GenericObjectPoolConfig<>();
        poolConfig.setMaxTotal(50);        // 최대 연결 수
        poolConfig.setMaxIdle(20);         // 최대 유휴 연결 수
        poolConfig.setMinIdle(5);          // 최소 유휴 연결 수
        poolConfig.setTestOnBorrow(true);  // 연결 시 유효성 검사
        poolConfig.setTestWhileIdle(true); // 유휴 상태에서 유효성 검사
        
        // 클라이언트 설정
        LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()
            .commandTimeout(Duration.ofSeconds(2))      // 명령 타임아웃
            .shutdownTimeout(Duration.ofMillis(100))    // 종료 타임아웃
            .poolConfig(poolConfig)                     // 풀 설정 적용
            .build();
        
        return new LettuceConnectionFactory(config, clientConfig);
    }
}
```

## 🔧 트러블슈팅 가이드

### 1. 자주 발생하는 문제들

#### 메모리 부족 (Out of Memory)
```bash
# 현재 메모리 상태 확인
INFO memory

# 가장 큰 키들 찾기
MEMORY USAGE key_name

# 만료되지 않은 키 정리
SCAN 0 MATCH pattern* COUNT 1000
```

**해결 방법:**
1. TTL 설정 확인 및 조정
2. 불필요한 데이터 정리  
3. 메모리 정책 변경 (`allkeys-lru`)
4. 메모리 증설

#### 연결 타임아웃
```bash
# 연결 상태 확인
INFO clients

# 네트워크 지연 측정  
--latency-history

# 느린 쿼리 로그 확인
SLOWLOG GET 10
```

**해결 방법:**
1. 연결 풀 설정 조정
2. 타임아웃 값 증가
3. 네트워크 구성 점검
4. Redis 서버 리소스 확인

### 2. 디버깅 명령어 모음

```bash
# 실시간 명령어 모니터링
MONITOR

# 메모리 사용량 상세 분석
MEMORY DOCTOR

# 클라이언트 목록 및 상태
CLIENT LIST

# 슬로우 로그 분석
SLOWLOG GET 100

# 키스페이스 통계
INFO keyspace

# 서버 전체 통계
INFO all
```

## 📋 모니터링 체크리스트

### 일일 점검 항목
- [ ] Redis 서버 상태 (UP/DOWN)
- [ ] 메모리 사용량 (< 80%)
- [ ] 연결된 클라이언트 수 (< 1000)
- [ ] 에러 로그 확인
- [ ] 백업 상태 확인

### 주간 점검 항목  
- [ ] 성능 트렌드 분석
- [ ] 매칭 큐 통계 리뷰
- [ ] 채팅방 활성도 분석
- [ ] 캐시 히트율 확인
- [ ] 용량 계획 검토

### 월간 점검 항목
- [ ] 장기 성능 트렌드 분석
- [ ] 아키텍처 최적화 검토  
- [ ] 모니터링 도구 업데이트
- [ ] 알림 규칙 조정
- [ ] 문서 업데이트

이러한 체계적인 모니터링과 성능 관리를 통해 DungeonTalk의 Redis 시스템을 안정적으로 운영할 수 있습니다.