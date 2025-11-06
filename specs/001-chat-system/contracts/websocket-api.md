# WebSocket API Contract: Real-time Chat System

**Date**: 2025-11-05  
**Feature**: Real-time Chat System  
**Protocol**: WebSocket (ws:// or wss://)

## Connection

### WebSocket Endpoint

**URL**: `ws://localhost:8080/chat` (development)  
**URL**: `wss://api.example.com/chat` (production)

**Connection Flow**:
1. Client establishes WebSocket connection
2. Server assigns anonymous user_id and session_id
3. Server sends `connection_established` message
4. Client can now send/receive messages

## Message Format

All messages are JSON objects with the following structure:

```json
{
  "type": "message_type",
  "payload": { ... },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

## Client to Server Messages

### 1. Send Message

**Type**: `send_message`

**Payload**:
```json
{
  "type": "send_message",
  "payload": {
    "conversation_id": "uuid",
    "content": "message text",
    "recipient_id": "uuid"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Validation**:
- `content` must not be empty or contain only whitespace (FR-009)
- `content` length constrained by system capabilities (FR-013)
- `conversation_id` must be valid UUID (or null for new conversation)
- `recipient_id` must be valid UUID

**Response**: Server sends `message_sent` or `message_error`

**Error Cases**:
- Empty content: `{"type": "message_error", "payload": {"error": "empty_message"}}`
- Connection interrupted: Message dropped, sender notified (FR-011)

### 2. Request Message History

**Type**: `get_message_history`

**Payload**:
```json
{
  "type": "get_message_history",
  "payload": {
    "conversation_id": "uuid",
    "limit": 50,
    "offset": 0
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Validation**:
- `conversation_id` must be valid UUID
- `limit` must be positive integer (default: 50)
- `offset` must be non-negative integer (default: 0)

**Response**: Server sends `message_history` with messages in chronological order

### 3. Request Presence Status

**Type**: `get_presence`

**Payload**:
```json
{
  "type": "get_presence",
  "payload": {
    "user_id": "uuid"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Validation**:
- `user_id` must be valid UUID

**Response**: Server sends `presence_status` with current status

### 4. Update Activity

**Type**: `update_activity`

**Payload**:
```json
{
  "type": "update_activity",
  "payload": {},
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Purpose**: Updates user's last activity timestamp to prevent status from changing to 'away'

**Response**: Server sends `activity_updated`

## Server to Client Messages

### 1. Connection Established

**Type**: `connection_established`

**Payload**:
```json
{
  "type": "connection_established",
  "payload": {
    "user_id": "uuid",
    "session_id": "uuid"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Sent**: Immediately after WebSocket connection is established

### 2. Message Received

**Type**: "message_received"

**Payload**:
```json
{
  "type": "message_received",
  "payload": {
    "message_id": "uuid",
    "conversation_id": "uuid",
    "sender_id": "uuid",
    "content": "message text",
    "created_at": "2025-11-05T10:30:00Z"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Sent**: When a message is received in real-time (within 2 seconds, FR-002)

**Delivery**: Messages delivered to recipients within 2 seconds of sending for 95% of messages (SC-001)

### 3. Message Sent Confirmation

**Type**: `message_sent`

**Payload**:
```json
{
  "type": "message_sent",
  "payload": {
    "message_id": "uuid",
    "conversation_id": "uuid",
    "status": "delivered"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Sent**: After message is successfully stored and delivered

### 4. Message Error

**Type**: `message_error`

**Payload**:
```json
{
  "type": "message_error",
  "payload": {
    "error": "error_code",
    "message": "human-readable error message"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Error Codes**:
- `empty_message`: Message content is empty or whitespace only
- `connection_interrupted`: Message dropped due to disconnection
- `invalid_conversation`: Conversation ID is invalid
- `invalid_recipient`: Recipient ID is invalid
- `system_error`: Internal system error

**Sent**: When message sending fails

### 5. Message History

**Type**: `message_history`

**Payload**:
```json
{
  "type": "message_history",
  "payload": {
    "conversation_id": "uuid",
    "messages": [
      {
        "message_id": "uuid",
        "sender_id": "uuid",
        "content": "message text",
        "created_at": "2025-11-05T10:30:00Z"
      }
    ],
    "total": 1000,
    "limit": 50,
    "offset": 0
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Validation**:
- Messages in chronological order (oldest to newest, FR-005)
- Pagination support (FR-006)

**Performance**: Must retrieve up to 10,000 messages in under 5 seconds (SC-002)

### 6. Presence Status

**Type**: `presence_status`

**Payload**:
```json
{
  "type": "presence_status",
  "payload": {
    "user_id": "uuid",
    "status": "online|offline|away",
    "last_updated_at": "2025-11-05T10:30:00Z"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Status Values**:
- `online`: User is connected and active
- `offline`: User is disconnected
- `away`: User is connected but inactive (no activity for 5 minutes)

**Sent**: When presence status is requested or updated

### 7. Presence Update

**Type**: `presence_update`

**Payload**:
```json
{
  "type": "presence_update",
  "payload": {
    "user_id": "uuid",
    "status": "online|offline|away",
    "last_updated_at": "2025-11-05T10:30:00Z"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Sent**: When a user's presence status changes (broadcast to all interested users)

**Performance**: Status updates visible within 5 seconds of status change for 98% of updates (SC-003)

### 8. Activity Updated

**Type**: `activity_updated`

**Payload**:
```json
{
  "type": "activity_updated",
  "payload": {
    "status": "ok"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Sent**: After activity update is processed

### 9. Unread Message Notification

**Type**: `unread_message`

**Payload**:
```json
{
  "type": "unread_message",
  "payload": {
    "conversation_id": "uuid",
    "sender_id": "uuid",
    "message_count": 3
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

**Sent**: When user has unread messages (FR-012)

## Connection Lifecycle

### Connection Establishment

1. Client opens WebSocket connection
2. Server assigns `user_id` and `session_id`
3. Server sets presence status to `online` in Redis
4. Server sends `connection_established` message
5. Server broadcasts presence update to other users

### Connection Interruption

1. Client connection drops
2. Server detects disconnection
3. Server sets presence status to `offline` in Redis (within 10 seconds)
4. Server broadcasts presence update to other users
5. Messages sent during disconnection are dropped (FR-011)
6. Sender notified of delivery failure immediately

### Connection Reconnection

1. Client reconnects (new WebSocket connection)
2. Server assigns new `session_id` (user_id may be different)
3. Server sends `connection_established` message
4. Server sets presence status to `online`
5. Server broadcasts presence update

## Error Handling

### Connection Errors

- **Connection refused**: Server not available
- **Connection timeout**: Server not responding
- **Connection closed**: Server closed connection

### Message Errors

- **Empty message**: Content validation failed (FR-009)
- **Connection interrupted**: Message dropped during disconnection (FR-011)
- **Invalid conversation**: Conversation ID not found
- **Invalid recipient**: Recipient ID not found

### Error Response Format

All errors follow this format:

```json
{
  "type": "{message_type}_error",
  "payload": {
    "error": "error_code",
    "message": "human-readable error message"
  },
  "timestamp": "2025-11-05T10:30:00Z"
}
```

## Performance Requirements

- **Message delivery**: 95% of messages delivered within 2 seconds (SC-001)
- **Message history**: Up to 10,000 messages retrieved in under 5 seconds (SC-002)
- **Presence updates**: 98% of status updates visible within 5 seconds (SC-003)
- **Concurrent connections**: Support 100 concurrent one-on-one conversations (SC-004)

## Security Considerations

- **Anonymous chat**: No authentication required (per spec clarifications)
- **Input validation**: All message content validated before processing
- **SQL injection prevention**: Parameterized queries for database operations
- **Redis injection prevention**: Proper key sanitization

