[Русская версия](Commands-RU)

Every command and option of the `ctxray` CLI. `ctxray help <command>` or `ctxray <command> --help` prints the same list in your language, and this page links to the pages that explain what a command does in depth.

```text
ctxray <command> [subcommand] [options]
```

| Command | What it does |
|---|---|
| [`inspect`](#inspect) | Show what each harness loads here and how many tokens it costs |
| [`fix`](#fix) | Fix what the checks found where only one fix is right, like a byte order mark or a misspelt field |
| [`test`](#test) | Run the `*.ctxray.ts` tests and ctxray's own checks |
| [`baseline`](#baseline) | Write the findings of L1 and L2 to `ctxray.baseline.json`: later runs fail only on new ones |
| [`types`](#types) | Write `ctxray-env.d.ts`: the rules, skills, and MCP servers `rule()`, `skill()`, and `mcp()` accept |
| [`diff`](#diff) | Show how the loadout changed against another revision, `origin/master` by default, or against a saved `report.json` |
| [`show-report`](#show-report) | Open the latest report in the browser, live while tests run |
| [`harness`](#harness) | Install the harnesses `ctxray.lock` pins, or pin new ones |
| [`mcp`](#mcp) | Serve `inspect`, `test`, and `diff` to an agent over MCP, on stdin and stdout |
| [`cache`](#cache) | Show or clean the harness cache this machine shares between projects |
| [`doctor`](#doctor) | Check what L4 and up need here: git, the network, the cache, and the pinned harnesses |
| [`gen-prompts`](#gen-prompts) | Write L6 prompts from the descriptions of rules and skills, to a file for review |
| [`calibrate`](#calibrate) | Measure how a provider's tokenizer counts against o200k, with your key |
| [`init`](#init) | Create `ctxray.config.ts` and an example test |
| [`config`](#config) | Show the config after `extends` and defaults |
| `help` | Show help for ctxray or for one command: `ctxray help inspect` |

## Global options

Every command takes these:

| Option | Meaning |
|---|---|
| `-C`, `--cwd <dir>` | Run as if you started ctxray in this folder: the config, the project root, and every relative path start there. Like `git -C`, it works from any folder and in scripts that can't change theirs |
| `--lang <lang>` | Interface language: `en`, `ru`. [Localization](Localization) has the full order ctxray picks it in |
| `--ci` | Run as in CI on any machine: plain line output, the CI reporters, and a frozen lockfile. ctxray also turns this on by itself when `CI`, `GITLAB_CI`, or `GITHUB_ACTIONS` is set |
| `--plain` | Print plain lines instead of the live view |
| `--no-color` | Turn colours off, same as `--plain` |
| `-h`, `--help` | Show help |
| `-v`, `--version` | Show the version |

Most commands also take `--config <file>`: the config file to use instead of the one ctxray finds by itself. Without it, ctxray looks in the current folder, or the one `--cwd` names, and then up through its parents to the repository root, so a command works from a subfolder too. ctxray prints plain lines on its own when the output isn't a terminal, in CI, with `NO_COLOR` set, or with `TERM=dumb`. `--json` never goes through the live view.

## Exit codes

The numbers stay the same across releases, so scripts and pipelines can branch on them.

| Code | Name | When |
|---|---|---|
| 0 | ok | Everything passed |
| 1 | failed | A test or a check failed |
| 2 | usage | An unknown command, flag, or argument |
| 3 | config | The config is missing or invalid |
| 4 | environment | A harness, the network, or the file system let the run down |
| 5 | internal | A bug in ctxray. It prints the stack and the link to report it |
| 130 | interrupted | Ctrl+C or SIGINT |

## Versioning

ctxray follows semantic versioning. From 1.0.0 on, everything below changes only with a new major version. A minor version may add to it: a command, a flag, a variable, an input, a platform.

- **CLI.** The `ctxray` command with every command and flag `ctxray help` lists, the global options included, the [exit codes](#exit-codes), and the [environment variables](Configuration#environment-variables).
- **Project files.** The config files `ctxray.config.ts`, `ctxray.config.jsonc`, and `ctxray.config.json` and their search up to the repository root, the test files `*.ctxray.ts` and `*.ctxray.jsonc`, `ctxray.lock`, and the report folder `.ctxray/report/`. `report.json` carries its own [`schemaVersion`](Reporters-and-Reports#the-json-report).
- **Test API.** The [exports and types](Writing-Tests#exports-of-mairwunnxctxray) of `@mairwunnx/ctxray` with their names and arguments, its [matchers](Writing-Tests#matchers), and the editor types the package brings.
- **Installation.** The npm package `@mairwunnx/ctxray` and the platform packages with their names. `brew install mairwunnx/tap/ctxray`, and `scoop install mairwunnx/ctxray` from the bucket `https://github.com/MairwunNx/scoop-bucket`. The scripts `install.sh` and `install.ps1` under `releases/latest/download/`, their variables `CTXRAY_VERSION`, `CTXRAY_DOWNLOAD_BASE`, and `CTXRAY_INSTALL_DIR`, and their folders `~/.local/bin` and `%LOCALAPPDATA%\Programs\ctxray`. The release assets `ctxray-<platform>.tar.gz`, `ctxray-windows-<cpu>.zip`, and `SHA256SUMS`.
- **Docker image.** `ghcr.io/mairwunnx/ctxray` for `linux/amd64` and `linux/arm64` with the tags `<version>` and `latest`, the entrypoint `ctxray`, the working folder `/work`, `git`, `node`, `rg`, `curl`, and `jq` on `PATH`, root as the default user, a run under any user ID, and the folder `/opt/ctxray/harnesses` that `harnesses.Dockerfile` names in `CTXRAY_CACHE_DIRS`. The versions of Node and of the Debian packages move with updates.
- **GitHub Action.** The inputs and their defaults, `ctxray` on `PATH` for the later steps, the step failing when ctxray fails, and the `ctxray-fix` artifact.
- **GitLab CI.** The file `ctxray.gitlab-ci.yml` in each release, the hidden jobs `.ctxray`, `.ctxray-fix`, and `.ctxray-base`, the variables `CTXRAY_IMAGE`, `CTXRAY_ARGS`, `CTXRAY_CACHE_DIR`, `CTXRAY_FIX_TOKEN`, `CTXRAY_FIX_COMMIT`, `CTXRAY_FIX_AI`, and `CTXRAY_FIX_ARGS` with their defaults, the cache `.ctxray-cache/` keyed on `ctxray.lock`, `junit.xml` as the JUnit report, and the link “ctxray report” in a merge request.
- **Bitbucket Pipelines.** The step anchors `ctxray` and `ctxray-fix`, the cache `ctxray` in `.ctxray-cache` keyed on `ctxray.lock`, the variables `CTXRAY_ARGS`, `CTXRAY_FIX_TOKEN`, `CTXRAY_FIX_COMMIT`, `CTXRAY_FIX_AI`, `CTXRAY_FIX_ARGS`, and `CTXRAY_BITBUCKET_API`, and the file `test-results/ctxray.xml`.
- **All CI.** The report folder `.ctxray/report/` as an artifact, the fix files `ctxray-fix.patch` and `ctxray-fix.json`, and the branch `ctxray/fix`.
- **Claude Code plugin.** The marketplace `ctxray` in `MairwunNx/ctxray` and the plugin `ctxray@ctxray`, the release asset `ctxray-claude-plugin.zip`, and the plugin's version, which is the CLI's. The commands `/ctxray`, `/ctxray-test` with the flags it passes on to `ctxray test`, and `/ctxray-loadout`, the skill `write-tests`, and the MCP server `ctxray` with its tools `inspect`, `run`, and `diff` and their inputs.

Commands and files only the plugin uses inside may change in any release, and so may the report `/ctxray` prints.

## inspect

Shows what each harness loads in this repository: rules, skills, commands, and MCP servers, each with its tokens and the reason it loaded. It only reads files and never launches a harness. [Harnesses](Harnesses) explains how each harness picks its files.

| Option | Meaning |
|---|---|
| `--harness <ids>` | Harnesses, comma-separated, like `claude-code,codex`. The config's harnesses or the default set otherwise |
| `--files <paths>` | Files the agent works with, comma-separated: rules for them load too |
| `--json` | Print JSON instead of text |
| `--ignore-harness-differences` | Don't warn when the harnesses get different instructions or skills |
| `--config <file>` | Config file to use |

The agent starts where ctxray runs. To look from another folder, name it with the global `--cwd`.

Exit codes: 0, or 2 for an unknown harness or a missing folder. Problems in your files show as warnings and don't fail `inspect`: use `ctxray test` for that.

```text
$ ctxray inspect --harness codex --cwd app --files src/main/kotlin/payments/Charge.kt

 …/payments · the agent starts in app
 and works with app/src/main/kotlin/payments/Charge.kt

 Codex                                      ≈ 61
   Rules                                    ≈ 24
     AGENTS.md                              ≈ 14  always · cwd
     app/AGENTS.md                          ≈ 10  always · cwd
   Skills                                   ≈ 37
     android-build                          ≈ 11  app/.agents/skills/android-build/SKILL.md
     payouts                                 ≈ 7  .agents/skills/payouts/SKILL.md
     refunds                                ≈ 12  .agents/skills/refunds/SKILL.md
     release                                 ≈ 7  .agents/skills/release/SKILL.md
   MCP servers                       after a run
     github                                       .codex/config.toml
     jira                                         .codex/config.toml
   System prompt and built-in tools  after a run

   ⚠ app/CLAUDE.md  Only Claude Code, Cursor CLI, and OpenCode read this file, and none of them is in the run  other-harness
   ⚠ app/src/main/kotlin/payments/CLAUDE.md  Only Claude Code, Cursor CLI, and OpenCode read this file, and none of them is in the run  other-harness
   and 6 problems elsewhere in the repository

 ≈ marks a local estimate with the o200k_base tokenizer
 The system prompt, built-in tools, and MCP tool schemas get counted once ctxray launches the harness
```

Codex has no path rules, so `Charge.kt` adds nothing: both `AGENTS.md` files load because they sit in the chain from the root to `app`.

## fix

Fixes what L1 found where only one fix is right: a byte order mark, UTF-16, hidden characters, a misspelt field or file name, a missing execute bit. [Lint Rules](Lint-Rules) marks every check `ctxray fix` takes and says what the fix does. It works like `biome check --write`: it edits your working tree, and with `--dry-run` it shows the diff and writes nothing. No model and no network take part.

Every fix proves itself first. ctxray fixes a copy of the project, runs L1 and L2 on the copy again, and keeps a fix only when its finding is gone and no new finding turned up. A fix that would bring one is taken back, and the report names the files it would have hurt. One exception: a fix that gives a harness the files the others read stays even when it pushes that harness over a token policy. The report names the harness and the policy. Only then do the fixes reach your files. A moved file goes through `git mv`, so git keeps its history.

| Option | Meaning |
|---|---|
| `--harness <ids>` | Harnesses whose findings to fix, comma-separated. The config's harnesses or the default set otherwise |
| `--dry-run` | Show the changes as a diff and write nothing |
| `--json` | Print the result as JSON, the [`fix` schema](https://github.com/MairwunNx/ctxray/releases/latest/download/fix.schema.json), with suggestions a review can take and a summary in Markdown |
| `--base <rev>` | Keep the suggestions of `--json` on the lines the change adds against this revision. [CI Integration](CI-Integration#fixes-from-ctxray-fix) shows it at work |
| `--ai` | Let an AI harness fix what needs the meaning of the text too, after the fixes without a model, as the `autofix` section of the config sets it up. [Autofix](Autofix) covers it |
| `--ai-cassette <file>` | With `--ai`: answer with the edits of a cassette instead of a model. Nothing gets paid for |
| `--config <file>` | Config file to use |

The report puts each finding into one of three groups. **Fixed** is gone. **Left** has a fix that couldn't run here, with the reason: the name is taken, the encoding can't be told, the fix would bring a new finding. **Not fixable automatically** needs someone who knows what the text means, a decision of your team, a revoked key, or a deleted file. Levels, `ignore`, overrides, and `ctxray-ignore` apply as in `ctxray test`, so a check you turned off stays as it is.

With `--ai`, an AI harness takes the findings that need someone who knows what the text means: a file over its limit, a skill description the model can't pick by, a broken link. ctxray checks its changes the same way and keeps only the ones that fix a finding and bring nothing new. `--dry-run` then prints the prompt and a rough cost instead of running a model. [Autofix](Autofix) covers the setup, the prompt, and the keys.

Exit codes: 0, or 1 when an error is left that no fix took, the same error `ctxray test` fails on. With `--ai`, 3 when the `autofix` section can't work, like a key variable that's empty, and 4 when the harness can't start.

```text
$ ctxray fix --dry-run --harness cursor-cli

 Would fix (2)
   ✓ .cursor/rules/ts.mdc  Cursor reads alwaysApply only as true or false without quotes, so “true” does nothing and the rule never applies on its own  rule-field · Cursor CLI
   ✓ .cursorrules  Cursor calls .cursorrules legacy and will drop it: move the text into an Always Apply rule in .cursor/rules  legacy-cursorrules · Cursor CLI

diff --git a/.cursorrules b/.cursor/rules/cursorrules.mdc
similarity index 60%
rename from .cursorrules
rename to .cursor/rules/cursorrules.mdc
index 067a689..a838f65 100644
--- a/.cursorrules
+++ b/.cursor/rules/cursorrules.mdc
@@ -1,2 +1,5 @@
+---
+alwaysApply: true
+---
 Prefer small functions.
 No semicolons.
diff --git a/.cursor/rules/ts.mdc b/.cursor/rules/ts.mdc
index 8f7fbaf..efc692c 100644
--- a/.cursor/rules/ts.mdc
+++ b/.cursor/rules/ts.mdc
@@ -1,5 +1,5 @@
 ---
 description: TypeScript rules
-alwaysApply: "true"
+alwaysApply: true
 ---
 Use strict mode.

 Dry run: nothing was written. Run ctxray fix to apply the diff
```

## test

Runs the `*.ctxray.ts` tests and ctxray's own checks (lint, policies, context) across the harnesses and layers you pick. [Writing Tests](Writing-Tests) covers the test API, [The Loadout Stack](The-Loadout-Stack) the layers, and [Reporters and Reports](Reporters-and-Reports) the output.

| Option | Environment | Meaning |
|---|---|---|
| `--harness <ids>` | `CTXRAY_HARNESS` | Harnesses, comma-separated |
| `--backend <name>` | `CTXRAY_BACKEND` | Model backend: `mock`, `replay`, `real`, or a name from the config's `backends`. `mock` by default |
| `--layer <layers>` | `CTXRAY_LAYER` | Layers to run, like `L1-L3` or `L3,L5` |
| `--filter <text>` | | Run only the tests whose name holds this text |
| `-u`, `--update-snapshots` | | Write new and changed loadout snapshots |
| `--ignore-harness-differences` | `CTXRAY_IGNORE_HARNESS_DIFFERENCES` | Don't warn when the harnesses get different instructions or skills |
| `--error-on-warnings` | | Fail the run on any L1 warning, as on an error |
| `--frozen` | | Fail when `ctxray.lock` doesn't match the config. On by itself in CI and with `--ci` |
| `--no-install` | | Don't install a pinned harness the cache lacks, fail instead |
| `--record` | | With `--backend real`, keep the model's answers as cassettes for `--backend replay` |
| `--base <ref>` | | The revision to compare with, like `origin/master`. The report gets a diff of the loadout |
| `--reporter <names>` | `CTXRAY_REPORTER` | Reporters, comma-separated: `console`, `html`, `json`, `junit`, `allure`, `markdown` |
| `--report-lang <langs>` | `CTXRAY_REPORT_LANG` | Languages of the HTML report, comma-separated, or `all` |
| `--report-dir <dir>` | | Where reports go, `.ctxray/report` by default |
| `--concurrency <count>` | `CTXRAY_CONCURRENCY` | Harness sessions an L6 or L7 test runs at once, 1 by default |
| `--budget <usd>` | `CTXRAY_BUDGET_USD` | US dollars a run with `--backend real` may spend |
| `-w`, `--watch` | | Run again after each change of the project's files. Press `q` to stop |
| `--config <file>` | | Config file to use |

A harness the run needs but this machine doesn't have is skipped with the `ctxray harness add` that adds it, unless `--layer` named the layers that need it: then it fails. A flag beats its environment variable, which beats the config. Exit codes: 0 when everything passed, 1 when a test or a check failed, 2 for a bad option value (an unknown reporter, report language, layer, or `--base` revision, a negative budget), 4 for `--backend real` while ctxray is offline. With `--watch`, the code is the last run's.

```sh
ctxray test --layer L1-L3                        # files only, no harness launched
ctxray test --harness codex --filter payments
ctxray test --backend replay --reporter console,html
```

[Harnesses](Harnesses#provisioning) explains `--frozen` and `--no-install`, [CI Integration](CI-Integration) how they behave on a runner.

## baseline

Runs L1 and L2 as they stand and writes their findings to `ctxray.baseline.json` at the project root. Commit it: from then on `ctxray test` drops the known findings and fails only on new ones. That lets you turn ctxray on in an old repository without fixing everything first.

| Option | Meaning |
|---|---|
| `--harness <ids>` | Harnesses, comma-separated |
| `--config <file>` | Config file to use |

The file has no line numbers, so a finding stays known when you edit above it. Exit code 0. [Policies](Policies) has more on L2.

## types

Writes `ctxray-env.d.ts` at the project root: every rule path, skill name, and MCP server of the project and of the fixtures its test suites name, for the harnesses of the config. With it, `rule()`, `skill()`, and `mcp()` in a test accept only those names, so your editor and `tsc` catch a typo before a run. Commit the file, and run the command again after you add or rename a rule, a skill, or a server.

| Option | Meaning |
|---|---|
| `--check` | Only compare: exit code 1 when the file is out of date. For CI |
| `--output <file>` | Write to this file instead, relative to the current folder |
| `--config <file>` | Config file to use |

To find the fixtures, `types` loads your test files the way `ctxray test` does. Without the file, the selectors take any string.

## diff

Compares what L3 predicts at the project root on another revision with the working tree. It shows rules by path, listed skills by name, and MCP servers and commands by their presence.

With `--file`, it compares with a `report.json` instead: one a past `ctxray test` wrote here, or one you downloaded from a CI run. `report.json` keeps the loadout L3 predicted at the root for each harness of the run, and `diff` takes those harnesses unless you name others. When a report has none, `diff` says so and exits with code 2.

Besides the terminal view, `diff` writes `diff.json` for scripts and `diff.html` for people into the report folder, next to a test run's `report.json`.

| Option | Meaning |
|---|---|
| `--base <ref>` | The revision to compare with, `origin/master` by default |
| `--file <report.json>` | A `report.json` of a past run, here or from CI, to compare with instead of a revision |
| `--harness <ids>` | Harnesses, comma-separated |
| `--json` | Print JSON instead of text |
| `--report-dir <dir>` | Where `diff.json` and `diff.html` go, `.ctxray/report` by default |
| `--config <file>` | Config file to use |

Exit codes: 0, or 2 when git knows no such revision, the file is missing or holds no loadout, or both `--base` and `--file` are given.

```text
$ ctxray diff --base HEAD --harness claude-code,codex

 Against HEAD (399c8b5e), as L3 predicts at the project root

 Claude Code  ≈ 147 → ≈ 169 tokens of files  +22
   ~ CLAUDE.md  rules +16
   + .claude/rules/states.md  rules +25
   + sentry  mcp
   − changelog  commands

 Codex  ≈ 40 → ≈ 40 tokens of files  ±0
   Nothing changed
```

```sh
ctxray diff --file ci-report/report.json   # against the report a CI run left as an artifact
```

`+` marks a new piece, `−` a removed one, `~` a changed one. A command or an MCP server has no tokens of its own, so its line shows no number. `ctxray test --base <ref>` puts the same comparison into the report.

## show-report

Serves the latest report from the report folder at `http://127.0.0.1:<port>/`, on your machine only. When a test run writes a new `report.json`, every open page reloads. Stop it with Ctrl+C.

| Option | Meaning |
|---|---|
| `--report-dir <dir>` | Where reports go, `.ctxray/report` by default |
| `--port <port>` | Port to listen on, a free one by default |
| `--open` | Open the page in the browser |
| `--config <file>` | Config file to use |

Exit codes: 0, or 2 when the folder has no `report.json` yet. [Reporters and Reports](Reporters-and-Reports#show-report) has the details.

## harness

Pins harness versions in `ctxray.lock` and installs them into ctxray's cache. [Harnesses](Harnesses#provisioning) explains the lockfile, the cache, and `source: "system"`.

| Subcommand | What it does |
|---|---|
| `add <id>[@range] …` | Pin harnesses in `ctxray.lock`: `add codex@0.169.x claude-code` |
| `install` | Install every harness `ctxray.lock` pins, for this machine |
| `list` | Show the pinned harnesses and whether this machine has them |
| `pack` | Pack the pinned builds into one archive for `install --from` |
| `remove <id> …` | Unpin harnesses from `ctxray.lock`: `remove codex` |
| `upgrade <id> …` | Move a pinned harness to its newest version and show how its loadout changes |

| Option | Subcommand | Meaning |
|---|---|---|
| `--only <ids>` | `install` | Only these harnesses, comma-separated |
| `--frozen` | `install` | Fail when `ctxray.lock` doesn't match the config. On by itself in CI and with `--ci` |
| `--from <archive>` | `install` | Install from an archive `ctxray harness pack` wrote, without a registry |
| `-o`, `--output <file>` | `pack` | File to write, `ctxray-harnesses.tar` by default |
| `--platform <keys\|all>` | `pack` | Platforms to pack, like `darwin-arm64,linux-x64-glibc`, or `all`. This machine's by default |
| `--dry-run` | `upgrade` | Show the upgrade without writing `ctxray.lock` |
| `--config <file>` | all | Config file to use |

Exit codes: 0, 2 for a missing harness name or an unknown harness, 4 when a download, the registry, or the lockfile fails. `install` also exits with 4 when a harness stays missing, or when `--frozen` finds a mismatch.

`remove` edits only `ctxray.lock`. When your config still names the harness, it says so: remove it there too, or `--frozen` fails on the mismatch. The builds stay in the cache until `ctxray cache prune` or `ctxray cache clear`.

```sh
ctxray harness add claude-code codex@0.169.x
ctxray harness install --only codex
ctxray harness pack --platform linux-x64-glibc,linux-x64-musl -o harnesses.tar
ctxray harness install --from harnesses.tar
ctxray harness upgrade claude-code --dry-run
ctxray harness remove opencode
```

```text
$ ctxray harness list

 claude-code  2.1.325                      in the cache
 codex        0.169.0                      in the cache
 cursor-cli   2026.11.13-eacade1 (latest)  in the cache
 gemini-cli   0.68.0                       in the cache
 opencode     1.19.5                       in the cache

 ctxray.lock
```

## mcp

Runs an MCP server on stdin and stdout with three tools: `inspect`, `run` (`ctxray test`), and `diff`. An agent can then check its own change for context bloat. The [Claude Code Plugin](Claude-Code-Plugin) starts it for you.

Connect it once with `ctxray mcp add <agent>`, and the agent starts it from then on. Run in a terminal, `ctxray mcp` prints these commands instead of waiting.

| Subcommand | What it does |
|---|---|
| `serve` | Serve the tools on stdin and stdout. `ctxray mcp` alone does the same |
| `add <agent>` | Connect ctxray to `claude-code`, `codex`, `gemini-cli`, `opencode`, or `cursor-cli` |

| Agent | What `ctxray mcp add` does | With `--project` |
|---|---|---|
| Claude Code | Runs `claude mcp add --scope user ctxray -- ctxray mcp` | Writes `.mcp.json` |
| Codex | Runs `codex mcp add ctxray -- ctxray mcp` | Writes `.codex/config.toml` |
| Gemini CLI | Runs `gemini mcp add --scope user ctxray ctxray mcp` | Writes `.gemini/settings.json` |
| OpenCode | Writes `~/.config/opencode/opencode.json` (`$XDG_CONFIG_HOME` when set) | Writes `opencode.json` |
| Cursor CLI | Writes `~/.cursor/mcp.json` | Writes `.cursor/mcp.json` |

ctxray adds its own entry and keeps everything else in the file. When the config already has a server named `ctxray`, nothing changes, so running it twice is safe. Claude Code, Codex, and Gemini CLI must be on `PATH` for the global config: without them `add` says so, and `--project` still works. ctxray leaves a JSON file with comments as it is and prints the entry to add by hand, since a rewrite would lose them.

| Option | Meaning |
|---|---|
| `--project` | With `add`: write the project's config instead of yours |
| `--harness <ids>` | Harnesses a tool call looks at when it names none, like `claude-code` |

Exit codes for `add`: 0 when ctxray is connected or already was, 2 for an unknown agent, 4 when the agent isn't on `PATH`, its `mcp add` fails, or the file has comments.

```sh
ctxray mcp add claude-code
ctxray mcp add cursor-cli --project
ctxray mcp --harness claude-code
```

## cache

Shows or cleans the harness cache that every project on this machine shares. [Harnesses](Harnesses#the-cache) explains where it lives and how layers work.

| Subcommand | What it does |
|---|---|
| `dir` | Print the cache folder, for CI cache steps |
| `ls` | List the harness builds in the cache |
| `prune` | Remove builds unused for a while. The ones `ctxray.lock` pins stay |
| `clear` | Remove every harness build from the cache, pinned ones too |

| Option | Meaning |
|---|---|
| `--older-than <days>` | Prune builds unused for this many days, 30 by default |
| `--all` | Prune every build `ctxray.lock` doesn't pin, however recent |
| `-y`, `--yes` | Clear for real. Without it, `clear` lists what would go and exits with 2 |
| `--config <file>` | Config file to use |

Exit codes: 0, or 2 for a bad number of days and for `clear` without `--yes`. Read-only cache layers stay as they are: ctxray never deletes from them.

```sh
ctxray cache dir
ctxray cache prune --older-than 7
ctxray cache clear --yes
```

## doctor

Checks what L4 and up need on this machine and prints each finding as ok (✓), info (·), a warning, or an error. Errors exit with 4, everything else with 0. Without flags it only reads, and never installs or changes anything.

`ctxray doctor --fix` first fixes what's safe: it creates the cache folder and installs the harnesses `ctxray.lock` pins that this machine lacks. Then it checks everything again and lists under “Fixed by --fix” what it did and what failed. `--fix` never touches git, the network, proxies, CA certificates, Node, or keys: the findings above say what to do about them.

| Option | Meaning |
|---|---|
| `--fix` | Fix what's safe: create the cache folder and install the harnesses `ctxray.lock` pins |
| `--config <file>` | Config file to use |

| Group | Checks |
|---|---|
| System | ctxray's version and platform key. `git` on `PATH` (an error without it: L4 and up copy the project with git). Node.js on `PATH` (MCP servers on Node need it). ripgrep on `PATH` (OpenCode's skill tool fails without it). Settings an administrator put in `/Library/Application Support/ClaudeCode`, `/etc/claude-code`, `/etc/codex`, or their Windows twins, which ctxray can't isolate. On macOS, `sandbox-exec`. Elsewhere, a reminder to run L4 and up in a container, or inside one, that the container is the sandbox, and on Linux whether a process may create a user namespace: Codex's sandbox needs one, and Docker's default seccomp profile forbids it |
| Network | The proxy, with its credentials hidden. `HTTP_PROXY` set without `HTTPS_PROXY`. `NO_PROXY` entries that Bun reads differently from curl (`*.corp.com`, CIDR ranges). Each CA file exists and holds PEM certificates. The system certificate store. The npm registry, the CA certificates from `.npmrc`, and whether the registry answers (skipped offline) |
| Harnesses | The cache folder, its builds and size, and whether it's writable. Read-only cache layers. The lockfile and its mismatches with the config. For each pinned harness: installed or not, a build for this platform, the runtime it needs (`node` for Gemini CLI), and for `source: "system"` whether it's on `PATH` with the locked version |

```text
$ ctxray doctor

 System
   · ctxray 0.1.0 on darwin-arm64
   ✓ git 2.54.0
   ✓ Node.js 26.13.1
   ✓ sandbox-exec runs the harnesses in a sandbox

 Network
   · No proxy: requests go out directly
   ✓ npm registry https://registry.npmjs.org/
   ✓ The registry answers (200)

 Harnesses
   ✓ Cache ~/Library/Caches/ctxray: 6 builds, 1,741 MB
   ✓ Lockfile ctxray.lock
   ✓ claude-code 2.1.325 installed
   ✓ codex 0.169.0 installed
   ✓ cursor-cli 2026.11.13-eacade1 installed
   ✓ gemini-cli 0.68.0 installed
   ✓ opencode 1.19.5 installed

 Everything L4 and up need is in place
```

[Enterprise](Enterprise) explains the proxy, CA, and registry settings `doctor` checks.

## gen-prompts

Asks a model to write prompts for L6 tests from the description of each skill and each rule the model picks by description: some that should pick it and some borderline ones that shouldn't. It writes them to a JSON file for you to review, and a test reads it with `corpus()` ([Writing Tests](Writing-Tests)).

| Option | Meaning |
|---|---|
| `--from-descriptions` | Write them from the description of each rule and skill the model picks by description. Required |
| `--out <file>` | The JSON file to write, for `corpus()` in a test. Required |
| `--model <id>` | The model that writes them, `claude-opus-5-5` by default: not one under test |
| `--count <n>` | Prompts of each kind per rule or skill, 5 by default |
| `--harness <ids>` | Harnesses, comma-separated |
| `--force` | Overwrite files that already exist |
| `--config <file>` | Config file to use |

It calls the model through your upstream and key, so it doesn't run offline. ctxray warns when a harness under test runs the same model, because a model grading its own prompts proves little. Exit codes: 0, 1 when some rule or skill failed, 2 for missing options or an existing file without `--force`, 4 offline.

```sh
ctxray gen-prompts --from-descriptions --out prompts/skills.json --count 8
```

## calibrate

Measures how a provider's tokenizer counts compared with o200k, per class of text (prose, code, JSON, non-Latin, metadata), using the provider's count endpoint and your key. ctxray ships a measured Anthropic calibration, so you need this only to check it or to measure another model.

| Option | Meaning |
|---|---|
| `--provider <anthropic\|openai\|google>` | Model provider. Required |
| `--model <id>` | Model to count with. Required |
| `--out <file>` | Write the factors to this file instead of printing them |
| `--config <file>` | Config file to use |

It sends about 40 requests, so it doesn't run offline either. Exit codes: 0, 2 for a missing provider or model, 4 offline or when the provider's count request fails.

```sh
ctxray calibrate --provider anthropic --model claude-sonnet-5-5 --out anthropic.json
```

## init

Creates `ctxray.config.ts` with Claude Code and Codex, and `ctxray/loadout.ctxray.ts`, a test that checks each harness loads its root rules file. It adds `.ctxray/` to an existing `.gitignore`. [Getting Started](Getting-Started) walks through the result.

| Option | Meaning |
|---|---|
| `--force` | Overwrite files that already exist |

## config

Prints the config after `extends` and defaults, with secrets redacted, by the built-in patterns and your own `redact.patterns`, and the files it came from. Use it when an inherited setting doesn't do what you expect. [Configuration](Configuration) lists every key.

| Option | Meaning |
|---|---|
| `--config <file>` | Config file to use |
