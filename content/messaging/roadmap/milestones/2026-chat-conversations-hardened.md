---
title: Chat — Groups and Direct Conversations Hardened
tags:
  - messaging-milestone
date: 2026-12-03
github: https://github.com/logos-messaging/pm/issues/548
---

**Targets**: Testnet v0.5

**Resources Required**:

- Chat Team
- AnonComms, for the finality rules of group conversations

Follows [Chat — Self-Healing Groups](2026-chat-self-healing-groups.md), which detects group forks and recovers from them automatically. Forks still happen on the testnet, and 1:1 conversations still run on the first version of group conversations. This milestone gives the user a way out of a broken group, moves 1:1 conversations to the current protocol, and completes forward secrecy of SDS.

It is one more step towards reliable group chats, see [group reliability](/messaging/roadmap/index.md#group-reliability).

## Exit criteria

- [ ] A user can trigger fork recovery of a group from the Chat UI.
- [ ] New 1:1 conversations use DirectV2.
- [ ] A group is usable right after its creation, without waiting for finality of the founding members.

## Deliverables

### [Let the user trigger fork recovery](https://github.com/logos-messaging/pm/issues/549)

**Owner**: Chat Team

Also known as the "Big Red Button": a user action in the Chat UI that runs [fork recovery](https://github.com/logos-messaging/pm/issues/512) and brings their installation back into the group.

**Done when**: The action is available in the Chat module and Chat UI.

### [Add DirectV2 for 1:1 conversations](https://github.com/logos-messaging/pm/issues/550)

**Owner**: Chat Team

A new type of 1:1 conversation, built on the current version of group conversations, and used by default.

**Done when**: The Chat module and Chat UI create DirectV2 conversations, and the recipient gets the same conversation type ([logos-chat#374](https://github.com/logos-messaging/logos-chat/issues/374)).

### [Add founding signers](https://github.com/logos-messaging/pm/issues/551)

**Owner**: Chat Team

The members a group is created with are committed without waiting for finality.

**Done when**: The Chat module creates groups with their founding members committed at once.

### [Complete SDS with forward secrecy](https://github.com/logos-messaging/pm/issues/552)

**Owner**: Chat Team

Follows [Integrate SDS](https://github.com/logos-messaging/pm/issues/513) and the [SDS-FS scheme](https://lip.logos.co/messaging/core/raw/sds-fs.html). SDS Headers gain encryption. Messages that cross a commit can be opened by every member.

**Done when**: The implementation covers the SDS-FS specification.
