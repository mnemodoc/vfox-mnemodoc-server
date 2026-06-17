# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A [mise](https://mise.jdx.dev) tool plugin written in Lua that installs [mnemodoc-server](https://github.com/mnemodoc/mcp-server) binaries from GitHub releases.

## Commands

```bash
# Run tests (links plugin locally and installs a version)
mise run test

# Install Lua tooling
mise install
```

## Architecture

The plugin follows the mise vfox plugin convention. All hooks receive a global `PLUGIN` table (defined in `metadata.lua`) and a `RUNTIME` table injected by mise (`RUNTIME.osType`, `RUNTIME.archType`).

**Hook execution flow:**

1. `hooks/available.lua` — fetches available versions from GitHub tags API via `lib/versions.lua`
2. `hooks/pre_install.lua` — builds the download URL and fetches the sha256 checksum via `lib/base.lua` + `lib/checksum.lua`
3. `hooks/post_install.lua` — renames the downloaded binary (`mnemodoc-server-{os}-{arch}`) to `mnemodoc-server` under `bin/`, sets executable bit
4. `hooks/env_keys.lua` — adds `bin/` to `PATH`

**Library responsibilities:**

- `lib/util.lua` — `get_platform()` maps `RUNTIME.osType`/`RUNTIME.archType` to the release naming convention (`darwin-arm64`, `linux-amd64`, etc.); `install_from_map()` and `install_from_list()` for post-install binary setup
- `lib/base.lua` — constructs GitHub release URLs (`github_download_url`, `github_checksum_url`)
- `lib/checksum.lua` — downloads and parses the `.sha256` sidecar file (format: `<hash>  <filename>`)
- `lib/versions.lua` — fetches and parses GitHub tags, strips the `v` prefix; uses `MISE_GITHUB_TOKEN` / `GITHUB_API_TOKEN` / `GITHUB_TOKEN` if set

**Release asset naming** (from `mnemodoc/mcp-server`):
```
mnemodoc-server-{os}-{arch}
mnemodoc-server-{os}-{arch}.sha256
```

`types/mise-plugin.lua` is LuaCATS annotations for IDE support only — not loaded at runtime.
