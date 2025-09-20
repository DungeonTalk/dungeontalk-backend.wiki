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



























