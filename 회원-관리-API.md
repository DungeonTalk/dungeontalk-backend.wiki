# 회원 관리 API

## 개요
회원가입, 회원 정보 조회 관련 API입니다.

## Base URL
- API: `/v1/member`

## 엔드포인트

### 1. 회원가입

```http
POST /v1/member/register
```

**요청 Body:**
```json
{
  "name": "사용자명",
  "password": "비밀번호",
  "nickname": "닉네임"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "회원가입이 정상적으로 완료되었습니다",
  "data": {
    "id": "member-uuid-123",
    "name": "사용자명",
    "nickname": "닉네임",
    "createdAt": "2024-01-15T10:30:00"
  }
}
```

**사용 예시:**
```bash
curl -X POST "http://localhost:8080/v1/member/register" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "testuser",
    "password": "password123",
    "nickname": "테스터"
  }'
```

### 2. 내 정보 조회

```http
GET /v1/member/status/me
```

**요청 헤더:**
- `Authorization`: `Bearer ACCESS_TOKEN` (필수)

**응답:**
```json
{
  "resultCode": "200",
  "msg": "사용자 정보 조회 완료",
  "data": {
    "memberId": "member-uuid-123",
    "name": "사용자명",
    "nickname": "닉네임",
    "hasCharacter": true,
    "characterInfo": {
      "characterId": "char-uuid-456",
      "characterName": "전사캐릭터",
      "level": 5,
      "race": "HUMAN"
    }
  }
}
```

**사용 예시:**
```bash
curl -X GET "http://localhost:8080/v1/member/status/me" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

## 에러 응답

### 회원가입 실패 - 중복 아이디/닉네임
```json
{
  "resultCode": "400",
  "msg": "이미 존재하는 아이디 또는 닉네임입니다",
  "data": null
}
```

### 인증되지 않은 사용자
```json
{
  "resultCode": "401",
  "msg": "인증되지 않은 사용자",
  "data": null
}
```

### 존재하지 않는 멤버
```json
{
  "resultCode": "404",
  "msg": "존재하지 않는 멤버",
  "data": null
}
```

## 보안 요구사항

### 회원가입
- `name`: 3-20자, 영문/숫자 조합
- `password`: 8자 이상, 특수문자 포함 권장
- `nickname`: 2-10자, 한글/영문 가능

### 인증
- 내 정보 조회는 JWT 토큰이 필요합니다
- 토큰에서 사용자 정보를 추출하여 조회합니다