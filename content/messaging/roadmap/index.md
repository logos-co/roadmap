---
title: Messaging Roadmap Overview
date: 2025-12-10
---

# Roadmap Overview

Logos Messaging is working towards these features, required to be implemented for Mainnet:

- Delivery module for Logos Core
  - Exposes [Messaging API](messaging_sdk)
  - Exposes [Reliable Channel API](reliable_channel)
  - Supports RLN membership on Logos Blockchain
- Chat module for Logos Core
  - Exposes 1:1 chats API
  - Exposes group chats API, based on de-MLS
  - Uses Delivery module as transport, through Logos Core
- Status:
  - Uses [SDS protocol](sds) for Communities
  - Uses Logos Chat for 1:1 and group chats
  - Integration of Logos Chat and Delivery is done using Logos Core

## Milestones

The work is split into milestones, planned to be achieved by certain release.

We use three release stages for developer-facing APIs and libraries:
- **Developer Preview** — first externally-usable release. Functional but limited scope, intended for early adopters and feedback collection.
- **Beta** — feature-complete and API-stable. Documentation, QA sign-off and performance tuning may still be in progress.
- **General Availability** — feature-complete, documented, QA-approved, production-ready release.

Work that is still in research stage does not use these stages. Research milestones are measured by the decisions and measurements they produce, not by the features they ship.

Security is continuous work, not a milestone. The Logos security team reviews our repositories periodically and reports findings as issues. In every release, Logos Delivery and Logos Chat:
- triage every new finding: fixed, already fixed, not applicable, or planned for a release,
- fix critical findings in that release,
- fix high findings, or plan them before the external audit required for Mainnet.

### Testnet [v0.1](v01)

- [x] [Messaging API — Developer Preview](2026-messaging-api-developer-preview.md)
- [x] [Chat — Foundations](2026-chat-foundations.md)
- [x] [Initial Integration to Logos Core](2026-initial-integration-to-logos-core.md)
- [x] [Status: Foundation for Communities Optimization](2025-foundation-for-communities-optimization)

### Testnet [v0.2](v02)

- [x] [Messaging API — Beta](2026-messaging-api-beta.md)
- [x] [Reliable Channel API — Developer Preview](2026-reliable-channel-api-developer-preview.md)
- [x] [Chat — Developer Preview](2026-chat-developer-preview)
- [x] [Logos Core Integration — Phase 2](2026-logos-core-integration-phase-2)
- [x] [Support QUIC Transport in Logos Delivery](2025-support-discovery-research-and-libp2p-quic)
- [x] [RLN for Edge Nodes](2026-rln-for-edge-nodes.md)
- [x] [Nimble Migration](2026-nimble-migration)
- [x] [Fleet Stability](2026-fleet-stability)
- [x] [Status: E2E Reliability in Communities](2024-e2e-reliability-protocol)

### Testnet [v0.3](v03)

- [x] [Messaging API — Feature Completeness](2026-messaging-api-general-availability)
- [x] [Reliable Channel API — Beta](2026-reliable-channel-api-beta.md)
- [x] [Chat — Beta](2026-chat-beta)
- [x] [RLN on Logos Blockchain](2026-add-support-for-rln-on-lee)
- [x] [Logos Core Integration — Phase 3](2026-logos-core-integration-phase-3)

### Testnet v0.4

- [x] [Messaging API — General Availability](2026-messaging-api-ga.md)
- [x] [Delivery — Released Monthly](2026-delivery-released-monthly.md)
- [x] [Delivery — Technical Debt Halved](2026-delivery-technical-debt-halved.md)
- [ ] [Delivery — Target Architecture Agreed](2026-delivery-modular-architecture.md)
- [x] [Store Sync — Hardened](2026-store-sync-reliability.md)
- [x] [Reliable Channel API — Future Decided](2026-reliable-channel-api-future-decided.md)
- [x] [Chat — Self-Healing Groups](2026-chat-self-healing-groups.md)
- [x] [Chat — Accounts Persisted](2026-chat-accounts-persisted.md)
- [ ] [Chat — Internal Security Review Done](2026-chat-security-review.md)

#### Group reliability

Reliable group chats are the main goal of Logos Chat at the moment. This is research work, so we don't promise a group size by a given release. Instead, every release we:
- ship milestones that address the known causes of unreliable groups,
- measure group reliability and publish the result.

### Testnet v0.5

- [ ] [Delivery Messaging API — Ready for Status and Chat](2026-messaging-api-ready-for-status-and-chat.md)
- [ ] [Delivery — Maintained and Released Monthly](2026-delivery-maintenance-testnet-v05.md)
- [ ] [Delivery — Configuration Streamlined](2026-delivery-configuration-streamlined.md)
- [ ] [Delivery — Resilient to Fleet Downtime](2026-delivery-fleet-downtime-resistance.md)
- [ ] [Delivery Store Sync — DST Signed Off](2026-store-sync-dst-signed-off.md)
- [ ] [Delivery RLN on LEZ — Traffic Measured](2026-rln-traffic-measured.md)
- [ ] [Chat — Conversations Persisted](2026-chat-conversations-persisted.md)
- [ ] [Chat — Groups and Direct Conversations Hardened](2026-chat-conversations-hardened.md)
- [ ] [Chat — Permissionless Accounts](2026-chat-permissionless-accounts.md)

### Required for Mainnet

- [Chat — General Availability](2026-chat-general-availability)
- [Logos Core Integration — Phase 4](2026-logos-core-integration-phase-4.md)
- [Support Mobile Platforms](2026-support-mobile-platforms)
- [Status: Logos Delivery Integration](2026-status-logos-delivery-integration.md)
- [Status: Logos Chat Integration](2026-status-logos-chat-integration)
- Security audit (internal security team review followed by external audit)
- Support of multiple module clients in the Delivery module ([pm#484](https://github.com/logos-messaging/pm/issues/484)): planned for Testnet v0.6.