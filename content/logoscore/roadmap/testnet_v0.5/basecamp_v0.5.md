# Basecamp Enhancements and Maintenance: Testnet v0.5

**Track:** [Basecamp Enhancements and Maintenance Track](/logoscore/roadmap/basecamp.md)

**Estimated date of completion**: Testnet v0.5 launch

Notifications, the status bar, theming and Basecampium, the new default shell; the deprecated paths are removed once the new core lands.
What v0.4 didn't finish carries over here.

## Risks

| Risk                   | (Accept, Own, Mitigation)                                                                                        |
|------------------------|------------------------------------------------------------------------------------------------------------------|
| December holidays | |
| System notifications may not fit in v0.5 | Accept: lowest priority this cycle; moves to the next milestone if it doesn't land |
| Desktop layout direction not decided (free windows, or tiles + tabs + pull-out windows) | Own: decide with Alisher early in the cycle; the window manager is built only if free windows are chosen |
| The new core may not land in v0.5 | Accept: the "After the new core" items move to the next milestone; v0.5 ships on the old core, with the old app types still deprecated |

## Deliverables

- [ ] Fix all bugs raised against Basecamp this cycle
- [ ] Support the ecosystem's developers: help write new apps and modules (such as Alisher's Feedback app), and review the code that comes in for Basecamp
- [ ] Last app ports: AMM and Token run their backends as core modules, on the design system's layouts; the Blockchain app asks and answers through `intents_module`
- [ ] App and system notifications (at risk for v0.5)
  - In-app notifications: a toast and a list, posted by apps and by Basecamp
  - Basecamp's own notices, starting with "app stopped unexpectedly" with Reopen
  - Desktop notifications while Basecamp is in the background (macOS, Windows, Linux)
  - Settings → Notifications: a switch per app
- [ ] Bottom status bar: running nodes, indicators, rescue indicator
- [ ] Settings page leftovers
- [ ] Open links in the external browser, through Basecamp (apps can't open them themselves since 0.4.2)
- [ ] Translation check: every word Basecamp, its default apps and the design system show goes through `qsTr()`, and a check fails the build on one that doesn't
- [ ] Stretch: translations and localization groundwork; workspaces, widgets and docking design
- [ ] Theme choice in the Settings app: built-in themes, an Appearance picker, upload through a shell-drawn file picker
- [ ] Basecamp theme-ready: the last hard-coded colours replaced, shell surfaces as named theme slots; themes switch live in every app

### Carried over from v0.4

- [ ] In-app Basecamp updates: Basecamp published in the package index and on Logos Storage, found and installed through the package downloader
- [ ] Shell host hardening: shell choice stored outside the shell, fallback instead of a crash, safe mode
- [ ] Settings app: Settings' part of Basecamp's API as its own contract, then Settings moves out, with the module inspectors
- [ ] Package signatures: learn of revoked publisher keys without a Basecamp release

### Generic intents

- [ ] Remember the provider a person picks, change it in Settings → Intents, and show a toast on every automatic switch (with Alisher)
- [ ] The chooser shows what an intent does, from its definition, not raw names or app-written labels

### Basecampium, the new default shell

- [ ] Plan for merging Alisher's design experiments: design system and theming, a simplified default mode, layouts, and which apps the default and the fully adapted shell each get
- [ ] Opt-in desktop shell: tabs, one bar, Ctrl+K search, its own theme slots
- [ ] Versioned shell API: the host decides, the shell draws
- [ ] Split view, and dragging a tab out into its own window and back
- [ ] Phone and tablet layouts; default apps made mobile-ready
- [ ] Basecampium becomes the default; users' settings migrated; the sidebar shell kept for one release

### Activity

- [ ] Activity model: what apps publish, where it's stored, whether content may be private, how pending requests sit alongside it
- [ ] Home app: the New tab page leaves the shell and shows activity and pending requests
- [ ] Search app: ranks apps and shared items

### Desktop layout

- [ ] Decide the direction: free windows inside Basecamp, or tiles + tabs + pull-out windows
- [ ] If free windows: Basecamp window manager v1, with platform and accessibility checks on macOS, Windows and Linux

### After the new core

These wait for the new core (Core C3A track). Removing the old app types breaks apps, so it ships with the move.
If the new core doesn't land in v0.5, these move to the next milestone.

- [ ] Basecamp, `intents_module` and the default apps on the new core; its per-method and per-event access rules replace today's checks
- [ ] Remove deprecated app types, so only one UI app type remains
  - QML-only apps
  - Legacy `ui` (C++ widget) apps
  - Today's `ui_qml` apps with a built-in C++ backend, replaced by a QML view + core-module backend
  - QML intents and the QML bridge: apps ask and answer only through `intents_module`
  - Module builder: the QML-only and built-in backend paths removed
- [ ] Move to the latest Qt (6.12): Basecamp and every catalog module rebuilt and republished, Basecamp first
- [ ] Modules slow to unload: prompt the user to kill them after a timeout, on the new core's stop deadlines (carried over from v0.4)
- [ ] Basecamp on Android and iOS: the shell, default apps and design system built for mobile, shipped with the Mobile Support track
- [ ] Stretch: apps in their own processes, shown in one Basecamp window
