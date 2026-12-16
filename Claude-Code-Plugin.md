[Русская версия](Claude-Code-Plugin-RU)

The ctxray plugin brings ctxray into your Claude Code sessions. `/ctxray` shows what the current session loaded, `/ctxray-test` runs your tests, and Claude itself learns to write ctxray tests and to check its own changes for context bloat.

## Install

The plugin runs the `ctxray` executable, so install ctxray first ([Getting Started](Getting-Started)) and make sure `ctxray --version` works in your shell. Then add the marketplace and the plugin:

```sh
claude plugin marketplace add MairwunNx/ctxray
claude plugin install ctxray@ctxray
```

The plugin carries the same version as the CLI. `claude plugin marketplace update ctxray` and `claude plugin update ctxray@ctxray` bring it to the latest release.

### In Codex

Codex reads the same marketplace, so the same two steps install the plugin there:

```sh
codex plugin marketplace add MairwunNx/ctxray
codex plugin add ctxray@ctxray
```

In Codex the plugin brings the `write-tests` and `ctxray-test` skills and the MCP server, which looks at Codex. `/ctxray` and the loadout row read a Claude Code session, so Codex doesn't get them. Codex runs `ctxray-test` only when you call it by name, as Claude Code runs `/ctxray-test` only when you type it. `codex plugin marketplace upgrade ctxray` fetches the latest release of the marketplace. Start a new session after you install or upgrade.

### In Gemini CLI

Gemini CLI installs extensions, not plugins, and only from the root of a repository. So ctxray's extension lives in [MairwunNx/ctxray-gemini](https://github.com/MairwunNx/ctxray-gemini), and each release updates it:

```sh
gemini extensions install https://github.com/MairwunNx/ctxray-gemini
```

The extension brings `/ctxray-test`, the `write-tests` skill, and the MCP server, which looks at Gemini CLI. Flags after `/ctxray-test` go to `ctxray test`, like `/ctxray-test --layer L1-L3`. `gemini extensions update ctxray` brings the latest release, and `--ref v1.0.0` at install pins one. Start a new session after you install or update.

### In OpenCode

OpenCode installs plugins from npm, and ctxray's is [`@mairwunnx/ctxray-opencode`](https://www.npmjs.com/package/@mairwunnx/ctxray-opencode). Each release publishes it with the CLI's version. The command depends on your OpenCode:

```sh
opencode plugin @mairwunnx/ctxray-opencode -g      # OpenCode 1.x
opencode plugin add @mairwunnx/ctxray-opencode     # OpenCode 2.x
```

Both add the plugin to your global config in `~/.config/opencode`. The plugin brings `/ctxray-test`, the `write-tests` skill, and the MCP server, which looks at OpenCode. Flags after `/ctxray-test` go to `ctxray test`, like `/ctxray-test --layer L1-L3`. A server, command, or skill of yours with the same name stays as it is. Start a new session after you install.

ctxray tests OpenCode 1.x so far. In OpenCode 2.x the plugin loads all three, but `inspect` and `run` read the project the way 1.x does.

### Without network access

Each release carries the plugin as `ctxray-claude-plugin.zip`, and every release archive holds a copy too. Claude Code loads the zip as it is:

```sh
claude --plugin-dir ctxray-claude-plugin.zip
```

## What you get

| Piece | Kind | What it does |
|---|---|---|
| Loadout row and pane | interface | Show what the context is made of while you work |
| `/ctxray-loadout` | slash command | Opens the loadout pane beside the chat |
| `/ctxray` | slash command | Shows what this session loaded, piece by piece, with tokens |
| `/ctxray-test` | slash command | Runs the project's ctxray tests and explains what failed |
| `write-tests` | skill | Teaches Claude to write and fix `*.ctxray.ts` tests |
| `ctxray` | MCP server | Gives Claude the tools `inspect`, `run`, and `diff` |

### The loadout row and pane

A row above the prompt shows what the context is made of after each turn: a bar with a color per share, the total, its share of the model's window, and the biggest shares by name. Its `Loadout` button, or `/ctxray-loadout`, opens the pane beside the chat.

<img alt="Claude Code with the ctxray row above the prompt and the loadout pane on the right: 31k of 1M in the context: built-in tools 25k, system prompt 3.1k, skills 2.2k, MCP tools 279, instruction files 273." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-loadout.png">

The pane has four tabs, and keys 1–4 switch them while the pane has the focus. Esc closes it.

- **Overview**: every share with a gauge, its tokens, and its percent of what the context holds.
- **Files**: each `CLAUDE.md` and rule that loaded, from the project root or `~`, with its tier (project, user, local, managed). A file an `@` import brought sits under the file that imported it.
- **Tools**: the built-in tools, each MCP server with its tools, and what waits behind tool search.
- **Skills**: every skill in the listing with its source and tokens, and `used` on the ones that ran.

