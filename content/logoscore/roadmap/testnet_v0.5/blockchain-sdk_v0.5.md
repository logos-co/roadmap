# Logos Blockchain SDK: Testnet v0.5

**Track:** [Logos Blockchain SDK Track](/logoscore/roadmap/blockchain-sdk.md)

**Estimated date of completion**: Testnet v0.5 launch

Define and deliver the Logos Blockchain integration surfaces as separate Node and Wallet Logos Core modules, enabling both Logos apps and external applications hosting the Logos Core Runtime to integrate with Logos Blockchain cleanly.

Separating the Node API (global, non-wallet chain reads and transaction submission) from the Wallet API (local key handling, derivation, client-side proving, and signing) ensures that a wallet reaches its node solely through the Node API—allowing the node to run locally in the application, on another user-owned device, or in an integrator's infrastructure without changing the wallet.

## Deliverables

### [Blockchain Node API](https://github.com/logos-co/ecosystem/issues/219)

Global, non-wallet functions for reading chain state and submitting already-signed transactions.

- [ ] Finalize and document the Logos Blockchain Node API specification for external and enterprise integration
- [ ] Separate the node surface from the combined `blockchain_module` into a dedicated Logos Blockchain node module with a CDDL contract
- [ ] Expose chain state queries, transaction status, and signed transaction submission through the Logos Core Runtime (no key handling or signing)
- [ ] Publish documentation and integration examples for consuming the node module locally or over a remote Runtime

### [Blockchain Wallet API](https://github.com/logos-co/ecosystem/issues/258)

Local wallet operations covering key handling, derivation, client-side zero-knowledge proving, and signing.

- [ ] Finalize and document the Logos Blockchain Wallet API specification
- [ ] Separate the wallet surface from the combined `blockchain_module` into a dedicated Logos Blockchain wallet module with a CDDL contract
- [ ] Route all chain interactions from the wallet exclusively through the Blockchain Node API so wallet execution is independent of node placement
- [ ] Support watch-only accounts and hardware/offline signing flows
- [ ] Publish documentation and integration examples for hosting the wallet module in Basecamp, `logosctl`, or an external application via the Logos Core Runtime
