# Logos Core C3A: Testnet v0.5

**Track:** [Logos Core C3A Track](/logoscore/roadmap/core-c3a.md)

**Estimated date of completion**: Testnet v0.5 launch

Initial fully-featured release of the new Logos Core (C3A) in Nim, accompanied by a reference standalone host application and the deprecation of the legacy Core.

## Deliverables

### Full-Featured Logos Core Release

Complete the production-ready release of the new Logos Core architecture and migrate core tooling and modules onto it.

- [ ] Full implementation of the new Logos Core Runtime in Nim (Runtime engine, Module Loader, Capability Authority, Module Host, Package Manager, and `logos.remote.tls-tcp` remote Runtime transport)
- [ ] Host Embedding API (`liblogos_runtime`) and language SDKs (Nim, Rust, C++) for building capability modules and embedding the Runtime
- [ ] `logosd` daemon and `logosctl` CLI with conformance against the finalized C3A specifications
- [ ] Migration of `logosctl`, Basecamp, and official catalog modules to the new architecture

### Deprecation of the Old Core

Formally sunset the legacy Qt-based Core now that C3A reaches feature completeness.

- [ ] Officially deprecate the legacy `liblogos` Core and publish its end-of-life timeline
- [ ] Freeze the legacy Core to critical maintenance and security fixes only; stop targeting it for new modules and apps
- [ ] Publish migration documentation and guidance for module and application authors moving from the old Core to C3A

### Sample Standalone App

Reference standalone host application demonstrating how external applications embed Logos Core outside Basecamp and `logosd`.

- [ ] Standalone application hosting the Logos Core Runtime (`liblogos_runtime`) directly
- [ ] Running capability modules locally (in-process and isolated via `logos-module-host`) with typed contract calls and event subscriptions
- [ ] Connecting to remote Runtimes over `logos.remote.tls-tcp` via remote module facades without changing application or module code
- [ ] Reproducible build and step-by-step developer documentation
