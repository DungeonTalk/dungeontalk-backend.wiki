
<img width="1000" height="800" alt="ERD" src="https://github.com/user-attachments/assets/0060b326-9c42-45e5-ac99-d852077e07c4" />


<br/>

```mermaid
erDiagram
  %% =========================
  %% RDB (PostgreSQL)
  %% =========================
  MEMBER {
    string id PK
    datetime created_at
    datetime updated_at
    string name
    string nick_name
    string password
  }

  AUTH {
    string id PK
    datetime created_at
    datetime updated_at
    string access_token
    string token_type
    string refresh_token
    string email
    string member_id FK
  }

  %% 캐릭터(신규 스키마)
  CHARACTER {
    string id PK
    datetime created_at
    datetime updated_at
    string member_id FK
    int player_level
    int total_exp
    int unspent_points
    int str
    int dex
    int int
    int wil
    int wis
    int luk
    int race_type_id FK
  }

  %% 캐릭터(기존/대안 스키마)
  GAME_CHARACTER {
    string id PK
    datetime created_at
    datetime updated_at
    string member_id FK
    int player_level
    int total_exp
    int unspent_points
    int str
    int dex
    int int
    int wil
    int wis
    int luk
    int strength
    int dexterity
    int intelligence
    int willpower
    int wisdom
    int luck
    int race_id FK
  }

  RACE_STATS {
    string id PK
    datetime created_at
    datetime updated_at
    string race
    int hp
    int mp
    int health_points
    int mana_points
    int accuracy
    int dice_odds
    int evasion_rate
    int physical_attack
    int magic_attack
  }

  WORLD_TYPES {
    int id PK
    string code
    string display_name
    string description
    string game_settings
    boolean is_active
    int sort_order
    datetime created_at
    datetime updated_at
  }

  WORLD {
    int world_id PK
    string world_name
    int clear_exp
  }

  REQUEST_EXP {
    int level PK
    int request_next_level_exp
    int request_total_exp
  }

  %% RDB 관계
  MEMBER ||--o{ AUTH           : has
  MEMBER ||--o{ CHARACTER      : owns
  MEMBER ||--o{ GAME_CHARACTER : owns
  GAME_CHARACTER }o--|| RACE_STATS  : race_id_ref
  CHARACTER     }o--|| WORLD_TYPES : race_type_ref

  %% (선택) 캐릭터가 특정 월드 진행도를 가진다면 연결 가능
  %% CHARACTER }o--o{ WORLD : progress_in

  %% =========================
  %% MongoDB (채팅/AI 게임)
  %% =========================
  CHAT_ROOM {
    string id PK
    string name
    string room_type
    int max_participants
    string[] participants
    datetime created_at
    datetime updated_at
  }

  CHAT_MESSAGE {
    string id PK
    string room_id FK
    string sender_id
    string receiver_Id
    string content
    string message_type
    datetime created_at
    datetime updated_at
  }
 
  CHAT_ROOM_MEMBER {
     string id PK
     string room_id FK
     string member_id
     string status
     datetime joinedAt
     datetime updateAt
     datetime leftAt
  }

  AI_GAME_ROOM {
    string id PK
    string base_room_id
    string world_type
    string prompt
    string state
    string[] participants
    datetime created_at
    datetime updated_at
  }

  AI_GAME_MESSAGE {
    string id PK
    string ai_game_room_id FK
    string content
    string message_type
    int turn_number
    int message_order
    datetime created_at
  }

  CHAT_ROOM    ||--o{ CHAT_MESSAGE    : contains
  AI_GAME_ROOM ||--o{ AI_GAME_MESSAGE : contains

  %% =========================
  %% Cross-DB (논리 연결)
  %% =========================
  MEMBER ||--o{ CHAT_ROOM     : participants_ref
  MEMBER ||--o{ CHAT_MESSAGE  : sender_ref
  MEMBER ||--o{ AI_GAME_ROOM  : participants_ref
```

