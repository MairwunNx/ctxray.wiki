[English version](Home)

ctxray — рентген для ИИ-харнессов: он показывает, что Claude Code, Codex, Cursor, Gemini CLI, OpenCode и Claude Code Desktop загружают в контекст модели. У каждого правила, скилла, MCP-сервера с его инструментами, команды и системного промпта видны токены и причина, по которой он туда попал. А тесты `*.ctxray.ts` проверяют эту настройку на каждом merge request, чтобы сломанное правило не дошло до команды.

## Как читать эту вики

В первый раз читайте по порядку: каждая страница опирается на предыдущую.

1. [Getting Started](Getting-Started-RU): установите ctxray, посмотрите, что загружают ваши агенты, и напишите первый тест.
2. [Concepts](Concepts-RU): Loadout, способы активации, ИИ-харнесс, токены и ≈, бэкенды модели.
3. [The Loadout Stack](The-Loadout-Stack-RU): семь слоёв проверки, от бесплатного линта файлов до настоящей модели.
4. [Writing Tests](Writing-Tests-RU): API тестов, от одного правила до сотни промптов.
5. [CI Integration](CI-Integration-RU): GitHub Actions, GitLab и сводка в merge request.

## Справочник

- [Режимы захвата](Capture-Modes-RU): три способа, которыми ctxray узнаёт, что загрузил харнесс, и что видно в каждом.
- [Configuration](Configuration-RU): все ключи `ctxray.config.ts`.
- [Harnesses](Harnesses-RU): какие файлы читает каждый харнесс и как ctxray его запускает.
- [Commands](Commands-RU): все команды и опции.
- [Reporters and Reports](Reporters-and-Reports-RU): вывод в терминале, HTML, JUnit, Allure, JSON и Markdown.
- [Claude Code Plugin](Claude-Code-Plugin-RU): `/ctxray`, `/ctxray-test` и MCP-сервер.
- [Localization](Localization-RU): английский и русский и как ctxray выбирает язык.

## Для команд

- [Policies](Policies-RU): лимиты токенов, запрещённые MCP-серверы и обязательные файлы вашей компании.
- [Enterprise](Enterprise-RU): LLM-шлюзы, прокси, свои CA-сертификаты, внутренние реестры и закрытый контур.

## Для разработчиков ctxray

- [Architecture](Architecture-RU): как устроен код и почему.
- [Contributing](Contributing-RU): сборка, тесты и как прислать изменение.
