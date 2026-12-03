# Changelog

## 0.2.4

- Verified native LLM API registration, all five tool schemas, tool responses and administrator checks on Core 2026.12.0. Release CI now runs against this Core image.

## 0.2.3

- Adapted the native LLM API to Home Assistant Core 2026.11.3: `probatio` tool schemas, explicit tool ownership, administrator-only API metadata and `ToolResult` responses.
- Preserved the compatibility path for older supported Core versions and the existing five-tool MCP contract.
- Added an isolated compatibility check in the official Core 2026.11.3 image to release CI.

## 0.2.2

- Added `aarch64` alongside `amd64` to the Home Assistant app metadata.
- Release CI builds and smoke-tests both architectures, then publishes a single GHCR multi-architecture image and the HACS archive.
- Confirmed the existing five-tool MCP and native integration load on Home Assistant Core 2026.9.4, the latest stable release at publication time.

## 0.2.1

- Fixed Core/journal log reads rejected by Supervisor with HTTP 400: the generic HTTP client accepts all response media types instead of requiring JSON.
- Kept the five-tool contract and existing JSON/text/binary decoding, authentication, redaction and output limits.
- No Core restart or integration configuration change is required; update the companion app.

## 0.2.0

- Original integration and companion brand icons, including local HA brand assets.
- Public HACS integration and Home Assistant app repository.
- Prebuilt amd64 GHCR image and release automation with locked dependencies.
- Automatic discovery supports the repository companion and migration from the local app.
- Removed site-specific addresses and routing from the distributed source and skill.
- Preserved the five-tool contract, native LLM API, internal Supervisor authorization and automatic bridge identity.

## 0.1.1

- Internal Core/Influx networking and automatic Supervisor-mediated bridge pairing.
- Removed manually configured HA and bridge tokens.

## 0.1.0

- Initial generic MCP engine, native HA integration, skill and live acceptance checks.
