# [Identity Track: Testnet v0.5](https://github.com/logos-co/anoncomms-pm/milestone/34)

**Track:** [Identity Track](/anoncomms/roadmap/identity.md)

**FURPS:** [Identity FURPS](/anoncomms/furps/identity.md)

**Estimated date of completion**: Testnet v0.5 launch

**Resources Required**:
- 1 AnonComms researcher for review
- Messaging Chat team ownership of libchat-side deliverables

This milestone settles the registry design for λAccount:
the registry backend choice on the Logos Blockchain
and the registry interface specification.
It also brings first use of on-chain accounts into Logos Chat.

## Deliverables

### [Investigate dedicated Identity Zone for registry](https://github.com/logos-co/anoncomms-pm/issues/71)

**Owner**: Messaging Chat

**FURPS**:
- U7. The registry backend choice on the Logos Blockchain (LEZ program vs dedicated Identity Zone) is evaluated and documented.

**Checklist**:
- [ ] Docs: links to README.md or other docs
- [ ] Specs: link to specs and/or API definition

### [Specify registry interface](https://github.com/logos-co/anoncomms-pm/issues/72)

**Owner**: Messaging Chat

**FURPS**:
- U2. The registry interface (lookup, write authorisation) is published in a specification.

**Checklist**:
- [ ] Specs: link to specs and/or API definition

### Use on-chain λAccounts in Logos Chat (TBD: anoncomms-pm issue)

**Owner**: Messaging Chat (primary), AnonComms Identity (review)

**FURPS**:
- U8. Logos Chat can add its chat key to the holder's account log in the on-chain registry.
- U9. Logos Chat can look up a contact's account in the on-chain registry.

**Checklist**:
- [ ] Code: link to GitHub issues/PRs/Epic
- [ ] Dogfood: link to dogfooding session/artefact
- [ ] Docs: links to README.md or other docs
