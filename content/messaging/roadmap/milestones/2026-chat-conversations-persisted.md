---
title: Chat — Conversations Persisted
tags:
  - messaging-milestone
date: 2026-12-03
github:
---

**Targets**: Testnet v0.5

**Resources Required**:
- 1 Chat engineer

[Chat — Accounts Persisted](2026-chat-accounts-persisted.md) made the account survive a restart, but a user still cannot continue a conversation after it. After this milestone, 1:1 and group conversations continue after a restart.

It is also a prerequisite of [Chat — Permissionless Accounts](2026-chat-permissionless-accounts.md): an installation that is created again on every start cannot be recorded on chain every time.

## FURPS

- [Logos Chat](/messaging/furps/application/chat_sdk.md): F6, F7

## Exit criteria

- [ ] After a restart, a user sends and receives messages in the 1:1 and group conversations they had before, without being invited again.
- [ ] The Chat module keeps the same installation across restarts.

## Deliverables

### [Persist conversations](https://github.com/logos-messaging/logos-chat/issues/112)

**Owner**: Chat Team

MLS group state, SDS state and the conversation type are stored.

### Expose persisted conversations in the Chat module and Chat UI

**Owner**: Chat Team

**Done when**: The Chat UI shows the previous conversations after a restart, and they can be continued.
