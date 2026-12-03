# [Zerokit Track: Testnet v0.5](https://github.com/logos-co/anoncomms-pm/milestone/32)

**Track:** [Zerokit Track](/anoncomms/roadmap/zerokit.md)

**FURPS:** [Zerokit FURPS](/anoncomms/furps/zerokit.md)

**Estimated date of completion**: Testnet v0.5 launch

**Resources Required**:
- 2 developers for 8 weeks

## Deliverables

### [Runtime checks for resource/hash function combinations](https://github.com/logos-co/anoncomms-pm/issues/100)

**Owner**: AnonComms Zerokit

**FURPS**:

- U6. The hash function selection (Poseidon vs Poseidon2) is exposed via the runtime configuration enum
- R1. Poseidon2 proofs verify correctly and Poseidon behavior remains unchanged when Poseidon2 is enabled
- R2. A mismatch between the configured resources and hash function is reported with a specific error at validation time rather than as a generic invalid proof

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Docs: links to README.md or other docs

### Resolve Zerokit spec-conformance findings (TBD: anoncomms-pm issue)

This deliverable responds to the spec-conformance findings opened as issues on [vacp2p/zerokit](https://github.com/vacp2p/zerokit/issues) on 2026-11-26.

**Owner**: AnonComms Zerokit

**FURPS**:

- R3. Zerokit behaves as described in the published Zerokit API specification

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Docs: links to README.md or other docs

### Specify all Zerokit circuits (TBD: anoncomms-pm issue)

This deliverable enumerates and hardens all circuits ahead of a joint trusted setup ceremony planned within the next few months.

**Owner**: AnonComms Zerokit

**FURPS**:

- U10. All circuits maintained in the Zerokit track are enumerated and published in a specification

**Checklist**:
- [ ] Specs: link to specs and/or API definition

### Zerokit maintenance (TBD: anoncomms-pm issue)

**Owner**: AnonComms Zerokit

**FURPS**:

- S1. Outstanding issues and dependency updates are addressed to keep the codebase maintainable

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Docs: links to README.md or other docs
