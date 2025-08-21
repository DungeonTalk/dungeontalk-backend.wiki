
## 📌 문제 상황

TRPG 채팅 서비스에서 특정 조건(예: 정원 초과, 잘못된 메시지 전송 등)에서 **사용자가 자동으로 채팅방에서 퇴장**되는 문제가 발생했다.

현상은 다음과 같다:

- 채팅방 정원이 초과된 경우, `ChatException` 발생.
- 클라이언트는 STOMP 세션이 **끊기면서 강제 퇴장** 처리됨.
- 사용자 입장에서는 **"갑자기 튕김"** 현상처럼 보이며, UX 저하가 발생.

<br/>

## 🕵️ 원인 분석

### 1. Spring STOMP 기본 동작

- Spring Messaging (STOMP)에서 `@MessageMapping` 메서드 실행 중 예외가 발생하면, 기본적으로 **STOMP ERROR Frame**을 전송한다.
- 이때 클라이언트는 보통 **세션 종료** 혹은 **구독 해제** 동작을 수행한다.
- 따라서 단순한 비즈니스 로직 예외(예: 정원 초과)조차 **치명적 오류**로 간주되어 연결이 끊어진다.

### 2. 예외 처리 부재

- 기존에는 `@MessageExceptionHandler`를 통한 STOMP 예외 처리 핸들러가 구현되어 있지 않았다.
- 따라서 모든 `ChatException`이 전파되면서 **STOMP ERROR Frame → 세션 종료**로 이어졌다.

<br/>

## ✅ 해결 방법

### 1. 소프트 에러 처리 전략

- **핵심 아이디어**: "비즈니스 로직 오류는 세션을 끊지 말고, 사용자 개별 큐로 전달하자."
- 즉, *에러는 전달하되, 연결은 유지*하는 방식.

### 2. 코드 개선

**(기존 문제 코드 예시)**

```java
@MessageMapping("/chat/send")
public void handleMessage(ChatMessageSendRequestDto dto) {
    // 예외 발생 시 그대로 전파 → 세션 종료
    chatMessageService.processMessage(dto);
}
```

**(개선된 코드)**

```java
@Slf4j
@Controller
@RequiredArgsConstructor
public class ChatStompController {

    private final ChatMessageService chatMessageService;
    private final ObjectMapper objectMapper;

    @MessageMapping("/chat/send") // /pub/chat/send
    public void sendMessage(@Valid @Payload ChatMessageSendRequestDto dto) throws JsonProcessingException {
        log.debug("STOMP 수신: {}", objectMapper.writeValueAsString(dto));
        chatMessageService.processMessage(dto);
    }

    /** ChatException 발생 시 소프트 에러로 변환 */
    @MessageExceptionHandler(ChatException.class)
    @SendToUser("/queue/errors")
    public ErrorPayload handleChatException(ChatException e) {
        String code = e.getErrorCode().getErrorCode();   // "409-CH03"
        String message = e.getErrorCode().getMessage();  // "채팅방 정원을 초과했습니다."
        log.warn("STOMP soft-error -> code={}, detail={}", code, e.getMessage());
        return new ErrorPayload(code, message);
    }
}
```

**(ErrorPayload DTO)**

```java
package org.com.dungeontalk.global.exception.dto;

public record ErrorPayload(String code, String message) {}
```

### 3. 프론트엔드 처리

- 프론트에서는 `/user/queue/errors`를 **선택적으로 구독**할 수 있다.
- UX 전략:
    - 구독하지 않으면 → 사용자는 단순히 세션 유지 (에러 메시지 무시).
    - 구독하면 → UI로 사용자 친화적인 에러 표시 가능. (ex. "정원이 가득 찼습니다.")


***

## 📖 관련 개념 정리

- **STOMP ERROR Frame**
    - STOMP 프로토콜에서 오류 발생 시 전달되는 특수 프레임.
    - 대부분의 클라이언트 라이브러리는 ERROR Frame 수신 → 세션 종료 처리.
