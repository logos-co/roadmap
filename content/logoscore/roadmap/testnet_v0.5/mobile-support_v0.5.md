# Mobile Support: Testnet v0.5

**Track:** [Mobile Support Track](/logoscore/roadmap/mobile-support.md)

**Estimated date of completion**: Testnet v0.5 launch

Reference mobile host application and initial set of Logos apps supported on mobile devices (Android and iOS).
These will be built on top of Logos Core C3A.

## Deliverables

### Sample Mobile App

Reference mobile application demonstrating how Android and iOS apps embed Logos Core and interact with both local and remote modules.

- [ ] Mobile app (Android and iOS) hosting the Logos Core Runtime (`liblogos_runtime`) in-process
- [ ] Running capability modules locally (`direct_static`) under Capability Authority policy
- [ ] Connecting to remote Runtimes (e.g., a desktop `logosd` node) over `logos.remote.tls-tcp` for remote module calls and events
- [ ] Reproducible mobile builds, mobile audit checks, and developer documentation

### Chat App

- [ ] Basic Chat app with a "light" local Delivery node

### Storage App

- [ ] Basic Storage app with a "download-only" local Storage node
