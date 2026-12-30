# [Identity Track: Testnet v0.5](https://github.com/logos-co/anoncomms-pm/milestone/34)

**Track:** [Identity Track](/anoncomms/roadmap/identity.md)

**FURPS:** [Identity FURPS](/anoncomms/furps/identity.md)

**Estimated date of completion**: Testnet v0.5 launch

**Resources Required**:
- 1 AnonComms researcher for review
- Messaging Chat team ownership of libchat-side deliverables

This milestone brings first use of on-chain accounts into Logos Chat
and researches the exposure of λAccount cryptography to post-AI and post-quantum attacks.
The registry backend choice and the registry interface specification are deferred to Testnet v0.6.

## Deliverables

### [Research the cost and utility of post-AI and post-quantum attacks on λAccount cryptography and decide on a strategy](https://github.com/logos-co/anoncomms-pm/issues/112)

**Owner**: AnonComms Identity (primary), Messaging Chat (support)

**FURPS**:
- U10. The cost of attacking the cryptographic primitives used by λAccount with AI-assisted and quantum cryptanalysis is evaluated and published.
- U11. The utility to an attacker of breaking each cryptographic primitive used by λAccount is evaluated and published.
- U12. A strategy for protecting λAccount against AI-assisted and quantum cryptanalysis is decided and published, in alignment with the wider Logos effort.

**Checklist**:
- [ ] Docs: links to README.md or other docs

### [Use on-chain λAccounts in Logos Chat](https://github.com/logos-co/anoncomms-pm/issues/113)

**Owner**: Messaging Chat (primary), AnonComms Identity (review)

**FURPS**:
- U8. Logos Chat can add its chat key to the holder's account log in the on-chain registry.
- U9. Logos Chat can look up a contact's account in the on-chain registry.

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs
