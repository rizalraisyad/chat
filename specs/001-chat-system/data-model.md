# Data Model: Real-time Chat System

**Date**: 2025-11-05  
**Feature**: Real-time Chat System  
**Purpose**: Define data entities, relationships, and validation rules

## Entities

### Message

Represents a single chat message sent by a user in a one-on-one conversation.

**Fields**:
- `message_id` (UUID, Primary Key): Unique identifier for the message
- `conversation_id` (UUID, Foreign Key): Reference to the conversation this message belongs to
- `sender_id` (UUID, Foreign Key): Reference to the user who sent the message
- `content` (TEXT, NOT NULL): Message content (text)
- `created_at` (TIMESTAMP, NOT NULL): Timestamp when message was sent
- `updated_at` (TIMESTAMP): Timestamp when message was last updated (for immutability tracking)

**Validation Rules**:
- Content must not be empty or contain only whitespace (FR-009)
- Content length constrained by system capabilities (FR-013)
- Message is immutable once created (cannot be updated after creation)
- Timestamp must be in chronological order (SC-006)

**Relationships**:
- Belongs to one Conversation (conversation_id)
- Belongs to one User as sender (sender_id)

**Database**: PostgreSQL
- Table: `messages`
- Indexes: 
  - `idx_messages_conversation_id_created_at` on (conversation_id, created_at) for chronological retrieval
  - `idx_messages_sender_id` on (sender_id) for sender queries

### User

Represents an anonymous participant in the chat system. Users are identified by session-based unique identifiers.

**Fields**:
- `user_id` (UUID, Primary Key): Unique identifier assigned at connection time
- `session_id` (UUID, UNIQUE): Session identifier for this connection
- `created_at` (TIMESTAMP, NOT NULL): Timestamp when user first connected
- `last_activity_at` (TIMESTAMP): Timestamp of last user activity (for presence status)

**Validation Rules**:
- User ID is assigned automatically at connection time
- Session ID is unique per active connection
- Last activity timestamp updates on user actions

**Relationships**:
- Has many Messages (as sender)
- Participates in many Conversations (as user1 or user2)
- Has one Presence status (stored in Redis)

**Database**: PostgreSQL for user metadata, Redis for presence status
- Table: `users` (PostgreSQL)
- Redis Keys: `presence:{user_id}` with TTL for automatic expiration

### Conversation

Represents a one-on-one private conversation between exactly two users.

**Fields**:
- `conversation_id` (UUID, Primary Key): Unique identifier for the conversation
- `user1_id` (UUID, Foreign Key, NOT NULL): First participant user identifier
- `user2_id` (UUID, Foreign Key, NOT NULL): Second participant user identifier
- `created_at` (TIMESTAMP, NOT NULL): Timestamp when conversation was created (first message sent)
- `updated_at` (TIMESTAMP): Timestamp when last message was sent

**Validation Rules**:
- Exactly two users (user1_id and user2_id must be different)
- Conversation is created automatically when first message is sent between two users (FR-014)
- User IDs must be valid user identifiers

**Relationships**:
- Has many Messages (conversation_id)
- Belongs to two Users (user1_id, user2_id)

**Database**: PostgreSQL
- Table: `conversations`
- Indexes:
  - `idx_conversations_user1_id` on (user1_id) for user's conversations
  - `idx_conversations_user2_id` on (user2_id) for user's conversations
  - `idx_conversations_users` on (user1_id, user2_id) for conversation lookup
- Unique constraint: (user1_id, user2_id) to prevent duplicate conversations

**Conversation Lookup**:
- To find a conversation between two users, query: `(user1_id = A AND user2_id = B) OR (user1_id = B AND user2_id = A)`
- This handles bidirectional conversation lookup

### Presence Status

Represents the current online/offline/away status of a user.

**Fields**:
- `user_id` (UUID, Primary Key): Reference to the user
- `status` (ENUM: 'online', 'offline', 'away', NOT NULL): Current presence status
- `last_updated_at` (TIMESTAMP, NOT NULL): Timestamp when status was last updated
- `ttl` (INTEGER): Time-to-live in seconds (for automatic expiration)

**Validation Rules**:
- Status must be one of: 'online', 'offline', 'away'
- Status updates within 5 seconds of status change (FR-008)
- Status updates on connection/disconnection/activity
- Automatic expiration to 'offline' after TTL if no activity

**Relationships**:
- Belongs to one User (user_id)

**Database**: Redis
- Key format: `presence:{user_id}`
- Value: JSON with status and last_updated_at
- TTL: 5 minutes of inactivity sets status to 'away', 10 minutes sets to 'offline'
- Pub/Sub channel: `presence_updates` for broadcasting status changes

## State Transitions

### Presence Status Transitions

```
offline → online (when user connects)
online → away (after 5 minutes of inactivity)
away → online (when user becomes active)
away → offline (after 10 minutes of inactivity)
online → offline (when user disconnects)
```

**Rules**:
- Status change must be visible to other users within 5 seconds (FR-008)
- Status changes broadcast via Redis pub/sub

### Message Lifecycle

```
Created → Stored → Delivered → (Immutable)
```

**Rules**:
- Message created when user sends message
- Message stored in PostgreSQL immediately
- Message delivered via WebSocket within 2 seconds (FR-002)
- Message is immutable once created (cannot be updated or deleted)

### Conversation Lifecycle

```
Nonexistent → Created (when first message sent) → Active → (Persistent)
```

**Rules**:
- Conversation created automatically when first message sent between two users
- Conversation persists for message history retrieval
- Conversation lookup is bidirectional (user1_id ↔ user2_id)

## Data Volume Estimates

- **Messages per conversation**: Up to 10,000 messages (SC-002)
- **Message size**: Variable (constrained by system capabilities, FR-013)
- **Concurrent conversations**: 100 one-on-one conversations (SC-004)
- **Concurrent users**: 100 users (SC-004)
- **Presence updates**: Frequent (every 5 seconds for status changes, FR-008)

## Indexing Strategy

### PostgreSQL Indexes

1. **Messages table**:
   - Primary key on `message_id`
   - Composite index on `(conversation_id, created_at)` for chronological message retrieval
   - Index on `sender_id` for sender queries

2. **Conversations table**:
   - Primary key on `conversation_id`
   - Index on `user1_id` for user's conversations
   - Index on `user2_id` for user's conversations
   - Composite index on `(user1_id, user2_id)` for bidirectional lookup
   - Unique constraint on `(user1_id, user2_id)` to prevent duplicates

3. **Users table**:
   - Primary key on `user_id`
   - Unique index on `session_id`

### Redis Keys

- `presence:{user_id}`: User presence status with TTL
- Pub/Sub channel: `presence_updates` for broadcasting status changes

## Query Patterns

### Message History Retrieval

```sql
-- Retrieve messages for a conversation in chronological order
SELECT * FROM messages 
WHERE conversation_id = $1 
ORDER BY created_at ASC 
LIMIT $2 OFFSET $3;
```

**Performance**: Must retrieve up to 10,000 messages in under 5 seconds (SC-002)

### Conversation Lookup

```sql
-- Find conversation between two users (bidirectional)
SELECT * FROM conversations 
WHERE (user1_id = $1 AND user2_id = $2) 
   OR (user1_id = $2 AND user2_id = $1);
```

### Presence Status Updates

```redis
# Get presence status
GET presence:{user_id}

# Set presence status with TTL
SET presence:{user_id} {status_json} EX {ttl_seconds}

# Publish status update
PUBLISH presence_updates {status_update_json}
```

