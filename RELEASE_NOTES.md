# Killshot v0.1.0-beta.4

**Unsigned experimental tester prerelease. Not production-qualified. Formal
legal/privacy and independent Responsible AI launch reviews remain pending.**

## Changed since beta.3

- **Sources-first navigation, Stories & Swarm IA:** refreshed desktop shell,
  sources-first project navigation, Pixar-style shared Stories and Canvas Story
  replay with explicit error recovery, orchestrated missions, fuller workshop
  notes, and Brain/Swarm carousel & layout polish.
- **Local Model Control Plane:** unified local metering and governance with
  atomic concurrent spend caps, an exception inbox, project triggers (with
  overlap protection), and pre-model prompt-injection screening, without
  weakening safety-evaluator isolation.
- **Artemis Tour & onboarding refresh:** 24 brief stops in five chapters,
  updated for the new IA, Stories and Swarm, with saved-stop resume, OAuth
  refresh hardening, and a model/safety readiness check before the first project.
- **Chat, Brain & PRD reliability:** improved chat request recovery, Brain
  compaction/synthesis framing preservation, PRD inline-mark normalization, and
  automatic model retest improvements.
- **Security & integration hardening:** bundled Killshot VS Code extension
  0.1.4 (hardened Windows `terminal.run` direct spawning), SSRF-hardened remote
  source freshness checks, and bounded MCP tool discovery pagination.

## Included workflows

Killshot connects project evidence to workshop decisions, a PRD you review and a
live VS Code coding workspace. This beta brings together:

- Preparation, Discover, Disrupt, Design, Develop and Preview, with editable
  workshop canvases and a shared PRD.
- Artemis onboarding, a fictional tutorial and a first-project checklist.
- Brain evidence exploration with distinct source-grounded and inferred concepts.
- Chat, Swarm and Assemble for model-assisted product work and conversations.
- Recording/source review, interruption recovery and permission-controlled sharing.
- Encrypted local storage, separate recovery keys and portable project backups.
- VS Code and linked primary connections, optional consented provider fallback,
  and a distinct, separately consented safety evaluator.

## Downloads

- `Killshot-0.1.0-beta.4-win-x64.exe`
- `Killshot-0.1.0-beta.4-linux-x86_64.AppImage`
- `SHA256SUMS.txt` and required redistribution notices/materials.
- `Killshot-0.1.0-beta.4-image-third-party-sources.tar.gz` with the image libraries'
  upstream sources, build recipes, patches and licenses.

Only Windows x64 and Linux x64 are in this tester release. Packages are unsigned.
Automated native checks run on Windows Server 2022 and Ubuntu 24.04 x64; consumer
OS coverage, interactive wizard testing and every upgrade/recovery path are not
claimed. Unsigned packages may trigger protection warnings. Verify
the release origin and hashes, and do not disable OS or organizational protections.
Checksums are not publisher authentication.

## Setup, updates and limits

For your own connection, configure a primary model and a different safety-check
model. Peers can join without a local model configuration. Hosted generation
and evaluation can cost money and receive authorized project evidence. A safety
pass does not prove accuracy. Additional local voice/transcription models download separately;
Linux needs an unlocked supported keyring. Peer networking/firewall approval is optional.
Optional project AI sharing sends authorized task evidence to the selected peer
and its configured model/evaluator services; those services' terms and charges apply.
Linux also needs permitted user namespaces: on Ubuntu 24.04, configure an
administrator-approved AppArmor user-namespace allowance for this specific
AppImage. Packaged Linux Killshot refuses `--no-sandbox` and disabled Chromium
sandboxing rather than silently bypassing it; do not disable system protections.

Linked account support depends on provider terms, plan and model availability;
the SuperGrok subscription route is unofficial and distinct from xAI API-key billing.
Never post device codes, account identifiers or tokens in public issues.

**Unresolved tester report:** **Workspace locked / The local service stopped**
on Windows is not diagnosed or claimed fixed by this release. The VS Code
extension's automatic installation was confirmed separately. Keep the existing
workspace and use **Show diagnostics folder** in Killshot's system-tray menu to
collect startup details. Do not delete/recreate the workspace or post unreviewed
logs publicly.

Back up projects and save the recovery key before upgrading. Install manually when
moving from an alpha; the old updater may still point at the private source
repository. Quit before installation or AppImage replacement. Update notices never
install automatically, and downgrade compatibility is not promised.

Use fictional or synthetic material only, not personal, confidential, regulated
or business-critical data. Review the [evaluation terms](https://github.com/jrynks/Killshot-releases/blob/main/LICENSE)
and [tester data-handling notice](https://github.com/jrynks/Killshot-releases/blob/main/PRIVACY.md).
Do not post project material, secrets or unreviewed logs in public issues.
