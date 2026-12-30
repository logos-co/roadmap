# [Service Discovery Track: Testnet v0.5](https://github.com/logos-co/anoncomms-pm/milestone/25)

**Track:** [Service Discovery Track](/anoncomms/roadmap/discovery.md)

**FURPS:** [Service Discovery FURPS](/anoncomms/furps/discovery.md)

**Estimated date of completion**: Testnet v0.5 launch

**Resources Required**:
- 2 developers for 8 weeks
- DST team ownership of relevant deliverables (see below)

## Deliverables

### [Investigate benchmark and simulation results and propose improvements to the service discovery implementation and protocol](https://github.com/logos-co/anoncomms-pm/issues/108)

**Owner**: AnonComms Discovery

**FURPS**:

- U21. An analysis of service discovery benchmark and simulation results, with proposed improvements to the implementation and protocol, is published

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Docs: links to README.md or other docs

### [Implement service discovery improvements identified from benchmarks and simulations](https://github.com/logos-co/anoncomms-pm/issues/109)

This deliverable starts from the one finding already known, the waiting time penalty for services colocated at the same IP address.
Further findings are expected from ongoing simulations and may need implementation, specification or protocol changes.

**Owner**: AnonComms Discovery

**FURPS**:

- F11. The waiting time for advertisement registration does not penalise the legitimate colocation of multiple services or modules at the same IP address
- U22. The service discovery implementation and specification are updated to address findings from benchmarks and simulations

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Benchmark service discovery against discv5 in more sophisticated simulations](https://github.com/logos-co/anoncomms-pm/issues/110)

This deliverable continues the Testnet v0.4 benchmarking with more sophisticated simulations, including sparse service lookup under different conditions.

**Owner**: DST Team (primary), AnonComms Discovery (support)

**FURPS**:

- P1. Service discovery integrated in Logos Delivery provides comparable performance to discv5 when all nodes support the same service
- P2. Service discovery integrated in Logos Delivery performs better than discv5 to find a sparse service
- P4. Sparse service lookup with service discovery is benchmarked against discv5 under a range of network conditions
- S2. Logos Delivery with integrated service discovery can be validated and benchmarked in large-scale DST simulations

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Docs: links to README.md or other docs

### [Investigate reintroducing random-walk discovery to complement service-based discovery](https://github.com/logos-co/anoncomms-pm/issues/111)

**Owner**: AnonComms Discovery

**FURPS**:

- U23. The feasibility of reintroducing random-walk discovery to complement service-based discovery, for robustness and wider exposure to the whole network, is investigated and published

**Checklist**:
- [ ] Docs: links to README.md or other docs
