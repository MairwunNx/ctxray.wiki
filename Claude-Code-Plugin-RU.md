[English version](Claude-Code-Plugin)

Плагин ctxray встраивает ctxray в ваши сессии Claude Code. `/ctxray` показывает, что загрузила текущая сессия, `/ctxray-test` запускает тесты, а сам Claude учится писать тесты ctxray и проверять свои правки на раздутый контекст.

## Установка

Плагин запускает исполняемый файл `ctxray`, поэтому сначала установите ctxray ([Getting Started](Getting-Started-RU)) и убедитесь, что `ctxray --version` работает в вашей оболочке. Затем добавьте маркетплейс и плагин:

```sh
claude plugin marketplace add MairwunNx/ctxray
claude plugin install ctxray@ctxray
```

Версия плагина совпадает с версией CLI. `claude plugin marketplace update ctxray` и `claude plugin update ctxray@ctxray` обновляют его до последнего релиза.

### В Codex

Codex читает тот же маркетплейс, поэтому те же два шага ставят плагин и туда:

```sh
codex plugin marketplace add MairwunNx/ctxray
codex plugin add ctxray@ctxray
```

В Codex плагин даёт скиллы `write-tests` и `ctxray-test` и MCP-сервер, который смотрит на Codex. `/ctxray` и строка loadout читают сессию Claude Code, поэтому в Codex их нет. `ctxray-test` Codex запускает, только когда вы зовёте его по имени, как Claude Code запускает `/ctxray-test`, только когда вы его набираете. `codex plugin marketplace upgrade ctxray` загружает последний релиз маркетплейса. После установки или обновления начните новую сессию.

### В Gemini CLI

