---
title: Chat — Permissionless Accounts
tags:
  - messaging-milestone
date: 2026-12-03
github:
---

**Targets**: Testnet v0.5

**Resources Required**:

- 1 Chat engineer
- Logos Blockchain (LEZ) support
- AnonComms, for relay discovery

To start a conversation with someone, Logos Chat needs two things about them: their account, an AccountLog listing the installations that belong to it, and a key package for each installation. During the testnet both are served by an interim service. After this milestone, accounts are published on the Logos Execution Zone (LEZ), and a proof of concept shows how key packages are exchanged without a dedicated service.

## FURPS

- [Logos Chat](/messaging/furps/application/chat_sdk.md): F1
- [Group Chat](/messaging/furps/application/group_chat.md): +PRIV2

## Exit criteria

- [ ] The Chat module publishes the AccountLog to the [account registry](https://github.com/logos-messaging/account-registry-lez) on the LEZ testnet, and resolves the accounts of other users from it.
- [ ] A new user can publish an account without owning funds.
- [ ] A proof of concept starts a conversation with a key package that is not fetched from a dedicated service.

## Decisions

| Question                                                                  | Owner                 |
| ------------------------------------------------------------------------- | --------------------- |
| Does the account registry stay a program on LEZ, or move to its own zone? | Chat Team + AnonComms |
| How are key packages published and fetched?                               | Chat Team             |
| Who operates the relay that pays for the first AccountLog of a new user?  | Chat Team             |

## Dependencies

- [Chat — Conversations Persisted](2026-chat-conversations-persisted.md): the installation is stable across restarts.
- **Logos Blockchain**: a stable LEZ testnet, and limits that fit the AccountLog.

## Risks

| Risk                        | (Accept, Own, Mitigation)                                                                                                                                      |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key packages do not fit LEZ | Key packages change more often than accounts, and every write to LEZ is a paid transaction. Keep them off chain, and refer to them from the account if needed. |
| Key package availability    | A key package must be available while its owner is offline. Consider using λStorage.                                                                           |

## Deliverables

### Integrate the account registry in Logos Chat

**Owner**: Chat Team

Logos Chat reads and publishes the AccountLog through the account registry client.

### Use the account registry in the Chat module

**Owner**: Chat Team

**Done when**: The Chat module on the `logos.test` preset uses the account registry of the LEZ testnet by default.

### Sponsor the first AccountLog of a new user

**Owner**: Chat Team + AnonComms

A relay pays for the first AccountLog of a new user. Relays are discovered through the network, so anyone can run one and the Chat module is not bound to a fixed address.

**Done when**: A relay is deployed for the testnet, and the Chat module discovers it and uses it.

### Exchange key packages without a dedicated service

**Owner**: Chat Team

A proof of concept of publishing and fetching key packages through the network, following the agreed design.

**Done when**: Two users start a conversation in the proof of concept with key packages exchanged this way, and the findings are recorded as the input for the production design.
