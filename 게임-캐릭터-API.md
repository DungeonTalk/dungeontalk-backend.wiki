# 게임 캐릭터 API

## 개요
게임 캐릭터의 생성, 조회, 경험치 관리 관련 API입니다.

## Base URL
- V1 API: `/v1/characters`
- V2 API (인증 기반): `/v2/characters`, `/game/character`

## 엔드포인트

### 1. 캐릭터 생성

#### V1 - 기본 캐릭터 생성
```http
POST /v1/characters
```

**요청 Body:**
```json
{
  "memberId": "member-uuid-123",
  "name": "전사캐릭터",
  "race": "HUMAN"
}
```

#### V2 - 인증 기반 캐릭터 생성
```http
POST /v2/characters
POST /game/character
```

**요청 헤더:**
- `Authorization`: `Bearer ACCESS_TOKEN` (필수)

**요청 Body:**
```json
{
  "name": "마법사캐릭터",
  "race": "ELF"
}
```

**응답:**
```json
{
  "resultCode": "201",
  "msg": "캐릭터 생성 완료",
  "data": {
    "id": "char-uuid-456",
    "name": "전사캐릭터",
    "race": "HUMAN",
    "level": 1,
    "experience": 0,
    "strength": 10,
    "intelligence": 10,
    "dexterity": 10,
    "constitution": 10,
    "wisdom": 10,
    "charisma": 10,
    "memberId": "member-uuid-123"
  }
}
```

**사용 예시:**
```bash
# V1 API
curl -X POST "http://localhost:8080/v1/characters" \
  -H "Content-Type: application/json" \
  -d '{
    "memberId": "member-uuid-123",
    "name": "전사캐릭터",
    "race": "HUMAN"
  }'

# V2 API (인증 기반)
curl -X POST "http://localhost:8080/v2/characters" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{
    "name": "마법사캐릭터",
    "race": "ELF"
  }'
```

### 2. 캐릭터 조회

#### 캐릭터 기본 정보 조회
```http
GET /v1/characters/basic/{characterId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "캐릭터 조회 완료",
  "data": {
    "id": "char-uuid-456",
    "name": "전사캐릭터",
    "race": "HUMAN",
    "level": 5,
    "experience": 1250,
    "strength": 15,
    "intelligence": 10,
    "dexterity": 12,
    "constitution": 14,
    "wisdom": 10,
    "charisma": 11,
    "memberId": "member-uuid-123"
  }
}
```

#### 캐릭터 상세 정보 조회 (계산된 스탯 포함)
```http
GET /v1/characters/{characterId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "캐릭터 상세 조회 완료",
  "data": {
    "id": "char-uuid-456",
    "name": "전사캐릭터",
    "race": "HUMAN",
    "level": 5,
    "experience": 1250,
    "basicStats": {
      "strength": 15,
      "intelligence": 10,
      "dexterity": 12,
      "constitution": 14,
      "wisdom": 10,
      "charisma": 11
    },
    "calculatedStats": {
      "hp": 70,
      "mp": 30,
      "physicalAttack": 18,
      "magicalAttack": 12,
      "evasion": 15.5,
      "accuracy": 85.0,
      "diceBonus": 2.5
    },
    "memberId": "member-uuid-123"
  }
}
```

#### 멤버의 캐릭터 조회
```http
GET /v1/characters?memberId={memberId}
```

**사용 예시:**
```bash
curl -X GET "http://localhost:8080/v1/characters?memberId=member-uuid-123"
```

### 3. 종족 목록 조회

```http
GET /v1/characters/races
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "종족 목록 조회 완료",
  "data": ["HUMAN", "ELF", "DWARF", "ORC", "HALFLING"]
}
```

### 4. 캐릭터 존재 여부 확인

```http
GET /v1/characters/exists?memberId={memberId}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "캐릭터 존재 여부 확인 완료",
  "data": true
}
```

### 5. 경험치 관리

#### 캐릭터 경험치 추가
```http
POST /v1/characters/{characterId}/experience
```

**요청 Body:**
```json
{
  "experience": 100
}
```

#### V2 - 인증 기반 경험치 추가
```http
POST /v2/characters/my/experience
POST /game/character/my/experience
```

**요청 헤더:**
- `Authorization`: `Bearer ACCESS_TOKEN` (필수)

**요청 Body:**
```json
{
  "experience": 150
}
```

**응답 (레벨업 발생 시):**
```json
{
  "resultCode": "200",
  "msg": "경험치 추가 완료",
  "data": {
    "id": "char-uuid-456",
    "name": "전사캐릭터",
    "race": "HUMAN",
    "level": 6,
    "experience": 1400,
    "strength": 16,
    "intelligence": 10,
    "dexterity": 13,
    "constitution": 15,
    "wisdom": 10,
    "charisma": 11,
    "leveledUp": true,
    "gainedStatPoints": 1
  }
}
```

**사용 예시:**
```bash
# V1 API
curl -X POST "http://localhost:8080/v1/characters/char-uuid-456/experience" \
  -H "Content-Type: application/json" \
  -d '{"experience": 100}'

# V2 API (인증 기반)
curl -X POST "http://localhost:8080/v2/characters/my/experience" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{"experience": 150}'
```

### 6. 게임 결과 처리

```http
POST /v1/characters/game/result
```

**요청 Body:**
```json
{
  "characterId": "char-uuid-456",
  "worldId": "world-123",
  "success": true,
  "completionTime": 1800
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "게임 결과 처리 완료",
  "data": {
    "id": "char-uuid-456",
    "name": "전사캐릭터",
    "level": 6,
    "experience": 1500,
    "experienceGained": 200
  }
}
```

## 종족별 특성

### HUMAN (인간)
- 균형잡힌 스탯
- HP/MP 보정: 1.0배
- 공격력 보정: 1.0배

### ELF (엘프)
- 마법에 특화
- MP 보정: 1.2배
- 마법공격력 보정: 1.1배
- 회피율 보정: 1.1배

### DWARF (드워프)
- 물리 공격에 특화
- HP 보정: 1.1배
- 물리공격력 보정: 1.2배
- 방어력 보정: 1.1배

### ORC (오크)
- 전투에 특화
- 물리공격력 보정: 1.3배
- HP 보정: 1.1배
- 명중률 보정: 1.05배

### HALFLING (하플링)
- 민첩성에 특화
- 회피율 보정: 1.2배
- 크리티컬 확률 보정: 1.1배

## 에러 응답

### 캐릭터 없음
```json
{
  "resultCode": "404",
  "msg": "캐릭터 없음",
  "data": null
}
```

### 이미 캐릭터가 존재함
```json
{
  "resultCode": "400",
  "msg": "이미 캐릭터가 존재합니다",
  "data": null
}
```

### 잘못된 종족
```json
{
  "resultCode": "400",
  "msg": "잘못된 요청 (존재하지 않는 종족 등)",
  "data": null
}
```