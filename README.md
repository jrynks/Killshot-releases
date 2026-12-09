# Killshot beta

**Experimental unsigned tester beta. Not production-qualified. Formal
legal/privacy and independent Responsible AI launch reviews are pending.**

Turn project evidence into workshop decisions, a reviewed PRD and a live VS Code
coding workspace.

Killshot brings Preparation, Discover, Disrupt, Design, Develop and Preview into
one encrypted desktop workspace. Keep source citations close to decisions, explore
grounded and inferred concepts in Oracle, work on canvases, and use Artemis, Chat,
Pantheon and Symposium to move the work forward with human review.

## In this beta

- Artemis guides you through a 13-stop tour in five chapters, with hands-on
  steps: add a source, add a note and send a Pantheon message. **Help** in the
  profile menu is a chaptered instruction manual.
- Calmer screens throughout: a one-row header with **⋯**, an Inbox that counts
  decision cards, a chat-first Pantheon dock, an Oracle overview that names
  clusters, and status-first settings pages.
- Roomier AI canvas layouts with standard Figma/Miro-style connectors, and
  **Tidy up**, which re-lays out notes without AI.
- Odyssey lists real stories only, and Hunt is now **Guided stories**.
- Pantheon specialists for responsible AI (Dike), security (Argus) and
  architecture (Daedalus).
- Local Model Control Plane with spend caps, an Inbox of decisions and project
  triggers.
- Chat request recovery plus model-assisted workshops, research and conversations
  with visible activity.
- Recording/transcription review against originals before sharing. Video reviews
  run locally, and online video imports are available.
- A live VS Code connection rather than an exported Forge Kit.
- Bundled Killshot for VS Code 0.2.3, using Copilot tools and MCP instead of the
  deprecated `@killshot` chat participant.
- Optional project-level VS Code AI sharing between connected peers.
- Project backups, a recovery passphrase, permission-controlled peer
  collaboration and security/reliability hardening.
- **AI-First Transformation Hub & cross-role handoffs:** 5 dedicated AI
  Transformation canvases, deterministic SVG/JSON UX visual exports in Forge
  Kits, local Executive Readout exports (PDF, self-contained HTML, PowerPoint
  `.pptx`), Backlog exports (GitHub Issues, Jira/Linear/Azure DevOps CSV +
  approved MCP push preview), and a Customer Workshop Facilitation Mode (plain-English
  AI Facilitator labels, synced timer, blind dot-voting, curated agenda).
- **External tool hub & Figma design bridge:** 12 first-class OAuth 2.1 hosted
  MCP plugins (Figma, Microsoft Work IQ, Atlassian, Linear, Notion, Miro,
  Sentry, Supabase, Vercel, Context7, Higgsfield, Bright Data), a shared Figma
  design & Variables/tokens registry (`spec/figma/` and `spec/design-tokens.json`),
  and cross-domain ingestion of Figma & build records into Oracle and PRD context.
- **Shared build loop & Local Loopback MCP Server:** shared build activity,
  `ASSUMPTIONS.md` back-sync with 1-click promotion to Decisions/PRD, embedded
  loopback-only live prototype preview (`killshot-preview:`), and an opt-in
  token-protected Local MCP Server (`127.0.0.1`) for Cursor, Windsurf, Claude
  Code, Copilot CLI, and JetBrains.
- **Model-free Contributor onboarding & `mailto:` invites:** invite-first setup
  without a local model wall, `mailto:` invitation composer with download links
  and minimal steps, and confirmation-gated `killshot-peer:` OS deep links.
- A separately consented safety evaluator; its pass is not an accuracy guarantee.

## Downloads

The tester prerelease is **v0.1.0-beta.6** for **Windows x64** and **Linux x64**.
macOS is not part of this release.

