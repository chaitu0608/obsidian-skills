# Obsidian Skills in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) by Obsidian · License: MIT (see LICENSE).

**Layer:** Second Brain — An Obsidian wiki that AI agents write and keep tidy for you: you collect sources, they do the bookkeeping.

## What it is

Skills that follow the Agent Skills spec, made by the Obsidian team. They teach an agent wikilinks, embeds, callouts and properties, how to write Bases (database views) and Canvas files, and how to drive Obsidian from the command line. Works with Claude Code, Codex, Antigravity, Cursor, Grok Bot and more.

## Its job in a swarm

The style guide. Pages the agent writes come out as proper Obsidian notes, so links, the graph and Bases all work.

## Install

```bash
claude plugin marketplace add obsidianmd/obsidian-skills && claude plugin install obsidian@obsidian-skills
```

## Quick start

```bash
# Claude Code
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills

# Antigravity
agy plugin install https://github.com/obsidianmd/obsidian-skills

# Grok Bot: open "Obsidian for Grok Bot" and choose Add to Grok Bot
```

## Wiring it in, step by step

1. Install the plugin for your agent.
2. Ask the agent to write notes "as Obsidian Markdown with properties".
3. Use Bases for tables over page properties.
4. Update later with claude plugin update obsidian@obsidian-skills.

## Works well with

- **Agent Client** — Chat with Claude Code, Codex, Gemini CLI, Grok Build and other agents right inside Obsidian. ([mirror](https://github.com/chaitu0608/obsidian-agent-client))
- **LLM Wiki (Karpathy)** — An idea file: an AI builds and maintains a personal wiki from everything you save. ([mirror](https://github.com/chaitu0608/llm-wiki))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `ls -d ~/.claude/plugins/*/*obsidian* ~/.claude/plugins/cache/*/obsidian* >/dev/null 2>&1` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/obsidianmd/obsidian-skills
