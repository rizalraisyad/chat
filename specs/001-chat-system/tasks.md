# Tasks: Real-time Chat System

**Input**: Design documents from `/specs/001-chat-system/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Per Constitution Principle II (Test-Driven Development), tests are MANDATORY for all implementation. All tests MUST be written before implementation code and MUST be confirmed to FAIL before proceeding.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root
- Paths shown below assume single project structure per plan.md

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Create project structure per implementation plan (src/lib/chat/, src/models/, src/services/, src/api/, tests/)
- [ ] T002 Initialize TypeScript project with package.json, tsconfig.json, and dependencies (ws, pg, ioredis, express, @types/node, @types/ws, @types/pg, @types/express)
- [ ] T003 [P] Configure Jest with TypeScript support (jest.config.js, ts-jest, @types/jest)
- [ ] T004 [P] Configure ESLint and Prettier for TypeScript
- [ ] T005 [P] Setup environment configuration management (.env, config.ts)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T006 Setup PostgreSQL database schema and migrations framework (create users, conversations, messages tables per data-model.md)
- [ ] T007 [P] Setup Redis connection client library in src/lib/database/redis/redis_client.ts
- [ ] T008 [P] Setup PostgreSQL connection client library in src/lib/database/postgres/postgres_client.ts
- [ ] T009 Create base TypeScript models in src/models/ (message.ts, user.ts, conversation.ts) with TypeScript interfaces matching data-model.md
- [ ] T010 [P] Configure database connection pooling for PostgreSQL
- [ ] T011 [P] Configure Redis connection pooling

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Send and Receive Real-time Messages (Priority: P1) 🎯 MVP

**Goal**: Enable anonymous users to send and receive messages in real-time in one-on-one conversations. Messages appear immediately for all participants.

**Independent Test**: Can be fully tested by having two users send messages to each other and verifying messages appear immediately (within 2 seconds) without requiring page refresh.

### Tests for User Story 1 (MANDATORY - TDD Requirement) ⚠️

> **CONSTITUTION REQUIREMENT**: Write these tests FIRST, ensure they FAIL before implementation. Tests MUST be validated and approved by the user before proceeding to implementation.

- [ ] T012 [P] [US1] Unit test for message service library in tests/unit/chat/message/message_service.test.ts (validate message creation, empty message validation, content validation)
- [ ] T013 [P] [US1] Unit test for message repository library in tests/unit/chat/message/message_repository.test.ts (validate PostgreSQL operations: store, retrieve, conversation lookup)
- [ ] T014 [P] [US1] Unit test for WebSocket connection handler library in tests/unit/chat/websocket/connection_handler.test.ts (validate connection establishment, user_id assignment, session management)
- [ ] T015 [P] [US1] Unit test for WebSocket message handler library in tests/unit/chat/websocket/message_handler.test.ts (validate message parsing, validation, routing)
- [ ] T016 [P] [US1] Integration test for message delivery in tests/integration/message_delivery.test.ts (validate real-time message delivery within 2 seconds)
- [ ] T017 [P] [US1] Contract test for WebSocket send_message protocol in tests/contract/websocket_send_message.test.ts (validate message format, validation, error handling per contracts/websocket-api.md)
- [ ] T057 [P] [US1] Unit test for timestamp formatting in tests/unit/chat/message/timestamp_format.test.ts (validate human-readable timestamp formatting per FR-010)
- [ ] T058 [P] [US1] Unit test for unread message tracking in tests/unit/chat/message/unread_tracking.test.ts (validate unread message counting and notification per FR-012)

### Implementation for User Story 1

- [ ] T018 [P] [US1] Create Message model in src/models/message.ts with fields: message_id (UUID), conversation_id (UUID), sender_id (UUID), content (string), created_at (timestamp)
- [ ] T019 [P] [US1] Create User model in src/models/user.ts with fields: user_id (UUID), session_id (UUID), created_at (timestamp), last_activity_at (timestamp)
- [ ] T020 [P] [US1] Create Conversation model in src/models/conversation.ts with fields: conversation_id (UUID), user1_id (UUID), user2_id (UUID), created_at (timestamp)
- [ ] T021 [US1] Implement message repository library in src/lib/chat/message/message_repository.ts (PostgreSQL operations: store message, find by conversation_id, create conversation)
- [ ] T022 [US1] Implement message service library in src/lib/chat/message/message_service.ts (business logic: validate content, prevent empty messages, handle message creation)
- [ ] T023 [US1] Implement conversation service library in src/lib/chat/conversation/conversation_service.ts (create conversation automatically, lookup conversation between two users)
- [ ] T024 [US1] Implement WebSocket connection handler library in src/lib/chat/websocket/connection_handler.ts (handle connection, assign user_id, send connection_established message)
- [ ] T025 [US1] Implement WebSocket message handler library in src/lib/chat/websocket/message_handler.ts (parse messages, route to services, handle send_message protocol)
- [ ] T026 [US1] Implement WebSocket server in src/api/websocket_server.ts (setup WebSocket endpoint, integrate connection_handler and message_handler)
- [ ] T027 [US1] Implement chat server in src/services/chat_server.ts (initialize database connections, start WebSocket server, handle graceful shutdown)
- [ ] T028 [US1] Add error handling for connection interruptions (fail-fast: drop messages, notify sender immediately per FR-011)
- [ ] T059 [US1] Implement timestamp formatting utility in src/lib/chat/message/timestamp_format.ts (format timestamps in human-readable format per FR-010)
- [ ] T060 [US1] Extend message service library in src/lib/chat/message/message_service.ts (integrate timestamp formatting for message display per FR-010)
- [ ] T061 [US1] Implement unread message tracking service library in src/lib/chat/message/unread_tracking.ts (track unread message counts per conversation per user per FR-012)
- [ ] T062 [US1] Extend message repository library in src/lib/chat/message/message_repository.ts (add unread message count tracking in PostgreSQL per FR-012)
- [ ] T063 [US1] Extend WebSocket message handler library in src/lib/chat/websocket/message_handler.ts (send unread_message notification when user receives message and is not viewing chat per FR-012)

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently. Two users can send messages to each other in real-time with human-readable timestamps and unread message notifications.

---

## Phase 4: User Story 2 - View Message History (Priority: P2)

**Goal**: Enable users to view past messages in conversations, allowing them to review previous discussions and catch up on missed messages.

**Independent Test**: Can be fully tested by sending multiple messages, then verifying that a user can retrieve and view all previous messages in chronological order.

### Tests for User Story 2 (MANDATORY - TDD Requirement) ⚠️

> **CONSTITUTION REQUIREMENT**: Write these tests FIRST, ensure they FAIL before implementation. Tests MUST be validated and approved by the user before proceeding to implementation.

- [ ] T029 [P] [US2] Unit test for message history retrieval in tests/unit/chat/message/message_repository.test.ts (validate chronological ordering, pagination with limit/offset)
- [ ] T030 [P] [US2] Integration test for message history pagination in tests/integration/message_history.test.ts (validate retrieval of up to 10,000 messages in under 5 seconds per SC-002)
- [ ] T031 [P] [US2] Contract test for WebSocket get_message_history protocol in tests/contract/websocket_get_history.test.ts (validate message format, pagination parameters per contracts/websocket-api.md)

### Implementation for User Story 2

- [ ] T032 [US2] Extend message repository library in src/lib/chat/message/message_repository.ts (add getMessageHistory method with pagination: limit, offset, chronological ordering)
- [ ] T033 [US2] Extend message service library in src/lib/chat/message/message_service.ts (add retrieveMessageHistory method with validation)
- [ ] T034 [US2] Extend WebSocket message handler library in src/lib/chat/websocket/message_handler.ts (add handler for get_message_history protocol, format message_history response)
- [ ] T035 [US2] Add database index on (conversation_id, created_at) for fast chronological retrieval per data-model.md

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently. Users can send messages and retrieve message history.

---

## Phase 5: User Story 3 - User Presence Indicators (Priority: P3)

**Goal**: Enable users to see the online/offline status of other users in the chat system, helping them understand who is available for communication.

**Independent Test**: Can be fully tested by having multiple users connect and disconnect, then verifying that presence status updates correctly and is visible to other users.

### Tests for User Story 3 (MANDATORY - TDD Requirement) ⚠️

> **CONSTITUTION REQUIREMENT**: Write these tests FIRST, ensure they FAIL before implementation. Tests MUST be validated and approved by the user before proceeding to implementation.

- [ ] T036 [P] [US3] Unit test for presence service library in tests/unit/chat/presence/presence_service.test.ts (validate status updates, state transitions: online→away→offline)
- [ ] T037 [P] [US3] Unit test for presence repository library in tests/unit/chat/presence/presence_repository.test.ts (validate Redis operations: set status, get status, TTL expiration)
- [ ] T038 [P] [US3] Integration test for presence updates in tests/integration/presence_updates.test.ts (validate status updates visible within 5 seconds per SC-003)
- [ ] T039 [P] [US3] Contract test for WebSocket presence protocols in tests/contract/websocket_presence.test.ts (validate get_presence, presence_update, presence_status messages per contracts/websocket-api.md)

### Implementation for User Story 3

- [ ] T040 [US3] Implement presence repository library in src/lib/chat/presence/presence_repository.ts (Redis operations: set presence status with TTL, get presence status, publish updates via pub/sub)
- [ ] T041 [US3] Implement presence service library in src/lib/chat/presence/presence_service.ts (business logic: update status on connection/disconnection/activity, handle away status after 5 minutes inactivity)
- [ ] T042 [US3] Extend WebSocket connection handler library in src/lib/chat/websocket/connection_handler.ts (set presence to 'online' on connect, broadcast presence_update to other users)
- [ ] T043 [US3] Extend WebSocket connection handler library in src/lib/chat/websocket/connection_handler.ts (set presence to 'offline' on disconnect, broadcast presence_update within 10 seconds)
- [ ] T044 [US3] Extend WebSocket message handler library in src/lib/chat/websocket/message_handler.ts (add handler for get_presence protocol, add handler for update_activity protocol)
- [ ] T045 [US3] Implement presence status monitoring in src/lib/chat/presence/presence_service.ts (activity tracking: update last_activity_at, automatically set to 'away' after 5 minutes inactivity)
- [ ] T046 [US3] Implement Redis pub/sub for presence updates in src/lib/chat/presence/presence_repository.ts (publish presence_update to presence_updates channel, subscribe for broadcasting)

**Checkpoint**: At this point, all user stories should now be independently functional. Users can send messages, view history, and see presence status.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T047 [P] Documentation updates in docs/ (README.md, API documentation)
- [ ] T048 Code cleanup and refactoring (ensure all library modules follow consistent patterns)
- [ ] T049 Performance optimization across all stories (connection pooling, query optimization)
- [ ] T050 [P] Additional unit tests in tests/unit/ (per TDD requirement, ensure coverage for edge cases)
- [ ] T051 [P] Integration tests for end-to-end scenarios in tests/integration/ (multiple users, concurrent conversations)
- [ ] T052 Run quickstart.md validation scenarios to verify all acceptance criteria
- [ ] T053 Add logging for all operations (message sending, history retrieval, presence updates)
- [ ] T054 Add error handling and graceful degradation for database failures
- [ ] T055 Validate message history retrieval performance (10,000 messages in under 5 seconds per SC-002)
- [ ] T056 Validate presence status update performance (98% within 5 seconds per SC-003)
- [ ] T064 Validate timestamp formatting displays correctly in all message contexts (real-time messages, message history per FR-010)
- [ ] T065 Validate unread message notifications are sent correctly and tracked accurately per FR-012

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Depends on User Story 1 for message storage but can be tested independently
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - Depends on User Story 1 for WebSocket connection handling but can be tested independently

### Within Each User Story

- Tests MUST be written and FAIL before implementation (TDD requirement)
- Models before repositories
- Repositories before services
- Services before WebSocket handlers
- Library modules before application integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel (T003, T004, T005)
- All Foundational tasks marked [P] can run in parallel (T007, T008, T010, T011)
- Once Foundational phase completes, user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel (within each story phase) - US1 tests: T012-T017, T057, T058
- Models within a story marked [P] can run in parallel (T018, T019, T020)
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together (TDD requirement):
Task: "Unit test for message service library in tests/unit/chat/message/message_service.test.ts"
Task: "Unit test for message repository library in tests/unit/chat/message/message_repository.test.ts"
Task: "Unit test for WebSocket connection handler library in tests/unit/chat/websocket/connection_handler.test.ts"
Task: "Unit test for WebSocket message handler library in tests/unit/chat/websocket/message_handler.test.ts"
Task: "Integration test for message delivery in tests/integration/message_delivery.test.ts"
Task: "Contract test for WebSocket send_message protocol in tests/contract/websocket_send_message.test.ts"
Task: "Unit test for timestamp formatting in tests/unit/chat/message/timestamp_format.test.ts"
Task: "Unit test for unread message tracking in tests/unit/chat/message/unread_tracking.test.ts"

# Launch all models for User Story 1 together:
Task: "Create Message model in src/models/message.ts"
Task: "Create User model in src/models/user.ts"
Task: "Create Conversation model in src/models/conversation.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1 (all tests first, then implementation)
4. **STOP and VALIDATE**: Test User Story 1 independently (two users send messages in real-time)
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (tests first, then implementation)
   - Developer B: User Story 2 (tests first, then implementation)
   - Developer C: User Story 3 (tests first, then implementation)
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- **CRITICAL**: Verify tests fail before implementing (TDD Red phase)
- Tests MUST be validated and approved by user before implementation
- All library modules must be implemented before application integration (Library-First principle)
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence

