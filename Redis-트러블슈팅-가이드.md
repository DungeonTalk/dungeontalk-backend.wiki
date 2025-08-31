# Redis 트러블슈팅 가이드

## 🚨 긴급 상황 대응

### 1. Redis 서버 다운

#### 증상
- `RedisConnectionFailureException` 발생
- Health Check 실패
- WebSocket 메시지 전송 실패
- 매칭 시스템 중단

#### 즉시 대응
```bash
# 1. Redis 프로세스 확인
ps aux | grep redis

# 2. Redis 서비스 재시작
sudo systemctl restart redis
# 또는
sudo service redis-server restart

# 3. 로그 확인
tail -f /var/log/redis/redis-server.log

# 4. 연결 테스트
redis-cli ping
```

#### 애플리케이션 대응
```java
@Component
@RequiredArgsConstructor
public class RedisFailoverHandler {
    
    @EventListener
    public void handleRedisConnectionFailure(RedisConnectionFailureEvent event) {
        log.error("Redis 연결 실패 감지: {}", event.getCause().getMessage());
        
        // 1. 서킷 브레이커 활성화
        circuitBreaker.open();
        
        // 2. 캐시 우회 모드 활성화  
        cacheManager.setBypassMode(true);
        
        // 3. 매칭 시스템 일시 중단
        matchingService.pauseMatching();
        
        // 4. 관리자 알림
        alertService.sendCriticalAlert("Redis 서버 다운", 
            "즉시 확인이 필요합니다.");
    }
}
```

### 2. 메모리 부족 (OOM)

#### 증상
- `(error) OOM command not allowed when used memory > 'maxmemory'`
- 새로운 데이터 저장 실패
- 캐시 미스율 급증

#### 즉시 대응
```bash
# 1. 현재 메모리 상태 확인
redis-cli INFO memory

# 2. 큰 키들 식별
redis-cli --bigkeys

# 3. 메모리 정책 확인 및 변경
redis-cli CONFIG GET maxmemory-policy
redis-cli CONFIG SET maxmemory-policy allkeys-lru

# 4. 임시 메모리 증설 (가능한 경우)
redis-cli CONFIG SET maxmemory 4gb
```

#### 데이터 정리 스크립트
```bash
#!/bin/bash
# 오래된 매칭 데이터 정리

redis-cli << EOF
# 만료된 사용자 매칭 정보 찾기
SCAN 0 MATCH matching:user:* COUNT 100
# TTL이 없는 키들에 TTL 설정
FOR key IN matching_users:
    TTL_VAL = TTL key
    IF TTL_VAL == -1:
        EXPIRE key 600
EOF
```

### 3. 성능 저하

#### 증상
- 응답 시간 급증 (> 100ms)
- `SLOWLOG`에 쿼리 누적
- CPU 사용률 급증

#### 진단 및 해결
```bash
# 1. 슬로우 로그 분석
redis-cli SLOWLOG GET 50

# 2. 현재 실행 중인 명령 확인
redis-cli CLIENT LIST

# 3. 실시간 모니터링
redis-cli --latency-history

# 4. 문제 클라이언트 연결 끊기 (필요시)
redis-cli CLIENT KILL IP:PORT
```

#### 성능 최적화
```java
// 대량 데이터 처리 시 파이프라이닝 사용
public void optimizedBulkInsert(Map<String, String> data) {
    List<Object> results = redisTemplate.executePipelined(
        new RedisCallback<Object>() {
            @Override
            public Object doInRedis(RedisConnection connection) {
                data.forEach((key, value) -> {
                    connection.set(key.getBytes(), value.getBytes());
                });
                return null;
            }
        }
    );
}

// 배치 조회로 네트워크 호출 최소화
public Map<String, String> optimizedBulkGet(List<String> keys) {
    List<String> values = redisTemplate.opsForValue().multiGet(keys);
    // ... 결과 처리
}
```

## 🔧 일반적인 문제 해결

### 1. 연결 풀 고갈

#### 증상
```
Could not get a resource from the pool
PoolExhaustedException: Pool exhausted
```

