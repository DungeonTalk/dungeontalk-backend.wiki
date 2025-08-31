# 스탯 API

## 개요
게임 캐릭터의 스탯 계산 관련 API입니다.

## Base URL
- API: `/v1/stat`

## 엔드포인트

### 1. 계산된 스탯 조회

```http
GET /v1/stat/{characterId}/calculated
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "스탯 계산 완료",
  "data": {
    "characterId": "char-uuid-123",
    "characterName": "전사캐릭터",
    "characterRace": "HUMAN",
    "characterLevel": 5,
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
      "diceBonus": 2.5,
      "criticalChance": 8.0,
      "defense": 12,
      "magicDefense": 8
    }
  }
}
```

**사용 예시:**
```bash
curl -X GET "http://localhost:8080/v1/stat/char-uuid-123/calculated"
```

## 스탯 계산 공식

### 종족별 기본 보정치

#### HUMAN (인간)
- **HP**: `(constitution * 5) + (level * 10)`
- **MP**: `(intelligence * 3) + (wisdom * 2) + (level * 5)`
- **물리공격력**: `strength + (dexterity * 0.5)`
- **마법공격력**: `intelligence + (wisdom * 0.5)`
- **회피율**: `dexterity * 1.2 + (level * 0.1)`
- **명중률**: `80 + (dexterity * 0.8) + (level * 0.5)`

#### ELF (엘프)
- **HP**: `(constitution * 4.5) + (level * 9)`
- **MP**: `(intelligence * 4) + (wisdom * 2.5) + (level * 7)` (마법 특화)
- **물리공격력**: `strength * 0.9 + (dexterity * 0.6)`
- **마법공격력**: `intelligence * 1.2 + (wisdom * 0.6)` (마법 특화)
- **회피율**: `dexterity * 1.4 + (level * 0.12)` (민첩성 특화)
- **명중률**: `82 + (dexterity * 0.9) + (level * 0.5)`

#### DWARF (드워프)
- **HP**: `(constitution * 6) + (level * 12)` (체력 특화)
- **MP**: `(intelligence * 2.5) + (wisdom * 2) + (level * 4)`
- **물리공격력**: `strength * 1.3 + (dexterity * 0.4)` (물리공격 특화)
- **마법공격력**: `intelligence * 0.8 + (wisdom * 0.4)`
- **회피율**: `dexterity * 0.9 + (level * 0.08)`
- **명중률**: `78 + (dexterity * 0.7) + (level * 0.6)`

#### ORC (오크)
- **HP**: `(constitution * 5.5) + (level * 11)`
- **MP**: `(intelligence * 2) + (wisdom * 1.5) + (level * 3)`
- **물리공격력**: `strength * 1.4 + (dexterity * 0.3)` (전투 특화)
- **마법공격력**: `intelligence * 0.7 + (wisdom * 0.3)`
- **회피율**: `dexterity * 0.8 + (level * 0.07)`
- **명중률**: `85 + (dexterity * 0.6) + (level * 0.7)` (명중률 특화)

#### HALFLING (하플링)
- **HP**: `(constitution * 4) + (level * 8)`
- **MP**: `(intelligence * 3.5) + (wisdom * 2.2) + (level * 5.5)`
- **물리공격력**: `strength * 0.8 + (dexterity * 0.8)`
- **마법공격력**: `intelligence + (wisdom * 0.6)`
- **회피율**: `dexterity * 1.5 + (level * 0.15)` (회피 특화)
- **명중률**: `83 + (dexterity * 1.0) + (level * 0.4)`

### 추가 계산 스탯

#### 크리티컬 확률
```
기본 5% + (dexterity * 0.2) + (luck * 0.1)
```

#### 방어력
```
(constitution * 0.8) + (strength * 0.3) + armor_bonus
```

#### 마법 방어력
```
(wisdom * 0.7) + (intelligence * 0.2) + magic_resistance_bonus
```

#### 주사위 보너스 (게임 내 확률 보정)
```
((strength + dexterity + intelligence) / 30) * luck_factor
```