- **@MessageExceptionHandler**
    - Spring Messaging에서 STOMP 메시지 처리 중 발생하는 예외를 잡아주는 어노테이션.
    - `@SendToUser`와 함께 사용하면, 특정 세션의 사용자에게만 에러 메시지를 전달 가능.
- **소프트 에러 (Soft Error)**
    - 시스템의 연결/세션을 유지한 채 사용자에게만 오류를 전달하는 방식.
    - 네트워크 장애/권한 오류 등 치명적 오류와 구분된다.

<br/>

<h2>📝 트러블슈팅 정리</h2>

항목 | 내용
-- | --
문제 | TRPG 채팅방에서 예외 발생 시 클라이언트가 자동 퇴장됨
원인 | STOMP ERROR Frame이 발생하면서 세션 종료 처리
해결 | @MessageExceptionHandler + @SendToUser("/queue/errors")를 통해 소프트 에러 전달
효과 | 클라이언트 연결 유지, UX 개선, 불필요한 재접속 방지

<br/>

<h2>🚀 배운 점 &amp; 개선 포인트</h2>
<ul>
<li><strong>실시간 프로토콜 특성 이해 필요</strong>
<ul>
<li>HTTP와 달리 WebSocket/STOMP에서는 예외 처리 전략이 UX에 직접적인 영향을 줌.</li>
</ul>
</li>
<li><strong>에러 분류 전략 필요</strong>
<ul>
<li>치명적 에러(FATAL) vs 비즈니스 로직 에러(SOFT)를 명확히 구분해야 함.</li>
</ul>
</li>
<li><strong>프론트와의 협업 중요성</strong>
<ul>
<li>프론트에서 에러 큐를 구독할지 여부를 선택적으로 설정 가능.</li>
<li>UX 설계 방향(노출/미노출)에 따라 사용자 경험이 크게 달라짐.</li>
</ul>
</li>
</ul>
<p>이번 경험을 통해, 단순한 예외 처리 부재가<strong>사용자 경험(UX) 전체를 흔들 수 있다</strong>는 사실을 다시금 확인했다.</p>
<p>앞으로는 실시간 통신 흐름에서 예외 처리 전략을 <strong>초기 설계 단계부터 반영</strong>해야 하는 방향으로 진행이 필요하다는 걸 느꼈다.</p>
<!-- notionvc: 073edc1a-0b37-429f-958a-f5bd61f4a2b4 -->

<br/>

## 🛡 Best Practice: STOMP/WebSocket 예외 처리와 재발 방지 전략

실시간 통신에서 "자동 퇴장"과 같은 예기치 못한 UX 문제는 종종 발생한다. 

다음과 같은 Best Practice를 적용하면 이번 사례와 같은 문제를 **사전에 예방**할 수 있다.

---

### 1. 에러 코드 체계 확립

- 모든 예외는 **에러 코드 표준화**를 거쳐 클라이언트로 전달한다.
- 예시:
    - `409-CH01` : 이미 입장한 유저
    - `409-CH02` : 닉네임 중복
    - `409-CH03` : 정원 초과
    - `500-SV01` : 서버 내부 오류
- **장점**: 클라이언트가 "치명적 오류"와 "소프트 에러"를 구분할 수 있어 UX를 유연하게 설계 가능.


### 2. `@MessageExceptionHandler` 공통화

- 각 Controller마다 예외 핸들러를 흩어놓지 않고, **공통 ExceptionHandler 클래스**에서 관리.
- 코드 예시:

```java
@Slf4j
@ControllerAdvice // STOMP 전용 예외 처리용
public class StompExceptionHandler {

    @MessageExceptionHandler(ChatException.class)
    @SendToUser("/queue/errors")
    public ErrorPayload handleChatException(ChatException e) {
        return new ErrorPayload(
            e.getErrorCode().getErrorCode(),
            e.getErrorCode().getMessage()
        );
    }

    @MessageExceptionHandler(Exception.class)
    @SendToUser("/queue/errors")
    public ErrorPayload handleGeneralException(Exception e) {
        log.error("Unexpected STOMP error", e);
        return new ErrorPayload("500-SV01", "예기치 못한 오류가 발생했습니다.");
    }
}

```

**장점**: 새로운 예외가 발생해도 클라이언트 연결이 끊기지 않고, 일관된 응답 형식을 유지.


### 3. 프론트엔드에서의 안전망

- `/user/queue/errors` 구독은 **필수**.
- ERROR Frame 자체는 피할 수 없으므로, 클라이언트 단에서 구독 이벤트를 감지해 다음을 수행:
    1. `소프트 에러`: 팝업/토스트 메시지로 안내 후 연결 유지.
    2. `치명적 에러`: 재접속 로직 수행.

```java
stompClient.subscribe("/user/queue/errors", (message) => {
  const error = JSON.parse(message.body);
  if (error.code.startsWith("409")) {
    alert(error.message); // 소프트 에러 → 연결 유지
  } else {
    alert("세션이 끊겼습니다. 다시 접속해 주세요."); 
    window.location.reload();
  }
});
```

### 4. 치명적/소프트 에러 분리

- **치명적 에러(FATAL)**: 보안 문제, 세션 위조, 토큰 만료 → 연결 종료.
- **소프트 에러(SOFT)**: 정원 초과, 닉네임 중복, 잘못된 입력 → 연결 유지.
- 서버에서 에러 객체에 **severity 필드**를 추가하면 클라이언트 분기 처리 용이.

```java
public record ErrorPayload(String code, String message, String severity) {}
```

```json
{
  "code": "409-CH03",
  "message": "채팅방 정원을 초과했습니다.",
  "severity": "SOFT"
}
```


### 5. 운영 환경에서의 모니터링

- WebSocket 연결 종료 이벤트를 **모니터링**해야 한다.
- 예시 지표:
    - `disconnect_count` (시간당 연결 끊김 횟수)
    - `soft_error_count` (시간당 소프트 에러 발생 횟수)
    - `fatal_error_count` (시간당 치명적 에러 발생 횟수)
- Prometheus + Grafana 대시보드에 시각화하면, 특정 시점에 사용자 경험 악화 여부를 빠르게 확인 가능.

### 6. 사전 검증 로직 강화

- 서버에 도달하기 전에 클라이언트에서 **최소한의 검증** 수행.
    - 닉네임 길이 제한, 허용 문자 체크
    - 방 정원 사전 조회
- 서버는 반드시 **2차 검증**을 수행해 무결성 보장.
- 이렇게 이중 방어 구조를 두면 **소프트 에러 발생 빈도 자체를 줄일 수 있음**.

### 7. 회고 후 적용할 체크리스트

- [ ]  에러 코드 표준화 완료
- [ ]  `@ControllerAdvice` 기반 예외 핸들러 적용
- [ ]  클라이언트 `/queue/errors` 필수 구독 처리
- [ ]  ErrorPayload에 severity 추가
- [ ]  WebSocket 모니터링 지표 수집
- [ ]  클라이언트 쪽 입력값 사전 검증 강화

<br/>

## ✨ 결론

- 단순히 "자동 퇴장 버그"를 해결하는 수준을 넘어서, **치명적/소프트 에러를 분리하는 아키텍처**로 발전시킬 수 있다.
- 이는 사용자 경험(UX) 안정화뿐만 아니라, 운영자가 문제를 조기에 감지할 수 있는 **관측 가능성(Observability)** 확보로 이어진다.
- 앞으로는 WebSocket 기반 실시간 시스템 설계 시, **"에러 관리 전략"을 초기 설계 단계에서 반드시 포함**해야 한다.

