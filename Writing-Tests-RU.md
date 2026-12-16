[English version](Writing-Tests)

Тест ctxray описывает, что должно быть в контексте вашего агента, и проверяет это на каждом ИИ-харнессе, с которым вы работаете. Вы пишете его один раз, а ctxray запускает его на Claude Code, Codex и остальных: по ячейке на харнесс. Эта страница начинает с проверки одного правила и доводит её до теста, который задаёт настоящей модели сотню промптов. В [справочнике](#справочник) в конце собраны все функции, опции и матчеры.

Каждый вид теста проверяет свой слой [Loadout Stack](The-Loadout-Stack-RU), от белого ящика к чёрному: `test.resolve` — L3, `test.assemble` — L4, `test.wire` — L5, `test.activate` — L6, `test.scenario` — L7. Для L1 Lint и L2 Policy тесты не нужны: ctxray прогоняет их при каждом `ctxray test`, подробности — на странице [Policies](Policies-RU).

## Файлы тестов

ctxray находит в репозитории все файлы `*.ctxray.ts`. Подходят и `.js`, `.mjs`, `.cjs`, `.mts`, `.cts`, а в `*.ctxray.jsonc` (или `.json`) живут [декларативные тесты](#декларативные-тесты). Файлы, которые скрывает `.gitignore`, включая `node_modules`, в прогон не попадают. Если запустить `ctxray test` из подпапки, выполнятся только тесты внутри неё. Конфиг при этом берётся из корня: ctxray ищет его вверх до корня репозитория. `ctxray --cwd path/to/project test` запускает тесты проекта из любой папки.

Файл теста импортирует API из `@mairwunnx/ctxray`:

```ts
import { corpus, expect, mcp, nothing, only, rule, rules, skill, skills, suite, test } from "@mairwunnx/ctxray";
```

Этот модуль файлу отдаёт сам ctxray, поэтому тест работает вообще без `node_modules`. npm-пакет нужен только редактору, ради типов:

```sh
npm install -D @mairwunnx/ctxray
```

Если версия установленного пакета расходится с версией исполняемого файла `ctxray`, прогон об этом скажет: «В node_modules лежит @mairwunnx/ctxray 0.1.0, а тесты запускает этот ctxray, 0.2.0». Тогда редактор сверяет код с API, которого ctxray может и не знать.

`ctxray init` кладёт первый тест в `ctxray/loadout.ctxray.ts`.

## Первый тест: L3

L3 предсказывает, что харнесс загрузит, только по файлам проекта. Он ничего не запускает и отвечает за миллисекунды. Тест ниже взят из фикстур самого ctxray: правила о платежах должны загружаться, когда агент работает с платёжным кодом.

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

`suite` объединяет тесты под общим именем. Его `fixture` указывает проект, на который смотрят тесты, относительно файла теста. Без него тесты смотрят на сам репозиторий, а вложенные `suite` наследуют фикстуру родителя.

`resolve()` принимает папку, в которой стартует агент (`cwd`), и файлы, с которыми он работает (`files`), — обе относительно корня проекта. Строка означает `files`. Список файлов — одно чтение их всех. Глоб — каждый подходящий файл, и каждый проверяется отдельно, поэтому `expect(await resolve("app/**/payments/**")).loads(…)` назовёт файлы, для которых правило не загрузилось. `except` исключает файлы из глоба. По умолчанию проверяется каждый подходящий файл: 70 000 файлов при 360 правилах — около 8 секунд. `sample` проверяет только столько файлов, равномерно по списку. Глоб, под который не подошёл ни один файл, роняет тест. Он возвращает Loadout, который собрал бы харнесс, а `expect(loadout).loads(…)` проверяет, что в нём есть, — об этом [следующий раздел](#что-спрашивает-тест-loads-lists-tokens). В Loadout есть и его списки: `rules`, `skills.listed`, `skills.loaded`, `mcp.servers` и `commands`. В каждом списке запись можно найти по пути или имени: `loadout.rules.get(".claude/rules/payments.md")` вернёт правило с его `activation`, `reason` и `tokens`. Если такого id в списке нет, тест падает и перечисляет, что в списке есть.

У Codex нет правил, которые загружаются по пути, поэтому `requires: ["pathRules"]` пропускает его, а не роняет тест. Запустите слой:

```sh
ctxray test --layer L3
```

```text
 ctxray 0.1.0  ·  2 харнесса  ·  бэкенд: mock

 payments  payments
 └─ L3 resolve   payments rules attach to payment sources
    ├─ claude-code  ✓
    └─ codex        ○ нужно pathRules
```

Когда ожидание не выполняется, ctxray показывает, что ждал и что нашёл:

```text
 ✗ claude-code › demo › web rule loads
     expect(received).loads(".claude/rules/web.md")
     Нет        .claude/rules/web.md
     Получено   CLAUDE.md, AGENTS.md, .claude/rules/style.md, app/CLAUDE.md, app/AGENTS.md, …
```

### Разные харнессы — разные файлы

Харнессы читают разные файлы: Claude Code берёт `CLAUDE.md`, Codex — `AGENTS.md`. `expect.on` оставляет ожидания только для некоторых харнессов:

```ts
test.resolve("instructions of the app load in app", async ({ resolve }) => {
  const loadout = await resolve({ cwd: "app" });
  expect(loadout).loads("app/AGENTS.md");
  expect.on("codex", () => expect(loadout).loads("AGENTS.md"));
  expect.on("claude-code", () => expect(loadout).loads(["CLAUDE.md", "app/CLAUDE.md"]));
});
```

Тело теста получает и `harness` — id харнесса, на котором оно выполняется. `ctxray init` так выбирает корневой файл каждого харнесса:

```ts
const rootRules: Record<string, string> = { "claude-code": "CLAUDE.md", codex: "AGENTS.md", "gemini-cli": "GEMINI.md" };

suite("loadout", () => {
  test.resolve("the root rules file loads for every file", async ({ harness, resolve }) => {
    const loadout = await resolve({ files: ["README.md"] });
    expect(loadout).loads(rule(rootRules[harness] ?? "AGENTS.md"));
  });
});
```

Какие файлы читает каждый харнесс и что он умеет, описано на странице [Harnesses](Harnesses-RU).

## Что спрашивает тест: loads, lists, tokens

Каждый слой отдаёт тесту Loadout, и каждый тест спрашивает у него одно и то же:

- `expect(loadout).loads(x)` — x дошёл до модели: правило в контексте, тело скилла загружено, MCP-сервер подключён, а на L6 и L7 — агент вызвал один из его инструментов.
- `expect(loadout).lists(skill)` — модель видит описание скилла и может его выбрать. Тело загрузится, только когда она это сделает.
- `loadout.tokens(x)` — сколько стоит x. Без x — весь контекст.

Loadout даёт `resolve()` на L3, `assemble()` на L4 и `session.next()` на L5, где в `step.added` лежит только то, что принёс этот шаг. На L6 `expect(runs)` считает прогоны, в которых проверка выполнилась, на L7 `expect(run)` проверяет один прогон. `.not` обращает любую проверку.

| x | Значит |
|---|---|
| `rule(".claude/rules/payments.md")` | Одно правило или файл инструкций, по пути от корня проекта |
| `skill("refunds")` | Один скилл, по имени |
| `mcp("jira")`, `mcp("jira").tool("create_issue")` | MCP-сервер или один из его инструментов |
| `"refunds"`, `"AGENTS.md"`, `"**/payments/*.md"` | Строка: путь, имя скилла или MCP-сервера, файл проекта или глоб. Если имя есть и у скилла, и у MCP-сервера, тест падает и просит выбрать `skill()` или `mcp()` |
| `rules({ … })`, `skills({ … })` | Набор по владельцу, папке или activation, см. [Наборы](#наборы-rules-и-skills) |
| `[a, b]` | Каждый из них. С `.not` — ни один |
| `only(x)` | x и ничего больше из того, что грузится по требованию: правил по пути или намерению и тел скиллов. Правила, которые грузятся всегда, не в счёт |
| `anyOf(x)` | Хотя бы один из них |
| `nothing()` | Ничего из того, что грузится по требованию |

`ctxray types` записывает `ctxray-env.d.ts` с правилами, скиллами и MCP-серверами проекта и его фикстур. С этим файлом `rule()`, `skill()` и `mcp()` принимают только эти имена, и опечатка вроде `skill("refund")` не компилируется. Закоммитьте файл, запускайте команду заново, когда добавляете правило или скилл, а `ctxray types --check` в CI упадёт, если файл устарел. Простая строка остаётся строкой: это может быть глоб.

`tokens()` принимает тот же x и ещё части контекста: `tokens("system")`, `"rules"`, `"skills"`, `"mcp"`, `"commands"` и `"tools"`. Список или набор даёт сумму. L3 не знает системного промпта, встроенных инструментов и схем MCP, поэтому на L3 `tokens()` считает правила, скиллы и команды, а `tokens(mcp("jira"))` просит Loadout из L4 или L5. `tokens.exact` равен `true`, только если токены посчитал провайдер.

Над каждым примером сказано, что он проверяет и когда нужен.

```ts
// L3 — правило оплат грузится для файла оплат, веб-правило — нет.
// Когда: вы написали path-правило и хотите, чтобы оно цепляло только нужный код.
const loadout = await resolve({ files: ["app/src/main/kotlin/payments/Charge.kt"] });
expect(loadout).loads(rule(".claude/rules/payments.md"));
expect(loadout).not.loads(rule(".claude/rules/web.md"));

// L3 — каждый файл в оплатах получает правило оплат, а ни один файл вне оплат — нет.
// Когда: globs правила уже зоны, например только *.kt, а в папке есть и .java.
expect(await resolve("app/**/payments/**")).loads(rule(".claude/rules/payments.md"));
expect(await resolve({ files: "app/**", except: "app/**/payments/**" })).not.loads(rule(".claude/rules/payments.md"));

// L3 — для кода оплат грузятся все правила команды оплат.
// Когда: правил много, и список путей быстро устареет.
expect(loadout).loads(rules({ owner: "@acme/payments", activation: "path" }));

// L3 — модель видит скилл refunds по описанию, а его тело ждёт, пока его выберут.
// Когда: скилл должен стоить строку в списке, а не весь свой текст.
expect(loadout).lists(skill("refunds"));
expect(loadout).not.loads(skill("refunds"));

// L3 — правила укладываются в 4000 токенов.
// Когда: вы держите инструкции короткими, пока проект растёт.
expect(loadout.tokens("rules")).toBeLessThan(4_000);
```

```ts
// L4 — сессия стартует без тел скиллов и path-правил, а jira стоит меньше 3000 токенов.
// Когда: следите, сколько контекста съедено до первого слова.
const loadout = await assemble();
expect(loadout).loads(nothing());
expect(loadout.tokens(mcp("jira"))).toBeLessThan(3_000);
```

```ts
// L5 — чтение файла оплат принесло его инструкции и правило оплат.
// Когда: проверить, что настоящий харнесс делает то, что предсказал L3.
await session.model.read("app/src/main/kotlin/payments/Charge.kt");
const step = await session.next();
expect(step.added).loads(["app/src/main/kotlin/payments/AGENTS.md", rule(".claude/rules/payments.md")]);

// L5 — загрузка скилла refunds принесла этот скилл и ничего больше.
// Когда: скилл не должен тащить за собой другие скиллы и файлы.
await session.model.loadSkill(skill("refunds"));
expect((await session.next()).added).loads(only(skill("refunds")));

// L5 — чтение README не принесло правило оплат.
// Когда: правило не должно цеплять посторонние файлы в живой сессии.
await session.model.read("README.md");
expect((await session.next()).added).not.loads(rule(".claude/rules/payments.md"));
```

```ts
// L6 — на запросы о возвратах модель берёт refunds, и только его, минимум в 80 % прогонов.
// Когда: похожие скиллы конкурируют за одни и те же запросы.
expect(runs.positive).loads(only(skill("refunds")));

// L6 — на посторонние запросы не грузится ничего по требованию.
// Когда: скилл жадный и срабатывает на всё подряд.
expect(runs.negative).loads(nothing());

// L6 — кроме refunds, ничего не грузится, а сам refunds — не обязательно.
// Когда: важно только отсутствие лишнего.
expect(runs).not.loads(skills({ except: "refunds" }));

// L6 — refunds вместо payouts.
expect(runs.positive).loads(skill("refunds"));
expect(runs.positive).not.loads(skill("payouts"), { max: 0.2 });

// L6 — таблица маршрутов: каждый промпт грузит свой скилл, и только его, а null — ничего. Тело не нужно.
// Когда: много промптов ведут к нескольким скиллам, и тест на каждый промпт — это много кода.
test.activate("payments routing", {
  routes: {
    "Refund order 123 in part": "refunds",
    "Pay the seller out for last week": "payouts",
    "Rename the Android build flavour": null,
  },
});

// L6 — на запросы о задачах агент обращается к MCP-серверу jira.
// Когда: проверить, что модель находит инструменты сервера.
expect(runs.positive).loads(mcp("jira"));
```

```ts
// L7 — задача прошла через скилл refunds, и только через него.
// Когда: сценарий должен идти по задуманному скиллу, а не в обход.
expect(run).loads(only(skill("refunds")));
```

## Снапшоты

Снапшот хранит весь Loadout целиком, поэтому любое его изменение видно на ревью. `toMatchLoadoutSnapshot()` сравнивает Loadout с сохранённым:

```ts
const loadout = await resolve({ cwd: "app" });
expect(loadout).toMatchLoadoutSnapshot();
```

Первый прогон падает с «Снапшот … ещё не записан»: сам по себе тест ваши файлы не пишет. Запишите снапшоты явно и закоммитьте их:

```sh
ctxray test -u
```

Они ложатся рядом с файлом теста: снапшоты `payments.ctxray.ts` хранятся в `__snapshots__/payments.ctxray.snap.json`. Ключ состоит из `suite`, теста, харнесса и его версии: `payments › instructions of the app load in app › claude-code@static`. L3 только читает файлы, поэтому его версия — `static`. В снапшоте L4 или L5 стоят версия харнесса и модель, так что обновление харнесса само меняет ключ.

Снапшот L3 хранит каждое правило с его activation, reason и токенами, каждый скилл, MCP-серверы, команды и токены по компонентам. Если Loadout изменился, ctxray называет каждое значение, которое сдвинулось:

```text
 ✗ claude-code › payments › instructions of the app load in app
     Loadout расходится со снапшотом «payments › instructions of the app load in app › claude-code@static»
     Изменилось  rules › app/CLAUDE.md › tokens  23 → 40
     Изменилось  tokens › rules  115 → 132
```

Снапшот L4 или L5 хранит только имена: секции системного промпта, правила, скиллы, MCP-серверы с их инструментами и команды. Токены в захваченном запросе меняются вместе с датой и путями, а имена — нет. Из нескольких скиллов с одним именем OpenCode показывает один, и какой — решает случай. Для такого скилла снапшот хранит все копии: другой выбор с ним совпадает, а путь вне их — нет.

## L4: контекст на старте сессии

L4 запускает настоящий харнесс против mock-модели ctxray и берёт его первый запрос. Так видно то, чего не знает L3: системный промпт, встроенные инструменты и схемы инструментов MCP. Mock-модель ничего не стоит и всегда отвечает одинаково. Харнесс должен лежать в `PATH` или быть закреплён в `ctxray.lock`, как описано на странице [Harnesses](Harnesses-RU).

```ts
test.assemble("context budget", async ({ assemble }) => {
  const loadout = await assemble({ cwd: "app" });
  expect(loadout.tokens()).toBeLessThan(25_000);
  expect(loadout.tokens(mcp("jira"))).toBeLessThan(3_000);
  expect(loadout).loads([mcp("github"), mcp("jira")]);
  expect(loadout).toMatchLoadoutSnapshot();
});
```

`assemble()` возвращает захваченный Loadout. Помимо того, что показывает L3, в нём есть `system` (секции системного промпта), `mcp.tools`, `duplicates`, `version` и `model` харнесса. `tokens()` считает весь запрос, а `tokens(mcp("jira"))` — во что обходится один сервер, когда загружаются его инструменты. `tokens.exact` равен `true`, только если токены посчитал провайдер. Иначе это локальная оценка, и отчёт помечает её знаком ≈.

Чтобы удержать стартовый контекст в лимите, тест не нужен. Каждый `ctxray test`, в слоях которого есть L4, один раз запускает каждый харнесс и сверяет стартовый контекст с `maxTokens` ваших [политик](Policies-RU).

## L5: что загружается по ходу сессии

В L5 ваш тест играет роль модели. Он велит харнессу прочитать файл, ждёт следующий запрос и проверяет, что харнесс добавил в контекст:

```ts
test.wire("nested instructions load on read", { requires: ["pathRules"] }, async ({ session }) => {
  await session.model.read("app/src/main/kotlin/payments/Charge.kt");
  const step = await session.next();
  expect(step.added).loads("app/src/main/kotlin/payments/AGENTS.md");
  expect(step).toAgreeWithResolver();
});
```

`session.model` отвечает на последний запрос харнесса так, как ответила бы модель. Каждое действие превращается в собственный инструмент харнесса, поэтому один тест работает на любом из них:

| Действие | Claude Code | Codex | Gemini CLI | OpenCode | Cursor CLI |
|---|---|---|---|---|---|
| `read(path)` | `Read` | `cat` в его shell | `read_file` | `read` | `Read` |
| `loadSkill(skill("refunds"))` | `Skill` | `cat` его SKILL.md | `activate_skill` | `skill` | `Read` его SKILL.md |
| `callTool(mcp("jira").tool("search_issues"), input)` | `mcp__jira__search_issues` | то же в пространстве `mcp__jira` | `mcp_jira_search_issues` | `jira_search_issues` | `CallMcpTool` |
| `runCommand("ls")` | `Bash` | `exec_command` | `run_shell_command` | `bash` | `Shell` |
| `write(path, content)` | `Write` | here-document в его shell | `write_file` | `write` | `Write` |
| `say(text)` | текст | текст | текст | текст | текст |

У Codex и Cursor CLI нет инструмента для скиллов: их модель читает SKILL.md скилла, и ctxray засчитывает это чтение как загрузку скилла — на L5 и в прогонах L6 и L7. `session.model.calls(tool, input)` отправляет любой другой инструмент под собственным именем харнесса. `session.next()` ждёт следующий запрос, а `session.first()` возвращает первый.

Каждый шаг — такой же Loadout, как у `assemble()`, плюс три поля: `added` (правила и скиллы, которые принёс этот шаг), `predicted` (что ожидает L3 для той же папки и уже прочитанных файлов) и `raw` (запрос, как его отправил харнесс).

- `expect(step).loads(x)` проверяет, что x в контексте на этом шаге.
- `expect(step.added).loads(x)` проверяет, что x принёс этот шаг. С `.not` правило, загруженное раньше, не роняет следующее чтение.
- `expect(step).toAgreeWithResolver()` проверяет, что харнесс загрузил те правила и скиллы проекта, которые предсказывает L3. Если нет, ctxray сообщает о дрейфе резолвера: харнесс изменил поведение, и адаптер ctxray для него пора обновить.

`session.events()` возвращает собственный поток событий харнесса, например `stream-json` у Claude Code. `startSession({ cwd, prompt })` открывает в том же тесте ещё одну сессию. Когда тело теста завершается, ctxray закрывает все сессии. Если харнесс вышел с ошибкой или попытался выйти в интернет в обход ctxray, тест падает.

## Один тест — много случаев: `.each`

У каждого вида теста есть `.each`. По списку объектов он регистрирует по тесту на элемент, а `{поле}` в имени заменяется значением элемента:

```ts
test.resolve.each([
  { file: "app/src/main/kotlin/payments/Charge.kt", rule: ".claude/rules/payments.md" },
  { file: "app/src/main/kotlin/web/Page.kt", rule: ".claude/rules/kotlin.md" },
])("{rule} loads for {file}", { requires: ["pathRules"] }, async ({ file, rule, resolve }) => {
  expect(await resolve({ files: [file] })).loads(rule);
});
```

### Наборы: rules() и skills()

Список путей к правилам устаревает в тот же день, когда кто-то добавляет новое правило. `rules()` выбирает правила и файлы инструкций по тому, что они собой представляют, а `skills()` делает то же для скиллов:

| Поле | Выбирает |
|---|---|
| `owner` | То, чей владелец в `CODEOWNERS` совпадает, или список владельцев. Строка `/.claude/rules/payments.md @your-org/payments` в `CODEOWNERS` значит, что `rules({ owner: "@your-org/payments" })` выберет это правило. ctxray ищет `.github/CODEOWNERS`, `.gitlab/CODEOWNERS`, `CODEOWNERS` и `docs/CODEOWNERS` |
| `under` | То, что лежит внутри папки или под глобом, относительно корня проекта |
| `activation` | `always`, `path`, `intent` или `manual`, либо их список |
| `except` | Исключает путь, имя скилла или глоб, либо их список: `skills({ except: "refunds" })` |

`.where()` сужает выборку дальше. Выборка вычисляется внутри каждого теста, потому что набор правил зависит от харнесса. Пустая выборка роняет тест: иначе опечатка в селекторе прошла бы как тест, который ничего не проверяет.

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

`.each` по `rules()` даёт каждому тесту `rule`, по `skills()` — `skill`. `rule.matchingFiles({ sample: 3 })` возвращает три файла проекта, к которым правило относится, равномерно по списку, а `rule.nonMatchingFile()` — один, к которому не относится.

Те же наборы работают в L4 и L5. `root` набора — папка, где лежат его правила, удобное место для старта агента:

```ts
test.assemble("always rules present in payments zone", async ({ assemble }) => {
  const always = payments.where({ activation: "always" });
  expect(await assemble({ cwd: always.root })).loads(always);
});
```

## L6: выберет ли модель скилл?

Скилл загружается, когда модель решает, что он подходит к промпту. Проверить это может только модель, которая отвечает сама, поэтому L6 прогоняет промпт несколько раз и считает:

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

Каждый сэмпл — целая сессия: харнесс получает промпт и работает, пока не остановится или не упрётся в лимит `turns`, после которого ctxray отвечает вместо модели. Затем тело теста видит все прогоны. `expect(runs).loads(x)` считает прогоны, в которых проверка выполнилась, а `.not.loads(x)` — прогоны, которые её нарушили, то есть загрузили хоть что-то из x. Порог идёт вторым аргументом.

L6 нужна модель. С бэкендом `mock`, который стоит по умолчанию, тест показывает «нужен --backend replay или real» и пропускается. Оба бэкенда описаны в разделе [Бэкенды и кассеты](#бэкенды-и-кассеты).

### Доверительный интервал

Десять прогонов из десяти ещё не доказывают долю 90 %. ctxray строит вокруг доли 95-процентный интервал Уилсона и судит по интервалу, а не по голой доле:

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/activation-verdicts-ru-dark.svg"><img alt="Четыре результата на шкале от 0 до 1. 16 из 16 проходит min 0,8: нижняя граница интервала 0,81. 14 из 16 не определён: доля 0,88 выше 0,8, но нижняя граница 0,64. 9 из 16 падает: доля 0,56 ниже 0,8. 0 из 16 проходит max 0,2: верхняя граница 0,19. Безупречному результату нужно 4 прогона для 0,5, 16 для 0,8, 35 для 0,9 и 73 для 0,95." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/activation-verdicts-ru-light.svg"></picture>

- `loads(x, { min })` проходит, когда нижняя граница интервала достигает `min`.
- `.not.loads(x, { max })` проходит, когда верхняя граница не выше `max`.
- Тест падает, когда сама доля по неверную сторону порога.
- Иначе сэмплов пока мало, и тест получает статус **не определён** (inconclusive). ctxray называет, сколько сэмплов всего решили бы вопрос, если доля сохранится.

```text
loads(skill(refunds)) выполнилось в доле прогонов 1.00 [0.72–1.00, ДИ 95 %]: сэмплов пока мало, чтобы судить
  Сколько всего сэмплов нужно  loads(skill(refunds)): 35
```

Без порога `loads(x)` на прогонах означает `{ min: 0.8 }`, а `.not.loads(x)` — `{ max: 0.2 }`. Без `samples` тест делает столько прогонов, сколько нужно, чтобы их доказать: 16 на каждую группу промптов, то есть на одиночный `prompt`, на список `positive` и на список `negative`. ctxray делит прогоны группы между её промптами с округлением вверх, так что два позитивных промпта прогоняются по 8 раз. Явный `samples` важнее и считается на каждый промпт.

Прежде чем выбрать порог строже, посчитайте прогоны. Даже когда скилл загрузился в каждом прогоне, нижняя граница достигает 0,5 за 4 прогона, 0,8 за 16, 0,9 за 35 и 0,95 за 73. Раздел [`activate`](Configuration-RU#activate) в конфиге задаёт пороги и число прогонов для всего проекта. Поднимите в нём `min` до 0,9 — и число прогонов по умолчанию само вырастет до 35. Порог, который вы передали в `loads(x, { … })`, по-прежнему важнее конфига.

Неопределённый тест прогон не роняет. Сломавшиеся сессии (харнесс упал, кассета кончилась) ничего не говорят о модели, поэтому ctxray их не считает. Если сломались все, ошибка первой становится ошибкой теста.

### Таблица маршрутов

`routes` сопоставляет каждому промпту то, что он должен загрузить: имя скилла, их список или `null`, если ничего. После тела ctxray проверяет, что промпты каждой цели загружают её и ничего больше по требованию — `loads(only(…))`, — а промпты с `null` не загружают ничего — `nothing()`. Промпты с одной целью делят её прогоны и её долю: два промпта для `refunds` прогоняются по 8 раз, одиночный промпт с `null` — 16. Тело необязательно, а `runs.of(prompt)` даёт прогоны одного промпта или списка промптов.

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

### Корпус промптов

Один промпт говорит об одной формулировке. Корпус даёт тесту много: промпты, которые должны выбрать скилл (`positive`), и пограничные, которые не должны (`negative`). Положите их в модуль, чей default export содержит оба списка, или в JSON-файл:

```ts
// tests/prompts/payments.ts
export default {
  positive: ["Refund order 123 in part", "Pay the seller out for last week"],
  negative: ["Rename the Android build flavour"],
};
```

`corpus()` загружает файл относительно файла теста ещё до запуска тестов. `runs.positive` и `runs.negative` содержат прогоны каждого списка. Каждый список получает свои 16 прогонов, поэтому ниже два позитивных промпта прогоняются по 8 раз, а негативный — 16:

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

Писать сотню промптов руками долго. `ctxray gen-prompts` просит модель написать их по описанию каждого скилла и каждого правила, которое модель выбирает по описанию:

```sh
ctxray gen-prompts --from-descriptions --out tests/prompts/intents.json
```

Команда пишет `--count` позитивных и столько же негативных промптов на правило или скилл (по умолчанию 5) моделью `claude-opus-5-5` через ваш upstream и ключ. Другую модель задаёт `--model`, но не ту, что под тестом: модель, которая сама пишет себе экзамен, сдаёт его слишком легко, и ctxray об этом предупреждает. Прочитайте файл, прежде чем тест им воспользуется. Корпус не меняется, пока вы не перепишете его, а существующий файл перезаписывается только с `--force`.

```json
{
  "model": "claude-opus-5-5",
  "generated": "2026-11-16",
  "positive": ["…"],
  "negative": ["…"],
  "by": { ".claude/skills/refunds/SKILL.md": { "positive": ["…"], "negative": ["…"] } }
}
```

`corpus()` читает списки `positive` и `negative` верхнего уровня. `by` показывает, какие промпты получены из какого файла.

## L7: сценарии

Сценарий даёт агенту задачу и проверяет, что тот сделал. Тело выполняется по разу на каждый прогон и получает этот `run`:

```ts
test.scenario(
  "a partial refund goes through the refunds skill",
  { prompt: "Make a partial refund of 40 EUR for order 123.", samples: 3, min: 0.6, requires: ["skills"] },
  ({ run }) => {
    expect(run).loads(skill("refunds"));
    expect(run.changed).toInclude("app/src/**/refunds/*.kt");
    expect(run.changed).not.toInclude("**/build.gradle.kts");
    // Инструменты у каждого харнесса свои: Claude Code читает через Read, Codex через exec_command.
    expect.on("claude-code", () => expect(run.tools).toInclude("Read"));
  },
);
```

В прогоне есть `prompt` и номер `sample`, `skills` и `rules`, дошедшие до модели, вызванные по порядку `tools`, изменённые файлы `changed`, число `turns`, флаг `cut` (ответил ли ctxray на последний ход вместо модели) и `loadout` последнего запроса. `turns` здесь по умолчанию 30. Без `min` должен пройти каждый прогон. С `min` доля прошедших прогонов проходит через тот же интервал, что и в L6.

## Бэкенды и кассеты

Бэкенд решает, кто отвечает харнессу:

| Бэкенд | Кто отвечает | Что выполняется |
|---|---|---|
| `mock` | Ваш тест или никто. По умолчанию | L3, L4, L5. L6 и L7 пропускаются |
| `real` | Провайдер модели или ваш шлюз | L3–L7 |
| `replay` | Ответы, записанные раньше с `real` | L3–L7 |

L4 и L5 всегда работают на mock-модели, какой бы бэкенд вы ни выбрали: она бесплатна и детерминирована.

Настоящий прогон стоит денег, поэтому запишите его один раз и проигрывайте в каждом merge request:

```sh
ctxray test --layer L6-L7 --backend real --record
ctxray test --backend replay
```

`--record` пишет ответы модели рядом с файлом теста, по файлу на харнесс: `__cassettes__/activate.ctxray.ts.claude-code.json`. Закоммитьте их. Секреты ctxray вычищает до того, как кассета попадёт на диск. Каждая запись привязана к имени теста, позиции промпта и номеру сэмпла. Переименовали тест или переставили промпты — запишите заново.

При replay харнесс работает по-настоящему, а на каждый ход ctxray отвечает с кассеты. Если харнесс пошёл не тем путём, что при записи, прогон падает с промахом кассеты. Обычно это значит, что изменился харнесс или ваши файлы. Перезапишите кассету с `--backend real --record`.

Ещё запись хранит отпечаток файлов, которые харнесс может загрузить: правил с их импортами, папки каждого скилла целиком, команд и конфигов MCP. Если один из них изменился, тест падает ещё до запуска харнесса и называет эти файлы. Так кассета не пройдёт на ответах к старому тексту. Кассета, записанная до появления отпечатков, по-прежнему воспроизводится, а сводка прогона её считает.

Настоящий прогон берёт ключ провайдера из `CTXRAY_UPSTREAM_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` или `GEMINI_API_KEY` и перестаёт тратить, когда бюджет исчерпан. `upstream`, `budget`, `prices` и именованные бэкенды описаны в [Configuration](Configuration-RU), шлюзы — в [Enterprise](Enterprise-RU).

## Декларативные тесты

Простым проверкам TypeScript не нужен. Файл `*.ctxray.jsonc` хранит наборы тестов как данные, и ctxray превращает каждый в такой же тест, какой регистрирует DSL:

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

Каждый тест указывает свой `layer`. `loads` и `lists` — те же проверки DSL в виде данных: `include` (каждый), `exclude` (ни один), `only`, `anyOf` и `nothing: true`, а id значат то же, что строка в DSL. Остальные списки принимают `include`, `exclude` и `equal`, числа — `lessThan`, `atMost`, `moreThan` и `atLeast`. L3 и L4 ожидают `loads`, `lists`, `commands`, `tokens` (`total` и `of` — часть контекста или запись, как их принимает `tokens()`) и `snapshot`. Шаг L5 делает одно действие — `read`, `skill`, `run`, `call` или `say` — и может через `expect` проверить следующий запрос. Тест L6 принимает `routes`, как в DSL, а ожидание L6 — по одной проверке `loads` на ключ, с `min` или, для `exclude`, `max`, а `runs` выбирает `all`, `positive` или `negative`. L7 ожидает `changed`, `tools` и `loads`. Полная схема лежит в ассете релиза `tests.schema.json`, и редактор по ней подсказывает.

## Запуск тестов

```sh
ctxray test                              # все слои, которые позволяет бэкенд, все харнессы из конфига
ctxray test --layer L1-L3                # только файлы: ни один харнесс не запускается
ctxray test --harness claude-code        # один харнесс
ctxray test --filter "payments rules"    # тесты, в имени которых есть этот текст
ctxray test --watch                      # заново после каждого изменения
```

`--filter` ищет текст в полном имени вместе с `suite`, без учёта регистра. Собственные проверки ctxray — L1, L2 и стартовый контекст L4 — выполняются при любом фильтре, их ограничивает `--layer`. `--watch` (`-w`) перезапускает тесты вскоре после сохранения файла, Enter запускает сразу, `q` останавливает. Изменения в `.git`, `node_modules`, `.ctxray`, `__snapshots__`, `__cassettes__` и папке отчётов прогон не запускают.

Каждая ячейка получает статус:

| Статус | Значит | Роняет прогон |
|---|---|---|
| пройден | Все ожидания выполнены | Нет |
| упал | Ожидание не выполнено, тело бросило ошибку или кончилось время | Да |
| нестабилен | Упал, а потом прошёл на повторе | Нет |
| не определён | L6 или L7 не хватило сэмплов | Нет |
| пропущен | `filtered` из-за `--layer` или `--filter`, `unsupported` харнессом («нужно pathRules»), `unavailable` здесь, ждёт `backend` («нужен --backend replay или real») или кончился `budget` | Нет |

Все флаги `ctxray test` собраны на странице [Commands](Commands-RU), а HTML, JUnit и Markdown — в [Reporters and Reports](Reporters-and-Reports-RU).

## Справочник

### Экспорты `@mairwunnx/ctxray`

| Экспорт | Что это |
|---|---|
| `suite(name, options?, body)` | Объединяет тесты. `options.fixture` — папка проекта относительно файла теста. Тело должно регистрировать тесты сразу: `async`-тело роняет файл |
| `test.resolve`, `test.assemble`, `test.wire`, `test.activate`, `test.scenario` | Регистрируют тест L3, L4, L5, L6 или L7: `(name, options?, body)` |
| `test.<kind>.each(items)` | `(name, options?, body)` по разу на объект или на правило из набора |
| `expect(value)` | Матчеры, см. ниже |
| `expect.on(harnesses, body)` | Выполняет `body` только на этих харнессах: один id или список. Возвращает результат `body`, так что асинхронный нужно `await` |
| `rule(path)`, `skill(name)`, `mcp(server)` | Одно правило, скилл или MCP-сервер для проверки. `mcp(server).tool(name)` называет один из его инструментов |
| `rules(selector?)`, `skills(selector?)` | Набор правил или скиллов, который вычисляется внутри каждого теста |
| `only(x)`, `anyOf(x)`, `nothing()` | x и ничего больше по требованию, хотя бы один из x, ничего по требованию |
| `corpus(path)` | Промпты из модуля или JSON-файла относительно файла теста |
| `defineConfig(config)` | Типы для `ctxray.config.ts`, см. [Configuration](Configuration-RU) |

Типы: `RulePath`, `SkillName` и `McpServerName` (имена, которые записывает `ctxray types`, а без него любая строка), `TestOptions`, `SuiteOptions`, `Item` (он же `Rule`), `ItemSet`, `ItemSelector`, `Target`, `Subject`, `ResolvedLoadout`, `ResolveRequest`, `CapturedLoadout`, `Step`, `Added`, `Tokens`, `Run`, `Runs`.

С 1.0.0 это меняется только с новой мажорной версией: экспорты и типы выше с их именами и аргументами, а также матчеры ниже. Минорная версия может добавить экспорт, параметр или матчер.

### Виды тестов

| Вид | Слой | Ящик | Тело получает | Таймаут по умолчанию |
|---|---|---|---|---|
| `test.resolve` | L3 | белый | `resolve({ cwd?, files?, except?, sample? })` или `resolve(files)` | 30 с |
| `test.assemble` | L4 | серый | `assemble({ cwd?, prompt? })` | 120 с |
| `test.wire` | L5 | серый | `session`, `startSession({ cwd?, prompt? })` | 120 с |
| `test.activate` | L6 | чёрный | `runs` | 300 с на сэмпл |
| `test.scenario` | L7 | чёрный | `run` | 300 с на сэмпл |

Каждое тело получает ещё `harness`, а внутри `.each` — поля элемента, `rule` или `skill`.

### TestOptions

| Опция | Тип | По умолчанию | Слои | Значит |
|---|---|---|---|---|
| `requires` | `Capability[]` | `[]` | все | Харнесс без одной из этих возможностей пропускает тест как unsupported: `skills`, `pathRules`, `intentRules`, `mcp`, `hooks`, `headless`, `proxyable` |
| `retries` | `number` | `0` | все | Повторяет тест после падения. Если повтор прошёл, тест нестабилен |
| `timeout` | `number` (мс) | см. выше | все | Для L6 и L7 ограничивает каждый сэмпл, а не весь тест |
| `cwd` | `string` | корень проекта | L4–L7 | Где стартует харнесс, относительно корня проекта |
| `prompt` | `string` | — | L6, L7 | Промпт |
| `positive` | `string[]` | `[]` | L6, L7 | Промпты, которые должны загрузить проверяемое, в `runs.positive` |
| `negative` | `string[]` | `[]` | L6, L7 | Промпты, которые не должны, в `runs.negative` |
| `routes` | `Record<string, string \| string[] \| null>` | — | L6 | Каждый промпт и то, что он должен загрузить один, или `null`, если ничего, см. [Таблица маршрутов](#таблица-маршрутов) |
| `samples` | `number` | 16 на группу промптов (L6), 1 (L7) | L6, L7 | Прогонов на промпт. Без него L6 делит `activate.runs` из конфига между промптами каждой группы |
| `turns` | `number` | 2 (L6), 30 (L7) | L6, L7 | Ходов модели, после которых ctxray отвечает вместо неё |
| `min` | `number` | все прогоны | L7 | Доля прогонов, которые должны пройти |

L6 и L7 нужен хотя бы один из `prompt`, `positive`, `negative` и `routes`.

### Loadout

| Поле | L3 `resolve()` | L4 `assemble()`, L5 `session.next()` |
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

Каждый список — массив с методом `.get(id)`, который ищет запись по пути или имени. У правила есть `path`, `activation`, `reason` и `tokens`, у скилла — `name`, `path`, `builtin` и `tokens`. L3 не знает системного промпта, инструментов и схем MCP, поэтому его `tokens()` учитывает только правила, скиллы и команды. Собственный плагин ctxray в захваченные списки не попадает.

### Сессия (L5)

| Член | Делает |
|---|---|
| `first()` | Первый шаг сессии |
| `next()` | Шаг, который следует за последним ответом |
| `model.read(path)`, `model.loadSkill(skill)`, `model.callTool(tool, input?)`, `model.runCommand(command)`, `model.write(path, content)` | Отвечает собственным инструментом харнесса для этого действия, см. [L5](#l5-что-загружается-по-ходу-сессии) |
| `model.say(text)` | Отвечает текстом |
| `model.calls(tool, input?)` | Отвечает любым инструментом под собственным именем харнесса |
| `events()` | Собственные события харнесса, например `stream-json` у Claude Code и `--json` у Codex |
| `end()` | Завершает сессию. ctxray всё равно вызовет его после тела теста |

Шаг — это Loadout с `index`, `added` (`added.rules`, `added.skills`), `predicted`, `raw` и `snapshot`.

### Прогоны (L6, L7)

`runs` — массив прогонов с `runs.positive`, `runs.negative` и `runs.of(prompt)`. У прогона есть `prompt`, `sample`, `skills`, `rules`, `tools` (`{ name, input }`, от первого к последнему), `changed`, `turns`, `cut`, `loadout`, `added` (что подключилось после первого запроса) и `error`, если сломалась сама сессия.

### Наборы и элементы

| Член | Значит |
|---|---|
| `ItemSelector.owner` | Владелец из `CODEOWNERS` или их список |
| `ItemSelector.under` | Папка или глоб относительно корня проекта |
| `ItemSelector.activation` | `always`, `path`, `intent`, `manual` или их список |
| `ItemSelector.except` | Путь, имя скилла или глоб, которые нужно исключить, либо их список |
| `ItemSet.where(selector)` | Более узкий набор |
| `ItemSet.root` | Папка из `under` или общая папка элементов |
| `Item.kind`, `Item.path`, `Item.name`, `Item.dir` | `rule` или `skill`, файл, имя скилла и папка, к которой он относится |
| `Item.activation`, `Item.globs` | Как он загружается, и его глобы |
| `Item.matchingFiles({ sample? })` | Файлы проекта, к которым он относится, равномерно по списку |
| `Item.nonMatchingFile()` | Один файл проекта, к которому он не относится, или `undefined` |

Инструкции без глобов считаются `always`, с глобами — `path`. Скиллы, которые харнесс показывает модели, считаются `intent`, остальные — `manual`.

### Матчеры

| Матчер | Принимает | Проверяет |
|---|---|---|
| `toBe(value)` | что угодно | `Object.is` |
| `toEqual(value)` | что угодно | Глубокое равенство. Список записей равен списку id в том же порядке |
| `toBeDefined()`, `toBeUndefined()` | что угодно | |
| `toBeLessThan(n)`, `toBeLessThanOrEqual(n)` | число | |
| `toBeGreaterThan(n)`, `toBeGreaterThanOrEqual(n)` | число | |
| `toHaveLength(n)` | что-то с `length` | |
| `toMatch(text или RegExp)` | строку | Подстроку или совпадение |
| `loads(x)` | Loadout, шаг, `step.added`, прогон | x дошёл до модели, см. [Что спрашивает тест](#что-спрашивает-тест-loads-lists-tokens). С `.not` — ни один из x |
| `lists(x)` | то же | Модель видит скиллы из x по описанию |
| `loads(x, { min })` | прогоны | Нижняя граница доли прогонов, где проверка выполнилась, достигает `min`, по умолчанию 0,8 или `activate.min` из конфига |
| `.not.loads(x, { max })` | прогоны | Верхняя граница доли прогонов, загрузивших хоть что-то из x, не выше `max`, по умолчанию 0,2 или `activate.max` из конфига |
| `toInclude(ids)` | список | Есть каждый id — путь или имя. Глоб выполняется, если под него подходит хоть одна запись. С `.not` — нет ни одного |
| `toMatchLoadoutSnapshot()` | Loadout или шаг | Совпадает с сохранённым снапшотом. Без `.not` |
| `toAgreeWithResolver()` | шаг | Харнесс загрузил то, что предсказывает L3. Без `.not` |

У матчеров есть форма с `.not`, если таблица не говорит иного.

### Файлы рядом с тестами

| Путь | Кто пишет | Коммитить |
|---|---|---|
| `__snapshots__/<имя>.ctxray.snap.json` | `ctxray test -u` | Да |
| `__cassettes__/<имя>.ctxray.ts.<харнесс>.json` | `ctxray test --backend real --record` | Да |
| корпус, например `prompts/intents.json` | `ctxray gen-prompts` или вы | Да |
