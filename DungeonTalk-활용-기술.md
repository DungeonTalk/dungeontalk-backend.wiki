# DungeonTalk에서 활용한 기술

> DungeonTalk은 **실시간 TRPG 협업 플랫폼**으로, 안정적인 통신과 데이터 일관성을 위해 다양한 기술을 조합했습니다.  

<br/>

## WebSocket + STOMP 기반 실시간 채팅 기능 설계 및 구현

<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/5308ae9a-60f9-4cc4-a4af-b28e222c1bc4" />

<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/2a1ee562-ec8c-422e-be78-b3a8310fa6ec" />

<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/cd532e61-79ed-4fec-994c-05298ebb4396" />

- 채팅방에 접속한 사용자가 대화할 수 있도록 WebSocket + STOMP 기반 채팅 기능을 구현했습니다. 
- 사용자의 닉네임은 PostgreSQL에서 조회하고, 채팅 메시지는 MongoDB에 저장하며, Redis(Valkey) Pub/Sub을 통해 멀티 서버 간 실시간 동기화를 지원했습니다.
- Client가 메시지를 전송하면 Spring Boot 서버가 PostgreSQL에서 사용자 정보(닉네임) 조회
- 메시지를 MongoDB의 “chat_message” 컬렉션에 저장 후 완료 응답 반환
- 저장된 메시지를 Valkey Pub/Sub으로 전달하여 멀티 서버 간 동기화 수행
- WebSocket을 통해 채팅방에 접속한 모든 클라이언트에게 브로드캐스트 전송

<br/>

## 보안 강화: WebSocket Handshake 단계 JWT 인증 적용 

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/c199cf8a-a842-4548-befb-c9a8fe13a44e" />

Handshake 단계에서 **JWT를 검증**하고, **블랙리스트 토큰을 차단**, **세션 종료(비정상 포함) 시 방 상태를 멱등적으로 정리**하여 보안성과 일관성을 확보.

### 배경 / 문제 (Situation)
- 익명·위조·만료 토큰으로 **비정상 접속** 시도가 가능.
- 네트워크 단절 등 **예기치 않은 종료** 시 채팅방 인원/상태가 꼬일 위험.

### 목표 (Task)
- WebSocket **Handshake 단계에서 인증을 확정**하고,  
- 종료 이벤트에서 **방 상태를 일관되게 정리**하는 흐름 확립.

---

## 설계 개요 (Action – 흐름)
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Boot
    participant CRS as ChatRoomService

    C->>S: CONNECT (JWT, roomId)
    S->>S: JWT 서명/만료 검증 + 블랙리스트 확인
    alt 유효
        S-->>C: CONNECTED
        Note over S: sessionAttr에 memberId, roomId 저장
    else 무효/누락/위조
        S-->>C: ERROR(400/401) 후 연결 거부
    end

    C-->>S: DISCONNECT/네트워크 끊김
    S->>CRS: leaveRoom(roomId, memberId) (멱등)
```
---

## 구현 (Action – 상세)

### 1) Handshake 인증: `JwtHandshakeInterceptor`
- **토큰/roomId 추출**: `query` → 없으면 `Authorization: Bearer` 헤더에서 추출
- **검증**: `jwtProvider.validateToken(token)`으로 **서명·만료 검증**
- **블랙리스트 차단**: `jwtRedisService.isTokenBlacklisted(token)`이 **true면 거부**
- **식별자 저장**: `memberId`를 추출하여 `session attributes`에 `memberId`, `roomId` 저장  
  → 이후 구독/전송/종료 핸들러에서 **일관된 사용자 식별**
- **보안 로그**: 토큰 **마스킹** 로깅(앞/뒤 4자만 노출)

```
핵심 로직 발췌 (요지)
1) token, roomId 추출 → 누락 시 400
2) validateToken 실패 시 401
3) isTokenBlacklisted == true ⇒ 401
4) claims에서 memberId 추출, session attributes 저장
```

### 2) 비정상 종료 대응: `WebSocketDisconnectHandler`
- `SessionDisconnectEvent`에서 **`memberId`/`roomId` 조회**
- `chatRoomService.leaveRoom(roomId, memberId)` **멱등 호출**  
  → 중복 호출 방지용 `leaveHandled` 플래그로 **재처리 차단**
- ‘matching’ 가짜 채널은 **무시 처리**로 불필요한 예외 로그 제거
- 예외별 **로그 레벨 분리**:  
  `ROOM_NOT_FOUND=debug`, `CAPACITY_EXCEEDED=warn`, 기타=error

### 예외 / 응답 정책
- **400 (Bad Request)**: 필수 파라미터 누락(`token`/`roomId`)
- **401 (Unauthorized)**: 토큰 검증 실패(서명/만료) 또는 **블랙리스트 토큰**
- **감사 로그**: 실패 사유·세션 정보(식별자 마스킹) 기록

### 검증(Validation) 시나리오
- **정상 접속**: 유효 JWT + 올바른 `roomId` → `CONNECTED`, 이후 `/sub`/`/pub` 정상 동작
- **만료/위조/블랙리스트 토큰**: Handshake 단계에서 **즉시 거부(401)**, 연결 성립 안 됨
- **네트워크 단절/탭 종료**: `SessionDisconnectEvent`로 **멱등 퇴장 처리** 확인(중복 없음)

> 토큰 전달 방안: `wss://<host>/ws-chat?token=<JWT>&roomId=<RID>`  
> 또는 `Authorization: Bearer <JWT>` 헤더(Handshake 요청 시)


