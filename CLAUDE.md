# CLAUDE.md

> **Mandatory**: You must strictly follow all guidelines outlined in the [AGENTS.md](./AGENTS.md) file.

## Project Overview

`gws` is a Rust CLI tool (v0.9.1) for interacting with Google Workspace APIs (Drive, Gmail, Calendar, Sheets, Admin, etc.). It dynamically generates its command surface at runtime by parsing Google Discovery Service JSON documents — it does **not** use pre-generated API client libraries.

- **Language**: Rust (Edition 2021)
- **License**: Apache-2.0
- **Binary**: `gws`
- **Repository**: https://github.com/googleworkspace/cli

## Quick Reference

```bash
cargo build                      # Build (dev mode)
cargo clippy -- -D warnings      # Lint (warnings treated as errors)
cargo test                       # Run tests
cargo fmt -- --check             # Check formatting
cargo check                      # Type-check without building
```

## Architecture

### Two-Phase Argument Parsing

1. **Phase 1**: Parse `argv[1]` to identify the service (e.g., `drive`)
2. **Phase 2**: Fetch the service's Discovery Document (cached 24h), build a dynamic `clap::Command` tree, then re-parse remaining arguments

### Source Layout

| File | Purpose |
|------|---------|
| `src/main.rs` | Entrypoint, two-phase CLI parsing, method resolution |
| `src/discovery.rs` | Serde models for Discovery Document + fetch/cache logic |
| `src/services.rs` | Service alias → Discovery API name/version mapping |
| `src/auth.rs` | OAuth2 token acquisition via env vars, encrypted credentials, or ADC |
| `src/auth_commands.rs` | `gws auth` subcommands: login, logout, setup, status, export |
| `src/credential_store.rs` | AES-256-GCM encryption/decryption of credential files |
| `src/commands.rs` | Recursive `clap::Command` builder from Discovery resources |
| `src/executor.rs` | HTTP request construction, response handling, schema validation |
| `src/schema.rs` | `gws schema` command — introspect API method schemas |
| `src/formatter.rs` | JSON/YAML output formatting |
| `src/error.rs` | Structured JSON error output |
| `src/setup.rs` | OAuth setup and project initialization |
| `src/setup_tui.rs` | Terminal UI for setup wizard (ratatui + crossterm) |
| `src/validate.rs` | Input validation for security (path safety, URL encoding) |
| `src/generate_skills.rs` | Generate AI skill definitions from Discovery Documents |
| `src/helpers/` | Service-specific helpers (calendar, chat, docs, drive, gmail, sheets, etc.) |

### Key Directories

```
src/              # Core Rust source code
src/helpers/      # Service-specific helper modules
skills/           # 94+ AI skill definitions for Google Workspace services
scripts/          # Build and utility scripts (coverage, releases)
docs/             # Documentation and VHS demo tape files
art/              # ASCII art for demo videos
templates/        # Template files
.github/workflows/ # CI/CD (10 workflows)
```

## Critical Conventions

### Do NOT Add Crates for Google APIs

This project uses **dynamic Discovery** — not generated client libraries. To add a new service, register it in `src/services.rs`. Do NOT add Google API crates to `Cargo.toml`.

### Input Validation & Security

This CLI is frequently invoked by AI agents. **Always validate untrusted inputs** (CLI arguments):

| Scenario | Validator | Rejects |
|----------|-----------|---------|
| File output paths | `validate::validate_safe_output_dir()` | Absolute paths, `../`, symlinks outside CWD, control chars |
| File input paths | `validate::validate_safe_dir_path()` | Absolute paths, `../`, symlinks outside CWD, control chars |
| Enum/allowlist values | clap `value_parser` | Any value not in allowlist |
| URL path segments | `crate::helpers::encode_path_segment()` | Unencoded slashes, spaces, special chars |
| Resource names | `crate::helpers::validate_resource_name()` | Path traversal (`..`), control chars, URL-breaking chars |

Environment variables are trusted; validation applies to CLI arguments only.

### Changesets (Required for ALL PRs)

Every PR must include a changeset file at `.changeset/<descriptive-name>.md`:

```markdown
---
"@googleworkspace/cli": patch
---

Brief description of the change
```

