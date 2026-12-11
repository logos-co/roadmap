---
title: Messaging API — Ready for Status and Chat
tags:
  - messaging-milestone
date: 2026-10-29
github: https://github.com/logos-messaging/pm/issues/520
---

**Targets**: Testnet v0.5

**Resources Required**:
- Delivery Team

Status and Logos Chat are the first applications built on the Messaging API, and they need features beyond General Availability. This milestone collects them. More deliverables are added as the integrations surface them.

## Exit criteria

- [ ] An application can learn the maximum message size before sending, for each anonymity level.
- [ ] An application is told when a message was not sent through Mix.
- [ ] `nim-sds` does not lose a message because of a bloom filter false positive.

## Risks

| Risk                      | (Accept, Own, Mitigation)                                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| SDS changes break Status  | Status Communities run `nim-sds` in production. Changes of this release keep the wire format, and are tested against `status-go`.  |

## Deliverables

### [Messaging API exposes message size limits to applications](https://github.com/logos-messaging/pm/issues/522)

**Owner**: Delivery Team

Applications segment messages above the network limit themselves, so the Messaging API tells them the limits and fails oversized messages cleanly.

**Done when**: the Messaging API reports the maximum payload size per anonymity level ([logos-delivery#4688](https://github.com/logos-messaging/logos-delivery/issues/4688)), and reports whether a `Preferred` message was sent through Mix ([logos-delivery#4690](https://github.com/logos-messaging/logos-delivery/issues/4690)). Both are available in the Go bindings and in the Delivery module.

### [Make `nim-sds` follow the SDS specification](https://github.com/logos-messaging/nim-sds/issues/136)

**Owner**: Delivery Team

The four priority gaps between `nim-sds` and the [SDS specification](https://lip.logos.co/anoncomms/raw/sds.html), in this order:
- "possibly acknowledged" state ([nim-sds#139](https://github.com/logos-messaging/nim-sds/issues/139)), so that a bloom filter false positive does not drop a message from the outgoing buffer
- Lamport clock ([nim-sds#137](https://github.com/logos-messaging/nim-sds/issues/137))
- ephemeral messages ([nim-sds#143](https://github.com/logos-messaging/nim-sds/issues/143))
- own messages ignored, separate resend periods ([nim-sds#142](https://github.com/logos-messaging/nim-sds/issues/142))

**Done when**: the first two are released. The other two are delivered if capacity allows.
