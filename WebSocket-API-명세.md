# WebSocket API 명세

## 개요

- **WebSocket URL**: `ws://{host}/ws`
- **인증 방식**: Query Parameter로 JWT 토큰 전달
- **이벤트 형식**: JSON

## 연결

### 연결 URL

```
ws://{host}/ws?token={jwt_token}
```

**Query Parameters:**

| 파라미터 | 타입   | 필수 | 설명     |
| -------- | ------ | ---- | -------- |
| token    | string | O    | JWT 토큰 |

### 연결 성공

웹소켓 연결이 성공하면 서버에서 연결 확인 이벤트를 전송합니다.

```json
{
  "type": "CONNECTED",
  "data": {
    "userId": "usr_1a2b3c4d",
    "message": "WebSocket 연결이 성공했습니다"
  },
  "error": null,
  "timestamp": "2026-01-17T10:30:00Z"
}
```

### 연결 실패

토큰이 유효하지 않은 경우 연결이 거부됩니다.

```json
{
  "type": "ERROR",
  "data": null,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "유효하지 않은 토큰입니다"
  },
  "timestamp": "2026-01-17T10:30:00Z"
}
```

---

## 연결 유지 (Heartbeat)

- **방식**: WebSocket 프로토콜 레벨 PING/PONG
- **주기**: 서버에서 30초마다 PING 전송
- **타임아웃**: 60초 내 PONG 미수신 시 연결 종료

---

## 공통 이벤트 형식

### 송신 (클라이언트 → 서버)

```json
{
  "type": "{EVENT_TYPE}",
  "data": {
    // 이벤트별 데이터
  },
  "timestamp": "2026-01-17T10:30:00Z"
}
```

### 수신 (서버 → 클라이언트)

#### 응답 (요청에 대한 결과)

> `{EVENT_TYPE}`은 송신 시 사용한 이벤트 타입입니다.

**성공**

```json
{
  "type": "{EVENT_TYPE}_OK",
  "data": {
    // 이벤트별 데이터
  },
  "error": null,
  "timestamp": "2026-01-17T10:30:00Z"
}
```

**에러**

```json
{
  "type": "ERROR",
  "data": null,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지"
  },
  "timestamp": "2026-01-17T10:30:00Z"
}
```

#### 푸시 (서버 발신)

```json
{
  "type": "{EVENT_TYPE}",
  "data": {
    // 이벤트별 데이터
  },
  "error": null,
  "timestamp": "2026-01-17T10:30:00Z"
}
```

---

## API 목록

### SEND_CHAT_MSG (채팅 메시지 전송)

클라이언트가 서버로 채팅 메시지를 전송합니다.

**방향**: 클라이언트 → 서버

**요청**

```json
{
  "type": "SEND_CHAT_MSG",
  "data": {
    "channelId": "ch_abc123",
    "content": "안녕하세요"
  },
  "timestamp": "2026-01-17T10:30:00Z"
}
```

| 필드      | 타입   | 필수 | 설명      |
| --------- | ------ | ---- | --------- |
| channelId | string | O    | 채팅방 ID |
| content   | string | O    | 채팅 내용 |

**성공 응답**

```json
{
  "type": "SEND_CHAT_MSG_OK",
  "data": {
    "messageId": "msg_xyz789",
    "channelId": "ch_abc123",
    "timestamp": "2026-01-17T10:30:01Z"
  },
  "error": null,
  "timestamp": "2026-01-17T10:30:01Z"
}
```

**실패 응답**

```json
{
  "type": "ERROR",
  "data": null,
  "error": {
    "code": "NOT_A_MEMBER",
    "message": "채팅방 멤버가 아닙니다"
  },
  "timestamp": "2026-01-17T10:30:01Z"
}
```

---

### NEW_CHAT_MSG (채팅 메시지 수신)

서버가 클라이언트로 새 채팅 메시지를 전달합니다.

**방향**: 서버 → 클라이언트

**푸시 (서버 발신)**

```json
{
  "type": "NEW_CHAT_MSG",
  "data": {
    "messageId": "msg_xyz789",
    "channelId": "ch_abc123",
    "senderId": "usr_5e6f7g8h",
    "senderNickname": "김철수",
    "content": "안녕하세요"
  },
  "error": null,
  "timestamp": "2026-01-17T10:30:00Z"
}
```

| 필드           | 타입   | 설명          |
| -------------- | ------ | ------------- |
| messageId      | string | 메시지 ID     |
| channelId      | string | 채팅방 ID     |
| senderId       | string | 발신자 ID     |
| senderNickname | string | 발신자 닉네임 |
| content        | string | 채팅 내용     |

---

**(작성 중...)**
