<p align="center">
  <img src="assets/hero.svg" alt="Log Viewer" width="100%">
</p>

<p align="center">
  <a href="https://github.com/viggomeesters/obsidian-log-viewer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/viggomeesters/obsidian-log-viewer?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-green?style=flat-square"></a>
  <img alt="Minimum app version 1.5.0+" src="https://img.shields.io/badge/minimum-1.5.0%2B-7c3aed?style=flat-square">
  <img alt="Read-only" src="https://img.shields.io/badge/mode-read--only-0f766e?style=flat-square">
</p>

# Log Viewer

Log Viewer is a read-only plugin for browsing `.log` files in Obsidian. It is built for AI-output, agent logs, build logs, local automation output, and quick inspection of plaintext logs without leaving the vault.

![Log Viewer preview](assets/screenshot.svg)

## Features

- Opens `.log` files in a dedicated view.
- Shows a structured log table by default.
- Detects common timestamps, including ISO 8601, `YYYY-MM-DD HH:mm:ss`, `YYYYMMDD-HHmm`, and epoch values.
- Detects severity labels such as `FATAL`, `ERROR`, `WARN`, `NOTICE`, `INFO`, `DEBUG`, and `TRACE`.
- Filters visible lines by text, severity, and timestamp presence.
- Keeps a raw source view with line numbers and lightweight highlighting.
- Preserves unstructured lines and stack traces with raw fallback behavior.
- Displays line counts, timestamp counts, structured-line counts, severity counts, and render cap status.
- Applies a 10,000-line render cap to keep Obsidian responsive.
- Stays read-only by design: it never writes back to log files.

## Large files

Logs can become large quickly. Log Viewer parses the file locally and renders the first 10,000 lines to avoid flooding Obsidian with a huge DOM tree. Additional lines are counted and reported in the warning area.

## Privacy and security

Log Viewer does not make network requests and does not send vault content to external services. It does not use the system clipboard. It reads files through the vault API and renders a local view.

## Why read-only?

Logs are evidence. Editing or normalizing them can damage timestamps, stack traces, multiline records, and raw diagnostic context. Log Viewer intentionally avoids writing to disk in v0.1.

## Installation

### Community plugin directory

Install from the [Obsidian Community directory](https://community.obsidian.md/plugins/log-viewer) or search for Log Viewer in Settings → Community plugins → Browse.

### Manual installation

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/viggomeesters/obsidian-log-viewer/releases/latest).
2. Create this folder in your vault: `.obsidian/plugins/log-viewer/`.
3. Put the downloaded files in that folder.
4. Reload the app.
5. Enable **Log Viewer** in **Settings -> Community plugins**.

### BRAT installation

For beta testing, install the plugin with [BRAT](https://github.com/TfTHacker/obsidian42-brat) using this repository URL:

```text
https://github.com/viggomeesters/obsidian-log-viewer
```

## Usage

Open any `.log` file in your vault. The file opens with Log Viewer.

Use the toolbar to:

- filter visible lines
- filter by severity
- filter by timestamp presence
- switch between structured log and raw source views
- refresh the file after external changes

## Development

```bash
npm install
npm run build
npx tsc --noEmit
npm test
```

For local development, copy or symlink this repository into `.obsidian/plugins/log-viewer/` inside a test vault.

## Release process

Community plugin files are installed from GitHub releases. For each release:

1. Update `manifest.json`, `package.json`, `package-lock.json`, `versions.json` and `CHANGELOG.md`, and merge that to `main`.
2. Run `./scripts/release-local.sh <version>` (see [CONTRIBUTING.md](CONTRIBUTING.md#releasing)). It checks and builds a clean clone, creates a tag that exactly matches `manifest.json.version`, and attaches `main.js`, `manifest.json`, `styles.css` and `SHA256SUMS.txt` as release assets.

## Community directory

Log Viewer is listed in the [Obsidian Community directory](https://community.obsidian.md/plugins/log-viewer).

## License

[MIT](LICENSE)


[Obsidian 1.15.1 assessment: checked source, local results and remaining host validation](docs/obsidian-1.15.1.md).
