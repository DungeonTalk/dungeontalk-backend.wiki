# MongoDB 성능 최적화 가이드

## 개요

DungeonTalk의 MongoDB 성능을 최적화하기 위한 종합 가이드입니다.
실시간 채팅과 AI 게임 데이터의 특성을 고려한 최적화 전략을 제시합니다.

## 인덱스 최적화 전략

### 1. 현재 인덱스 구성

#### ChatMessage 컬렉션
```javascript
// 복합 인덱스 - 채팅 히스토리 조회 최적화
db.chat_messages.createIndex(
  { "roomId": 1, "createdAt": 1 }, 
  { name: "room_created_idx" }
)

// 단일 인덱스 - 사용자별 메시지 조회
db.chat_messages.createIndex(
  { "senderId": 1 }, 
  { name: "sender_idx" }
)
```

#### AiGameMessage 컬렉션 (자동 생성)
```javascript
// AI 컨텍스트 조회용 - 가장 중요
db.ai_game_messages.createIndex(
  { "aiGameRoomId": 1, "createdAt": -1 }, 
  { name: "idx_room_created_desc", background: true }
)

// 턴제 게임 메시지 순서 조회용
db.ai_game_messages.createIndex(
  { "aiGameRoomId": 1, "turnNumber": 1, "messageOrder": 1 }, 
  { name: "idx_room_turn_order", background: true }
)
```

### 2. 인덱스 최적화 규칙

#### ESR 원칙 (Equality, Sort, Range)
```javascript
// ✅ 올바른 인덱스 순서
{ "roomId": 1, "createdAt": -1 }  // Equality 먼저, Sort 나중

// ❌ 잘못된 인덱스 순서  
{ "createdAt": -1, "roomId": 1 }  // Sort가 먼저 오면 비효율적
```

#### 선택도(Selectivity) 고려
```javascript
// 높은 선택도 필드를 앞에 배치
{ "aiGameRoomId": 1, "turnNumber": 1, "messageOrder": 1 }
//  ↑ 고유값 많음    ↑ 중간        ↑ 고유값 많음
```

### 3. 인덱스 모니터링

#### 인덱스 사용률 확인
```javascript
// 인덱스 통계 조회
db.chat_messages.aggregate([
  { $indexStats: {} }
])

// 실행 계획 분석
db.chat_messages.find({"roomId": "room123"})
  .sort({"createdAt": -1})
  .explain("executionStats")
```

#### 미사용 인덱스 식별
```javascript
// 사용되지 않는 인덱스 찾기
db.runCommand({
  "collStats": "chat_messages",
  "indexDetails": true
})
```

## 쿼리 최적화

### 1. 페이지네이션 최적화

#### 기존 방식 (OFFSET 기반)
```java
// ❌ 성능 이슈 - 큰 offset에서 느림
Page<ChatMessage> findByRoomId(String roomId, Pageable pageable);
```

#### 최적화된 방식 (Cursor 기반)
```java
// ✅ 커서 기반 페이지네이션
public interface ChatMessageRepository {
    
    @Query("{ 'roomId': ?0, 'createdAt': { $lt: ?1 } }")
    List<ChatMessage> findByRoomIdAndCreatedAtBefore(
        String roomId, Instant cursor, Pageable pageable);
    
    // 초기 로드용
    List<ChatMessage> findTop50ByRoomIdOrderByCreatedAtDesc(String roomId);
}
```

#### 무한 스크롤 구현
```javascript
// 클라이언트 사이드 구현 예시
const loadMoreMessages = async (roomId, lastMessageTime) => {
  const response = await fetch(`/api/chat/${roomId}/messages`, {
    method: 'POST',
    body: JSON.stringify({
      cursor: lastMessageTime,
      limit: 50
    })
  });
  return response.json();
};
```

### 2. AI 게임 쿼리 최적화

