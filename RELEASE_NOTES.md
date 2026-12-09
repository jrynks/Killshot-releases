# Killshot v0.1.0-beta.6

**Unsigned experimental tester prerelease. Not production-qualified. Formal
legal/privacy and independent Responsible AI launch reviews remain pending.**

## Changed since beta.5

- **Forge Kit naming:** the kit's files and the replies your coding agent gets
  now say Forge Kit, as the app does. Killshot for VS Code 0.2.3, bundled here,
  uses the same names. Tool and protocol names are unchanged, so older and newer
  versions keep working together.
- **GitHub is the only download:** Killshot ships only from this release page, as
  the Windows x64 installer and the Linux x64 AppImage. Microsoft Store and Mac
  App Store packaging has been removed.
- **yt-dlp corresponding source:** the release now includes
  `Killshot-0.1.0-beta.6-yt-dlp-sources.tar.gz`, the complete source for the
  bundled yt-dlp downloader and every library built into it. The in-app
  third-party notices say where to find it. The beta.5 release now carries
  the same archive.

For everything new since beta.4, see the
[beta.5 release notes](https://github.com/jrynks/Killshot-releases/releases/tag/v0.1.0-beta.5).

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

- `Killshot-0.1.0-beta.6-win-x64.exe`
- `Killshot-0.1.0-beta.6-linux-x86_64.AppImage`
- `SHA256SUMS.txt` and required redistribution notices/materials.
- `Killshot-0.1.0-beta.6-image-third-party-sources.tar.gz` with the image libraries'
  upstream sources, build recipes, patches and licenses (sharp-libvips 1.3.4,
  libvips 8.18.7).
- `Killshot-0.1.0-beta.6-yt-dlp-sources.tar.gz` with the complete corresponding
  source for the bundled yt-dlp executables: yt-dlp, its build recipe, and every
  library and package built into them.

The online-video downloader is the unmodified yt-dlp 2026.12.06 standalone
executable (GPL-3.0-or-later), listed in the notices. Its complete corresponding
source is `Killshot-0.1.0-beta.6-yt-dlp-sources.tar.gz` above; yt-dlp's own
source is also at <https://github.com/yt-dlp/yt-dlp/tree/2026.12.06>.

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

This beta bundles Killshot for VS Code 0.2.3. Each launch updates an older copy
in any VS Code profile that has one.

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

Before upgrading, back up projects. If you are coming from beta.4 or earlier,
keep your existing recovery key file: older copies of the operating folder still
recover with it. Killshot then asks you to set a recovery passphrase, which
replaces the key for the current folder; back up the complete operating folder
again afterwards. Install manually when
moving from an alpha; the old updater may still point at the private source
repository. Quit before installation or AppImage replacement. Update notices never
install automatically, and downgrade compatibility is not promised.

Use fictional or synthetic material only, not personal, confidential, regulated
or business-critical data. Review the [evaluation terms](https://github.com/jrynks/Killshot-releases/blob/main/LICENSE)
and [tester data-handling notice](https://github.com/jrynks/Killshot-releases/blob/main/PRIVACY.md).
Do not post project material, secrets or unreviewed logs in public issues.
