# DungeonTalk Backend API 문서

## 서버 정보
- **Base URL**: `http://localhost:8080`
- **API Version**: v1
- **Swagger UI**: `http://localhost:8080/swagger-ui/index.html`

## API 도메인별 문서

### 🔐 인증 및 회원 관리
- [**인증 API**](./auth.md) - 로그인, 로그아웃, 토큰 관리
- [**회원 관리 API**](./member.md) - 회원가입, 회원 정보 조회

### 👤 캐릭터 시스템
- [**게임 캐릭터 API**](./character.md) - 캐릭터 생성, 조회, 경험치 관리
- [**스탯 API**](./stats.md) - 캐릭터 스탯 계산 및 조회

### 🏠 룸 관리
- [**채팅 API**](./chat.md) - 플레이어 채팅방 관리
- [**AI 게임방 API**](./ai-game.md) - AI와 함께하는 게임룸
- [**통합 룸 관리 API**](./room-management.md) - 모든 룸 타입 통합 관리

### 🎮 게임 시스템
- [**게임 매칭 API**](./matching.md) - 플레이어 매칭 시스템
- [**월드 API**](./world.md) - 게임 세계관 및 월드 관리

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

