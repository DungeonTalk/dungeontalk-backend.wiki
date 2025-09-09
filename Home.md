
## DungeonTalk 은 어떤 서비스인가요?

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/788bcb23-ba7c-4e55-a61e-bc6ff681627e" />

- DungeonTalk은 AI와 함께 즐기는 TRPG(테이블탑 롤플레잉 게임) 플랫폼입니다. 
- 플레이어는 AI 게임마스터와 실시간 채팅을 통해 판타지 세계와 좀비 아포칼립스 세계관에서 스토리를 만들어가며 게임을 즐길 수 있습니다.

<br/>

## 👥 DungeonTalk 팀원 소개 및 역할

| 이름 | GitHub URL | 소개 메시지 | 역할
|:------:|:-------------:|:-------------:|:-------------:|
| 👑 김형년 | [BroYears](https://github.com/BroYears) | DungeonTalk 프로젝트를 담당하는 겜돌이 팀장. ☕<br>“기획과 디자인은 저에게 맡겨주십시오!” | 팀 리딩, 게임 기획 & 설계, UI 설계
| 🧑🏻‍💻 류성열 | [passionryu](https://github.com/passionryu) | 열정하면 누구에게 지지 않는다! 효율 만점 개발자. 🎧<br>“캐싱과 인증에 대한 이슈는 제가 해결하겠습니다!” |인증 & 인가 시스템 구축, 보안 & 장애 대응 시스템 구축, [POC](https://github.com/DungeonTalk/dungeontalk-backend/wiki/Home/_edit#dungeontalk%EC%9D%98-%EC%82%AC%EC%A0%84%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8poc) 진행
| 👨‍💻 유종명 | [YuJM](https://github.com/YuJM) | 최신 기술을 적극적으로 실험하며, 팀에 혁신적인 솔루션을 제안하는 테크 리더. 📐<br>“Poc 진행해보자~! 이렇게 해보는 건 어때?” | 프로젝트 관리, 기술 전략 관리, 프론트엔드
| 🧑🏻‍💻 문준원 | [moonjun1](https://github.com/moonjun1) | AI에 흠뻑 취했지만 기능 구현에 탁월한 도라에몽. ⚖️<br>“AI 너무 좋은데요? AI 관련 기술은 저에게 맡겨주십시오!” | AI RAG 서비스 개발, Matching 서비스 개발, [POC](https://github.com/DungeonTalk/dungeontalk-backend/wiki/Home/_edit#dungeontalk%EC%9D%98-%EC%82%AC%EC%A0%84%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8poc) 진행
| 🧑🏻‍💻 하민성 | [codesche](https://github.com/codesche) | 문서와 규칙을 좋아하는 설계자, 전반적인 개발 흐름 담당. 📃<br>“선개발 후기록 빌드 유지 + Git 관리가 개발의 5할 이상!” | 플레이어 채팅 기능 개발, CI/CD 구축 및 담당, [POC](https://github.com/DungeonTalk/dungeontalk-backend/wiki/Home/_edit#dungeontalk%EC%9D%98-%EC%82%AC%EC%A0%84%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8poc) 진행
| 🧑🏻‍💻 이선민 | [sunm2n](https://github.com/sunm2n) | 기획과 개발, 영상 편집까지 맡은 다재다능한 열정 헌터. 🧘‍♂️<br>“뭐든지 맡겨만 주시면 다 해보겠습니다!” | 게임 기획, 게임 로직 개발, ERD 설계


<br/>

## TRPG란

- 플레이어가 게임 속 캐릭터가 되어 Game Master의 게임 진행에 따라 직접 스터리를 만들어가는 상상력 기반의 게임
- TRPG 게임의 본질
  - Role Play: 유저가 직접 게임 속 플레이어가 됩니다.
  - Story Telling: 플레이어가 직접 스토리를 만들어갑니다.
  - Game Master(GM): 게임 마스터가 게임을 진행합니다.
- 예시: 던전 앤 드래곤, 파라노이아, 쉐도우런, 스타워즈 RPG 등

<br/>

## TRPG 게임의 문제

- 게임을 이끌어 갈 게임마스터 섭외의 어려움
  - GM은 스토리를 준비하고, NPC를 연기하고, 규칙을 숙지해야 합니다.
  - 플레이어보다 훨씬 많은 시간과 노력이 필요합니다.
  - **해결을 위해 AI Game Master(GM)를 도입**
- 함께 플레이 할 플레이어 모집의 어려움
  - 단발성 세션은 가능해도, 장기 캠페인을 끝까지 가줄 멤버를 찾기는 매우 어렵습니다.
  - rulebook을 숙지해야 하는 문제가 있습니다.
  - **해결을 위해 WebSocket과 Redis(Valkey)를 도입**
- 다양하고 재미있는 게임 세계관 확보의 어려움
  - 추가 확장판이나 다른 시스템을 구매/학습해야 새로운 세계 경험을 할 수 있습니다.
  - GM 개인의 역량에 따라 세계의 깊이나 재미가 크게 달라집니다.
  - **RAG 기술 도입**

<br/>

## DungeonTalk 게임 플레이 방법
- 작성 예정 1
- 작성 예정 2

<br/>

## DungeonTalk의 세계관
- 작성 예정 1
- 작성 예정 2

<br/>

## DungeonTalk의 기능

### 실시간 채팅
- 작성 예정
- 작성 예정
- 관련 문서

<br/>

### 플레이어 매칭
- 작성 예정 1
- 작성 예정 2
- 관련 문서

<br/>

### 캐릭터 생성
- 작성 예정 1
- 작성 예정 2
- 관련 문서

<br/>

### 게임방/채팅방 관리
- 작성 예정 1
- 작성 예정 2
- 관련 문서

<br/>

### AI 게임마스터의 게임 진행
- 작성 예정 1
- 작성 예정 2
- 관련 문서

<br/>

### 회원 인증 및 권한 관리
- 작성 예정 1
- 작성 예정 2
- 관련 문서

<br/>


## DungeonTalk의 사전검증 절차(PoC)
- 작성 예정 1
- 작성 예정 2

<br/>


## DungeonTalk의 활용기술
- 작성 예정 1
- 작성 예정 2
- 작성 예정 3
- 관련 문서

<br/>

## 프로젝트는 어떻게 진행했나요?
* 프로젝트 전체 과정을 `GitHub` 내에서 관리하려고 노력했어요.
  * 백로그 등록 → Issue 등록 → Pull Request → CI/CD 동작 → 배포 완료 과정을 따랐어요.
* 효율적인 협업을 위해 컨벤션을 정했어요.
  * 그라운드 룰, 커밋 컨벤션, 이슈 컨벤션, PR 컨벤션 등 최대한 자세히 규칙을 정했어요.
  * 🔗 [커밋, 이슈, PR 컨벤션](https://github.com/DungeonTalk)


