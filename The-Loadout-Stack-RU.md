[English version](The-Loadout-Stack)

ctxray проверяет настройку агента в семь слоёв, от дешёвых к дорогим. Каждый слой отвечает на один вопрос, и дешёвый слой ловит всё, что может, раньше дорогого. L1–L3 только читают файлы и проходят за миллисекунды. L4 и L5 запускают настоящий харнесс с mock-моделью, и это ничего не стоит. Только L6 и L7 обращаются к модели или воспроизводят её ответы, записанные один раз.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/loadout-stack-ru-dark.svg"><img alt="The Loadout Stack: L1 Lint, L2 Policy и L3 Resolve читают файлы. L4 Assemble и L5 Wire запускают ИИ-харнесс с mock-моделью. L6 Activate и L7 Scenario спрашивают модель." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/loadout-stack-ru-light.svg"></picture>

| Слой | Вопрос | Цена | Ящик | Кто пишет |
|---|---|---|---|---|
| L1 Lint | Файлы разбираются, ссылки целы, всё доходит до каждого харнесса? | читает файлы | белый | ctxray запускает сам |
| L2 Policy | Настройка соблюдает правила вашей компании? | читает файлы | белый | ctxray, по `policies` из конфига |
| L3 Resolve | Какие правила и скиллы загрузятся для этой папки и этих файлов? | читает файлы | белый | вы, через `test.resolve` |
| L4 Assemble | Что харнесс на самом деле отправляет в первом запросе? | запускает харнесс с mock-моделью | серый | вы, через `test.assemble`, и встроенная проверка стартового контекста |
| L5 Wire | Что добавляется в контекст по ходу сессии? | запускает харнесс с mock-моделью | серый | вы, через `test.wire` |
| L6 Activate | Выбирает ли модель нужный скилл или правило по промпту? | спрашивает модель | чёрный | вы, через `test.activate` |
| L7 Scenario | Проходит ли целая задача так, как должна? | спрашивает модель | чёрный | вы, через `test.scenario` |

Слои идут от белого ящика к чёрному:

- **Белый ящик, L1–L3.** ctxray читает файлы агента и знает, что загрузит каждый харнесс, ничего не запуская. Быстро и точно, но опирается на модель харнесса внутри ctxray.
- **Серый ящик, L4–L5.** Работает настоящий харнесс, а модель играет ваш тест. Видно, что харнесс отправляет на самом деле, а `toAgreeWithResolver()` на L5 сверяет с этим белый ящик.
- **Чёрный ящик, L6–L7.** Настоящая модель работает сама, и ctxray оценивает только результат: что загрузилось и что сделал агент, как долю прогонов.

Примеры ниже взяты из фикстуры payments самого ctxray. Полный API тестов описан на странице [Writing Tests](Writing-Tests-RU).

## L1 Lint

