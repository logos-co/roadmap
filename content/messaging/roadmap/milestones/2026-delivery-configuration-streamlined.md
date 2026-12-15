---
title: Delivery — Configuration Streamlined
tags:
  - messaging-milestone
date: 2026-12-03
github: https://github.com/logos-messaging/pm/issues/524
---

**Targets**: Testnet v0.5

**Resources Required**:
- 1 Delivery engineer

Follows [Delivery — Target Architecture Agreed](2026-delivery-modular-architecture.md). The architecture review found many issues, and the configuration is the one that hurts every user of Logos Delivery: the node binary, the library, the Delivery module and the Go bindings each build the configuration in their own way, with overlapping options and implicit expansions in between.

After this milestone, configuring Logos Delivery is straightforward and the same for every way of using it: one flow, aligned across the node binary, the library and the modules, from which anything can be built, from a single Edge client to a fleet of service nodes. One candidate design is proposed in [logos-delivery#4900](https://github.com/logos-messaging/logos-delivery/discussions/4900); the team agrees on it or on a different solution.

The rest of the architecture work is collected as a time-boxed maintenance task for the first half of 2027.

## Exit criteria

- [ ] The configuration design is agreed by the Delivery Team and recorded.
- [ ] The node binary, `liblogosdelivery` and the Nim API build the node configuration through the same code path.
- [ ] The Delivery module and the Go bindings use the new configuration.

## Risks

| Risk                               | (Accept, Own, Mitigation)                                                                                                                                   |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Breaking change for every consumer | The `createNode` configuration changes. Migrate the Delivery module, Go bindings and fleets in v0.43. Testnet v0.5 is the last release that accepts breaking configuration changes. |
| Collides with the new module       | The Delivery module for the [new Logos Core](/logoscore/roadmap/core-c3a.md) wraps the same configuration. Share the plan with Logos Core early.                     |

## Deliverables

### [Agree on the configuration design](https://github.com/logos-messaging/pm/issues/532)

**Owner**: Delivery Team

Resolve [logos-delivery#4900](https://github.com/logos-messaging/logos-delivery/discussions/4900): accept the proposal, change it, or choose a different solution.

**Done when**: The agreed design and its reasoning are recorded in the discussion.

### [Implement the configuration in `logos-delivery`](https://github.com/logos-messaging/pm/issues/533)

**Owner**: Delivery Team

**Done when**: The node binary, `liblogosdelivery` and the Nim API build the configuration through the same code path, and the old formats are adaptors on top of it.

### [Migrate the consumers](https://github.com/logos-messaging/pm/issues/534)

**Owner**: Delivery Team

The Delivery module, `logos-delivery-go-bindings` and the fleet configuration.

### [Collect the architecture issues](https://github.com/logos-messaging/logos-delivery/issues/4827)

**Owner**: Delivery Team

**Done when**: The issues found in the architecture review are filed and ordered, as the input for the maintenance task of the first half of 2027.
