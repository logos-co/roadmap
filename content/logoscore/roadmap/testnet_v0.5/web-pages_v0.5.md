# Web Pages in Apps: Testnet v0.5

**Track:** [Web Pages in Apps Track](/logoscore/roadmap/web-pages.md)

**Estimated date of completion**: Testnet v0.5 launch

The design comes first: a feature spec everybody approves, and only then the implementation.
The implementation items below follow the current draft and change with the approved spec.

## Risks

| Risk                   | (Accept, Own, Mitigation)                                                                                        |
|------------------------|------------------------------------------------------------------------------------------------------------------|
| December holidays | |
| The spec takes longer to agree than planned | Own: share the draft early; implementation starts only once it is approved, and what isn't built moves to the next milestone |
| How pages show inside the tab is not decided: Basecamp draws them, or a separate Web Host renders them and the tab shows its frames | Own: settle it in the spec, from two experiments |
| The web engine in Basecamp's Qt (6.9.2) no longer gets Chromium security fixes, and Basecamp moves to Qt 6.12 only after the new core | Mitigation (draft): scripts stay off for third-party pages until the engine runs on Qt 6.12 |
| The web engine adds about 100 MB to the download | Own (draft): download it only when an installed app needs it |
| The engine's sandbox may not work inside the Linux AppImage | Accept (draft): the page shows as unavailable; the engine never runs without its sandbox |

## Deliverables

### Design

- [ ] Feature spec: the permission, the component, the backend contract, limits, platforms and the threat model
- [ ] Experiments for showing pages inside the app's tab, and the choice written into the spec
- [ ] Spec approved by everybody before implementation starts

### Implementation, after the spec is approved

- [ ] Web permission in the app's signed manifest (`"web": {"appContent": true}`); scripts off unless the app asks; unknown keys refuse the install
- [ ] `LogosWebView`: a design-system component an app places in its view, with clear states (ready, loading, blocked, unavailable, crashed)
- [ ] `webRequest` in the backend's contract: the app's backend answers every request its page makes, within size, time and concurrency limits
- [ ] A web engine with no network of its own: no direct connections, WebRTC off
- [ ] First release on macOS and Linux
- [ ] OpenMetrics shows its Grafana dashboard, relayed through a small core module
- [ ] The LNS browser and Dufs can move to it (both lost their web views in 0.4.2)
- [ ] Security review before release
- [ ] Developer guide: adding web pages to an app, and what isn't supported (remote pages, camera and microphone, a script bridge to modules)
