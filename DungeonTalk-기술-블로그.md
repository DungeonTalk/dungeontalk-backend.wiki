
# DungeonTalk 프로젝트의 발자취

DungeonTalk은 **실시간 TRPG 플랫폼**을 목표로 시작된 프로젝트입니다.  
여러 차례의 트러블슈팅 과정을 통해 **실시간성, 확장성, 안정성**을 동시에 확보하는 아키텍처로 발전해왔습니다.  

이번 글에서는 프로젝트 여정을 돌아보며, 주요 이슈와 해결 과정을 **주제별 표 형태**로 정리했습니다.  
각 이슈의 자세한 내용은 GitHub Wiki 문서를 참고하세요.


## 인증 & 보안 기술 문서

| 주제 | 링크 |
|------|------|  
| 🕰️ Instant KST 변환 JSON 직렬화 가이드 | https://github.com/DungeonTalk/dungeontalk-backend/wiki/%F0%9F%95%B0%EF%B8%8F-Instant-KST-%EB%B3%80%ED%99%98-JSON-%EC%A7%81%EB%A0%AC%ED%99%94-%EA%B0%80%EC%9D%B4%EB%93%9C|
| 🛡️ 보안 시스템 구축 1 Replay Attack 방어 |https://github.com/DungeonTalk/dungeontalk-backend/wiki/%F0%9F%9B%A1%EF%B8%8F-%EB%B3%B4%EC%95%88-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95-1---Replay-Attack-%EB%B0%A9%EC%96%B4 |
| 🛡️ 보안 시스템 구축 2 Brute Force 방어 | https://github.com/DungeonTalk/dungeontalk-backend/wiki/%F0%9F%9B%A1%EF%B8%8F-%EB%B3%B4%EC%95%88-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95-2---Brute-Force-%EB%B0%A9%EC%96%B4|
| 🗄️ Redis(Valkey) 캐싱 가이드 | https://github.com/DungeonTalk/dungeontalk-backend/wiki/%F0%9F%97%84%EF%B8%8F-Redis-%EC%BA%90%EC%8B%B1-%EA%B0%80%EC%9D%B4%EB%93%9C |
| ⚡ 세션 서버 장애 자동 대응 시스템 구축 | https://github.com/DungeonTalk/dungeontalk-backend/wiki/%E2%9A%A1-%EC%84%B8%EC%85%98-%EC%84%9C%EB%B2%84-%EC%9E%A5%EC%95%A0-%EC%9E%90%EB%8F%99-%EB%8C%80%EC%9D%91-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95 |

<br/>

## PoC(사전 기술 검증 - Proof of Concept) & 테스트
| 주제 | 링크 |
|------|------|
| Spring Webflux 활용하여 postgresql로 CRUD 되는지 테스트 | https://quiettcoding.notion.site/Spring-Webflux-postgresql-CRUD-242de3f7e3a88008a371c5d0d39ac63e |
| PoC 진행 리스트 | https://honored-paradox-fcc.notion.site/2025-08-03-PoC-Wiki-244ac63f126080a5b654e811077ef22a |
| TRPG 채팅 기능 구현 테스트 | https://honored-paradox-fcc.notion.site/2025-08-06-Wiki-247ac63f126080b296b9f7670ff75dec |
| 멀티 채팅 테스트 | https://honored-paradox-fcc.notion.site/WebSocket-Redis-MongoDB-RDB-246ac63f12608064b146db5cfdcaedef |
|던전톡 Google Gemini API 테스트|https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%8D%98%EC%A0%84%ED%86%A1-Google-Gemini-API-%ED%85%8C%EC%8A%A4%ED%8A%B8|
|Local Https Local 임시 Domain 연결을 위한 Nginx Setting|https://github.com/DungeonTalk/dungeontalk-backend/wiki/Local-Https---Local-%EC%9E%84%EC%8B%9C-Domain-%EC%97%B0%EA%B2%B0%EC%9D%84-%EC%9C%84%ED%95%9C-Nginx-Setting|
|DungeonTalk 개발 초기 설계 초안|https://honored-paradox-fcc.notion.site/DungeonTalk-245ac63f126080a0b5e6e4ac24d8990d|

<br/>

## DB

| 주제 | 링크 |
|------|------|
|DungeonTalk MongoDB 사용 현황|https://github.com/DungeonTalk/dungeontalk-backend/wiki/DungeonTalk-MongoDB-%EC%82%AC%EC%9A%A9-%ED%98%84%ED%99%A9|
|MongoDB 데이터 구조 상세 분석|https://github.com/DungeonTalk/dungeontalk-backend/wiki/MongoDB-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B5%AC%EC%A1%B0-%EC%83%81%EC%84%B8-%EB%B6%84%EC%84%9D|
|MongoDB 성능 최적화 가이드|https://github.com/DungeonTalk/dungeontalk-backend/wiki/MongoDB-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-%EA%B0%80%EC%9D%B4%EB%93%9C|
|Redis(Valkey) 데이터 구조 상세 분석|https://github.com/DungeonTalk/dungeontalk-backend/wiki/Redis-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B5%AC%EC%A1%B0-%EC%83%81%EC%84%B8-%EB%B6%84%EC%84%9D|
|Redis(Valkey) 모니터링 및 성능 관리|https://github.com/DungeonTalk/dungeontalk-backend/wiki/Redis-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%B0%8F-%EC%84%B1%EB%8A%A5-%EA%B4%80%EB%A6%AC|
|Redis 아키텍처 구성도|https://github.com/DungeonTalk/dungeontalk-backend/wiki/Redis-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B5%AC%EC%84%B1%EB%8F%84|

