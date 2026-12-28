# LEZ SDK: Testnet v0.5

**Track:** [LEZ SDK Track](/logoscore/roadmap/lez-sdk.md)

**Estimated date of completion**: Testnet v0.5 launch

Define and deliver the Logos Execution Zone (LEZ) integration surfaces as separate Node and Wallet Logos Core modules, enabling both Logos apps and external applications hosting the Logos Core Runtime to integrate with LEZ.

Separating the Node API (chain reads, deposit tracking, commitment membership proofs, subscriptions, and transaction submission) from the Wallet API (local key handling, derivation, transaction simulation, client-side proving, and signing) keeps the sequencer internal and allows the LEZ node to run locally, on another user-owned device, or in an integrator's infrastructure without changing the wallet.

## Deliverables

### [LEZ Node API](https://github.com/logos-co/ecosystem/issues/235)

Global, non-wallet functions for following the chain, tracking deposits, confirming transactions, and submitting signed transactions.

- [ ] Finalize and document the LEZ Node API specification (RFP-027) covering transaction effects, account reads (including batch and pinned reads), commitment membership proofs, per-transaction status, subscriptions, pagination/account history, chain metadata, and transaction submission
- [ ] Deliver the LEZ Node API as a dedicated LEZ node module with a CDDL contract, keeping the sequencer as an internal component behind the node API
- [ ] Support private account sync and commitment membership proofs required by wallets without holding keys or signing
- [ ] Publish documentation and integration examples for consuming the LEZ node module locally or over a remote Runtime

### [LEZ Wallet API](https://github.com/logos-co/ecosystem/issues/236)

Local wallet operations covering key handling, derivation, local transaction simulation, client-side proving, and signing.

- [ ] Finalize and document the LEZ Wallet API specification
- [ ] Separate the wallet surface from `lez_core` into a dedicated LEZ wallet module with a CDDL contract
- [ ] Implement local transaction simulation and client-side zero-knowledge proving over private accounts
- [ ] Route all chain interactions from the wallet exclusively through the LEZ Node API so wallet execution is independent of node placement
- [ ] Support view-only access for private accounts and private shared accounts (for auditability), as well as hardware/offline signing flows
- [ ] Publish documentation and integration examples for hosting the LEZ wallet module in Basecamp, `logosctl`, or an external application via the Logos Core Runtime