#### 해결책
```java
@Configuration
public class RedisPoolConfig {
    
    @Bean
    public LettuceConnectionFactory connectionFactory() {
        GenericObjectPoolConfig<StatefulRedisConnection<String, String>> poolConfig = 
            new GenericObjectPoolConfig<>();
            
        // 풀 크기 조정
        poolConfig.setMaxTotal(100);     // 기본값 8 -> 100
        poolConfig.setMaxIdle(50);       // 기본값 8 -> 50  
        poolConfig.setMinIdle(10);       // 기본값 0 -> 10
        
        // 대기 시간 설정
        poolConfig.setMaxWait(Duration.ofSeconds(5));
        
        // 연결 유효성 검사
        poolConfig.setTestOnBorrow(true);
        poolConfig.setTestWhileIdle(true);
        poolConfig.setTimeBetweenEvictionRuns(Duration.ofMinutes(1));
        
        LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()
            .poolConfig(poolConfig)
            .build();
            
        return new LettuceConnectionFactory(redisStandaloneConfig, clientConfig);
    }
}
```

### 2. 직렬화 오류

#### 증상
```
SerializationException: Cannot deserialize
ClassCastException: cannot be cast to
```

#### 해결책
```java
// 호환 가능한 직렬화 설정
@Bean
public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
    RedisTemplate<String, Object> template = new RedisTemplate<>();
    template.setConnectionFactory(factory);
    
    // JSON 직렬화 (타입 정보 포함)
    ObjectMapper mapper = new ObjectMapper();
    mapper.registerModule(new JavaTimeModule());
    mapper.activateDefaultTyping(
        mapper.getPolymorphicTypeValidator(), 
        ObjectMapper.DefaultTyping.NON_FINAL,
        JsonTypeInfo.As.PROPERTY
    );
    
    GenericJackson2JsonRedisSerializer serializer = 
        new GenericJackson2JsonRedisSerializer(mapper);
    
    template.setKeySerializer(new StringRedisSerializer());
    template.setValueSerializer(serializer);
    template.setHashKeySerializer(new StringRedisSerializer());
    template.setHashValueSerializer(serializer);
    
    return template;
}
```

### 3. TTL 관리 문제

#### 메모리 누수 (TTL 미설정)
```java
// 잘못된 예시
redisTemplate.opsForValue().set("key", "value"); // TTL 없음

// 올바른 예시  
redisTemplate.opsForValue().set("key", "value", Duration.ofMinutes(30));

// 기존 키에 TTL 추가
redisTemplate.expire("key", Duration.ofMinutes(30));

// TTL 확인
Duration ttl = redisTemplate.getExpire("key");
```

#### TTL 일괄 설정 스크립트
```bash
#!/bin/bash
# TTL이 없는 키들에 기본 TTL 설정

redis-cli << 'EOF'
local keys = redis.call('SCAN', 0, 'MATCH', 'matching:user:*', 'COUNT', 1000)[2]
for i = 1, #keys do
    local ttl = redis.call('TTL', keys[i])
    if ttl == -1 then
        redis.call('EXPIRE', keys[i], 600)
    end
end
EOF
```

### 4. Pub/Sub 메시지 유실

#### 원인 분석
1. 구독자 연결 끊김
2. 메시지 처리 지연
3. Redis 메모리 부족으로 인한 클라이언트 연결 해제

#### 해결책
```java
@Component
public class ReliablePubSubListener implements MessageListener {
    
    private final SimpMessageSendingOperations messagingTemplate;
    private final RedisTemplate<String, String> redisTemplate;
    
    @Override
    public void onMessage(Message message, byte[] pattern) {
        String channel = new String(message.getChannel());
        String payload = new String(message.getBody());
        
        try {
            processMessage(channel, payload);
        } catch (Exception e) {
            log.error("메시지 처리 실패 - Channel: {}, Message: {}", channel, payload, e);
            
            // 실패한 메시지를 별도 큐에 저장 (재처리용)
            storeFailedMessage(channel, payload, e.getMessage());
        }
    }
    
    private void storeFailedMessage(String channel, String payload, String error) {
        String key = "failed:messages:" + System.currentTimeMillis();
        Map<String, String> failedMessage = Map.of(
            "channel", channel,
            "payload", payload, 
            "error", error,
            "timestamp", Instant.now().toString()
        );
        
        redisTemplate.opsForHash().putAll(key, failedMessage);
        redisTemplate.expire(key, Duration.ofHours(24)); // 24시간 보관
    }
    
    // 실패한 메시지 재처리 스케줄러
    @Scheduled(fixedDelay = 60000)
    public void retryFailedMessages() {
        Set<String> failedKeys = redisTemplate.keys("failed:messages:*");
        
        if (failedKeys != null) {
            for (String key : failedKeys) {
                Map<Object, Object> failedMessage = redisTemplate.opsForHash().entries(key);
                
                try {
                    processMessage(
                        (String) failedMessage.get("channel"),
                        (String) failedMessage.get("payload")
                    );
                    
                    // 성공 시 실패 기록 삭제
                    redisTemplate.delete(key);
                    
                } catch (Exception e) {
                    log.warn("재처리 실패: {}", key);
                }
            }
        }
    }
}
```

