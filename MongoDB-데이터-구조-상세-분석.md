# MongoDB 데이터 구조 상세 분석

## 개요

DungeonTalk에서 MongoDB는 실시간 메시징과 AI 게임 데이터를 저장하는 핵심 역할을 담당합니다.
이 문서는 각 컬렉션의 상세한 데이터 구조와 관계를 설명합니다.

## 컬렉션별 데이터 구조

### 1. chat_messages (채팅 메시지)

```json
{
  "_id": ObjectId,
  "messageId": "uuid-string", // 메시지 고유 ID
  "roomId": "room-uuid",      // 채팅방 ID (PostgreSQL chat_rooms와 연동)
  "senderId": "sender-uuid",   // 발송자 ID (PostgreSQL members와 연동)
  "senderNickname": "nickname",
  "content": "메시지 내용",
  "messageType": "TEXT",       // TEXT, SYSTEM, IMAGE, FILE
  "createdAt": ISODate,
  "readBy": ["userId1", "userId2"] // 읽음 처리용 배열
}
```

**인덱스 구성**:
- `room_created_idx`: `{roomId: 1, createdAt: 1}` (채팅 히스토리 조회용)
- `sender_idx`: `{senderId: 1}` (사용자별 메시지 조회용)

### 2. chat_rooms (채팅방 메타데이터)

```json
{
  "_id": ObjectId,
  "roomId": "room-uuid",          // PostgreSQL과 연동되는 방 ID
  "roomName": "방 이름",
  "roomType": "PUBLIC",           // PUBLIC, PRIVATE, GAME
  "participants": [               // 참여자 목록
    {
      "userId": "user-uuid",
      "nickname": "닉네임",
      "joinedAt": ISODate,
      "lastReadAt": ISODate
    }
  ],
  "maxParticipants": 10,
  "isActive": true,
  "settings": {                   // 방 설정
    "allowInvite": true,
    "isPublic": true,
    "description": "방 설명"
  },
  "createdAt": ISODate,
  "updatedAt": ISODate,
  "lastMessageAt": ISODate        // 마지막 메시지 시간 (정렬용)
}
```

**인덱스 구성**:
- `roomId_idx`: `{roomId: 1}` (Primary Key 역할)
- `active_updated_idx`: `{isActive: 1, updatedAt: -1}` (활성 방 목록용)

### 3. ai_game_messages (AI 게임 메시지)

```json
{
  "_id": ObjectId,
  "messageId": "uuid-string",
  "aiGameRoomId": "ai-room-uuid", // AI 게임방 ID
  "gameId": "game-uuid",          // PostgreSQL games와 연동
  "senderId": "sender-uuid",      // 플레이어 또는 AI ID
  "senderType": "PLAYER",         // PLAYER, AI, SYSTEM
  "content": "메시지 내용",
  "messageType": "USER_INPUT",    // USER_INPUT, AI_RESPONSE, SYSTEM_MESSAGE, TURN_START, TURN_END
  "turnNumber": 1,                // 턴 번호 (게임 진행 추적용)
  "messageOrder": 1,              // 턴 내 메시지 순서
  "metadata": {                   // 추가 게임 정보
    "actionType": "ATTACK",       // ATTACK, MOVE, SKILL, DIALOGUE
    "diceResult": 15,             // 주사위 결과
    "consequences": "적에게 10 데미지"
  },
  "createdAt": ISODate,
  "processed": true               // AI 처리 완료 여부
}
```

**인덱스 구성** (AiGameMessageIndexConfig.java):
- `idx_room_created_desc`: `{aiGameRoomId: 1, createdAt: -1}` (최근 메시지 조회용)
- `idx_room_turn_order`: `{aiGameRoomId: 1, turnNumber: 1, messageOrder: 1}` (턴별 메시지 순서 조회용)

### 4. ai_game_rooms (AI 게임방 메타데이터)

```json
{
  "_id": ObjectId,
  "id": "ai-room-uuid",
  "gameId": "game-uuid",          // PostgreSQL games와 연동
  "roomName": "던전 탐험 게임",
  "status": "ACTIVE",             // CREATED, ACTIVE, PAUSED, COMPLETED, ERROR
  "currentPhase": "PLAYER_TURN",  // WAITING, PLAYER_TURN, AI_PROCESSING, COMPLETED
  "currentTurn": 3,               // 현재 턴 번호
  "maxParticipants": 4,
  "participants": [               // 참여자 ID 목록
    "player1-uuid",
    "player2-uuid"
  ],
  "gameSettings": {               // 게임 설정 (JSON)
    "worldType": "FANTASY",
    "difficulty": "NORMAL",
    "aiPersonality": "FRIENDLY_DM",
    "allowPvP": false,
    "maxTurns": 100
  },
  "createdAt": ISODate
}
```

