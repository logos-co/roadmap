---
title: RLN on Logos Blockchain — Traffic Measured
tags:
  - messaging-milestone
date: 2026-12-03
github: https://github.com/logos-messaging/pm/issues/542
---

**Targets**: Testnet v0.5

**Resources Required**:
- 1 Delivery engineer
- Fleet operators, for the dashboard

RLN validation is not enforced on `logos.test` yet. Before it is switched on, we need to know how much of the traffic already carries an RLN proof, and which applications have migrated to RLN.

Enabling RLN validation on `logos.test` is planned for mid-February 2027, after this release.

## Exit criteria

- [ ] A Grafana dashboard of the `logos.test` fleet shows the rate of messages with and without an RLN proof.
- [ ] The dashboard shows the number of content topics that are fully migrated, partially migrated and not migrated to RLN.

A content topic is fully migrated when all its messages seen in 24h carry an RLN proof, partially migrated when some do, and not migrated when none do.

## Risks

| Risk                      | (Accept, Own, Mitigation)                                                                                                     |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| A fleet rollout is needed | A new metric needs a `logos-delivery` release and a fleet bump. Ship it in v0.42 and deploy it right after.                    |

## Deliverables

### [Count messages with and without an RLN proof](https://github.com/logos-messaging/pm/issues/543)

**Owner**: Delivery Team

**Done when**: `logos-delivery` reports both counts while RLN validation is disabled, and the metric is released in v0.42.

### [Count content topics by migration state](https://github.com/logos-messaging/pm/issues/544)

**Owner**: Delivery Team

**Done when**: `logos-delivery` reports the number of fully migrated, partially migrated and not migrated content topics while RLN validation is disabled, and the metric is released in v0.42.

### [Add the dashboard for `logos.test`](https://github.com/logos-messaging/pm/issues/545)

**Owner**: Delivery Team + fleet operators

**Done when**: The dashboard shows both measurements, and the fleet runs a release with the metrics.