L1 проверяет каждый файл, который читает каждый харнесс: frontmatter, который не разбирается, `@import` в никуда, glob, под который не подходит ни один файл, скилл, чья папка не совпадает с именем, файл больше, чем принимает харнесс. Ещё он проверяет охват из [Concepts](Concepts-RU#ии-харнесс): правило, которое читает один харнесс и никогда не получает другой. Писать для него ничего не нужно.

```text
 проверки ctxray
 └─ L1 lint   файлы проекта
    ├─ claude-code  ✓ 1 предупреждение
    └─ codex        ✓

 ⚠ claude-code › L1 lint › файлы проекта
     .claude/rules/web.md  Ни один файл репозитория не подходит под frontend/**/*.tsx, правило никогда не загрузится  dead-rule
```

Ошибки валят прогон, предупреждения видны, но не валят. С `--error-on-warnings` прогон падает и на предупреждениях. Каждая находка заканчивается id проверки, здесь `dead-rule`: по нему раздел `lint` в [Configuration](Configuration-RU) меняет её уровень. `ctxray baseline` записывает сегодняшние находки, и следующие прогоны падают только на новых, см. [Commands](Commands-RU).

## L2 Policy

L2 проверяет правила, которые задаёт ваша компания: лимиты токенов, MCP-серверы, которые обязаны быть или запрещены, файлы, которые должны существовать. Вы пишете их один раз в конфиге, и ctxray проверяет их для каждого харнесса без обращения к модели:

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
 │  ├─ claude-code   ✗
 │  └─ codex         ✗
 └─ L2 policy   lean-rules
    └─ все харнессы  ✓

 ✗ claude-code › L2 policy › no-jira
     MCP-сервер «jira» запрещён
```

Лимит, на который файлы ответить не могут, например `total` с системным промптом и MCP-инструментами, переходит в проверку стартового контекста на L4, где ctxray видит настоящий запрос. Все проверки и то, как компания делится ими через общий конфиг, описаны на странице [Policies](Policies-RU).

## L3 Resolve

L3 предсказывает Loadout по файлам: какие правила и скиллы загрузятся, когда агент стартует в папке и работает с какими-то файлами. Ему не нужны ни промпт, ни харнесс, поэтому он проходит за миллисекунды для каждого харнесса.

```ts
test.resolve("payments rules attach to payment sources", { requires: ["pathRules"] }, async ({ resolve }) => {
  const loadout = await resolve({ cwd: "app", files: ["app/src/main/kotlin/payments/Charge.kt"] });
  expect(loadout).loads([".claude/rules/kotlin.md", ".claude/rules/payments.md"]);
  expect(loadout).not.loads(".claude/rules/web.md");
  expect(loadout.rules.get(".claude/rules/payments.md").reason).toBe("glob:**/payments/**/*.kt");
});
```

`requires: ["pathRules"]` пропускает тест на Codex, у которого нет правил по путям, и отчёт так и говорит.

## L4 Assemble

L4 запускает настоящий харнесс на копии проекта, даёт ему собрать первый запрос и отвечает mock-моделью. Теперь ctxray видит то, чего не видно по файлам: системный промпт, встроенные инструменты и каждый MCP-инструмент со схемой.

```ts
test.assemble("context budget", async ({ assemble }) => {
  const loadout = await assemble({ cwd: "app" });
  expect(loadout.tokens()).toBeLessThan(25_000);
  expect(loadout.tokens(mcp("jira"))).toBeLessThan(3_000);
  expect(loadout).loads([mcp("github"), mcp("jira")]);
  expect(loadout).toMatchLoadoutSnapshot();
});
```

Ещё ctxray сам запускает одну проверку L4 для каждого харнесса, который умеет запустить, — стартовый контекст. Так настоящий итог виден даже без тестов:

```text
 └─ L4 assemble   стартовый контекст
    ├─ claude-code  ✓ ≈ 17 009 токенов
    └─ codex        ✓ ≈ 8 227 токенов
```

Claude Code, Gemini CLI и OpenCode сводят некоторые имена серверов в один префикс: `my docs`, `my@docs` и `my_docs` доходят до модели как `my_docs`. Если у двух таких серверов есть инструмент с одним именем, харнесс отправит только один из них, и какой — меняется от запуска к запуску. Другой до модели не дойдёт. L4 помечает его в Loadout полем `shadowedBy`, где назван инструмент, который модель получит вместо него, и считает его в 0 токенов. Когда поиск инструментов включён, первый запрос Claude Code называет такой инструмент только по имени, и чей он, по запросу не видно. Тогда L4 просит mock-модель вызвать `ToolSearch` для этого имени и узнаёт хозяина по описанию в схеме, которую пришлёт Claude Code. Стартовый итог не меняется. Консольный итог, Markdown- и HTML-отчёт показывают его как «не дойдёт до модели». Проверка L1 `mcp-name` предупреждает о таких именах ещё до запуска.

Для L4 нужен git и харнесс в `PATH` или закреплённый в `ctxray.lock`. Как ctxray запускает его, не трогая ваши файлы и домашнюю папку, рассказывает страница [Режимы захвата](Capture-Modes-RU).

## L5 Wire

L5 ведёт сессию ход за ходом. Ваш тест играет модель: читает файл, вызывает инструмент или что-то говорит, а потом проверяет следующий запрос. Так видно, как вложенное правило попадает в контекст после чтения файла.

```ts
test.wire("nested instructions load on read", { requires: ["pathRules"] }, async ({ session }) => {
  await session.model.read("app/src/main/kotlin/payments/Charge.kt");
  const step = await session.next();
  expect(step.added).loads("app/src/main/kotlin/payments/AGENTS.md");
  expect(step).toAgreeWithResolver();
});
```

`toAgreeWithResolver()` сравнивает то, что харнесс на самом деле отправил, с предсказанием L3. Если они расходятся, модель этой версии харнесса в ctxray устарела: тест падает и перечисляет правила и скиллы, которые загрузил только харнесс, и те, что предсказал только L3.

## L6 Activate

L6 несколько раз задаёт модели промпт и считает, как часто активировался скилл или правило. Результат идёт с доверительным интервалом, так что один удачный прогон тест не пройдёт.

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

Запишите ответы один раз с `--backend real --record`, а потом бесплатно воспроизводите их с `--backend replay`. `ctxray gen-prompts` набрасывает промпты по описаниям ваших правил и скиллов, см. [Commands](Commands-RU).

## L7 Scenario

L7 даёт агенту целую задачу и позволяет работать, пока он не остановится, по умолчанию не больше 30 ходов модели. Потом тест проверяет прогон: какие скиллы и правила дошли до модели, какие инструменты вызвал агент и какие файлы он изменил.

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

`min` — доля прогонов, которые должны пройти, по умолчанию все.

## Выбор слоёв

`ctxray test` по умолчанию запускает все слои. `--layer` выбирает часть — списком, диапазоном или и тем и другим:

```sh
ctxray test --layer L1-L3      # только то, что читает файлы: на каждый коммит, за миллисекунды
ctxray test --layer L3,L5
ctxray test --layer 4-5
```

В CI то же самое делает `CTXRAY_LAYER`. Тесты вне выбора помечаются как отфильтрованные.

L6 и L7 нужна модель, которая отвечает сама. На бэкенде `mock`, который работает по умолчанию, ctxray их пропускает и говорит, что им нужно:

```text
 └─ L6 activate   refund prompt → refunds skill
    └─ все харнессы  ○ нужен --backend replay или real
```

L4 и L5 всегда работают с mock-моделью, какой бы бэкенд вы ни выбрали. Ещё тест может быть пропущен как неподдерживаемый, если у харнесса нет того, что тест указал в `requires`, или как недоступный, если ctxray не может запустить харнесс на этой машине. Бэкенды описаны на странице [Concepts](Concepts-RU#бэкенды-модели), а какие слои где запускать — на странице [CI Integration](CI-Integration-RU).
