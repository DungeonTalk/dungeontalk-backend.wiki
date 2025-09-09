
## DungeonTalk 은 어떤 서비스인가요?

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/788bcb23-ba7c-4e55-a61e-bc6ff681627e" />

- DungeonTalk은 AI와 함께 즐기는 TRPG(테이블탑 롤플레잉 게임) 플랫폼입니다. 
- 플레이어는 판타지 세계, 좀비 아포칼립스 세계 등의 세계관을 선택하여 AI 게임마스터와 실시간 채팅을 통해 스토리를 만들어가며 게임을 즐길 수 있습니다.

<br/>

## DungeonTalk 팀원 소개 및 역할

| 이름    | GitHub URL | 소개 메시지 | 역할
|:------:|:---:|:---:|:---:|
| 김&#x2060;형&#x2060;년 | [BroYears](https://github.com/BroYears) | DungeonTalk 프로젝트의 겜돌이 팀장. <br>“기획과 디자인은 저에게 맡겨주십시오!” | 팀 리딩, 게임 기획 & 설계, UI 설계 |
| 류&#x2060;성&#x2060;열 | [passionryu](https://github.com/passionryu) | 열정과 체력은 문제없다! 열정만땅 개발자. <br>“캐싱과 인증에 대한 이슈는 걱정마세요!” | 인증 & 인가 + 보안 & 장애 대응 시스템 구축, [PoC](https://github.com/DungeonTalk/dungeontalk-backend/wiki/Home/_edit#dungeontalk%EC%9D%98-%EC%82%AC%EC%A0%84%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8poc) 진행 |
| 유&#x2060;종&#x2060;명 | [YuJM](https://github.com/YuJM) | 팀에 혁신적인 솔루션을 제안하는 Tech PM. <br>“Poc 진행해보자~! 이렇게 해보는 건 어때?” | 프로젝트 관리, 기술 전략 관리, 프론트엔드 |
| 문&#x2060;준&#x2060;원 | [moonjun1](https://github.com/moonjun1) | AI에 취했지만 기능 구현에 탁월한 도라에몽. <br>“AI 너무 좋은데요? AI 쪽은 제가 할게요!” | AI RAG 서비스와 Matching 서비스 개발, [PoC](https://github.com/DungeonTalk/dungeontalk-backend/wiki/Home/_edit#dungeontalk%EC%9D%98-%EC%82%AC%EC%A0%84%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8poc) 진행 |
| 하&#x2060;민&#x2060;성 | [codesche](https://github.com/codesche) | 문서와 규칙을 좋아하는 설계자. <br>“선개발 후기록 빌드, 개발자취는 남기자!” | 플레이어 채팅 기능 개발, CI/CD 구축, [PoC](https://github.com/DungeonTalk/dungeontalk-backend/wiki/Home/_edit#dungeontalk%EC%9D%98-%EC%82%AC%EC%A0%84%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8poc) 진행 |
| 이&#x2060;선&#x2060;민 | [sunm2n](https://github.com/sunm2n) | 기획과 개발, 영상 편집까지 맡은 열정 헌터. <br>“뭐든 맡겨만 주시면 다 해보겠습니다!” | 게임 기획, 게임 로직 개발, ERD 설계 |

<br/>

## DungeonTalk 시연영상 + 게임 설명

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/ea64303d-2ada-486d-b287-939ce7e2d32e" />

- 로그인을 한 다음 세계관을 선택합니다.
- 세계관 선택 후 캐릭터를 생성합니다.
- 캐릭터 생성 후 매칭 시작 버튼을 누른 다음 게임방 정원(3명)이 다 찰 때까지 대기합니다.
- 정원이 다 차면 3명의 플레이어는 게임방에 자동 입장되며 본격적으로 게임을 시작합니다.
- 게임에 흥미를 더해줌과 동시에 원활한 게임 진행을 위해 타임 어택 규칙(15분)을 적용하였습니다.
- 링크: https://youtu.be/ZYNgE8trn2k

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
  - **문제해결을 위해 AI Game Master(GM)를 도입하였습니다.**
- 함께 플레이 할 플레이어 모집의 어려움
  - 단발성 세션은 가능해도, 장기 캠페인을 끝까지 가줄 멤버를 찾기는 매우 어렵습니다.
  - rulebook을 숙지해야 하는 문제가 있습니다.
  - **문제해결을 위해 WebSocket과 Redis(Valkey)를 도입하였습니다.**
