[Русская версия](Home-RU)

ctxray is an X-ray for agent harnesses: it shows what Claude Code, Codex, Cursor, Gemini CLI, OpenCode, and Claude Code Desktop load into the model's context. Every rule, skill, MCP server and tool, command, and the system prompt comes with its tokens and the reason it got there. Then `*.ctxray.ts` tests check that setup on every merge request, so a broken rule never reaches your team.

## Your path through the wiki

Read these in order the first time. Each page builds on the one before.

1. [Getting Started](Getting-Started): install ctxray, look at what your agents load, and write your first test.
2. [Concepts](Concepts): the Loadout, how a piece activates, the harness, tokens and ≈, and the model backends.
3. [The Loadout Stack](The-Loadout-Stack): the seven layers ctxray checks, from a file lint that costs nothing to a real model.
4. [Writing Tests](Writing-Tests): the test API, from one rule to a hundred prompts.
5. [CI Integration](CI-Integration): GitHub Actions, GitLab, and the summary on the merge request.

## Reference

- [Capture Modes](Capture-Modes): the three ways ctxray learns what a harness loads, and what each one can see.
- [Configuration](Configuration): every key of `ctxray.config.ts`.
- [Harnesses](Harnesses): which files each harness reads, and how ctxray launches it.
- [Commands](Commands): every command and option.
- [Reporters and Reports](Reporters-and-Reports): the terminal view, HTML, JUnit, Allure, JSON, and Markdown.
- [Claude Code Plugin](Claude-Code-Plugin): `/ctxray`, `/ctxray-test`, and the MCP server.
- [Localization](Localization): English and Russian, and how ctxray picks one.

## For teams

- [Policies](Policies): your organisation's token limits, banned MCP servers, and required files.
- [Enterprise](Enterprise): LLM gateways, proxies, your own CA certificates, internal registries, and closed networks.

## For contributors

- [Architecture](Architecture): how the code is laid out and why.
- [Contributing](Contributing): building, testing, and sending a change.
