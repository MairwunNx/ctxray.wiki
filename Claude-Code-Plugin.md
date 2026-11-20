[Русская версия](Claude-Code-Plugin-RU)

The ctxray plugin brings ctxray into your Claude Code sessions. `/ctxray` shows what the current session loaded, `/ctxray-test` runs your tests, and Claude itself learns to write ctxray tests and to check its own changes for context bloat.

## Install

The plugin runs the `ctxray` executable, so install ctxray first ([Getting Started](Getting-Started)) and make sure `ctxray --version` works in your shell. Then add the marketplace and the plugin:

```sh
claude plugin marketplace add MairwunNx/ctxray
claude plugin install ctxray@ctxray
```

The marketplace is this repository. Its `.claude-plugin/marketplace.json` lists one plugin, `ctxray`, from `packages/claude-plugin`. The plugin carries the same version as the CLI.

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
| hooks | hooks | Log your sessions for `ctxray spectate`, on this machine only |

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

`/ctxray` runs `ctxray spectate --session <this session> --plugin-root <the plugin's folder>`. ctxray rebuilds the latest request of the session from Claude Code's transcript and prints it: the system prompt, the built-in tools, the rules and why each loaded, the skills, and the MCP servers, each with its tokens. Claude shows that report as printed and adds at most two sentences: what takes the most room, and one concrete way to shrink it.

<img alt="/ctxray in Claude Code: about 34k tokens in the context, 27k of them built-in tools, CLAUDE.md with two imports under 400, 13 built-in skills folded into one line." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-ctxray.png">

The plugin's own skills and MCP server are listed apart and left out of the totals, so ctxray doesn't count itself in what it measures. Local counts carry ≈, as everywhere in ctxray.

`/ctxray` reads the requests Claude Code writes into the session's transcript. ctxray checks this on Claude Code 2.1.311 and 2.1.325. An older version may not write them, and `/ctxray` then says so. Before the session's first request there's nothing to rebuild yet: `/ctxray` asks you to ask something first.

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

When you ask Claude to test your `CLAUDE.md`, rules, skills, or MCP setup, the `write-tests` skill loads. It teaches Claude the test API from L3 to L7, the matchers, snapshots, `discover`, and `corpus`, and to prefer the lowest layer that proves the point. [Writing Tests](Writing-Tests) is the same material for people.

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

## Hooks

The plugin adds three hooks to Claude Code: `SessionStart`, `InstructionsLoaded`, and `UserPromptSubmit`. Each runs ctxray's spectate hook, which appends one line to ctxray's log on this machine. `ctxray spectate` reads that log to show what your latest sessions loaded ([Capture Modes](Capture-Modes) explains observe mode).

The hook keeps the session id, the working folder, the model, and each instruction file that loaded with the reason it loaded. Of a prompt it keeps only the length, never the text. Every line passes redaction before it's written.

There's no `SessionEnd` hook. A plugin loaded from a zip is gone by the time the session ends, and Claude Code would report the hook as failed. `ctxray spectate` doesn't need it: the session's other events say everything it shows.

## Claude Code Desktop and Cursor

The plugin is for Claude Code. For the Code tab of the Claude app and for Cursor, `ctxray spectate install` adds the same kind of hooks to your user-level files:

```sh
ctxray spectate install                        # Claude Code and Cursor
ctxray spectate install --harness cursor-ide   # Cursor only
ctxray spectate                                # what the latest sessions loaded
ctxray spectate uninstall                      # take the hooks out again
```

For Claude Code and the Claude app, it writes into `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`), with a `SessionEnd` hook too. For Cursor, the CLI and the editor, it writes into `~/.cursor/hooks.json`. It merges with the hooks you have and never replaces them, and `uninstall` removes only ctxray's own. Use either the plugin or `spectate install` for Claude Code, not both: with both, every event lands in the log twice, and `ctxray spectate` counts each prompt twice.

[Commands](Commands) lists every option of `ctxray spectate` and `ctxray mcp`.
