

# 📌 트러블슈팅 / 회고 정리

# 📊 관련 내용

| 주제 | 링크 |
|--------|------|
| RAG 서비스 트러블슈팅 | [바로가기](https://github.com/DungeonTalk/dungeontalk-backend/wiki/RAG-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85) |
| Redis 트러블슈팅 가이드 | [바로가기](https://github.com/DungeonTalk/dungeontalk-backend/wiki/Redis-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EA%B0%80%EC%9D%B4%EB%93%9C) |
| TRPG 자동 퇴장 이슈 트러블슈팅 회고 | [바로가기](https://github.com/DungeonTalk/dungeontalk-backend/wiki/TRPG-%EC%9E%90%EB%8F%99-%ED%87%B4%EC%9E%A5-%EC%9D%B4%EC%8A%88-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%ED%9A%8C%EA%B3%A0) |
| 세션 서버 장애 자동 대응 시스템 구축 | [바로가기](https://github.com/DungeonTalk/dungeontalk-backend/wiki/%E2%9A%A1-%EC%84%B8%EC%85%98-%EC%84%9C%EB%B2%84-%EC%9E%A5%EC%95%A0-%EC%9E%90%EB%8F%99-%EB%8C%80%EC%9D%91-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95) |

<br/>

## 🧩 RAG 서비스 트러블슈팅

주제 | 내용
--  | --
**문&#x2060;제** | PostgreSQL 드라이버 모듈 누락(psycopg2), pgvector 연산자/스키마 접근 오류, LLM/로더 의존성 누락, 로컬 임베딩 패키지 용량 과다, LLM 제공자 폴백 미흡
**분&#x2060;석** | v2(psycopg2)와 v3(psycopg) 혼용, search_path에 public 누락으로 pgvector 불가, langchain-anthropic/TextLoader 미포함, sentence-transformers로 인한 이미지/메모리 팽창, 로컬 Ollama 의존
**해&#x2060;결**| psycopg로 전환 및 psycopg2-binary 병행 명시, 연결문자열에 dungeontalk_rag,public 포함, langchain-anthropic 추가 및 파일 직접 읽기, OpenAI Embeddings 강제 사용(환경변수로 전환), LLM 기본값을 DeepSeek으로 폴백
**결&#x2060;과** | DB 연결 정상화, pgvector 연산 정상, 의존성 오류 제거, 이미지/메모리 사용량 감소, 모델 선택 유연성·안정성 향상 및 운영 편의성 증대

<br/>

## 🔧 Redis 트러블슈팅 가이드

주제 | 내용
-- | --
**문&#x2060;제**| 서버 다운, 메모리 부족(OOM), 성능 저하, 연결 풀 고갈, 직렬화 오류, TTL 미설정·누락, Pub/Sub 메시지 유실
**분&#x2060;석**| 프로세스 장애/헬스체크 실패, 무제한 키/대용량 키, 슬로우 커맨드·네트워크 병목, 풀/유효성 설정 미흡, 직렬화 포맷 불일치, TTL 정책 부재, 구독자 해제·지연·메모리 압박
**해&#x2060;결** | 서비스 재시작·로그/핑 점검·서킷브레이커/캐시우회·매칭중단·알림, INFO/--bigkeys/정책 전환·임시 maxmemory 증설, SLOWLOG/파이프라이닝·배치조회, Lettuce 풀 사이징·유효성검사, Jackson JSON 직렬화 표준화, TTL 기본값 일괄 적용 스크립트, 실패 메시지 큐 적재/재시도 스케줄러
**결&#x2060;과** | 장애시 신속 복구, 메모리·성능 안정화, 네트워크 왕복 감소, 직렬화 호환성 확보, 키 수명 관리 일관성, 메시지 유실 최소화, 모니터링/프로파일링 기반의 예방 정비 체계 확립

<br/>

## 🎮 TRPG 자동 퇴장 이슈 트러블슈팅 회고

주제 | 내용
-- | --
**문&#x2060;제** | 특정 조건에서 플레이어가 의도치 않게 자동 퇴장 처리됨
**분석** | STOMP 처리 중 예외가 ERROR Frame로 전파되어 세션 종료(소프트 에러도 치명적 에러로 처리), @MessageExceptionHandler 부재
**방법** | @MessageExceptionHandler + @SendToUser("/queue/errors")로 소프트 에러 전환, 공통 @ControllerAdvice 도입, 에러 코드 표준화 및 severity 분리(SOFT/FATAL), 프론트 /user/queue/errors 구독 및 UX 분기
**결과** | 세션 유지/재접속 감소로 UX 개선, 비즈니스 에러의 사용자 알림 일관성 확보, 관측성(에러·disconnect 지표) 향상 및 재발 방지 체계 수립

<br/>

## ⚡ 세션 서버 장애 자동 대응 시스템 구축

주제 | 내용
-- | --
**문&#x2060;제** | 세션 서버 장애 시 수동 복구 필요로 다운타임 발생, 단일 인스턴스에 대한 의존으로 가용성 취약
**분석** | Primary 장애 시 자동 전환 부재, 애플리케이션이 고정 호스트에 종속
**방법** | Valkey Primary-Replica + 3 Sentinel로 자동 Failover 구성(Subjectively/Objetively Down 판정 → 승격), Spring Boot에서 RedisSentinelConfiguration 기반 연결로 마스터 변경 자동 추적, 타임아웃/SSL 설정, 운영 시 Docker Compose 리프레시 시 초기 설정 상태로 재정렬 주지
**결과** | 완전 자동화된 장애 전환으로 무중단에 근접, 애플리케이션 무개입 재연결, 운영 복잡도 및 Mean-Time-To-Recovery(MTTR) 대폭 감소
