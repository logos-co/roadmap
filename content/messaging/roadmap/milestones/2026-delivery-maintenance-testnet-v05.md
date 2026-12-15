---
title: Delivery — Maintained and Released Monthly
tags:
  - messaging-milestone
date: 2026-12-03
github: https://github.com/logos-messaging/pm/issues/529
---

**Targets**: Testnet v0.5

**Resources Required**:
- Delivery Team
- DST, for release sign-off

[Delivery — Released Monthly](2026-delivery-released-monthly.md) set the monthly cadence in Testnet v0.4. This milestone keeps it, and collects the bugs, small improvements and [security findings](/messaging/roadmap/index.md#milestones) that go into these releases.

## Exit criteria

- [ ] `logos-delivery` v0.42 and v0.43 are released, in December and January, each signed off by DST.
- [ ] At each release, every security finding reported before its release candidate is triaged, and no critical finding is open.

## Risks

| Risk                        | (Accept, Own, Mitigation)                                                                                                           |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| End-of-year break           | v0.42 is due on 2026-12-18, right before the break. Cut the release candidate by 2026-12-11.                                         |
| Maintenance takes over      | The backlog is larger than the cycle. It is worked on by priority, and it does not block the release.                               |
| Large first triage          | The first review left many findings unanswered. Time-box the first pass, and hand Mix and RLN findings over to AnonComms during it. |

## Deliverables

### [Release `logos-delivery` v0.42](https://github.com/logos-messaging/pm/issues/535)

**Owner**: Delivery Team

Due 2026-12-18, tracked in the [v0.42 milestone](https://github.com/logos-messaging/logos-delivery/milestone/28). `logos-delivery-module` follows it.

### [Release `logos-delivery` v0.43](https://github.com/logos-messaging/pm/issues/536)

**Owner**: Delivery Team

Due 2027-01-29, tracked in the [v0.43 milestone](https://github.com/logos-messaging/logos-delivery/milestone/29). `logos-delivery-module` follows it.

### [Maintenance backlog](https://github.com/logos-messaging/pm/issues/529)

**Owner**: Delivery Team

Bugs and small improvements, tracked as sub-issues of the milestone.

### [Triage Security findings](https://github.com/logos-messaging/pm/issues/537)

**Owner**: Delivery Team

[Findings](https://github.com/logos-co/audit-reports/issues?q=is:issue+state:open+label:repo:logos-delivery) reported by the Logos security team for `logos-delivery` and `nim-sds`. Each finding is answered: fixed, already fixed, not applicable, or planned for a release. Planned fixes are tracked as issues in the affected repository.
