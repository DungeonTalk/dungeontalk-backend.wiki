
---

## 1️⃣ Redis 캐싱 로깅 (RedisCacheExecutionTimeAspect)

### 핵심 개념

* `@RedisCacheMonitored` 어노테이션을 메서드에 붙이면 해당 메서드의 **실행 시간**을 자동으로 측정
* AOP(`@Aspect`)가 메서드 실행 전후를 감싸서 시간을 계산
* 로그는 SLF4J Logger를 통해 출력

### 작동 방식

1. 메서드 실행 직전: `System.nanoTime()`으로 시작 시간 기록
2. 메서드 실행 후: 다시 `System.nanoTime()`으로 종료 시간 기록
3. 실행 시간 계산: `(종료 시간 - 시작 시간) / 1_000_000` → ms 단위 변환
4. 로그 출력: `메서드 이름 executed in XXX ms`

### 예제

```java
@Service
public class ExampleService {

    @RedisCacheMonitored
    @Cacheable(value = "userCache", key = "#userId")
    public User getUserById(Long userId) {
        // 실제 DB 조회 로직
        simulateDbAccess();
        return new User(userId, "John Doe");
    }

    private void simulateDbAccess() {
        try {
            Thread.sleep(200); // DB 조회 지연 시뮬레이션
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

#### 로그 예시

```
ExampleService.getUserById executed in 203 ms
```

즉, 캐시된 메서드가 얼마나 빨리 실행되는지 확인할 수 있어 **캐싱 효과 검증**에 유용합니다.

---

## 2️⃣ Spring Cache 구현 방법 (RedisCacheManagerConfig 기반)

### 핵심 개념

* `CacheManager`를 Redis로 구현 (`RedisCacheManager`)
* `@Cacheable`, `@CachePut`, `@CacheEvict` 같은 Spring Cache 어노테이션 사용 가능
* Key/Value 직렬화:

  * Key → `StringRedisSerializer`
  * Value → `GenericJackson2JsonRedisSerializer` (JSON 직렬화, LocalDateTime 포함 ISO-8601)

### 구성

```java
@Bean(name = "redisCacheManager")
public CacheManager redisCacheManager(@Qualifier("cacheRedisConnectionFactory") RedisConnectionFactory connectionFactory) {
    ObjectMapper objectMapper = new ObjectMapper();
    objectMapper.registerModule(new JavaTimeModule());
    objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

    GenericJackson2JsonRedisSerializer genericSerializer = new GenericJackson2JsonRedisSerializer(objectMapper);

    RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(30))
            .serializeKeysWith(RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(genericSerializer));

    return RedisCacheManager.builder(connectionFactory)
            .cacheDefaults(defaultConfig)
            .build();
}
```

### 사용 예제

```java
@Service
public class ProductService {

    @Cacheable(value = "productCache", key = "#productId")
    public Product getProduct(Long productId) {
        simulateDbAccess();
        return new Product(productId, "Laptop", 1200);
    }

    @CachePut(value = "productCache", key = "#product.id")
    public Product updateProduct(Product product) {
        // DB 갱신 후 캐시 갱신
        return product;
    }

    @CacheEvict(value = "productCache", key = "#productId")
    public void deleteProduct(Long productId) {
        // DB 삭제 후 캐시 제거
    }

    private void simulateDbAccess() {
        try { Thread.sleep(300); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

#### 실행 흐름

1. `getProduct(1L)` 호출 시:

   * 캐시에 값이 있으면 DB 조회 없이 바로 반환
   * 캐시에 값이 없으면 DB 조회 후 캐시에 저장
2. `updateProduct(product)` 호출 시:

   * DB 갱신 후 캐시 내용 갱신
3. `deleteProduct(1L)` 호출 시:

   * DB 삭제 후 캐시에서 제거

---

### ✅ 요약

* **로깅**: `@RedisCacheMonitored` + AOP → 캐시 적용 메서드 실행 시간 기록
* **Spring Cache 적용**: `RedisCacheManager` + `@Cacheable`, `@CachePut`, `@CacheEvict`
* **효과**: DB 부하 감소, 캐시 성능 모니터링 가능, TTL 관리 가능

---

