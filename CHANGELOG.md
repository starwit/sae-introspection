# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- `sae-watch`: new `Source Frametime` field in the log line (time between the source timestamps of consecutive frames)

### Fixed
- `sae-watch`: `Display Frametime` is now the local time since the previous frame was displayed (or written to stdout with `--no-gui`), instead of the time between source timestamps; the first frame shows `-` instead of a bogus value

## [1.2.0]

### Added
- `sae-echo`, `sae-record` and `sae-watch` now read both base64-encoded and raw stream payloads (detected per message), so they also work with publishers that don't use base64

### Changed
- Bump visionlib to 1.4.0
- `sae-play` no longer creates the default consumer group (`visionlib-default-group`) on the streams it publishes to
- The missing-`libturbojpeg` hint (error message and README) now mentions the alternative package name `libturbojpeg0`

## [1.1.1]

### Changed
- `libturbojpeg` is only required by `sae-watch` and `sae-record -d`; these exit with an installation hint if it is missing
- Bump visionlib to 1.2.0 (loads libturbojpeg lazily)

## [1.1.0]

### Added
- `sae-echo`: `-d/--dump-file` reads messages from a `.saedump` file instead of Valkey (prompts for streams)
- `sae-echo`: `-n/--max-messages` stops after N messages
- `--version` flag on all tools
- GitHub workflow for creating releases

### Changed
- `sae-echo` output is now JSON Lines (one object per line); IDs (`objectId`, `saeUuid`) are rendered as hex
- Bump visionlib to 1.1.2 (linear-time saedump splitter)

## [1.0.0]

Initial versioned release, containing `sae-echo`, `sae-play`, `sae-plot`, `sae-record` and `sae-watch`.
