[Русская версия](The-Loadout-Stack-RU)

ctxray checks your agent setup in seven layers, from cheap to expensive. Each layer answers one question, and a cheaper layer catches whatever it can before a dearer one runs. L1–L3 only read files and finish in milliseconds. L4 and L5 launch the real harness against a mock model, which costs nothing. Only L6 and L7 ask a model, or replay the answers you recorded once.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/loadout-stack-dark.svg"><img alt="The Loadout Stack: L1 Lint, L2 Policy, and L3 Resolve read files. L4 Assemble and L5 Wire launch the agent with a mock model. L6 Activate and L7 Scenario ask a model." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/loadout-stack-light.svg"></picture>

| Layer | Question | Cost | Box | Who writes it |
|---|---|---|---|---|
| L1 Lint | Do the files parse, link, and reach every harness? | reads files | white | ctxray runs it by itself |
| L2 Policy | Does the setup follow your organisation's rules? | reads files | white | ctxray, from the `policies` of your config |
| L3 Resolve | Which rules and skills load for this folder and these files? | reads files | white | you, with `test.resolve` |
| L4 Assemble | What does the harness really send in its first request? | launches the harness with a mock model | grey | you, with `test.assemble`, and ctxray's own starting-context check |
| L5 Wire | What joins the context as the session goes on? | launches the harness with a mock model | grey | you, with `test.wire` |
| L6 Activate | Does the model pick the right skill or rule for a prompt? | asks a model | black | you, with `test.activate` |
| L7 Scenario | Does a whole task go the way it should? | asks a model | black | you, with `test.scenario` |

The layers go from white box to black box:

- **White box, L1–L3.** ctxray reads your agent files and knows what each harness would load, without launching anything. Fast and exact, but it trusts ctxray's model of each harness.
- **Grey box, L4–L5.** The real harness runs, and your test plays the model. You see what the harness really sends, and L5's `toAgreeWithResolver()` checks the white box against it.
- **Black box, L6–L7.** A real model works on its own, and ctxray judges only the outcome: what loaded and what the agent did, as a share of runs.

The examples below come from ctxray's payments fixture. [Writing Tests](Writing-Tests) covers the full test API.

## L1 Lint

L1 checks every file each harness reads: frontmatter that doesn't parse, an `@import` that points nowhere, a glob no file matches, a skill whose folder and name disagree, a file over the size the harness accepts. It also runs the reach checks from [Concepts](Concepts#the-harness): a rule one harness reads and another never gets. You write nothing for it.

```text
 ctxray checks
 └─ L1 lint   project files
    ├─ claude-code  ✓ 1 warning
    └─ codex        ✓

 ⚠ claude-code › L1 lint › project files
     .claude/rules/web.md  No file in the repository matches frontend/**/*.tsx, so the rule never loads  dead-rule
```

Errors fail the run, warnings show up without failing it. `--error-on-warnings` makes every warning fail too. Each finding ends with its check's id, here `dead-rule`, which is what the `lint` section of [Configuration](Configuration) names to change its level. `ctxray baseline` records today's findings, so later runs fail only on new ones, see [Commands](Commands).

## L2 Policy

L2 checks the rules your organisation sets: token limits, MCP servers that must or mustn't be configured, files that must exist. You write them once in the config, and ctxray checks them for every harness without calling a model:

```ts
import { defineConfig } from "@mairwunnx/ctxray";

export default defineConfig({
  harnesses: { "claude-code": {}, codex: {} },
  policies: [
    { id: "no-jira", denyMcp: ["jira"] },
    { id: "lean-rules", maxTokens: { rules: 2_000 } },
  ],
});
```

```text
 ├─ L2 policy   no-jira
 │  ├─ claude-code    ✗
 │  └─ codex          ✗
 └─ L2 policy   lean-rules
    └─ every harness  ✓

 ✗ claude-code › L2 policy › no-jira
     MCP server “jira” isn't allowed
```

A limit that files can't answer, like the `total` with the system prompt and MCP tools, moves to L4's starting-context check, where ctxray sees the real request. [Policies](Policies) covers every check and how a company config shares them.

## L3 Resolve

L3 predicts the Loadout from files: which rules and skills load when the agent starts in a folder and works with some files. It needs no prompt and no harness, so it runs in milliseconds for every harness you test.

```ts
test.resolve("payments rules attach to payment sources", { requires: ["pathRules"] }, async ({ resolve }) => {
  const loadout = await resolve({ cwd: "app", files: ["app/src/main/kotlin/payments/Charge.kt"] });
  expect(loadout).loads([".claude/rules/kotlin.md", ".claude/rules/payments.md"]);
  expect(loadout).not.loads(".claude/rules/web.md");
  expect(loadout.rules.get(".claude/rules/payments.md").reason).toBe("glob:**/payments/**/*.kt");
});
```

