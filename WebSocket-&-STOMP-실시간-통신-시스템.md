# WebSocket & STOMP 실시간 통신 시스템

## 개요

DungeonTalk의 실시간 통신은 **WebSocket + STOMP** 조합을 사용하여 구현되었습니다.
채팅, AI 게임, 매칭 시스템 등 모든 실시간 기능이 이 아키텍처를 기반으로 동작합니다.

## 시스템 아키텍처

### 전체 구조도

```
[클라이언트]              [Spring Boot 서버]              [외부 서비스]
     │                           │                           │
┌─────▼─────┐            ┌──────▼──────┐               ┌─────▼─────┐
│  SockJS   │◄──────────►│ WebSocket   │               │   Redis   │
│  STOMP    │            │ + STOMP     │◄─────────────►│ Pub/Sub   │
│  Client   │            │ Message     │               │           │
└───────────┘            │ Broker      │               └───────────┘
                         └─────────────┘
                              │
                      ┌───────▼───────┐
                      │ JWT 인증      │
                      │ Interceptor   │
                      └───────────────┘
```

### 핵심 컴포넌트

1. **WebSocketConfig**: STOMP 메시지 브로커 설정
2. **JWT Handshake Interceptor**: WebSocket 연결 시 JWT 인증
3. **STOMP Controllers**: 도메인별 메시지 처리 컨트롤러
4. **Message Brokers**: 실시간 메시지 라우팅

## WebSocket 설정 구성

### 1. 기본 설정 (WebSocketConfig.java)

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    
    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        // 구독 경로 설정 - 클라이언트가 메시지를 받을 경로
        registry.enableSimpleBroker("/sub")
            .setHeartbeatValue(new long[]{30_000, 30_000})  // 30초 heartbeat
            .setTaskScheduler(stompTaskScheduler);          // 전용 스케줄러 사용
        
        // 발행 경로 설정 - 클라이언트가 메시지를 보낼 경로
        registry.setApplicationDestinationPrefixes("/pub");
    }
    
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        // WebSocket 엔드포인트 등록
        registry.addEndpoint("/ws-chat")
            .addInterceptors(jwtHandshakeInterceptor)  // JWT 인증 추가
            .setAllowedOriginPatterns("*");            // CORS 허용
            
        // SockJS 지원 (WebSocket 미지원 브라우저 대응)
        registry.addEndpoint("/ws-chat")
            .addInterceptors(jwtHandshakeInterceptor)
            .setAllowedOriginPatterns("*")
            .withSockJS()
            .setHeartbeatTime(30_000);
    }
}
```

### 2. 성능 튜닝 설정

```java
@Override
public void configureWebSocketTransport(WebSocketTransportRegistration registry) {
    registry.setSendTimeLimit(20_000)        // 메시지 전송 타임아웃 20초
        .setSendBufferSizeLimit(512 * 1024)  // 전송 버퍼 크기 512KB
        .setMessageSizeLimit(128 * 1024);    // 메시지 최대 크기 128KB
}
```

### 3. Heartbeat 스케줄러 설정

```java
@Configuration
public class StompTaskSchedulerConfig {
    
    @Bean(name = "stompTaskScheduler")
    public ThreadPoolTaskScheduler stompTaskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(2);                        // 스레드 풀 크기
        scheduler.setThreadNamePrefix("stomp-heartbeat-");
        scheduler.setRemoveOnCancelPolicy(true);         // 취소된 작업 즉시 제거
        scheduler.initialize();
        return scheduler;
    }
}
```

## 보안 설정

### 1. JWT 인증 인터셉터

```java
@Component
public class JwtHandshakeInterceptor implements HandshakeInterceptor {
    
    @Override
    public boolean beforeHandshake(ServerHttpRequest request, 
                                 ServerHttpResponse response,
                                 WebSocketHandler wsHandler, 
                                 Map<String, Object> attributes) {
        
        // JWT 토큰 검증 로직
        String token = extractTokenFromRequest(request);
        if (jwtTokenProvider.validateToken(token)) {
            // 인증된 사용자 정보를 WebSocket 세션에 저장
            String userId = jwtTokenProvider.getUserId(token);
            attributes.put("userId", userId);
            return true;
        }
        
        return false; // 인증 실패 시 WebSocket 연결 차단
    }
}
```

### 2. 사용자별 개인 메시지 전송

```java
// 특정 사용자에게만 메시지 전송
@SendToUser("/queue/private")
public MessageResponse sendPrivateMessage(String userId, Object message) {
    // 개인 메시지 처리 로직
}
```

## 도메인별 STOMP 컨트롤러

### 1. 채팅 시스템 (ChatStompController)

```java
@Controller
public class ChatStompController {
    
    // 채팅 메시지 처리
    @MessageMapping("/chat/send")  // 클라이언트: /pub/chat/send
    public void sendMessage(@Valid @Payload ChatMessageSendRequestDto dto) {
        chatMessageService.processMessage(dto);
    }
    
