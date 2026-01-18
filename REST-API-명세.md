# API 명세

## 개요

- **Base URL**: `/api/{version}` (version : v1, v2 ...)
- **인증 방식**: JWT Bearer Token
- **Content-Type**: `application/json` (기본값)

## 공통 응답 형식

모든 API는 다음 형식으로 응답합니다.

**성공 응답:**

```json
{
  "result": "SUCCESS",
  "data": {
    // API별 응답 데이터
  },
  "error": null
}
```

**에러 응답:**

```json
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지"
  }
}
```

## 페이지네이션

목록 조회 API에서는 다음 공통 파라미터를 사용합니다.

**Query Parameters:**

| 파라미터 | 타입   | 필수 | 설명             | 제약사항              |
| -------- | ------ | ---- | ---------------- | --------------------- |
| limit    | number | X    | 최대 조회 개수   | 기본값: 20, 최대: 100 |
| offset   | number | X    | 건너뛸 항목 개수 | 기본값: 0             |

**Response:**

```json
{
  "result": "SUCCESS",
  "data": {
    "content": [
      // 목록 데이터
    ],
    "hasNext": true
  },
  "error": null
}
```

## API 카테고리

- **인증 (AUTH)**: 회원가입, 로그인, 로그아웃
- **사용자 (USER)**: 프로필, 친구 관리
- **채팅 (CHAT)**: 채팅방 관리, 메시지 관리
- **알림 (NOTI)**: 알림 설정

---

## 인증 (AUTH)

### 로그인 아이디 중복 체크

---

```
GET /auth/check-login-id
```

**Query Parameters:**

| 파라미터 | 타입   | 필수 | 설명          | 제약사항            |
| -------- | ------ | ---- | ------------- | ------------------- |
| loginId  | string | O    | 로그인 아이디 | 4-20자, 영문+숫자만 |

**Response:**

```json
200 OK
{
  "result": "SUCCESS",
  "data": {
    "available": true
  },
  "error": null
}
```

**Error:**

```json
400 Bad Request
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "INVALID_INPUT",
    "message": "로그인 아이디 형식이 올바르지 않습니다"
  }
}
```

### 회원가입

---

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

| 필드     | 타입   | 필수 | 설명          | 제약사항            |
| -------- | ------ | ---- | ------------- | ------------------- |
| loginId  | string | O    | 로그인 아이디 | 4-20자, 영문+숫자만 |
| password | string | O    | 비밀번호      | 8-20자              |
| nickname | string | O    | 닉네임        | 2-10자              |

**Response:**

```json
201 Created
{
  "result": "SUCCESS",
  "data": {
    "userId": "usr_1a2b3c4d",
    "loginId": "user1234",
    "nickname": "홍길동",
    "userTag": "홍길동#1234"
  },
  "error": null
}
```

**Error:**

```json
400 Bad Request
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "DUPLICATED_RESOURCE",
    "message": "이미 사용 중인 로그인 아이디입니다"
  }
}
```

### 로그인

---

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

| 필드     | 타입   | 필수 | 설명          | 제약사항            |
| -------- | ------ | ---- | ------------- | ------------------- |
| loginId  | string | O    | 로그인 아이디 | 4-20자, 영문+숫자만 |
| password | string | O    | 비밀번호      | 8-20자              |

**Response:**

```json
200 OK
{
  "result": "SUCCESS",
  "data": {
    "userId": "usr_1a2b3c4d",
    "loginId": "user1234",
    "nickname": "홍길동",
    "userTag": "홍길동#1234",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "error": null
}
```

**Error:**

```json
401 Unauthorized
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "로그인 아이디 또는 비밀번호가 올바르지 않습니다"
  }
}
```

### 로그아웃

---

```
POST /auth/logout
Authorization: Bearer {token}
```

**Request Body:** 없음

**Response:**

```json
200 OK
{
  "result": "SUCCESS",
  "data": {
    "message": "로그아웃되었습니다"
  },
  "error": null
}
```

---

## 사용자 (USER)

### 내 프로필 조회

---

```
GET /users/@me
Authorization: Bearer {token}
```

**Request Body:** 없음

**Response:**

```json
200 OK
{
  "result": "SUCCESS",
  "data": {
    "userId": "usr_1a2b3c4d",
    "loginId": "user1234",
    "nickname": "홍길동",
    "userTag": "홍길동#1234",
    "profileMessage": "안녕하세요!"
  },
  "error": null
}
```

### 사용자 프로필 조회

---

```
GET /users/{userId}
Authorization: Bearer {token}
```

**Path Parameters:**

| 파라미터 | 타입   | 필수 | 설명             |
| -------- | ------ | ---- | ---------------- |
| userId   | string | O    | 조회할 사용자 ID |

**Response:**

```json
200 OK
{
  "result": "SUCCESS",
  "data": {
    "userId": "usr_5e6f7g8h",
    "nickname": "김철수",
    "userTag": "김철수#5678",
    "profileMessage": "코딩 중..."
  },
  "error": null
}
```

**Error:**

```json
404 Not Found
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "존재하지 않는 사용자입니다"
  }
}
```

---

## 채팅 (CHAT)

### 채팅방 생성

---

```
POST /chats
Authorization: Bearer {token}
```

> **채팅방 타입:**
>
> - self: 혼자만의 채팅방 (participantIds 0명)
> - direct: 1:1 채팅 (participantIds 1명)
> - group: 그룹 채팅 (participantIds 2명 이상)
>
> **중복 정책:**
>
> - self와 direct 채팅은 동일한 참여자 간 하나만 유지됩니다. 이미 존재하는 경우 기존 채팅방 정보를 반환합니다. (200 OK)
> - group 채팅은 중복 허용됩니다. 동일한 참여자로 여러 그룹 채팅방을 만들 수 있습니다.

