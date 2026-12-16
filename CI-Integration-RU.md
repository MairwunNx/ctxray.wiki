[English version](CI-Integration)

В CI ctxray показывает на каждом merge request, грузят ли ИИ-харнессы нужные правила, не вырос ли контекст и не нарушена ли политика. Здесь описаны GitHub Actions, GitLab CI, Bitbucket Pipelines, Jenkins и любой другой CI, который умеет запускать контейнер или shell-скрипт.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/ci-flow-ru-dark.svg"><img alt="Каждый push запускает ctxray test, слои L1–L5 на mock-модели. Pull request проигрывает записанные ответы для L6 и L7 и сравнивает контекст с базовой веткой. Ответы записываются один раз на настоящей модели и коммитятся. Еженедельная задача гоняет L6 на настоящей модели с бюджетом. Каждая задача пишет отчёты и сводку." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/ci-flow-ru-light.svg"></picture>

Перед началом закоммитьте два файла: конфиг и `ctxray.lock`. Lock-файл закрепляет сборки харнессов, которые запускает CI, и без него в CI падает каждый тест начиная с L4 (почему — на странице [Harnesses](Harnesses-RU#ctxraylock)).

## ctxray в вашем CI

Каждый кусок ниже вставляется в файл, который у вас уже есть. Закоммитьте вместе с ним `ctxray.lock`, и следующий push запустит проверки.

### Свой workflow GitHub

Добавьте задачу в `jobs:` своего workflow:

```yaml
  ctxray:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: MairwunNx/ctxray-action@v0
```

Задача запускает `ctxray test` рядом с вашими задачами и роняет прогон, если проверка не прошла.

### Свой .gitlab-ci.yml со своими stages и rules

```yaml
include:
  - remote: https://github.com/MairwunNx/ctxray/releases/latest/download/ctxray.gitlab-ci.yml

ctxray:
  extends: .ctxray
  stage: test # одна из ваших stages
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

Задача встаёт в вашу stage, запускается в merge request и на основной ветке и показывает каждую упавшую проверку в merge request.

### Jenkins

Добавьте stage в `stages { }` своего Jenkinsfile:

```groovy
stage('ctxray') {
  steps {
    sh 'curl -fsSL https://github.com/MairwunNx/ctxray/releases/latest/download/install.sh | sh'
    sh '"$HOME/.local/bin/ctxray" test --ci --layer L1-L3'
  }
  post {
    always {
      junit allowEmptyResults: true, testResults: '.ctxray/report/junit.xml'
      archiveArtifacts artifacts: '.ctxray/report/**', allowEmptyArchive: true
    }
  }
}
```

Stage ставит ctxray на агент, проверяет слои L1–L3, которые не запускают харнесс, и отдаёт результаты Jenkins: `--ci` нужен, потому что Jenkins не задаёт `CI`.

### Bitbucket Pipelines

Добавьте шаг в pipeline своего `bitbucket-pipelines.yml`:

```yaml
    - step:
        name: ctxray
        image: ghcr.io/mairwunnx/ctxray
        script:
          - ctxray test --report-dir test-results/ctxray
        artifacts:
          - test-results/ctxray/**
```

Шаг запускает `ctxray test` в образе ctxray, а Bitbucket показывает каждую упавшую проверку из JUnit-отчёта в `test-results/`.

## GitHub Actions

Action [`MairwunNx/ctxray-action`](https://github.com/MairwunNx/ctxray-action) ставит ctxray, кеширует харнессы из `ctxray.lock` и запускает `ctxray test`:

```yaml
- uses: actions/checkout@v7
- uses: MairwunNx/ctxray-action@v0
```

Action ставит ctxray своей же версии: `@v0.99.2` ставит ctxray 0.99.2. Мажорный тег, например `@v0`, следует за новейшим релизом этой мажорной версии, а пре-релиз его не двигает. Закрепите точный тег, если CI должен меняться только по вашему решению, или задайте `version`, чтобы поставить другой ctxray.

### Входные параметры

| Параметр | По умолчанию | Что делает |
|---|---|---|
| `version` | версия самого action | Версия ctxray, например `0.1.0` |
| `args` | `test` | Что запустить, аргументы для `ctxray`: `test --layer L1-L3`, `inspect`, `diff --base origin/master` |
| `working-directory` | `.` | Папка проекта, где лежит `ctxray.lock` |
| `cache` | `true` | Кешировать между запусками харнессы из `ctxray.lock` |
| `download-base` | GitHub Releases | Где лежат релизы, для зеркала. То же, что `CTXRAY_DOWNLOAD_BASE` в `install.sh` |

Action делит `args` по пробелам, поэтому один аргумент не может содержать пробел. Такие значения передавайте через конфиг или переменную окружения.

Action работает на раннерах Linux, macOS и Windows, x64 и arm64. Он ставит ctxray через `install.sh` (на Windows — `install.ps1`) во временную папку раннера и добавляет её в `PATH`, так что следующие шаги тоже могут вызывать `ctxray`.

С 1.0.0 это меняется только с новой мажорной версией: входные параметры и их значения по умолчанию, `ctxray` в `PATH` для следующих шагов, падение шага, когда падает ctxray, артефакт `ctxray-fix` и ветка `ctxray/fix`. Минорная версия может добавить параметр.

### Тесты на каждый push

```yaml
name: ctxray

on:
  push:
  pull_request:

jobs:
  ctxray:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: MairwunNx/ctxray-action@v0
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: ctxray-report
          path: .ctxray/report
```

В CI ctxray пишет вывод в консоль и отчёты JSON, JUnit, Markdown и HTML в `.ctxray/report/`. На GitHub он ещё и дописывает сводку в Markdown на страницу итогов job, так что результат видно без лога. Шаг с артефактом сохраняет HTML-отчёт для тех, кому нужны подробности.

### Что меняет pull request

`ctxray diff` сравнивает, что каждый харнесс загружает в pull request и что загружал в базовой ветке. Ему нужна история базовой ветки, поэтому делайте checkout с `fetch-depth: 0`:

```yaml
name: ctxray diff

on: pull_request

jobs:
  diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: MairwunNx/ctxray-action@v0
        with:
          args: diff --base origin/${{ github.base_ref }}
```

`ctxray diff` только сообщает: он выходит с кодом 0, что бы ни поменялось. Чтобы то же сравнение попало в сводку job и в HTML-отчёт рядом с результатами тестов, запускайте тесты с `--base`:

```yaml
      - uses: MairwunNx/ctxray-action@v0
        with:
          args: test --base origin/${{ github.base_ref }}
```

### Настоящие модели по расписанию

L6 Activate много раз отправляет промпты настоящей модели, а это стоит денег. Запускайте его по расписанию с ключом из секретов репозитория и ограничьте траты флагом `--budget` в долларах США:

```yaml
name: ctxray activation

on:
  schedule:
    - cron: "0 4 * * 1"
  workflow_dispatch:

jobs:
  activation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: MairwunNx/ctxray-action@v0
        with:
          args: test --layer L6 --backend real --budget 5
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

Когда бюджет исчерпан, ещё не начатые тесты пропускаются с причиной «бюджет исчерпан», и одно это прогон не валит. Сам харнесс ключа не видит: его добавляет прокси ctxray по пути к модели. Какая переменная обслуживает какого провайдера и как ходить через шлюз — на странице [Enterprise](Enterprise-RU#llm-шлюзы-и-ключи).

### Воспроизведение на каждом pull request

Запишите ответы модели один раз с `--record`, закоммитьте кассеты, и каждый pull request будет воспроизводить их бесплатно. Как записывать и где лежат кассеты, объясняет [Writing Tests](Writing-Tests-RU).

```sh
ctxray test --layer L6-L7 --backend real --record
```

```yaml
name: ctxray

on: pull_request

jobs:
  ctxray:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: MairwunNx/ctxray-action@v0
        with:
          args: test --backend replay
```

Воспроизведению не нужны ни ключ, ни сеть: L1–L5 идут как обычно, а L6–L7 проигрывают записанные ответы.

### Исправления от ctxray fix

С `fix: true` action после прогона запускает [`ctxray fix`](Commands-RU#fix) и отдаёт исправленное. В основную ветку напрямую не уходит ничего:

- **Pull request** получает правки текста как suggestions в одном ревью, на строках, которые он добавляет, а сводку — текстом ревью. Suggestion, которая уже стоит на своей строке, второй раз не публикуется. Перенос файла или смену кодировки suggestion не покажет, поэтому патч уходит в артефакт `ctxray-fix`.
- **С `fix-commit: true`** pull request вместо этого получает правки коммитом в свою ветку. Выкачайте эту ветку через `ref: ${{ github.head_ref }}`: merge-коммит, который GitHub выкачивает по умолчанию, в неё не вернуть. На коммит, который запушил токен задачи, GitHub сам workflow не запускает: pull request покажет **Approve workflows to run**.
- **Push в основную ветку** получает pull request из ветки `ctxray/fix`. Следующий push обновляет тот же pull request. Токен откроет его, только если в настройках Actions репозитория или организации включено **Allow GitHub Actions to create and approve pull requests**.
- **Токен без прав на запись**, например у форка, оставляет патч в артефакте `ctxray-fix`.

В матрице каждая job называет артефакт `ctxray-fix-<job>-<index>`, чтобы патчи не сталкивались. Патч и кеш харнессов action сохраняет и после упавшего прогона.

```yaml
permissions:
  contents: write
  pull-requests: write
steps:
  - uses: actions/checkout@v7
  - uses: MairwunNx/ctxray-action@v0
    with:
      args: test --layer L1-L2
      fix: true
```

| Параметр | По умолчанию | Что делает |
|---|---|---|
| `fix` | `false` | После прогона запустить `ctxray fix` и отдать результат, как описано выше |
| `fix-commit` | `false` | В pull request коммитить правки в его ветку, а не предлагать их |
| `fix-ai` | `false` | Дать ИИ-харнессу исправить и то, где нужен смысл текста, через [`ctxray fix --ai`](Autofix-RU) |
| `fix-args` | нет | Ещё аргументы для `ctxray fix`, например `--harness codex`. Делятся по пробелам |
| `token` | `github.token` | Токен, которым action пишет ревью, пушит и открывает pull request |

С `fix-ai: true` ИИ-харнесс берёт и то, где нужен смысл текста, как настроено в разделе `autofix` вашего конфига. Положите ключ в `env` шага под именем, которое задаёт `autofix.apiKeyEnv`. Модель запускается один раз за задачу: из одного прогона получаются и suggestions, и коммит, и pull request. Пример с корпоративным шлюзом — на странице [Autofix](Autofix-RU#в-ci-с-корпоративным-шлюзом).

## GitLab CI

В каждом релизе есть шаблон `ctxray.gitlab-ci.yml`. Подключите его и унаследуйте скрытый job `.ctxray`:

```yaml
include:
  - remote: https://github.com/MairwunNx/ctxray/releases/latest/download/ctxray.gitlab-ci.yml

ctxray:
  extends: .ctxray
```

`latest` следует за каждым релизом. Чтобы закрепить один, укажите его тег: `https://github.com/MairwunNx/ctxray/releases/download/v0.1.0/ctxray.gitlab-ci.yml`. В закрытом контуре держите копию шаблона в своём проекте и подключайте оттуда:

```yaml
include:
  - project: platform/ci-templates
    ref: main
    file: ctxray.gitlab-ci.yml

ctxray:
  extends: .ctxray
```

### Что делает шаблон

Job `.ctxray` запускает `ctxray test $CTXRAY_ARGS` в образе `ghcr.io/mairwunnx/ctxray:<version>`, где есть ctxray, git, Node, ripgrep, curl и jq. Он отдаёт `junit.xml` в GitLab как JUnit-отчёт, и merge request показывает каждый упавший тест в своей сводке тестов.

Job сохраняет `.ctxray/report/` как артефакт, даже если упал, а merge request ссылается на него как на «ctxray report». В папке лежат HTML-отчёт `index.html`, Markdown-сводка `summary.md`, `report.json` и `junit.xml`. Скачайте артефакт и откройте `index.html`: с включёнными GitLab Pages браузер артефактов откроет страницу сразу.

| Переменная | По умолчанию | Что делает |
|---|---|---|
| `CTXRAY_IMAGE` | `ghcr.io/mairwunnx/ctxray:<version>` | Образ, в котором идёт job. Укажите зеркало в своём реестре или образ с харнессами внутри |
| `CTXRAY_ARGS` | пусто | Дополнительные аргументы `ctxray test`, например `--layer L1-L3` |
| `CTXRAY_CACHE_DIR` | `$CI_PROJECT_DIR/.ctxray-cache` | Кеш харнессов. GitLab кеширует только внутри папки проекта |

Задавайте их где удобно: в верхнем `variables` своего `.gitlab-ci.yml`, в job, который наследует `.ctxray`, или в настройках CI/CD проекта. Шаблон держит значения по умолчанию на верхнем уровне, потому что переменные job в GitLab старше переменных верхнего уровня.

Job кеширует `.ctxray-cache/` с ключом от `ctxray.lock`, так что новый lock-файл начинает новый кеш. Кеш сохраняется, даже когда проверка упала: харнессы от ваших находок не меняются, и следующий запуск возьмёт их из кеша. `.ctxray-cache/` и `.ctxray/` ctxray никогда не считает файлами проекта, поэтому сборки харнессов из кеша не попадают ни в L1 lint, ни в копию проекта, на которой запускается L4. Добавить `.ctxray-cache/` в `.gitignore` всё же стоит, если не хотите видеть его в `git status`.

### Merge request

Чтобы сравнить с целевой веткой merge request, скачайте всю историю и передайте merge base:

```yaml
ctxray:
  extends: .ctxray
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  variables:
    GIT_DEPTH: "0"
    CTXRAY_ARGS: --base $CI_MERGE_REQUEST_DIFF_BASE_SHA
```

### Исправления от ctxray fix

У шаблона есть вторая скрытая задача, `.ctxray-fix`, которая запускает [`ctxray fix`](Commands-RU#fix). `CI_JOB_TOKEN` не умеет комментировать и открывать merge request, поэтому дайте задаче токен доступа проекта со scope `api` и `write_repository` в маскированной переменной `CTXRAY_FIX_TOKEN`:

```yaml
include:
  - remote: https://github.com/MairwunNx/ctxray/releases/latest/download/ctxray.gitlab-ci.yml

ctxray-fix:
  extends: .ctxray-fix
```

- **Merge request** получает правки текста как suggestions на строках, которые он добавляет, а сводку — заметкой. Следующий пайплайн обновляет заметку и пропускает suggestions, которые уже стоят. Правка вне строк, которые добавляет merge request, или такая, которую suggestion не покажет, например перенос файла, остаётся в патче, и лог задачи об этом говорит. Задача сохраняет `ctxray-fix.patch` и `ctxray-fix.json` в артефактах.
- **С `CTXRAY_FIX_COMMIT: "true"`** merge request вместо этого получает правки коммитом в свою исходную ветку.
- **Основная ветка** получает merge request из ветки `ctxray/fix`. Следующий пайплайн его обновляет. В основную ветку напрямую не уходит ничего.
- **Без `CTXRAY_FIX_TOKEN`** патч остаётся в артефактах задачи.
- **С `CTXRAY_FIX_AI: "true"`** ИИ-харнесс берёт и то, где нужен смысл текста, через [`ctxray fix --ai`](Autofix-RU) и раздел `autofix` вашего конфига. Положите ключ в маскированную переменную, которую называет `autofix.apiKeyEnv`. Модель запускается один раз за пайплайн.
- **`CTXRAY_FIX_ARGS`** передаёт `ctxray fix` ещё аргументы, например `--harness codex`.

Для suggestions задаче нужны пайплайны merge request: добавьте `merge_request_event` в `workflow: rules`. Задача работает в том же образе, где есть curl и jq, через них она обращается к API GitLab. Коммит, который задача пушит, запускает новый пайплайн, и тот уже ничего не находит.

### Настоящие модели по расписанию

Сохраните ключ как masked-переменную CI/CD, а job пусть идёт только в пайплайнах по расписанию:

```yaml
ctxray-activation:
  extends: .ctxray
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"
  variables:
    CTXRAY_ARGS: --layer L6 --backend real --budget 5
```

С 1.0.0 это меняется только с новой мажорной версией: файл `ctxray.gitlab-ci.yml` в каждом релизе, скрытые job `.ctxray`, `.ctxray-fix` и `.ctxray-base`, переменные `CTXRAY_IMAGE`, `CTXRAY_ARGS`, `CTXRAY_CACHE_DIR`, `CTXRAY_FIX_TOKEN`, `CTXRAY_FIX_COMMIT`, `CTXRAY_FIX_AI` и `CTXRAY_FIX_ARGS` с их значениями по умолчанию, кеш `.ctxray-cache/` с ключом от `ctxray.lock`, артефакты `.ctxray/report/` с `junit.xml` как JUnit-отчётом, `ctxray-fix.patch` и `ctxray-fix.json`, ссылка «ctxray report» в merge request и ветка `ctxray/fix`. Минорная версия может добавить переменную.

## Bitbucket Pipelines

В каждом релизе есть шаблон `ctxray.bitbucket-pipelines.yml`. Подключить файл со стороны Bitbucket не умеет, поэтому скопируйте его `definitions` в свой `bitbucket-pipelines.yml` и сошлитесь на шаги из своих pipelines:

```yaml
pipelines:
  default:
    - step: *ctxray
  pull-requests:
    "**":
      - step: *ctxray-fix
  branches:
    main:
      - step: *ctxray
      - step: *ctxray-fix
```

Шаг `ctxray` запускает `ctxray test $CTXRAY_ARGS` в образе ctxray, кеширует харнессы с ключом от `ctxray.lock` и сохраняет `.ctxray/report/` как артефакт. `junit.xml` он копирует в `test-results/`, где его находит просмотр тестов Bitbucket. Bitbucket запускает образ без его entrypoint, поэтому шаги сами вызывают `ctxray`. Ветка из `branches` заменяет `default`, поэтому для основной ветки назовите оба шага.

Кеш Bitbucket сохраняет только после прошедшего шага и никогда не перезаписывает: его заполняет первый зелёный прогон, а новый `ctxray.lock` даёт ему новый ключ. До тех пор каждый прогон скачивает харнессы заново. Шаг `ctxray-fix` не скачивает артефакты прежних шагов, поэтому просмотр тестов считает только тесты шага `ctxray`.

На своём runner добавьте шагам `runs-on`, например `runs-on: [self.hosted, linux.arm64]`, и проверьте, что runner может скачать образ.

### Исправления от ctxray fix

Шаг `ctxray-fix` запускает [`ctxray fix`](Commands-RU#fix). Дайте ему access token репозитория с правами `pullrequest:write` и `repository:write` в защищённой переменной `CTXRAY_FIX_TOKEN`:

- **Pull request** получает комментарий с исправленным текстом на каждой добавленной им строке, которую меняет правка, а сводку — отдельным комментарием. API Bitbucket не умеет публиковать suggestion, который ревью применяет одной кнопкой, поэтому текст копируют вручную. Следующий pipeline обновляет сводку и пропускает комментарии, которые уже стоят.
- **С `CTXRAY_FIX_COMMIT: "true"`** pull request вместо этого получает правки коммитом в свою ветку. Bitbucket вливает целевую ветку в клон pull request, поэтому шаг сначала возвращается к собственному коммиту pull request.
- **Основная ветка** получает pull request из ветки `ctxray/fix`. Следующий pipeline его обновляет. В саму основную ветку не уходит ничего.
- **Без `CTXRAY_FIX_TOKEN`** патч остаётся в артефактах шага: `ctxray-fix.patch` и `ctxray-fix.json`.
- **С `CTXRAY_FIX_AI: "true"`** ИИ-харнесс берёт и то, где нужен смысл текста, через [`ctxray fix --ai`](Autofix-RU). Положите ключ в защищённую переменную с именем из `autofix.apiKeyEnv`. Модель запускается один раз за шаг.
- **`CTXRAY_FIX_ARGS`** передаёт `ctxray fix` ещё аргументы, например `--harness codex`.
- **`CTXRAY_BITBUCKET_API`** направляет шаг на другой адрес API Bitbucket, например на прокси.

Для pull request из форка Bitbucket pipelines не запускает, поэтому форк исправлений не получает.

С 1.0.0 это меняется только с новой мажорной версией: якоря шагов `ctxray` и `ctxray-fix`, кеш `ctxray` в `.ctxray-cache` с ключом от `ctxray.lock`, переменные `CTXRAY_ARGS`, `CTXRAY_FIX_TOKEN`, `CTXRAY_FIX_COMMIT`, `CTXRAY_FIX_AI`, `CTXRAY_FIX_ARGS` и `CTXRAY_BITBUCKET_API`, файлы `test-results/ctxray.xml`, `.ctxray/report/`, `ctxray-fix.patch` и `ctxray-fix.json` и ветка `ctxray/fix`. Минорная версия может добавить переменную.

## Любой другой CI

Везде работают два способа: Docker-образы или `install.sh`.

**Образ.** Запускайте job в `ghcr.io/mairwunnx/ctxray:<version>`: он запускает все слои. Entrypoint образа — `ctxray`, поэтому сбросьте его там, где CI выполняет скрипт внутри контейнера. Теги перечислены в [Getting Started](Getting-Started-RU#docker).

**Скрипт.** Закрепите версию, чтобы каждый запуск ставил одну и ту же сборку:

```sh
curl -fsSL https://github.com/MairwunNx/ctxray/releases/download/v0.1.0/install.sh | CTXRAY_VERSION=0.1.0 sh
export PATH="$HOME/.local/bin:$PATH"
ctxray test
```

Дальше сделайте то, что за вас делают action и шаблон:

1. Кешируйте папку, которую печатает `ctxray cache dir`, с ключом от хеша `ctxray.lock`.
2. Сохраняйте `.ctxray/report/` как артефакт, а `.ctxray/report/junit.xml` отдайте в просмотр тестов вашего CI.
3. Убедитесь, что CI задаёт `CI`, или передайте `--ci` ([ниже](#что-меняется-в-ci)).

**Исправления.** `ctxray fix --json` печатает результат по [схеме `fix`](https://github.com/MairwunNx/ctxray/releases/latest/download/fix.schema.json): находки, изменённые файлы, `suggestions` — диапазоны строк и их новый текст — и `summary` в Markdown. С `--dry-run --base <rev>` suggestions остаются только на строках, которые изменение добавляет относительно этой ревизии, — их примет ревью. Патч — это `git diff` после `ctxray fix`. Для Jenkins и остальных готовой задачи пока нет: публикуйте suggestions через API своей платформы и дайте ей отдельный токен, как `CTXRAY_FIX_TOKEN` в GitLab.

## Что меняется в CI

ctxray считает запуск запуском в CI, когда `CI`, `GITLAB_CI` или `GITHUB_ACTIONS` заданы и не равны пустой строке, `0` или `false`. `CI=false` выключает режим CI вручную.

| | Локально | В CI |
|---|---|---|
| Вывод | живой вывод в терминале | простые строки, которые сохранит лог |
| Репортеры | `console` | `console`, `json`, `junit`, `markdown`, `html` |
| `ctxray.lock` | о расхождении с конфигом ctxray только сообщает | `--frozen`: расхождение валит прогон |
| Сводка job на GitHub | — | сводка в Markdown дописывается, если задан `GITHUB_STEP_SUMMARY` |

Репортеры CI действуют, только пока конфиг не задаёт `reporters`, а `--reporter` перекрывает и то и другое. Каждый файл описан на странице [Reporters and Reports](Reporters-and-Reports-RU).

Флаг `--ci` включает всё это на любой машине, `--frozen` тоже. Передайте его, если ваш CI ни одну из этих переменных не задаёт.

## Кеш харнессов

Харнессы — самая медленная часть холодного запуска: Claude Code, Codex и остальные вместе весят сотни мегабайт. ctxray ставит закреплённые в `ctxray.lock` сборки в свой кеш при первом использовании и дальше берёт их оттуда. `ctxray cache dir` печатает папку — ровно то, что нужно шагу кеша в CI:

```yaml
- id: harness-cache
  run: echo "dir=$(ctxray cache dir)" >> "$GITHUB_OUTPUT"
- uses: actions/cache@v6
  with:
    path: ${{ steps.harness-cache.outputs.dir }}
    key: ctxray-${{ runner.os }}-${{ runner.arch }}-${{ hashFiles('ctxray.lock') }}
- run: ctxray harness install
```

Action делает именно это, когда `cache` равен `true`. Отдельный шаг `ctxray harness install` необязателен: `ctxray test` тоже ставит харнессы при первом использовании, но так загрузка видна отдельно от тестов. Папки кеша и `CTXRAY_CACHE_DIRS` описаны на странице [Harnesses](Harnesses-RU#кеш).

## Готовый образ с харнессами

Раннеру, которому нельзя ходить в npm, или пайплайну, который не должен ждать загрузок, нужны харнессы прямо в образе. Для этого в каждом релизе есть `harnesses.Dockerfile`. Положите его в проект и соберите там:

```sh
docker build -f harnesses.Dockerfile -t registry.example.com/ci/ctxray .
```

Файл начинается с `ghcr.io/mairwunnx/ctxray:<version>`, копирует `ctxray.config.ts` и `ctxray.lock` и запускает `ctxray harness install --frozen` в `/opt/ctxray/harnesses`, которую указывает в `CTXRAY_CACHE_DIRS`. Если ваш конфиг — файл `.jsonc` или расширяет другие файлы, поправьте строку `COPY`. Харнессы приходят из вашего реестра по вашим лицензиям: собственные образы ctxray их никогда не содержат.

**Закрепите образ по digest.** Релиз никогда не публикует тег своей версии повторно, поэтому `<version>` всегда означает один и тот же образ. Чтобы ваша сборка брала ровно его, узнайте digest и допишите его в строку `FROM`:

```sh
docker buildx imagetools inspect ghcr.io/mairwunnx/ctxray:<version>
```

```dockerfile
FROM ghcr.io/mairwunnx/ctxray:<version>@sha256:<строка Digest выше>
```

**Рантаймы для ваших MCP-серверов.** Начиная с L4 харнесс запускает MCP-серверы проекта внутри контейнера. В образе есть Node, так что сервер, который вы запускаете через `npx` или `node`, работает как есть. Серверу на другом рантайме этот рантайм нужен в образе: без него харнесс теряет сервер вместе с его инструментами. Добавьте рантайм в `harnesses.Dockerfile` сразу после `FROM`:

```dockerfile
# Python и uv для серверов, которые запускаются через uvx
RUN apt-get update \
  && apt-get install -y --no-install-recommends python3 \
  && rm -rf /var/lib/apt/lists/*
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# Bun для серверов, которые запускаются через bun или bunx
RUN npm install -g bun
```

Любой другой рантайм добавляется так же. Образ построен на Debian 13: `apt-get install` ставит то, что есть в Debian, а `COPY --from` берёт инструмент, который распространяется образом.

Пересобирайте образ при каждом изменении `ctxray.lock`. Затем направьте на него CI: `CTXRAY_IMAGE` в GitLab, `container:` в GitHub, образ job в остальных.

Начиная с 1.0.0 это меняется только с мажорной версией: образ `ghcr.io/mairwunnx/ctxray` для `linux/amd64` и `linux/arm64`, его теги `<version>` и `latest` и их старые псевдонимы `-runtime`, точка входа `ctxray`, рабочая папка `/work`, команды `git`, `node`, `rg`, `curl` и `jq` в `PATH`, root как пользователь по умолчанию и работа под любым UID, а также папка `/opt/ctxray/harnesses`, которую `harnesses.Dockerfile` указывает в `CTXRAY_CACHE_DIRS`. Версии Node и пакетов Debian меняются с обновлениями.

## Коды выхода

Скрипты и пайплайны могут ветвиться по этим числам, и от релиза к релизу они не меняются:

| Код | Значение |
|---|---|
| `0` | Всё прошло |
| `1` | Упал тест или проверка |
| `2` | Неизвестная команда, флаг или аргумент либо неизвестная ревизия в `--base` |
| `3` | Конфига нет или он неверный |
| `4` | Подвели харнесс, сеть или файловая система: `ctxray doctor` нашёл ошибку, `ctxray harness install` не смог установить или команду, которой нужна сеть, запустили офлайн |
| `5` | Ошибка в ctxray. Сообщение ведёт на трекер задач |
| `130` | Ctrl-C или SIGINT |

## L4 и выше нужна песочница

Начиная с L4, ctxray запускает настоящий харнесс на копии проекта. В headless-режиме харнесс без спроса запускает MCP-серверы и хуки проекта, то есть выполняет код проекта. На macOS ctxray ограничивает запись прогона через `sandbox-exec`. В Linux и Windows такой песочницы нет: там песочница — контейнер CI или раннер, который выбрасывают после job.

Хостовые раннеры GitHub и GitLab одноразовые, так что с ними всё в порядке. На self-hosted раннере запускайте job в контейнере. `ctxray doctor` подскажет, какой случай у вашей машины: «На этой системе нет песочницы: запускайте L4 и выше в контейнере, как в CI».