## 1) 전체 아키텍처 개요

### 1.1 목적과 분리 원칙
- 정합성·레퍼런스가 중요한 기준 데이터(회원, 캐릭터, 세계관 룰, 레벨 곡선) → PostgreSQL  
- 쓰기/읽기량 많고 시간순 스트림인 데이터(채팅/AI 대화 로그) → MongoDB  
- 실시간 접속·제한·일시 상태(동시 접속자 수, 매칭 등) → Redis/Valkey(개념)

<br/>  

### 1.2 데이터 수명주기와 일관성 모델
- RDB 데이터는 **장기 보존 + 강한 무결성(ACID)**이 목표.  
- MongoDB 대화 로그는 고속 쓰기 + 시간순 조회 + 파티셔닝/샤딩이 목표(최종적 일관성 허용).  
- 두 저장소를 논리 FK(예: sender_id = member.id)로 느슨히 연결 → 확장성과 장애격리 확보.

---

## 2) RDB(PostgreSQL) 도메인 설명

### 2.1 회원·인증: MEMBER, AUTH
- **MEMBER**: 사용자 계정의 기준 엔터티(식별자, 이름, 닉네임, 해시된 비밀번호, 생성/수정 시각).  
- **AUTH**: 인증 토큰/이메일을 보관. 통상 RefreshToken만 DB에 저장.

**설계 근거**  
- 토큰 수명, 로테이션, 무효화(블랙리스트) 관리가 용이.  
- 개인정보/인증정보를 계정과 느슨히 결합해 보안 사고시 영향 범위를 최소화.  

**운영 팁**  
- 이메일/닉네임은 `UNIQUE` + 필요시 `CITEXT`(대소문자 무시).  
- RefreshToken은 해시로 저장(유출 대비), 재발급 시 이전 토큰 폐기.  

<br/> 

### 2.2 캐릭터: CHARACTER & GAME_CHARACTER
- **공통 의도**: 플레이어 캐릭터의 레벨·경험치·능력치를 정합성 있게 관리.   

**핵심 필드**  
- 레벨/경험치: `player_level`, `total_exp`, `unspent_points`  
- 종족/세계관 연동: `race_type_id`(→ `WORLD_TYPES`) 또는 `race_id`(→ `RACE_STATS`)  

**설계 근거**  
- 캐릭터는 강한 무결성과 트랜잭션이 필요한 도메인(레벨업, 포인트 분배).  
- 종족/세계관 룰과 맞물리므로 참조 무결성이 중요.  

**운영 팁**  
- 중복 스키마는 표준 하나로 단일화(+ 마이그레이션 계획).  
- 능력치·경험치에 `CHECK (>=0)` 제약, 자주 조회하는 FK에 인덱스.  

<br/>

### 2.3 종족/스탯: RACE_STATS
- **역할**: 종족(또는 종족 템플릿)의 기본 스탯을 정의(HP/MP, 명중·회피, 물리/마법 공격 등).  
- **설계 근거**: 캐릭터 생성/레벨업시 기본치·보정치를 안정적으로 적용.  

**운영 팁**  
- “종족 타입 정의”와 “수치 템플릿”을 분리할지 여부를 도메인 언어로 명확히(예: RACE_TYPE, RACE_BASE_STATS).  
- 종족 코드에 `UNIQUE` 인덱스, 밸런스 패치 시 버전·시점 관리 고려.  

<br/>

### 2.4 세계관/월드: WORLD_TYPES, WORLD
- **WORLD_TYPES**: 게임 룰·테마의 템플릿(코드, 표시명, 설명, `game_settings`, 정렬/활성).  
- **WORLD**: 실제 운영되는 월드 인스턴스(이름, 클리어 보상 경험치 등).  

**설계 근거**  
- 타입과 인스턴스를 분리해 시즌·이벤트 운영과 재사용성 확보.  

