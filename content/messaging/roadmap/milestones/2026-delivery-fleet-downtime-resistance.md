---
title: Delivery — Resilient to Fleet Downtime
tags:
  - messaging-milestone
date: 2026-12-03
github: https://github.com/logos-messaging/pm/issues/538
---

**Targets**: Testnet v0.5

**Resources Required**:
- 1 Delivery engineer
- AnonComms, for Kademlia bootstrap
- Infra Team, for the DNS records

Logos Delivery is a decentralized network, but a node joins it through the bootstrap nodes of its preset. These are a short static list compiled into `logos-delivery`: when they are down, a restarted node cannot find the network, and changing them needs a new release. After this milestone, a node that was connected before finds the network again without the bootstrap nodes, and the list of bootstrap nodes can change without a release. Bootstrap nodes are still consulted on every start, and the peer cache is always kept up to date.

## Exit criteria

- [ ] The `logos.dev` and `logos.test` presets discover bootstrap nodes through a DNS ENR tree.
- [ ] The `logos.dev` and `logos.test` presets list their Kademlia bootstrap nodes as `/dnsaddr` addresses.
- [ ] A node that was connected before reconnects to the network after a restart while all bootstrap nodes of its preset are down.

## Decisions

| Question                                              | Owner         | Decide by  |
| ----------------------------------------------------- | ------------- | ---------- |
| Is the default peer cache storage encrypted at rest?  | Delivery Team | 2027-01-08 |

## Dependencies

- **AnonComms**: `/dnsaddr` support in Kademlia bootstrap.
- **Infra Team**: publishes the ENR tree and the `/dnsaddr` records in DNS, and keeps them up to date. The Delivery Team drives the process.

## Risks

| Risk                         | (Accept, Own, Mitigation)                                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Discovery is moving          | Peer discovery moves to the discovery plugin and to the libp2p module of Logos Core. Keep the peer cache in `logos-delivery`, independent of discovery.  |
| Stale peers                  | A cache of dead peers slows the node down. Keep only peers the node was connected to, and expire them.                                                 |
| Peer cache privacy           | The peer cache shows which peers a device talked to and when. Keep only what is needed.                   |
| Short cycle                  | The ENR tree is the smallest deliverable. Infra publishes it and the preset URLs ship in v0.42, before the end-of-year break.                           |

## Deliverables

### [Add a DNS ENR tree to the `logos.dev` and `logos.test` presets](https://github.com/logos-messaging/pm/issues/539)

**Owner**: Delivery Team, Infra Team

**Done when**: Both presets carry an `enrtree://` URL, and a node started with an outdated static list of bootstrap nodes connects to the network.

### [Deploy and support `/dnsaddr` for Kademlia bootstrap nodes](https://github.com/logos-messaging/pm/issues/540)

**Owner**: Delivery Team, AnonComms Team, Infra Team

`logos-delivery` resolves `/dnsaddr` multiaddresses in the Kademlia bootstrap list, and the fleet publishes `_dnsaddr` TXT records for the bootstrap nodes of each preset.

**Done when**: Both presets list their Kademlia bootstrap nodes as `/dnsaddr` addresses, and a node connects to the network after a bootstrap node is replaced, without a new release.

### [Remember peers across restarts](https://github.com/logos-messaging/pm/issues/541)

**Owner**: Delivery Team

Edge and Core nodes remember the peers they were connected to and use them after a restart, together with the bootstrap nodes. Enabled by default.

**Done when**: The second exit criterion is covered by an automated test.