Use `patch` for fixes/chores, `minor` for new features, `major` for breaking changes.

### Test Coverage

- The `codecov/patch` check requires new/modified lines to be covered by tests
- Extract testable helper functions — don't embed logic in `main`/`run`
- Write tests for both happy paths AND rejection paths (e.g., pass `../../.ssh` and assert `Err`)
- Test dependencies: `serial_test` (serial execution), `tempfile` (temp files)

### Code Style

- **Formatter**: `cargo fmt` (standard rustfmt defaults)
- **Linter**: `cargo clippy -- -D warnings` (all warnings are errors)
- **Git hooks** (`lefthook`): pre-commit runs fmt + clippy; pre-push runs test + check
- **Package manager**: Use `pnpm` (not `npm`) for any Node.js operations

### URL Safety

```rust
// CORRECT — encode path segments
let url = format!("https://api.example.com/v1/files/{}",
    crate::helpers::encode_path_segment(file_id));

// CORRECT — use reqwest .query() for query params
client.get(url).query(&[("q", user_query)]).send().await?;

// CORRECT — validate resource names
let project = crate::helpers::validate_resource_name(&project_id)?;
```

## Key Dependencies

| Crate | Purpose |
|-------|---------|
| `clap` v4 | CLI argument parsing (with derive macros) |
| `reqwest` v0.12 | HTTP client (JSON, streaming, rustls) |
| `tokio` v1 | Async runtime |
| `serde` / `serde_json` | Serialization |
| `yup-oauth2` v12 | OAuth2 authentication |
| `aes-gcm` v0.10 | AES-256-GCM credential encryption |
| `ratatui` v0.30 / `crossterm` v0.29 | Terminal UI for setup wizard |
| `keyring` v3.6 | OS keyring for credential storage |
| `anyhow` / `thiserror` | Error handling |

## Environment Variables

### Authentication

| Variable | Description |
|----------|-------------|
| `GOOGLE_WORKSPACE_CLI_TOKEN` | Pre-obtained OAuth2 access token (highest priority) |
| `GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE` | Path to OAuth credentials JSON |
| `GOOGLE_WORKSPACE_CLI_KEYRING_BACKEND` | `keyring` (default) or `file` (for Docker/CI/headless) |
| `GOOGLE_APPLICATION_CREDENTIALS` | Standard Google ADC path (fallback) |

### Configuration

| Variable | Description |
|----------|-------------|
| `GOOGLE_WORKSPACE_CLI_CONFIG_DIR` | Override config directory (default: `~/.config/gws`) |
| `GOOGLE_WORKSPACE_CLI_CLIENT_ID` | OAuth client ID |
| `GOOGLE_WORKSPACE_CLI_CLIENT_SECRET` | OAuth client secret |
| `GOOGLE_WORKSPACE_PROJECT_ID` | GCP project ID override |
| `GOOGLE_WORKSPACE_CLI_SANITIZE_TEMPLATE` | Default Model Armor template |
| `GOOGLE_WORKSPACE_CLI_SANITIZE_MODE` | `warn` (default) or `block` |

All variables can also live in a `.env` file (loaded via `dotenvy`).

## CI/CD

GitHub Actions workflows cover:
- **ci.yml**: Tests, lint, clippy, skills verification, multi-platform builds (7 targets)
- **release.yml**: Automated release with cargo-dist and npm publishing
- **coverage.yml**: Code coverage reporting (LLVM-based)
- **policy.yml**: Changeset and commit policy checks
- **generate-skills.yml**: AI skill generation from Discovery Documents

## PR Labels

- `area: discovery` — Discovery document fetching, caching, parsing
- `area: http` — Request execution, URL building, response handling
- `area: docs` — Documentation
- `area: tui` — Setup wizard, picker, input fields
- `area: distribution` — Nix flake, cargo-dist, npm packaging
- `area: auth` — OAuth, credentials, multi-account, ADC
- `area: skills` — AI skill generation and management

## Demo Videos

Generated with [VHS](https://github.com/charmbracelet/vhs) (`.tape` files). Use double quotes for simple strings, backtick quotes when typed text contains JSON with double quotes. ASCII art title cards live in `art/`.
