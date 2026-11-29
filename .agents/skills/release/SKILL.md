---
name: release
description: Use when preparing or verifying a tagged release of angelscript-agent-kit across all plugin manifests.
---

# Release

## Pre-release checklist

1. Align `"version"` to `X.Y.Z` across all four manifests checked by `.github/workflows/release.yml`:
   - `plugins/angelscript/.claude-plugin/plugin.json`
   - `plugins/angelscript-mcp/.claude-plugin/plugin.json`
   - `.codex-plugin/plugin.json`
   - `gemini-extension.json`
2. Ensure the `@angelscript-tools/mcp` version in `plugins/angelscript-mcp/.mcp.json`, `gemini-extension.json`, and `MCP_ARGS` in `scripts/validate.py` stays consistent.
3. Add a `## [X.Y.Z]` section to `CHANGELOG.md` following Keep a Changelog with a `**Full Changelog**` link.
4. Run the validation script locally before tagging:
   ```sh
   python -I scripts/validate.py
   ```

## Release workflow (`.github/workflows/release.yml`)

Triggered when the user pushes tag `vX.Y.Z`:

1. Runs `python scripts/validate.py`.
2. Checks that all four manifests declare `"version": "X.Y.Z"`.
3. Extracts the `## [X.Y.Z]` section from `CHANGELOG.md` into `notes.md`.
4. Creates the GitHub Release via `gh release create "$GITHUB_REF_NAME" --title "$GITHUB_REF_NAME" --notes-file notes.md`.

## Rules

- Keep `README.md` / `docs/README.es.md` and `CONTRIBUTING.md` / `docs/CONTRIBUTING.es.md` in sync when installation or contribution instructions change.
- Only the user commits, tags, or pushes.
