# DungeonTalk MongoDB 사용 현황

## 📋 개요

DungeonTalk 백엔드에서는 **MongoDB**를 사용하여 실시간 메시지 데이터와 게임 세션 정보를 저장하고 관리합니다. PostgreSQL과의 **하이브리드 데이터베이스 구조**를 채택하여 각 데이터베이스의 장점을 극대화했습니다.

## 🏗️ 하이브리드 데이터베이스 아키텍처

### 데이터베이스 역할 분담

| 데이터베이스 | 주요 역할 | 데이터 특성 | 예시 |
|-------------|-----------|-------------|------|
| **PostgreSQL** | 핵심 비즈니스 데이터 | 구조화된 관계형 데이터, ACID 보장 | 사용자, 캐릭터, 게임 정보, 통계 |
| **MongoDB** | 실시간 메시지 & 세션 데이터 | 비구조화된 문서형 데이터, 확장성 | 채팅 메시지, AI 게임 히스토리 |

### 데이터 플로우
```
[클라이언트] 
    ↓ 채팅 메시지
[Spring Boot] → [MongoDB] (메시지 저장)
    ↓ 사용자 정보 조회
[Spring Boot] → [PostgreSQL] (사용자 데이터)
```

## 📊 MongoDB 컬렉션 구조

### 1. 채팅 시스템 (Chat System)

#### `chat_rooms` 컬렉션
```javascript
{
  "_id": "room-uuid-123",
  "roomName": "친구들과 채팅",
  "roomType": "PLAYER",      // PLAYER or GAME
  "mode": "MULTI",           // SINGLE or MULTI
  "maxCapacity": 10,
  "createdAt": ISODate("2024-01-15T10:30:00Z"),
  "updatedAt": ISODate("2024-01-15T14:30:00Z")
}
```

**주요 특징:**
- **roomType**: 플레이어 채팅방과 게임 채팅방 구분
- **mode**: 1:1 채팅 vs 그룹 채팅 구분
- **maxCapacity**: null이면 기본값 적용, 0이면 무제한

#### `chat_messages` 컬렉션
```javascript
{
  "_id": "msg-uuid-456",
  "roomId": "room-uuid-123",     // 외래키 역할
  "senderId": "member-uuid-789", // PostgreSQL Member ID 참조
  "receiverId": null,            // 1:1 채팅 시 사용
  "content": "안녕하세요!",
  "type": "TALK",               // JOIN, TALK, LEAVE
  "createdAt": ISODate("2024-01-15T14:30:00Z"),
  "updatedAt": ISODate("2024-01-15T14:30:00Z")
}
```

**인덱스 구조:**
```javascript
// 복합 인덱스: 채팅방별 최신순 조회 최적화
db.chat_messages.createIndex({
  "roomId": 1, 
  "createdAt": 1
}, { name: "room_created_idx" })

// 단일 인덱스: 빠른 룸 조회
db.chat_messages.createIndex({ "roomId": 1 })
```

### 2. AI 게임 시스템 (AI Game System)

#### `ai_game_rooms` 컬렉션
```javascript
{
  "_id": "ai-room-uuid-123",
  "gameId": "game-uuid-456",        // PostgreSQL Game ID 참조
  "roomName": "던전 탐험기",
  "status": "ACTIVE",               // CREATED, ACTIVE, PAUSED, COMPLETED, ERROR
  "currentPhase": "TURN_INPUT",     // WAITING, TURN_INPUT, AI_RESPONSE, ENDED
  "currentTurn": 5,                 // 현재 턴 번호 (1부터 시작)
  "maxParticipants": 4,
  "participants": [                 // PostgreSQL Member ID 배열
    "member-uuid-789",
    "member-uuid-101"
  ],
  "gameSettings": "{\"worldType\":\"FANTASY\",\"difficulty\":\"NORMAL\"}", // JSON 문자열
  "createdAt": ISODate("2024-01-15T10:00:00Z")
}
```

**게임 상태 관리:**
- **status**: 게임방 전체 상태 (생성→활성→완료)  
- **currentPhase**: 현재 턴의 진행 단계
- **currentTurn**: 턴제 게임의 현재 턴 번호

