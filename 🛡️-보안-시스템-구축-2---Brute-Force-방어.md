
## Brute Force란
# Brute Force (무차별 대입 공격)

**Brute Force(무차별 대입 공격)**란  
가능한 모든 경우의 수를 전부 시도해서 **비밀번호, 암호키, 토큰** 등을 알아내는 공격 방식입니다.  
즉, “힘으로 밀어붙이는” 원시적이지만 확실한 방법입니다.  

---

## 📌 특징
- **단순**하지만 자원과 시간이 충분하면 **언젠가는 성공**  
- 비밀번호가 짧거나 단순할수록 빠르게 뚫림  
- 자동화 툴(Hydra, John the Ripper 등)로 초당 수백~수천 번 시도 가능  
- 네트워크 서비스, 로그인, 암호화 해독 등 다양한 곳에서 발생

---

## 🛠 예시
- 웹 로그인 폼에서 `admin` 계정으로 0000~9999까지 비밀번호 전부 시도  
- SSH, FTP, DB 계정의 비밀번호를 사전 + 모든 조합으로 시도  
- OTP나 인증 코드 범위를 전부 입력 시도  

---

## 🛡 방어 방법
| 방법 | 설명 |
|------|------|
| **계정 잠금** | 일정 횟수 실패 시 계정 일시/영구 잠금 |
| **IP 차단** | 특정 IP에서 반복 실패 시 차단 |
| **Rate Limiting** | 요청 속도 제한 |
| **CAPTCHA** | 자동화 스크립트 방지 |
| **2FA** | 비밀번호 외 추가 인증 단계 도입 |
| **복잡한 비밀번호** | 길고 복잡하게 설정해 조합 수 증가 |



## 도식도 
- 간편 도식도 
<img width="704" height="354" alt="image" src="https://github.com/user-attachments/assets/983b24b6-116d-4b4f-86e9-7621d90e30d3" />

- 세부 도식도 
<img width="704" height="354" alt="image" src="https://github.com/user-attachments/assets/e00655bb-30d9-49e3-b15c-57e5acfbdace" />

## 우리 Project에 방어 로직 정리 
### 1. Delay 방어 (단일 계정 공격 방어 가능)
로그인 실패 시, 응답에 Delay를 줌으로써 봇의 공격 효율을 감소 
(봇은 기본적으로 1초에 수백~수천번의 공격을 가함)

-> 문제점 : 언젠가는 자동화 봇이 뚫음

### 2. Cool Down 방어 (단일 계정 공격 방어 가능)
로그인 5회 이상 실패 시, 10분간 계정 정지 
(Delay 방어의 보안점 보안)

#### 공격자에 대한, Delay & Cook Down 방어 
```java
 /**
     * 로그인 실패 시 방어 메서드
     *  - 로그인 실패 횟수 1~4 : Delay 방어
     *  - 로그인 실패 횟수 5 이상 : Cool Down 방어
     * @param username 유저의 아이디
     * @throws InterruptedException
     */
    public void loginFailed(String username) throws InterruptedException {
        String failKey = "login_fail:" + username;
        String failCountStr = redisTemplate.opsForValue().get(failKey);
        int failCount = failCountStr != null ? Integer.parseInt(failCountStr) : 0;

        failCount++;
        redisTemplate.opsForValue().set(failKey, String.valueOf(failCount), Duration.ofMinutes(15));

        // 1~4회 실패 → Delay 방어
        if (failCount < MAX_ATTEMPTS) {
            long delayMillis = (long) Math.pow(2, failCount - 1) * 1000L; // 1,2,4,8초
            log.info("로그인 실패 ! {}유저는 {} ms동안 Delay가 됩니다.",username, delayMillis);
            Thread.sleep(delayMillis);
        } else {
            // 5회 이상 → Cool Down 방어
            String lockKey = "login_lock:" + username;
            redisTemplate.opsForValue().set(lockKey, "LOCKED", COOLDOWN_DURATION);
            log.warn("{} 유저는 5회 이상 로그인을 실패하여 {}분간 계정이 정지됩니다.", username, COOLDOWN_DURATION.toMinutes());
        }
    }
```

-> 단일 계정 공격은 막아주지만, 다 계정 공격에 대한 방어 취약

### 3. 공격자 IP 자체 차단 방어 (다 계정 공격 방어 가능)
1분에 20번 이상 로그인 시 10분 간 계정 정지

-> 다 계정 공격 방어

#### Nginx를 통한 공격자 IP 추출 
``` java
  // 로그인 디바이스 ip 추출
        String ip = httpServletRequest.getHeader("X-Forwarded-For");
        if (ip == null) ip = httpServletRequest.getRemoteAddr();
```

#### 공격자 IP 차단
```java
    private static final int MAX_IP_ATTEMPTS_PER_MINUTE = 20;


 // Rate Limit 체크 메서드
    private void checkIpRateLimit(String ip) {
        String ipKey = "login_ip:" + ip;
        Long attempts = redisTemplate.opsForValue().increment(ipKey);
        if (attempts == 1) {
            redisTemplate.expire(ipKey, Duration.ofMinutes(10));
        }
        if (attempts > MAX_IP_ATTEMPTS_PER_MINUTE) {
            throw new RuntimeException(" 해당 IP에서 너무 많은 로그인 시도가 감지되었습니다.");
        }
    }
```



### 결과 사진 
1회 실패 - 1초 Delay 방어
![](https://velog.velcdn.com/images/rsy991225/post/16e8b419-a295-4ade-9a84-9d4684cde51e/image.png)
2회 실패 - 2초 Delay 방어
![](https://velog.velcdn.com/images/rsy991225/post/e851e8c7-d397-410b-85ea-c7b8f33e677b/image.png)
3회 실패 - 4초 Delay 방어 
![](https://velog.velcdn.com/images/rsy991225/post/0041a193-38af-4691-aa4d-d4ed57a6091e/image.png)
4회 실패 - 8초 Delay 방어 
![](https://velog.velcdn.com/images/rsy991225/post/3d99fa8e-55ae-4833-909a-357d63b82fe6/image.png)
5회 실패 - 10분 Cool Down 
![](https://velog.velcdn.com/images/rsy991225/post/60533257-1318-4911-8123-bef92f2ee60f/image.png)

5회 실패 시 - 정상 로그인 시도 : 실패  
![](https://velog.velcdn.com/images/rsy991225/post/2ce663c4-5e69-4e1c-ad62-e36631841f07/image.png)

10분 뒤 정상 로그인 - Login Success
![](https://velog.velcdn.com/images/rsy991225/post/6a4f7f89-3a7b-452d-9e05-bc163d740a01/image.png)

공격자 IP 자체 차단 - 해당 IP에서는 정상 로그인도 안됨
![](https://velog.velcdn.com/images/rsy991225/post/07ed2ec1-aac1-4849-a104-9f02e32c3821/image.png)

