# DungeonTalk Backend API 문서

## 개요
DungeonTalk는 AI와 함께하는 텍스트 기반 RPG 게임 플랫폼입니다. 이 API 문서는 백엔드 서비스의 모든 엔드포인트와 사용법을 제공합니다.

## 서버 정보
- **Base URL**: `http://13.125.254.130`
- **API Version**: v1
- **Swagger UI**: `http://13.125.254.130/swagger-ui/index.html`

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
curl -X POST "http://13.125.254.130/v1/member/register" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "testuser",
    "password": "password123",
    "nickname": "게임러"
  }'

# 로그인
curl -X POST "http://13.125.254.130/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "testuser",
    "password": "password123"
  }'
```

### 2. 캐릭터 생성
```bash
curl -X POST "http://13.125.254.130/v1/characters" \
  -H "Content-Type: application/json" \
  -d '{
    "memberId": "member-uuid-123",
    "name": "용감한전사",
    "race": "HUMAN"
  }'
```

### 3. 게임 매칭 참가
```bash
curl -X POST "http://13.125.254.130/v1/match/join" \
  -H "Content-Type: application/json" \
  -d '{
    "memberId": "member-uuid-123",
    "worldTypeCode": "FANTASY"
  }'
```

### 4. AI 게임방 생성
```bash
curl -X POST "http://13.125.254.130/v1/aichat/rooms" \
  -H "Content-Type: application/json" \
  -d '{
    "gameId": "game-uuid-123",
    "creatorId": "member-uuid-123",
    "worldType": "FANTASY",
    "title": "던전 탐험기",
    "maxParticipants": 4
  }'
```

## 공통 응답 형식

### 성공 응답
```json
{
  "resultCode": "200",
  "msg": "성공 메시지",
  "data": {
    // 응답 데이터
  }
}
```

### 에러 응답
```json
{
  "resultCode": "400",
  "msg": "에러 메시지",
  "data": null
}
```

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

## 인증 방식

### JWT 토큰
- API 요청 시 `Authorization: Bearer <ACCESS_TOKEN>` 헤더 사용
- 토큰은 로그인 시 발급됩니다
- 토큰 만료 시 refresh token으로 재발급 가능

### 쿠키 기반 인증
- 서버사이드 렌더링에서 사용
- 로그인 시 자동으로 쿠키에 토큰 저장

## WebSocket 연결

실시간 기능을 위해 STOMP over WebSocket을 지원합니다.

### 연결 엔드포인트
```
ws://13.125.254.130/ws-stomp
```

### 주요 구독 토픽
- `/topic/chat/room/{roomId}` - 채팅방 메시지
- `/topic/ai-game/{roomId}` - AI 게임 업데이트
- `/topic/matching/{memberId}` - 매칭 상태 변경

## 게임 세계관

### 지원하는 월드 타입
- **FANTASY** - 판타지 (마법, 드래곤, 던전)
- **CYBERPUNK** - 사이버펑크 (하이테크, 해킹)
- **HORROR** - 호러 (공포, 생존)
- **MEDIEVAL** - 중세 (기사, 성, 정치)
- **MODERN** - 현대 (현실적 설정)

### 캐릭터 종족
- **HUMAN** - 인간 (균형잡힌 능력)
- **ELF** - 엘프 (마법 특화)
- **DWARF** - 드워프 (물리 공격 특화)
- **ORC** - 오크 (전투 특화)
- **HALFLING** - 하플링 (민첩성 특화)

## 개발자 도구

### Swagger UI
- URL: `http://13.125.254.130/swagger-ui/index.html`
- 모든 API를 브라우저에서 테스트 가능
- 실시간 API 문서 제공

### 관리자 도구
- 매칭 큐 수동 처리: `POST /v1/match/process/{worldType}`
- 큐 초기화: `DELETE /v1/match/queue/clear`
- 월드 타입 관리: `/v1/world-types/admin/**`

## 제한사항 및 주의사항

### Rate Limiting
- 일반 API: 분당 100회 요청
- 채팅 메시지: 초당 10회 요청
- 매칭 참가: 분당 5회 요청

### 데이터 제한
- 채팅 메시지 최대 길이: 500자
- 룸 제목 최대 길이: 50자
- 캐릭터 이름 최대 길이: 20자

### 보안
- 모든 API 호출 시 HTTPS 사용 권장
- 민감한 정보는 로그에 기록되지 않음
- 정기적인 토큰 갱신 권장

## 에러 처리 가이드

### 일반적인 에러 시나리오

#### 1. 인증 오류
```bash
# 토큰 만료 시 자동 갱신
if (response.resultCode === "401") {
  await refreshToken();
  // 원래 요청 재시도
}
```

#### 2. 네트워크 오류
```bash
# 재시도 로직 구현
for (let i = 0; i < 3; i++) {
  try {
    const result = await apiCall();
    return result;
  } catch (error) {
    if (i === 2) throw error;
    await sleep(1000 * Math.pow(2, i)); // 지수 백오프
  }
}
```

#### 3. 서버 점검
```json
{
  "resultCode": "503",
  "msg": "서버 점검 중입니다. 잠시 후 다시 시도해주세요.",
  "data": {
    "maintenanceEndTime": "2024-01-15T18:00:00Z"
  }
}
```

## 버전 관리

### API 버전
- 현재 버전: v1
- V2 API (일부 기능): 인증 기반 캐릭터 관리

### 호환성
- v1 API는 최소 6개월간 유지보장
- 주요 변경사항은 사전 공지
- 하위 호환성 유지 노력

## 지원 및 문의

### 기술 지원
- 이슈 리포트: GitHub Issues
- 개발자 커뮤니티: Discord
- 이메일: dev@dungeontalk.com

### API 변경 알림
- 공지사항: 웹사이트 및 이메일
- 변경 로그: GitHub Releases
- 개발자 뉴스레터 구독 가능

---

## 라이센스
이 API 문서는 DungeonTalk 프로젝트의 일부이며, MIT 라이센스 하에 배포됩니다.

## 업데이트 이력
- **2024-01-15**: 초기 API 문서 작성
- **2024-01-15**: 통합 룸 관리 API 추가
- **2024-01-15**: WebSocket 연동 가이드 추가