### 결과 (Result)
- **비정상 접속(위조·만료·누락·블랙리스트) 즉시 차단**, 인증 우회 재현 없음(테스트 세션 기준)
- **비정상 종료에도 방 인원/상태가 정상 정리**(멱등 처리·중복 퇴장 방지·노이즈 로그 감소)
- **서버를 여러 대로 늘려도** 동일 정책으로 접속 제어·메시지 동기화 정상 동작(운영 테스트로 확인)

### 향후 개선(선택)
- `configureClientInbound/OutboundChannel`에 **ThreadPoolTaskExecutor** 적용(코어/최대 스레드·큐 튜닝)으로 버스트 트래픽 대응력 강화
- 실패 지표(401/400, DISCONNECT 원인) **메트릭화** 및 알림 룰 추가

<br/>

## WebSocket 연결 안정성을 위해 Heartbeat 도입하여 지속적인 세션 상태 검증

<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/2ea562bd-e9e0-4cbe-93ad-be5d6b2ee2b7" />

<img width="604" height="176" alt="image" src="https://github.com/user-attachments/assets/0ff00362-8287-482a-8d4b-c526a07f5f01" />

<img width="458" height="192" alt="image" src="https://github.com/user-attachments/assets/081aa38d-36df-45c7-b109-d684fb1803ab" />

- 실시간 채팅 서비스의 특성상 클라이언트 간의 연결 유지를 위해 채팅방 정원 관리, STOMP Heartbeat 적용, 세션 유지 로직을 종합적으로 구현하였습니다.
- 채팅방 정원 관리
  - Valkey를 활용해 채팅방별 접속자 수를 관리하고, 최대 인원 초과 시 추가 접속을 차단
  - chat:room:{id}:users, chat:room:{id}:nicks 키 구조로 실시간 인원 추적
  - 입장/퇴장 이벤트 발생 시 Pub/Sub 으로 브로드캐스트하여 모든 클라이언트에 즉시 반영
- Heartbeat 기반 세션 검증
  - STOMP Heartbeat를 적용하여 서버와 클라이언트 간 주기적인 ping/pong 신호 교환
  - 세션이 끊어진 경우 혹은 비정상적인 종료를 조기에 감지
  - 게임 제한 시간 내에 연결이 끊어지지 않도록 하기 위한 안정적인 연결 보장


## 동작 개요 (Mermaid)
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Boot (STOMP Broker)
    participant R as Valkey/Redis
    participant CRS as ChatRoomService

    C->>S: CONNECT (roomId, JWT)
    S-->>C: CONNECTED (Heartbeat 30s/30s 시작)

    Note over S,R: 입장 시<br/>R.SADD chat:room:{id}:users/nicks<br/>→ Pub/Sub로 접속자 수 브로드캐스트

    loop every 30s
        S->>C: ping
        C->>S: pong
    end

    alt ping/pong 누락·네트워크 단절
        S-->>C: 세션 종료 감지
        S->>CRS: leaveRoom(roomId, memberId) (멱등)
        S->>R: SREM users/nicks → Pub/Sub 브로드캐스트
    else 정상
        Note over C,S: 세션 유지, 메시지 송수신 안정
    end