`requires: ["pathRules"]` skips the test on Codex, which has no path rules, and the report says so.

## L4 Assemble

L4 launches the real harness on a copy of your project, lets it build its first request, and answers with the mock model. Now ctxray sees what files can't show: the system prompt, the built-in tools, and every MCP tool with its schema.

```ts
test.assemble("context budget", async ({ assemble }) => {
  const loadout = await assemble({ cwd: "app" });
  expect(loadout.tokens()).toBeLessThan(25_000);
  expect(loadout.tokens(mcp("jira"))).toBeLessThan(3_000);
  expect(loadout).loads([mcp("github"), mcp("jira")]);
  expect(loadout).toMatchLoadoutSnapshot();
});
```

ctxray also runs one L4 check of its own for every harness it can launch, the starting context, so you see the real total even without a test:

```text
 └─ L4 assemble   starting context
    ├─ claude-code  ✓ ≈ 17,043 tokens
    └─ codex        ✓ ≈ 8,232 tokens
```

Claude Code, Gemini CLI, and OpenCode turn some server names into one prefix: `my docs`, `my@docs`, and `my_docs` all reach the model as `my_docs`. When two such servers have a tool of the same name, the harness sends only one of them, and which one changes from run to run. The other never reaches the model. L4 marks it in the loadout with `shadowedBy`, which names the tool the model gets instead, and counts it as 0 tokens. With tool search on, Claude Code's first request lists such a tool by its name alone, so it doesn't tell whose tool that is. L4 then asks the mock model to call `ToolSearch` for that name and finds the owner by the description in the schema Claude Code sends. The starting total stays the same. The console summary, the Markdown report, and the HTML report show it as “never reaches the model”. L1's `mcp-name` check warns about such names before any run.

L4 needs the harness on your `PATH` or pinned in `ctxray.lock`, and git. [Capture Modes](Capture-Modes) explains how ctxray launches it without touching your files or your home folder.

## L5 Wire

L5 drives a session turn by turn. Your test plays the model: it reads a file, calls a tool, or says something, and then checks the next request. That's how you see a nested rule join the context after a read.

```ts
test.wire("nested instructions load on read", { requires: ["pathRules"] }, async ({ session }) => {
  await session.model.read("app/src/main/kotlin/payments/Charge.kt");
  const step = await session.next();
  expect(step.added).loads("app/src/main/kotlin/payments/AGENTS.md");
  expect(step).toAgreeWithResolver();
});
```

`toAgreeWithResolver()` compares what the harness really sent with what L3 predicts. When they part, ctxray's model of that harness version is out of date: the test fails and lists the rules and skills only the harness loaded, and those only L3 predicted.

## L6 Activate

L6 asks a model a prompt several times and counts how often a skill or rule activated. The result comes with a confidence interval, so one lucky run can't pass the test.

```ts
test.activate(
  "refund prompt → refunds skill",
  { prompt: "Make a partial refund of 40 EUR for order 123.", samples: 5, requires: ["skills"] },
  ({ runs }) => {
    expect(runs).loads(skill("refunds"), { min: 0.5 });
    expect(runs).not.loads(skill("payouts"), { max: 0.5 });
  },
);
```

Record the answers once with `--backend real --record`, then replay them for free with `--backend replay`. `ctxray gen-prompts` drafts prompts from your rules' and skills' descriptions, see [Commands](Commands).

## L7 Scenario

L7 gives the agent a whole task and lets it work until it stops, 30 model turns at most by default. The test then checks the run: the skills and rules that reached the model, the tools the agent called, and the files it changed.

```ts
test.scenario(
  "a refund goes through the refunds skill",
  { prompt: "Make a partial refund of 40 EUR for order 123.", samples: 3, min: 0.6, requires: ["skills"] },
  ({ run }) => {
    expect(run).loads(skill("refunds"));
    expect(run.changed).not.toInclude(".github/CODEOWNERS");
  },
);
```

`min` is the share of runs that must pass, every one by default.

## Choosing layers

`ctxray test` runs every layer by default. `--layer` picks some of them, as a list, a range, or both:

```sh
ctxray test --layer L1-L3      # only what reads files: every commit, in milliseconds
ctxray test --layer L3,L5
ctxray test --layer 4-5
```

`CTXRAY_LAYER` does the same in CI. Tests outside the selection show as filtered.

L6 and L7 need a model that answers by itself. On the `mock` backend, the default, ctxray skips them and says what they need:

```text
 └─ L6 activate   refund prompt → refunds skill
    └─ every harness  ○ needs --backend replay or real
```

L4 and L5 always run against the mock model, whatever backend you pick. A test can also be skipped as unsupported, when the harness lacks something the test `requires`, or unavailable, when ctxray can't launch the harness here. [Concepts](Concepts#model-backends) describes the backends, and [CI Integration](CI-Integration) which layers to run where.
