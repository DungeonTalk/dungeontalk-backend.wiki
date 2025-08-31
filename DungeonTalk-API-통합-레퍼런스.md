# DungeonTalk API 통합 레퍼런스

## 📋 API 엔드포인트 목록 (표)

### 🔐 인증 및 회원 관리

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `POST` | `/v1/auth/login` | API 로그인 | ❌ | name, password |
| `POST` | `/v1/auth/server-login` | 서버사이드 로그인 | ❌ | name, password |
| `POST` | `/v1/auth/refresh` | 토큰 재발급 | ❌ | refreshToken |
| `POST` | `/v1/auth/logout` | API 로그아웃 | ❌ | Authorization 헤더 |
| `POST` | `/v1/auth/server-logout` | 서버사이드 로그아웃 | ❌ | 쿠키 기반 |
| `POST` | `/v1/member/register` | 회원가입 | ❌ | name, password, nickname |
| `GET` | `/v1/member/status/me` | 내 정보 조회 | ✅ | JWT 토큰 |

### 👤 게임 캐릭터 관리

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `POST` | `/v1/characters` | 캐릭터 생성 (V1) | ❌ | memberId, name, race |
| `POST` | `/v2/characters` | 캐릭터 생성 (V2) | ✅ | name, race |
| `POST` | `/game/character` | 캐릭터 생성 (V2 별칭) | ✅ | name, race |
| `GET` | `/v1/characters/basic/{id}` | 캐릭터 기본 정보 | ❌ | characterId |
| `GET` | `/v1/characters/{id}` | 캐릭터 상세 정보 | ❌ | characterId |
| `GET` | `/v1/characters` | 멤버의 캐릭터 조회 | ❌ | memberId (쿼리) |
| `GET` | `/v1/characters/races` | 종족 목록 조회 | ❌ | - |
| `GET` | `/v1/characters/exists` | 캐릭터 존재 확인 | ❌ | memberId (쿼리) |
| `POST` | `/v1/characters/{id}/experience` | 경험치 추가 (V1) | ❌ | characterId, experience |
| `POST` | `/v2/characters/my/experience` | 경험치 추가 (V2) | ✅ | experience |
| `POST` | `/game/character/my/experience` | 경험치 추가 (V2 별칭) | ✅ | experience |
| `POST` | `/v1/characters/game/result` | 게임 결과 처리 | ❌ | characterId, worldId, success |

### 📊 스탯 시스템

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `GET` | `/v1/stat/{characterId}/calculated` | 계산된 스탯 조회 | ❌ | characterId |

### 💬 채팅 시스템

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `POST` | `/v1/chat/room` | 채팅방 생성 | ❌ | roomName, mode, maxCapacity |
| `GET` | `/v1/chat/room` | 전체 채팅방 조회 | ❌ | - |
| `GET` | `/v1/chat/room/{roomId}` | 채팅방 정보 조회 | ❌ | roomId |
| `POST` | `/v1/chat/room/{roomId}/join/{memberId}` | 채팅방 입장 | ❌ | roomId, memberId |
| `DELETE` | `/v1/chat/room/{roomId}/leave/{memberId}` | 채팅방 퇴장 | ❌ | roomId, memberId |
| `POST` | `/v1/chat/room/{roomId}/message` | 메시지 전송 | ❌ | roomId, memberId, message |
| `GET` | `/v1/chat/room/{roomId}/messages` | 메시지 목록 조회 | ❌ | roomId, 페이징 |
| `POST` | `/v1/chat/members/{roomId}/join/{memberId}` | 멤버 입장 | ❌ | roomId, memberId |
| `POST` | `/v1/chat/members/{roomId}/leave/{memberId}` | 멤버 퇴장 | ❌ | roomId, memberId |
| `GET` | `/v1/chat/members/{roomId}/online` | 온라인 멤버 조회 | ❌ | roomId |

