# 월드 API

## 개요
게임 세계관 및 월드 정보 관련 API입니다.

## Base URL
- 월드 조회: `/v1/worlds`
- 월드 타입 관리: `/v1/world-types`

## 엔드포인트

### 1. 월드 조회

#### 모든 월드 조회
```http
GET /v1/worlds
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "성공적으로 모든 월드를 불러왔습니다.",
  "data": [
    {
      "id": "world-001",
      "name": "에메랄드 숲",
      "description": "신비로운 요정들이 살고 있는 고대의 숲",
      "worldType": "FANTASY",
      "difficulty": "EASY",
      "recommendedLevel": 1,
      "maxLevel": 10,
      "environment": {
        "climate": "TEMPERATE",
        "terrain": "FOREST",
        "timeOfDay": "DAY"
      },
      "rewards": {
        "baseExperience": 50,
        "bonusExperience": 25,
        "possibleItems": [
          "나무 검", "요정의 가루", "치유 물약"
        ]
      },
      "isActive": true
    },
    {
      "id": "world-002",
      "name": "네온 메트로폴리스",
      "description": "사이버네틱 기술이 발달한 미래 도시",
      "worldType": "CYBERPUNK",
      "difficulty": "HARD",
      "recommendedLevel": 15,
      "maxLevel": 25,
      "environment": {
        "climate": "URBAN",
        "terrain": "CITY",
        "timeOfDay": "NIGHT"
      },
      "rewards": {
        "baseExperience": 200,
        "bonusExperience": 100,
        "possibleItems": [
          "사이버 임플란트", "에너지 셀", "해킹 툴"
        ]
      },
      "isActive": true
    }
  ]
}
```

**사용 예시:**
```bash
curl -X GET "http://localhost:8080/v1/worlds"
```

### 2. 월드 타입 관리

#### 활성화된 월드 타입 조회
```http
GET /v1/world-types
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "활성화된 월드 타입 조회 성공",
  "data": [
    {
      "id": 1,
      "code": "FANTASY",
      "name": "판타지",
      "description": "마법과 모험이 가득한 판타지 세계",
      "characteristics": [
        "마법 시스템",
        "다양한 종족",
        "던전 탐험",
        "몬스터 전투"
      ],
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00"
    },
    {
      "id": 2,
      "code": "CYBERPUNK",
      "name": "사이버펑크",
      "description": "하이테크 저라이프의 미래 세계",
      "characteristics": [
        "사이버네틱 강화",
        "해킹 시스템",
        "기업 간 전쟁",
        "네트워크 침입"
      ],
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00"
    }
  ]
}
```

#### 특정 월드 타입 조회 (ID)
```http
GET /v1/world-types/{id}
```

#### 특정 월드 타입 조회 (코드)
```http
GET /v1/world-types/code/{code}
```

**사용 예시:**
```bash
# ID로 조회
curl -X GET "http://localhost:8080/v1/world-types/1"

# 코드로 조회
curl -X GET "http://localhost:8080/v1/world-types/code/FANTASY"
```

### 3. 관리자 기능

#### 월드 타입 생성 (관리자)
```http
POST /v1/world-types/admin
```

**요청 Body:**
```json
{
  "code": "HORROR",
  "name": "호러",
  "description": "공포와 긴장감이 넘치는 어둠의 세계",
  "characteristics": [
    "생존 시스템",
    "공포 요소",
    "제한된 자원",
    "심리적 압박"
  ]
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "월드 타입 생성 완료",
  "data": {
    "id": 3,
    "code": "HORROR",
    "name": "호러",
    "description": "공포와 긴장감이 넘치는 어둠의 세계",
    "isActive": true
  }
}
```

#### 월드 타입 수정 (관리자)
```http
PUT /v1/world-types/admin/{id}
```

**요청 Body:**
```json
{
  "name": "판타지 모험",
  "description": "더욱 스릴 넘치는 판타지 모험",
  "characteristics": [
    "고도화된 마법",
    "전설의 아이템",
    "에픽 퀘스트"
  ]
}
```

#### 월드 타입 활성화/비활성화 토글
```http
PATCH /v1/world-types/admin/{id}/toggle
```

#### 월드 타입 삭제 (관리자)
```http
DELETE /v1/world-types/admin/{id}
```

#### 전체 월드 타입 조회 (관리자)
```http
GET /v1/world-types/admin
```

**응답:** (비활성화된 타입도 포함)
```json
{
  "resultCode": "200",
  "msg": "전체 월드 타입 조회 성공",
  "data": [
    {
      "id": 1,
      "code": "FANTASY",
      "name": "판타지",
      "isActive": true
    },
    {
      "id": 4,
      "code": "WESTERN",
      "name": "서부",
      "isActive": false
    }
  ]
}
```

