# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

Use GitHub's private vulnerability reporting instead:
<https://github.com/Pondsi/ModelSelectorOpenClaw/security/advisories/new>

If that is not available to you, open a minimal issue **in this repository** asking for a
private channel **without any technical detail**, and the maintainer will reach out.

Please include, when you can:

- the version (`version` in `SKILL.md` frontmatter) and the host (dsh / OpenClaw / Claude Code / Cursor / …);
- the exact command and the console output, redacted of secrets;
- a description of the impact and, if possible, a minimal reproduction.

## Scope

In scope: this repository — `SKILL.md`, `README.md`, `说明.md`, `CHANGELOG.md`, `SPONSORS.md`,
`LICENSE`, `checksums.txt`, `scripts/pcl-patch.ps1`, `scripts/pcl-model-picker.v*.js`,
`platform/pcl-watchdog.ps1`, `platform/README.md`, `.github/*`, `sponsors/*`.

Out of scope: the upstream OpenClaw installation that the scripts patch
(`<npm-global>/node_modules/openclaw/dist/control-ui/`) — report OpenClaw issues upstream.

## Design boundaries worth knowing

This project is **not** "no shell" software: it is a local PowerShell installer plus a
browser-side enhancement, and it patches the local OpenClaw package directory **by design**
(disclosed in `SKILL.md`). Exactly these operations happen:

- `scripts/pcl-patch.ps1` (local installer/remover): appends or replaces **one** `<script>`
  line in `dist/control-ui/index.html` (backed up as `index.html.bak-pcl` on first run),
  copies `pcl-model-picker.v8.js` into `assets/`, and keeps only the two newest
  `pcl-model-picker.v*.js`. `-Remove` reverts everything.
- `platform/pcl-watchdog.ps1` (optional, GitHub package only): registers the per-user
  scheduled task `BigLobster-PclModelPickerRepair`, which re-runs the installer unattended
  (default every 15 minutes, `-ExecutionPolicy Bypass`). Before **every** repair it verifies
  the SHA-256 of the installer and the JS asset against pinned values cross-checked with
  `checksums.txt`, and refuses to inject on any mismatch or unknown build (fail closed),
  raising an alert at `%USERPROFILE%\.openclaw\logs\pcl-model-picker-watchdog.alert.log`.
  Treat the local repository copy as trusted input; the pin table does not protect against a
  rewrite of the watchdog script itself — the root of trust is this repository's published
  `checksums.txt` and git history.
- The browser-side enhancement makes **no external network requests**: its only request is a
  **same-origin** `fetch('./')` used to detect server-side updates. No telemetry; no data
  leaves the machine.
- No credentials, session data or configuration are read; the enhancement only changes the
  model picker's DOM/CSS. The scripts never read cookies, tokens or password stores.

## Response

Reports are acknowledged as soon as possible. A fix is released with a new patch version,
`checksums.txt` is recomputed, and the changelog entry names the issue without exposing the
reporter.
