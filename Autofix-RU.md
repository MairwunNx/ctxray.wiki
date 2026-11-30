[English version](Autofix)

# Autofix

[`ctxray fix`](Commands-RU#fix) исправляет то, где верное исправление одно. `ctxray fix --ai` отдаёт остальное ИИ-харнессу: тот сокращает файл сверх лимита, пишет описание скилла, по которому модель его выберет, направляет битую ссылку на тот файл, который имелся в виду. ctxray проверяет каждую правку ИИ-харнесса и оставляет только те, что убирают находку и не приносят новых.

## Начните

```sh
export ANTHROPIC_API_KEY=…
ctxray fix --ai --dry-run   # промпт и примерная стоимость, ничего не запускается
ctxray fix --ai
```

Модель запускается только с `--ai`: один раздел `autofix` в конфиге её не запустит. Без этого раздела исправляет Claude Code со своей моделью по умолчанию, через API самого провайдера, и останавливается на 1 000 000 токенов. Как и `ctxray fix`, прогон правит вашу рабочую копию, а с `--dry-run` ничего не пишет.

## Что исправляется

ИИ-харнесс получает находки этих проверок: [too-large](Lint-Rules-RU#too-large), [size](Lint-Rules-RU#size), [codex-budget](Lint-Rules-RU#codex-budget), [short-description](Lint-Rules-RU#short-description), [long-description](Lint-Rules-RU#long-description), [no-description](Lint-Rules-RU#no-description), [similar-descriptions](Lint-Rules-RU#similar-descriptions), [skill-listing](Lint-Rules-RU#skill-listing), [import-missing](Lint-Rules-RU#import-missing), [broken-link](Lint-Rules-RU#broken-link), [dead-rule](Lint-Rules-RU#dead-rule), [absolute-path](Lint-Rules-RU#absolute-path), [unread](Lint-Rules-RU#unread), [duplicate-skill](Lint-Rules-RU#duplicate-skill), [duplicate-text](Lint-Rules-RU#duplicate-text), [frontmatter](Lint-Rules-RU#frontmatter), [bad-json](Lint-Rules-RU#bad-json) и [bad-toml](Lint-Rules-RU#bad-toml). На странице [Правила линта](Lint-Rules-RU) у каждой из них есть пометка.

Некоторые находки модели не достаются никогда:

- `secret` и `personal-data`: ключ нужно отозвать, а модель этого не может.
- `broken-symlink`, `empty-file` и `shadowed-file`: исправление удаляет файл, а модель файлы не удаляет.
- `skill-name` и `skill-folder-name`: переименование скилла ломает всё, что зовёт его по имени.

Модель может менять смысл текста: переписать и сократить инструкцию, переформулировать описание скилла. Терять по дороге требования ей нельзя, и промпт говорит это прямо.

## Как идёт прогон

1. ctxray исправляет то, где верное исправление одно, без модели, как `ctxray fix`.
2. Он собирает находки, которые остались для ИИ-харнесса: сначала ошибки, не больше `maxFindings`.
3. ИИ-харнесс работает в копии проекта, в той же песочнице, что у L6 и L7: свой HOME, сеть только до прокси ctxray, без связки ключей и с фиктивным ключом. Собственные MCP-серверы и хуки проекта выключены.
4. ctxray переносит правки ИИ-харнесса в свою копию. Правка вне разрешённых путей, удаление файла и правка файла с секретом не проходят.
5. L1 и L2 прогоняются заново. Файл, правка которого принесла новую находку, хотя бы предупреждение, откатывается. В конце откатывается и правка, которая ничего не исправила.
6. ИИ-харнесс получает, что осталось и почему его правки откатились, и идёт на следующий раунд, не больше `maxRounds`. Бюджет обрывает прогон, как только кончится.
7. Только после этого правки попадают в ваши файлы.

Отчёт тот же, что у `ctxray fix`: **Исправлено**, **Осталось** с причиной и **Автоматически не исправить**. У находки, которую модель оставила, причина — её собственные слова. Под отчётом ctxray называет ИИ-харнесс и модель, число раундов, токены и стоимость, если знает цену модели.

## Промпт

Встроенный промпт состоит из системной части и находок. Системная часть говорит ИИ-харнессу:

- что это за файлы и что каждая инструкция в них — требование,
- как ctxray проверит работу, поэтому правка, которая меняет одно предупреждение на другое, ничего не стоит,
- что можно: переписать, сократить, вынести подробности в файл, который грузится по требованию, исправить пути, ссылки и синтаксис,
- что нельзя: удалить инструкцию или файл, поставить `ctxray-ignore`, поднять лимит, тронуть файл вне разрешённых путей, переименовать скилл, менять блоки кода и команды, что-либо запускать,
- сохранить язык, кодировку и концы строк каждого файла,
- написать отчёт, строку на находку: `FIXED F1: …` или `LEFT F2: …`.

У каждой находки есть файл, строка, проверка, сообщение, ссылка на её раздел [правил линта](Lint-Rules-RU) и подсказка для её проверки. Находки сгруппированы по файлам. `ctxray fix --ai --dry-run` печатает весь промпт первого раунда. Если ИИ-харнесс принимает дополнительные системные инструкции, системная часть идёт туда: `--append-system-prompt` в Claude Code, `developer_instructions` в Codex. Остальные получают её в начале промпта. Промпт всегда на английском, на языке модели: язык ваших файлов модель сохраняет сама.

## Конфигурация

```ts
export default defineConfig({
  autofix: {
    harness: "claude-code", // версия — из ctxray.lock
    model: "claude-sonnet-5-5",
    upstream: "https://llm-gateway.corp.example",
    apiKeyEnv: "CORP_LLM_TOKEN", // имя переменной, а не ключ
    headers: { "X-Team": "${TEAM_ID}" },
    ca: ["certs/corp.pem"],
    rules: ["size", "short-description", "broken-link"],
    maxFindings: 20,
    maxRounds: 3,
    budget: { usd: 2 },
    paths: ["CLAUDE.md", "AGENTS.md", ".claude/", ".agents/"],
    prompt: { file: "ctxray/autofix.md", mode: "append" },
    skills: ["ctxray/skills/style-guide"],
    mcp: { docs: { url: "https://mcp.corp.example/docs" } },
  },
});
```

| Ключ | По умолчанию | Что делает |
|---|---|---|
| `harness` | `claude-code` | ИИ-харнесс, который исправляет: `claude-code`, `codex`, `gemini-cli`, `opencode` или `cursor-cli` (с `experimental: true` в `harnesses`). Его сборка — из `ctxray.lock` |
| `model`, `provider` | свои у ИИ-харнесса | Модель и провайдер, если ИИ-харнесс умеет несколько |
| `upstream` | `upstream` конфига | Шлюз, куда идут запросы |
| `apiKeyEnv` | переменные провайдера | Имя переменной с ключом. Без него ctxray читает переменные со страницы [Enterprise](Enterprise-RU) |
| `headers` | нет | Заголовки, которые нужны шлюзу. `${NAME}` берёт значение переменной |
| `ca` | нет | Дополнительные CA-сертификаты, к `network.ca` |
| `rules` | все проверки выше | Какие проверки исправлять |
| `maxFindings` | 20 | Находок за один прогон. Остальные возьмёт следующий |
| `maxRounds` | 3 | Сколько раз исправить, проверить и исправить снова |
| `budget` | 1 000 000 токенов | `usd` или `tokens`. Для долларов нужна цена модели: см. [prices](Configuration-RU#budget-и-prices) |
| `paths` | файлы агента | Что ИИ-харнессу можно менять, шаблонами .gitignore |
| `allowIgnore` | `false` | Разрешить ставить `ctxray-ignore` там, где находка — осознанный выбор |
| `projectConfig` | `false` | Пустить в прогон собственные MCP-серверы и хуки проекта |
| `prompt` | встроенный | Свой промпт: ниже |
| `skills` | нет | Папки скиллов для ИИ-харнесса, который исправляет |
| `mcp` | нет | MCP-серверы для ИИ-харнесса, который исправляет |

Файлы агента по умолчанию: CLAUDE.md, AGENTS.md, AGENTS.override.md, GEMINI.md, .cursorrules, .mcp.json, opencode.json и папки `.claude/`, `.agents/`, `.codex/`, `.cursor/`, `.gemini/`, `.opencode/`.

## Свой промпт, модель, скиллы и MCP-серверы

Компания раздаёт одну настройку всем командам через [`extends`](Configuration-RU#extends): промпт, модель, шлюз, скиллы и MCP-серверы. Пути в подключённом конфиге считаются от него самого, поэтому пакет несёт свои файлы с собой.

```ts
// @acme/ctxray-config/index.ts
export default {
  autofix: {
    model: "claude-opus-5-5",
    upstream: "https://llm-gateway.acme.example",
    apiKeyEnv: "ACME_LLM_TOKEN",
    prompt: { file: "autofix.md", rules: { size: "Keep CLAUDE.md under 200 lines." } },
    skills: ["skills/acme-style"],
    mcp: { handbook: { command: "acme-handbook-mcp", args: ["--stdio"] } },
  },
};
```

```ts
// ctxray.config.ts команды
export default defineConfig({
  extends: "@acme/ctxray-config",
  autofix: { prompt: { text: "Our files are in Russian: keep them so." } },
});
```

- **`prompt.file` и `prompt.text`** идут после встроенного промпта, под заголовком «Team instructions», сначала файл. Так команда добавляет свои слова к словам компании.
- **`prompt.mode: "replace"`** делает их всем промптом. Тогда в нём должно быть место для находок: `{{findings}}`. Другие подстановки: `{{paths}}`, `{{harnesses}}`, `{{maxRounds}}`, `{{reportFile}}`, `{{ignoreRule}}`, `{{locked}}`.
- **`prompt.rules`** ставит вашу подсказку под находками проверки вместо встроенной.
- **`skills` и `mcp`** получает ИИ-харнесс, который исправляет, в своём отдельном HOME, как если бы их поставил пользователь. В ваш проект они не попадают, в диффе не видны и под проверки не идут. MCP-сервер задаётся через `command`, `args` и `env` или через `url` и `headers`, а ctxray записывает его так, как читает каждый ИИ-харнесс.

## Ключи и секреты

- Ключ берётся только из переменной окружения. Её имя задаёт `apiKeyEnv`, а ошибка называет переменную, но не значение.
- У ИИ-харнесса фиктивный ключ. Настоящий подставляет прокси ctxray по пути к шлюзу, вместе с вашими `headers`.
- Файл с секретом или персональными данными попадает к ИИ-харнессу отредактированным, и менять его нельзя. Промпт, отчёт модели и вывод ИИ-харнесса проходят ту же редакцию, что любой другой вывод ctxray.
- MCP-серверы и хуки проекта запускают код проекта, поэтому они выключены, пока `projectConfig` не скажет иначе. Cursor CLI запускает хуки проекта, что бы ему ни сказал ctxray, поэтому при `.cursor/hooks.json` в проекте он исправляет только с `projectConfig: true`.
- Codex в своей песочнице держит `.agents` и `.codex` только на чтение, а исправлять ему нужно именно их. В `ctxray fix --ai` его песочницу заменяет песочница ctxray: на macOS она ограничивает запись папкой прогона, в CI — контейнер.

## В CI с корпоративным шлюзом

GitHub Actions, ключ — в секрете репозитория:

```yaml
permissions:
  contents: write
  pull-requests: write
steps:
  - uses: actions/checkout@v7
  - uses: MairwunNx/ctxray-action@v0
    env:
      CORP_LLM_TOKEN: ${{ secrets.CORP_LLM_TOKEN }}
    with:
      args: test --layer L1-L2
      fix: true
      fix-ai: true
```

GitLab CI, ключ — в маскированной переменной `CORP_LLM_TOKEN`, токен доступа проекта — в `CTXRAY_FIX_TOKEN`:

```yaml
include:
  - remote: https://github.com/MairwunNx/ctxray/releases/latest/download/ctxray.gitlab-ci.yml

ctxray-fix:
  extends: .ctxray-fix
  variables:
    CTXRAY_FIX_AI: "true"
```

Шлюз, модель и бюджет оба берут из раздела `autofix` выше. Результат уходит так же, как у `ctxray fix`: suggestions в pull или merge request, pull или merge request из `ctxray/fix` на основной ветке, патч-артефакт, если токен не может писать, и коммит в ветку запроса — только с `fix-commit` или `CTXRAY_FIX_COMMIT`. Модель запускается один раз за пайплайн, как бы ни уходил результат. Подробности — на странице [CI Integration](CI-Integration-RU#исправления-от-ctxray-fix).

## Прогон без модели: кассеты

`--ai-cassette <file>` запускает ИИ-харнесс на mock-модели, которая раунд за раундом пишет файлы из кассеты. Всё остальное идёт как в настоящем прогоне: песочница, проверки, откат, отчёт. Это бесплатно, поэтому так проверяют настройку, пути и свою CI-задачу:

```json
{
  "rounds": [
    {
      "writes": { "AGENTS.md": "# Payments\n\nRead the [release guide](docs/releasing.md).\n" },
      "report": "FIXED F1: pointed the link at docs/releasing.md\n"
    }
  ]
}
```

## JSON

`ctxray fix --ai --json` печатает [схему `fix`](https://github.com/MairwunNx/ctxray/releases/latest/download/fix.schema.json) с ещё одним полем, `ai`: ИИ-харнесс, модель, бэкенд (`real` или `mock`), раунды, токены, стоимость и почему прогон остановился (`done`, `rounds`, `budget` или `failed`). С `--dry-run` в `ai` вместо этого промпт и оценка.