#### `ai_game_messages` 컬렉션
```javascript
{
  "_id": "ai-msg-uuid-789",
  "aiGameRoomId": "ai-room-uuid-123",  // AI 게임방 ID
  "gameId": "game-uuid-456",           // 성능을 위한 중복 저장
  "senderId": "member-uuid-789",       // 발신자 ID
  "senderNickname": "플레이어1",       // UI 표시용
  "content": "던전 안으로 들어갑니다.",
  "messageType": "USER",              // USER, AI, SYSTEM, TURN_START, TURN_END
  "turnNumber": 3,                    // 메시지가 속한 턴
  "messageOrder": 1,                  // 턴 내 메시지 순서
  "createdAt": ISODate("2024-01-15T14:35:00Z")
}
```

**메시지 타입별 용도:**
- **USER**: 플레이어 액션 메시지
- **AI**: AI 응답 메시지  
- **SYSTEM**: 시스템 알림
- **TURN_START/TURN_END**: 턴 구분자

**인덱스 구조:**
```javascript
// AI 컨텍스트 조회용 (최근 메시지)
db.ai_game_messages.createIndex({
  "aiGameRoomId": 1,
  "createdAt": -1
}, { name: "idx_room_created_desc", background: true })

// 턴별 메시지 조회용
db.ai_game_messages.createIndex({
  "aiGameRoomId": 1,
  "turnNumber": 1,
  "messageOrder": 1  
}, { name: "idx_room_turn_order", background: true })
```

## 🔄 데이터 처리 패턴

### 1. 채팅 메시지 처리 플로우

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Boot
    participant M as MongoDB
    participant P as PostgreSQL
    participant R as Redis
    
    C->>S: 채팅 메시지 전송
    S->>P: 사용자 정보 조회 (닉네임)
    P-->>S: 사용자 정보 반환
    S->>M: 메시지 저장 (chat_messages)
    M-->>S: 저장 완료
    S->>R: Redis Pub/Sub으로 실시간 전송
    R-->>C: WebSocket으로 메시지 브로드캐스트
```

**Java 코드 예시:**
```java
@Service
public class ChatMessageService {
    
    @Autowired
    private ChatMessageRepository chatMessageRepository;
    
    @Autowired 
    private RedisPublisher redisPublisher;
    
    public ChatMessageDto saveAndPublishMessage(ChatMessageSendRequestDto request) {
        // 1. MongoDB에 메시지 저장
        ChatMessage message = ChatMessage.builder()
            .roomId(request.getRoomId())
            .senderId(request.getMemberId())
            .content(request.getMessage())
            .type(MessageType.TALK)
            .build();
            
        ChatMessage saved = chatMessageRepository.save(message);
        
        // 2. Redis Pub/Sub으로 실시간 전송
        ChatMessageDto dto = ChatMessageDto.from(saved);
        redisPublisher.publish(request.getRoomId(), 
            objectMapper.writeValueAsString(dto));
        
        return dto;
    }
}
```

### 2. AI 게임 메시지 처리 플로우

```mermaid
sequenceDiagram
    participant P as Player
    participant S as Spring Boot
    participant M as MongoDB
    participant AI as AI Service
    participant WS as WebSocket
    
    P->>S: 플레이어 액션 전송
    S->>M: USER 메시지 저장
    S->>M: AI 컨텍스트 메시지 조회 (최근 N개)
    M-->>S: 컨텍스트 메시지 반환
    S->>AI: AI 응답 생성 요청
    AI-->>S: AI 응답 반환
    S->>M: AI 메시지 저장
    S->>WS: 실시간 메시지 브로드캐스트
```

**Java 코드 예시:**
```java
@Service
public class AiGameMessageService {
    
    public AiGameMessageResponse saveUserMessage(String roomId, String senderId, String content, int turnNumber) {
        // 메시지 순서 자동 계산
        int nextOrder = calculateNextMessageOrder(roomId, turnNumber);
        
        // MongoDB에 사용자 메시지 저장
        AiGameMessage message = AiGameMessage.builder()
            .aiGameRoomId(roomId)
            .senderId(senderId)  
            .content(content)
            .messageType(AiMessageType.USER)
            .turnNumber(turnNumber)
            .messageOrder(nextOrder)
            .build();
            
        return AiGameMessageResponse.from(
            aiGameMessageRepository.save(message)
        );
    }
    
    // AI 컨텍스트를 위한 최근 메시지 조회
    public List<AiGameMessage> getRecentMessagesForContext(String roomId, int messageCount) {
        Pageable pageable = PageRequest.of(0, messageCount);
        return aiGameMessageRepository
            .findByAiGameRoomIdOrderByCreatedAtDesc(roomId, pageable);
    }
}
```

## 📈 성능 최적화 전략

### 1. 인덱스 전략

#### 채팅 메시지 인덱스
```javascript
// 1. 채팅방별 최신순 조회 (가장 빈번)
{
  "roomId": 1,
  "createdAt": 1
}

// 2. 사용자별 메시지 조회 (개인 히스토리)
{
  "senderId": 1,
  "createdAt": -1
}
```

#### AI 게임 메시지 인덱스
```javascript  
// 1. AI 컨텍스트 조회 (핵심 성능)
{
  "aiGameRoomId": 1,
  "createdAt": -1
}

// 2. 턴별 메시지 조회 (턴제 게임)
{
  "aiGameRoomId": 1,
  "turnNumber": 1,
  "messageOrder": 1
}

// 3. 게임별 통계 (선택적)
{
  "gameId": 1,
  "messageType": 1
}
```

### 2. 쿼리 최적화

#### 페이징 최적화
```java
// 일반 페이징 (total count 계산 - 비용 높음)
Page<ChatMessage> findByRoomId(String roomId, Pageable pageable);

// Slice 사용 (total count 없음 - 성능 우수)  
Slice<ChatMessage> findByRoomId(String roomId, Pageable pageable);

// 초기 로딩 최적화 (고정 개수)
List<ChatMessage> findTop50ByRoomIdOrderByCreatedAtDesc(String roomId);
```

#### 집계 쿼리 최적화
```java
// MongoDB Aggregation Pipeline 활용
@Aggregation({
    "{ $match: { 'aiGameRoomId': ?0 } }",
    "{ $group: { '_id': '$messageType', 'count': { $sum: 1 } } }",
    "{ $sort: { 'count': -1 } }"
})
List<MessageTypeCount> getMessageTypeStatistics(String roomId);
```

### 3. 메모리 최적화

#### 프로젝션 활용
```java
// 전체 필드 조회 (비효율적)
List<AiGameMessage> findAll();

// 필요한 필드만 조회 (효율적)
@Query(value = "{}", fields = "{ 'content': 1, 'messageType': 1, 'createdAt': 1 }")
List<AiGameMessage> findMessageSummary();
```

#### 캐시 전략
```java
@Cacheable(value = "chatRoomCache", key = "#roomId")
public ChatRoom getChatRoom(String roomId) {
    return chatRoomRepository.findById(roomId).orElse(null);
}

@CacheEvict(value = "chatRoomCache", key = "#roomId")
public void updateChatRoom(String roomId, ChatRoom room) {
    chatRoomRepository.save(room);
}
```

## 🔧 자동 인덱스 관리

### 인덱스 자동 생성 설정

```java
@Component
public class AiGameMessageIndexConfig {
    
    @PostConstruct
    public void initIndexes() {
        IndexOperations indexOps = mongoTemplate.indexOps("ai_game_messages");
        
        // 1. 게임방별 최근 메시지 조회용
        createIndexIfNotExists(indexOps, "idx_room_created_desc",
            new Index().on("aiGameRoomId", Sort.Direction.ASC)
                      .on("createdAt", Sort.Direction.DESC)
                      .background());
                      
        // 2. 턴별 메시지 조회용                
        createIndexIfNotExists(indexOps, "idx_room_turn_order",
            new Index().on("aiGameRoomId", Sort.Direction.ASC)
                      .on("turnNumber", Sort.Direction.ASC)
                      .on("messageOrder", Sort.Direction.ASC)
                      .background());
    }
}
```

**설정 파일:**
```properties
# MongoDB 인덱스 자동 생성 활성화
app.mongodb.auto-index=true

# MongoDB 연결 설정  
spring.data.mongodb.host=${SPRING_DATA_MONGODB_HOST}
spring.data.mongodb.port=${SPRING_DATA_MONGODB_PORT}
spring.data.mongodb.database=${SPRING_DATA_MONGODB_DATABASE}
```

## 📊 모니터링 및 관리

### 1. 성능 지표 모니터링

```javascript
// 컬렉션별 크기 확인
db.stats()
db.chat_messages.stats()
db.ai_game_messages.stats()

