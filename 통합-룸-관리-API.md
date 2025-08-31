# 통합 룸 관리 API

## 개요
AI 게임룸과 플레이어 채팅룸을 통합적으로 관리하는 API입니다.

## Base URL
- API: `/v1/rooms`

## 엔드포인트

### 1. 룸 생성

```http
POST /v1/rooms
```

**요청 Body (AI 게임룸):**
```json
{
  "roomType": "ai-game",
  "creatorId": "member-uuid-123",
  "title": "던전 탐험",
  "description": "신비한 던전을 탐험하는 모험",
  "worldType": "FANTASY",
  "maxParticipants": 4,
  "gameSettings": {
    "difficulty": "NORMAL",
    "turnTimeLimit": 300
  }
}
```

**요청 Body (플레이어 채팅룸):**
```json
{
  "roomType": "player-chat",
  "creatorId": "member-uuid-123",
  "title": "자유 채팅방",
  "description": "자유롭게 대화해요",
  "maxParticipants": 20,
  "chatSettings": {
    "allowImages": true,
    "moderationLevel": "NORMAL"
  }
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "룸 생성 성공",
  "data": {
    "roomId": "room-uuid-456",
    "roomType": "ai-game",
    "title": "던전 탐험",
    "creatorId": "member-uuid-123",
    "currentParticipants": 1,
    "maxParticipants": 4,
    "status": "WAITING",
    "createdAt": "2024-01-15T10:00:00"
  }
}
```

**사용 예시:**
```bash
# AI 게임룸 생성
curl -X POST "http://localhost:8080/v1/rooms" \
  -H "Content-Type: application/json" \
  -d '{
    "roomType": "ai-game",
    "creatorId": "member-uuid-123",
    "title": "마법사의 탑 정복",
    "worldType": "FANTASY",
    "maxParticipants": 3
  }'
```

### 2. 룸 조회

#### 특정 룸 정보 조회
```http
GET /v1/rooms/{roomType}/{roomId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "룸 정보 조회 성공",
  "data": {
    "roomId": "room-uuid-456",
    "roomType": "ai-game",
    "title": "던전 탐험",
    "description": "신비한 던전을 탐험하는 모험",
    "creatorId": "member-uuid-123",
    "currentParticipants": 3,
    "maxParticipants": 4,
    "status": "IN_GAME",
    "participants": [
      {
        "memberId": "member-uuid-123",
        "nickname": "모험가1",
        "role": "CREATOR",
        "joinedAt": "2024-01-15T10:00:00"
      },
      {
        "memberId": "member-uuid-456",
        "nickname": "모험가2",
        "role": "PARTICIPANT",
        "joinedAt": "2024-01-15T10:05:00"
      }
    ],
    "worldType": "FANTASY",
    "createdAt": "2024-01-15T10:00:00",
    "lastActivity": "2024-01-15T14:30:00"
  }
}
```

**사용 예시:**
```bash
curl -X GET "http://localhost:8080/v1/rooms/ai-game/room-uuid-456"
```

#### 입장 가능한 룸 목록 조회
```http
GET /v1/rooms/available
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "입장 가능한 룸 목록 조회 성공",
  "data": {
    "ai-game": [
      {
        "roomId": "room-uuid-456",
        "title": "던전 탐험",
        "worldType": "FANTASY",
        "currentParticipants": 2,
        "maxParticipants": 4,
        "status": "WAITING"
      },
      {
        "roomId": "room-uuid-789",
        "title": "사이버 미션",
        "worldType": "CYBERPUNK",
        "currentParticipants": 1,
        "maxParticipants": 3,
        "status": "WAITING"
      }
    ],
    "player-chat": [
      {
        "roomId": "chat-uuid-123",
        "title": "자유 채팅방",
        "currentParticipants": 15,
        "maxParticipants": 50,
        "status": "ACTIVE"
      }
    ]
  }
}
```

#### 사용자 참여 룸 목록 조회
```http
GET /v1/rooms/user/{memberId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "사용자 참여 룸 목록 조회 성공",
  "data": {
    "ai-game": [
      {
        "roomId": "room-uuid-456",
        "title": "던전 탐험",
        "status": "IN_GAME",
        "role": "CREATOR"
      }
    ],
    "player-chat": [
      {
        "roomId": "chat-uuid-123",
        "title": "자유 채팅방",
        "status": "ACTIVE",
        "role": "PARTICIPANT"
      }
    ]
  }
}
```

### 3. 룸 참여/퇴장

#### 룸 참여
```http
POST /v1/rooms/{roomType}/{roomId}/join
```

