# Changelog

All notable changes to Log Viewer are documented here.

## [0.1.4] - 2026-12-15

- Recognise `NOTICE` as a log level, between `WARN` and `INFO` (thanks @Jaelights).
- Keep a bracket that opens the message: `[INFO] [worker] started` now shows `[worker] started`, and JSON messages keep their opening brace (thanks @Jaelights).

## [0.1.3] - 2026-12-15

- Log level and path colours come from the theme (Obsidian's `--color-*` variables), so they follow the theme and light/dark mode. The fatal, error and warn counts in the summary mix that colour with the text colour, so they stay readable on light themes.

## 0.1.2 - 2026-11-16

- Maintenance verification for Obsidian 1.15.1 on macOS desktop.
- Add reproducible official Obsidian lint checks; no runtime code change.

## 0.1.1 - 2026-10-25

- Cross-platform production build.
- Current Community installation documentation.

## 0.1.0 - 2026-06-07

- Initial public release.
- Add read-only `.log` file view.
- Add structured log table with line numbers, timestamp column, severity badges, message column, and raw fallback.
- Add filters for text, severity, and timestamp presence.
- Add raw source view with line numbers and lightweight timestamp, severity, and path highlighting.
- Add timestamp detection for ISO 8601, `YYYY-MM-DD HH:mm:ss`, `YYYYMMDD-HHmm`, and epoch values.
- Add stack trace and multiline continuation handling.
- Add warnings for mostly unstructured text and large-file render caps.
