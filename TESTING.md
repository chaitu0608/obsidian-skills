# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **All checks passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| validate | PASS | 0s | `python3 '/private/tmp/claude-501/-Users-chaitu0608-Library-Application-Support-Claude-scratch-workspaces-db5d305c-9545-4198-b22e-df2d6bf5783` |

## What this means

This repo is agent skills and plugin manifests. All 4 manifests (Claude, Cursor, Agents) parse, and all 7 skills have valid frontmatter, matching names and real instructions.

## Output

<details><summary>validate — PASS</summary>

```text
manifest ok: ./plugins/obsidian/gemini-extension.json
manifest ok: ./plugins/obsidian/plugin.json
manifest ok: ./plugins/obsidian/.claude-plugin/plugin.json
manifest ok: ./.cursor-plugin/marketplace.json
manifest ok: ./.agents/plugins/marketplace.json
manifest ok: ./.claude-plugin/marketplace.json
ok  defuddle  (name=defuddle)
ok  json-canvas  (name=json-canvas)
ok  knap  (name=knap)
ok  obsidian-bases  (name=obsidian-bases)
ok  obsidian-cli  (name=obsidian-cli)
ok  obsidian-headless  (name=obsidian-headless)
ok  obsidian-markdown  (name=obsidian-markdown)
7 skills, 0 problems
```

</details>


## Agent Stack guide check

Install commands for Claude Code, Antigravity and Grok Bot match the README.
