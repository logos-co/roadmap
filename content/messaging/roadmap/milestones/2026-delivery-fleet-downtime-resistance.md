---
title: Delivery — Resilient to Fleet Downtime
tags:
  - messaging-milestone
date: 2026-12-03
github:
---

**Targets**: Testnet v0.5

**Resources Required**:
- 1 Delivery engineer
- AnonComms, for Kademlia bootstrap
- Fleet operators, for the DNS records

Logos Delivery is a decentralized network, but a node joins it through the bootstrap nodes of its preset. These are a short static list compiled into `logos-delivery`: when they are down, a restarted node cannot find the network, and changing them needs a new release. After this milestone, a node that was connected before finds the network again without the bootstrap nodes, and the list of bootstrap nodes can change without a release.

## Exit criteria

- [ ] The `logos.dev` and `logos.test` presets discover bootstrap nodes through a DNS ENR tree.
- [ ] The `logos.dev` and `logos.test` presets list their Kademlia bootstrap nodes as `/dnsaddr` addresses.
- [ ] A node that was connected before reconnects to the network after a restart while all bootstrap nodes of its preset are down.

## Decisions

| Question                                                                              | Owner         | Decide by  |
| ------------------------------------------------------------------------------------- | ------------- | ---------- |
| Is the peer cache needed for Edge nodes, Core nodes, or both?                         | Delivery Team | 2027-01-08 |
| Who signs and publishes the ENR tree, and how is it updated when the fleet changes?   | Delivery Team | 2027-01-08 |

## Dependencies

- **AnonComms**: `/dnsaddr` support in Kademlia bootstrap.
- **Fleet operators**: publish the ENR tree and the `/dnsaddr` records in DNS, and keep them up to date.

## Risks

| Risk                         | (Accept, Own, Mitigation)                                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Discovery is moving          | Peer discovery moves to the discovery plugin and to the libp2p module of Logos Core. Keep the peer cache in `logos-delivery`, independent of discovery.  |
| Stale peers                  | A cache of dead peers slows the node down. Keep only peers the node was connected to, and expire them.                                                 |
| Short cycle                  | The DNS ENR tree is small and goes first, so the fleet change can be deployed before the end-of-year break.                                            |

## Deliverables

### Add a DNS ENR tree to the `logos.dev` and `logos.test` presets

**Owner**: Delivery Team, Infra Team

**Done when**: Both presets carry an `enrtree://` URL, and a node started with an outdated static list of bootstrap nodes connects to the network.

### Deploy and support `/dnsaddr` for Kademlia bootstrap nodes

**Owner**: Delivery Team, AnonComms Team, Infra Team

`logos-delivery` resolves `/dnsaddr` multiaddresses in the Kademlia bootstrap list, and the fleet publishes `_dnsaddr` TXT records for the bootstrap nodes of each preset.

**Done when**: Both presets list their Kademlia bootstrap nodes as `/dnsaddr` addresses, and a node connects to the network after a bootstrap node is replaced, without a new release.

### Remember peers across restarts

**Owner**: Delivery Team

Nodes remember the peers they were connected to and use them after a restart, including Edge nodes started through `liblogosdelivery`. Enabled by default.

**Done when**: The second exit criterion is covered by an automated test.