Get the installers from the [versioned release](https://github.com/jrynks/Killshot-releases/releases/tag/v0.1.0-beta.6):

| Platform | Asset |
| --- | --- |
| Windows x64 | `Killshot-0.1.0-beta.6-win-x64.exe` |
| Linux x64 | `Killshot-0.1.0-beta.6-linux-x86_64.AppImage` |
| Verification | `SHA256SUMS.txt` and required third-party notices/materials |

Use the [releases page](https://github.com/jrynks/Killshot-releases/releases),
not `/releases/latest`, to find beta prereleases. This is a downloads-only
repository; application source is not published here.

## Before installing

- Read the [evaluation terms](LICENSE) and [tester data-handling notice](PRIVACY.md).
  Use fictional or synthetic material only, not personal, confidential, regulated
  or business-critical data. Formal launch reviews are pending.
- Both installers are unsigned. Automated checks run on Windows Server 2022 and
  Ubuntu 24.04 x64; this is not a claim that every consumer OS or upgrade path has
  been qualified. Report compatibility problems without sensitive attachments.
- Compare the exact download with `SHA256SUMS.txt`. Checksums detect changed bytes;
  they do not establish publisher identity. Unsigned Windows builds can trigger
  SmartScreen or organizational blocks. If blocked, stop and request review rather
  than disable protections.
- On Linux, make the verified AppImage executable and run it. Keep a working,
  unlocked GNOME Keyring or KWallet; setup stops if protected storage is unavailable.
  The binary uses the Ubuntu 24.04 runtime baseline. Older distributions may not
  load its native components. Unprivileged user namespaces must also be permitted:
  on Ubuntu 24.04, configure an administrator-approved AppArmor user-namespace
  allowance for this specific AppImage. Packaged Linux Killshot refuses to start
  with `--no-sandbox` or Chromium sandboxing disabled; never disable system
  protections.
- Choose a primary connection and a different, separately consented safety evaluator.
  Killshot for VS Code remains the default. Eligible ChatGPT accounts can link in
  the browser; SuperGrok / X Premium+ device sign-in is experimental, unofficial
  and subject to provider eligibility or revocation. Enter the code displayed in
  Killshot only on the provider's verification page. Do not share codes or tokens.
  Hosted services can receive authorized evidence and charge for generation and
  evaluation. Applying a primary connection does not authorize fallback.
- Peers can join without configuring their own model. Project AI sharing is
  optional. When enabled and selected, task evidence and
  authorized images can be processed on another project peer's device and its
  configured model/evaluator services. Review sharing controls and those services'
  terms before using it.
- If an API-key or custom connection is shown as needing review, check the
  saved provider and model before relying on it. A listed preset alone does not
  establish that your account, deployment or plan is ready.
- Keep the recovery passphrase separately from the operating folder. Additional local voice and
  transcription tools require downloads. Peer networking is optional and may ask
  for firewall approval.

## VS Code extension setup

If you plan to use VS Code on this device, install it before creating your first local Killshot profile. Killshot
includes the platform-specific extension and its integrity manifest, installs
the verified VSIX automatically, and on each launch updates an older Killshot
extension, including in VS Code profiles that keep their own copy. Normal setup
needs no separate VSIX download.
Retry from **Global settings > Connections & services > Killshot for VS Code** if installation needs attention.

Use normal Copilot Agent chat with `#killshotProjects`, `#killshotReadProject`
and `#killshotSearchProject`, or an approved MCP client. Do not select
`@killshot`; that deprecated chat entry was removed in extension 0.1.3 (this beta bundles 0.2.3).
Live project context requires Killshot to be open and unlocked. If the old chat
entry remains after upgrading, save your work and restart VS Code.

## Upgrading and getting help

Before upgrading, back up projects. Coming from beta.4 or earlier, also keep your
existing recovery key file: older copies of the operating folder still recover with
it. Killshot asks you to set a recovery passphrase, which replaces the key for the
current folder; then back up the complete operating folder again. Quit Killshot before
running an installer or replacing an AppImage. Moving from an alpha requires manual
installation: older updaters may not discover this repository. No downgrade
compatibility is promised. Beta update checks open downloads; they do not silently
install them.

**Known issue on Windows (beta.5 and beta.6):** if the operating folder is in
OneDrive, or another program is using its files, Killshot can stop on **Workspace
locked / The local service stopped**. Quit Killshot from its system-tray menu,
pause OneDrive syncing (or close the other program), then start Killshot again.
Don't choose **Unlock workspace**, **Choose a new folder** or **Recover a folder**
for this: in these betas, Unlock can move the vault aside and start an empty
workspace. The next beta fixes this.

If you already chose **Unlock workspace**, nothing was deleted. If Killshot then
showed an empty workspace, your previous vault files were moved into a
`vault-backup-<date and time>` folder inside the operating folder (there may be
more than one). Leave the operating folder as it is and
[open an issue](https://github.com/jrynks/Killshot-releases/issues) to contact the
maintainer before changing anything. **Show diagnostics folder** in the
system-tray menu collects startup details; review and redact them before sharing.

Public issues are for non-sensitive bug descriptions. Never upload project
material, credentials, recovery keys, crash dumps or unreviewed historical logs.
No private support-upload route is established for this tester release.

## Third-party components

The release includes per-platform notices and native media source materials, plus
`Killshot-0.1.0-beta.6-image-third-party-sources.tar.gz` for the separately shipped
image libraries. It contains upstream sources, build recipes, patches, licenses
and hashes. Third-party modification, replacement and relinking rights are not
restricted by the proprietary evaluation terms.

The online-video downloader is the unmodified yt-dlp 2026.12.06 standalone
executable (GPL-3.0-or-later), a separate program listed in the notices. Its
complete corresponding source, covering yt-dlp, its build recipe and every library
and package built into it, is `Killshot-0.1.0-beta.6-yt-dlp-sources.tar.gz`.
