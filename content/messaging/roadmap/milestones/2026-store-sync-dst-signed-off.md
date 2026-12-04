---
title: Store Sync — DST Signed Off
tags:
  - messaging-milestone
date: 2026-11-11
github: https://github.com/logos-messaging/pm/issues/527
---

**Targets**: Testnet v0.5

**Resources Required**:

- 1 Delivery engineer
- DST

[Store Sync — Hardened](2026-store-sync-reliability.md) reviewed and fixed the Store Sync protocol in Testnet v0.4. DST validates it in Testnet v0.5. The testing is run by DST. Issues it finds are filed and triaged in this release, and only critical ones are fixed in it.

## Exit criteria

- [ ] Expected reliability and performance of Store Sync are agreed with DST.
- [ ] DST signs off Store Sync against those expectations.

## Risks

| Risk                           | (Accept, Own, Mitigation)                                                                     |
| ------------------------------ | --------------------------------------------------------------------------------------------- |
| DST findings late in the cycle | Run the first DST pass in the first half of the cycle, so there is time to fix what it finds. |
| Sign-off with open issues      | DST may not sign off with P1 issues open. Then the sign-off moves to the next release.        |
| Security review findings       | Several [security findings](2026-delivery-maintenance-testnet-v05.md) are in Store Sync. Triage them before the DST pass. |

## Deliverables

### [DST sign-off for Store Sync](https://github.com/logos-messaging/pm/issues/509)

**Owner**: Delivery Team + DST

**Done when**: A DST report covering the agreed expectations is available and signed off.

### [Address Store Sync issues found by DST](https://github.com/logos-messaging/pm/issues/528)

**Owner**: Delivery Team

Store Sync issues found by DST are filed and triaged. P0 issues are fixed in this release, the rest is planned for the next one.

**Done when**: No P0 issues found by DST remain open, and every other issue is assigned to a release.