**Request Body:**

```json
{
  "participantIds": ["usr_5e6f7g8h"]
}
```

| 필드           | 타입   | 필수 | 설명                                | 제약사항                                                    |
| -------------- | ------ | ---- | ----------------------------------- | ----------------------------------------------------------- |
| participantIds | array  | O    | 참여자의 사용자 ID 배열 (본인 제외) | 빈 배열 가능 (self 채팅)                                    |
| channelName    | string | X    | 채팅방 이름                         | group 채팅만 사용 가능, 미입력 시 참여자 이름으로 자동 생성 |

**Response:**

```json
201 Created
{
  "result": "SUCCESS",
  "data": {
    "channelId": "chat_1a2b3c4d",
    "type": "direct",  // self(혼자), direct(1:1), group(그룹)
    "channelName": null,
    "participants": [
      {
        "userId": "usr_1a2b3c4d",
        "nickname": "홍길동",
        "userTag": "홍길동#1234"
      },
      {
        "userId": "usr_5e6f7g8h",
        "nickname": "김철수",
        "userTag": "김철수#5678"
      }
    ]
  },
  "error": null
}
```

> **참고**: `participants` 배열에는 본인(요청자)을 포함한 모든 참여자가 포함됩니다.

### 내 채팅방 목록 조회

---

```
GET /chats
Authorization: Bearer {token}
```

**Query Parameters:**

- `limit`, `offset`: 페이지네이션 파라미터

**Response:**

```json
200 OK
{
  "result": "SUCCESS",
  "data": {
    "content": [
      {
        "channelId": "chat_1a2b3c4d",
        "type": "direct",
        "channelName": null,
        "participants": [
          {
            "userId": "usr_1a2b3c4d",
            "nickname": "홍길동",
            "userTag": "홍길동#1234"
          },
          {
            "userId": "usr_5e6f7g8h",
            "nickname": "김철수",
            "userTag": "김철수#5678"
          }
        ],
        "lastMessage": {
          "messageId": "msg_1a2b3c4d",
          "senderId": "usr_5e6f7g8h",
          "senderNickname": "김철수",
          "content": "안녕하세요!",
          "timestamp": "2026-01-17T10:30:00Z"
        },
        "unreadCount": 3
      },
      {
        "channelId": "chat_9z8y7x6w",
        "type": "self",
        "channelName": null,
        "participants": [
          {
            "userId": "usr_1a2b3c4d",
            "nickname": "홍길동",
            "userTag": "홍길동#1234"
          }
        ],
        "lastMessage": {
          "messageId": "msg_5f4e3d2c",
          "senderId": "usr_1a2b3c4d",
          "senderNickname": "홍길동",
          "content": "내일 할 일 정리",
          "timestamp": "2026-01-17T09:15:00Z"
        },
        "unreadCount": 0
      },
      {
        "channelId": "chat_8w7v6u5t",
        "type": "group",
        "channelName": "컴퓨터공학부 그룹채팅",
        "participants": [
          {
            "userId": "usr_1a2b3c4d",
            "nickname": "홍길동",
            "userTag": "홍길동#1234"
          },
          {
            "userId": "usr_5e6f7g8h",
            "nickname": "김철수",
            "userTag": "김철수#5678"
          },
          {
            "userId": "usr_3c4d5e6f",
            "nickname": "박영희",
            "userTag": "박영희#9012"
          }
        ],
        "lastMessage": {
          "messageId": "msg_7g8h9i0j",
          "senderId": "usr_3c4d5e6f",
          "senderNickname": "박영희",
          "content": "과제 언제까지인가요?",
          "timestamp": "2026-01-17T08:45:00Z"
        },
        "unreadCount": 1
      }
    ],
    "hasNext": true
  },
  "error": null
}
```

> **참고**: `participants` 배열에는 본인(요청자)을 포함한 모든 참여자가 포함됩니다.

### 메시지 히스토리 조회

---

```
GET /chats/{channelId}/messages
Authorization: Bearer {token}
```

**Path Parameters:**

| 파라미터 | 타입   | 필수 | 설명      |
| -------- | ------ | ---- | --------- |
| channelId   | string | O    | 채팅방 ID |

**Query Parameters:**

- `limit`, `offset`: 페이지네이션 파라미터

**Response:**

```json
200 OK
{
  "result": "SUCCESS",
  "data": {
    "content": [
      {
        "messageId": "msg_3b4c5d6e",
        "channelId": "chat_1a2b3c4d",
        "senderId": "usr_1a2b3c4d",
        "senderNickname": "홍길동",
        "content": "네, 좋은 하루 되세요!",
        "timestamp": "2026-01-17T10:35:00Z"
      },
      {
        "messageId": "msg_1a2b3c4d",
        "channelId": "chat_1a2b3c4d",
        "senderId": "usr_5e6f7g8h",
        "senderNickname": "김철수",
        "content": "안녕하세요!",
        "timestamp": "2026-01-17T10:30:00Z"
      },
      {
        "messageId": "msg_9z8y7x6w",
        "channelId": "chat_1a2b3c4d",
        "senderId": "usr_5e6f7g8h",
        "senderNickname": "김철수",
        "content": "오늘 날씨가 정말 좋네요",
        "timestamp": "2026-01-17T10:25:00Z"
      }
    ],
    "hasNext": true
  },
  "error": null
}
```

**Error:**

```json
404 Not Found
{
  "result": "ERROR",
  "data": null,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "존재하지 않는 채팅방입니다"
  }
}
```
