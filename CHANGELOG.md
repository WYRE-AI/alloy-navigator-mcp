# Changelog

All notable changes to this project will be documented in this file. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

Per-version release notes for tagged releases are published on the [GitHub Releases page](https://github.com/WYRE-AI/alloy-navigator-mcp/releases) - `semantic-release` generates them from commit history at release time.

## [Unreleased]

### Security

- Bump vite to 7.3.8 (via vitest ^3.2.4) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Changed

- **Docker image now runs on Node.js 26 (`node:26-alpine`); Node.js 22 is the minimum.** Node.js 20 reached end of life on 2026-04-30. This releases the Node 26 base image bump merged in #5.

### Fixed

- Apply the early `/mcp` request body size check only to POST so unsupported methods still return `405 Method Not Allowed` after authentication.

- **The HTTP transport no longer exits on a malformed request (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that does not parse
  (or a target such as `//`) threw inside the request listener before authentication. The
  target is now parsed against a fixed base, so `Host` is no longer consulted, and a target
  that still cannot be parsed gets a `400` JSON response while the server keeps running.

### Added

- Initial v1 release: 4 read-only tools covering Alloy Navigator's generic object-class API - list/search objects of any class (Incidents, Work Orders, Computers, Consumables, SoftwareCatalog, etc.), get a single object's full field data, get an object's activity/history log, and resolve a field's reference/classification values. OAuth2 client_credentials (application account) authentication against a per-instance base URL - Alloy Navigator has no shared hosted endpoint; every instance is on-prem or self-hosted-cloud. See README's Scope section for the full list of deliberately excluded workflow-action, object-creation, and administration endpoints.
