[Русская версия](Claude-Code-Plugin-RU)

The ctxray plugin brings ctxray into your Claude Code sessions. `/ctxray` shows what the current session loaded, `/ctxray-test` runs your tests, and Claude itself learns to write ctxray tests and to check its own changes for context bloat.

## Install

The plugin runs the `ctxray` executable, so install ctxray first ([Getting Started](Getting-Started)) and make sure `ctxray --version` works in your shell. Then add the marketplace and the plugin:

```sh
claude plugin marketplace add MairwunNx/ctxray
claude plugin install ctxray@ctxray
```

The marketplace is this repository. Its `.claude-plugin/marketplace.json` lists one plugin, `ctxray`, from `packages/claude-plugin`. The plugin carries the same version as the CLI. Each release commits that version to this repository, so `claude plugin marketplace update ctxray` and `claude plugin update ctxray@ctxray` bring the plugin to the latest release.

### Without network access

Each release carries the plugin as `ctxray-claude-plugin.zip`, and every release archive holds a copy too. Claude Code loads the zip as it is:

```sh
claude --plugin-dir ctxray-claude-plugin.zip
```

## What you get

| Piece | Kind | What it does |
|---|---|---|
| Loadout row and pane | interface | Show what the context is made of while you work |
| `/ctxray-loadout` | slash command | Opens the Loadout pane beside the chat |
| `/ctxray` | slash command | Shows what this session loaded, piece by piece, with tokens |
| `/ctxray-test` | slash command | Runs the project's ctxray tests and explains what failed |
| `write-tests` | skill | Teaches Claude to write and fix `*.ctxray.ts` tests |
| `ctxray` | MCP server | Gives Claude the tools `inspect`, `run`, and `diff` |

### The Loadout row and pane

A row above the prompt shows what the context is made of after each turn: a bar with a color per share, the total, its share of the model's window, and the biggest shares by name. Its `Loadout` button, or `/ctxray-loadout`, opens the pane beside the chat.

<img alt="Claude Code with the ctxray row above the prompt and the Loadout pane on the right: 31k of 1M in the context: built-in tools 25k, system prompt 3.1k, skills 2.2k, MCP tools 279, instruction files 273." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-loadout.png">

The pane has four tabs, and keys 1–4 switch them while the pane has the focus. Esc closes it.

- **Overview**: every share with a gauge, its tokens, and its percent of what the context holds.
- **Files**: each `CLAUDE.md` and rule that loaded, from the project root or `~`, with its tier (project, user, local, managed). A file an `@` import brought sits under the file that imported it.
- **Tools**: the built-in tools, each MCP server with its tools, and what waits behind tool search.
- **Skills**: every skill in the listing with its source and tokens, and `used` on the ones that ran.

<img alt="The Files tab: CLAUDE.md 104 tokens, docs/payments.md and docs/style.md under it, each imported by CLAUDE.md." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-loadout-files.png">

Claude Code counts every number here itself, the same way `/context` does, so they are exact for this session and model. ctxray's own counts elsewhere carry ≈. The row and the pane need Claude Code 2.1.286 or newer. An older version skips them and keeps the rest of the plugin. They speak English and Russian and pick the language like the CLI: `CTXRAY_LANG`, then `LC_ALL`, `LC_MESSAGES`, and `LANG`.

### `/ctxray`

`/ctxray` runs `ctxray __session --id <this session> --plugin-root <the plugin's folder>`, a command only the plugin uses. ctxray rebuilds the latest request of the session from Claude Code's transcript and prints it: the system prompt, the built-in tools, the rules and why each loaded, the skills, and the MCP servers, each with its tokens. Claude shows that report as printed and adds at most two sentences: what takes the most room, and one concrete way to shrink it.

<img alt="/ctxray in Claude Code: about 34k tokens in the context, 27k of them built-in tools, CLAUDE.md with two imports under 400, 13 built-in skills folded into one line." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-ctxray.png">

The plugin's own skills and MCP server are listed apart and left out of the totals, so ctxray doesn't count itself in what it measures. Local counts carry ≈, as everywhere in ctxray.

`/ctxray` reads the requests Claude Code writes into the session's transcript. ctxray checks this on Claude Code 2.1.311 to 2.1.348. An older version may not write them, and `/ctxray` then says so. Before the session's first request there's nothing to rebuild yet: `/ctxray` asks you to ask something first.

The skills that ship with Claude Code share one line: you can't change them, only their total matters.

### `/ctxray-test`

`/ctxray-test` runs `ctxray test` from the project root and passes on whatever you type after it:

