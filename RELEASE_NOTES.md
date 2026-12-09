# Killshot v0.1.0-beta.5

**Unsigned experimental tester prerelease. Not production-qualified. Formal
legal/privacy and independent Responsible AI launch reviews remain pending.**

## Changed since beta.4

- **One-row header:** the header never wraps. At narrow widths, less-used
  controls move into **⋯**, which shows a dot only when something needs you.
- **Inbox decision cards:** the badge counts decisions, not every held output.
  A dot marks status alerts, and **Discard changes** confirms from a card's **⋯** menu.
- **Chat-first Pantheon dock:** drafts, coaching and starters no longer crowd the
  conversation, and deferred work reads **Waiting**, not **Working**. New
  specialists cover responsible AI (Dike), security (Argus) and architecture (Daedalus).
- **Calmer, simpler pages:** screens across the app, including Sources, Preview,
  Symposium and every settings page, lead with status and one primary action,
  with explanations behind **About**.
- **Oracle:** the 3D map opens on a decluttered overview that names clusters,
  and the Oracle toolbar stays on one row.
- **Forge:** readiness and **Set up / Open / Continue in VS Code** fit on one
  screen, and a stalled readiness check says so and offers **Retry readiness**.
- **Guided stories:** Hunt is now Guided stories, and Odyssey lists real stories
  only: characters, a problem, a change and an arc.
- **Canvases:** AI layouts are roomier and use standard Figma/Miro-style
  connectors. **Tidy up** in the Organize menu re-lays out notes without AI, and
  one Undo reverses it.
- **Current product names everywhere:** Odyssey, Oracle, Pantheon, Symposium,
  Masquerade and Forge, in screens and service messages alike.
- **Onboarding and Help:** a refreshed 13-stop Artemis tour, and a chaptered
  **Help** manual in the profile menu.
- **Also new since beta.4:** a recovery passphrase replaces the recovery key;
  Workshop Mode, executive story and readout exports, backlog push previews and an
  opt-in Local MCP server; Artemis Gardener drafts; local video reviews replace
  Gemini whole-video uploads, and online video imports are added; the safety
  check never reviews output its own model wrote.

## Included workflows

Killshot connects project evidence to workshop decisions, a PRD you review and a
live VS Code coding workspace. This beta brings together:

- Preparation, Discover, Disrupt, Design, Develop and Preview, with editable
  workshop canvases and a shared PRD.
- Artemis onboarding, a fictional tutorial and a first-project checklist.
- Oracle evidence exploration with distinct source-grounded and inferred concepts.
- Chat, Pantheon and Symposium for model-assisted product work and conversations.
- Recording/source review, interruption recovery and permission-controlled sharing.
- Encrypted local storage, a separate recovery passphrase and portable project backups.
- VS Code and linked primary connections, optional consented provider fallback,
  and a distinct, separately consented safety evaluator.

## Downloads

- `Killshot-0.1.0-beta.5-win-x64.exe`
- `Killshot-0.1.0-beta.5-linux-x86_64.AppImage`
- `SHA256SUMS.txt` and required redistribution notices/materials.
- `Killshot-0.1.0-beta.5-image-third-party-sources.tar.gz` with the image libraries'
  upstream sources, build recipes, patches and licenses (sharp-libvips 1.3.4,
  libvips 8.18.7).

The online-video downloader is the unmodified yt-dlp 2026.12.06 standalone
executable (GPL-3.0-or-later), listed in the notices. Its source, pinned
dependencies and build instructions are at
<https://github.com/yt-dlp/yt-dlp/tree/2026.12.06>.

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

This beta bundles Killshot for VS Code 0.2.1. Each launch updates an older copy
in any VS Code profile that has one.

**Unresolved tester report:** **Workspace locked / The local service stopped**
on Windows is not diagnosed or claimed fixed by this release. The VS Code
extension's automatic installation was confirmed separately. Keep the existing
workspace and use **Show diagnostics folder** in Killshot's system-tray menu to
collect startup details. Do not delete/recreate the workspace or post unreviewed
logs publicly.

Before upgrading, back up projects and keep your existing recovery key file:
older copies of the operating folder still recover with it. Beta.5 asks you to
set a recovery passphrase, which replaces the key for the current folder. Then
back up the complete operating folder again. Install manually when
moving from an alpha; the old updater may still point at the private source
repository. Quit before installation or AppImage replacement. Update notices never
install automatically, and downgrade compatibility is not promised.

Use fictional or synthetic material only, not personal, confidential, regulated
or business-critical data. Review the [evaluation terms](https://github.com/jrynks/Killshot-releases/blob/main/LICENSE)
and [tester data-handling notice](https://github.com/jrynks/Killshot-releases/blob/main/PRIVACY.md).
Do not post project material, secrets or unreviewed logs in public issues.
