# AngelScript Agent Kit

This kit packages an AngelScript agent skill and the [angelscript-mcp](https://github.com/angelscript-tools/angelscript-mcp) MCP server so AI coding agents can write, check, and refactor AngelScript (`.as`) scripts against a host application's API.

## Using the AngelScript MCP tools

Use the angelscript MCP tools for any task that touches `.as` scripts, `.as.predefined` host stubs or `angelscript.rules.json`. AngelScript looks like C++ but differs in places, and each host application registers its own API. Do not guess either.

1. Call `angelscript_project_info` first. If it returns a warning, ask the user its question only when your task depends on the missing information (for example, host calls without a stub). Otherwise finish with the defaults and mention the gap in your report.
2. Before calling a host function or type, look it up with `angelscript_host_api`. If it has no match, the host does not provide it: do not invent it.
3. Read with `angelscript_file_outline`, `angelscript_find_symbol` and `angelscript_describe_symbol`. Check callers with `angelscript_find_references` before changing a signature.
4. Edit with your own file tools. The angelscript tools read files from disk and never see unsaved text.
5. Run `angelscript_check` after every edit and fix every error before you report done.
6. Rename with `angelscript_rename_symbol`: preview first, then `apply=true`.

Name symbols as `Namespace::Class::member`, or pass `path/to/file.as:LINE` when a name is ambiguous. More detail is in `plugins/angelscript/skills/angelscript/`.

## Repository layout

- `plugins/angelscript/`: inert skill plugin (`SKILL.md`, references, `.claude-plugin/plugin.json`, `icon.png`).
- `plugins/angelscript-mcp/`: MCP plugin manifest and `.mcp.json`.
- `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, `gemini-extension.json`: platform manifests.
- `scripts/validate.py`, `scripts/eval.py`, `evals/`: validation gate and agent evaluation harness.
- `docs/`: Spanish mirrors (`docs/README.es.md`, `docs/CONTRIBUTING.es.md`).

## Validation, evaluation, and style

```sh
python -I scripts/validate.py
python -I scripts/validate.py --compile /abs/path/to/asc
ruff format --check scripts evals
python -I scripts/eval.py codex --mcp-entry /abs/path/to/angelscript-mcp/dist/index.js --lsp-path /abs/path/to/angel_lsp --scenario fix-errors
```

- Follow `.editorconfig` and `ruff.toml` (Python line length 120; `ruff format --check` checks formatting without modifying files; existing formatting drift in `scripts/eval.py` is open—do not reformat).
- Never mention retired or unknown tool names in Markdown (`scripts/validate.py` fails).
- Never include personal paths, emails, or usernames in any file; keep `docs/*.es.md` in sync.
- Only the user commits, pushes, or tags.

## Skills

- [build-and-test](.agents/skills/build-and-test/SKILL.md): validate manifests, skill rules, and run scenario evals.
- [release](.agents/skills/release/SKILL.md): prepare and verify a tagged release across plugin manifests.