### 🤖 AI 게임방

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `POST` | `/v1/aichat/rooms` | AI 게임방 생성 | ❌ | gameId, creatorId, worldType |
| `POST` | `/v1/aichat/rooms/join` | AI 게임방 참여 | ❌ | aiGameRoomId, participantId |
| `POST` | `/v1/aichat/rooms/{roomId}/leave` | AI 게임방 퇴장 | ❌ | roomId, participantId |
| `GET` | `/v1/aichat/rooms/{roomId}` | AI 게임방 정보 조회 | ❌ | roomId |
| `GET` | `/v1/aichat/rooms/by-game/{gameId}` | 게임 ID로 게임방 조회 | ❌ | gameId |
| `GET` | `/v1/aichat/rooms/available` | 입장 가능한 게임방 목록 | ❌ | 페이징 |
| `GET` | `/v1/aichat/rooms/my-rooms` | 참여 중인 게임방 목록 | ❌ | participantId, 페이징 |
| `GET` | `/v1/aichat/rooms/{roomId}/messages` | 메시지 히스토리 조회 | ❌ | roomId, 페이징 |
| `GET` | `/v1/aichat/rooms/{roomId}/turns/{turnNumber}/messages` | 특정 턴 메시지 조회 | ❌ | roomId, turnNumber |
| `POST` | `/v1/aichat/rooms/{roomId}/start` | 게임 세션 시작 | ❌ | roomId |
| `POST` | `/v1/aichat/rooms/{roomId}/pause` | 게임 일시정지 | ❌ | roomId, reason |
| `POST` | `/v1/aichat/rooms/{roomId}/resume` | 게임 재개 | ❌ | roomId |
| `POST` | `/v1/aichat/rooms/{roomId}/end` | 게임 종료 | ❌ | roomId |
| `GET` | `/v1/aichat/rooms/{roomId}/status` | 게임 상태 확인 | ❌ | roomId |

### 🎯 게임 매칭

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `POST` | `/v1/match/join` | 매칭 큐 참가 | ❌ | memberId, worldTypeCode |
| `DELETE` | `/v1/match/cancel` | 매칭 취소 | ❌ | memberId |
| `GET` | `/v1/match/status/{memberId}` | 매칭 상태 조회 | ❌ | memberId |
| `GET` | `/v1/match/queue/stats` | 큐 현황 조회 | ❌ | - |
| `POST` | `/v1/match/process/{worldType}` | 수동 매칭 처리 (관리자) | ❌ | worldType |
| `DELETE` | `/v1/match/queue/clear` | 큐 초기화 (관리자) | ❌ | - |

### 🏠 통합 룸 관리

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `POST` | `/v1/rooms` | 룸 생성 (통합) | ❌ | roomType, creatorId, title |
| `GET` | `/v1/rooms/{roomType}/{roomId}` | 룸 정보 조회 | ❌ | roomType, roomId |
| `GET` | `/v1/rooms/available` | 입장 가능한 룸 목록 | ❌ | - |
| `POST` | `/v1/rooms/{roomType}/{roomId}/join` | 룸 참여 | ❌ | roomType, roomId, memberId |
| `POST` | `/v1/rooms/{roomType}/{roomId}/leave` | 룸 퇴장 | ❌ | roomType, roomId, memberId |
| `GET` | `/v1/rooms/user/{memberId}` | 사용자 참여 룸 목록 | ❌ | memberId |
| `DELETE` | `/v1/rooms/{roomType}/{roomId}` | 룸 삭제 (관리자) | ❌ | roomType, roomId |
| `GET` | `/v1/rooms/factory/status` | 팩토리 상태 조회 | ❌ | - |
| `POST` | `/v1/rooms/ai/{roomId}/start` | AI 게임 세션 시작 | ❌ | roomId |
| `POST` | `/v1/rooms/ai/{roomId}/ai/generate` | AI 응답 생성 요청 | ❌ | roomId, gameId, action |

### 🌍 월드 시스템

| HTTP | 엔드포인트 | 설명 | 인증 필요 | 주요 파라미터 |
|------|------------|------|-----------|---------------|
| `GET` | `/v1/worlds` | 모든 월드 조회 | ❌ | - |
| `GET` | `/v1/world-types` | 활성화된 월드 타입 조회 | ❌ | - |
| `GET` | `/v1/world-types/{id}` | 특정 월드 타입 조회 (ID) | ❌ | id |
| `GET` | `/v1/world-types/code/{code}` | 특정 월드 타입 조회 (코드) | ❌ | code |
| `POST` | `/v1/world-types/admin` | 월드 타입 생성 (관리자) | ❌ | code, name, description |
| `PUT` | `/v1/world-types/admin/{id}` | 월드 타입 수정 (관리자) | ❌ | id, name, description |
| `PATCH` | `/v1/world-types/admin/{id}/toggle` | 월드 타입 활성화 토글 | ❌ | id |
| `DELETE` | `/v1/world-types/admin/{id}` | 월드 타입 삭제 (관리자) | ❌ | id |
| `GET` | `/v1/world-types/admin` | 전체 월드 타입 조회 (관리자) | ❌ | - |

