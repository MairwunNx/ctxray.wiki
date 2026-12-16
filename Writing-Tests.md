[Русская версия](Writing-Tests-RU)

A ctxray test states what your agent should have in context and checks it on every harness you use. You write it once, and ctxray runs it against Claude Code, Codex, and the rest, one cell per harness. This page starts with a single rule check and grows it into a test that asks a real model a hundred prompts. The [reference](#reference) at the end lists every function, option, and matcher.

Each kind of test checks one layer of [the Loadout Stack](The-Loadout-Stack), from white box to black box: `test.resolve` checks L3, `test.assemble` L4, `test.wire` L5, `test.activate` L6, and `test.scenario` L7. L1 Lint and L2 Policy need no tests: ctxray runs them on every `ctxray test`, as [Policies](Policies) explains.

## Test files

ctxray picks up every file named `*.ctxray.ts` in the repository. `.js`, `.mjs`, `.cjs`, `.mts`, and `.cts` work too, and `*.ctxray.jsonc` (or `.json`) holds [declarative tests](#declarative-tests). Files your `.gitignore` hides, `node_modules` included, stay out. Run `ctxray test` from a subfolder, and only the tests under it run. The config still comes from the root: ctxray looks for it up to the repository root. `ctxray --cwd path/to/project test` runs the project's tests from any folder.

A test file imports its API from `@mairwunnx/ctxray`:

```ts
import { corpus, expect, mcp, nothing, only, rule, rules, skill, skills, suite, test } from "@mairwunnx/ctxray";
```

ctxray serves this module to the file itself, so a test runs with no `node_modules` at all. The npm package only gives your editor the types:

```sh
npm install -D @mairwunnx/ctxray
```

When the installed package and the `ctxray` executable differ in version, the run says so: “node_modules holds @mairwunnx/ctxray 0.1.0, and the tests run on this ctxray, 0.2.0”. Your editor then checks the code against an API that ctxray may not run.

`ctxray init` writes a first test to `ctxray/loadout.ctxray.ts`.

## Your first test: L3

L3 predicts what a harness loads from the project's files alone. It launches nothing and answers in milliseconds. The test below comes from ctxray's own fixtures: payment rules must load when the agent works on payment code.

```ts
import { expect, rule, suite, test } from "@mairwunnx/ctxray";

suite("payments", { fixture: "../payments" }, () => {
  test.resolve("payments rules attach to payment sources", { requires: ["pathRules"] }, async ({ resolve }) => {
    const loadout = await resolve({ cwd: "app", files: ["app/src/main/kotlin/payments/Charge.kt"] });
    expect(loadout).loads([".claude/rules/kotlin.md", rule(".claude/rules/payments.md")]);
    expect(loadout).not.loads(".claude/rules/web.md");
    expect(loadout.rules.get(".claude/rules/payments.md").reason).toBe("glob:**/payments/**/*.kt");
  });
});
```

`suite` groups tests under a name. Its `fixture` names the project the tests look at, relative to the test file. Without it, the tests look at the repository itself, and nested suites inherit their parent's fixture.

`resolve()` takes the folder the agent starts in (`cwd`) and the files it works with (`files`), both relative to the project root. A string stands for `files`. A list of files is one read of them all. A glob is every file it matches, each checked on its own, so `expect(await resolve("app/**/payments/**")).loads(…)` names the files where a rule doesn't load. `except` leaves files out of a glob. By default every matching file gets checked, about 8 seconds for 70,000 files with 360 rules. `sample` checks only that many, spread evenly. A glob that matches nothing fails the test. It returns the loadout the harness would build, and `expect(loadout).loads(…)` checks what's in it, as [the next section](#what-a-test-asks-loads-lists-tokens) explains. The loadout also holds its lists: `rules`, `skills.listed`, `skills.loaded`, `mcp.servers`, and `commands`. Every list finds an entry by path or name: `loadout.rules.get(".claude/rules/payments.md")` returns the rule with its `activation`, `reason`, and `tokens`. An id the list doesn't hold fails the test and names what the list does hold.

Codex has no rules that load by path, so `requires: ["pathRules"]` skips it instead of failing it. Run the layer:

```sh
ctxray test --layer L3
```

```text
 ctxray 0.1.0  ·  2 harnesses  ·  backend: mock

 payments  payments
 └─ L3 resolve   payments rules attach to payment sources
    ├─ claude-code  ✓
    └─ codex        ○ needs pathRules
```

When an expectation fails, ctxray shows what it expected and what it found:

```text
 ✗ claude-code › demo › web rule loads
     expect(received).loads(".claude/rules/web.md")
     Missing   .claude/rules/web.md
     Received  CLAUDE.md, AGENTS.md, .claude/rules/style.md, app/CLAUDE.md, app/AGENTS.md, …
```

### Different harnesses, different files

Harnesses read different files. Claude Code takes `CLAUDE.md`, Codex takes `AGENTS.md`. `expect.on` holds expectations for some harnesses only:

```ts
test.resolve("instructions of the app load in app", async ({ resolve }) => {
  const loadout = await resolve({ cwd: "app" });
  expect(loadout).loads("app/AGENTS.md");
  expect.on("codex", () => expect(loadout).loads("AGENTS.md"));
  expect.on("claude-code", () => expect(loadout).loads(["CLAUDE.md", "app/CLAUDE.md"]));
});
```

The body also gets `harness`, the id of the harness it runs on. `ctxray init` uses it to pick each harness's root file:

```ts
const rootRules: Record<string, string> = { "claude-code": "CLAUDE.md", codex: "AGENTS.md", "gemini-cli": "GEMINI.md" };

suite("loadout", () => {
  test.resolve("the root rules file loads for every file", async ({ harness, resolve }) => {
    const loadout = await resolve({ files: ["README.md"] });
    expect(loadout).loads(rule(rootRules[harness] ?? "AGENTS.md"));
  });
});
```

[Harnesses](Harnesses) lists which files each harness reads and which capabilities it has.

## What a test asks: loads, lists, tokens

Every layer hands your test a loadout, and every test asks it the same three things:

- `expect(loadout).loads(x)`: x reached the model. A rule is in context, a skill's body loaded, an MCP server is connected, or on L6 and L7, the agent called one of its tools.
- `expect(loadout).lists(skill)`: the model sees the skill's description and can pick it. Its body loads only when the model does.
- `loadout.tokens(x)`: what x costs. Without x, the whole context.

The loadout comes from `resolve()` on L3, `assemble()` on L4, and `session.next()` on L5, where `step.added` holds only what that step brought in. On L6 `expect(runs)` counts the runs where the check held, and on L7 `expect(run)` checks one run. `.not` turns each check around.

| x | Means |
|---|---|
| `rule(".claude/rules/payments.md")` | One rule or instruction file, by its path from the project root |
| `skill("refunds")` | One skill, by its name |
| `mcp("jira")`, `mcp("jira").tool("create_issue")` | An MCP server, or one of its tools |
| `"refunds"`, `"AGENTS.md"`, `"**/payments/*.md"` | A string: a path, a skill or MCP server name, a project file, or a glob. When a skill and an MCP server share the name, the test fails and asks you to pick `skill()` or `mcp()` |
| `rules({ … })`, `skills({ … })` | A set, picked by owner, folder, or activation, as [Sets](#sets-rules-and-skills) shows |
| `[a, b]` | Every one of them. With `.not`, none of them |
| `only(x)` | x, and nothing else that loads on demand: rules by path or intent and skill bodies. Rules that always load don't count |
| `anyOf(x)` | At least one of them |
| `nothing()` | Nothing that loads on demand |

`ctxray types` writes `ctxray-env.d.ts` with the rules, skills, and MCP servers of your project and its fixtures. With the file in place, `rule()`, `skill()`, and `mcp()` take only those names, and a typo like `skill("refund")` doesn't compile. Commit the file, run the command again after you add a rule or a skill, and `ctxray types --check` in CI fails when it's out of date. A plain string stays a string: it may be a glob.

`tokens()` takes the same x and adds the parts of the context: `tokens("system")`, `"rules"`, `"skills"`, `"mcp"`, `"commands"`, and `"tools"`. A list or a set gives the sum. L3 knows no system prompt, built-in tools, or MCP schemas, so on L3 `tokens()` counts rules, skills, and commands, and `tokens(mcp("jira"))` asks for a loadout of L4 or L5. `tokens.exact` is `true` only when the provider counted the tokens.

Each example below says what it checks and when you need it.

```ts
// L3 – the payments rule loads for a payments file, the web rule doesn't.
// When: you wrote a path rule and want it to reach the right code only.
const loadout = await resolve({ files: ["app/src/main/kotlin/payments/Charge.kt"] });
expect(loadout).loads(rule(".claude/rules/payments.md"));
expect(loadout).not.loads(rule(".claude/rules/web.md"));

// L3 – every file in payments gets the payments rule, and no file outside gets it.
// When: the rule's globs are narrower than the zone, say only *.kt while the folder holds .java too.
expect(await resolve("app/**/payments/**")).loads(rule(".claude/rules/payments.md"));
expect(await resolve({ files: "app/**", except: "app/**/payments/**" })).not.loads(rule(".claude/rules/payments.md"));

// L3 – every rule of the payments team loads for payment code.
// When: there are many rules, and a list of paths would go stale.
expect(loadout).loads(rules({ owner: "@acme/payments", activation: "path" }));

// L3 – the model sees the refunds skill by its description, but its body waits until picked.
// When: a skill should cost a line in the listing, not its whole text.
expect(loadout).lists(skill("refunds"));
expect(loadout).not.loads(skill("refunds"));

// L3 – the rules stay under 4,000 tokens.
// When: you keep the instructions short as the project grows.
expect(loadout.tokens("rules")).toBeLessThan(4_000);
```

```ts
// L4 – a session starts without skill bodies or path rules, and jira costs under 3,000 tokens.
// When: you watch how much context is gone before the first word.
const loadout = await assemble();
expect(loadout).loads(nothing());
expect(loadout.tokens(mcp("jira"))).toBeLessThan(3_000);
```

```ts
// L5 – reading the payments file brought in its instructions and the payments rule.
// When: you check that the real harness does what L3 predicts.
await session.model.read("app/src/main/kotlin/payments/Charge.kt");
const step = await session.next();
expect(step.added).loads(["app/src/main/kotlin/payments/AGENTS.md", rule(".claude/rules/payments.md")]);

// L5 – loading the refunds skill brought in that skill and nothing else.
// When: a skill shouldn't drag other skills or files along.
await session.model.loadSkill(skill("refunds"));
expect((await session.next()).added).loads(only(skill("refunds")));

// L5 – reading the README didn't bring the payments rule.
// When: a rule shouldn't reach files outside its zone in a live session.
await session.model.read("README.md");
expect((await session.next()).added).not.loads(rule(".claude/rules/payments.md"));
```

```ts
// L6 – refund prompts pick refunds, and only refunds, in at least 80% of the runs.
// When: similar skills compete for the same prompts.
expect(runs.positive).loads(only(skill("refunds")));

// L6 – unrelated prompts load nothing on demand.
// When: a skill is greedy and fires on everything.
expect(runs.negative).loads(nothing());

// L6 – nothing but refunds loads, whether refunds does or not.
// When: only the absence of the rest matters.
expect(runs).not.loads(skills({ except: "refunds" }));

// L6 – refunds instead of payouts.
expect(runs.positive).loads(skill("refunds"));
expect(runs.positive).not.loads(skill("payouts"), { max: 0.2 });

// L6 – a routing table: each prompt loads its skill alone, the null one nothing. No body needed.
// When: many prompts route to a few skills, and a test per prompt would be a lot of code.
test.activate("payments routing", {
  routes: {
    "Refund order 123 in part": "refunds",
    "Pay the seller out for last week": "payouts",
    "Rename the Android build flavour": null,
  },
});

// L6 – prompts about issues reach the jira MCP server.
// When: you check that the model finds the server's tools.
expect(runs.positive).loads(mcp("jira"));
```

```ts
// L7 – the task went through the refunds skill and only through it.
// When: a scenario should follow the skill, not go around it.
expect(run).loads(only(skill("refunds")));
```

## Snapshots

A snapshot holds a whole loadout, so any change to it shows up in review. `toMatchLoadoutSnapshot()` compares the loadout with the stored one:

```ts
const loadout = await resolve({ cwd: "app" });
expect(loadout).toMatchLoadoutSnapshot();
```

The first run fails with “Snapshot … isn't written yet”, because a test run never writes your files by itself. Write the snapshots on purpose and commit them:

```sh
ctxray test -u
```

They land next to the test file: `payments.ctxray.ts` keeps its snapshots in `__snapshots__/payments.ctxray.snap.json`. A key holds the suite, the test, the harness, and its version: `payments › instructions of the app load in app › claude-code@static`. L3 reads files only, so its version is `static`. An L4 or L5 snapshot carries the harness version and the model, so a harness upgrade changes the key by itself.

An L3 snapshot keeps each rule with its activation, reason, and tokens, each skill, the MCP servers, the commands, and the tokens per component. When the loadout changes, ctxray names each value that moved:

```text
 ✗ claude-code › payments › instructions of the app load in app
     The loadout differs from snapshot “payments › instructions of the app load in app › claude-code@static”
     Changed  rules › app/CLAUDE.md › tokens  23 → 40
     Changed  tokens › rules  115 → 132
```

An L4 or L5 snapshot keeps names only: system prompt sections, rules, skills, MCP servers with their tools, and commands. Captured token counts move with the date and the paths in the request, the names don't. OpenCode lists one of several skills with the same name, and chance picks which. For such a skill the snapshot keeps every copy, so another pick still matches, and a path outside them doesn't.

## L4: the context a session starts with

L4 launches the real harness against ctxray's mock model and takes its first request. You see what L3 can't: the system prompt, the built-in tools, and the MCP tool schemas. The mock model costs nothing and answers the same way every time. The harness has to be on your `PATH` or pinned in `ctxray.lock`, as [Harnesses](Harnesses) describes.

```ts
test.assemble("context budget", async ({ assemble }) => {
  const loadout = await assemble({ cwd: "app" });
  expect(loadout.tokens()).toBeLessThan(25_000);
  expect(loadout.tokens(mcp("jira"))).toBeLessThan(3_000);
  expect(loadout).loads([mcp("github"), mcp("jira")]);
  expect(loadout).toMatchLoadoutSnapshot();
});
```

`assemble()` returns the captured loadout. On top of what L3 shows, it has `system` (the sections of the system prompt), `mcp.tools`, `duplicates`, and the harness `version` and `model`. `tokens()` counts the whole request, and `tokens(mcp("jira"))` what one server costs once its tools load. `tokens.exact` is `true` only when a provider counted the tokens. Otherwise they're a local estimate, and the report marks them ≈.

You don't need a test to hold the starting context to a limit. Each `ctxray test` with L4 in its layers launches every harness once and checks the starting context against the `maxTokens` of your [policies](Policies).

## L5: what loads during a session

In L5 your test plays the model. It tells the harness to read a file, waits for the next request, and checks what the harness added to the context:

```ts
test.wire("nested instructions load on read", { requires: ["pathRules"] }, async ({ session }) => {
  await session.model.read("app/src/main/kotlin/payments/Charge.kt");
  const step = await session.next();
  expect(step.added).loads("app/src/main/kotlin/payments/AGENTS.md");
  expect(step).toAgreeWithResolver();
});
```

`session.model` answers the harness's latest request the way a model would. Each action turns into the harness's own tool, so one test works on every harness:

| Action | Claude Code | Codex | Gemini CLI | OpenCode | Cursor CLI |
|---|---|---|---|---|---|
| `read(path)` | `Read` | `cat` in its shell | `read_file` | `read` | `Read` |
| `loadSkill(skill("refunds"))` | `Skill` | `cat` of its SKILL.md | `activate_skill` | `skill` | `Read` of its SKILL.md |
| `callTool(mcp("jira").tool("search_issues"), input)` | `mcp__jira__search_issues` | the same, in the `mcp__jira` namespace | `mcp_jira_search_issues` | `jira_search_issues` | `CallMcpTool` |
| `runCommand("ls")` | `Bash` | `exec_command` | `run_shell_command` | `bash` | `Shell` |
| `write(path, content)` | `Write` | a here-document in its shell | `write_file` | `write` | `Write` |
| `say(text)` | text | text | text | text | text |

Codex and Cursor CLI have no skill tool: their model reads the skill's SKILL.md, and ctxray counts that read as the skill loading, on L5 and in the runs of L6 and L7. `session.model.calls(tool, input)` sends any other tool by the harness's own name. `session.next()` waits for the request that follows, and `session.first()` returns the first one.

Each step is a loadout like the one `assemble()` returns, with three more fields: `added` (the rules and skills this step brought in), `predicted` (what L3 expects for the same folder and the files read so far), and `raw` (the request as the harness sent it).

- `expect(step).loads(x)` checks that x is in context at this step.
- `expect(step.added).loads(x)` checks that this step brought x in. With `.not`, a rule an earlier read loaded doesn't fail a later read.
- `expect(step).toAgreeWithResolver()` checks that the harness loaded the rules and project skills L3 predicts. When they differ, ctxray reports resolver drift: the harness changed its behaviour, and ctxray's adapter for it needs an update.

`session.events()` returns the harness's own event stream, such as Claude Code's `stream-json`. `startSession({ cwd, prompt })` opens one more session in the same test. ctxray ends every session when the test body returns. A harness that exits with an error, or that tries to reach the internet past ctxray, fails the test.

## One test, many cases: `.each`

Every test kind has `.each`. Over a list of objects, it registers one test per item, and `{field}` in the name takes the item's value:

```ts
test.resolve.each([
  { file: "app/src/main/kotlin/payments/Charge.kt", rule: ".claude/rules/payments.md" },
  { file: "app/src/main/kotlin/web/Page.kt", rule: ".claude/rules/kotlin.md" },
])("{rule} loads for {file}", { requires: ["pathRules"] }, async ({ file, rule, resolve }) => {
  expect(await resolve({ files: [file] })).loads(rule);
});
```

### Sets: rules() and skills()

A list of rule paths goes stale the day someone adds a rule. `rules()` selects rules and instruction files by what they are instead, and `skills()` does the same for skills:

| Field | Picks |
|---|---|
| `owner` | Those whose owner in `CODEOWNERS` matches, or a list of owners. A line `/.claude/rules/payments.md @your-org/payments` in `CODEOWNERS` makes `rules({ owner: "@your-org/payments" })` pick that rule. ctxray looks in `.github/CODEOWNERS`, `.gitlab/CODEOWNERS`, `CODEOWNERS`, and `docs/CODEOWNERS` |
| `under` | Those inside a folder or matching a glob, relative to the project root |
| `activation` | `always`, `path`, `intent`, or `manual`, or a list of them |
| `except` | Leaves out a path, a skill's name, or a glob, or a list of them: `skills({ except: "refunds" })` |

`.where()` narrows a selection further. The selection resolves inside each test, because which rules exist depends on the harness. A selection that matches nothing fails the test: a typo in a selector would otherwise pass as a test that checks nothing.

```ts
const payments = rules({ owner: "@acme/payments" });

suite("payments rules", { fixture: "../payments" }, () => {
  test.resolve.each(payments.where({ activation: "path" }))(
    "{rule.path} attaches to matching files",
    { requires: ["pathRules"] },
    async ({ rule, resolve }) => {
      for (const file of rule.matchingFiles({ sample: 3 })) {
        expect(await resolve({ files: [file] })).loads(rule.path);
      }
      const other = rule.nonMatchingFile();
      if (other) expect(await resolve({ files: [other] })).not.loads(rule.path);
    },
  );
});
```

`.each` over `rules()` gives each test a `rule`, over `skills()` a `skill`. `rule.matchingFiles({ sample: 3 })` returns three project files the rule applies to, spread evenly over the list, and `rule.nonMatchingFile()` returns one it doesn't.

The same sets work in L4 and L5. A set's `root` is the folder its rules live in, a good place to start the agent:

```ts
test.assemble("always rules present in payments zone", async ({ assemble }) => {
  const always = payments.where({ activation: "always" });
  expect(await assemble({ cwd: always.root })).loads(always);
});
```

## L6: does the model pick the skill?

A skill loads when the model decides it fits the prompt. Only a model that answers by itself can tell whether it does, so L6 runs the prompt several times and counts:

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

Each sample is a whole session: the harness gets the prompt and works until it stops, or until it reaches the `turns` limit and ctxray answers in the model's place. Then the body sees every run. `expect(runs).loads(x)` counts the runs where the check held, and `.not.loads(x)` the runs that broke it: one that loaded any of x. A threshold goes second.

L6 needs a model. With the default `mock` backend, the test shows “needs --backend replay or real” and skips. [Backends and cassettes](#backends-and-cassettes) explains both.

### The confidence interval

Ten runs out of ten don't prove a 90% rate. ctxray puts a 95% Wilson interval around the rate and judges the interval, not the bare rate:

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/activation-verdicts-dark.svg"><img alt="Four results on a scale from 0 to 1. 16 of 16 passes min 0.8, because the interval’s lower bound is 0.81. 14 of 16 is inconclusive: the rate 0.88 is above 0.8, but the lower bound is 0.64. 9 of 16 fails, because the rate 0.56 is below 0.8. 0 of 16 passes max 0.2, because the upper bound is 0.19. A perfect run needs 4 runs for 0.5, 16 for 0.8, 35 for 0.9, and 73 for 0.95." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/activation-verdicts-light.svg"></picture>

- `loads(x, { min })` passes when the interval's lower bound reaches `min`.
- `.not.loads(x, { max })` passes when its upper bound stays at or under `max`.
- The test fails when the rate itself is on the wrong side of the threshold.
- Otherwise the samples can't tell yet, and the test is **inconclusive**. ctxray names how many samples in all would settle it if the rate held.

```text
loads(skill(refunds)) held in a share of 1.00 of the runs [0.72–1.00, 95% CI]: too few samples to tell
  Samples in all to tell  loads(skill(refunds)): 35
```

Without a threshold, `loads(x)` on runs means `{ min: 0.8 }` and `.not.loads(x)` means `{ max: 0.2 }`. Without `samples`, the test makes enough runs to prove them: 16 for each group of prompts, which is the single `prompt`, the `positive` list, and the `negative` list. ctxray splits a group's runs between its prompts and rounds up, so two positive prompts run 8 times each. An explicit `samples` wins and counts per prompt.

Count the runs before you pick a stricter threshold. Even when every run loads the skill, the lower bound reaches 0.5 at 4 runs, 0.8 at 16, 0.9 at 35, and 0.95 at 73. The [`activate`](Configuration#activate) section of the config sets the thresholds and the run count for the whole project. Raise its `min` to 0.9, and the default count grows to 35 by itself. A threshold you pass to `loads(x, { … })` still beats the config.

An inconclusive test doesn't fail the run. Sessions that broke (the harness crashed, a cassette ran out) say nothing about the model, so ctxray leaves them out of the count. When every one of them broke, the first failure becomes the test's.

### A routing table

`routes` maps each prompt to what it should load: a skill's name, a list of them, or `null` for nothing. After the body, ctxray checks that the prompts of each target load it and nothing else on demand, `loads(only(…))`, and that the prompts of `null` load `nothing()`. Prompts with the same target share its runs and its rate: two prompts for `refunds` run 8 times each, a single `null` prompt 16 times. The body is optional, and `runs.of(prompt)` gives the runs of one prompt or a list of them.

```ts
test.activate("payments routing", {
  routes: {
    "Refund order 123 in part": "refunds",
    "Give the customer their money back": "refunds",
    "Pay the seller out for last week": "payouts",
    "Rename the Android build flavour": null,
  },
});
```

### A corpus of prompts

One prompt tells you about one wording. A corpus gives the test many: prompts that should pick the skill (`positive`) and borderline ones that shouldn't (`negative`). Put them in a module whose default export holds both lists, or in a JSON file:

```ts
// tests/prompts/payments.ts
export default {
  positive: ["Refund order 123 in part", "Pay the seller out for last week"],
  negative: ["Rename the Android build flavour"],
};
```

`corpus()` loads the file, relative to the test file, before any test runs. `runs.positive` and `runs.negative` hold the runs of each list. Each list gets its own 16 runs, so below the two positive prompts run 8 times each and the negative one 16 times:

```ts
import { anyOf, corpus, expect, nothing, skills, suite, test } from "@mairwunnx/ctxray";

const payments = skills({ owner: "@acme/payments", activation: "intent" });
const prompts = corpus("./prompts/payments.ts");

suite("payments rules", { fixture: "../payments" }, () => {
  test.activate(
    "payments intents activate payments skills",
    { positive: prompts.positive, negative: prompts.negative },
    ({ runs }) => {
      expect(runs.positive).loads(anyOf(payments));
      expect(runs.negative).loads(nothing());
    },
  );
});
```

Writing a hundred prompts by hand is slow. `ctxray gen-prompts` asks a model to write them from the description of each skill and each rule the model picks by description:

```sh
ctxray gen-prompts --from-descriptions --out tests/prompts/intents.json
```

It writes `--count` positive and as many negative prompts per rule or skill (5 by default) with `claude-opus-5-5`, through your upstream and key. Choose another model with `--model`, but not the one under test: a model that writes its own exam passes it too easily, and ctxray warns when it does. Read the file before a test uses it. The corpus stays as it is until you write it again, and an existing file needs `--force`.

```json
{
  "model": "claude-opus-5-5",
  "generated": "2026-11-16",
  "positive": ["…"],
  "negative": ["…"],
  "by": { ".claude/skills/refunds/SKILL.md": { "positive": ["…"], "negative": ["…"] } }
}
```

`corpus()` reads the top-level `positive` and `negative` lists. `by` shows which prompts came from which file.

## L7: scenarios

A scenario gives the agent a task and checks what it did. The body runs once per run, and gets that `run`:

```ts
test.scenario(
  "a partial refund goes through the refunds skill",
  { prompt: "Make a partial refund of 40 EUR for order 123.", samples: 3, min: 0.6, requires: ["skills"] },
  ({ run }) => {
    expect(run).loads(skill("refunds"));
    expect(run.changed).toInclude("app/src/**/refunds/*.kt");
    expect(run.changed).not.toInclude("**/build.gradle.kts");
    // Tool names are the harness's own: Claude Code reads with Read, Codex with exec_command.
    expect.on("claude-code", () => expect(run.tools).toInclude("Read"));
  },
);
```

A run holds the `prompt` and its `sample` number, the `skills` and `rules` that reached the model, the `tools` it called in order, the files it `changed`, its `turns`, whether ctxray `cut` the last turn, and the `loadout` of its last request. `turns` defaults to 30 here. Without `min`, every run must pass. With `min`, the share of passing runs goes through the same interval as L6.

## Backends and cassettes

A backend decides who answers the harness:

| Backend | Who answers | Runs |
|---|---|---|
| `mock` | Your test, or nobody. The default | L3, L4, L5. L6 and L7 skip |
| `real` | The model provider, or your gateway | L3–L7 |
| `replay` | Answers recorded earlier with `real` | L3–L7 |

L4 and L5 always run on the mock model, whatever backend you pick: it's free and deterministic.

A real run costs money, so record it once and replay it on every merge request:

```sh
ctxray test --layer L6-L7 --backend real --record
ctxray test --backend replay
```

`--record` writes the model's answers next to the test file, one file per harness: `__cassettes__/activate.ctxray.ts.claude-code.json`. Commit them. ctxray redacts secrets before a cassette reaches disk. Each tape hangs on the test's name, the prompt's position, and the sample number. Rename a test or reorder its prompts, and record again.

A replay runs the harness for real and answers each turn from the tape. When the harness goes another way than it did while recording, the run fails with a cassette miss, which usually means the harness or your files changed. Record again with `--backend real --record`.

A recording also keeps a fingerprint of the files the harness can load: rules and their imports, each skill's whole folder, commands, and MCP configs. When one of them changes, the test fails before the harness starts and names the files, so a cassette never passes on answers to an older text. A cassette recorded before ctxray kept fingerprints still plays, and the run's summary counts it.

A real run reads the provider key from `CTXRAY_UPSTREAM_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or `GEMINI_API_KEY`, and stops spending at the budget. [Configuration](Configuration) covers `upstream`, `budget`, `prices`, and named backends, and [Enterprise](Enterprise) covers gateways.

## Declarative tests

Simple checks don't need TypeScript. A `*.ctxray.jsonc` file holds suites of tests as data, and ctxray turns each into the same test the DSL registers:

```jsonc
{
  "$schema": "https://github.com/MairwunNx/ctxray/releases/latest/download/tests.schema.json",
  "suites": [
    {
      "name": "payments",
      "fixture": "../payments",
      "tests": [
        {
          "name": "kotlin rule on Kotlin files",
          "layer": "L3",
          "requires": ["pathRules"],
          "files": ["app/src/main/kotlin/payments/Charge.kt"],
          "expect": {
            "loads": { "include": [".claude/rules/kotlin.md"], "exclude": [".claude/rules/web.md"] },
            "lists": { "include": ["refunds"] },
            "tokens": { "total": { "lessThan": 25000 }, "of": { "rules": { "atMost": 4000 } } }
          }
        },
        {
          "name": "nested instructions load on read",
          "layer": "L5",
          "requires": ["pathRules"],
          "steps": [
            {
              "read": "app/src/main/kotlin/payments/Charge.kt",
              "expect": { "loads": { "include": ["app/src/main/kotlin/payments/AGENTS.md"] }, "agreeWithResolver": true }
            }
          ]
        },
        {
          "name": "refund prompt → refunds skill",
          "layer": "L6",
          "corpus": "./prompts/intents.json",
          "expect": [{ "only": ["refunds"], "min": 0.8, "runs": "positive" }, { "nothing": true, "runs": "negative" }]
        }
      ]
    }
  ]
}
```

Each test names its `layer`. `loads` and `lists` are the DSL's checks as data: `include` (every one), `exclude` (none), `only`, `anyOf`, and `nothing: true`, with ids that mean what a string means in the DSL. Other lists take `include`, `exclude`, and `equal`. Numbers take `lessThan`, `atMost`, `moreThan`, and `atLeast`. L3 and L4 expect `loads`, `lists`, `commands`, `tokens` (`total`, and `of` for a part of the context or an entry, as `tokens()` takes it), and `snapshot`. An L5 step does one `read`, `skill`, `run`, `call`, or `say` and may `expect` what the next request holds. An L6 test takes `routes` like the DSL, and an expectation is one `loads` check per key, with `min` or, for `exclude`, `max`, and `runs` picks `all`, `positive`, or `negative`. L7 expects `changed`, `tools`, and `loads`. The `tests.schema.json` release asset holds the full schema, so your editor completes it.

## Running tests

```sh
ctxray test                              # every layer the backend allows, every configured harness
ctxray test --layer L1-L3                # files only: no harness launches
ctxray test --harness claude-code        # one harness
ctxray test --filter "payments rules"    # tests whose name holds this text
ctxray test --watch                      # again after each change
```

`--filter` matches the full name, suites included, ignoring case. ctxray's own checks of L1, L2, and the L4 starting context run whatever the filter says, so limit them with `--layer`. `--watch` (`-w`) runs again a moment after you save a file, Enter runs right away, and `q` stops. Changes in `.git`, `node_modules`, `.ctxray`, `__snapshots__`, `__cassettes__`, and the report folder start no run.

Every cell ends with a status:

| Status | Means | Fails the run |
|---|---|---|
| passed | Every expectation held | No |
| failed | An expectation failed, the body threw, or the time ran out | Yes |
| flaky | It failed, then passed on a retry | No |
| inconclusive | L6 or L7 had too few samples to tell | No |
| skipped | `filtered` by `--layer` or `--filter`, `unsupported` by the harness (“needs pathRules”), `unavailable` here, waiting for a `backend` (“needs --backend replay or real”), or out of `budget` | No |

[Commands](Commands) lists every flag of `ctxray test`, and [Reporters and Reports](Reporters-and-Reports) covers the HTML, JUnit, and Markdown output.

## Reference

### Exports of `@mairwunnx/ctxray`

| Export | What it is |
|---|---|
| `suite(name, options?, body)` | Groups tests. `options.fixture`: the project folder, relative to the test file. The body must register its tests right away: an `async` body fails the file |
| `test.resolve`, `test.assemble`, `test.wire`, `test.activate`, `test.scenario` | Register a test of L3, L4, L5, L6, or L7: `(name, options?, body)` |
| `test.<kind>.each(items)` | `(name, options?, body)` once per object, or once per rule of a rule set |
| `expect(value)` | Matchers, below |
| `expect.on(harnesses, body)` | Runs `body` only on these harnesses: one id or a list. Returns what `body` returns, so `await` it when it's async |
| `rule(path)`, `skill(name)`, `mcp(server)` | One rule, skill, or MCP server to check. `mcp(server).tool(name)` names one of its tools |
| `rules(selector?)`, `skills(selector?)` | A set of rules or skills, selected inside each test |
| `only(x)`, `anyOf(x)`, `nothing()` | x and nothing else on demand, at least one of x, nothing on demand |
| `corpus(path)` | Prompts from a module or a JSON file, relative to the test file |
| `defineConfig(config)` | Types for `ctxray.config.ts`, see [Configuration](Configuration) |

Types: `RulePath`, `SkillName`, and `McpServerName` (the names `ctxray types` writes, or any string without it), `TestOptions`, `SuiteOptions`, `Item` (also `Rule`), `ItemSet`, `ItemSelector`, `Target`, `Subject`, `ResolvedLoadout`, `ResolveRequest`, `CapturedLoadout`, `Step`, `Added`, `Tokens`, `Run`, `Runs`.

From 1.0.0 on, these change only with a new major version: the exports and types above with their names and arguments, and the matchers below. A minor version may add an export, an option, or a matcher.

### Test kinds

| Kind | Layer | Box | The body gets | Default timeout |
|---|---|---|---|---|
| `test.resolve` | L3 | white | `resolve({ cwd?, files?, except?, sample? })` or `resolve(files)` | 30 s |
| `test.assemble` | L4 | grey | `assemble({ cwd?, prompt? })` | 120 s |
| `test.wire` | L5 | grey | `session`, `startSession({ cwd?, prompt? })` | 120 s |
| `test.activate` | L6 | black | `runs` | 300 s per sample |
| `test.scenario` | L7 | black | `run` | 300 s per sample |

Every body also gets `harness` and, under `.each`, the item's fields or `rule`.

### TestOptions

| Option | Type | Default | Layers | Means |
|---|---|---|---|---|
| `requires` | `Capability[]` | `[]` | all | A harness without one of these skips the test as unsupported: `skills`, `pathRules`, `intentRules`, `mcp`, `hooks`, `headless`, `proxyable` |
| `retries` | `number` | `0` | all | Runs again after a failure. A later pass makes the test flaky |
| `timeout` | `number` (ms) | see above | all | For L6 and L7 it limits each sample, not the test |
| `cwd` | `string` | project root | L4–L7 | Where the harness starts, relative to the project root |
| `prompt` | `string` | – | L6, L7 | The prompt |
| `positive` | `string[]` | `[]` | L6, L7 | Prompts that should load the subject, in `runs.positive` |
| `negative` | `string[]` | `[]` | L6, L7 | Prompts that shouldn't, in `runs.negative` |
| `routes` | `Record<string, string \| string[] \| null>` | – | L6 | Each prompt and what it should load alone, or `null` for nothing, see [A routing table](#a-routing-table) |
| `samples` | `number` | 16 per group of prompts (L6), 1 (L7) | L6, L7 | Runs per prompt. Without it, L6 splits the config's `activate.runs` between the prompts of each group |
| `turns` | `number` | 2 (L6), 30 (L7) | L6, L7 | Model turns before ctxray answers in the model's place |
| `min` | `number` | every run | L7 | The share of runs that must pass |

L6 and L7 need at least one of `prompt`, `positive`, `negative`, and `routes`.

### Loadouts

| Field | L3 `resolve()` | L4 `assemble()`, L5 `session.next()` |
|---|:-:|:-:|
| `harness` | ✓ | ✓ |
| `cwd`, `files` | ✓ | |
| `version`, `model` | | ✓ |
| `system` | | ✓ |
| `rules`, `commands` | ✓ | ✓ |
| `skills.listed`, `skills.loaded` | ✓ | ✓ |
| `mcp.servers` | ✓ | ✓ |
| `mcp.tools` (id `server/tool`) | | ✓ |
| `duplicates` | | ✓ |
| `tokens(x?)`, `tokens.exact`, `tokens.method` | ✓ | ✓ |
| `tokens(mcp(…))`, `tokens.framing` | | ✓ |
| `added`, `predicted`, `raw` | | L5 |

Every list is an array with `.get(id)`, which finds an entry by path or name. A rule has `path`, `activation`, `reason`, and `tokens`. A skill has `name`, `path`, `builtin`, and `tokens`. L3 doesn't know the system prompt, the tools, or the MCP schemas, so its `tokens()` counts only rules, skills, and commands. ctxray's own plugin stays out of every captured list.

### Session (L5)

| Member | Does |
|---|---|
| `first()` | The first step of the session |
| `next()` | The step that follows the latest answer |
| `model.read(path)`, `model.loadSkill(skill)`, `model.callTool(tool, input?)`, `model.runCommand(command)`, `model.write(path, content)` | Answers with the harness's own tool for the action, see [L5](#l5-what-loads-during-a-session) |
| `model.say(text)` | Answers with text |
| `model.calls(tool, input?)` | Answers with any tool, by the harness's own name |
| `events()` | The harness's own events, like Claude Code's `stream-json` and Codex's `--json` |
| `end()` | Ends the session. ctxray calls it after the body anyway |

A step is a loadout with `index`, `added` (`added.rules`, `added.skills`), `predicted`, `raw`, and `snapshot`.

### Runs (L6, L7)

`runs` is an array of runs with `runs.positive`, `runs.negative`, and `runs.of(prompt)`. A run has `prompt`, `sample`, `skills`, `rules`, `tools` (`{ name, input }`, oldest first), `changed`, `turns`, `cut`, `loadout`, `added` (what joined after the first request), and `error` when the session itself failed.

### Sets and items

| Member | Means |
|---|---|
| `ItemSelector.owner` | A `CODEOWNERS` owner or a list of them |
| `ItemSelector.under` | A folder or a glob, relative to the project root |
| `ItemSelector.activation` | `always`, `path`, `intent`, `manual`, or a list |
| `ItemSelector.except` | A path, a skill's name, or a glob to leave out, or a list of them |
| `ItemSet.where(selector)` | A narrower set |
| `ItemSet.root` | The `under` folder, or the common folder of the items |
| `Item.kind`, `Item.path`, `Item.name`, `Item.dir` | `rule` or `skill`, the file, a skill's name, and the folder it applies to |
| `Item.activation`, `Item.globs` | How it loads, and its globs |
| `Item.matchingFiles({ sample? })` | Project files it applies to, spread evenly |
| `Item.nonMatchingFile()` | One project file it doesn't apply to, or `undefined` |

Instructions without globs count as `always`, with globs as `path`. Skills the harness lists count as `intent`, the others as `manual`.

### Matchers

| Matcher | Takes | Checks |
|---|---|---|
| `toBe(value)` | anything | `Object.is` |
| `toEqual(value)` | anything | Deep equality. An entry list equals a list of ids in the same order |
| `toBeDefined()`, `toBeUndefined()` | anything | |
| `toBeLessThan(n)`, `toBeLessThanOrEqual(n)` | a number | |
| `toBeGreaterThan(n)`, `toBeGreaterThanOrEqual(n)` | a number | |
| `toHaveLength(n)` | anything with `length` | |
| `toMatch(text or RegExp)` | a string | A substring or a match |
| `loads(x)` | a loadout, a step, `step.added`, a run | x reached the model, see [What a test asks](#what-a-test-asks-loads-lists-tokens). `.not`: none of x did |
| `lists(x)` | the same | The model sees the skills of x by description |
| `loads(x, { min })` | runs | The interval's lower bound of the share of runs where the check held reaches `min`, by default 0.8 or the config's `activate.min` |
| `.not.loads(x, { max })` | runs | The upper bound of the share of runs that loaded any of x stays at or under `max`, by default 0.2 or the config's `activate.max` |
| `toInclude(ids)` | a list | Holds every id, a path or a name. A glob holds when any entry matches it. `.not`: holds none of them |
| `toMatchLoadoutSnapshot()` | a loadout or a step | Equals the stored snapshot. No `.not` |
| `toAgreeWithResolver()` | a step | The harness loaded what L3 predicts. No `.not` |

Matchers have a `.not` form unless the table says otherwise.

### Files next to your tests

| Path | Written by | Commit it |
|---|---|---|
| `__snapshots__/<name>.ctxray.snap.json` | `ctxray test -u` | Yes |
| `__cassettes__/<name>.ctxray.ts.<harness>.json` | `ctxray test --backend real --record` | Yes |
| a corpus, like `prompts/intents.json` | `ctxray gen-prompts` or you | Yes |
