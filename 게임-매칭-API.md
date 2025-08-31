# 게임 매칭 API

## 개요
플레이어들을 게임에 매칭시키는 시스템 관련 API입니다.

## Base URL
- API: `/v1/match`

## 엔드포인트

### 1. 매칭 참가/취소

#### 매칭 큐 참가
```http
POST /v1/match/join
```

**요청 Body:**
```json
{
  "memberId": "member-uuid-123",
  "worldTypeCode": "FANTASY"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "매칭 큐 참가 완료",
  "data": {
    "memberId": "member-uuid-123",
    "worldType": "FANTASY",
    "status": "WAITING",
    "queuePosition": 3,
    "estimatedWaitTime": 120,
    "joinedAt": "2024-01-15T15:00:00"
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/match/join" \
  -H "Content-Type: application/json" \
  -d '{
    "memberId": "member-uuid-123",
    "worldTypeCode": "FANTASY"
  }'
```

#### 매칭 취소
```http
DELETE /v1/match/cancel
```

**요청 Body:**
```json
{
  "memberId": "member-uuid-123"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "매칭 취소 완료",
  "data": "SUCCESS"
}
```

**매칭 대기 중이 아닌 경우:**
```json
{
  "resultCode": "200",
  "msg": "매칭 대기 상태가 아니었습니다",
  "data": "NOT_IN_QUEUE"
}
```

### 2. 매칭 상태 조회

```http
GET /v1/match/status/{memberId}
```

**응답 - 대기 중:**
```json
{
  "resultCode": "200",
  "msg": "매칭 상태 조회 성공",
  "data": {
    "memberId": "member-uuid-123",
    "worldType": "FANTASY",
    "status": "WAITING",
    "queuePosition": 2,
    "estimatedWaitTime": 60,
    "joinedAt": "2024-01-15T15:00:00"
  }
}
```

**응답 - 매칭 완료:**
```json
{
  "resultCode": "200",
  "msg": "매칭 상태 조회 성공",
  "data": {
    "memberId": "member-uuid-123",
    "worldType": "FANTASY",
    "status": "MATCHED",
    "gameRoomId": "room-uuid-999",
    "matchedAt": "2024-01-15T15:05:00",
    "teammates": [
      {
        "memberId": "member-uuid-456",
        "nickname": "플레이어2"
      },
      {
        "memberId": "member-uuid-789",
        "nickname": "플레이어3"
      }
    ]
  }
}
```

**응답 - 매칭 중이 아님:**
```json
{
  "resultCode": "200",
  "msg": "매칭 상태 조회 성공",
  "data": {
    "memberId": "member-uuid-123",
    "status": "NOT_IN_QUEUE"
  }
}
```

**사용 예시:**
```bash
curl -X GET "http://localhost:8080/v1/match/status/member-uuid-123"
```

### 3. 큐 통계 조회

```http
GET /v1/match/queue/stats
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "큐 통계 조회 성공",
  "data": {
    "queueStats": [
      {
        "worldType": "FANTASY",
        "waitingCount": 15,
        "averageWaitTime": 180,
        "totalMatchesToday": 45
      },
      {
        "worldType": "CYBERPUNK",
        "waitingCount": 8,
        "averageWaitTime": 240,
        "totalMatchesToday": 23
      },
      {
        "worldType": "HORROR",
        "waitingCount": 3,
        "averageWaitTime": 300,
        "totalMatchesToday": 12
      }
    ],
    "totalWaiting": 26,
    "totalMatchedToday": 80
  }
}
```

### 4. 관리자/테스트 기능

#### 수동 매칭 처리
```http
POST /v1/match/process/{worldType}
```