```text
/ctxray-test --layer L1-L3
/ctxray-test --filter payments --harness claude-code
```

When everything passes, Claude says so in one line. Otherwise it names each failed test with its layer and harness, what it expected and what it got, and the smallest change to your rules, skills, or test that would fix it. It changes no file unless you ask.

<img alt="/ctxray-test: four checks pass, one fails because the rule's paths miss src/checkout, and Claude suggests adding src/checkout/**/*.ts." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-test.png">

Both commands run only when you type them: Claude never picks them on its own.

### The `write-tests` skill

When you ask Claude to test your `CLAUDE.md`, rules, skills, or MCP setup, the `write-tests` skill loads. It teaches Claude the test API from L3 to L7, `loads`, `lists`, and `tokens`, the selectors, snapshots, and `corpus`, and to prefer the lowest layer that proves the point. [Writing Tests](Writing-Tests) is the same material for people.

<img alt="Asked for a test, Claude loads the write-tests skill, writes tests/checkout.ctxray.ts, runs it, and explains the gap the failing test found." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-write-tests.png">

## The MCP server

The plugin starts `ctxray mcp --harness claude-code`, an MCP server on stdin and stdout. Claude sees three tools:

| Tool | Inputs | Runs |
|---|---|---|
| `inspect` | `cwd` (folder the agent starts in), `files` (files the agent works with), `harness` | `ctxray inspect` |
| `run` | `layer` (like `L1,L2,L3`), `filter`, `harness` | `ctxray test` |
| `diff` | `base` (required, like `main` or `HEAD~1`), `harness` | `ctxray diff` |

All inputs except `base` are optional. A call without `harness` looks at Claude Code, the server's own `--harness`.

Each call runs ctxray in the project folder Claude Code works in, without colour, and hands back what it printed, cut at 40,000 characters. A failed test or a broken config marks the call as an error, so Claude knows the check didn't pass. The tool descriptions steer Claude to use `diff` after it edits a rule, a skill, or an MCP config: it sees whether the change grew the context, and by how much.

`ctxray mcp` works with any agent that speaks MCP, not only with Claude Code. Name the harnesses it should look at by default:

```jsonc
{
  "mcpServers": {
    "ctxray": { "command": "ctxray", "args": ["mcp", "--harness", "codex"] }
  }
}
```

[Commands](Commands) lists every option of `ctxray mcp`.

## Skills in other harnesses

Two of the plugin's skills work in any harness that reads Agent Skills: `write-tests` and `ctxray-test`. GitHub CLI 2.90.0 or newer installs them with `gh skill`, a preview command that may still change:

```sh
gh skill install MairwunNx/ctxray packages/claude-plugin/skills/write-tests --agent codex
gh skill install MairwunNx/ctxray packages/claude-plugin/skills/ctxray-test --agent codex
```

`--agent` takes `codex`, `gemini-cli`, `opencode`, or `cursor`. In a project all four read `.agents/skills`, so one install serves them all. Commit the folder, and your team and CI get the same skills: until then, L1 reports them as [`not-shared`](Lint-Rules#not-shared). gh takes the latest ctxray release and writes where it came from into each `SKILL.md` as `metadata.github-*`, which ctxray's checks accept. `gh skill update --all` brings the skills to a newer release.

Outside Claude Code, `ctxray-test` is a skill, not a slash command: call it the way your harness calls a skill by name and add the flags for `ctxray test` in the same message.

The `ctxray` skill behind `/ctxray` stays with the plugin. It needs the session's ID and the plugin's folder, and only Claude Code gives them, as `CLAUDE_SESSION_ID` and `CLAUDE_PLUGIN_ROOT`.

The MCP server works everywhere: `ctxray mcp add codex` connects it to Codex, and the same goes for `gemini-cli`, `opencode`, and `cursor-cli` ([Commands](Commands#mcp)). Codex can install this plugin from the marketplace too, but there its MCP server still looks at Claude Code, so connect ctxray with `ctxray mcp add codex` instead.

## Stable from 1.0.0

From 1.0.0 on, these change only with a new major version: the marketplace `ctxray` in `MairwunNx/ctxray` and the plugin `ctxray@ctxray`, the commands `/ctxray`, `/ctxray-test` with the flags it passes on to `ctxray test`, and `/ctxray-loadout`, the skill `write-tests`, the MCP server `ctxray` with its tools `inspect`, `run`, and `diff` and their inputs, the release asset `ctxray-claude-plugin.zip`, and the plugin's version, which is the CLI's. A minor version may add a command, a tool, or an input. `ctxray __session` belongs to the plugin and may change in any release, and so may the report `/ctxray` prints.