## 🔍 디버깅 도구 및 기법

### 1. Redis CLI 디버깅 명령어

```bash
# 실시간 명령어 모니터링
redis-cli MONITOR

# 특정 패턴의 키 검색
redis-cli --scan --pattern "matching:*"

# 키별 메모리 사용량
redis-cli MEMORY USAGE key_name

# 클라이언트 연결 정보
redis-cli CLIENT LIST

# 서버 통계 정보
redis-cli INFO all

# 슬로우 로그 (100 마이크로초 이상)
redis-cli CONFIG SET slowlog-log-slower-than 100
redis-cli SLOWLOG GET 10
```

### 2. Java 애플리케이션 디버깅

```java
@Component
@Slf4j
public class RedisDebugger {
    
    private final RedisTemplate<String, String> redisTemplate;
    
    // 키 패턴별 통계
    public Map<String, Long> analyzeKeyPatterns() {
        Map<String, Long> patterns = new HashMap<>();
        
        Set<String> allKeys = redisTemplate.keys("*");
        if (allKeys != null) {
            for (String key : allKeys) {
                String pattern = extractPattern(key);
                patterns.merge(pattern, 1L, Long::sum);
            }
        }
        
        return patterns;
    }
    
    // 메모리 사용량 분석
    public List<KeyMemoryInfo> analyzeMemoryUsage() {
        List<KeyMemoryInfo> memoryInfo = new ArrayList<>();
        Set<String> keys = redisTemplate.keys("*");
        
        if (keys != null) {
            for (String key : keys) {
                try {
                    // Redis 6.0+ MEMORY USAGE 명령
                    Long memoryUsage = redisTemplate.execute(connection -> {
                        return connection.execute("MEMORY", "USAGE", key.getBytes());
                    });
                    
                    memoryInfo.add(new KeyMemoryInfo(key, memoryUsage));
                } catch (Exception e) {
                    log.debug("메모리 사용량 조회 실패: {}", key);
                }
            }
        }
        
        return memoryInfo.stream()
            .sorted((a, b) -> Long.compare(b.getMemoryUsage(), a.getMemoryUsage()))
            .limit(50) // 상위 50개
            .collect(Collectors.toList());
    }
    
    private String extractPattern(String key) {
        // "matching:user:123" -> "matching:user:*"
        String[] parts = key.split(":");
        if (parts.length > 2) {
            return String.join(":", Arrays.copyOf(parts, parts.length - 1)) + ":*";
        }
        return key;
    }
}
```

### 3. 성능 프로파일링

```java
@Aspect
@Component
public class RedisPerformanceProfiler {
    
    @Around("execution(* org.springframework.data.redis.core.RedisTemplate.*(..))")
    public Object profileRedisOperations(ProceedingJoinPoint joinPoint) throws Throwable {
        StopWatch stopWatch = new StopWatch();
        stopWatch.start();
        
        String operation = joinPoint.getSignature().getName();
        Object[] args = joinPoint.getArgs();
        
        try {
            Object result = joinPoint.proceed();
            stopWatch.stop();
            
            long executionTime = stopWatch.getTotalTimeMillis();
            
            // 느린 작업 로깅 (100ms 이상)
            if (executionTime > 100) {
                log.warn("느린 Redis 작업 감지 - Operation: {}, Time: {}ms, Args: {}", 
                    operation, executionTime, Arrays.toString(args));
            }
            
            return result;
        } catch (Exception e) {
            stopWatch.stop();
            log.error("Redis 작업 실패 - Operation: {}, Time: {}ms, Error: {}", 
                operation, stopWatch.getTotalTimeMillis(), e.getMessage());
            throw e;
        }
    }
}
```

## 🛡️ 장애 복구 절차

### 1. 데이터 복구

#### Redis 데이터 백업
```bash
# RDB 스냅샷 생성
redis-cli BGSAVE

# AOF 재작성
redis-cli BGREWRITEAOF

# 데이터 내보내기
redis-cli --rdb dump.rdb

# 특정 키 패턴 백업
redis-cli --scan --pattern "matching:*" | xargs redis-cli DUMP > matching_backup.txt
```

