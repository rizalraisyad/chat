# Quickstart: Real-time Chat System

**Date**: 2025-11-05  
**Feature**: Real-time Chat System  
**Purpose**: Validation scenarios and test procedures

## Prerequisites

- WebSocket server running on `ws://localhost:8080/chat`
- PostgreSQL database running with chat schema
- Redis server running for presence status
- WebSocket client (browser or test client)

## Setup

1. **Start Services**:
   ```bash
   # Start PostgreSQL
   docker run -d --name postgres -e POSTGRES_PASSWORD=password -p 5432:5432 postgres:15
   
   # Start Redis
   docker run -d --name redis -p 6379:6379 redis:7
   
   # Start WebSocket server (implementation dependent)
   ```

2. **Initialize Database**:
   ```sql
   -- Create tables (see data-model.md for schema)
   CREATE TABLE users (...);
   CREATE TABLE conversations (...);
   CREATE TABLE messages (...);
   ```

3. **Connect WebSocket Client**:
   ```javascript
   const ws = new WebSocket('ws://localhost:8080/chat');
   ```

## Validation Scenarios

### Scenario 1: Send and Receive Real-time Messages (P1)

**Objective**: Verify real-time message delivery

**Steps**:
1. Connect two WebSocket clients (User A and User B)
2. User A sends message to User B
3. Verify message appears in User A's interface immediately
4. Verify message appears in User B's interface within 2 seconds

**Expected Results**:
- ✅ User A sees message immediately in their chat interface
- ✅ User B sees User A's message within 2 seconds without refresh
- ✅ Message stored in PostgreSQL
- ✅ Message timestamp is correct

**Success Criteria**: 
- SC-001: 95% of messages delivered within 2 seconds

### Scenario 2: View Message History (P2)

**Objective**: Verify message history retrieval

**Steps**:
1. Send multiple messages in a conversation (at least 10)
2. User requests message history
3. Verify messages retrieved in chronological order
4. Verify pagination works (if more than limit)

**Expected Results**:
- ✅ Messages displayed in chronological order (oldest to newest)
- ✅ Each message shows sender_id, content, and timestamp
- ✅ Pagination supports retrieval of older messages
- ✅ History retrieval completes in under 5 seconds for up to 10,000 messages

**Success Criteria**:
- SC-002: Message history retrieved in under 5 seconds for up to 10,000 messages
- SC-006: Chronological order maintained with 100% accuracy

### Scenario 3: User Presence Indicators (P3)

**Objective**: Verify presence status updates

**Steps**:
1. User A connects to chat system
2. User B views presence status of User A
3. User A becomes inactive (no activity for 5 minutes)
4. Verify User A's status changes to 'away'
5. User A disconnects
6. Verify User A's status changes to 'offline' within 10 seconds

**Expected Results**:
- ✅ User B sees User A's status as 'online' when connected
- ✅ Status updates to 'away' after 5 minutes of inactivity
- ✅ Status updates to 'offline' within 10 seconds of disconnection
- ✅ Status updates visible to other users within 5 seconds

**Success Criteria**:
- SC-003: 98% of presence updates visible within 5 seconds
- SC-007: 99% accuracy in presence status reflection

### Scenario 4: Empty Message Validation

**Objective**: Verify empty message prevention

**Steps**:
1. User attempts to send empty message
2. User attempts to send message with only whitespace
3. Verify both attempts are rejected

**Expected Results**:
- ✅ Empty message rejected with error
- ✅ Whitespace-only message rejected with error
- ✅ Error message displayed to user

**Requirement**: FR-009

### Scenario 5: Connection Interruption Handling

**Objective**: Verify fail-fast connection handling

**Steps**:
1. User A sends message while connection is interrupted
2. Verify message is dropped
3. Verify sender notified of delivery failure immediately

**Expected Results**:
- ✅ Message dropped during disconnection
- ✅ Sender notified of delivery failure immediately
- ✅ No message queuing or retry attempts

**Requirement**: FR-011

### Scenario 6: One-on-One Conversations

**Objective**: Verify conversation structure

**Steps**:
1. User A sends first message to User B
2. Verify conversation is created automatically
3. Verify conversation contains exactly two users
4. Verify bidirectional conversation lookup works

**Expected Results**:
- ✅ Conversation created automatically on first message
- ✅ Conversation contains exactly two users (user1_id, user2_id)
- ✅ Conversation lookup works bidirectionally
- ✅ Messages stored in correct conversation

**Requirement**: FR-014

### Scenario 7: Concurrent Users

**Objective**: Verify system handles concurrent load

**Steps**:
1. Connect 100 concurrent users
2. Create 50 one-on-one conversations
3. Send messages simultaneously
4. Verify system handles load without degradation

**Expected Results**:
- ✅ 100 concurrent users supported
- ✅ 50 one-on-one conversations active
- ✅ Messages delivered within 2 seconds for 95% of messages
- ✅ No performance degradation

**Success Criteria**:
- SC-004: 100 concurrent one-on-one conversations without performance degradation

### Scenario 8: Message History Pagination

**Objective**: Verify message history pagination

**Steps**:
1. Send 100 messages in a conversation
2. Request message history with limit=50, offset=0
3. Request next page with limit=50, offset=50
4. Verify pagination works correctly

**Expected Results**:
- ✅ First page returns 50 messages
- ✅ Second page returns next 50 messages
- ✅ Messages in chronological order
- ✅ No duplicates or missing messages

**Requirement**: FR-006

### Scenario 9: Presence Status Transitions

**Objective**: Verify presence status state transitions

**Steps**:
1. User connects → status: 'online'
2. User inactive for 5 minutes → status: 'away'
3. User becomes active → status: 'online'
4. User disconnects → status: 'offline'

**Expected Results**:
- ✅ All status transitions occur correctly
- ✅ Status updates visible within 5 seconds
- ✅ Redis TTL handles automatic expiration

**Requirement**: FR-008

### Scenario 10: Unread Message Notification

**Objective**: Verify unread message notifications

**Steps**:
1. User A sends message to User B
2. User B is not viewing chat
3. Verify User B receives unread message notification
4. User B views chat → verify notification cleared

**Expected Results**:
- ✅ Unread message notification sent
- ✅ Notification includes conversation_id and message_count
- ✅ Notification cleared when user views chat

**Requirement**: FR-012

## Performance Testing

### Message Delivery Latency

**Test**: Measure time from message send to delivery

**Expected**: 95% of messages delivered within 2 seconds

**Measurement**:
```javascript
const startTime = Date.now();
ws.send(JSON.stringify({type: 'send_message', ...}));
// Wait for message_received
const latency = Date.now() - startTime;
```

### Message History Retrieval

**Test**: Retrieve message history for conversation with 10,000 messages

**Expected**: Retrieval completes in under 5 seconds

**Measurement**:
```javascript
const startTime = Date.now();
ws.send(JSON.stringify({type: 'get_message_history', ...}));
// Wait for message_history response
const retrievalTime = Date.now() - startTime;
```

### Presence Update Latency

**Test**: Measure time from status change to visibility

**Expected**: 98% of updates visible within 5 seconds

**Measurement**:
```javascript
const startTime = Date.now();
// User disconnects
// Wait for presence_update message
const updateLatency = Date.now() - startTime;
```

## Integration Testing

### End-to-End Chat Flow

1. User A connects → receives `connection_established`
2. User B connects → receives `connection_established`
3. User A sends message → User B receives `message_received` within 2 seconds
4. User B requests history → receives `message_history` with messages
5. User A disconnects → User B receives `presence_update` with 'offline' status

### Database Consistency

1. Send message → verify stored in PostgreSQL
2. Check presence status → verify stored in Redis
3. Verify message timestamps are correct
4. Verify conversation relationships are correct

## Error Handling Tests

1. **Empty Message**: Send empty message → receive `message_error`
2. **Invalid Conversation**: Send message with invalid conversation_id → receive `message_error`
3. **Connection Interrupted**: Send message during disconnection → message dropped, error notified
4. **Invalid Recipient**: Send message with invalid recipient_id → receive `message_error`

## Success Validation Checklist

- ✅ SC-001: 95% of messages delivered within 2 seconds
- ✅ SC-002: Message history retrieved in under 5 seconds for up to 10,000 messages
- ✅ SC-003: 98% of presence updates visible within 5 seconds
- ✅ SC-004: 100 concurrent conversations supported
- ✅ SC-005: 90% of users send first message within 1 minute
- ✅ SC-006: Chronological order maintained with 100% accuracy
- ✅ SC-007: 99% accuracy in presence status reflection

## Notes

- All tests must follow TDD principles (tests written first, fail before implementation)
- Tests should be automated where possible
- Performance tests should run under realistic load conditions
- Error handling tests should cover all edge cases