## 스탯 상세 설명

### 기본 스탯

#### 힘 (Strength)
- 물리 공격력에 직접 영향
- 무거운 장비 착용 가능 여부
- 일부 액션의 성공률에 영향

#### 지능 (Intelligence)
- 마법 공격력의 기본값
- MP 계산에 사용
- 마법 학습 속도에 영향

#### 민첩성 (Dexterity)
- 회피율과 명중률에 큰 영향
- 크리티컬 확률 증가
- 이동 속도에 영향

#### 체질 (Constitution)
- HP 계산의 주요 요소
- 독성 저항 및 지구력
- 상태이상 저항력

#### 지혜 (Wisdom)
- MP 계산에 부분적으로 사용
- 마법 방어력에 영향
- 정신계 마법 저항

#### 매력 (Charisma)
- NPC와의 상호작용에 영향
- 리더십 관련 스킬 효과
- 일부 마법의 효과에 영향

### 계산된 스탯

#### HP (Hit Points)
- 캐릭터의 생명력
- 0이 되면 전투불능

#### MP (Magic Points)
- 마법 시전에 필요한 자원
- 스킬 사용에도 소모

#### 물리공격력
- 근접/원거리 무기 공격 시 기본 데미지

#### 마법공격력
- 마법 시전 시 기본 데미지

#### 회피율 (%)
- 적의 공격을 피할 확률
- 높을수록 생존력 증가

#### 명중률 (%)
- 공격이 적중할 확률
- 낮으면 공격이 빗나감

#### 크리티컬 확률 (%)
- 치명타 발생 확률
- 발생 시 데미지 1.5~2.0배

#### 주사위 보너스
- 게임 내 확률적 요소에 보정 적용
- 아이템 획득, 이벤트 성공률 등에 영향

## 레벨업과 스탯 성장

### 레벨업 시 스탯 증가
- 레벨 업 시 종족별로 다른 스탯 증가
- 기본적으로 모든 스탯이 1씩 증가
- 종족 특성에 따라 추가 증가량 존재

### 장비 보너스
- 장비 착용 시 해당 스탯에 보너스 적용
- 계산된 스탯에 직접 영향

### 버프/디버프 효과
- 임시적인 스탯 변화
- 마법, 아이템, 환경 효과 등

## 에러 응답

### 캐릭터 없음
```json
{
  "resultCode": "404",
  "msg": "캐릭터 없음 또는 종족 스탯 공식 없음",
  "data": null
}
```

### 잘못된 캐릭터 ID
```json
{
  "resultCode": "400",
  "msg": "잘못된 캐릭터 ID",
  "data": null
}
```

### 스탯 계산 오류
```json
{
  "resultCode": "500",
  "msg": "스탯 계산 중 오류가 발생했습니다",
  "data": null
}
```

## 사용 시나리오

### 캐릭터 생성 시
```bash
# 1. 캐릭터 생성
curl -X POST "http://localhost:8080/v1/characters" -d '...'

# 2. 생성된 캐릭터의 스탯 확인
curl -X GET "http://localhost:8080/v1/stat/char-uuid-123/calculated"
```

### 레벨업 후
```bash
# 1. 경험치 추가 (레벨업 발생)
curl -X POST "http://localhost:8080/v1/characters/char-uuid-123/experience" -d '{"experience": 500}'

# 2. 변경된 스탯 확인
curl -X GET "http://localhost:8080/v1/stat/char-uuid-123/calculated"
```

### 전투 시스템에서 활용
```javascript
// 공격력 계산
const attackPower = calculatedStats.physicalAttack + weaponDamage + buffs;

// 명중 판정
const hitRoll = Math.random() * 100;
const isHit = hitRoll <= calculatedStats.accuracy;

// 회피 판정
const evadeRoll = Math.random() * 100;
const isEvaded = evadeRoll <= targetStats.evasion;

// 크리티컬 판정
const critRoll = Math.random() * 100;
const isCritical = critRoll <= calculatedStats.criticalChance;
```