---

## 🎮 게임 시스템 상세

### 캐릭터 종족별 특성

| 종족 | 특징 | HP 보정 | MP 보정 | 물리공격 보정 | 마법공격 보정 | 회피율 보정 |
|------|------|---------|---------|---------------|---------------|-------------|
| **HUMAN** | 균형잡힌 능력 | 1.0x | 1.0x | 1.0x | 1.0x | 1.0x |
| **ELF** | 마법 특화 | 0.9x | 1.2x | 0.9x | 1.2x | 1.1x |
| **DWARF** | 물리 공격 특화 | 1.2x | 0.8x | 1.3x | 0.8x | 0.75x |
| **ORC** | 전투 특화 | 1.1x | 0.7x | 1.4x | 0.7x | 0.67x |
| **HALFLING** | 민첩성 특화 | 0.8x | 1.1x | 0.8x | 1.0x | 1.25x |

### 월드 타입별 특성

| 월드 타입 | 테마 | 추천 레벨 | 특징 | 주요 활동 |
|-----------|------|-----------|------|-----------|
| **FANTASY** | 판타지 | 1-50 | 마법, 드래곤, 던전 | 퀘스트, 던전 탐험, 마법 연구 |
| **CYBERPUNK** | 사이버펑크 | 10-60 | 하이테크, 해킹, 네트워킹 | 해킹 미션, 기업 침입, 사이버 전투 |
| **HORROR** | 호러 | 5-40 | 공포, 생존, 미스터리 | 생존, 미스터리 해결, 괴물 회피 |
| **MEDIEVAL** | 중세 | 1-45 | 기사, 성, 정치 | 정치적 퀘스트, 전투, 외교 |
| **MODERN** | 현대 | 1-30 | 현실적 설정, 현대 기술 | 현실적 문제 해결, 사회적 상호작용 |

### 매칭 상태 코드

| 상태 | 설명 | 다음 가능한 상태 |
|------|------|-------------------|
| `NOT_IN_QUEUE` | 매칭 대기하지 않음 | `WAITING` |
| `WAITING` | 매칭 대기 중 | `MATCHED`, `CANCELLED` |
| `MATCHED` | 매칭 완료 | `NOT_IN_QUEUE` |
| `CANCELLED` | 매칭 취소됨 | `NOT_IN_QUEUE` |

### 룸 상태 코드

| 상태 | AI 게임방 | 플레이어 채팅방 | 설명 |
|------|-----------|-----------------|------|
| `WAITING` | ✅ | ❌ | 참여자 대기 중 |
| `IN_GAME` | ✅ | ❌ | 게임 진행 중 |
| `PAUSED` | ✅ | ❌ | 게임 일시정지 |
| `COMPLETED` | ✅ | ❌ | 게임 완료 |
| `ACTIVE` | ❌ | ✅ | 채팅방 활성화 |
| `CLOSED` | ✅ | ✅ | 룸 폐쇄됨 |

---

## 🔧 개발자 가이드

### 인증 토큰 사용 예시

```bash
# 1. 로그인으로 토큰 획득
ACCESS_TOKEN=$(curl -s -X POST "http://13.125.254.130/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"name":"testuser","password":"password123"}' | \
  jq -r '.data.accessToken')

# 2. 토큰을 사용하여 인증이 필요한 API 호출
curl -X GET "http://13.125.254.130/v1/member/status/me" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

### 게임 플레이 시나리오

```bash
# 1. 회원가입 & 로그인
curl -X POST "/v1/member/register" -d '{"name":"player1","password":"pass123","nickname":"모험가"}'
curl -X POST "/v1/auth/login" -d '{"name":"player1","password":"pass123"}'

# 2. 캐릭터 생성
curl -X POST "/v1/characters" -d '{"memberId":"user123","name":"전사","race":"HUMAN"}'

# 3. 매칭 참가
curl -X POST "/v1/match/join" -d '{"memberId":"user123","worldTypeCode":"FANTASY"}'

# 4. 매칭 완료 후 게임방 참여
curl -X POST "/v1/aichat/rooms/join" -d '{"aiGameRoomId":"room123","participantId":"user123"}'