<img alt="The Files tab: CLAUDE.md 104 tokens, docs/payments.md and docs/style.md under it, each imported by CLAUDE.md." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-loadout-files.png">

Claude Code counts every number here itself, the same way `/context` does, so they are exact for this session and model. The row and the pane need Claude Code 2.1.286 or newer. An older version skips them and keeps the rest of the plugin. They speak English and Russian and pick the language like the CLI: `CTXRAY_LANG`, then `LC_ALL`, `LC_MESSAGES`, and `LANG`.

### `/ctxray`

`/ctxray` rebuilds the latest request of this session from Claude Code's transcript and prints it: the system prompt, the built-in tools, the rules and why each loaded, the skills, and the MCP servers, each with its tokens. Claude shows that report as printed and adds at most two sentences: what takes the most room, and one concrete way to shrink it.

<img alt="/ctxray in Claude Code: about 34k tokens in the context, 27k of them built-in tools, CLAUDE.md with two imports under 400, 13 built-in skills folded into one line." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-ctxray.png">

The plugin's own skills and MCP server are listed apart and left out of the totals. The skills that ship with Claude Code share one line with their total.

`/ctxray` needs Claude Code 2.1.311 or newer: an older version may not write the requests into the transcript, and `/ctxray` then says so. Before the session's first request, `/ctxray` asks you to ask something first.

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

The plugin starts `ctxray mcp`, an MCP server on stdin and stdout. Claude sees three tools:

| Tool | Inputs | Runs |
|---|---|---|
| `inspect` | `cwd` (folder the agent starts in), `files` (files the agent works with), `harness` | `ctxray inspect` |
| `run` | `layer` (like `L1,L2,L3`), `filter`, `harness` | `ctxray test` |
| `diff` | `base` (required, like `main` or `HEAD~1`), `harness` | `ctxray diff` |

All inputs except `base` are optional. A call without `harness` looks at the harness the server runs in: Claude Code in Claude Code, Codex in Codex. The server tells them apart by the name the client gives when it connects, and it knows Claude Code, Codex, Gemini CLI, OpenCode, and Cursor CLI.

Each call runs ctxray in the project folder Claude Code works in, without color, and hands back what it printed, cut at 40,000 characters. A failed test or a broken config marks the call as an error, so Claude knows the check didn't pass. The tool descriptions steer Claude to use `diff` after it edits a rule, a skill, or an MCP config: it sees whether the change grew the context, and by how much.

`ctxray mcp` works with any agent that speaks MCP. For a client it doesn't know, a call without `harness` looks at every harness of your config. `--harness` names the harnesses a call looks at by default, whatever the client:

```jsonc
{
  "mcpServers": {
    "ctxray": { "command": "ctxray", "args": ["mcp", "--harness", "codex"] }
  }
}
```

[Commands](Commands) lists every option of `ctxray mcp`.

## Skills in other harnesses

Where your harness has ctxray's plugin or extension, install that: it brings the skills, `/ctxray-test`, and the MCP server at once. Install the skills on their own for any other harness, or to commit them to the project for your team.

Two of the plugin's skills work in any harness that reads Agent Skills: `write-tests` and `ctxray-test`. GitHub CLI 2.90.0 or newer installs them with `gh skill`:

```sh
gh skill install MairwunNx/ctxray packages/claude-plugin/skills/write-tests --agent codex
gh skill install MairwunNx/ctxray packages/claude-plugin/skills/ctxray-test --agent codex
```

`--agent` takes `codex`, `gemini-cli`, `opencode`, or `cursor`. In a project all four read `.agents/skills`, so one install serves them all. Commit the folder, and your team and CI get the same skills: until then, L1 reports them as [`not-shared`](Lint-Rules#not-shared). `gh skill update --all` brings the skills to a newer release.

Outside Claude Code, `ctxray-test` is a skill, not a slash command: call it the way your harness calls a skill by name and add the flags for `ctxray test` in the same message.

The `ctxray` skill behind `/ctxray` works only in Claude Code.

In Codex the whole plugin installs from the marketplace, as [In Codex](#in-codex) shows, Gemini CLI gets an extension of its own ([In Gemini CLI](#in-gemini-cli)), and OpenCode a plugin from npm ([In OpenCode](#in-opencode)). The MCP server works everywhere: `ctxray mcp add codex` connects it to Codex without the plugin, and the same goes for `gemini-cli`, `opencode`, and `cursor-cli` ([Commands](Commands#mcp)).

What on this page stays stable across releases: [Versioning](Commands#versioning).
