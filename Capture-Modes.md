[Русская версия](Capture-Modes-RU)

ctxray learns what a harness loads in one of three ways. It reads the files, it launches the harness and records its requests, or it records a session you run yourself. Each way sees a different part of the [Loadout](Concepts#the-loadout) and costs a different amount.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/capture-modes-dark.svg"><img alt="static reads your files and predicts the Loadout. capture launches the harness and records its requests. observe records your own sessions, through the harness’s hooks or the record it keeps." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/capture-modes-light.svg"></picture>

## Which harness supports which mode

| Harness | `static` | `capture` | `observe` |
|---|:-:|:-:|:-:|
| Claude Code | ✓ | ✓ | ✓ |
| Codex | ✓ | ✓ | ✓ |
| Gemini CLI | ✓ | ✓ | ✓ |
| OpenCode | ✓ | ✓ | ✓ |
| Cursor CLI | ✓ | experimental | ✓ |

Cursor CLI capture runs through Cursor's undocumented local build, so you turn it on yourself:

```ts
export default defineConfig({
  harnesses: { "cursor-cli": { experimental: true } },
});
```

A test that needs capture skips a harness without it as unsupported, and the report names what's missing. [Harnesses](Harnesses) covers the files and launch details of each harness.

## What each mode can see

| | `static` | `capture` | `observe` |
|---|---|---|---|
| Rules | predicted from files | what reached the model | what the harness reports loading |
| Skills | listed, predicted | listed and loaded | with `--session` |
| MCP servers | by name from the config | ✓ | Claude Code with `--session` |
| MCP tool schemas | ✗ | ✓, with deferred tools marked | Claude Code with `--session` |
| System prompt and built-in tools | ✗ | ✓ | Claude Code with `--session`, the system prompt from Codex too |
| Tokens | local estimate of the files | local estimate, or exact from the provider | local estimate, plus the provider's count for Codex, Gemini CLI, and OpenCode |

Static mode is fast and free, but it only knows your files. It can't see the harness's own system prompt, its built-in tools, or the tools an MCP server offers, so their tokens are unknown, not zero. That's why `inspect` prints “after a run” for them. Capture fills the gap: its numbers are the real request.

## static: reading files

ctxray emulates how each harness finds its files: which instruction files it reads in which folders, how imports and globs work, which skills and MCP servers it lists. It takes the project's files from git, including new files that aren't ignored, so it reads what a harness would see in your checkout. Nothing runs, and nothing leaves your machine.

## capture: launching the harness

From L4 up, ctxray launches the real harness and records what it sends. It never does that in your working tree or with your real home folder:

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/capture-pipeline-dark.svg"><img alt="ctxray copies the project, marks each file with a canary, and gives each session its own folder. The harness runs in a sandbox: its model requests go to ctxray’s proxy, MCP servers sit behind ctxray’s shim, and every other connection hits the egress guard. The redacted trace is cut into segments, which become the Loadout your test checks." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/capture-pipeline-light.svg"></picture>

- **A copy of the project.** ctxray copies the repository into a temporary folder with `git clone --shared` and lays your uncommitted changes over it, gitignored instruction files like `CLAUDE.local.md` included. Each session then gets its own copy-on-write clone of that copy.
- **Canaries.** In the copy, ctxray appends a marker like `⟦ctx:CLAUDE.md⟧` to every instruction, skill, and command file. When the marker comes back in a request, ctxray knows that file reached the model, and its provenance says `canary`. Your own files never get one.
- **An isolated HOME.** The harness runs with a fresh `HOME`, temp folder, and XDG folders inside the run. Your `~/.claude`, `~/.codex`, `~/.gemini`, `~/.config/opencode`, and `~/.cursor` stay out of reach. On macOS a stub `security` command keeps the harness out of your keychain.
- **The model proxy.** ctxray points the harness at a local proxy as its model provider, with a dummy key. The proxy answers with the [backend](Concepts#model-backends) you picked and records every exchange, redacted. MCP servers are routed through ctxray as well, so it hears each server's `tools/list` and counts every tool.
- **The egress guard.** Every other connection goes to a proxy that refuses it and remembers the host. If the harness tries to reach anything past ctxray, the test fails and names the host.
- **The sandbox.** On macOS, ctxray runs the harness under `sandbox-exec`, which forbids writes outside the run's folder. Codex sandboxes itself, and macOS refuses a sandbox inside a sandbox, so Codex runs without it. On other systems the CI container is the sandbox.

When a capture test fails, ctxray keeps the redacted trace of the session in a `ctxray-traces-*` folder in the system temp folder, so you can see what the harness sent.

### Your own user-level setup: `userScope`

By default a launched harness sees nothing of your user-level setup, so every machine and CI get the same result. To check how your own rules, skills, and MCP servers combine with the project's, let them in:

```ts
export default defineConfig({
  harnesses: { "claude-code": { userScope: "inherit" } },
});
```

With `inherit`, ctxray copies your user-level instructions, skills, agents, and commands into the run's home, never links them. Your MCP servers come along, routed through ctxray like the project's. Your settings files stay out, because they could point the harness past ctxray. Only Claude Code's hooks come in from its `settings.json`. [Harnesses](Harnesses) lists the folders each harness takes.

## observe: recording your sessions

`ctxray spectate` shows what your own sessions loaded. Claude Code and Cursor CLI report through their hooks, so install those once:

```sh
ctxray spectate install
```

That adds ctxray's hook to `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`) and to `~/.cursor/hooks.json`, next to your own entries, never in place of them. From then on every session leaves a line per event in ctxray's state folder. The hook stores the length of your prompt, never its text.

```sh
ctxray spectate                  # the latest 5 sessions
ctxray spectate --last 10
ctxray spectate --session <id>   # one session, its latest request rebuilt
ctxray spectate uninstall
```

For Claude Code, the hooks report every instruction file it loaded and why. For Cursor, they report the files the agent read, and ctxray predicts what those bring in. `--session` goes further for Claude Code: it rebuilds the latest request from the session's transcript, with the system prompt, skills, and MCP tools, like a capture. The plugin's `/ctxray` uses `--session` to show the session you're in, see [Claude Code Plugin](Claude-Code-Plugin).

Codex, Gemini CLI, and OpenCode need no hooks: they keep every session themselves, and `ctxray spectate` lists those sessions as it finds them. ctxray only reads the records, and opens OpenCode's database read-only.

| Harness | Where the sessions live | What the record leaves out |
|---|---|---|
| Codex | `~/.codex/sessions/**/rollout-*.jsonl`, or under `$CODEX_HOME` | the tools |
| Gemini CLI | `~/.gemini/tmp/<project>/chats/session-*.jsonl`, or under `$GEMINI_CLI_HOME` | the system prompt with the skill listing, and the tools |
| OpenCode | `~/.local/share/opencode/opencode.db`, or under `$XDG_DATA_HOME` | the system prompt with the instruction files and the skill listing, and the tools. With ctxray's plugin, the tools alone |

`--session` rebuilds the latest request from the record and cuts it into pieces the way a capture does, and the first characters of the id are enough. What the record leaves out, ctxray takes from your project as L3 predicts it: the instruction files loaded at start and the skill listing. The rest it names as not counted. Each of these harnesses also writes down the provider's own count for the request, and `spectate` shows it under its estimate.

OpenCode lets a plugin see the system prompt of every request. `ctxray spectate install --harness opencode` writes one to `~/.config/opencode/plugin/ctxray-spectate.ts`: it hands the prompt to ctxray, which redacts it and keeps the latest one of each session. Then `--session` shows OpenCode's instruction files and skill listing as sent, not as L3 predicts them. `uninstall` removes the plugin again. Cursor's hooks name the files the agent read but not the rules that came with them, so a Cursor session stays a prediction.

## Why ctxray never touches your working tree

A test run has to give the same answer on your laptop and in CI, and it must leave no trace behind. So capture works on a copy, canaries go into the copy only, and the harness writes into a home folder ctxray throws away. Your real home stays out of it for a second reason: it holds your credentials and your personal setup, and neither belongs in a test result. The only time ctxray writes to your home is `ctxray spectate install`, and only because you asked it to.
