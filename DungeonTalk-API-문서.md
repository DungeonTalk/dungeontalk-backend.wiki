# DungeonTalk Backend API 문서

## 서버 정보
- **Base URL**: `http://localhost:8080`
- **API Version**: v1
- **Swagger UI**: `http://localhost:8080/swagger-ui/index.html`

## API 도메인별 문서

## v1/aichat

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
POST | /v1/aichat/rooms | AI 게임방 생성 | AiGameRoomController.java
GET | /v1/aichat/rooms/available | 입장 가능한 AI 게임방 목록 조회 | AiGameRoomController.java
GET | /v1/aichat/rooms/by-game/{gameId} | 게임 ID로 AI 게임방 조회 | AiGameRoomController.java
POST | /v1/aichat/rooms/join | AI 게임방 참여 | AiGameRoomController.java
GET | /v1/aichat/rooms/my-rooms | 사용자 참여 게임방 목록 조회 | AiGameRoomController.java
GET | /v1/aichat/rooms/{roomId} | AI 게임방 정보 조회 (🔧 기존: “게임 ID로…” ) | AiGameRoomController.java
POST | /v1/aichat/rooms/{roomId}/end | 게임 종료 | AiGameRoomController.java
POST | /v1/aichat/rooms/{roomId}/leave | AI 게임방 퇴장 | AiGameRoomController.java
GET | /v1/aichat/rooms/{roomId}/messages | 게임방 메시지 히스토리 조회 | AiGameRoomController.java
POST | /v1/aichat/rooms/{roomId}/pause | 게임 일시정지 | AiGameRoomController.java
POST | /v1/aichat/rooms/{roomId}/resume | 게임 재개 (🔧 기존: “게임 종료”) | AiGameRoomController.java
POST | /v1/aichat/rooms/{roomId}/start | 게임 세션 시작 (🔧 기존: “게임 일시정지”) | AiGameRoomController.java
GET | /v1/aichat/rooms/{roomId}/status | 게임 상태 확인 | AiGameRoomController.java
GET | /v1/aichat/rooms/{roomId}/turns/{turnNumber}/messages | 특정 턴 메시지 조회 | AiGameRoomController.java


## v1/characters

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
GET | /v1/characters | 멤버의 캐릭터 기본 정보 조회 (페이지/목록) | GameCharacterController.java
POST | /v1/characters | 캐릭터 생성 (레벨1/기본 스탯 초기화) | GameCharacterController.java
GET | /v1/characters/basic/{id} | 캐릭터 기본 정보 조회 (계산 스탯 제외) | GameCharacterController.java
GET | /v1/characters/exists | 캐릭터 존재 여부 확인 | GameCharacterController.java
POST | /v1/characters/game/result | 게임 결과 처리 (클리어/실패에 따른 경험치 부여) | GameCharacterController.java
GET | /v1/characters/races | 종족 목록 조회 | GameCharacterController.java
GET | /v1/characters/{id} | 캐릭터 상세 정보 조회 | GameCharacterController.java
POST | /v1/characters/{id}/experience | 캐릭터 경험치 추가 | GameCharacterController.java


## v1/chat

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
GET | /v1/chat/room | 채팅방 전체 조회 (🔧 기존: “채팅방 입장”) | ChatRoomController.java
POST | /v1/chat/room | 채팅방 생성 | ChatRoomController.java
GET | /v1/chat/room/{roomId} | 채팅방 단일 조회 | ChatRoomController.java
POST | /v1/chat/room/{roomId}/join/{memberId} | 채팅방 입장 | ChatRoomController.java
DELETE | /v1/chat/room/{roomId}/leave/{memberId} | 채팅방 퇴장 (🔧 기존: “메시지 전송”) | ChatRoomController.java
POST | /v1/chat/room/{roomId}/message | 메시지 전송 | ChatRoomController.java
GET | /v1/chat/room/{roomId}/messages | 메시지 목록 조회 | ChatRoomController.java

## v1/chat/members

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
POST | /v1/chat/members/{roomId}/join/{memberId} | 멤버 입장 | ChatRoomMemberController.java
POST | /v1/chat/members/{roomId}/leave/{memberId} | 멤버 퇴장 | ChatRoomMemberController.java
GET | /v1/chat/members/{roomId}/online | 온라인 멤버 조회 | ChatRoomMemberController.java
GET | /v1/chat/members/{roomId}/online | 온라인 멤버 조회 (중복 엔드포인트) | ChatRoomMemberController.java

## v1/match

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
DELETE | /v1/match/cancel | 매칭 취소 | MatchingController.java
POST | /v1/match/join | 매칭 큐 참가 | MatchingController.java
POST | /v1/match/process/{worldType} | 수동 매칭 처리 | MatchingController.java
DELETE | /v1/match/queue/clear | 큐 초기화 | MatchingController.java
GET | /v1/match/queue/stats | 큐 현황 조회 (🔧 기존: “큐 초기화”) | MatchingController.java
GET | /v1/match/status/{memberId} | 매칭 상태 조회 | MatchingController.java

## v1/member

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
POST | /v1/member/register | 회원가입 (🔧 기존: “내 정보 조회”) | MemberController.java
GET | /v1/member/status/me | 내 정보 조회 | MemberController.java


