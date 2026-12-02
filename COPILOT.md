# Caveman for GitHub Copilot

Everything this repository ships for Copilot, and how the pieces differ.
Copilot is a **direct host**: Caveman's native integrations never route,
compress, or meter Copilot model traffic. Only the explicit opt-in in
[Route one session through the proxy](#route-one-session-through-the-proxy)
sends a session through the local proxy.

## Install the plugin

The Copilot CLI installs a plugin from a GitHub repository subdirectory:

```bash
copilot plugin install JuliusBrussee/caveman:.copilot-plugin
```

That installs the three response skills (`caveman`, `ultracave`, `megacave`) and
three CLI agents (`caveman`, `ultracave`, `megacave`). Use `/caveman` in a
session, or select an agent through `/agent`.

Verified against Copilot CLI 1.0.118 with an isolated `COPILOT_HOME`: the
install completes, `copilot plugin list --json` reports
`{"name":"caveman","version":"5.1.0","enabled":true}`, the skills and both
agents land under `$COPILOT_HOME/installed-plugins/_direct/`, and
`copilot plugin uninstall caveman` removes the whole tree.

> **Deprecated by Copilot.** The CLI warns that direct installs — repositories,
> URLs, and local paths — are deprecated, and that only `plugin@marketplace`
> installs will be supported in a future release. This repository does not yet
> publish a Copilot marketplace catalog. When the CLI drops direct installs,
> the install command above will need a marketplace entry; the plugin package
> itself does not change.

The package is generated and committed as `.copilot-plugin/`; its sources are in
[`.copilot/`](.copilot/README.md). Do not edit the package by hand.

## Pick the right integration

Four separate things, and they do not overlap:

| What you want | What to run | What it installs |
|---|---|---|
| Voice modes in the Copilot CLI | `copilot plugin install JuliusBrussee/caveman:.copilot-plugin` | Skills and CLI agents, from the plugin package |
| Voice modes plus a session hook in the Copilot CLI | `npx -y github:JuliusBrussee/caveman -- --only copilot` | Skills, CLI agents, and `$COPILOT_HOME/hooks/caveman.json`, so a new session starts in the configured mode |
| `/caveman` prompts in a repository's Copilot Chat | `npx -y github:JuliusBrussee/caveman -- --only copilot --with-init` | `.github/prompts/*.prompt.md` and `.github/copilot-instructions.md` in that repository |
| Caveman's own tools inside Copilot | `caveman tools mcp install copilot` | A Caveman MCP server registration in Copilot's user config |

The first three are alternatives for the *voice*; the last is unrelated and does
not change how Copilot talks to a model.

The `copilot plugin install` command above is the only one Copilot has flagged
as deprecated. The installer and initializer paths are unaffected.

### Files in this repository

| Path | Role | Edit by hand? |
|---|---|---|
| `.copilot/plugin.json` | Agent Plugins 1.0 manifest source | Yes |
| `.copilot/compile.mjs` | Builds the package | Yes |
| `.copilot/README.md` | Records the source/package split | Yes |
| `.copilot-plugin/` | The installable package | **No** — generated |
| `installer/lib/copilot-agents.js` | The CLI agents the installer writes to `$COPILOT_HOME/agents/` | Yes |
| `installer/install.js` | The `--only copilot` provider entry | Yes |
| `src/tools/caveman-init.js` | Generates the Copilot Chat prompt files | Yes |
| `packages/cli/src/index.ts` | `caveman run --copilot` and `caveman tools mcp install copilot` | Yes |

`copilot plugin install` and the `--only copilot` installer are independent
paths. Installing both gives you the skills twice; prefer one.

## Route one session through the proxy

Optional and opt-in. This routes a single Copilot CLI session through the local
Caveman proxy to a user-owned OpenAI-compatible model, so that session's
requests can be transformed and recorded locally:

```bash
caveman run --copilot --proxy --model <model-id> [-- <copilot arguments>]
```

It fails closed unless the Copilot MCP registration matches Caveman's ownership
record, the installed MCP binary offers recovery, and the running proxy reports
`mode=compress` with `recovery_via_mcp=true` and a configured OpenAI-compatible
upstream. `CAVEMAN_AUTH_TOKEN`, when set, must be present in both the launcher's
and the proxy's environment, and is sent only in `x-cave-api-key`.

GitHub-hosted Copilot models, subscription sign-in, and Copilot Auto are not
routed this way. Plain `caveman run --copilot` is unchanged.

## Regenerate the plugin package

```bash
node .copilot/compile.mjs          # write .copilot-plugin/
node .copilot/compile.mjs --check  # fail if the committed package is stale
```

The compiler runs as part of `packages/cli/scripts/compile-registries.mjs`, and
`tests/verify_repo.py` fails on a stale or drifted package. Regenerate after
changing a shipped skill, the installer's agent list, or `plugin.json`.

## Reference

- [Creating a plugin for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-creating)
- [Installing plugins](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing)
- [Plugin and marketplace reference](https://docs.github.com/en/copilot/reference/plugin-and-marketplace-reference)