- 다양하고 재미있는 게임 세계관 확보의 어려움
  - 추가 확장판이나 다른 시스템을 구매/학습해야 새로운 세계 경험을 할 수 있습니다.
  - GM 개인의 역량에 따라 세계의 깊이나 재미가 크게 달라집니다.
  - **문제해결을 위해 RAG 기술 도입하였습니다.**

<br/>

## DungeonTalk의 세계관

<table>
  <tr>
    <td><img width="500" height="250"  alt="판타지세계관" src="https://github.com/user-attachments/assets/bf1cd729-616a-4712-b21a-3d646191618b" /></td>
    <td><img width="500" height="250"  alt="좀비 아포칼립스 세계관" src="https://github.com/user-attachments/assets/6e980e00-be6a-476b-97a3-56c429397257" />
  </tr>
</table>

- 플레이어는 판타지 세계관과 좀비 아포칼립스 세계관 중 하나를 선택하여 게임을 진행합니다.

<br/>

## DungeonTalk의 기능

### 캐릭터 생성

<table>
  <tr>
    <td><img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/6dd6f671-42a6-4a69-8982-cf596ec3f9f3" /></td>
    <td><img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/1382d03d-4cc5-4cf0-9d1d-8e5f29008f53" />
</td>
  </tr>
</table>

- 게임 진행에 필요한 캐릭터를 생성합니다.
- 엘프, 인간, 드워프 중 하나를 선택한 다음 "캐릭터 생성하고 게임 시작" 버튼을 클릭합니다.

<br/>

### 플레이어 매칭

<table>
  <tr>
    <td><img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/27fec6fa-94dc-489d-9ab0-3c85d4b9c6fa" /></td>
    <td><img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/3e0fe9a8-b301-483a-993d-f02f1804c2e4" /></td>
  </tr>
</table>

- 먼저 대기하고 있는 플레이어가 우선적으로 매칭이 됩니다.
- 3명의 플레이어가 모이면 게임이 시작됩니다.

<br/>

### 게임 진행

<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/f562f2c5-8701-4fa1-8615-526f743f56a8" />

<table>
  <tr>
    <td><img width="350" height="500" alt="image" src="https://github.com/user-attachments/assets/a2540b9e-9c24-4f96-b9c5-b0c002b74727" /></td>
    <td><img width="350" height="500" alt="image" src="https://github.com/user-attachments/assets/c39ff458-bc9c-4dec-8e04-5f63bdc2b44e" /></td>
</table>

- 제한 시간 안에 클리어를 해야 합니다.
- 참가한 플레이어들과 자유롭게 채팅을 할 수 있습니다.
- 실시간 브로드캐스팅되며 비속어는 자동으로 Block 처리됩니다.

<br/>

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d4304eaf-c874-4394-848a-16764a20c087" />
<table>
  <tr>
    <td><img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/10797189-331b-48b5-83e5-1e2b3b1ab5e9" />
</td>
    <td><img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/42493c95-0586-4eab-9f12-e18f3d0f4b6e" /></td>
  </tr>
</table>

- AI 게임 마스터가 진행할 수 있도록 플레이어는 자신이 취할 행동을 AI 채팅 창에 입력합니다.
- 입력 후 `AI 응답 요청` 버튼을 클릭하면 AI가 응답을 생성하게 되며 참가 플레이어들은 대기합니다.
- AI 게임 마스터가 응답을 하면 플레이어들은 응답 내용에 맞춰서 다음 행동을 결정할 수 있습니다.

<br/>

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/e24f6a86-6005-4ca7-aa96-8543e63412ce" />

- 제한시간 내에 게임을 클리어하면 자동으로 게임이 종료됩니다.

<br/>

## DungeonTalk의 공략

### 좀비 아포칼립스 세계관 공략
- 게임 목표: 통신탑에 있는 신호기를 재부팅한 다음 뉴캠프로 돌아온다.
- 플레이어는 총 3명으로 구성된다.
- 뉴캠프를 떠나기 전에 장비들을 챙긴다.
  - 일본도, AK47, 권총, 기타 등등
- 사이오닉 에너지, 암흑 에너지, 화염 에너지를 활용하여 좀비와 워커(특수 좀비)들을 제거하면 게임 진행이 더 빨라질 수 있다.

<br/>

