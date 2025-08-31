# AI 게임방 API

## 개요
AI와 함께하는 게임방 생성, 관리, 세션 제어 관련 API입니다.

## Base URL
- API: `/v1/aichat`

## 엔드포인트

### 1. AI 게임방 관리

#### AI 게임방 생성
```http
POST /v1/aichat/rooms
```

**요청 Body:**
```json
{
  "gameId": "game-uuid-123",
  "creatorId": "member-uuid-456",
  "worldType": "FANTASY",
  "maxParticipants": 4,
  "title": "용과 함께하는 모험",
  "description": "판타지 세계에서의 모험을 시작해보세요!"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임방 생성 완료",
  "data": {
    "roomId": "ai-room-uuid-789",
    "gameId": "game-uuid-123",
    "creatorId": "member-uuid-456",
    "worldType": "FANTASY",
    "maxParticipants": 4,
    "currentParticipants": 1,
    "title": "용과 함께하는 모험",
    "description": "판타지 세계에서의 모험을 시작해보세요!",
    "status": "WAITING",
    "createdAt": "2024-01-15T10:30:00"
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/aichat/rooms" \
  -H "Content-Type: application/json" \
  -d '{
    "gameId": "game-uuid-123",
    "creatorId": "member-uuid-456",
    "worldType": "FANTASY",
    "maxParticipants": 4,
    "title": "마법사의 탑 정복",
    "description": "고대 마법사의 탑에 숨겨진 비밀을 찾아보세요!"
  }'
```

#### AI 게임방 참여
```http
POST /v1/aichat/rooms/join
```

**요청 Body:**
```json
{
  "aiGameRoomId": "ai-room-uuid-789",
  "participantId": "member-uuid-123"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임방 참여 완료",
  "data": {
    "roomId": "ai-room-uuid-789",
    "currentParticipants": 2,
    "participants": [
      {
        "memberId": "member-uuid-456",
        "nickname": "게임마스터",
        "role": "CREATOR"
      },
      {
        "memberId": "member-uuid-123",
        "nickname": "모험가1",
        "role": "PARTICIPANT"
      }
    ]
  }
}
```

#### AI 게임방 퇴장
```http
POST /v1/aichat/rooms/{roomId}/leave?participantId={participantId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임방 퇴장 완료",
  "data": null
}
```

### 2. AI 게임방 조회

#### 특정 게임방 정보 조회
```http
GET /v1/aichat/rooms/{roomId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임방 조회 성공",
  "data": {
    "roomId": "ai-room-uuid-789",
    "gameId": "game-uuid-123",
    "worldType": "FANTASY",
    "title": "용과 함께하는 모험",
    "status": "IN_GAME",
    "currentTurn": 5,
    "participants": [
      {
        "memberId": "member-uuid-456",
        "nickname": "게임마스터",
        "character": {
          "name": "엘프 마법사",
          "level": 3,
          "hp": 45,
          "mp": 80
        }
      }
    ],
    "lastActivity": "2024-01-15T14:30:00"
  }
}
```

#### 게임 ID로 게임방 조회
```http
GET /v1/aichat/rooms/by-game/{gameId}
```

#### 입장 가능한 게임방 목록 조회
```http
GET /v1/aichat/rooms/available?page=0&size=20
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "입장 가능한 AI 게임방 목록 조회 성공",
  "data": {
    "content": [
      {
        "roomId": "ai-room-uuid-789",
        "title": "용과 함께하는 모험",
        "worldType": "FANTASY",
        "currentParticipants": 2,
        "maxParticipants": 4,
        "status": "WAITING"
      },
      {
        "roomId": "ai-room-uuid-790",
        "title": "사이버펑크 미션",
        "worldType": "CYBERPUNK",
        "currentParticipants": 1,
        "maxParticipants": 3,
        "status": "WAITING"
      }
    ],
    "totalElements": 2,
    "totalPages": 1
  }
}
```

#### 사용자 참여 게임방 목록
```http
GET /v1/aichat/rooms/my-rooms?participantId={participantId}&page=0&size=20
```

### 3. 게임 세션 제어

#### 게임 세션 시작
```http
POST /v1/aichat/rooms/{roomId}/start
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임 세션 시작 성공",
  "data": {
    "roomId": "ai-room-uuid-789",
    "status": "IN_GAME",
    "sessionStartTime": "2024-01-15T15:00:00",
    "currentTurn": 1
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/aichat/rooms/ai-room-uuid-789/start"
```

#### 게임 일시정지
```http
POST /v1/aichat/rooms/{roomId}/pause?reason=사용자요청
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임 일시정지 성공",
  "data": null
}
```

