
# Instant → KST 변환 JSON 직렬화 가이드

## 개요

이 설정은 Java `Instant` 타입을 JSON으로 직렬화할 때, 기본 UTC 대신 **한국 표준시(KST, Asia/Seoul 시간대)** 기준의 사람이 읽기 좋은 `yyyy-MM-dd HH:mm:ss` 형식 문자열로 변환해 반환하는 기능을 구현합니다.

→ 다음은 실제 테스트 예시입니다.   

실제 저장은 Instant 형식에 따라 UTC 타임으로 저장되지만 조회 시에는 다음과 같이 저장이 된다. 

```json
{
    "test-key2025-08-13T00:23:38.561145600Z": "2025-08-13 09:23:38",
    "test-key2025-08-13T02:35:32.909037500Z": "2025-08-13 11:35:32",
    "test-key2025-08-13T02:31:16.885824400Z": "2025-08-13 11:31:16",
    "test-key2025-08-13T00:53:56.411092500Z": "2025-08-13 09:53:56"
}
```

---

## 주요 클래스 설명

### 1. `JacksonConfig` (스프링 설정 클래스)

* 스프링 부트가 사용하는 Jackson `ObjectMapper`에 커스텀 직렬화 모듈을 등록합니다.
* `JavaTimeModule`을 기본 등록해 `LocalDateTime` 등 `java.time` 관련 기본 직렬화 지원을 유지합니다.
* `SimpleModule`에 `InstantToKstSerializer`를 등록해 `Instant` 타입을 한국 시간 문자열로 변환하도록 설정합니다.
* `objectMapper.setTimeZone(Asia/Seoul)`은 주로 `java.util.Date` 등에 영향을 주지만, `Instant`는 커스텀 직렬화기가 우선 적용됩니다.

```java
@Configuration
public class JacksonConfig {
    private final ObjectMapper objectMapper;

    public JacksonConfig(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    @PostConstruct
    public void setup() {
        objectMapper.registerModule(new JavaTimeModule());

        SimpleModule module = new SimpleModule();
        module.addSerializer(Instant.class, new InstantToKstSerializer());
        objectMapper.registerModule(module);

        objectMapper.setTimeZone(TimeZone.getTimeZone(ZoneId.of("Asia/Seoul")));
    }
}
```

---

### 2. `InstantToKstSerializer` (커스텀 직렬화기)

* Jackson이 `Instant` 타입 객체를 JSON 문자열로 변환할 때 호출됩니다.
* `Instant`를 `Asia/Seoul` 시간대의 `yyyy-MM-dd HH:mm:ss` 형식으로 변환 후 JSON 문자열로 씁니다.

```java
public class InstantToKstSerializer extends StdSerializer<Instant> {

    private static final DateTimeFormatter FORMATTER =
            DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")
                    .withZone(ZoneId.of("Asia/Seoul"));

    public InstantToKstSerializer() {
        super(Instant.class);
    }

    @Override
    public void serialize(Instant value, JsonGenerator gen, SerializerProvider provider) throws IOException {
        String formatted = FORMATTER.format(value);
        gen.writeString(formatted);
    }
}
```

---

## 사용법 및 효과

* 스프링이 컨트롤러에서 `Instant` 타입을 JSON 응답으로 직렬화할 때, 자동으로 KST 시간 문자열(`"2025-08-13 14:23:45"`)로 변환해 줍니다.
* 별도의 변환 코드 없이, `Instant` 필드를 가진 DTO를 그대로 반환하면 됩니다.
* `LocalDateTime`이나 `ZonedDateTime` 같은 다른 시간 타입도 기본 `JavaTimeModule` 덕분에 정상 직렬화됩니다.

---

## 참고사항

* Redis 등 외부 저장소에 `Instant`를 문자열로 저장할 때는 ISO-8601 형식(`Instant.toString()`)으로 저장되므로, 반환 시 이 설정과 별개로 수동 변환이 필요할 수 있습니다.
* JSON 역직렬화 시에는 별도의 커스텀 Deserializer가 없으면 기본 ISO-8601 문자열로 파싱됩니다.
* 다른 시간대가 필요한 경우, `InstantToKstSerializer`에서 `ZoneId.of()` 부분만 변경하면 됩니다.

---

## FAQ

**Q1. 기존에 `Instant`를 `toString()` 해서 문자열로 넘기던 코드도 바꿔야 하나?**
A1. 아니요, 컨트롤러에서 DTO나 응답 객체 필드 타입이 `Instant`면 자동으로 변환되므로 `toString()` 호출을 직접 할 필요 없습니다.

**Q2. `String` 타입으로 저장된 시간 값도 자동 변환되나요?**
A2. 아니요, `String`은 그대로 직렬화되므로 별도 변환 코드를 작성해야 합니다.

---