## 데이터 관계도

```
PostgreSQL (비즈니스 로직)          MongoDB (실시간 데이터)
┌─────────────────┐                 ┌──────────────────┐
│ members         │◄────────────────┤ chat_messages    │
│ - id (PK)       │   senderId      │ - senderId       │
│ - username      │                 │ - content        │
│ - email         │                 │ - createdAt      │
└─────────────────┘                 └──────────────────┘
                                              │
┌─────────────────┐                           │ roomId
│ chat_rooms      │◄──────────────────────────┘
│ - id (PK)       │
│ - name          │
│ - type          │
└─────────────────┘

┌─────────────────┐                 ┌──────────────────┐
│ games           │◄────────────────┤ ai_game_rooms    │
│ - id (PK)       │   gameId        │ - gameId         │
│ - title         │                 │ - status         │
│ - description   │                 │ - currentTurn    │
└─────────────────┘                 └──────────────────┘
                                              │
                                              │ aiGameRoomId
                                              ▼
                                    ┌──────────────────┐
                                    │ ai_game_messages │
                                    │ - turnNumber     │
                                    │ - messageOrder   │
                                    │ - messageType    │
                                    └──────────────────┘
```

## 데이터 플로우 패턴

### 1. 일반 채팅 플로우
```
1. 사용자 메시지 입력
2. chat_messages 컬렉션에 저장
3. WebSocket으로 실시간 브로드캐스트
4. chat_rooms의 lastMessageAt 업데이트
```

### 2. AI 게임 플로우
```
1. 플레이어 액션 입력 → ai_game_messages (USER_INPUT)
2. AI 처리 요청 → Redis 큐에 추가
3. AI 응답 생성 → ai_game_messages (AI_RESPONSE)
4. 턴 종료 → ai_game_rooms의 currentTurn 증가
```

## 쿼리 패턴 최적화

### 자주 사용되는 쿼리

1. **채팅 히스토리 조회**:
```java
// 최근 50개 메시지 (페이지네이션)
Page<ChatMessage> findByRoomIdOrderByCreatedAtDesc(String roomId, Pageable pageable);
```

2. **AI 게임 컨텍스트 조회**:
```java
// 최근 N개 메시지 (AI 컨텍스트용)
List<AiGameMessage> findByAiGameRoomIdOrderByCreatedAtDesc(String aiGameRoomId, Pageable pageable);
```

3. **턴별 메시지 조회**:
```java
// 특정 턴의 모든 메시지
@Query("{ 'aiGameRoomId': ?0, 'turnNumber': ?1 }")
List<AiGameMessage> findTurnMessages(String aiGameRoomId, int turnNumber);
```

### 성능 최적화 포인트

1. **복합 인덱스 활용**:
   - 채팅: `{roomId: 1, createdAt: -1}` - 방별 시간순 정렬
   - AI 게임: `{aiGameRoomId: 1, turnNumber: 1, messageOrder: 1}` - 턴별 메시지 순서

2. **적절한 페이지네이션**:
   - 초기 로드: 최근 50개
   - 무한 스크롤: Slice 사용으로 total count 생략

3. **TTL 설정**:
   - 임시 데이터는 자동 만료 설정
   - 오래된 채팅 메시지 정리 정책

## 데이터 일관성 전략

### 1. 참조 무결성
- MongoDB는 외래 키 제약이 없으므로 애플리케이션 레벨에서 관리
- 삭제 시 연관 데이터 정리 로직 구현

### 2. 트랜잭션 처리
- 단일 문서 변경: 원자성 보장
- 다중 컬렉션 변경: MongoDB 트랜잭션 또는 Saga 패턴 사용

### 3. 데이터 동기화
- PostgreSQL과 MongoDB 간 데이터 일관성 유지
- 이벤트 기반 동기화 패턴 적용

## 백업 및 복구 전략

### 정기 백업
```bash
# 컬렉션별 백업
mongodump --db dungeontalk --collection chat_messages
mongodump --db dungeontalk --collection ai_game_messages
```

### 선택적 복원
```bash
# 특정 기간 데이터만 복원
mongorestore --db dungeontalk --collection chat_messages \
  --query '{"createdAt": {"$gte": ISODate("2024-01-01")}}'
```