# RLN Track: Testnet v0.5 (TBD: anoncomms-pm milestone)

**Track:** [RLN Track](/anoncomms/roadmap/rln.md)

**FURPS:** [RLN FURPS](/anoncomms/furps/rln.md)

**Estimated date of completion**: Testnet v0.5 launch

**Resources Required**:
- `2` AnonComms Zerokit-RLN developers

Testnet v0.4 specified the revised on-chain design for RLN memberships: a dedicated RLN Membership Zone on Logos Blockchain, with accounting on the existing LEZ.
This milestone implements that design.

## Deliverables

### [Implement the RLN Membership Zone on Logos Blockchain with accounting on LEZ](https://github.com/logos-co/anoncomms-pm/issues/121)

**Owner**: AnonComms Zerokit-RLN

**FURPS**:

- F11. RLN memberships are registered in a dedicated RLN Membership Zone on Logos Blockchain, with accounting on the existing LEZ
- P1. The cost of registering and maintaining an RLN membership is low enough for routine use by Logos modules and their users

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Research the cost and utility of post-AI and post-quantum attacks on RLN cryptography and decide on a strategy](https://github.com/logos-co/anoncomms-pm/issues/122)

**Owner**: AnonComms Zerokit-RLN

**FURPS**:

- U10. The cost of attacking the cryptographic primitives used by RLN with AI-assisted and quantum cryptanalysis is evaluated and published
- U11. The utility to an attacker of breaking each cryptographic primitive used by RLN is evaluated and published
- U12. A strategy for protecting RLN against AI-assisted and quantum cryptanalysis is decided and published, in alignment with the wider Logos effort

**Checklist**:
- [ ] Docs: links to README.md or other docs
