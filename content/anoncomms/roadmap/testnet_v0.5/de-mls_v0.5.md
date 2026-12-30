# De-MLS Track: Testnet v0.5 (TBD: anoncomms-pm milestone)

**Track:** [De-MLS Track](/anoncomms/roadmap/de-mls.md)

**FURPS:** [De-MLS FURPS](/anoncomms/furps/de-mls.md)

**Estimated date of completion**: Testnet v0.5 launch

**Resources Required**:
- 2 developers for 8 weeks

This milestone continues the Testnet v0.4 work:
hardening the de-MLS integration in libchat,
and hardening de-MLS commit ordering on SDS by improving the SDS-based ordering and finality protocols.

## Deliverables

### [Harden the de-MLS integration in libchat](https://github.com/logos-co/anoncomms-pm/issues/106)

**Owner**: AnonComms de-MLS

**FURPS**:

- R2. De-MLS handles malformed or unexpected protocol messages without aborting the host application
- R3. De-MLS groups remain consistent across repeated join, invite and leave operations

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs

### [Harden de-MLS commit ordering on SDS](https://github.com/logos-co/anoncomms-pm/issues/107)

**Owner**: AnonComms de-MLS (primary), Messaging Chat (support)

**FURPS**:

- F11. SDS is correctly tuned for de-MLS commit ordering, so that commits reach finality within a reasonable time
- U11. The SDS configuration required for de-MLS commit ordering, and any gaps in SDS for this use, are investigated and published
- R4. A de-MLS group of 50 members remains consistent and operational over one week of continuous use

**Checklist**:
- [ ] Specs: link to specs and/or API definition
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs
