# API 명세

## 개요
- **Base URL**: `/api/v1`
- **인증 방식**: JWT Bearer Token
- **Content-Type**: `application/json` (기본값)
- **문자 인코딩**: UTF-8

## API 카테고리
- **인증 (AUTH)**: 회원가입, 로그인, 로그아웃
- **메시징 (MSG)**: 채팅, 메시지 관리
- **채팅방 (ROOM)**: 채팅방 관리
- **사용자 (USER)**: 프로필, 친구 관리
- **알림 (NOTI)**: 알림 설정

---

## 인증 (AUTH)

### 회원가입
```
POST /auth/register
```

**Request Body:**
```json
{
  "loginId": "user1234",
  "password": "mypassword123",
  "nickname": "홍길동"
}
```

| 필드 | 타입 | 필수 | 설명 | 제약사항 |
|------|------|------|------|----------|
| loginId | string | O | 로그인 아이디 | 4-20자, 영문+숫자만 |
| password | string | O | 비밀번호 | 8-20자 |
| nickname | string | O | 닉네임 | 2-10자 |

**Response:**
```json
201 Created
{
  "userId": "usr_1a2b3c4d",
  "loginId": "user1234",
  "nickname": "홍길동",
  "userTag": "홍길동#1234"
}
```

**Error:**
```json
400 Bad Request
{
  "error": "LOGIN_ID_ALREADY_EXISTS",
  "message": "이미 사용 중인 로그인 아이디입니다"
}
```

### 로그인
```
POST /auth/login
```

**Request Body:**
```json
{
  "loginId": "user1234",
  "password": "mypassword123"
}
```

| 필드 | 타입 | 필수 | 설명 | 제약사항 |
|------|------|------|------|----------|
| loginId | string | O | 로그인 아이디 | 4-20자, 영문+숫자만 |
| password | string | O | 비밀번호 | 8-20자 |

**Response:**
```json
200 OK
{
  "userId": "usr_1a2b3c4d",
  "loginId": "user1234",
  "nickname": "홍길동",
  "userTag": "홍길동#1234",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error:**
```json
401 Unauthorized
{
  "error": "INVALID_CREDENTIALS",
  "message": "로그인 아이디 또는 비밀번호가 올바르지 않습니다"
}
```

### 로그아웃
```
POST /auth/logout
Authorization: Bearer {token}
```

**Request Body:** 없음

**Response:**
```json
200 OK
{
  "message": "로그아웃되었습니다"
}
```
