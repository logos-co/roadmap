# [Mix Track: Testnet v0.4](https://github.com/logos-co/anoncomms-pm/milestone/26)

**Track:** [Mix Track](/anoncomms/roadmap/mix.md)

**FURPS:** [Mix FURPS](/anoncomms/furps/mix.md)

**Estimated date of completion**: Testnet v0.4 launch

**Resources Required**:
- `2` AnonComms Mix developers
- Messaging Delivery Team support for the combined Mix and Delivery module

## Deliverables

### [Specify and implement basic key rotation for forward secrecy](https://github.com/logos-co/anoncomms-pm/issues/90)

**Owner**: AnonComms Mix

**FURPS**:

- F20. Mix nodes rotate their keys so that compromise of a current key does not reveal previously routed traffic
- U24. Basic mix key rotation for forward secrecy is published in a specification

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Package Mix and Logos Delivery as a single module deployable as entry, exit or intermediate node](https://github.com/logos-co/anoncomms-pm/issues/91)

**Owner**: AnonComms Mix (primary), Messaging Delivery (support)

**FURPS**:

- F21. A single module packaging Mix together with Logos Delivery can operate as an intermediate mix node, an entry node, or an exit node
- F22. Logos Delivery routes Lightpush over Mix within the combined Mix and Delivery module acting as entry and exit node

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs
