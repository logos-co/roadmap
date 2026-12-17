---
title: "Testnet version 0.4: release notes"
tags: testnet
---

> **Corrected 2026-12-16.** These notes were written before the release. Three items they listed did not ship in v0.4, or shipped only on the `logos.dev` network: Mix cover traffic, Mix key rotation on the testnet, and in-app Basecamp updates. The affected lines are marked below.

## Blockchain

### Logos Execution Zone

- **Transactional actor model**: Programs compose atomically and exchange messages asynchronously across public and private execution.
  - This is the stable LEZ programming model intended for mainnet; no further model changes are planned except essential fixes, such as security patches.
- **Private transaction fees**: Fees are handled within private transaction proofs. Wallets estimate fees through dry runs.
- **Atomic deposits**: Deposits from the base layer into LEZ no longer require the previous finality wait.
- LEZ sequencer: Runs as a Logos Core module.

### Base Layer

- **Eras**: Chain behaviour and consensus parameters can change through a hard fork at an era boundary.

## Storage

- **Faster downloads over mix**: The download path over Mix was reworked. Mix is off by default in the Storage module, and measurements of the speed-up are not yet published ([logos-storage-pm#35](https://github.com/logos-storage/logos-storage-pm/issues/35)).
- **Naming service**: A stable identifier can point to updated content as its CID changes.
- Automatic discovery of Mix and DHT proxies, replacing manual pool configuration.

## Messaging

### Delivery

- **Messaging API — General Availability**
- Maintenance: At least half of the baseline technical-debt issues closed; target modular architecture agreed.
- Store Sync: Implementation hardening, with DST sign-off planned for v0.5.

### Chat

- **Self-healing groups**: Recovery from missed messages and group forks, using SDS and the Ordering Policy component.
- Group reliability: Tools to diagnose forks and measure reliability.

## AnonComms

- **RLN membership allocation service**: End-to-end allocation of testnet memberships, with pluggable authentication.
  - Separate registry and allocation service for Mix memberships.
- **Mix in Delivery**: Mix runs inside the Delivery module. Chat sends through Mix by default when the node holds a Mix membership, and over relay otherwise.
  - Deploying the combined module as an entry, exit, or intermediate node is still in progress ([anoncomms-pm#91](https://github.com/logos-co/anoncomms-pm/issues/91), [logos-delivery-module#183](https://github.com/logos-co/logos-delivery-module/issues/183)).
  - Basic key rotation for forward secrecy: implemented, and enabled on the `logos.dev` network only. The `logos.test` preset, which Chat uses, does not rotate Mix keys yet.
  - Poisson-rate cover traffic generation: not in this release. It moved to a later testnet ([anoncomms-pm#87](https://github.com/logos-co/anoncomms-pm/issues/87)).
- Service Discovery: Delivery plugin integration and a simplified module API.
- De-MLS: `libchat` integration hardened against malformed messages and repeated membership operations.
- Oracle: Price fetching from multiple independent sources and basic dispute detection.
- Zerokit: Poseidon2 support, runtime checks for resource/hash-function mismatches, and static analysis of Poseidon and Poseidon2 circuits.

## Basecamp and Apps

- **Bitcoin Wallet and Bitcoin Node** (`bitcoind`), with supporting modules.
- **Zcash Wallet and Zcash Node** (`zebrad`), with supporting modules.
- Revamped Signer: Shared by the Ethereum and Bitcoin wallets, with a unified Keystore and Keycard support.
- Basecamp: Standalone app launching, a new UI backend path, download-source selection, package signature checks, and trusted-key management.
  - In-app Basecamp updates are not in this release ([logos-basecamp#319](https://github.com/logos-co/logos-basecamp/issues/319)).

## Logos Core

- C3A: Proof of concept for the new Core architecture (CDDL Contract Commitment Architecture), available alongside the current Core.

