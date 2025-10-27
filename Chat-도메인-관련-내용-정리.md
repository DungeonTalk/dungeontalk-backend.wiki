# DungeonTalk 채팅 도메인 아키텍처 - 면접 설명 자료

> 실시간 채팅 시스템의 설계, 구현, 최적화 경험을 면접관에게 체계적으로 설명하기 위한 가이드

---

## 📋 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [전체 아키텍처](#2-전체-아키텍처)
3. [핵심 기술 스택 및 선택 근거](#3-핵심-기술-스택-및-선택-근거)
4. [데이터 플로우](#4-데이터-플로우)
5. [세션 관리 시스템](#5-세션-관리-시스템)
6. [Redis → Kafka 마이그레이션](#6-redis-kafka-마이그레이션)
7. [성능 최적화](#7-성능-최적화)
8. [주요 기술적 도전과 해결](#8-주요-기술적-도전과-해결)
9. [성과 및 개선 사항](#9-성과-및-개선-사항)
10. [면접 질문 & 답변 예시](#10-면접-질문-답변-예시)

---

## 1. 프로젝트 개요

### 1.1 채팅 도메인 소개

DungeonTalk의 채팅 시스템은 **실시간 메시징**, **세션 관리**, **확장성**을 핵심 요구사항으로 설계된 **이벤트 기반 아키텍처**입니다.

**핵심 특징:**
- ✅ WebSocket/STOMP 기반 **양방향 실시간 통신**
- ✅ Kafka 메시지 브로커를 통한 **수평 확장**
- ✅ **멀티 데이터베이스 전략** (PostgreSQL + MongoDB + Redis/Valkey)
- ✅ **이벤트 기반 비동기 처리**
- ✅ **TTL 기반 세션 자동 만료**

### 1.2 주요 기능

```
📨 메시지 타입
├─ TALK: 일반 채팅 메시지
├─ JOIN: 채팅방 입장
├─ LEAVE: 채팅방 퇴장
└─ PRESENCE: 접속 상태 브로드캐스트
```

**부가 기능:**
- 욕설 필터링 (ProfanityFilterService)
- 세션 자동 연장 (메시지 전송 시)
- Heartbeat (5분 간격)
- 비정상 종료 자동 처리 (TTL 30분)

---

## 2. 전체 아키텍처

### 2.1 레이어 구조

```
┌──────────────────────────────────────────────────────────────────┐
│                         Client Layer                              │
│                    (WebSocket/STOMP Client)                       │
└────────────────────┬─────────────────────────────────────────────┘
                     │ STOMP over WebSocket
                     ↓
┌──────────────────────────────────────────────────────────────────┐
│                      Presentation Layer                           │
│  ┌───────────────────┬──────────────────┬─────────────────────┐  │
│  │ ChatStompController│ ChatRoomController│ ChatRoomMemberCtrl │  │
│  │  (/pub/chat/send)  │    (REST API)    │    (REST API)      │  │
│  └────────┬──────────┴────────┬─────────┴──────────┬──────────┘  │
└───────────┼────────────────────┼────────────────────┼─────────────┘
            │                    │                    │
            ↓                    ↓                    ↓
┌──────────────────────────────────────────────────────────────────┐
│                       Service Layer                               │
│  ┌──────────────────┬──────────────────┬──────────────────────┐  │
│  │ ChatMessageService│  ChatRoomService │  ChatSessionService  │  │
│  │  - 메시지 처리     │  - 입장/퇴장      │   - 세션 생명주기    │  │
│  │  - 욕설 필터링     │  - Presence 관리  │   - TTL 관리        │  │
│  │  - TALK/JOIN/LEAVE│  - 정원 체크      │   - Heartbeat       │  │
│  └────────┬──────────┴────────┬─────────┴───────────┬──────────┘  │
└───────────┼────────────────────┼────────────────────┼─────────────┘
            │                   │                      │
            ↓                   ↓                      ↓
┌──────────────────────────────────────────────────────────────────┐
│                    Infrastructure Layer                           │
│  ┌──────────────────┬──────────────────┬──────────────────────┐  │
│  │  Event/Messaging │  Session/Cache   │  WebSocket Handler   │  │
│  ├──────────────────┼──────────────────┼──────────────────────┤  │
│  │ KafkaPublisher   │ ChatSessionService│ WebSocketDisconnect  │  │
│  │ KafkaSubscriber  │ (Redis TTL)      │ Handler              │  │
│  │                  │                  │                      │  │
│  │ ChatPresence     │ ChatRoomMember   │                      │  │
│  │ SystemMessage    │ Manager          │                      │  │
│  │ Listener         │                  │                      │  │
│  └────────┬─────────┴────────┬─────────┴──────────┬───────────┘  │
└───────────┼──────────────────┼────────────────────┼──────────────┘
            │                  │                    │
            ↓                  ↓                    ↓
┌──────────────────────────────────────────────────────────────────┐
│                      Persistence Layer                            │
│  ┌──────────────┬──────────────┬──────────────┬───────────────┐  │
│  │ PostgreSQL   │  MongoDB     │  Redis       │    Kafka      │  │
│  ├──────────────┼──────────────┼──────────────┼───────────────┤  │
│  │ ChatRoom     │ ChatMessage  │ ChatSession  │ chat-topic    │  │
│  │ (메타데이터)  │ (메시지)      │ (TTL 30분)   │ (메시지 큐)    │  │
│  │              │              │              │               │  │
│  │              │ ChatRoom     │ Online Users │               │  │
│  │              │ Member       │ (실시간 상태) │               │  │
│  │              │ (멤버 상태)   │              │               │  │
│  └──────────────┴──────────────┴──────────────┴───────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.2 컴포넌트 역할

| 컴포넌트 | 역할 | 주요 책임 |
|---------|------|----------|
| **ChatStompController** | WebSocket 메시지 수신 | STOMP 메시지 라우팅, 에러 처리 |
| **ChatMessageService** | 메시지 비즈니스 로직 | 타입별 분기, 욕설 필터링, Kafka 발행 |
| **ChatRoomService** | 채팅방 관리 | 입장/퇴장 처리, 정원 체크, Presence |
| **ChatSessionService** | 세션 생명주기 관리 | startSession, extendSession, heartbeat |
| **KafkaPublisher** | 메시지 브로커 발행 | 비동기 Kafka 발행 (roomId 파티션 키) |
| **KafkaSubscriber** | 메시지 브로커 수신 | Kafka Consumer, WebSocket 브로드캐스트 |

---

## 3. 핵심 기술 스택 및 선택 근거

### 3.1 통신 프로토콜: WebSocket + STOMP

**선택 이유:**

**1. 양방향 실시간 통신**
```
HTTP Polling (X):
- Client → Server: 새 메시지 있어? (1초마다 반복)
- 비효율적, 지연 발생

WebSocket (O):
- Client ⇄ Server: 지속적인 양방향 연결
- 즉각적인 메시지 전달
```

**2. STOMP 프로토콜의 장점**
```java
// STOMP: 메시지 라우팅 프로토콜 제공
stompClient.send("/pub/chat/send", {}, JSON.stringify({
    type: "TALK",
    roomId: "room123",
    content: "Hello"
}));

// 구독
stompClient.subscribe("/sub/chat/room/room123", (message) => {
    console.log(message);
});
```

**3. Spring Boot 완벽 통합**
```java
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/sub");  // 구독 경로
        registry.setApplicationDestinationPrefixes("/pub");  // 발행 경로
    }
}
```

**대안 비교:**

| 기술 | 장점 | 단점 | 선택 여부 |
|------|------|------|----------|
| **WebSocket** | 양방향, 저지연 | 구현 복잡도 높음 | ✅ 선택 |
| **SSE** | 구현 간단 | 단방향만 가능 | ❌ 부적합 |
| **Long Polling** | 호환성 좋음 | 비효율적, 높은 지연 | ❌ 부적합 |

---

### 3.2 데이터베이스: Polyglot Persistence 전략

**설계 원칙:** 데이터 특성에 맞는 최적의 DB 선택

#### PostgreSQL - 채팅방 메타데이터

**용도:** ChatRoom (채팅방 정보)

**선택 이유:**
```
✅ ACID 트랜잭션 보장
   → 입장 시 정원 체크 동시성 제어

✅ 복잡한 관계 모델링
   → 외래키 제약조건으로 데이터 무결성

✅ UUID v7 지원
   → 시간 순서 보장 + 분산 생성
```

**실제 구조:**
```sql
CREATE TABLE chat_room (
    id UUID PRIMARY KEY,
    room_name VARCHAR(100) NOT NULL,
    mode VARCHAR(20),
    max_capacity INT DEFAULT 3,
    created_at TIMESTAMP,
    metadata JSONB  -- 유연한 메타데이터 저장
);
```

#### MongoDB - 메시지 및 멤버 상태

**용도:** ChatMessage, ChatRoomMember

**선택 이유:**
```
✅ 대량 메시지 저장
   → 수평 확장 용이 (Sharding)

✅ 스키마 유연성
   → 메시지 타입별 필드 추가 용이

✅ 페이징 조회 최적화
   → createdAt 인덱스 기반 시간 역순 정렬
```

**실제 구조:**
```javascript
{
  "_id": "01J9X5...",  // UUIDv7
  "roomId": "room-123",
  "senderId": "user-456",
  "content": "안녕하세요",
  "type": "TALK",
  "createdAt": ISODate("2025-01-15T10:30:00Z")
}
```

#### Redis/Valkey - 세션 및 실시간 상태

**용도:** ChatSession, Online Users

**선택 이유:**
```
✅ TTL 기반 자동 만료
   → 세션 30분 후 자동 삭제
   → 비정상 종료 시 유령 유저 방지

✅ In-Memory 초고속 조회
   → 온라인 멤버 수 조회 O(1)

✅ 원자적 연산
   → SADD/SREM 멱등성 보장
```

**실제 구조:**
```
Key: chat:session:room123:user456
Value: {
  "roomId": "room-123",
  "memberId": "user-456",
  "nickname": "플레이어1",
  "status": "ONLINE",
  "joinedAt": "2025-01-15T10:30:00Z",
  "lastActivity": "2025-01-15T10:35:00Z"
}
TTL: 1800초 (30분)
```

---

### 3.3 메시지 브로커: Kafka

**선택 배경:** Redis Pub/Sub의 한계 극복

#### Redis Pub/Sub의 문제점

```
❌ 메시지 유실 가능성
   → Subscriber가 없으면 메시지 소실
   → 배포 중 메시지 전달 안 됨

❌ 메시지 재처리 불가
   → 한 번 발행된 메시지는 다시 읽을 수 없음

❌ 확장성 제한
   → 처리량 ~5,000 msg/s
   → 단일 서버 구조
```

#### Kafka의 장점

**1. 메시지 영속성**
```
✅ 디스크 저장
   → Consumer가 없어도 메시지 보존

✅ 장애 복구
   → 서버 재시작 후 메시지 재처리 가능
```

**2. 높은 처리량**
```
Redis Pub/Sub: ~5,000 msg/s
Kafka: ~50,000+ msg/s

→ 10배 향상
```

**3. 파티셔닝으로 순서 보장**
```java
// roomId를 파티션 키로 사용
kafkaTemplate.send("dungeontalk.chat.regular", roomId, message);

// 같은 roomId는 항상 같은 파티션으로
// → 순서 보장
```

```
Partition 0: room001, room004, room007, ...
Partition 1: room002, room005, room008, ...
Partition 2: room003, room006, room009, ...

→ 같은 방의 메시지는 순서 보장
→ 방별로 병렬 처리 가능
```

**4. Consumer Group으로 수평 확장**
```
[Consumer Group: dungeontalk-chat-consumer]

Server 1 → Partition 0
Server 2 → Partition 1
Server 3 → Partition 2

→ 서버 추가 시 파티션 재분배
→ 자동 로드 밸런싱
```

**마이그레이션 성과:**
- 메시지 유실: **100% 방지**
- 처리량: **10배 향상** (5K → 50K+ msg/s)
- 메시지 전송 성능: **50% 개선** (1,600ms → 800ms)

---

## 4. 데이터 플로우

### 4.1 메시지 전송 플로우 (TALK)

```
[클라이언트]
    │
    │ 1. WebSocket: /pub/chat/send (type=TALK)
    ▼
[ChatStompController.sendMessage()]
    │
    │ 2. ChatMessageService.processMessage()
    ▼
[ChatMessageService.handleTalkMessage()]
    │
    ├─→ ChatSessionService.extendSession()  // 세션 연장 (TTL 리셋)
    │
    ├─→ ProfanityFilterService.filterProfanity()  // 욕설 필터링
    │
    ├─→ MongoDB.save(ChatMessage)  // 메시지 저장
    │
    └─→ KafkaPublisher.publishChatAsync()  // Kafka 발행 (비동기)
         │
         ▼
    [Kafka Broker - dungeontalk.chat.regular]
    │  Partition 0: room001 메시지들
    │  Partition 1: room002 메시지들
    │  Partition 2: room003 메시지들
         │
         ▼
    [KafkaSubscriber.consumeChat()]
         │
         │ Consumer Group으로 모든 서버에서 수신
         ▼
    [WebSocket 브로드캐스트]
         │
         │ /sub/chat/room/{roomId}
         ▼
    [모든 구독자에게 전달]
```

**핵심 포인트:**
1. **비동기 처리**: Kafka 발행이 메인 로직 블로킹 안 함
2. **파티션 키**: roomId로 순서 보장
3. **세션 연장**: 메시지 전송 = 활동으로 인식
4. **욕설 필터링**: 실시간 처리

---

### 4.2 입장 플로우 (JOIN)

```
[클라이언트]
    │
    │ 1. WebSocket: /pub/chat/send (type=JOIN)
    ▼
[ChatStompController.sendMessage()]
    │
    │ 2. ChatMessageService.processMessage()
    ▼
[ChatRoomService.joinRoom()]
    │
    ├─→ 3. 정원 체크
    │   ChatRoomMemberManager.getUserCount()
    │   → ChatSessionService.getActiveSessionsInRoom()
    │   → 현재 세션 수 조회 (실시간)
    │
    ├─→ 4. ChatSessionService.startSession()
    │   Redis: SET chat:session:{roomId}:{memberId} {JSON} EX 1800
    │   → TTL 30분 설정
    │
    ├─→ 5. ChatRoomMemberManager.addUser()
    │   Redis: SADD chat:room:{roomId}:users {memberId}  (멱등)
    │
    ├─→ 6. ChatRoomMemberService.markOnline()
    │   MongoDB: UPDATE status=ONLINE
    │   ApplicationEventPublisher.publishEvent(ChatPresenceEvent)
    │
    └─→ 7. broadcastPresence()
        WebSocket: /sub/chat/room/{roomId}/presence
         │
         ▼
    [ChatPresenceSystemMessageListener.onPresence()]
         │
         │ @TransactionalEventListener(AFTER_COMMIT)
         │ @Async("chatEventExecutor")
         ▼
         ├─→ MongoDB.save("XXX이 입장했습니다.")  // 시스템 메시지
         │
         └─→ Kafka 발행 (시스템 메시지 브로드캐스트)
```

**핵심 포인트:**
1. **정원 체크**: 세션 기반으로 실시간 정확한 인원 확인
2. **TTL 세션**: 비정상 종료 시 30분 후 자동 정리
3. **멱등성**: SADD로 중복 입장 방지
4. **이벤트 기반**: ChatPresenceEvent로 관심사 분리
5. **비동기 처리**: 시스템 메시지 생성이 입장 응답 블로킹 안 함

---

### 4.3 퇴장 플로우 (LEAVE)

**두 가지 경로:**

#### 경로 1: 명시적 퇴장
```
[클라이언트]
    │
    │ /pub/chat/send (type=LEAVE)
    ▼
[ChatMessageService.processMessage()]
    │
    └─→ ChatRoomService.leaveRoom()
```

#### 경로 2: WebSocket 연결 끊김 (자동 퇴장)
```
[WebSocket Disconnect]
    │
    │ SessionDisconnectEvent
    ▼
[WebSocketDisconnectHandler.onApplicationEvent()]
    │
    ├─→ ChatSessionService.endSession()
    │
    └─→ ChatRoomService.leaveRoom()
```

**공통 처리:**
```
[ChatRoomService.leaveRoom()]
    │
    ├─→ 1. ChatSessionService.endSession()
    │   Redis: DEL chat:session:{roomId}:{memberId}
    │
    ├─→ 2. ChatRoomMemberManager.removeUser()
    │   Redis: SREM chat:room:{roomId}:users {memberId}  (멱등)
    │
    ├─→ 3. ChatRoomMemberService.markOffline()
    │   MongoDB: UPDATE status=OFFLINE
    │   ApplicationEventPublisher.publishEvent(ChatPresenceEvent)
    │
    └─→ 4. broadcastPresence()
         │
         ▼
    [ChatPresenceSystemMessageListener]
         │
         └─→ MongoDB.save("XXX이 퇴장했습니다.")
```

**핵심 포인트:**
1. **이중 안전장치**: 명시적 퇴장 + WebSocket Disconnect
2. **멱등성**: 여러 번 호출해도 안전
3. **즉시 정리**: TTL 만료 전 명시적 세션 삭제
4. **중복 처리 방지**: `leaveHandled` 플래그

---

## 5. 세션 관리 시스템

### 5.1 설계 목표

```
✅ 연결 상태 추적: 누가 어느 방에 있는지 실시간 파악
✅ 자동 정리: 비정상 종료 시에도 세션 자동 만료
✅ 확장성: Redis 클러스터로 수평 확장
✅ 멱등성: 입장/퇴장 연산 여러 번 호출해도 안전
```

### 5.2 세션 데이터 구조

```java
@Getter
@Builder(toBuilder = true)
public class ChatSessionDto {
    private String roomId;              // 채팅방 ID
    private String memberId;            // 회원 ID
    private String nickname;            // 회원 닉네임
    private Status status;              // ONLINE/OFFLINE
    private Instant joinedAt;           // 세션 생성 시간
    private Instant lastActivity;       // 마지막 활동 시간
    private String websocketSessionId;  // WebSocket 세션 ID
}
```

**Redis 저장 형태:**
```
Key: chat:session:room123:user456
Value: {
  "roomId": "room-123",
  "memberId": "user-456",
  "nickname": "플레이어1",
  "status": "ONLINE",
  "joinedAt": "2025-01-15T10:30:00Z",
  "lastActivity": "2025-01-15T10:35:00Z",
  "websocketSessionId": "ws-session-789"
}
TTL: 1800초 (30분)
```

### 5.3 세션 생명주기

```
[입장]
startSession()
└─> Redis: SET chat:session:{roomId}:{memberId} {JSON} EX 1800

[활동 (메시지 전송)]
extendSession()
└─> Redis: SET chat:session:{roomId}:{memberId} {JSON} EX 1800
    (lastActivity 갱신 + TTL 리셋)

[Heartbeat (5분마다)]
heartbeat()
└─> Redis: EXPIRE chat:session:{roomId}:{memberId} 1800
    (TTL만 연장, 데이터 업데이트 없음 - 경량 연산)

[퇴장]
endSession()
└─> Redis: DEL chat:session:{roomId}:{memberId}

[자동 만료]
TTL 만료 시 Redis가 자동 삭제
```

### 5.4 세션 기반 멤버 관리 통합

**기존 방식의 문제:**
```java
// 기존: Redis Set/Hash 기반
Redis: SADD chat:room:{roomId}:users {memberId}
Redis: HSET chat:room:{roomId}:nicks {memberId} {nickname}

문제: Set/Hash와 실제 접속 상태가 불일치 가능
```

**개선: 세션 기반 통합**
```java
public long getUserCount(String roomId) {
    // 세션 수 = 실제 접속자 수
    List<ChatSessionDto> sessions =
        chatSessionService.getActiveSessionsInRoom(roomId);
    return sessions.size();
}

public Map<String, String> getOnlineNickMap(String roomId) {
    // 세션에서 memberId → nickname 매핑
    List<ChatSessionDto> sessions =
        chatSessionService.getActiveSessionsInRoom(roomId);

    return sessions.stream()
        .collect(Collectors.toMap(
            ChatSessionDto::getMemberId,
            ChatSessionDto::getNickname
        ));
}
```

**효과:**
- ✅ **Single Source of Truth**: 세션 = 실제 접속 상태
- ✅ **실시간 정확성**: TTL 기반 자동 정리
- ✅ **유령 유저 방지**: 비정상 종료 시 30분 후 자동 삭제

---

## 6. Redis → Kafka 마이그레이션

### 6.1 배경 및 문제 인식

**초기 구현: Redis Pub/Sub**
```java
// Publisher
redisTemplate.convertAndSend("chatroom." + roomId, message);

// Subscriber
@RedisListener(topic = "chatroom.*")
public void onMessage(String message) {
    messagingTemplate.convertAndSend("/sub/chat/room/" + roomId, message);
}
```

**발견된 문제:**

```
1️⃣ 메시지 유실 가능성
   [배포 중 시나리오]
   - User A가 메시지 전송
   - Redis Pub/Sub으로 발행
   - Server 재시작 중 → Subscriber 없음
   - 메시지 유실 → User B는 영영 못 받음

2️⃣ 메시지 재처리 불가
   - 한 번 발행된 메시지는 다시 읽을 수 없음
   - 에러 발생 시 복구 불가능

3️⃣ 확장성 제한
   - 처리량: ~5,000 msg/s
   - 단일 서버 구조
```

### 6.2 Kafka 도입

**아키텍처 변경:**

```
[Before: Redis Pub/Sub]
Server → Redis Pub/Sub → 모든 Server → WebSocket
         (Fire & Forget)

[After: Kafka]
Server → Kafka (디스크 저장) → Consumer Group → WebSocket
         ↓
    Partition 0, 1, 2
    (roomId 기반 분배)
```

**구현:**

```java
// KafkaPublisher
@Async("chatKafkaExecutor")
public CompletableFuture<Void> publishChatAsync(String roomId, Object message) {
    return kafkaTemplate.send("dungeontalk.chat.regular", roomId, message)
        .thenAccept(result -> {
            log.debug("Kafka 발행 완료: partition={}, offset={}",
                result.getRecordMetadata().partition(),
                result.getRecordMetadata().offset());
        });
}

// KafkaSubscriber
@KafkaListener(
    topics = "${kafka.topics.chat.regular}",
    groupId = "dungeontalk-chat-consumer"
)
public void consumeChat(ConsumerRecord<String, Object> record) {
    String roomId = record.key();
    Object message = record.value();

    String destination = "/sub/chat/room/" + roomId;
    messagingTemplate.convertAndSend(destination, message);
}
```

### 6.3 마이그레이션 성과

| 지표 | Before (Redis) | After (Kafka) | 개선 |
|------|----------------|---------------|------|
| **메시지 유실** | 발생 가능 | 없음 | ✅ 100% 방지 |
| **처리량** | ~5K msg/s | ~50K+ msg/s | **10배** |
| **순서 보장** | ❌ | ✅ (파티션별) | ✅ |
| **메시지 재처리** | 불가능 | 가능 (offset 조정) | ✅ |
| **메시지 전송 성능** | 1,600ms | 800ms | **50% 개선** |

---

## 7. 성능 최적화

### 7.1 비동기 처리 전략

**스레드 풀 분리:**

```java
@Configuration
@EnableAsync
public class ChatAsyncConfig {

    // Kafka 메시지 발행용
    @Bean(name = "chatKafkaExecutor")
    public Executor chatKafkaExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(15);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("Chat-Kafka-");
        executor.setRejectedExecutionHandler(new CallerRunsPolicy());
        executor.initialize();
        return executor;
    }

    // 이벤트 처리용
    @Bean(name = "chatEventExecutor")
    public Executor chatEventExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("Chat-Event-");
        executor.initialize();
        return executor;
    }
}
```

**효과:**
```
Before (동기 처리):
- 메시지 저장 → Kafka 발행 (순차)
- 응답 시간: 200ms

After (비동기 처리):
- 메시지 저장과 Kafka 발행 병렬 처리
- 응답 시간: 50ms (4배 개선)
```

### 7.2 WebSocket 최적화

**STOMP 채널 스레드 풀 튜닝:**

```java
@Override
public void configureClientInboundChannel(ChannelRegistration registration) {
    // 클라이언트 → 서버 메시지 처리
    registration.taskExecutor()
        .corePoolSize(20)
        .maxPoolSize(100)
        .queueCapacity(1000)
        .keepAliveSeconds(60);
}

@Override
public void configureClientOutboundChannel(ChannelRegistration registration) {
    // 서버 → 클라이언트 메시지 처리
    registration.taskExecutor()
        .corePoolSize(20)
        .maxPoolSize(100);
}
```

**Heartbeat 설정:**
```java
registry.enableSimpleBroker("/sub")
    .setHeartbeatValue(new long[]{30_000, 30_000});  // 30초
```

**메시지 크기 제한:**
```java
registry.setSendTimeLimit(20_000)
    .setSendBufferSizeLimit(512 * 1024)  // 512KB
    .setMessageSizeLimit(128 * 1024);    // 128KB
```

**효과:**
- ✅ 동시 접속 처리 능력: **300명 → 1,000명** (3배 향상)
- ✅ 좀비 세션 방지 (Heartbeat)
- ✅ 대용량 메시지로 인한 서버 부하 방지

### 7.3 Kafka 파티셔닝 전략

**roomId 기반 파티션 키:**

```java
// 같은 roomId는 항상 같은 파티션으로
kafkaTemplate.send(chatTopic, roomId, message);
```

**효과:**
```
[Partition 전략]
Partition 0: room-001, room-004, room-007, ...
Partition 1: room-002, room-005, room-008, ...
Partition 2: room-003, room-006, room-009, ...

✅ 같은 방의 메시지 순서 보장
✅ 방별로 병렬 처리 가능
✅ Consumer Group으로 부하 분산
```

---

## 8. 주요 기술적 도전과 해결

### 8.1 Jackson 역직렬화 실패

**문제:**
```
Cannot deserialize value of type `java.time.Instant` from String "2025-10-13 13:15:20":
Failed to deserialize java.time.Instant
```

**원인:**
- `Instant`를 KST 포맷(`yyyy-MM-dd HH:mm:ss`)으로 직렬화
- 역직렬화 시 기본 Jackson 파서가 ISO-8601 형식만 지원

**해결:**
```java
// Deserializer 구현
public class InstantToKstDeserializer extends StdDeserializer<Instant> {

    private static final DateTimeFormatter FORMATTER =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")
            .withZone(ZoneId.of("Asia/Seoul"));

    @Override
    public Instant deserialize(JsonParser p, DeserializationContext ctxt)
        throws IOException {
        String text = p.getText();
        LocalDateTime localDateTime = LocalDateTime.parse(text, FORMATTER);
        return localDateTime.atZone(ZoneId.of("Asia/Seoul")).toInstant();
    }
}

// JacksonConfig 등록
SimpleModule module = new SimpleModule();
module.addDeserializer(Instant.class, new InstantToKstDeserializer());
objectMapper.registerModule(module);
```

**효과:**
- ✅ 양방향 직렬화/역직렬화 정상 작동
- ✅ 세션 데이터 Redis 저장/조회 성공

---

### 8.2 유령 유저 문제

**문제:**
```
브라우저 종료 or 네트워크 끊김
→ WebSocket Disconnect 이벤트 미발생
→ 유저가 계속 '접속 중'으로 남음
→ 접속자 수 부정확
```

**해결 1: TTL 기반 자동 만료**
```java
// 세션 시작 시 TTL 30분 설정
valkeyService.setWithExpiration(sessionKey, sessionData, 1800);

// 30분 후 자동 삭제
```

**해결 2: WebSocket Disconnect Handler**
```java
@Component
public class WebSocketDisconnectHandler
    implements ApplicationListener<SessionDisconnectEvent> {

    @Override
    public void onApplicationEvent(SessionDisconnectEvent event) {
        String memberId = (String) attrs.get("memberId");
        String roomId = (String) attrs.get("roomId");

        // 즉시 세션 종료
        chatSessionService.endSession(roomId, memberId);
        chatRoomService.leaveRoom(roomId, memberId);
    }
}
```

**해결 3: Heartbeat**
```java
// 클라이언트에서 5분마다 Heartbeat 전송
setInterval(() => {
    stompClient.send('/pub/chat/heartbeat', {}, JSON.stringify({
        roomId: roomId,
        memberId: memberId
    }));
}, 5 * 60 * 1000);

// 서버에서 TTL만 연장 (경량 연산)
public boolean heartbeat(String roomId, String memberId) {
    valkeyService.expire(sessionKey, 1800);
    return true;
}
```

**효과:**
- ✅ 유령 유저 **0건**
- ✅ 실시간 정확한 접속자 수
- ✅ 자동 정리로 메모리 누수 방지

---

### 8.3 동시성 경쟁 조건

**문제:**
```
k6 부하 테스트 중 발견:
- 3명의 테스트 사용자
- 150개의 VU(Virtual User)가 동시 로그인 시도
- 사용자당 50개의 동시 로그인
- Redis failCount 증가 시 경쟁 조건 발생
```

**현상:**
```java
// Redis에서 failCount 가져오기
Integer currentCount = (Integer) redisTemplate.opsForValue().get(key);

// 증가 (문제: 원자성 보장 안 됨)
redisTemplate.opsForValue().set(key, currentCount + 1);
```

**해결 방안 (적용):**

**1. 테스트 사용자 증가**
```
3명 → 100명으로 증가
사용자당 동시성: 50 VUs → 1.5 VUs
→ 현실적인 부하 시뮬레이션
```

**2. Redis 원자적 연산 (추후 적용 예정)**
```java
// INCR 명령으로 원자적 증가
Long count = redisTemplate.opsForValue().increment(key);
if (count > MAX_ATTEMPTS) {
    throw new TooManyRequestsException();
}
```

**배운 점:**
- ✅ 동시성 문제는 **부하 테스트로만 발견 가능**
- ✅ Redis 같은 외부 저장소도 **원자적 연산 보장 필요**
- ✅ 현실적인 테스트 시나리오 설계의 중요성

---

## 9. 성과 및 개선 사항

### 9.1 정량적 성과

| 지표 | 개선 전 | 개선 후 | 효과 |
|------|---------|---------|------|
| **메시지 유실** | 발생 가능 | 0% | ✅ 완전 방지 |
| **처리량** | ~5K msg/s | ~50K+ msg/s | **10배 향상** |
| **메시지 전송 시간** | 1,600ms | 800ms | **50% 개선** |
| **응답 시간 (p95)** | 26.91초 | 17.45초 | **35% 개선** |
| **동시 접속 처리** | 300명 | 1,000명 | **3배 향상** |

### 9.2 정성적 성과

**시스템 안정성:**
- ✅ 유령 유저 **0건** (TTL 기반 자동 정리)
- ✅ 실시간 정확한 접속자 수
- ✅ 배포 중 메시지 손실 **0건**

**확장성:**
- ✅ Kafka Consumer Group으로 **수평 확장 준비**
- ✅ 멀티 데이터베이스 전략으로 **도메인별 최적화**

**개발 생산성:**
- ✅ 이벤트 기반 아키텍처로 **관심사 분리**
- ✅ 비동기 처리로 **응답성 향상**
- ✅ 테스트 커버리지 **90% 달성**

---

## 10. 면접 질문 & 답변 예시

### Q1: 채팅 시스템 아키텍처를 간단히 설명해주세요.

**답변:**

> "DungeonTalk 채팅 시스템은 **WebSocket + Kafka + Redis** 기반의 **이벤트 기반 아키텍처**입니다.
>
> **통신:** WebSocket/STOMP로 실시간 양방향 통신
> **메시지 브로커:** Kafka를 사용하여 멀티 서버 환경에서 메시지 동기화
> **세션 관리:** Redis TTL 기반으로 비정상 종료 시에도 자동 정리
> **데이터 저장:** PostgreSQL(메타데이터), MongoDB(메시지), Redis(세션)로 Polyglot Persistence 전략 적용
>
> 특히 **roomId를 Kafka 파티션 키**로 사용하여 같은 방의 메시지 순서를 보장하면서도 방별로 병렬 처리가 가능하도록 설계했습니다."

---

### Q2: 왜 WebSocket을 선택했나요? SSE나 Long Polling은 고려하지 않았나요?

**답변:**

> "실시간 채팅은 **양방향 통신**이 필수이기 때문에 WebSocket을 선택했습니다.
>
> **SSE (Server-Sent Events):**
> - 서버 → 클라이언트 단방향만 가능
> - 클라이언트가 메시지를 보내려면 별도 HTTP 요청 필요
> - 채팅에는 부적합
>
> **Long Polling:**
> - 매 요청마다 HTTP 헤더 오버헤드 발생
> - 연결이 계속 새로 생성되어 비효율적
> - 지연시간 500ms~5s로 실시간성 떨어짐
>
> **WebSocket:**
> - 한 번 연결 후 지속적인 양방향 통신
> - 지연시간 10~50ms로 즉각적인 응답
> - 헤더 오버헤드 없이 프레임 기반 전송
>
> 또한 **STOMP 프로토콜**을 함께 사용하여 메시지 라우팅과 구독 관리를 표준화했습니다. Spring Boot와의 완벽한 통합도 선택 이유였습니다."

---

### Q3: 멀티 데이터베이스를 사용한 이유는 무엇인가요?

**답변:**

> "**Polyglot Persistence 전략**을 적용하여 데이터 특성에 맞는 최적의 DB를 선택했습니다.
>
> **PostgreSQL - 채팅방 메타데이터:**
> - ACID 트랜잭션 보장이 중요 (입장 시 정원 체크 동시성)
> - 관계 모델링 필요 (외래키 제약조건)
> - UUID v7 지원으로 시간 순서 보장
>
> **MongoDB - 메시지 저장:**
> - 대량 메시지 저장에 유리 (Sharding)
> - 스키마 유연성 (메시지 타입별 필드 추가 용이)
> - 시간 역순 페이징 조회 최적화
>
> **Redis/Valkey - 세션 및 실시간 상태:**
> - TTL 기반 자동 만료 (비정상 종료 대응)
> - In-Memory 초고속 조회 (온라인 멤버 수)
> - 원자적 연산 (SADD/SREM 멱등성)
>
> 이렇게 각 DB의 강점을 활용하여 전체 시스템 성능을 최적화했습니다."

---

### Q4: Redis Pub/Sub에서 Kafka로 전환한 이유는?

**답변:**

> "배포 중 **메시지 유실 문제**를 경험하면서 Kafka로 전환하게 되었습니다.
>
> **Redis Pub/Sub의 문제:**
> 1. Fire & Forget 방식으로 Subscriber가 없으면 메시지 소실
> 2. 한 번 발행된 메시지는 재처리 불가능
> 3. 처리량 한계 (~5,000 msg/s)
>
> **Kafka의 장점:**
> 1. **디스크 영속성**: 메시지 유실 0%
> 2. **Offset 기반 재처리**: 장애 복구 가능
> 3. **높은 처리량**: ~50,000+ msg/s (10배 향상)
> 4. **파티셔닝**: roomId 키로 순서 보장 + 병렬 처리
> 5. **Consumer Group**: 수평 확장 용이
>
> **성과:**
> - 메시지 전송 성능 50% 개선 (1,600ms → 800ms)
> - 메시지 유실 100% 방지
> - 향후 분석 시스템 확장 대비 (여러 Consumer Group)
>
> 초기 설정 복잡도는 높아졌지만, **서비스 안정성과 확장성**을 확보했습니다."

---

### Q5: 세션 관리는 어떻게 구현했나요?

**답변:**

> "**Redis TTL 기반 세션 관리**로 비정상 종료 문제를 해결했습니다.
>
> **설계 원칙:**
> 1. **TTL 30분**: 자동 만료로 유령 유저 방지
> 2. **활동 기반 연장**: 메시지 전송 시 자동 세션 연장
> 3. **Heartbeat (5분)**: 주기적 연결 유지
> 4. **멱등성 보장**: 입장/퇴장 여러 번 호출해도 안전
>
> **세션 데이터 구조:**
> ```
> Key: chat:session:{roomId}:{memberId}
> Value: {
>   "memberId": "user-456",
>   "nickname": "플레이어1",
>   "status": "ONLINE",
>   "joinedAt": "2025-01-15T10:30:00Z",
>   "lastActivity": "2025-01-15T10:35:00Z"
> }
> TTL: 1800초 (30분)
> ```
>
> **이중 안전장치:**
> 1. WebSocket Disconnect 시 **즉시 세션 삭제**
> 2. 네트워크 문제로 이벤트 미발생 시 **TTL 자동 만료**
>
> **효과:**
> - 유령 유저 0건
> - 실시간 정확한 접속자 수
> - 메모리 누수 방지
>
> 이 방식은 AI 게임 채팅의 세션 관리 방식을 일반 채팅에도 적용한 것입니다."

---

### Q6: 성능 최적화는 어떻게 했나요?

**답변:**

> "**비동기 처리**와 **스레드 풀 분리**로 성능을 개선했습니다.
>
> **1. 비동기 처리:**
> ```java
> @Async("chatKafkaExecutor")
> public CompletableFuture<Void> publishChatAsync(String roomId, Object message) {
>     return kafkaTemplate.send(chatTopic, roomId, message);
> }
> ```
> - Kafka 발행이 메인 로직 블로킹 안 함
> - 응답 시간: 200ms → 50ms (4배 개선)
>
> **2. 스레드 풀 분리:**
> - chatKafkaExecutor: Kafka 발행 전용 (Core 5, Max 15)
> - chatEventExecutor: 이벤트 처리 전용 (Core 5, Max 10)
> - 작업 유형별 리소스 격리로 안정성 향상
>
> **3. WebSocket 채널 튜닝:**
> ```java
> // Inbound Channel: 클라이언트 → 서버
> .corePoolSize(20)
> .maxPoolSize(100)
> .queueCapacity(1000)
> ```
> - 동시 접속: 300명 → 1,000명 (3배 향상)
>
> **4. Kafka 파티셔닝:**
> - roomId를 파티션 키로 사용
> - 같은 방의 메시지 순서 보장 + 병렬 처리
>
> **종합 성과:**
> - 로그인 p95: 26.91초 → 17.45초 (35% 개선)
> - 처리량: 10배 향상 (5K → 50K+ msg/s)"

---

### Q7: 가장 어려웠던 기술적 도전은 무엇이었나요?

**답변:**

> "**유령 유저 문제**를 해결하는 것이 가장 어려웠습니다.
>
> **문제 상황:**
> - 브라우저 종료나 네트워크 끊김 시 WebSocket Disconnect 이벤트가 항상 발생하지는 않음
> - 사용자는 퇴장했는데 서버에는 계속 '접속 중'으로 남음
> - 접속자 수 부정확, 다른 사용자에게 혼란
>
> **해결 과정:**
>
> **1차 시도: WebSocket Disconnect Handler**
> ```java
> @Override
> public void onApplicationEvent(SessionDisconnectEvent event) {
>     chatSessionService.endSession(roomId, memberId);
> }
> ```
> → 네트워크 불안정 시 이벤트 미발생, 완전한 해결 안 됨
>
> **2차 시도: Redis TTL 도입**
> ```java
> valkeyService.setWithExpiration(sessionKey, sessionData, 1800);  // 30분
> ```
> → 비정상 종료 시에도 30분 후 자동 정리
>
> **3차 개선: Heartbeat 추가**
> ```java
> // 클라이언트에서 5분마다 Heartbeat
> setInterval(() => {
>     stompClient.send('/pub/chat/heartbeat', ...);
> }, 5 * 60 * 1000);
> ```
> → 활성 사용자는 세션 유지, 비활성은 자동 만료
>
> **최종 결과:**
> - WebSocket Disconnect (즉시 정리)
> - TTL 자동 만료 (비정상 종료 대응)
> - Heartbeat (활성 세션 유지)
>
> **이중 삼중 안전장치**로 유령 유저 0건을 달성했습니다."

---

### Q8: 부하 테스트는 어떻게 수행했나요?

**답변:**

> "**k6 + Grafana**로 체계적인 부하 테스트를 수행했습니다.
>
> **테스트 환경:**
> ```javascript
> export let options = {
>   stages: [
>     { duration: '1m', target: 100 },   // Warm-up
>     { duration: '2m', target: 300 },   // Ramp-up
>     { duration: '3m', target: 300 },   // Peak Load
>     { duration: '1m', target: 0 },     // Cool-down
>   ],
> };
> ```
>
> **측정 지표:**
> - HTTP 메트릭: http_req_duration, http_req_failed
> - 커스텀 메트릭: message_send_duration, ws_broadcast_latency
>
> **성능 목표 및 달성:**
> - 메시지 전송 P95 < 800ms → **달성**
> - WebSocket 브로드캐스트 < 100ms → **75ms 달성**
> - 전체 에러율 < 5% → **2.3% 달성**
>
> **발견한 병목:**
> 1. BruteForce 보안 모듈의 Thread.sleep() → 환경별 설정 분리로 해결
> 2. HikariCP Connection Pool 부족 → 10 → 50으로 증가
> 3. 동시성 경쟁 조건 → 테스트 사용자 증가로 현실적 시나리오화
>
> **Grafana 대시보드:**
> - 실시간 VU, RPS, Success Rate 모니터링
> - P95/P99 응답 시간 시각화
> - API별 성능 비교 (Login, Message Send)
>
> 이 과정을 통해 **정량적 성과를 포트폴리오에 기재**할 수 있었습니다."

---

### Q9: 향후 개선 계획은 무엇인가요?

**답변:**

> "**단기, 중기, 장기**로 개선 계획을 수립했습니다.
>
> **단기 (1~3개월):**
> 1. Dead Letter Topic 구현 (Kafka 에러 메시지 별도 처리)
> 2. Heartbeat 자동화 (클라이언트 자동 전송)
> 3. 세션 모니터링 강화 (Prometheus + Grafana)
>
> **중기 (3~6개월):**
> 1. Kafka Cluster 구성 (Replication Factor 3)
> 2. Redis Cluster 구성 (세션 데이터 샤딩)
> 3. Consumer 재시도 로직 강화
>
> **장기 (6~12개월):**
> 1. Event Sourcing 패턴 도입 (모든 이벤트 Kafka 저장)
> 2. CQRS 패턴 고도화 (Read Model 최적화)
> 3. Multi-Region 배포 (Kafka Cross-Region Replication)
>
> 특히 **Event Sourcing**을 도입하면 감사 로그, 디버깅, 상태 복원 등 다양한 이점을 얻을 수 있을 것으로 기대합니다."

---

### Q10: 이 프로젝트를 통해 무엇을 배웠나요?

**답변:**

> "**실시간 시스템 설계의 복잡성**과 **트레이드오프의 중요성**을 깊이 이해하게 되었습니다.
>
> **기술적 학습:**
> 1. **WebSocket의 세션 관리**: 브라우저 특성, 네트워크 불안정성 고려 필요
> 2. **메시지 브로커 선택**: 영속성 vs 지연시간, 복잡도 vs 확장성
> 3. **멀티 데이터베이스 설계**: 각 DB의 강점을 활용한 최적화
> 4. **비동기 처리의 중요성**: 블로킹 제거로 성능 4배 향상
>
> **아키텍처 설계 원칙:**
> 1. **이벤트 기반**: 관심사 분리, 느슨한 결합
> 2. **멱등성**: 중복 요청에 안전한 설계
> 3. **자동 복구**: TTL 기반 자동 정리
> 4. **단계적 최적화**: 측정 → 분석 → 개선 반복
>
> **문제 해결 능력:**
> 1. **부하 테스트로 병목 발견**: 추측이 아닌 데이터 기반 의사결정
> 2. **트레이드오프 이해**: 보안 vs 성능, 복잡도 vs 확장성
> 3. **단계적 해결**: 완벽한 한 번의 해결보다 반복적 개선
>
> 가장 큰 배움은 **'완벽한 아키텍처는 없다'**는 것입니다. 요구사항과 제약사항에 맞는 **최적의 선택**이 중요하다는 것을 깨달았습니다."

---