Gemini CLI ставит расширения, а не плагины, и только из корня репозитория. Поэтому расширение ctxray живёт в [MairwunNx/ctxray-gemini](https://github.com/MairwunNx/ctxray-gemini), и его обновляет каждый релиз:

```sh
gemini extensions install https://github.com/MairwunNx/ctxray-gemini
```

Расширение даёт `/ctxray-test`, скилл `write-tests` и MCP-сервер, который смотрит на Gemini CLI. Флаги после `/ctxray-test` уходят в `ctxray test`, например `/ctxray-test --layer L1-L3`. `gemini extensions update ctxray` ставит последний релиз, а `--ref v1.0.0` при установке закрепляет нужный. После установки или обновления начните новую сессию.

### В OpenCode

OpenCode ставит плагины из npm, плагин ctxray — [`@mairwunnx/ctxray-opencode`](https://www.npmjs.com/package/@mairwunnx/ctxray-opencode). Каждый релиз публикует его с версией CLI. Команда зависит от версии OpenCode:

```sh
opencode plugin @mairwunnx/ctxray-opencode -g      # OpenCode 1.x
opencode plugin add @mairwunnx/ctxray-opencode     # OpenCode 2.x
```

Обе добавляют плагин в глобальный конфиг в `~/.config/opencode`. Плагин даёт `/ctxray-test`, скилл `write-tests` и MCP-сервер, который смотрит на OpenCode. Флаги после `/ctxray-test` уходят в `ctxray test`, например `/ctxray-test --layer L1-L3`. Ваш сервер, команда или скилл с тем же именем остаются как есть. После установки начните новую сессию.

Пока ctxray проверяет OpenCode 1.x. В OpenCode 2.x плагин подключает всё то же, но `inspect` и `run` читают проект так, как его читает 1.x.

### Без доступа к сети

В каждом релизе плагин лежит отдельным файлом `ctxray-claude-plugin.zip`, и ещё одна копия есть в каждом архиве релиза. Claude Code загружает zip как есть:

```sh
claude --plugin-dir ctxray-claude-plugin.zip
```

## Что вы получаете

| Часть | Вид | Что делает |
|---|---|---|
| Строка и панель loadout | интерфейс | Показывают, из чего состоит контекст, пока вы работаете |
| `/ctxray-loadout` | слэш-команда | Открывает панель loadout рядом с чатом |
| `/ctxray` | слэш-команда | Показывает, что загрузила эта сессия, по кускам и с токенами |
| `/ctxray-test` | слэш-команда | Запускает тесты ctxray проекта и объясняет, что упало |
| `write-tests` | скилл | Учит Claude писать и чинить тесты `*.ctxray.ts` |
| `ctxray` | MCP-сервер | Даёт Claude инструменты `inspect`, `run` и `diff` |

### Строка и панель loadout

Строка над полем ввода после каждого хода показывает, из чего состоит контекст: полосу со своим цветом для каждой доли, сумму, её долю от окна модели и самые крупные доли по именам. Кнопка `Loadout` или команда `/ctxray-loadout` открывает панель рядом с чатом.

<img alt="Claude Code со строкой ctxray над полем ввода и панелью loadout справа: в контексте 31k из 1M: встроенные инструменты 25k, системный промпт 3.1k, скиллы 2.2k, MCP-инструменты 279, файлы инструкций 273." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-loadout-ru.png">

В панели четыре вкладки, клавиши 1–4 переключают их, пока панель в фокусе. Esc её закрывает.

- **Обзор**: каждая доля с полоской, токенами и процентом от того, что сейчас в контексте.
- **Файлы**: каждый `CLAUDE.md` и правило, которые загрузились, — путь от корня проекта или от `~` и уровень (проект, пользователь, локальный, организация). Файл, который принёс `@`-импорт, стоит под файлом, который его импортировал.
- **Инструменты**: встроенные инструменты, каждый MCP-сервер со своими инструментами и то, что ждёт за поиском инструментов.
- **Скиллы**: каждый скилл из списка с источником и токенами, а у сработавших — пометка «вызван».

<img alt="Вкладка «Файлы»: CLAUDE.md, 104 токена, под ним docs/payments.md и docs/style.md, оба импортированы из CLAUDE.md." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-loadout-files-ru.png">

Все числа здесь считает сам Claude Code, так же как `/context`, поэтому для этой сессии и модели они точные. Строке и панели нужен Claude Code 2.1.286 или новее. Более старая версия их пропускает, а остальной плагин работает. Они говорят по-английски и по-русски и выбирают язык так же, как CLI: `CTXRAY_LANG`, затем `LC_ALL`, `LC_MESSAGES` и `LANG`.

### `/ctxray`

`/ctxray` восстанавливает последний запрос этой сессии из транскрипта Claude Code и печатает его: системный промпт, встроенные инструменты, правила и причину загрузки каждого, скиллы и MCP-серверы, у каждого — токены. Claude показывает этот отчёт как есть и добавляет не больше двух предложений: что занимает больше всего места и как это конкретно уменьшить.

<img alt="/ctxray в Claude Code: около 34 тысяч токенов в контексте, из них 27 тысяч — встроенные инструменты, CLAUDE.md с двумя импортами меньше 400, 13 встроенных скиллов в одной строке." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-ctxray-ru.png">

Собственные скиллы и MCP-сервер плагина перечислены отдельно и в итоги не входят. Скиллы, встроенные в Claude Code, занимают одну строку с суммой.

`/ctxray` нужен Claude Code 2.1.311 или новее: более старая версия может не записывать запросы в транскрипт, и тогда `/ctxray` так и скажет. До первого запроса сессии `/ctxray` попросит сначала задать вопрос.

### `/ctxray-test`

`/ctxray-test` запускает `ctxray test` из корня проекта и передаёт всё, что вы напишете после команды:

```text
/ctxray-test --layer L1-L3
/ctxray-test --filter payments --harness claude-code
```

Если всё прошло, Claude скажет об этом одной строкой. Иначе он назовёт каждый упавший тест с его слоем и харнессом, что ожидалось и что получилось, и самую маленькую правку правил, скиллов или теста, которая это исправит. Файлы он не меняет, пока вы не попросите.

<img alt="/ctxray-test: четыре проверки прошли, одна упала, потому что paths правила не захватывают src/checkout, и Claude предлагает добавить src/checkout/**/*.ts." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-test-ru.png">

Обе команды запускаются, только когда вы их набираете: сам Claude их не выбирает.

### Скилл `write-tests`

Когда вы просите Claude протестировать ваш `CLAUDE.md`, правила, скиллы или настройку MCP, загружается скилл `write-tests`. Он объясняет Claude API тестов от L3 до L7, `loads`, `lists` и `tokens`, селекторы, снапшоты и `corpus` и учит выбирать самый низкий слой, который доказывает нужное. [Writing Tests](Writing-Tests-RU) — тот же материал для людей.

<img alt="В ответ на просьбу написать тест Claude загружает скилл write-tests, пишет tests/checkout.ctxray.ts, запускает его и объясняет дыру, которую нашёл упавший тест." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/claude-plugin-write-tests-ru.png">

## MCP-сервер

Плагин запускает `ctxray mcp` — MCP-сервер на stdin и stdout. Claude видит три инструмента:

| Инструмент | Входные данные | Запускает |
|---|---|---|
| `inspect` | `cwd` (папка, где стартует агент), `files` (файлы, с которыми он работает), `harness` | `ctxray inspect` |
| `run` | `layer` (например, `L1,L2,L3`), `filter`, `harness` | `ctxray test` |
| `diff` | `base` (обязательно, например `main` или `HEAD~1`), `harness` | `ctxray diff` |

Все входные данные, кроме `base`, необязательны. Вызов без `harness` смотрит на харнесс, в котором работает сервер: в Claude Code — на Claude Code, в Codex — на Codex. Сервер различает их по имени, которое клиент называет при подключении, и знает Claude Code, Codex, Gemini CLI, OpenCode и Cursor CLI.

Каждый вызов запускает ctxray в папке проекта, где работает Claude Code, без цвета, и возвращает напечатанное, обрезанное до 40 000 символов. Упавший тест или сломанный конфиг помечают вызов как ошибку, так что Claude понимает, что проверка не прошла. Описания инструментов подсказывают Claude вызывать `diff` после правки правила, скилла или конфига MCP: так он видит, вырос ли контекст и насколько.

`ctxray mcp` работает с любым агентом, который говорит на MCP. С незнакомым клиентом вызов без `harness` смотрит на все харнессы вашего конфига. `--harness` задаёт харнессы, на которые вызов смотрит по умолчанию, какой бы ни был клиент:

```jsonc
{
  "mcpServers": {
    "ctxray": { "command": "ctxray", "args": ["mcp", "--harness", "codex"] }
  }
}
```

Все параметры `ctxray mcp` перечислены на странице [Commands](Commands-RU).

## Скиллы в других харнессах

Если у вашего харнесса есть плагин или расширение ctxray, ставьте его: оно сразу даёт скиллы, `/ctxray-test` и MCP-сервер. Скиллы по отдельности нужны для других харнессов или чтобы закоммитить их в проект для команды.

Два скилла плагина работают в любом харнессе, который читает Agent Skills: `write-tests` и `ctxray-test`. GitHub CLI 2.90.0 или новее ставит их командой `gh skill`:

```sh
gh skill install MairwunNx/ctxray packages/claude-plugin/skills/write-tests --agent codex
gh skill install MairwunNx/ctxray packages/claude-plugin/skills/ctxray-test --agent codex
```

`--agent` принимает `codex`, `gemini-cli`, `opencode` или `cursor`. В проекте все четыре читают `.agents/skills`, так что одной установки хватит всем. Закоммитьте папку, и команда и CI получат те же скиллы: до тех пор L1 помечает их как [`not-shared`](Lint-Rules-RU#not-shared). `gh skill update --all` обновляет скиллы до нового релиза.

Вне Claude Code `ctxray-test` — скилл, а не слэш-команда: вызовите его так, как ваш харнесс вызывает скилл по имени, и добавьте флаги для `ctxray test` в то же сообщение.

Скилл `ctxray`, на котором работает `/ctxray`, работает только в Claude Code.

В Codex весь плагин ставится из маркетплейса, как показано в разделе [В Codex](#в-codex), Gemini CLI получает собственное расширение ([В Gemini CLI](#в-gemini-cli)), а OpenCode — плагин из npm ([В OpenCode](#в-opencode)). MCP-сервер работает везде: `ctxray mcp add codex` подключает его к Codex без плагина, так же — к `gemini-cli`, `opencode` и `cursor-cli` ([Commands](Commands-RU#mcp)).

Что на этой странице не меняется между релизами — в разделе [Версии](Commands-RU#версии).
