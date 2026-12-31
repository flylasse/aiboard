# AIUP Marketplace copy, adapted for any agent

Part of the [AI Unified Process Marketplace](https://github.com/AI-Unified-Process/marketplace), changed so that it does
not assume one particular coding agent. `AGENTS.md` in the repository root says how to use it.

## Source

| | |
|---|---|
| Commit | `2d8a7f18ebf51b51b49809879fcfe9b78dcc4a3c` (`main`, 2026-12-30) |
| Version | `aiup-core` 3.36.0 |
| Copied | 2026-12-30 |

**Included:** `aiup-core/`, `docs/workflow.md`, `docs/guides/`, `docs/templates/`, `LICENSE`, `NOTICE`.

**Left out:** the layer and stack plugins (Java, .NET, Node and web front ends; none covers a native Android app), the
evaluation scenarios, the installation guides, the pipelines, and the manifests for one agent's plugin system
(`aiup-core/.claude-plugin/`, `aiup-core/.mcp.json`). The neutral `plugin.json` and `mcp.json` are kept.

## What was changed

Every changed file says so in a comment near its top. The method, the artifact formats and the scripts are untouched.

- `docs/templates/CLAUDE.md` is now `docs/templates/AGENTS.md`, and the project setup guide says `AGENTS.md`.
- Instructions that named one agent's tools, folders, plugin cache or settings now describe what any host may offer:
  the clarify checklists, `spec-review`, `stack`, `use-case-implement`, `use-case-test`, `use-case-coverage`,
  `test-case-implement` and the layer skill guide.
- The two files in `aiup-core/agents/` lost their agent-specific `tools:` and `model:` lines; a sentence saying "run
  read-only" replaces the tool list. They can be run as a sub-agent or followed as a checklist.
- The installation section of `aiup-core/README.md` is replaced.
- Links to files that are not in this copy point to the Marketplace at the commit above.

## Refreshing

With a Marketplace clone that has the new commit, apply what changed upstream on top of the adaptations, from the
repository root:

```sh
git -C <clone> diff <commit above> <new commit> -- aiup-core docs/workflow.md docs/guides docs/templates LICENSE NOTICE \
  ':!aiup-core/.claude-plugin' ':!aiup-core/.mcp.json' > marketplace.patch
git apply --reject --directory=vendor/aiup-marketplace marketplace.patch
```

Resolve any `*.rej` file by hand (a change to the upstream `docs/templates/CLAUDE.md` belongs in `AGENTS.md`), delete the
patch and the `*.rej` files, and update the commit in this file and in the links that carry it. Then check for new
agent-specific text; only this README should match:

```sh
grep -rniE 'claude|anthropic|AskUserQuestion' vendor/aiup-marketplace
```

## Licence

Apache License 2.0 (`LICENSE`), with the attribution in `NOTICE`. This is a modified copy and not the official AI Unified
Process Marketplace.
