# 인증 API

## 개요
사용자 인증 및 토큰 관리 관련 API입니다.

## Base URL
- API: `/v1/auth`

## 엔드포인트

### 1. 로그인

#### API 로그인 (JSON)
```http
POST /v1/auth/login
```

**요청 Body:**
```json
{
  "name": "사용자명",
  "password": "비밀번호"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "로그인 성공",
  "data": {
    "accessToken": "JWT_ACCESS_TOKEN"
  }
}
```

#### 서버사이드 로그인 (폼 제출)
```http
POST /v1/auth/server-login
```

**요청:** `application/x-www-form-urlencoded`
- `name`: 사용자명
- `password`: 비밀번호

**응답:** 게임 페이지로 리다이렉트 (`/game`)

### 2. 토큰 재발급

```http
POST /v1/auth/refresh
```

**요청 Body:**
```json
{
  "refreshToken": "REFRESH_TOKEN"
}
```

**응답:**
```json
{
  "resultCode": "200",
  "msg": "토큰 재발급 성공",
  "data": {
    "accessToken": "NEW_JWT_ACCESS_TOKEN"
  }
}
```

### 3. 로그아웃

#### API 로그아웃 (JSON)
```http
POST /v1/auth/logout
```

**요청 헤더:**
- `Authorization`: `Bearer ACCESS_TOKEN` (선택)

**요청 쿠키:**
- `refreshToken`: 리프레시 토큰 (선택)
- `accessToken`: 액세스 토큰 (선택)

**응답:**
```json
{
  "resultCode": "200",
  "msg": "로그아웃 완료",
  "data": null
}
```

#### 서버사이드 로그아웃
```http
POST /v1/auth/server-logout
```

**응답:** 로그인 페이지로 리다이렉트 (`/login`)

## 인증 방식

### JWT 토큰
- **Access Token**: API 요청 시 `Authorization: Bearer <token>` 헤더 사용
- **Refresh Token**: 쿠키에 저장되어 자동으로 토큰 재발급에 사용

### 쿠키 관리
- 서버사이드 렌더링 시 토큰이 쿠키에 저장됩니다
- 로그아웃 시 모든 인증 관련 쿠키가 삭제됩니다

## 에러 응답

### 로그인 실패
```json
{
  "resultCode": "401",
  "msg": "로그인 실패",
  "data": null
}
```

### 토큰 만료
```json
{
  "resultCode": "401",
  "msg": "토큰이 만료되었습니다",
  "data": null
}
```

### 유효하지 않은 토큰
```json
{
  "resultCode": "401",
  "msg": "유효하지 않은 토큰입니다",
  "data": null
}
```