## v1/rooms

<html><head></head><body>
메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
POST | /v1/rooms | 룸 생성 (🔧 기존: “룸 정보 조회”) | UnifiedRoomController.java
POST | /v1/rooms/ai/{roomId}/ai/generate | AI 응답 생성 요청 | UnifiedRoomController.java
POST | /v1/rooms/ai/{roomId}/start | AI 게임 세션 시작 | UnifiedRoomController.java
GET | /v1/rooms/available | 입장 가능한 룸 목록 조회 (🔧 기존: “룸 참여”) | UnifiedRoomController.java
GET | /v1/rooms/factory/status | 팩토리 상태 조회 (🔧 기존: “AI 게임 세션 시작”) | UnifiedRoomController.java
GET | /v1/rooms/user/{memberId} | 사용자 참여 룸 목록 조회 (🔧 기존: “룸 삭제”) | UnifiedRoomController.java
— | /v1/rooms/v1/rooms | (중복/오타로 보임 — 실제 코드엔 없음) | UnifiedRoomController.java
DELETE | /v1/rooms/{roomType}/{roomId} | 룸 삭제 (🔧 기존: “팩토리 상태 조회”) | UnifiedRoomController.java
GET | /v1/rooms/{roomType}/{roomId} | 룸 정보 조회 | UnifiedRoomController.java
POST | /v1/rooms/{roomType}/{roomId}/join | 룸 참여 | UnifiedRoomController.java
POST | /v1/rooms/{roomType}/{roomId}/leave | 룸 퇴장 | UnifiedRoomController.java


## v1/stat

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
GET | /v1/stat/{characterId}/calculated | 캐릭터 계산된 스탯 조회 | StatController.java


## v1/valkey

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
GET | /v1/valkey/session/all | 세션 전체(키→값) 조회 | ValkeyController.java
GET | /v1/valkey/session/keys | 세션 키 목록 조회 | ValkeyController.java
GET | /v1/valkey/session/test/save | 세션 테스트 값 저장 (코드에 따라 존재 여부 확인 필요) | ValkeyController.java

## v1/world-types

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
GET | /v1/world-types | 활성화된 세계관 목록 조회 | WorldTypeController.java
GET | /v1/world-types/admin | 모든 세계관 조회 (관리자) | WorldTypeController.java
POST | /v1/world-types/admin | 세계관 생성 (관리자) | WorldTypeController.java
DELETE | /v1/world-types/admin/{id} | 세계관 삭제 (관리자) | WorldTypeController.java
PUT | /v1/world-types/admin/{id} | 세계관 수정 (관리자) | WorldTypeController.java
PATCH | /v1/world-types/admin/{id}/toggle | 세계관 활성/비활성 토글 (관리자) | WorldTypeController.java
GET | /v1/world-types/code/{code} | 코드로 세계관 조회 | WorldTypeController.java
GET | /v1/world-types/{id} | 특정 세계관 조회 | WorldTypeController.java

## v1/worlds

메서드 | 경로 | 요약 | 컨트롤러
-- | -- | -- | --
GET | /v1/worlds | 모든 월드 조회 | WorldController.java


## 빠른 시작 가이드

### 1. 회원가입 및 로그인
```bash
# 회원가입
curl -X POST "http://localhost:8080/v1/member/register" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "testuser",
    "password": "password123",
    "nickname": "게임러"
  }'

# 로그인
curl -X POST "http://localhost:8080/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "testuser",
    "password": "password123"
  }'
```

<br/>

### 2. 캐릭터 생성
```bash
curl -X POST "http://localhost:8080/v1/characters" \
  -H "Content-Type: application/json" \
  -d '{
    "memberId": "member-uuid-123",
    "name": "용감한전사",
    "race": "HUMAN"
  }'
```

<br/>

### 3. 게임 매칭 참가
```bash
curl -X POST "http://localhost:8080/v1/match/join" \
  -H "Content-Type: application/json" \
  -d '{
    "memberId": "member-uuid-123",
    "worldTypeCode": "FANTASY"
  }'
```

<br/>

### 4. AI 게임방 생성
```bash
curl -X POST "http://localhost:8080/v1/aichat/rooms" \
  -H "Content-Type: application/json" \
  -d '{
    "gameId": "game-uuid-123",
    "creatorId": "member-uuid-123",
    "worldType": "FANTASY",
    "title": "던전 탐험기",
    "maxParticipants": 3
  }'
```

<br/>

## HTTP 상태 코드

| 코드 | 설명 |
|------|------|
| 200 | 성공 |
| 201 | 생성 성공 |
| 400 | 잘못된 요청 |
| 401 | 인증 실패 |
| 403 | 권한 없음 |
| 404 | 리소스 없음 |
| 409 | 충돌 (중복 등) |
| 500 | 서버 내부 오류 |

<br/>

## 개발자 도구

### Swagger UI
- URL: `http://localhost:8080/swagger-ui/index.html`
- 모든 API를 브라우저에서 테스트 가능
- 실시간 API 문서 제공

### 관리자 도구
- 매칭 큐 수동 처리: `POST /v1/match/process/{worldType}`
- 큐 초기화: `DELETE /v1/match/queue/clear`
- 월드 타입 관리: `/v1/world-types/admin/**`