**응답 - 매칭 성공:**
```json
{
  "resultCode": "200",
  "msg": "매칭 처리 완료",
  "data": {
    "gameRoomId": "room-uuid-999",
    "worldType": "FANTASY",
    "participants": [
      {
        "memberId": "member-uuid-123",
        "nickname": "플레이어1"
      },
      {
        "memberId": "member-uuid-456",
        "nickname": "플레이어2"
      },
      {
        "memberId": "member-uuid-789",
        "nickname": "플레이어3"
      }
    ],
    "matchedAt": "2024-01-15T15:10:00"
  }
}
```

**응답 - 매칭 대상 부족:**
```json
{
  "resultCode": "400",
  "msg": "매칭 대상이 부족합니다",
  "data": "INSUFFICIENT_PARTICIPANTS"
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/match/process/FANTASY"
```

#### 큐 초기화 (개발/테스트용)
```http
DELETE /v1/match/queue/clear
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "모든 큐가 초기화되었습니다",
  "data": "SUCCESS"
}
```

## 매칭 상태

### WAITING
- 매칭 대기 중
- 큐에서 대기 중인 상태

### MATCHED
- 매칭 완료
- 게임룸이 배정된 상태

### NOT_IN_QUEUE
- 매칭 대기하지 않음
- 큐에 참가하지 않은 상태

### CANCELLED
- 매칭 취소됨
- 사용자가 직접 취소하거나 타임아웃

## 월드 타입별 매칭

### FANTASY
- 판타지 게임 매칭
- 일반적으로 가장 인기 있는 타입

### CYBERPUNK
- 사이버펑크 게임 매칭
- 기술 중심의 게임

### HORROR
- 호러 게임 매칭
- 긴장감 있는 게임

### MEDIEVAL
- 중세 시대 게임 매칭
- 역사적 설정

### MODERN
- 현대 배경 게임 매칭
- 현실적인 설정

## 매칭 규칙

### 기본 매칭 조건
- 같은 월드 타입의 플레이어들끼리만 매칭
- 최소 2명, 최대 4명으로 구성
- 레벨 차이가 3 이하인 플레이어들끼리 우선 매칭

### 대기 시간 계산
- 큐 대기자 수와 최근 매칭 속도를 기반으로 계산
- 피크 시간대에는 대기 시간이 단축됨

### 매칭 실패 조건
- 10분 이상 대기 시 자동 취소
- 서버 점검 시간에는 매칭 불가

## WebSocket 알림

매칭 상태 변화는 WebSocket을 통해 실시간으로 알림됩니다.

### 구독 주제
```
/topic/matching/{memberId}
```

### 알림 메시지 예시
```json
{
  "type": "MATCH_FOUND",
  "gameRoomId": "room-uuid-999",
  "teammates": [
    {"memberId": "member-uuid-456", "nickname": "플레이어2"},
    {"memberId": "member-uuid-789", "nickname": "플레이어3"}
  ]
}
```

**사용 예시 (JavaScript):**
```javascript
// 매칭 알림 구독
stompClient.subscribe('/topic/matching/member-uuid-123', function (message) {
    const matchingUpdate = JSON.parse(message.body);
    
    if (matchingUpdate.type === 'MATCH_FOUND') {
        console.log('매칭 완료!', matchingUpdate.gameRoomId);
        // 게임룸으로 이동
        window.location.href = `/game/room/${matchingUpdate.gameRoomId}`;
    }
});
```

## 에러 응답

### 이미 매칭 대기 중
```json
{
  "resultCode": "409",
  "msg": "이미 매칭 대기 중",
  "data": null
}
```

### 잘못된 월드 타입
```json
{
  "resultCode": "400",
  "msg": "잘못된 세계관 타입입니다",
  "data": "INVALID_WORLD_TYPE"
}
```

### 캐릭터 없음
```json
{
  "resultCode": "400",
  "msg": "매칭 참가를 위해서는 캐릭터가 필요합니다",
  "data": "CHARACTER_REQUIRED"
}
```

### 큐 초기화 실패
```json
{
  "resultCode": "500",
  "msg": "큐 초기화 실패",
  "data": "FAILED"
}
```