#### 게임 재개
```http
POST /v1/aichat/rooms/{roomId}/resume
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임 재개 성공",
  "data": null
}
```

#### 게임 종료
```http
POST /v1/aichat/rooms/{roomId}/end
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임 종료 성공",
  "data": null
}
```

### 4. 메시지 및 히스토리

#### 게임방 메시지 히스토리 조회
```http
GET /v1/aichat/rooms/{roomId}/messages?page=0&size=50
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임방 메시지 히스토리 조회 성공",
  "data": [
    {
      "messageId": "ai-msg-001",
      "roomId": "ai-room-uuid-789",
      "senderId": "AI_SYSTEM",
      "senderName": "게임 마스터",
      "messageType": "NARRATIVE",
      "content": "당신은 어둠이 깔린 던전 입구에 서 있습니다. 멀리서 이상한 소리가 들려옵니다.",
      "turnNumber": 1,
      "timestamp": "2024-01-15T15:05:00"
    },
    {
      "messageId": "ai-msg-002",
      "roomId": "ai-room-uuid-789",
      "senderId": "member-uuid-456",
      "senderName": "엘프 마법사",
      "messageType": "ACTION",
      "content": "조심스럽게 던전 안으로 들어갑니다.",
      "turnNumber": 1,
      "timestamp": "2024-01-15T15:06:00"
    }
  ]
}
```

#### 특정 턴 메시지 조회
```http
GET /v1/aichat/rooms/{roomId}/turns/{turnNumber}/messages
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "특정 턴 메시지 조회 성공",
  "data": [
    {
      "messageId": "ai-msg-003",
      "senderId": "AI_SYSTEM",
      "content": "던전 안에서 고블린 3마리가 나타납니다!",
      "messageType": "EVENT",
      "turnNumber": 2
    }
  ]
}
```

### 5. 게임 상태 확인

```http
GET /v1/aichat/rooms/{roomId}/status
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "AI 게임 상태 조회 성공",
  "data": {
    "roomId": "ai-room-uuid-789",
    "sessionValid": true,
    "aiProcessing": false
  }
}
```

## 게임 월드 타입

### FANTASY
- 판타지 세계관
- 마법, 드래곤, 던전 등

### CYBERPUNK
- 사이버펑크 세계관
- 하이테크, 네트워킹, 사이버 공간

### HORROR
- 호러 세계관
- 공포, 미스터리, 생존

### MEDIEVAL
- 중세 세계관
- 기사, 성, 왕국

### MODERN
- 현대 세계관
- 현실적인 설정

## 메시지 타입

### NARRATIVE
- AI가 생성하는 스토리 전개 메시지
- 게임 세계의 상황 설명

### ACTION
- 플레이어의 행동 메시지
- 캐릭터가 수행하는 액션

### EVENT
- 게임 내 이벤트 발생 알림
- 전투, 아이템 획득 등

### SYSTEM
- 시스템 메시지
- 게임 규칙, 상태 변화 등

## WebSocket 연결

AI 게임은 실시간 상호작용을 위해 WebSocket을 사용합니다.

### 연결 엔드포인트
```
ws://localhost:8080/ws-stomp
```

### 구독 주제
```
/topic/ai-game/{roomId}
```

### 메시지 전송
```
/app/ai-game/action
```

**사용 예시 (JavaScript):**
```javascript
// AI 게임 구독
stompClient.subscribe('/topic/ai-game/ai-room-uuid-789', function (message) {
    const gameMessage = JSON.parse(message.body);
    console.log('AI Game Message:', gameMessage);
});

// 플레이어 액션 전송
function sendAction(action) {
    stompClient.send("/app/ai-game/action", {}, JSON.stringify({
        'roomId': 'ai-room-uuid-789',
        'playerId': 'member-uuid-456',
        'action': action,
        'messageType': 'ACTION'
    }));
}
```

## 에러 응답

### 게임방을 찾을 수 없음
```json
{
  "resultCode": "404",
  "msg": "게임방을 찾을 수 없음",
  "data": null
}
```

### 게임방이 가득참
```json
{
  "resultCode": "400",
  "msg": "게임방이 가득참 또는 잘못된 요청",
  "data": null
}
```

### 세션 시작 실패
```json
{
  "resultCode": "500",
  "msg": "세션 시작 실패",
  "data": null
}
```

### 참여자를 찾을 수 없음
```json
{
  "resultCode": "404",
  "msg": "게임방 또는 참여자를 찾을 수 없음",
  "data": null
}
```