**요청 Body:**
```json
{
  "memberId": "member-uuid-789"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "룸 참여 성공",
  "data": {
    "roomId": "room-uuid-456",
    "currentParticipants": 3,
    "newParticipant": {
      "memberId": "member-uuid-789",
      "nickname": "새로운모험가",
      "joinedAt": "2024-01-15T15:00:00"
    }
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/rooms/ai-game/room-uuid-456/join" \
  -H "Content-Type: application/json" \
  -d '{"memberId": "member-uuid-789"}'
```

#### 룸 퇴장
```http
POST /v1/rooms/{roomType}/{roomId}/leave
```

**요청 Body:**
```json
{
  "memberId": "member-uuid-789"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "룸 퇴장 성공",
  "data": {
    "roomId": "room-uuid-456",
    "currentParticipants": 2
  }
}
```

### 4. 룸 삭제

```http
DELETE /v1/rooms/{roomType}/{roomId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "룸 삭제 성공",
  "data": "룸이 성공적으로 삭제되었습니다"
}
```

### 5. AI 게임룸 전용 기능

#### AI 게임 세션 시작
```http
POST /v1/rooms/ai/{roomId}/start
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임 세션 시작 성공",
  "data": {
    "roomId": "room-uuid-456",
    "status": "IN_GAME",
    "sessionStartTime": "2024-01-15T15:30:00",
    "currentTurn": 1
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/rooms/ai/room-uuid-456/start"
```

#### AI 응답 생성 요청
```http
POST /v1/rooms/ai/{roomId}/ai/generate
```

**요청 Body:**
```json
{
  "gameId": "game-uuid-123",
  "playerId": "member-uuid-456",
  "action": "던전의 문을 조심스럽게 엽니다",
  "context": {
    "previousActions": [
      "던전 입구에 도착했습니다",
      "주변을 살펴봤습니다"
    ]
  }
}
```

**응답:**
```json
{
  "resultCode": "200-1",
  "msg": "AI 응답 생성 요청 성공",
  "data": "AI 응답이 생성 중입니다."
}
```

### 6. 시스템 관리

#### 팩토리 상태 조회 (디버깅용)
```http
GET /v1/rooms/factory/status
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "팩토리 상태 조회 성공",
  "data": "AI게임룸 팩토리: 활성화, 플레이어채팅룸 팩토리: 활성화, 총 등록된 팩토리: 2개"
}
```

## 룸 타입

### ai-game
- AI와 함께하는 게임룸
- 스토리 기반 게임 진행
- 턴제 시스템

### player-chat
- 플레이어 간 채팅룸
- 자유로운 대화
- 실시간 메시징

## 룸 상태

### WAITING
- 참여자 대기 중
- 게임 시작 전 상태

### IN_GAME
- 게임 진행 중 (AI 게임룸)
- 활발한 채팅 중 (플레이어 채팅룸)

### PAUSED
- 게임 일시정지 (AI 게임룸만)

### COMPLETED
- 게임 완료 (AI 게임룸)
- 채팅방 종료 (플레이어 채팅룸)

### CLOSED
- 룸 폐쇄됨

## 참여자 역할

### CREATOR
- 룸 생성자
- 룸 설정 변경 권한
- 게임 시작/종료 권한

### PARTICIPANT
- 일반 참여자
- 게임 참여 및 채팅 권한

### MODERATOR
- 채팅방 관리자 (플레이어 채팅룸)
- 사용자 관리 권한

## 통합 룸 관리의 장점

### 일관된 인터페이스
- 모든 룸 타입에 대해 동일한 API 구조
- 클라이언트 개발 복잡도 감소

### 유연한 확장성
- 새로운 룸 타입 쉽게 추가 가능
- 팩토리 패턴으로 룸 생성 관리

### 효율적인 리소스 관리
- 룸 생명주기 통합 관리
- 메모리 및 데이터베이스 최적화

## 에러 응답

### 룸을 찾을 수 없음
```json
{
  "resultCode": "404",
  "msg": "룸을 찾을 수 없음",
  "data": null
}
```

### 참여 불가 (정원 초과)
```json
{
  "resultCode": "400",
  "msg": "참여 불가 (가득차거나 잘못된 요청)",
  "data": null
}
```

### 권한 없음
```json
{
  "resultCode": "403",
  "msg": "룸에 대한 권한이 없습니다",
  "data": null
}
```

### 서버 내부 오류
```json
{
  "resultCode": "500",
  "msg": "서버 내부 오류",
  "data": null
}
```