## 월드 타입 상세 설명

### FANTASY (판타지)
- **테마**: 중세 판타지, 마법과 검
- **특징**: 
  - 다양한 마법 시스템
  - 엘프, 드워프 등 여러 종족
  - 던전과 드래곤
  - 고대 유물과 전설
- **추천 레벨**: 1-50
- **주요 활동**: 퀘스트, 던전 탐험, 마법 연구

### CYBERPUNK (사이버펑크)
- **테마**: 미래 도시, 사이버네틱
- **특징**:
  - 첨단 기술과 빈부격차
  - 해킹과 데이터 침입
  - 거대 기업들의 세력 다툼
  - 인간과 기계의 융합
- **추천 레벨**: 10-60
- **주요 활동**: 해킹 미션, 기업 침입, 사이버 전투

### HORROR (호러)
- **테마**: 공포, 생존, 미스터리
- **특징**:
  - 제한된 자원으로 생존
  - 심리적 공포 요소
  - 예측 불가능한 위협
  - 어둠 속의 비밀 탐구
- **추천 레벨**: 5-40
- **주요 활동**: 생존, 미스터리 해결, 괴물 회피

### MEDIEVAL (중세)
- **테마**: 역사적 중세 시대
- **특징**:
  - 현실적인 중세 설정
  - 정치적 음모와 전쟁
  - 기사도와 명예
  - 성과 왕국의 정치
- **추천 레벨**: 1-45
- **주요 활동**: 정치적 퀘스트, 전투, 외교

### MODERN (현대)
- **테마**: 현대 사회와 일상
- **특징**:
  - 현실적인 현대 설정
  - 실제 도시와 환경
  - 현대적 문제 해결
  - 기술과 사회의 관계
- **추천 레벨**: 1-30
- **주요 활동**: 현실적 문제 해결, 사회적 상호작용

## 월드 난이도 시스템

### EASY (쉬움)
- 초보자 친화적
- 관대한 실패 허용
- 명확한 목표 제시

### NORMAL (보통)
- 표준적인 도전 수준
- 균형잡힌 위험과 보상

### HARD (어려움)
- 숙련된 플레이어 대상
- 높은 전략적 사고 요구

### EXTREME (극한)
- 전문가 수준
- 매우 높은 난이도와 보상

## 환경 시스템

### 기후 (Climate)
- **TEMPERATE**: 온대 기후
- **TROPICAL**: 열대 기후
- **ARCTIC**: 극지 기후
- **DESERT**: 사막 기후
- **URBAN**: 도시 환경

### 지형 (Terrain)
- **FOREST**: 숲
- **MOUNTAIN**: 산악
- **PLAINS**: 평원
- **CITY**: 도시
- **UNDERGROUND**: 지하

### 시간대 (Time of Day)
- **DAY**: 낮
- **NIGHT**: 밤
- **DAWN**: 새벽
- **DUSK**: 황혼

## 보상 시스템

### 경험치 계산
```
총 경험치 = 기본 경험치 + 보너스 경험치 + 난이도 보정 + 레벨 차이 보정
```

### 아이템 드롭 확률
- 월드별로 고유한 아이템 풀
- 난이도에 따른 드롭률 조정
- 플레이어 레벨과 연동

## 사용 시나리오

### 게임 시작 전 월드 선택
```bash
# 1. 사용 가능한 월드 목록 조회
curl -X GET "http://localhost:8080/v1/worlds"

# 2. 월드 타입별 특성 확인
curl -X GET "http://localhost:8080/v1/world-types"

# 3. 특정 월드 타입 상세 정보
curl -X GET "http://localhost:8080/v1/world-types/code/FANTASY"
```

### 매칭 시스템과 연동
```bash
# 선택한 월드 타입으로 매칭 참가
curl -X POST "http://localhost:8080/v1/match/join" \
  -d '{"memberId": "user123", "worldTypeCode": "FANTASY"}'
```

### AI 게임룸 생성 시
```bash
# 특정 월드 타입으로 게임룸 생성
curl -X POST "http://localhost:8080/v1/aichat/rooms" \
  -d '{"worldType": "CYBERPUNK", "title": "사이버 미션"}'
```

## 에러 응답

### 월드 없음
```json
{
  "resultCode": "404",
  "msg": "월드를 찾을 수 없습니다",
  "data": null
}
```

### 비활성화된 월드 타입
```json
{
  "resultCode": "400",
  "msg": "비활성화된 월드 타입입니다",
  "data": null
}
```

### 관리자 권한 필요
```json
{
  "resultCode": "403",
  "msg": "관리자 권한이 필요합니다",
  "data": null
}
```

### 중복된 월드 타입 코드
```json
{
  "resultCode": "400",
  "msg": "이미 존재하는 월드 타입 코드입니다",
  "data": null
}
```