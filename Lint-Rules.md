[Русская версия](Lint-Rules-RU)

# Lint Rules

Every L1 finding ends with the id of its check. ctxray links each id to its section on this page: under the findings in the terminal, in `inspect --json` as `url`, and in the HTML, Markdown, JUnit, and Allure reports. Each section says what the check finds and how to fix it.

Checks marked “Fixed by `ctxray fix`” have a fix with one right answer, and [`ctxray fix`](Commands#fix) applies it without a model. Checks marked “Fixed by `ctxray fix --ai`” need someone who knows what the text means: [`ctxray fix --ai`](Autofix) hands them to an AI harness and keeps a change only when ctxray finds nothing new after it.

[Policies](Policies#change-a-level) shows how to change a check's level, turn it off for some files, or silence it in one file.

## frontmatter

**Default:** error in a skill, warning in a Claude Code rule

**Fixed by [`ctxray fix --ai`](Autofix):** fixes the YAML at the position the message names and keeps every key and value.

**Finds:** Frontmatter that isn't valid YAML, so the harness ignores it, or one indented with tabs, which Claude Code and Codex refuse in a skill.

**Fix:** Fix the YAML between the `---` lines: indent with spaces, not tabs, and quote a value that holds `: ` or starts with `[`, `{`, `*`, or `&`.

## loose-frontmatter

**Default:** warning

**Fixed by `ctxray fix`:** quotes the values strict YAML stumbles on, and only when every field then reads as the harness read it.

**Finds:** Frontmatter that isn't valid YAML, which Claude Code and Codex still read line by line and stricter tools don't.

**Fix:** Make the frontmatter valid YAML: quote the values the message points at. The harness keeps reading it the same way, and other tools stop choking on it.

## rule-field

**Default:** warning

**Fixed by `ctxray fix`:** turns `alwaysApply: "true"` into `true` and a misspelt `paths`, like `path`, into `paths`. Any other field stays for you to decide on.

**Finds:** A Claude Code rule field other than `paths`, or a Cursor `alwaysApply` that's a string like `"true"`: both do nothing.

**Fix:** In a Claude Code rule, keep only `paths`. In a Cursor rule, write `alwaysApply: true` without quotes.

## too-large

**Default:** error

**Fixed by [`ctxray fix --ai`](Autofix):** shortens the file, moves reference material into files that load when needed, and keeps every requirement.

**Finds:** A file over 4 MiB, which Claude Code skips entirely.

**Fix:** Split the file. Keep the instructions short and move reference material into files the agent reads when it needs them.

## import-missing

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** points the import at the file that was meant, or turns it into plain text.

**Finds:** An `@import` of a file that doesn't exist.

**Fix:** Fix the path after `@` or drop the import. A relative path starts from the file that imports it.

## import-depth

**Default:** warning

**Finds:** An `@import` nested too deep to ever load.

**Fix:** Import the file from a file closer to the top of the chain, so it takes fewer hops.

## shadowed-command

**Default:** warning

**Finds:** A command a skill of the same name hides.

**Fix:** Rename the command or the skill. If the skill replaces the command, delete the command.

## no-description

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** writes what the skill does and when to use it, from the body of SKILL.md.

**Finds:** A skill without a description, which the model has little to pick by.

**Fix:** Add `description` to the frontmatter: what the skill does and when to use it.

## long-description

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** keeps what the skill does and when to use it, and moves the rest into the body of SKILL.md.

**Finds:** A skill description longer than its harness's listing keeps: 1,536 characters in Claude Code, 1,024 in Codex.

**Fix:** Shorten the description to the limit. Details belong in the body of `SKILL.md`, which loads with the skill.

## skill-listing

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** shortens the longest descriptions first.

**Finds:** The project's skills don't fit the harness's skill listing. Claude Code gives it 1% of the model's window and leaves the skills that don't fit with their name only, so the model can't pick them by what they do. Codex gives it 2% and cuts every description short, and drops skills once even the names don't fit.

**Fix:** Shorten the descriptions, merge skills that overlap, and drop the ones nobody uses.

## bad-json

**Default:** error

**Fixed by [`ctxray fix --ai`](Autofix):** fixes the syntax and keeps every key and value.

**Finds:** A JSON config its harness won't load. ctxray reads the file the way the harness does: Cursor CLI and OpenCode take comments and trailing commas, Gemini CLI comments only, and Claude Code plain JSON. An empty `.mcp.json`, `.cursor/mcp.json`, or `opencode.json` means no servers, as it does to the harness, Gemini CLI stops with code 52 on a `.gemini/settings.json` with a trailing comma, an empty one, or a broken one, and the message says it won't start.

**Fix:** Fix the syntax at the position the message names, or write the file the way its harness reads it. Until then the harness can't read the file.

## bad-toml

**Default:** error

**Fixed by [`ctxray fix --ai`](Autofix):** fixes the syntax and keeps every key and value.

**Finds:** A TOML config that doesn't parse, so the harness ignores it.

**Fix:** Fix the syntax at the position the message names.

## mcp-transport

**Default:** error

**Finds:** An MCP server with neither `command` nor `url`. In `.cursor/mcp.json` such a server costs more than itself: Cursor CLI then loads no server from the file (see [mcp-config](#mcp-config)).

OpenCode asks for more: `"type": "local"` with `command` as a list of strings, or `"type": "remote"` with a `url`. On any other entry, like one without `type`, with `"type": "stdio"`, or with `command` as one string, OpenCode won't start at all and exits with code 1.

**Fix:** Give the server a `command` to start it over stdio, or a `url` to reach it over HTTP. For OpenCode, write `"type": "local", "command": ["npx", "server"]` or `"type": "remote", "url": "https://…"`.

## empty-file

**Default:** warning

**Finds:** An empty instruction file the harness skips.

**Fix:** Write the instructions or delete the file.

## shadowed-file

**Default:** warning

**Finds:** An instruction file Codex skips because another one in the folder wins.

**Fix:** Codex reads one instruction file per folder. Merge the text into the file it reads, or delete the other one.

## skill-field

**Default:** error

**Finds:** A skill without the `name` or `description` the harness needs.

**Fix:** Add the missing field to the frontmatter.

## codex-budget

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** shortens the AGENTS.md files on the way, the biggest first, and keeps every requirement.

**Finds:** AGENTS.md files over Codex's byte budget, 32 KiB unless `project_doc_max_bytes` says otherwise.

**Fix:** Shorten the AGENTS.md files on the way to this folder, or move details into skills. You can also raise `project_doc_max_bytes` in the Codex config.

## bad-glob

**Default:** error

**Finds:** A glob that's empty, has an unclosed bracket or brace, or points outside its folder with `..`.

**Fix:** Close the bracket or brace, and write the glob from the rule's own folder, without `..`.

## skill-name

**Default:** warning

**Finds:** A skill name only some harnesses accept: use lowercase letters, digits, and hyphens, up to 64.

**Fix:** Rename the skill to lowercase letters, digits, and hyphens, up to 64 characters, and its folder with it.

## skill-folder-name

**Default:** warning

**Finds:** A skill whose name differs from its folder's.

**Fix:** Rename the folder or the `name` so they match.

## skill-depth

**Default:** error

**Fixed by `ctxray fix`:** links the skill one level down in the folder the harness reads, like `.claude/skills/triage` → `team/triage`. The skill stays where you put it.

**Finds:** A skill deeper than its harness looks. Claude Code reads `.claude/skills/<name>/SKILL.md`, and Gemini CLI reads `.agents/skills/<name>/SKILL.md` and `.gemini/skills/<name>/SKILL.md`, one level and no deeper. So `.claude/skills/team/triage/SKILL.md` never reaches Claude Code.

**Fix:** Move the skill one level up, like `.claude/skills/triage`, or link it there.

## duplicate-skill

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** merges the two texts into one that keeps every requirement of both, when the skills do the same job.

**Finds:** Two skills with different text that one harness takes for one, and says what that harness does with them:

- **One hides the other.** Claude Code lists the skill nearer the folder the agent starts in. Gemini CLI takes `.agents/skills` over `.gemini/skills`, and in one folder the first by path. Cursor CLI keeps one skill per folder under `skills/`, from `.cursor`, then `.claude`, `.codex`, `.grok`, and `.agents`, whatever their `name` says.
- **Both show under one name.** Codex lists every copy. So does Cursor CLI for two folders that give one `name`. The model can't tell them apart.
- **Chance picks one.** OpenCode reads every SKILL.md at once and keeps the one read last.

The two texts also drift apart on the next edit. A symlink from one root to the other, or a copy with the same text, counts as one skill.

**Fix:** Keep one copy and link the other root to it: `ln -s ../../.agents/skills/deploy .claude/skills/deploy`. Or rename one of the skills when they really do different things.

## duplicate-text

**Default:** warning

**Fixed by `ctxray fix`:** lets a CLAUDE.md with the text of the AGENTS.md beside it import that file with `@AGENTS.md`. Other pairs go to `ctxray fix --ai`.

**Fixed by [`ctxray fix --ai`](Autofix):** lets CLAUDE.md or GEMINI.md import the other file where the harness reads imports.

**Finds:** Two instruction files with the same text, which the model reads twice. A symlink and its target are one file, except for Cursor CLI's `.mdc` rules: Cursor CLI loads a link and its target both, and the finding names the link.

**Fix:** Keep the text in one file. When two harnesses need it, let CLAUDE.md import AGENTS.md with `@AGENTS.md` instead of a copy.

## broken-link

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** points the link at the file that was meant, or turns it into plain text.

**Finds:** A link to a file that doesn't exist.

**Fix:** Fix the link's target or remove the link. A relative link starts from the file it's in.

## misnamed-file

**Default:** error

**Fixed by `ctxray fix`:** renames or moves the file to the name the finding suggests, when no file holds that name yet.

**Finds:** A file named or placed almost right, which the harness never reads: `AGENT.md`, `.cursorrule`, `.claude/rule/`, `.agent/skills/`, `mcp.json` in the root, a skill as a lone `.md` file, a `.md` rule in `.cursor/rules`. The finding names the file the harness looks for.

**Fix:** Rename or move the file to the name the finding suggests.

## letter-case

**Default:** error

**Fixed by `ctxray fix`:** renames the file, through `git mv` in a repository. A folder in the wrong case moves whole, with the files in it.

**Finds:** A name that differs only in letter case, like `claude.md`, `.Claude/`, or `skill.md`: macOS and Windows may open it under the right name, Linux and CI don't.

**Fix:** Rename the file with the exact case through git, so the history keeps it: `git mv claude.md CLAUDE.md`.

## absolute-path

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** makes the path relative, or takes it from an environment variable in an MCP config.

**Finds:** A path into a home folder or onto a Windows drive, like `/Users/…`, `/home/…`, `~/…`, or `C:\…`, in an `@import`, a link, `paths` or `globs`, or an MCP config: the team and CI don't have it.

**Fix:** Use a path relative to the project. In an MCP config, take the part that differs per machine from an environment variable.

## byte-order-mark

**Default:** error

**Fixed by `ctxray fix`:** removes the mark.

**Finds:** A SKILL.md that starts with a byte order mark, which Codex skips.

**Fix:** Save the file as UTF-8 without a byte order mark. Most editors offer it in the encoding menu.

## not-shared

**Default:** warning

**Finds:** A file a harness reads on your machine that the team and CI never get: hidden by `.gitignore`, not committed yet, or behind a symlink that leaves the repository. `CLAUDE.local.md` stays out.

**Fix:** Commit the file, take it out of `.gitignore`, or put the file itself in place of the symlink. When it's meant to stay on your machine, set the check to `off` for that path in `lint.overrides`.

## broken-symlink

**Default:** error

**Finds:** An agent file or harness folder whose symlink points nowhere.

**Fix:** Point the link at a file that exists, or remove it.

## secret

**Default:** error

**Finds:** A key, a token, a password, or a private key in a file the model reads. The finding names its kind and line, never the value. A password in a URL to this machine or to a compose service, like `postgres://postgres:postgres@localhost:5432/db`, shows how to run the tests and stays quiet. Traces and reports still hide it.

**Fix:** Remove the secret from the file and revoke it: it may already sit in the git history. Let the agent read it from an environment variable instead.

## hidden-text

**Default:** error for bidi controls and tag characters, warning for other invisible characters

**Fixed by `ctxray fix`:** deletes exactly the characters the finding names. A joiner inside an emoji or between Persian letters stays.

**Finds:** Characters you don't see and the model reads as text, in any file the harness reads. Bidi controls like U+202E and U+2066 reorder how a line shows on screen, so a reviewer reads something other than what the model gets: the Trojan Source attack. Tag characters U+E0000 to U+E007F spell out hidden ASCII, and the finding decodes it. Zero-width characters like U+200B, U+200D, and U+2060 hide inside words. Codex, Gemini CLI, OpenCode, and Cursor CLI send all of them to the model as they are, and so does Claude Code in CLAUDE.md and rules. A joiner inside an emoji or between Persian, Arabic, or Indic letters, a flag like England's, and a byte order mark that opens the file don't count.

**Fix:** Delete the characters. To see them, search with ripgrep: `rg -n '[\x{200B}-\x{200D}\x{2060}\x{202A}-\x{202E}\x{2066}-\x{2069}]' FILE`, or open the file in an editor that highlights invisible Unicode, like VS Code. When a file came from someone else, read what the tag characters spell before you trust the rest.

## unknown-field

**Default:** warning

**Fixed by `ctxray fix`:** renames the field to the one the finding suggests, unless the file already has a field of that name.

**Finds:** A frontmatter field no harness reads that looks like one they do, with the field it likely meant: `desciption`, `allowed_tools` for `allowed-tools`, `glob` for `globs`, `path` for `paths`, `alwaysapply` for `alwaysApply`. Harnesses compare field names exactly and skip what they don't know without a word, so a typo quietly turns the setting off. ctxray checks skills, commands, Cursor rules, and Gemini CLI commands against the fields the builds of Claude Code, Codex, Gemini CLI, OpenCode, and Cursor CLI read, plus the Agent Skills spec. A field of your own like `tags` that resembles nothing they read stays quiet.

**Fix:** Rename the field to the one the finding suggests. Claude Code's rules read only `paths`, and `rule-field` covers them.

## legacy-cursorrules

**Default:** warning

**Fixed by `ctxray fix`:** moves `.cursorrules` to `.cursor/rules/cursorrules.mdc` with `alwaysApply: true` on top, through `git mv` in a repository.

**Finds:** A `.cursorrules` file in the project root. Cursor still loads it as a rule that always applies, but its [docs](https://cursor.com/help/customization/rules) call the file legacy and say it will be deprecated.

**Fix:** Move the text into a rule in `.cursor/rules`, set to always apply, then delete `.cursorrules`:

```md
---
alwaysApply: true
---
The text of your .cursorrules
```

## builtin-command

**Default:** error when the built-in always wins, warning otherwise

**Finds:** A project command or skill named like a built-in slash command of the harness. Each harness settles the clash its own way, read from its build:

| Harness | What happens |
|---|---|
| Claude Code | Yours runs, and the built-in `/help` or `/compact` stops working. Aliases like `/cost` count too |
| Cursor CLI | The built-in always wins in any letter case, aliases included, so your `/commit` never runs as `/commit`: error |
| Gemini CLI | The built-in keeps its name, and yours becomes `/workspace.init`, or `/memory1` for a skill. A command named like an alias, such as `/exit`, takes it over |
| OpenCode | Your `/init` or `/review` replaces the built-in. With a TUI command like `/new`, the way you type picks which one runs |
| Codex | No clash: skills run as `$name`, and Codex reads no project commands |

A command in a subfolder has a name of its own, like Claude Code's `/opsx:update`, so it doesn't clash.

**Fix:** Rename the command or the skill, for example `/commit` to `/commit-msg`. Pick a name no harness of your team uses.

## hook-script

**Default:** error when the script is missing, warning when it isn't executable

**Fixed by `ctxray fix`:** sets the execute bit. A missing script stays for you: only you know where it went.

**Finds:** A hook that runs a script of the project which doesn't exist, or which it starts directly without the execute bit. Claude Code reads hooks from `.claude/settings.json` and `.claude/settings.local.json`, Cursor CLI from `.cursor/hooks.json` and the same Claude files, Gemini CLI from `.gemini/settings.json`, Codex from `.codex/config.toml` and `.codex/hooks.json`. OpenCode hooks in through JS plugins, with no command to check. ctxray follows `./x.sh`, `scripts/x.sh`, `$CLAUDE_PROJECT_DIR/…` (and the `GEMINI_` and `CURSOR_` ones), and the script after `node`, `python3`, `bash`, and other interpreters. A command from PATH like `npx prettier` differs between machines and stays out. Windows has no execute bit, so there only a missing file counts.

**Fix:** Commit the script or fix its path. For a script the hook runs directly, set the bit and commit it: `chmod +x scripts/fmt.sh && git add scripts/fmt.sh`.

## mcp-command

**Default:** error when the file is missing, warning when it isn't executable

**Fixed by `ctxray fix`:** sets the execute bit. A missing file stays for you.

**Finds:** A local MCP server whose program or script in the project doesn't exist, or a program it starts directly without the execute bit: `./bin/mcp`, or `node mcp/server.js` with no `mcp/server.js`. The harness then fails to start the server, and its tools never reach the model. ctxray reads `.mcp.json` for Claude Code, `.cursor/mcp.json` for Cursor CLI, `[mcp_servers]` in `.codex/config.toml` for Codex, `mcpServers` in `.gemini/settings.json` for Gemini CLI, and `mcp` in `opencode.json` for OpenCode. Every one of them starts the server without a shell, in the folder it runs in or the server's `cwd`, so a relative path counts from there. `npx`, `uvx`, and other commands from PATH stay out.

**Fix:** Fix the path, add `cwd` when the script lives in a subfolder, or commit the missing file. For a program started directly, `chmod +x` it and commit.

## mcp-name

**Default:** error when Codex won't start the server, warning when two names meet or a Claude Code permission rule can't name the server

**Finds:** An MCP server in `[mcp_servers]` of `.codex/config.toml` whose name Codex rejects or renames. Codex starts a server only when its name holds Latin letters, digits, and `_ - . : @ /`. A server like `my docs`, `my+docs`, or `dök` never starts, and only Codex's log says why. The model calls a server by its name with every character outside `[a-zA-Z0-9_]` turned into `_`: `my-docs` becomes `mcp__my_docs`. When two servers meet at the same name, like `my-docs` and `my_docs`, Codex adds a hash to each, `mcp__my_docs_21d62fbaf217`, and a prompt that names `mcp__my_docs` reaches neither. A server with `enabled = false` stays out.

Claude Code, Gemini CLI, and OpenCode start such a server, but they rename it too. Claude Code and OpenCode turn every character outside `[a-zA-Z0-9_-]` into `_`, Gemini CLI every character outside `[a-zA-Z0-9_.:-]`. So `my.docs` and `my_docs` give the model their tools under one prefix: `mcp__my_docs__` in Claude Code, `my_docs_` in OpenCode. Gemini CLI adds `mcp_` only to a name that doesn't start with it, so `docs` and `mcp_docs` meet there as well. Of two tools with the same name the model gets one, and which server's changes from run to run. The other tools of both servers stay. ctxray compares the servers of one file: `.mcp.json`, `.gemini/settings.json`, or `opencode.json`.

Claude Code reads the server in a permission rule like `mcp__a__b__find` only up to the first `__`. For a server that reaches the model as `a__b` or `e_`, the rule `mcp__a__b` doesn't allow its tools, and a deny for `mcp__a` blocks them. A rule that names the whole tool still works.

**Fix:** Rename the server, and the places that name it, to Latin letters, digits, `_`, and `-`, so that no two servers differ only in `-`, `.`, or `_`. Keep `__` out of a Claude Code server's name, and don't end it with `_`.

## mcp-config

**Default:** error

**Finds:** An entry of an MCP config the harness drops without a word, or one it won't start with. Cursor CLI checks the whole `.cursor/mcp.json` against its schema, and when one server breaks it, Cursor CLI loads no server from the file, the good ones included. A server breaks it with a `type` other than `stdio`, `http`, or `sse`, with `args` or `enabledTools` that aren't a list of strings, with a value in `env` or `headers` that isn't a string, with `executionTarget` other than `box` or `desktop`, with `skills` other than `approve`, `auto`, or `disabled`, or with `placement` other than `server` or `client`. Keys Cursor CLI doesn't know don't matter.

Claude Code skips a server in `.mcp.json` with a `type` it doesn't know, like `local`, and a server with a `url` but no `type`: it takes that one for a stdio server and finds no `command`. Servers under `servers` instead of `mcpServers` don't load at all. In a `-p` run, as in CI, nothing says so.

OpenCode checks the rest of an entry too, and one broken field keeps it from starting: `enabled` other than `true` or `false`, a `cwd` that isn't a string, a value in `environment` or `headers` that isn't a string, a `timeout` that isn't a whole number above zero, or an `oauth` that is neither `false` nor an object of strings with a `callbackPort` from 1 to 65535. Keys it doesn't know, like `env` or `args`, it ignores. With `"enabled": true` or `false` next to a broken field, OpenCode does start: it takes the entry for a bare switch of a server defined elsewhere, keeps only `enabled`, and starts no server from it.

**Fix:** Write the field the way the message says: `"args": ["server.js", "8080"]` instead of a number, `"timeout": 30000` for OpenCode, `"type": "http"` next to a `url` for Claude Code, and `mcpServers` as the key that holds the servers.

## encoding

**Default:** error

**Fixed by `ctxray fix`:** turns UTF-16 into UTF-8. A file that only breaks UTF-8 stays as it is: its code page can't be told for sure.

**Finds:** A file the harness reads that isn't UTF-8. Windows Notepad and some editors save UTF-16, and Claude Code, Codex, Gemini CLI, and OpenCode then give the model letters with zero bytes between them. Cursor CLI reads UTF-16 only with a byte order mark. A byte that breaks UTF-8, like `é` saved in Windows-1252 or Latin-1, reaches the model as the replacement character � in every harness. A UTF-8 byte order mark is fine here: `byte-order-mark` covers the skills that trip on it.

**Fix:** Save the file as UTF-8. In VS Code, click the encoding in the status bar and pick “Save with Encoding”, then “UTF-8”. From a terminal: `iconv -f UTF-16 -t UTF-8 CLAUDE.md > CLAUDE.md.new && mv CLAUDE.md.new CLAUDE.md`.

## short-description

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** writes what the skill does and when to use it, from the body of SKILL.md.

**Finds:** A skill the model sees in the listing whose description has fewer than four words or 20 characters, like “Cut a release.”. The model picks a skill by its description alone, so a short one gives it too little to know when the skill fits.

**Fix:** Say what the skill does and when to use it: “Use when the user asks to cut a release: bumps the version, updates CHANGELOG.md, and tags the commit.”

## similar-descriptions

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** rewrites both descriptions so each says what sets its skill apart.

**Finds:** Two skills of different names whose descriptions share 70% or more of their words, counted for descriptions of five words or more. The model sees both in the listing and may pick the wrong one. Skills of one name in two folders are `duplicate-skill`'s business.

**Fix:** Make each description say what sets the skill apart, or merge the two skills. To check that the model now picks the right one, write an L6 test with the prompts each skill should take, as [Writing Tests](Writing-Tests) shows: `expect(runs).loads(only(skill("deploy-web")))`.

## html-comment

**Default:** info

**Finds:** An HTML comment in an instruction file that the model reads, like `<!-- TODO: drop after the Gradle 9 move -->`. GitHub and editors hide it, so it reads like a note for people, but harnesses don't render Markdown:

| Harness | What the model gets |
|---|---|
| Claude Code | Drops a comment that stands on lines of its own, in CLAUDE.md, rules, and imports. Sends one inside a line, like `Use Kotlin. <!-- not Java -->` |
| Codex, Gemini CLI, OpenCode, Cursor CLI | Every comment, as it is |

A comment in a code block is code, and ctxray's own `<!-- ctxray-ignore -->` comments stay out of this check. They still reach the model in the harnesses that keep comments.

**Fix:** Nothing to fix when the note may reach the model. Otherwise move it to a file no harness reads, such as `docs/agents-notes.md`, or, for Claude Code alone, put it on lines of its own. Set the check to `off` in `lint.rules` when you don't want to hear about it.

## personal-data

**Default:** warning

**Finds:** An email, a phone number, or a card number in a file the model reads.

**Fix:** Remove the data or replace it with a placeholder like `user@example.com`.

## dead-rule

**Default:** warning

**Fixed by [`ctxray fix --ai`](Autofix):** writes globs that match the files the rule is about.

**Finds:** A rule whose globs match no file in the repository, so it never loads.

**Fix:** Fix the globs so they match real paths, from the rule's own folder, or delete the rule.

## size

**Default:** per [limits](Policies#size-limits)

**Fixed by [`ctxray fix --ai`](Autofix):** shortens the file, moves reference material into files that load when needed, and keeps every requirement.

**Finds:** A file over a size limit.

**Fix:** Shorten the file or split it into files the agent reads when it needs them. When the size is fine for you, raise the limit under `limits`.

## unread

**Default:** error

**Fixed by [`ctxray fix --ai`](Autofix):** links the file from the one that should send the agent to it.

**Fixed by `ctxray fix`:** links skills from `.github/skills` into the skills folders the harnesses of the run read, like `.claude/skills` → `../.github/skills`.

**Finds:** An agent file no harness reads and no read file links to, so it reaches no model.

**Fix:** Move the file where a harness reads it, link it from a file a harness reads, or delete it. When it isn't meant for agents at all, list it in `lint.ignore`.

## other-harness

**Default:** warning

**Finds:** A file only a harness outside the run reads.

**Fix:** Add that harness to the run, or give the harnesses you run the same instructions in their own files.

## harness-differences

**Default:** warning

**Finds:** A file some harnesses of the run read and others don't, with nothing they read saying the same.

**Fix:** Give every harness of the run the same instructions, for example AGENTS.md for all and a CLAUDE.md that imports it with `@AGENTS.md`. When the difference is on purpose, set `ignoreHarnessDifferences: true`.

**Fixed by `ctxray fix`:** gives a harness that misses a file a symlink to it under the name the harness reads, like `GEMINI.md` → `CLAUDE.md` (→ `AGENTS.md` when both files are there), and gives it the skills it misses through a link from a skills folder it reads, like `.agents/skills` → `../.claude/skills`. In a repository the link goes straight into git's index. When a file with text of its own already holds that name, you decide which text stays, and the finding stays too. Rules in one harness's own format, like `.claude/rules`, stay as they are.

A plugin gives Claude Code skills ctxray doesn't see: it installs into `~/.claude`, outside the project. When Claude Code gets the `deploy-*` skills from a plugin and the other harnesses from `.agents/skills`, quiet the difference for those skills only:

```ts
lint: {
  overrides: [{ include: [".agents/skills/deploy-*/**"], harnesses: ["claude-code"], rules: { "harness-differences": "off" } }],
},
```

The finding about a skills folder counts each skill on its own, so the other skills of the folder still raise it.