**운영 팁**  
- `WORLD`에 `world_type_id` FK 두어 타입—인스턴스 관계를 명시.  
- 코드/표시명에 인덱스 → 관리 UI/운영 스크립트에서 빠른 조회.  

<br/>

### 2.5 필요 경험치: REQUEST_EXP
- **역할**: 레벨별 누적/다음 레벨 필요 EXP 정의.  
- **설계 근거**: 레벨업 계산을 RDB의 기준 테이블로 일원화하여, 코드 분기/하드코딩 리스크 제거.  

**운영 팁**  
- 시즌·월드별 밸런싱이 다르면 `world_type_id` 또는 `version` 컬럼으로 버전 관리.  

<br/>

### 2.6 RDB 관계와 무결성 요약
- `MEMBER` 1—N `CHARACTER` / `GAME_CHARACTER`  
- `GAME_CHARACTER` N—1 `RACE_STATS`  
- `CHARACTER` N—1 `WORLD_TYPES` (또는 `WORLD`까지 확장 가능)  
- 무결성: FK + `ON DELETE` 정책(회원 삭제 시 캐릭터/토큰 처리 전략) 명문화.  

---

## 3) NoSQL(MongoDB) 도메인 설명

### 3.1 채팅 방: CHAT_ROOM
- **역할**: 방의 메타(이름, 유형, 최대 인원, `participants[]`, 타임스탬프).  

**운영 팁**  
- 인덱스: `updated_at`(최근 순) 또는 `participants + updated_at`(내가 속한 방 목록).  
- 방 요약 필드 비정규화: `last_message_at`, `message_count` 등.  

<br/>

### 3.2 채팅 메시지: CHAT_MESSAGE
- **역할**: 방 단위의 시간순 스트림(`room_id`, `sender_id`, `content`, `type`, `created_at`).  
- **설계 근거**: 초고속 쓰기/읽기, 무한스크롤·페이지네이션에 최적.  

**운영 팁**  
- 인덱스: `{ room_id: 1, created_at: 1 }` 또는 `{ room_id: 1, _id: 1 }`(ObjectId 시간성 활용).  
- 저장량이 크면 샤딩: `hashed(room_id)` 추천(특정 방 핫스팟 분산).  
- 보존정책 있으면 `created_at` **TTL 인덱스**로 자동 정리.  

<br/>

### 3.3 AI 던전: AI_GAME_ROOM, AI_GAME_MESSAGE
- **역할**: AI가 마스터인 턴 진행형 대화.  
- **핵심**: `turn_number + message_order`로 순서/일관성 보장.  
- **설계 근거**: AI 응답과 플레이어 발화를 번갈아 쌓되, 동시성 환경에서도 순서가 틀어지지 않도록 **복합 인덱스/유니크 제약(앱 레벨)**을 둔다.  

**운영 팁**  
- 인덱스(필수): `{ ai_game_room_id: 1, turn_number: 1, message_order: 1 }`  
- 장면 전환/세션 상태는 `AI_GAME_ROOM.state/prompt`에 두고, 이벤트 아웃박스로 비동기 처리.  

<br/>

### 3.4 RDB—Mongo 논리 연결
- `participants[]`/`sender_id`는 **RDB의 `member.id`**를 논리적으로 참조.  
- **이유**: 물리 FK가 없으므로 서비스는 영속성 계층에서 검증/보정. 회원 삭제·정지 시 메시지 익명화 전략을 적용하기 쉽다.  

---

## 4) RDB vs NoSQL: 선택 근거 & 트레이드오프

### 4.1 RDB(PostgreSQL)를 쓰는 이유
- 강한 무결성/트랜잭션(ACID): 레벨업, 포인트 분배, 인벤토리 변화 같은 작업은 원자성이 필요.  
- 명확한 스키마/제약: FK/UNIQUE/CHECK로 도메인 규칙 자체를 DB 레벨에서 보장.  
- 조인/집계의 안정성: 운영/리포팅 관점에서 기준 테이블 집계가 수월.  

