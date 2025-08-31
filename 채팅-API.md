# 채팅 API

## 개요
플레이어 간 채팅방 생성, 관리, 메시지 전송 관련 API입니다.

## Base URL
- 채팅방 관리: `/v1/chat`
- 멤버 관리: `/v1/chat/members`

## 엔드포인트

### 1. 채팅방 관리

#### 채팅방 생성
```http
POST /v1/chat/room
```

**요청 Body:**
```json
{
  "roomName": "친구들과 채팅",
  "mode": "NORMAL",
  "maxCapacity": 10
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "채팅방 생성 완료",
  "data": {
    "id": "room-uuid-789",
    "roomName": "친구들과 채팅",
    "mode": "NORMAL",
    "maxCapacity": 10,
    "currentCount": 0,
    "createdAt": "2024-01-15T10:30:00",
    "status": "ACTIVE"
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/chat/room" \
  -H "Content-Type: application/json" \
  -d '{
    "roomName": "게임 토론방",
    "mode": "NORMAL",
    "maxCapacity": 20
  }'
```

#### 채팅방 조회
```http
GET /v1/chat/room/{roomId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "채팅방 조회 성공",
  "data": {
    "id": "room-uuid-789",
    "roomName": "친구들과 채팅",
    "mode": "NORMAL",
    "maxCapacity": 10,
    "currentCount": 3,
    "createdAt": "2024-01-15T10:30:00",
    "status": "ACTIVE"
  }
}
```

#### 전체 채팅방 목록 조회
```http
GET /v1/chat/room
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "전체 채팅방 조회 성공",
  "data": [
    {
      "id": "room-uuid-789",
      "roomName": "친구들과 채팅",
      "mode": "NORMAL",
      "maxCapacity": 10,
      "currentCount": 3
    },
    {
      "id": "room-uuid-790",
      "roomName": "게임 공략방",
      "mode": "GAME_STRATEGY",
      "maxCapacity": 50,
      "currentCount": 15
    }
  ]
}
```

### 2. 채팅방 입장/퇴장

#### 채팅방 입장
```http
POST /v1/chat/room/{roomId}/join/{memberId}
POST /v1/chat/members/{roomId}/join/{memberId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "채팅방 입장 성공",
  "data": "room-uuid-789"
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/chat/room/room-uuid-789/join/member-uuid-123"
```

#### 채팅방 퇴장
```http
DELETE /v1/chat/room/{roomId}/leave/{memberId}
POST /v1/chat/members/{roomId}/leave/{memberId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "채팅방 퇴장 성공",
  "data": "room-uuid-789"
}
```

### 3. 메시지 관리

#### 메시지 전송
```http
POST /v1/chat/room/{roomId}/message
```

**요청 Body:**
```json
{
  "roomId": "room-uuid-789",
  "memberId": "member-uuid-123",
  "message": "안녕하세요!",
  "messageType": "TALK"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "메시지 전송 성공",
  "data": {
    "id": "msg-uuid-001",
    "roomId": "room-uuid-789",
    "memberId": "member-uuid-123",
    "memberNickname": "플레이어1",
    "message": "안녕하세요!",
    "messageType": "TALK",
    "createdAt": "2024-01-15T14:30:25"
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/chat/room/room-uuid-789/message" \
  -H "Content-Type: application/json" \
  -d '{
    "roomId": "room-uuid-789",
    "memberId": "member-uuid-123",
    "message": "게임 시작할까요?",
    "messageType": "TALK"
  }'
```

#### 메시지 목록 조회 (페이징)
```http
GET /v1/chat/room/{roomId}/messages?page=0&size=20&sort=createdAt,DESC
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "채팅 메시지 목록 조회 성공",
  "data": {
    "content": [
      {
        "id": "msg-uuid-003",
        "roomId": "room-uuid-789",
        "memberId": "member-uuid-456",
        "memberNickname": "플레이어2",
        "message": "좋아요!",
        "messageType": "TALK",
        "createdAt": "2024-01-15T14:32:10"
      },
      {
        "id": "msg-uuid-002",
        "roomId": "room-uuid-789",
        "memberId": "member-uuid-123",
        "memberNickname": "플레이어1",
        "message": "게임 시작할까요?",
        "messageType": "TALK",
        "createdAt": "2024-01-15T14:31:50"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 20
    },
    "totalElements": 2,
    "totalPages": 1
  }
}
```

### 4. 온라인 멤버 관리

#### 온라인 멤버 조회
```http
GET /v1/chat/members/{roomId}/online
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "조회 성공",
  "data": [
    {
      "memberId": "member-uuid-123",
      "nickname": "플레이어1",
      "status": "ONLINE",
      "lastSeen": "2024-01-15T14:35:00"
    },
    {
      "memberId": "member-uuid-456",
      "nickname": "플레이어2",
      "status": "ONLINE",
      "lastSeen": "2024-01-15T14:34:30"
    }
  ]
}
```

## 메시지 타입

### TALK
- 일반 채팅 메시지
- 데이터베이스에 저장되고 다른 사용자에게 브로드캐스트됩니다

### JOIN
- 채팅방 입장 알림
- Presence 정보만 업데이트되고 메시지는 저장되지 않습니다

### LEAVE
- 채팅방 퇴장 알림
- Presence 정보만 업데이트되고 메시지는 저장되지 않습니다

## 채팅방 모드

### NORMAL
- 일반 채팅방
- 자유로운 대화 가능

### GAME_STRATEGY
- 게임 공략 전용 채팅방
- 게임 관련 토론에 특화

### GUILD
- 길드 전용 채팅방
- 길드원들만 입장 가능

## WebSocket 연결

채팅 기능은 STOMP over WebSocket을 사용합니다.

### 연결 엔드포인트
```
ws://localhost:8080/ws-stomp
```

### 구독 주제
```
/topic/chat/room/{roomId}
```

### 메시지 전송
```
/app/chat/message
```

**사용 예시 (JavaScript):**
```javascript
// WebSocket 연결
const socket = new SockJS('/ws-stomp');
const stompClient = Stomp.over(socket);

stompClient.connect({}, function (frame) {
    console.log('Connected: ' + frame);
    
    // 채팅방 구독
    stompClient.subscribe('/topic/chat/room/room-uuid-789', function (message) {
        const chatMessage = JSON.parse(message.body);
        console.log('Received:', chatMessage);
    });
});

// 메시지 전송
function sendMessage() {
    stompClient.send("/app/chat/message", {}, JSON.stringify({
        'roomId': 'room-uuid-789',
        'memberId': 'member-uuid-123',
        'message': '안녕하세요!',
        'messageType': 'TALK'
    }));
}
```

## 에러 응답

### 채팅방 없음
```json
{
  "resultCode": "404",
  "msg": "채팅방 없음",
  "data": null
}
```

### 정원 초과
```json
{
  "resultCode": "409",
  "msg": "정원 초과",
  "data": null
}
```

### roomId 불일치
```json
{
  "resultCode": "400",
  "msg": "요청 경로의 roomId와 body의 roomId가 일치하지 않습니다.",
  "data": null
}
```

### 유효성 실패
```json
{
  "resultCode": "400",
  "msg": "유효성 실패",
  "data": null
}
```