<br/>

## AI & 채팅 관련 내용

| 주제 | 링크 |
|------|------|
|TRPG AI 게임마스터 만들기: 실전 아키텍처 완전 분석|https://github.com/DungeonTalk/dungeontalk-backend/wiki/TRPG-AI-%EA%B2%8C%EC%9E%84%EB%A7%88%EC%8A%A4%ED%84%B0-%EB%A7%8C%EB%93%A4%EA%B8%B0:-%EC%8B%A4%EC%A0%84-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%99%84%EC%A0%84-%EB%B6%84%EC%84%9D|
|TRPG AI 게임마스터 만들기: 실전 아키텍처 완전 분석|https://github.com/DungeonTalk/dungeontalk-backend/wiki/TRPG-AI-%EA%B2%8C%EC%9E%84%EB%A7%88%EC%8A%A4%ED%84%B0-%EB%A7%8C%EB%93%A4%EA%B8%B0:-%EC%8B%A4%EC%A0%84-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%99%84%EC%A0%84-%EB%B6%84%EC%84%9D|
|RAG 시스템 비용 비교|https://honored-paradox-fcc.notion.site/RAG-242ac63f126080aa85c6d32e8f74a199|
|랜덤 매칭 시스템 설계 문서|https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%9E%9C%EB%8D%A4-%EB%A7%A4%EC%B9%AD-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C|
|매칭 시스템에서 스레드 풀이 필요한 진짜 이유|https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%A7%A4%EC%B9%AD-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%97%90%EC%84%9C-%EC%8A%A4%EB%A0%88%EB%93%9C-%ED%92%80%EC%9D%B4-%ED%95%84%EC%9A%94%ED%95%9C-%EC%A7%84%EC%A7%9C-%EC%9D%B4%EC%9C%A0|
|비동기 처리 & 스케줄링 시스템|https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-&-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81-%EC%8B%9C%EC%8A%A4%ED%85%9C|
|비속어 필터링 시스템|https://github.com/DungeonTalk/dungeontalk-backend/wiki/%EB%B9%84%EC%86%8D%EC%96%B4-%ED%95%84%ED%84%B0%EB%A7%81-%EC%8B%9C%EC%8A%A4%ED%85%9C|
|🎮 매칭 시스템 구축|https://github.com/DungeonTalk/dungeontalk-backend/wiki/%F0%9F%8E%AE-%EB%A7%A4%EC%B9%AD-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95|
|PostgreSQL pgvector ‐ 코사인 유사도 기반 시맨틱 검색|https://github.com/DungeonTalk/dungeontalk-backend/wiki/PostgreSQL---pgvector-%E2%80%90-%EC%BD%94%EC%82%AC%EC%9D%B8-%EC%9C%A0%EC%82%AC%EB%8F%84-%EA%B8%B0%EB%B0%98-%EC%8B%9C%EB%A7%A8%ED%8B%B1-%EA%B2%80%EC%83%89|
|DungeonTalk 실시간 채팅 시스템 아키텍처 & 동작 가이드|https://honored-paradox-fcc.notion.site/DungeonTalk-24dac63f1260802b8cf3ef09ba5a5ebd|

<br/>

## 공유링크
| 주제 | 링크 |
|------|------|
| 기능 흐름도/와이어프레임 | [Excalidraw](https://excalidraw.com/#room=c6c96a22d45b0ffaa6e7,rg_UujpoFH4GGDgg0WDU6w) |
| Github Project | [DungeonTalk Project](https://github.com/orgs/DungeonTalk/projects/1) |
| FigJam | [Figma 보드](https://www.figma.com/board/uwHKGsLjVWRF387bogeOg2/F6?node-id=0-1&p=f&t=bK8OSkzPuN6Xk2N1-0) |
| Github | [DungeonTalk Repositories](https://github.com/orgs/DungeonTalk/repositories) |
| 토스 공모전 | [Game Challenge Neptune](https://toss.im/apps-in-toss/game-challenge/neptune?utm_source=linkedin&utm_medium=post&utm_campaign=2507_gamechallenge_neptune) |
| Github Wiki | [DungeonTalk Wiki](https://github.com/DungeonTalk/dungeontalk-backend/wiki) |
| 협업 가이드 | [협업 가이드 Wiki](https://github.com/DungeonTalk/dungeontalk-backend/wiki/📜-협업-가이드) |
| 채팅방 UI | [Chat Room Preview](https://preview-mobile-chat-room-design-kzmkmyx5mchdtbh8ojg0.vusercontent.net/) |
| Git Squash Merge (커밋 병합) | [Git Squash Merge](https://dev-chim.tistory.com/entry/Git-GitHub-Squash-Merge) |