**Trade Off**: 스키마 변경의 유연성은 낮고, 폭발적 쓰기에는 비용↑ → 그래서 채팅은 분리.  

<br/>

### 4.2 NoSQL(MongoDB)를 쓰는 이유
- 문서 중심·스키마 유연: 대화 메시지·AI 로그는 필드가 늘고 변형이 잦다.  
- 쓰기/읽기 수평 확장: 샤딩으로 대량의 append-only 워크로드를 소화.  
- 시간순 조회 최적화: 단일 컬렉션에 쌓아 `room_id, created_at`로 슬라이싱하기 쉽다.  

**Trade Off**: 강한 조인/트랜잭션은 약함 → RDB와 논리 연결 + 애플리케이션 보정으로 보완.  

---

## 5) 예상 쿼리/인덱스(샘플 마인드맵)

### 5.1 RDB
- **회원의 캐릭터 목록**  
  ```sql
  SELECT * FROM character WHERE member_id = ? ORDER BY updated_at DESC;
  ```  
  → 인덱스: `(member_id, updated_at)`  

- **레벨업 계산**  
  ```sql
  SELECT request_next_level_exp FROM request_exp WHERE level = ?;
  ```  
  → PK/UNIQUE: `(level)`  

- **세계관별 캐릭터 분포**  
  ```sql
  SELECT world_type_id, COUNT(*) FROM character GROUP BY 1;
  ```  
  → 인덱스: `(world_type_id)`  

<br/>

### 5.2 Mongo
- **방 메시지 페이지**  
  ```js
  db.chat_message.find({room_id}).sort({created_at:1}).limit(N)
  ```  
  → 인덱스: `{room_id:1, created_at:1}`  

- **내가 속한 최근 방**  
  ```js
  db.chat_room.find({participants: userId}).sort({updated_at:-1})
  ```  
  → 인덱스: `{participants:1, updated_at:-1}`  

- **AI 턴 순서 보장 조회**  
  ```js
  db.ai_game_message.find({ai_game_room_id}).sort({turn_number:1, message_order:1})
  ```  
  → 인덱스(유니크 권장): `{ai_game_room_id:1, turn_number:1, message_order:1}`  

---

## 6) 운영·보안·확장 추가 고려사항

### 6.1 보안
- 비밀번호: **Argon2id/bcrypt**(충분한 비용), per-user salt + 서버 pepper.  
- 토큰: RefreshToken 해시 저장, 재발급 시 이전 토큰 폐기(로테이션).  
- 개인정보 파기: 회원 삭제 시 채팅 로그 가명화 또는 계정 비활성화 + 분리 보관.  

<br/>

### 6.2 데이터 품질
- `room_type`, `message_type`은 **ENUM/코드 테이블**로 표준화.  
- 이름/닉네임 유효성, 비속어 필터는 앱 레벨 밸리데이션 + 필요 시 DB `CHECK`.  

<br/>

### 6.3 성능/비용
- RDB엔 **읽기/쓰기 분리(리플리카)**, 주요 테이블 **파티셔닝**(필요시).  
- Mongo는 **샤딩 키 설계**(권장: `hashed(room_id)`), 핫스팟 분산, **TTL**로 장기 로그 비용 제어.  
- Redis는 접속자 수/레이트 리밋 등 휘발성 상태로만 사용(영속 데이터 금지).  

---

## 7) 정리
- 정합성 필요한 도메인(RDB)과 고속 스트림 도메인(NoSQL)을 분리해 각자의 강점을 극대화했다.  
- 턴·순서 보장(인덱스/유니크 키)으로 AI 게임 경험의 일관성을 확보했다.  
- 논리 FK·익명화 전략으로 개인정보·법적 리스크를 낮추고 장애 격리를 강화했다.  
- 확장을 고려한 구조다(시즌/세계관 버전, 방 요약 비정규화, 샤딩/TTL).