# 5. 게임 시작
curl -X POST "/v1/aichat/rooms/room123/start"
```

### WebSocket 연결 예시

```javascript
// WebSocket 연결
const socket = new SockJS('http://13.125.254.130/ws-stomp');
const stompClient = Stomp.over(socket);

stompClient.connect({}, function (frame) {
    console.log('Connected: ' + frame);
    
    // 채팅방 구독
    stompClient.subscribe('/topic/chat/room/room123', function (message) {
        console.log('Chat:', JSON.parse(message.body));
    });
    
    // AI 게임 구독  
    stompClient.subscribe('/topic/ai-game/room456', function (message) {
        console.log('AI Game:', JSON.parse(message.body));
    });
    
    // 매칭 구독
    stompClient.subscribe('/topic/matching/user123', function (message) {
        console.log('Matching:', JSON.parse(message.body));
    });
});
```

### 에러 처리 패턴

```javascript
async function apiCall(url, options) {
  try {
    const response = await fetch(url, options);
    const data = await response.json();
    
    // API 표준 에러 응답 처리
    if (data.resultCode !== "200") {
      switch (data.resultCode) {
        case "401":
          // 토큰 갱신 후 재시도
          await refreshToken();
          return apiCall(url, options);
        case "404":
          throw new Error("리소스를 찾을 수 없습니다");
        case "409":
          throw new Error("이미 존재하는 데이터입니다");
        default:
          throw new Error(data.msg || "알 수 없는 오류");
      }
    }
    
    return data.data;
  } catch (error) {
    console.error('API 호출 실패:', error);
    throw error;
  }
}
```

---

## 📊 API 사용 통계 (예상)

### 호출 빈도별 분류

| 빈도 | API 카테고리 | 주요 엔드포인트 |
|------|-------------|----------------|
| **매우 높음** | 실시간 기능 | WebSocket 메시지, 게임 상태 확인 |
| **높음** | 게임 플레이 | 캐릭터 조회, 스탯 계산, 메시지 전송 |
| **보통** | 룸 관리 | 룸 목록 조회, 참여/퇴장 |
| **낮음** | 계정 관리 | 로그인, 회원가입, 캐릭터 생성 |
| **매우 낮음** | 관리 기능 | 관리자 전용 API |

### 리소스 사용량 예측

| 리소스 타입 | 예상 사용량 | 주요 원인 |
|-------------|-------------|-----------|
| **CPU** | 중간 | AI 응답 생성, 스탯 계산 |
| **메모리** | 높음 | WebSocket 연결, 게임 세션 관리 |
| **데이터베이스** | 높음 | 실시간 데이터 저장/조회 |
| **네트워크** | 매우 높음 | 실시간 메시징, JSON 응답 |

---

## 🚀 성능 최적화 팁

### 클라이언트 사이드

```javascript
// 1. API 호출 캐싱
const apiCache = new Map();
async function cachedApiCall(url, cacheTime = 60000) {
  const cached = apiCache.get(url);
  if (cached && Date.now() - cached.timestamp < cacheTime) {
    return cached.data;
  }
  
  const data = await apiCall(url);
  apiCache.set(url, { data, timestamp: Date.now() });
  return data;
}

// 2. 배치 요청
async function batchCharacterRequests(characterIds) {
  const promises = characterIds.map(id => 
    apiCall(`/v1/characters/${id}`)
  );
  return Promise.all(promises);
}

// 3. WebSocket 연결 재사용
let globalStompClient = null;
function getStompClient() {
  if (!globalStompClient) {
    const socket = new SockJS('/ws-stomp');
    globalStompClient = Stomp.over(socket);
  }
  return globalStompClient;
}
```

### 서버 사이드 권장사항

| 항목 | 권장사항 | 이유 |
|------|----------|------|
| **페이징** | 기본 20개, 최대 100개 | 네트워크 효율성 |
| **캐싱** | Redis 활용 | 데이터베이스 부하 감소 |
| **인덱싱** | 자주 조회되는 필드 | 쿼리 성능 향상 |
| **압축** | gzip 응답 압축 | 네트워크 대역폭 절약 |

---

이 통합 레퍼런스 문서는 DungeonTalk의 모든 API를 한 곳에서 확인할 수 있도록 만들어졌습니다. 개발 시 빠른 참조용으로 활용하세요!