### 판타지 세계관 공략
- 게임 목표: 유물 얻기
- 플레이어는 총 3명으로 구성된다.
- 처음 시작할 때 특정 인원들에게 역할을 부여한다.
- 팀원들이 사이오닉 에너지, 암흑 에너지 그리고 달빛의 힘을 활용할 수 있도록 한다.

<br/>

## DungeonTalk의 사전검증 절차(PoC)

### PoC 진행 내용
Repository | Description | Link
-- | -- | --
python-ai-model | 던전톡에 사용하는 Fast API(ai 응답 정리) RAG  | https://github.com/DungeonTalk/python-ai-model
POC-Master-Slave-Sentinel | (POC) Master/Slave/Sentinel 구성  | https://github.com/DungeonTalk/POC-Master-Slave-Sentinel
Python-Spring | Python-Spring 연결 예시  | https://github.com/DungeonTalk/Python-Spring
poc-local-RAG | 로컬 RAG 테스트 | https://github.com/DungeonTalk/poc-local-RAG
poc-a | (POC) 샘플 | https://github.com/DungeonTalk/poc-a
poc-dice | TRPG 주사위 로직 샘플  | https://github.com/DungeonTalk/poc-dice
poc-querydsl-test | QueryDSL 데모 프로젝트 | https://github.com/DungeonTalk/poc-querydsl-test
poc-n8n-test | n8n 테스트  | https://github.com/DungeonTalk/poc-n8n-test
poc-test-websocket | STOMP + WebSocket 활용 | https://github.com/DungeonTalk/poc-test-websocket
poc-c | (POC) 샘플 | https://github.com/DungeonTalk/poc-c
poc-b | (POC) 샘플 | https://github.com/DungeonTalk/poc-b

### 요약

- 게임 + AI 서비스라는 처음 접해보는 낯선 도메인 때문에 개발 진행에 앞서 사전검증 절차가 필요했습니다.
- 개발에 착수하기 전, 4일간 PoC 과정을 진행하였습니다(PoC - Proof of Concept).
- 11번의 테스트를 진행
- 진행 절차
  - STEP 1: 테스트 할 기술 후보군 선정
  - STEP 2: 테스트 프로젝트를 통한 기술 검증 & 데이터 수집
  - STEP 3: PoC 결과를 통한 기술 적용 여부 판단
- 효과: **'감'**이 아닌 PoC 데이터의 직접적인 검증으로 확실성을 보장

<br/>

## DungeonTalk의 협업 가이드

<table>
  <tr>
    <td><img width="450" height="350" alt="PR 컨벤션" src="https://github.com/user-attachments/assets/4fd51cc2-9987-4ed7-a946-8aa89846489e" /></td>
    <td><img width="450" height="350" alt="커밋 컨벤션" src="https://github.com/user-attachments/assets/48f17e85-8d11-475f-bc95-0d9276fa38c3" /></td>
  </tr>
</table>

<table>
  <tr>
    <td><img width="450" height="350" alt="이슈 유형" src="https://github.com/user-attachments/assets/788570e7-00f5-4013-9ed1-8b4b759a8e2c" /></td>
    <td><img width="450" height="350" alt="이슈 내용 유형" src="https://github.com/user-attachments/assets/986867f8-e2f1-4c9f-93ac-052feb68ef5d" /></td>
  </tr>
</table>

- 커밋 컨벤션, 이슈 컨벤션, PR 컨벤션 정하여 일관된 개발 흐름 유지
- 분기 브랜치 생성시 `feature/dgt-99` 형태로 작성 (dgt-dungeontlak의 약자)
- Git Flow 활용한 브랜치 전략

<br/>

## 프로젝트는 어떻게 진행했나요?
* 프로젝트 전체 과정을 `GitHub` 내에서 관리하려고 노력했어요.
  * 백로그 등록 → Issue 등록 → Pull Request → CI/CD 동작 → 배포 완료 과정을 따랐어요.
* 효율적인 협업을 위해 컨벤션을 정했어요.
  * 그라운드 룰, 커밋 컨벤션, 이슈 컨벤션, PR 컨벤션 등 최대한 자세히 규칙을 정했어요.
  * 🔗 [커밋, 이슈, PR 컨벤션](https://github.com/DungeonTalk/dungeontalk-backend/wiki/%F0%9F%93%9C-%ED%98%91%EC%97%85-%EA%B0%80%EC%9D%B4%EB%93%9C)