#### 데이터 복구
```bash
# RDB 파일로 복구
cp backup.rdb /var/lib/redis/dump.rdb
systemctl restart redis

# 선택적 키 복구
while IFS= read -r line; do
    redis-cli RESTORE "$line"
done < backup_keys.txt
```

### 2. 클러스터 장애 복구

```bash
# 클러스터 상태 확인
redis-cli --cluster check 127.0.0.1:7000

# 실패한 노드 제거
redis-cli --cluster del-node 127.0.0.1:7000 <node-id>

# 새 노드 추가
redis-cli --cluster add-node 127.0.0.1:7003 127.0.0.1:7000

# 슬롯 재분배
redis-cli --cluster reshard 127.0.0.1:7000
```

### 3. 애플리케이션 레벨 복구

```java
@Component
public class RedisRecoveryManager {
    
    @EventListener
    public void handleRedisRecovery(RedisConnectionRecoveryEvent event) {
        log.info("Redis 연결 복구 시작");
        
        // 1. 캐시 재구성
        rebuildCriticalCaches();
        
        // 2. 매칭 큐 복구
        restoreMatchingQueues();
        
        // 3. 활성 세션 복구
        restoreActiveSessions();
        
        // 4. 서킷 브레이커 재설정
        circuitBreaker.reset();
        
        log.info("Redis 연결 복구 완료");
    }
    
    private void rebuildCriticalCaches() {
        // 중요한 캐시 데이터를 데이터베이스에서 재로딩
        cacheManager.evictAll();
        preloadCriticalData();
    }
    
    private void restoreMatchingQueues() {
        // 데이터베이스에서 매칭 대기 상태인 사용자들을 큐에 다시 추가
        List<MatchingUser> waitingUsers = matchingRepository.findWaitingUsers();
        for (MatchingUser user : waitingUsers) {
            matchingQueueManager.addToQueue(user.getMemberId(), user.getWorldType());
        }
    }
}
```

## 📊 장애 예방을 위한 모니터링

### 1. 예측적 알림 시스템

```java
@Scheduled(fixedDelay = 60000)
public void predictiveMonitoring() {
    try {
        Properties info = redisTemplate.getConnectionFactory()
            .getConnection().info("all");
        
        // 메모리 사용량 트렌드 분석
        double memoryGrowthRate = calculateMemoryGrowthRate();
        if (memoryGrowthRate > 10) { // 10% 이상 증가 시
            alertService.sendWarning("메모리 사용량 급증 감지", 
                String.format("증가율: %.2f%%/min", memoryGrowthRate));
        }
        
        // 연결 수 증가 패턴
        int clientGrowthRate = calculateClientGrowthRate();
        if (clientGrowthRate > 50) { // 50개 이상 증가 시  
            alertService.sendWarning("클라이언트 연결 급증", 
                String.format("증가량: %d/min", clientGrowthRate));
        }
        
        // 에러율 증가 감지
        double errorRate = calculateErrorRate();
        if (errorRate > 5) { // 5% 이상 에러율
            alertService.sendCritical("Redis 에러율 급증", 
                String.format("에러율: %.2f%%", errorRate));
        }
        
    } catch (Exception e) {
        log.error("예측 모니터링 실행 중 오류", e);
    }
}
```

### 2. 자동 복구 시스템

```java
@Component
@ConditionalOnProperty("redis.auto-recovery.enabled")
public class RedisAutoRecovery {
    
    @EventListener
    public void handleMemoryPressure(RedisMemoryPressureEvent event) {
        if (event.getMemoryUsagePercent() > 85) {
            log.info("메모리 압박 상황 - 자동 정리 시작");
            
            // 1. 만료된 키 강제 정리
            forceExpiredKeyCleanup();
            
            // 2. LRU 기반 캐시 정리
            triggerLRUEviction();
            
            // 3. 임시 데이터 정리
            cleanupTemporaryData();
            
            // 4. 관리자 알림
            alertService.sendInfo("자동 메모리 정리 완료", 
                "메모리 사용량이 정상화되었습니다.");
        }
    }
}
```

이러한 체계적인 트러블슈팅 가이드를 통해 DungeonTalk의 Redis 시스템에서 발생할 수 있는 다양한 문제들을 효과적으로 해결할 수 있습니다.