// 인덱스 사용량 확인  
db.chat_messages.getIndexes()
db.ai_game_messages.explain("executionStats")
  .find({"aiGameRoomId": "room-123"})
  .sort({"createdAt": -1})

// 슬로우 쿼리 모니터링
db.setProfilingLevel(1, { slowms: 100 })
db.system.profile.find().sort({ts: -1}).limit(10)
```

### 2. 데이터 관리

#### 오래된 데이터 정리
```java
@Scheduled(cron = "0 0 2 * * ?") // 매일 새벽 2시 실행
public void cleanupOldMessages() {
    Instant cutoffDate = Instant.now().minus(90, ChronoUnit.DAYS);
    
    // 90일 이전 채팅 메시지 삭제
    Query query = Query.query(Criteria.where("createdAt").lt(cutoffDate));
    long deletedCount = mongoTemplate.remove(query, ChatMessage.class)
        .getDeletedCount();
        
    log.info("정리된 오래된 채팅 메시지 수: {}", deletedCount);
}
```

#### TTL 인덱스 설정
```javascript
// 90일 후 자동 삭제 (TTL 인덱스)
db.chat_messages.createIndex(
  { "createdAt": 1 }, 
  { expireAfterSeconds: 7776000 } // 90일
)
```

## 🎯 사용 사례별 쿼리 패턴

### 1. 채팅방 최근 메시지 조회
```java
// 최근 50개 메시지 조회 (초기 로딩)
public List<ChatMessage> getRecentMessages(String roomId) {
    return chatMessageRepository
        .findTop50ByRoomIdOrderByCreatedAtDesc(roomId);
}

// 페이징 기반 이전 메시지 조회 (무한 스크롤)
public Page<ChatMessage> getMessageHistory(String roomId, Pageable pageable) {
    return chatMessageRepository
        .findByRoomIdOrderByCreatedAtDesc(roomId, pageable);
}
```

### 2. AI 게임 컨텍스트 조회
```java
// AI에게 제공할 컨텍스트 메시지 (최근 10개)
public List<AiGameMessage> getAiContext(String roomId) {
    Pageable pageable = PageRequest.of(0, 10);
    return aiGameMessageRepository
        .findByAiGameRoomIdOrderByCreatedAtDesc(roomId, pageable);
}

// 특정 턴의 모든 메시지 조회
public List<AiGameMessage> getTurnMessages(String roomId, int turnNumber) {
    return aiGameMessageRepository.findTurnMessages(roomId, turnNumber);
}
```

### 3. 게임 통계 및 분석
```java
// 게임별 메시지 통계
@Aggregation({
    "{ $match: { 'gameId': ?0 } }",
    "{ $group: { ",
    "    '_id': '$messageType', ",
    "    'count': { $sum: 1 }, ",
    "    'avgLength': { $avg: { $strLenCP: '$content' } }",
    "} }"
})
List<MessageStats> getGameMessageStats(String gameId);

// 활성 게임방 조회
public List<AiGameRoom> getActiveGameRooms() {
    return mongoTemplate.find(
        Query.query(Criteria.where("status").is(AiGameStatus.ACTIVE)),
        AiGameRoom.class
    );
}
```

## 🚀 향후 개선 계획

### 1. 샤딩 전략
```javascript
// 메시지 데이터 샤딩 (roomId 기반)
sh.shardCollection("dungeontalk.chat_messages", {"roomId": 1})
sh.shardCollection("dungeontalk.ai_game_messages", {"aiGameRoomId": 1})
```

### 2. 읽기 복제본 활용
```java
// 읽기 전용 쿼리는 복제본으로 분산
@ReadPreference(ReadPreference.SECONDARY)
public class ChatMessageReadService {
    // 읽기 전용 서비스
}
```

### 3. 아카이빙 전략
- 오래된 메시지는 별도 아카이브 컬렉션으로 이동
- 압축 및 콜드 스토리지 활용
- 검색 성능 유지를 위한 계층화 저장

이러한 MongoDB 활용 전략을 통해 DungeonTalk의 실시간 메시지 시스템을 효율적으로 운영하고 있습니다.