```
---

### 요약

| 구&#x2060;분&#x2060; | 내&#x2060;용&#x2060; |
|---|---|
| **문제** | 장시간 사용·네트워크 품질 변동으로 **간헐적 끊김** 발생 가능, 끊긴 사용자가 방에 남는 **유령 세션** 및 **인원 카운트 불일치** 위험. |
| **과제** | 끊김을 **빠르게 감지**하고 **세션·인원 상태를 일관되게 유지**하여 **세션 유지율**을 높일 것. |
| **행동** | **1) 연결 상태를 주기적으로 확인**: STOMP **Heartbeat 30s/30s** 적용(서버↔클라이언트 ping/pong).<br>**2) Heartbeat 전용 실행 스레드로 안정화**: `ThreadPoolTaskScheduler`(poolSize=2, cancel 시 회수, 프리픽스 지정)로 Heartbeat만 전담 처리.<br>**3) 느린 네트워크 대비**: 전송 채널 설정을 조정(`sendTimeLimit=20s`, `sendBufferSizeLimit=512KB`, `messageSizeLimit=128KB`)해 일시적 지연·버스트 전송을 흡수.<br>**4) 접속자/정원은 Redis로 실시간 관리**: `chat:room:{id}:users`, `...:nicks`에 입·퇴장 반영하고 **Pub/Sub**으로 모든 클라이언트에 즉시 브로드캐스트. **정원 초과는 차단**.<br>**5) 끊김 시 자동 정리**: Heartbeat 미응답·네트워크 단절을 감지하면 `SessionDisconnectEvent`에서 `leaveRoom(roomId, memberId)`를 **멱등 호출**하고, `leaveHandled` 플래그로 **중복 처리 방지**. |
| **결과** | 테스트 세션에서 **유령 세션 재현 없음**. 방 인원/닉네임이 **클라이언트 표시와 항상 일치**. 끊김이 발생해도 **빠르게 감지·정리**되어 게임 진행 중 **세션 안정성** 향상. 수평 확장(서버 여러 대) 환경에서도 동일 정책으로 **입·퇴장 이벤트가 일관 브로드캐스트**됨(Valkey Pub/Sub 확인). |

### 참고 소스
- `global.config.WebSocketConfig` — Heartbeat(30s/30s), 전송 채널 파라미터 설정
- `global.config.StompTaskSchedulerConfig` — `ThreadPoolTaskScheduler`(poolSize=2, removeOnCancelPolicy=true)
- `global.websocket.WebSocketDisconnectHandler` — 끊김 시 `leaveRoom()` 멱등 처리, 중복 처리 방지 플래그
- `domain.chat.service.ChatRoomService` — 방 입·퇴장 처리
- `Redis` 키: `chat:room:{id}:users`, `chat:room:{id}:nicks` (접속자·닉네임 실시간 관리), Pub/Sub 채널로 브로드캐스트

<br/>

## 채팅방 비속어 필터링
<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/09ebe3c1-7294-47f6-a6a2-02c3ebcc68a3" />

- 사용자들이 건전한 게임 환경에서 즐겁게 소통하며 게임을 즐길 수 있도록 비속어 필터링 정책을 도입하여 필터링 모듈을 구현하였습니다.
- `Profanity Filter Mode`(비속어 필터링 모드)를 3단계(`BLOCK`, `FILTER`, `WARNING`)로 분리하여  정책별로 대응
  - `BLOCK`: 욕설 포함 메시지 차단 (null 반환 -> 전달 안 됨)
  - `FILTER`: 욕설 단어만 필터링하여 치환 후 메시지 전달
  - `WARNING`: 원본 메시지 전달하되 경고 로그 기록

<br/>


## 시간 표준화 위한 Instant 클래스 적용


<img width="1000" height="350" alt="image" src="https://github.com/user-attachments/assets/5fe6f39c-9a40-428c-85a8-b10607f47496" />

<img width="1000" height="350" alt="image" src="https://github.com/user-attachments/assets/29feec05-3b5a-4ee1-b22c-a55862768d6d" />

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/737661e5-85b9-4239-a6ff-a0e849a5ee5c" />


- 확장성을 고려하여 멀티 서버 및 글로벌 환경에서 발생하는 시간 불일치 문제를 해결하기 위해 Instant 기반의 UTC 표준 시간을 전 서비스에 도입하였습니다. 
- 메시지 생성, DB 저장, 로그 기록에 일관성 있게 적용하여 시간 데이터의 무결성을 확보하였으며 클라이언트 쪽에선 지역 시간대로 변환할 수 있도록 설계하였습니다. 
- 이를 통해 장애 분석과 로그 추적의 정확도를 높였으며, 글로벌 서비스 확장 시에도 안정적인 시간 관리가 가능하도록 하였습니다.
- Java의 Instant 타입을 JSON으로 직렬화할 때, 기본 UTC 대신 한국 표준시(KST, Asia/Seoul 시간대) 기준의 사용자가 읽기 좋은 yyyy-MM-dd HH:mm:ss 형식 문자열로 변환해 반환하는 기능 구현
- 실제 저장은 Instant 형식에 따라 UTC 타임으로 저장되지만 조회 시에는 다음과 같이 저장됩니다.

<br/>

## UUID v7 기반의 ID 설계 및 적용

<img width="750" height="550" alt="image" src="https://github.com/user-attachments/assets/40a3f78d-6c5f-4ee2-8575-81d12fdf60fd" />

- 대규모 메시지 및 로그 데이터에서 발생할 수 있는 정렬 및 성능 문제 해결을 위해 UUID v7 기반의 ID 체계를 도입하였습니다.
- uuid-creator 라이브러리를 활용하여 UUID v7 자동 생성 유틸리티(UuidV7Creator) 구현하였습니다.
- BaseEntity에 @PrePersist 메서드를 두어 엔티티 저장 시 ID 자동 생성하도록 구성하였습니다.
- ID 타입은 String으로 관리, Instant 기반 createdAt, updatedAt과 함께 저장 => 시간 정보와 ID를 일관성 있게 유지

---

### 성과

- ID 생성 시점이 시간 순서대로 정렬되기 때문에 DB 인덱스 성능이 향상됨
- 대용량 데이터 삽입, 조회 시 성능 최적화 및 장애 대응 속도 개선
- 분산 환경에서도 충돌 없는 고유 ID 발급이 가능하여 확장성을 확보할 수 있음


<br/>

## RAG

- [RAG 완전 정복 가이드: 기초부터 실전 구현까지](https://github.com/DungeonTalk/dungeontalk-backend/wiki/RAG-%EC%99%84%EC%A0%84-%EC%A0%95%EB%B3%B5-%EA%B0%80%EC%9D%B4%EB%93%9C:-%EA%B8%B0%EC%B4%88%EB%B6%80%ED%84%B0-%EC%8B%A4%EC%A0%84-%EA%B5%AC%ED%98%84%EA%B9%8C%EC%A7%80)
- [RAG 시스템 비용 비교](https://github.com/DungeonTalk/dungeontalk-backend/wiki/RAG-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%B9%84%EC%9A%A9-%EB%B9%84%EA%B5%90)
- [RAG 서비스 트러블슈팅](https://github.com/DungeonTalk/dungeontalk-backend/wiki/RAG-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)

<br/>

## 게임방 입장 대기열

- [매칭 시스템에서 스레드 풀이 필요한 진짜 이유](https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%A7%A4%EC%B9%AD-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%97%90%EC%84%9C-%EC%8A%A4%EB%A0%88%EB%93%9C-%ED%92%80%EC%9D%B4-%ED%95%84%EC%9A%94%ED%95%9C-%EC%A7%84%EC%A7%9C-%EC%9D%B4%EC%9C%A0)
- [랜덤 매칭 시스템 설계 문서](https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%9E%9C%EB%8D%A4-%EB%A7%A4%EC%B9%AD-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C)

<br/>

## 비동기 처리 & 스케줄링 시스템

- [비동기 처리 & 스케줄링 시스템](https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-&-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81-%EC%8B%9C%EC%8A%A4%ED%85%9C)


<br/>


## 서버 분할 관리


<br/>


## Session 서버 장애 자동 대응 시스템 구축


<br/>


## 그 외

- [레디스 캐싱](https://github.com/DungeonTalk/dungeontalk-backend/wiki/%F0%9F%97%84%EF%B8%8F-Redis-%EC%BA%90%EC%8B%B1-%EA%B0%80%EC%9D%B4%EB%93%9C)



