    // 에러 처리 (세션 끊김 방지)
    @MessageExceptionHandler(ChatException.class)
    @SendToUser("/queue/errors")
    public ErrorPayload handleChatException(ChatException e) {
        return new ErrorPayload(e.getErrorCode(), e.getMessage());
    }
}
```

### 2. AI 게임 시스템 (AiChatStompController)

```java
@Controller
public class AiChatStompController {
    
    // AI 메시지 처리
    @MessageMapping("/aichat/send")
    public RsData<String> sendMessage(@Payload AiGameMessageSendRequest request) {
        return aiGameMessageService.handleWebSocketMessage(request);
    }
    
    // 게임 턴 관리
    @MessageMapping("/aichat/turn/start")
    public RsData<String> startTurn(@Payload AiGameMessageSendRequest request) {
        return aiGameMessageService.handleStartTurn(request);
    }
    
    @MessageMapping("/aichat/turn/end")
    public RsData<String> endTurn(@Payload AiGameMessageSendRequest request) {
        return aiGameMessageService.handleEndTurn(request);
    }
}
```

### 3. 매칭 시스템 (MatchingWebSocketController)

```java
@Controller
public class MatchingWebSocketController {
    
    // 매칭 참가
    @MessageMapping("/matching/join")
    @SendToUser("/sub/matching/user")
    public void joinMatching(@Payload MatchingJoinRequest request) {
        matchingService.handleWebSocketJoinMatching(request.getMemberId(), worldType);
    }
    
    // 매칭 취소
    @MessageMapping("/matching/cancel")
    @SendToUser("/sub/matching/user")
    public void cancelMatching(@Payload MatchingCancelRequest request) {
        matchingService.handleWebSocketCancelMatching(request.getMemberId());
    }
}
```

## 메시징 패턴

### 1. 채널 구조

```
구독 채널 (클라이언트가 메시지 수신):
├── /sub/room/{roomId}           # 특정 채팅방 메시지
├── /sub/matching/{worldType}    # 매칭 대기열 상태
├── /sub/aichat/{gameRoomId}     # AI 게임방 메시지
└── /user/queue/errors           # 개인 에러 메시지

발행 채널 (클라이언트가 메시지 송신):
├── /pub/chat/send               # 채팅 메시지 전송
├── /pub/aichat/send            # AI 게임 메시지 전송
├── /pub/matching/join          # 매칭 참가
└── /pub/matching/cancel        # 매칭 취소
```

### 2. 메시지 플로우

#### 일반 채팅 플로우
```
1. 클라이언트: /pub/chat/send → 메시지 전송
2. 서버: ChatStompController → 메시지 처리
3. 서버: MongoDB 저장 → 메시지 영구 보관
4. 서버: /sub/room/{roomId} → 방 참여자들에게 브로드캐스트
```

#### AI 게임 플로우
```
1. 플레이어: /pub/aichat/send → 액션 입력
2. 서버: 턴 검증 → AI 처리 대기열 추가
3. AI 서비스: 응답 생성 → 서버로 콜백
4. 서버: /sub/aichat/{roomId} → AI 응답 브로드캐스트
5. 서버: 턴 종료 → 다음 턴 시작
```

#### 매칭 플로우
```
1. 사용자: /pub/matching/join → 매칭 참가
2. 서버: Redis 큐 추가 → Lua 스크립트로 매칭 검사
3. 매칭 성공 시: /user/queue/matching → 개별 사용자에게 알림
4. 매칭 상태 변경: /sub/matching/{worldType} → 대기열 브로드캐스트
```

## 연결 관리 및 모니터링

### 1. 연결 해제 처리

```java
@Component
public class WebSocketDisconnectHandler {
    
    @EventListener
    public void handleDisconnect(SessionDisconnectEvent event) {
        String userId = getUserIdFromSession(event.getSessionId());
        
        // 사용자 정리 작업
        cleanupUserSessions(userId);
        matchingService.handleUserDisconnect(userId);
    }
}
```

### 2. Heartbeat 모니터링

```java
// 클라이언트 연결 상태 확인
registry.enableSimpleBroker("/sub")
    .setHeartbeatValue(new long[]{30_000, 30_000}); // 30초마다 heartbeat
```

### 3. 세션 통계

```java
@RestController
public class WebSocketStatsController {
    
    @GetMapping("/api/websocket/stats")
    public Map<String, Object> getStats() {
        return Map.of(
            "activeConnections", sessionRegistry.getActiveSessions(),
            "roomSubscriptions", subscriptionRegistry.getSubscriptions(),
            "messagesSent", messageStats.getSentCount()
        );
    }
}
```

## 클라이언트 연동

### 1. JavaScript STOMP 클라이언트

```javascript
// WebSocket 연결 설정
const socket = new SockJS('/ws-chat');
const stompClient = Stomp.over(socket);

// 연결 시 JWT 토큰 전달
const headers = {
    'Authorization': `Bearer ${jwtToken}`
};

