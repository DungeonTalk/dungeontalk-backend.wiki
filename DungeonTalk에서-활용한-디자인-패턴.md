# DungeonTalk 백엔드에 숨어있는 8가지 디자인 패턴: 실전 코드로 읽는 적용 사례

> 기술 스택: Spring Boot, MongoDB, PostgreSQL, Redis/Valkey, STOMP(WebSocket)  

실무 백엔드에서는 “패턴을 의식적으로 쓰기”보다 “문제를 풀다 보니 패턴이 나오기”가 더 흔합니다. DungeonTalk 코드도 그랬습니다. 아래는 리포지토리 전반을 분석하며 확인한 **8가지 디자인 패턴**과 **왜 그렇게 설계했는지**, **어떤 코드에서 드러나는지**, **실무 팁**까지 정리한 내용입니다.

---

## 1) Factory (생성) — 룸 타입별 서비스 디스패치

**왜 썼나?**  
AI 게임방과 일반 채팅방처럼 *동일 인터페이스*를 공유하지만 *행동이 다른* 구현체를 방 타입에 따라 선택해야 합니다. if-else/switch로 분기하면 결합도가 높아지고, 신규 타입을 추가할 때 수정 범위가 넓어집니다.

**어디에 있나?**  
- `domain/room/service/RoomServiceFactory.java`  
- `domain/matching/factory/MatchingRoomFactory.java`  

**핵심 코드**
```java
@Component
@RequiredArgsConstructor
@Slf4j
public class RoomServiceFactory {
    private final Map<RoomType, RoomService> serviceMap;
    public RoomService getService(RoomType type) {
        RoomService svc = serviceMap.get(type);
        if (svc == null) {
            throw new IllegalArgumentException("지원하지 않는 타입");
        }
        return svc;
    }
}
```

**실무 팁**  
- 새 방 타입 추가 시 **Factory만 알면** 됩니다(개방-폐쇄 원칙에 유리).  
- 테스트는 “타입 → 구현체” 매핑만 검증하면 핵심 리스크를 줄일 수 있습니다.

---

## 2) Adapter (구조) — 서로 다른 인터페이스 연결

**왜 썼나?**  
“통합된 채팅방/메시지 모델(Room/Message)”과 “AI 전용 모델”의 타입/필드가 서로 다릅니다.

**어디에 있나?**  
- `domain/aichat/service/AiGameRoomServiceAdapter.java`  

**핵심 포인트**  
- 컨트롤러/서비스는 **통합 인터페이스만** 의존하고, 어댑터가 AI 도메인으로 번역해줍니다.

**실무 팁**  
- 어댑터의 책임은 “**변환**”에만 집중시키세요. 로직이 섞이면 유지보수성이 떨어집니다.

---

## 3) Facade (구조) — 복잡한 서브시스템 감추기

**왜 썼나?**  
웹소켓(STOMP) 레이어에서 **AI/채팅/매칭/상태 전환** 등 여러 서브 시스템을 건드리게 되는데 컨트롤러가 모든 세부 구현에 의존하면 난잡해집니다.

**어디에 있나?**  
- `domain/room/service/UnifiedRoomService.java`  
- `domain/room/service/UnifiedStompService.java`  
- `domain/room/controller/UnifiedStompController.java`  

**핵심 아이디어**  
- 컨트롤러 → **Facade 서비스**(Unified*) → 내부에서 Factory/Adapter/개별 도메인 서비스 호출  
- 외부에서는 “하나의 간단한 API”처럼 보이게 함.

---

## 4) Observer / Pub-Sub (행동) — 이벤트 기반 확장

**왜 썼나?**  
메시지 전송 후 **AI 응답 트리거**, **입장/퇴장 브로드캐스트**, **비동기 처리** 등은 느슨한 결합이 좋습니다.

**어디에 있나?**  
- Spring Event 기반: `AiGameMessageService` → `AiGameFlowService`  
- Redis Pub/Sub: `global/redis/RedisPublisher.java`, `RedisSubscriber.java`

**효과**  
- 전송 → 이벤트 → 후속 처리(로그/알림/AI 호출)를 **느슨하게 연결**  
- 로컬(스프링 이벤트)과 분산(Redis 채널)을 **혼합**해 확장성 확보

---

## 5) State (행동) — AI 게임의 단계/상태 전이

**왜 썼나?**  
AI 게임에는 **상태(ACTIVE, FINISHED …)** 와 **페이즈(TURN_INPUT, TURN_PROCESSING …)** 가 있습니다.

**어디에 있나?**  
- `domain/aichat/common/AiGameStatus.java`  
- `domain/aichat/common/AiGamePhase.java`  
- `domain/aichat/service/AiGameStateService.java`  

---

## 6) Chain of Responsibility / Filter & Interceptor — 요청 가공 파이프라인

**왜 썼나?**  
보안/인증/JWT/블랙리스트/세션 검증/욕설 필터링 등은 **요청마다 공통으로 적용**되어야 합니다.

**어디에 있나?**  
- `global/security/JwtAuthenticationFilter.java`  
- `global/websocket/JwtHandshakeInterceptor.java`  
- `global/filter/ProfanityFilterService.java`

---

## 7) Repository & DTO (아키텍처 패턴) — 데이터 접근과 전송 모델 분리

**왜 썼나?**  
MongoDB(채팅/게임룸/메시지) + RDB(회원 등) + Redis(세션/실시간) 조합에서 **영속 모델과 API 모델 분리**는 필수입니다.

**어디에 있나?**  
- Repository: `domain/aichat/repository/*`  
- DTO: `domain/**/dto/**`

---

## 8) Builder (생성) — DTO/응답 조립 안정화

**왜 썼나?**  
메시지/방 응답은 필드가 많고, 선택/기본값/가독성 이슈가 있습니다.

**어디에 있나?**  
- `@Builder` 사용: `domain/aichat/dto/response/AiGameRoomResponse.java`

---

## (보너스) Template Method 스타일 유틸

**어디에 있나?**  
- `domain/aichat/util/AiChatErrorHandler.java`  

**역할**  
- `executeWithLogging(...)`, `executeWithStateTransition(...)` 등 **템플릿 메서드 스타일**로 공통 흐름을 캡슐화하고, 람다로 **가변 처리**를 주입.

---

## 한 사이클: “메시지 → AI 응답”

1. 웹소켓 메시지 수신 — Facade  
2. 욕설 필터 & 인증 — Chain of Responsibility(책임-연쇄 패턴)  
3. 메시지 저장 & 브로드캐스트 — Repository + Pub-Sub  
4. AI 응답 트리거 — Event Observer  
5. 상태 전이 — State  
6. 응답 조립 — Builder  
7. 통합 ↔ AI 모델 변환 — Adapter

---

## 블로그용 한 줄 요약

> DungeonTalk 백엔드는 **Factory/Adapter/Facade/Observer/State/Chain/Repository/Builder** 조합으로 확장성 있는 실시간 대화 시스템을 구현한다.
