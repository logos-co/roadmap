# [Mix Track: Testnet v0.5](https://github.com/logos-co/anoncomms-pm/milestone/33)

**Track:** [Mix Track](/anoncomms/roadmap/mix.md)

**FURPS:** [Mix FURPS](/anoncomms/furps/mix.md)

**Estimated date of completion**: Testnet v0.5 launch

**Resources Required**:
- `2` AnonComms Mix developers
- Storage Team ownership of relevant deliverables (see below)
- Messaging Delivery Team support for the combined Mix and Delivery module

Hidden services are specified in this milestone. Their implementation (Mix FURPS F11, F12) is deferred to a later milestone.

## Deliverables

### [Specify and implement Poisson-rate cover traffic generation](https://github.com/logos-co/anoncomms-pm/issues/87)

**Owner**: AnonComms Mix

**FURPS**:

- F17. Nodes generate cover traffic at a Poisson rate rather than a constant rate so that cover and real traffic are indistinguishable in timing
- U20. Poisson-rate cover traffic generation is published in a specification

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Specify hidden services and research provider anonymity techniques](https://github.com/logos-co/anoncomms-pm/issues/43)

**Owner**: Storage Team (primary), AnonComms Mix (support)

**FURPS**:

- U10. The protocol allowing hidden service provisioning, discovery and access is published in a specification
- U17. The anonymity limitations of the mix hidden services approach and alternative provider anonymity techniques are evaluated and published

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Docs: links to README.md or other docs

### [Specify and implement a basic connection management strategy for the Mix and Delivery module](https://github.com/logos-co/anoncomms-pm/issues/104)

**Owner**: AnonComms Mix (primary), Messaging Delivery (support)

**FURPS**:

- F23. The combined Mix and Delivery module manages its libp2p connections according to a published connection management strategy
- U25. A connection management strategy for libp2p-based Logos modules, covering Mix and Logos Delivery, is published

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Specify and implement improved path selection for sessions and long-lived services](https://github.com/logos-co/anoncomms-pm/issues/114)

**Owner**: Storage Team (primary), AnonComms Mix (support)

**FURPS**:

- F24. Nodes can reuse path choices across the messages of a session so that the chance of selecting a fully compromised path does not keep growing with the number of messages sent
- F25. Applications can choose between path selection profiles that trade anonymity against path diversity and availability
- F26. Long-lived services can maintain a bounded set of active paths that rotate over time, limiting cumulative exposure to compromised paths over the service lifetime
- U27. Improved path selection for sessions and long-lived services is published in a specification

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Implement locally-weighted path selection based on configured peer trust levels](https://github.com/logos-co/anoncomms-pm/issues/115)

**Owner**: AnonComms Mix

**FURPS**:

- F16. Nodes can configure a trust level for peers that results in locally-weighted path selection

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Research a separate mix network with message-size differentiation for storage-like use cases](https://github.com/logos-co/anoncomms-pm/issues/116)

**Owner**: AnonComms Mix

**FURPS**:

- U26. The feasibility of a separate mix network with message-size differentiation for storage-like use cases is researched and published

**Checklist**:
- [ ] Docs: links to README.md or other docs

### [Research the cost and utility of post-AI and post-quantum attacks on Mix cryptography and decide on a strategy](https://github.com/logos-co/anoncomms-pm/issues/117)

**Owner**: AnonComms Mix

**FURPS**:

- U28. The cost of attacking the cryptographic primitives used by Mix with AI-assisted and quantum cryptanalysis is evaluated and published
- U29. The utility to an attacker of breaking each cryptographic primitive used by Mix is evaluated and published
- U30. A strategy for protecting Mix against AI-assisted and quantum cryptanalysis is decided and published, in alignment with the wider Logos effort

**Checklist**:
- [ ] Docs: links to README.md or other docs