stompClient.connect(headers, (frame) => {
    console.log('Connected: ' + frame);
    
    // 채팅방 구독
    stompClient.subscribe('/sub/room/room123', (message) => {
        const chatMessage = JSON.parse(message.body);
        displayMessage(chatMessage);
    });
    
    // 개인 에러 메시지 구독
    stompClient.subscribe('/user/queue/errors', (error) => {
        const errorData = JSON.parse(error.body);
        showError(errorData.message);
    });
});

// 메시지 전송
const sendMessage = (content) => {
    stompClient.send('/pub/chat/send', {}, JSON.stringify({
        roomId: 'room123',
        content: content,
        messageType: 'TALK'
    }));
};
```

### 2. 연결 재시도 로직

```javascript
class WebSocketManager {
    constructor() {
        this.reconnectAttempts = 0;
        this.maxReconnectAttempts = 5;
    }
    
    connect() {
        const socket = new SockJS('/ws-chat');
        this.stompClient = Stomp.over(socket);
        
        this.stompClient.connect(headers, 
            (frame) => {
                this.reconnectAttempts = 0;
                this.onConnected(frame);
            },
            (error) => {
                this.handleConnectionError(error);
            }
        );
    }
    
    handleConnectionError(error) {
        if (this.reconnectAttempts < this.maxReconnectAttempts) {
            this.reconnectAttempts++;
            const delay = Math.pow(2, this.reconnectAttempts) * 1000;
            setTimeout(() => this.connect(), delay);
        }
    }
}
```

## 성능 최적화

### 1. 메시지 배치 처리

```java
@Service
public class BulkMessageService {
    
    @Async
    public void sendBulkMessages(List<ChatMessage> messages) {
        // 방별로 그룹화하여 배치 전송
        messages.stream()
               .collect(Collectors.groupingBy(ChatMessage::getRoomId))
               .forEach(this::sendToRoom);
    }
}
```

### 2. 구독자 수 기반 최적화

```java
public void sendMessage(String destination, Object message) {
    int subscriberCount = subscriptionRegistry.getSubscriberCount(destination);
    
    if (subscriberCount == 0) {
        return; // 구독자가 없으면 전송하지 않음
    }
    
    if (subscriberCount > 100) {
        // 대량 구독자 시 비동기 처리
        asyncMessageService.sendAsync(destination, message);
    } else {
        messagingTemplate.convertAndSend(destination, message);
    }
}
```

### 3. 메모리 사용량 모니터링

```java
@Component
public class WebSocketMemoryMonitor {
    
    @Scheduled(fixedRate = 60000) // 1분마다
    public void monitorMemoryUsage() {
        long sessionCount = sessionRegistry.getActiveSessionCount();
        long memoryUsage = Runtime.getRuntime().totalMemory() - 
                          Runtime.getRuntime().freeMemory();
        
        if (memoryUsage > MAX_MEMORY_THRESHOLD) {
            log.warn("WebSocket memory usage high: {}MB with {} sessions", 
                    memoryUsage / 1024 / 1024, sessionCount);
        }
    }
}
```

## 장애 처리 및 복구

### 1. Circuit Breaker 패턴

```java
@Component
public class WebSocketCircuitBreaker {
    
    private final CircuitBreaker circuitBreaker = CircuitBreaker.ofDefaults("websocket");
    
    public void sendWithCircuitBreaker(String destination, Object message) {
        circuitBreaker.executeSupplier(() -> {
            messagingTemplate.convertAndSend(destination, message);
            return "success";
        });
    }
}
```

### 2. 메시지 재시도 메커니즘

```java
@RetryableTopic(
    attempts = "3",
    backoff = @Backoff(delay = 1000, multiplier = 2.0)
)
public void processMessage(ChatMessage message) {
    // 메시지 처리 로직
}

@DltHandler
public void handleFailedMessage(ChatMessage message) {
    // 실패한 메시지를 Dead Letter Queue로 이동
    deadLetterService.save(message);
}
```

## 모니터링 및 로깅

### 1. 연결 상태 로깅

```java
@EventListener
public void handleConnect(SessionConnectedEvent event) {
    log.info("WebSocket connected: sessionId={}, userId={}", 
             event.getMessage().getHeaders().get("simpSessionId"),
             getUserId(event));
}

@EventListener  
public void handleDisconnect(SessionDisconnectEvent event) {
    log.info("WebSocket disconnected: sessionId={}", 
             event.getSessionId());
}
```

### 2. 메트릭 수집

```java
@Component
public class WebSocketMetrics {
    
    private final MeterRegistry meterRegistry;
    private final Counter connectionCounter;
    private final Timer messageProcessingTime;
    
    public void recordConnection() {
        connectionCounter.increment();
    }
    
    public void recordMessageProcessing(long duration) {
        messageProcessingTime.record(duration, TimeUnit.MILLISECONDS);
    }
}