#### 컨텍스트 메시지 조회 최적화
```java
// ✅ 최근 N개 메시지만 조회 (AI 컨텍스트 제한)
@Query("{ 'aiGameRoomId': ?0, 'turnNumber': { $gte: ?1 } }")
List<AiGameMessage> findRecentTurnsMessages(
    String aiGameRoomId, int fromTurn, Pageable pageable);
```

#### 턴별 메시지 집계 최적화
```javascript
// MongoDB Aggregation Pipeline 활용
db.ai_game_messages.aggregate([
  { $match: { "aiGameRoomId": "room123" } },
  { $group: {
      _id: "$turnNumber",
      messageCount: { $sum: 1 },
      lastMessage: { $last: "$content" }
  }},
  { $sort: { "_id": -1 } },
  { $limit: 10 }
])
```

### 3. 읽기 성능 최적화

#### Read Preference 설정
```yaml
# application.yml
spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/dungeontalk?readPreference=secondaryPreferred
```

#### Connection Pool 튜닝
```yaml
spring:
  data:
    mongodb:
      options:
        max-pool-size: 50        # 최대 연결 수
        min-pool-size: 10        # 최소 연결 수  
        max-idle-time: 300000    # 유휴 연결 타임아웃 (5분)
        max-connection-life-time: 600000  # 연결 최대 수명 (10분)
```

## 메모리 최적화

### 1. Working Set 관리

#### 인덱스 메모리 사용량 최적화
```javascript
// 인덱스 크기 확인
db.stats()
db.chat_messages.stats().indexSizes

// 부분 인덱스 활용 (활성 메시지만)
db.chat_messages.createIndex(
  { "roomId": 1, "createdAt": -1 }, 
  { 
    name: "active_messages_idx",
    partialFilterExpression: { "isActive": true }
  }
)
```

#### 문서 크기 최적화
```java
// ✅ 필요한 필드만 프로젝션
@Query(value = "{ 'roomId': ?0 }", fields = "{ 'content': 1, 'createdAt': 1 }")
List<ChatMessage> findEssentialFields(String roomId);

// ✅ 큰 배열 필드 분리
@Document
public class ChatMessage {
    // 핵심 필드만 유지
    private String content;
    private Instant createdAt;
    
    // 큰 메타데이터는 별도 컬렉션으로 분리 고려
}
```

### 2. 캐싱 전략

#### Redis 캐싱 활용
```java
@Service
public class ChatMessageService {
    
    @Cacheable(value = "recentMessages", key = "#roomId")
    public List<ChatMessage> getRecentMessages(String roomId) {
        return repository.findTop50ByRoomIdOrderByCreatedAtDesc(roomId);
    }
    
    @CacheEvict(value = "recentMessages", key = "#message.roomId")
    public void saveMessage(ChatMessage message) {
        repository.save(message);
    }
}
```

## 쓰기 성능 최적화

### 1. Bulk Operations 활용

#### 배치 삽입 최적화
```java
@Service
public class BulkMessageService {
    
    public void saveBulkMessages(List<ChatMessage> messages) {
        // ✅ Bulk Insert 사용
        mongoTemplate.insertAll(messages);
        
        // ❌ 개별 저장 (비효율적)
        // messages.forEach(repository::save);
    }
}
```

#### 배치 업데이트
```java
public void markMessagesAsRead(String roomId, String userId) {
    Query query = Query.query(
        Criteria.where("roomId").is(roomId)
               .and("readBy").nin(userId)
    );
    
    Update update = new Update().push("readBy", userId);
    
    mongoTemplate.updateMulti(query, update, ChatMessage.class);
}
```

### 2. Write Concern 튜닝

#### 실시간성 vs 안정성 균형
```yaml
# 실시간 채팅 - 속도 우선
spring:
  data:
    mongodb:
      write-concern: w1  # 단일 노드 확인만

# AI 게임 메시지 - 안정성 우선  
ai-game:
  mongodb:
    write-concern: majority  # 과반수 노드 확인
```

## 모니터링 및 프로파일링

### 1. 느린 쿼리 모니터링

#### 프로파일러 설정
```javascript
// 100ms 이상 쿼리 로깅
db.setProfilingLevel(1, { slowms: 100 })

// 프로파일 데이터 조회
db.system.profile.find().limit(5).sort({ ts: -1 }).pretty()
```

#### 성능 메트릭 수집
```java
@Component
public class MongoMetricsCollector {
    
    @EventListener
    public void onSlowQuery(SlowQueryEvent event) {
        log.warn("Slow query detected: {}ms - {}", 
                event.getDuration(), event.getQuery());
    }
}
```

### 2. 리소스 사용률 모니터링

#### 메모리 사용률
```javascript
// 메모리 통계
db.serverStatus().mem

// 연결 상태
db.serverStatus().connections
```

#### 인덱스 효율성
```javascript
// 인덱스 히트율
db.serverStatus().indexCounters
```

## 데이터 정리 정책

### 1. TTL 인덱스 활용

#### 임시 데이터 자동 삭제
```javascript
// 24시간 후 자동 삭제
db.temp_messages.createIndex(
  { "createdAt": 1 }, 
  { expireAfterSeconds: 86400 }
)
```

### 2. 아카이브 전략

#### 오래된 데이터 아카이브
```java
@Scheduled(cron = "0 0 2 * * ?") // 매일 새벽 2시
public void archiveOldMessages() {
    Instant cutoffDate = Instant.now().minus(90, ChronoUnit.DAYS);
    
    // 90일 이전 메시지를 아카이브 컬렉션으로 이동
    Query query = Query.query(
        Criteria.where("createdAt").lt(cutoffDate)
    );
    
    List<ChatMessage> oldMessages = mongoTemplate.find(query, ChatMessage.class);
    mongoTemplate.insertAll(oldMessages, "archived_chat_messages");
    mongoTemplate.remove(query, ChatMessage.class);
}
```

## 성능 벤치마크

### 1. 기본 성능 지표

| 작업 | 목표 응답시간 | 현재 성능 | 최적화 방법 |
|------|-------------|----------|-----------|
| 채팅 메시지 조회 (50개) | < 50ms | 30ms | 인덱스 최적화 완료 |
| AI 메시지 저장 | < 10ms | 8ms | Bulk insert 적용 |
| 턴별 메시지 조회 | < 100ms | 45ms | 복합 인덱스 적용 |
| 방 목록 조회 | < 200ms | 150ms | 캐싱 적용 |

### 2. 로드 테스트 시나리오

#### 동시 사용자 테스트
```bash
# JMeter를 이용한 동시성 테스트
# 1000명 동시 채팅 전송
jmeter -n -t chat_load_test.jmx -l results.jtl
```

#### 대용량 데이터 테스트
```javascript
// 100만 개 메시지 삽입 테스트
for(let i = 0; i < 1000000; i++) {
    db.chat_messages.insertOne({
        roomId: "test-room",
        content: `Test message ${i}`,
        createdAt: new Date()
    });
}
```

## 문제 해결 가이드

### 1. 일반적인 성능 이슈

#### 느린 쿼리 해결
```
증상: 메시지 조회가 느림
원인: 인덱스 누락 또는 비효율적 쿼리
해결: explain() 결과 분석 후 적절한 인덱스 생성
```

#### 메모리 부족
```
증상: MongoDB가 자주 재시작됨
원인: Working Set이 메모리보다 큼
해결: 인덱스 최적화, 문서 크기 줄이기, 메모리 증설
```

### 2. 특수 상황 대응

#### AI 응답 지연
```java
// AI 처리 중 표시를 위한 상태 관리
public void markAiProcessing(String roomId) {
    AiGameRoom room = repository.findById(roomId);
    room.updatePhase(AiGamePhase.AI_PROCESSING);
    repository.save(room);
}
```

#### 대량 메시지 처리
```java
// 배치 처리로 성능 향상
@Async
public void processBulkMessages(List<ChatMessage> messages) {
    messages.parallelStream()
           .collect(Collectors.groupingBy(ChatMessage::getRoomId))
           .forEach(this::processByRoom);
}
```