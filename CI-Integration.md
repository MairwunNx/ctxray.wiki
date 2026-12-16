[Русская версия](CI-Integration-RU)

In CI, ctxray shows on every merge request whether the agents still load the right rules, whether the context grew, and whether a policy broke. This page covers GitHub Actions, GitLab CI, Bitbucket Pipelines, Jenkins, and any other CI that runs a container or a shell script.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/ci-flow-dark.svg"><img alt="Every push runs ctxray test, layers L1 to L5 on the mock model. A pull request replays recorded answers for L6 and L7 and compares the context with the base branch. You record the answers once with a real model and commit them. A weekly job runs L6 against the real model with a budget. Every job writes reports and a job summary." src="https://raw.githubusercontent.com/MairwunNx/ctxray/master/docs/images/ci-flow-light.svg"></picture>

Before you start, commit two files: your config and `ctxray.lock`. The lockfile pins the harness builds CI runs, and without it every test from L4 up fails in CI ([Harnesses](Harnesses#ctxraylock) explains why).

## Add ctxray to the CI you have

Each piece below goes into a file you already have. Commit `ctxray.lock` with it, and the next push runs the checks.

### A GitHub workflow

Add the job under `jobs:` of your workflow:

```yaml
  ctxray:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: MairwunNx/ctxray-action@v0
```

The job runs `ctxray test` beside your other jobs and fails the run when a check fails.

### A .gitlab-ci.yml with its own stages and rules

```yaml
include:
  - remote: https://github.com/MairwunNx/ctxray/releases/latest/download/ctxray.gitlab-ci.yml

ctxray:
  extends: .ctxray
  stage: test # one of your stages
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

The job joins your stage, runs on merge requests and on the default branch, and shows each failed check in the merge request.

### Jenkins

Add the stage under `stages { }` of your Jenkinsfile:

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

The stage installs ctxray on the agent, checks layers L1–L3, which launch no harness, and hands the results to Jenkins: `--ci` is there because Jenkins doesn't set `CI`.

### Bitbucket Pipelines

Add the step to a pipeline of your `bitbucket-pipelines.yml`:

```yaml
    - step:
        name: ctxray
        image: ghcr.io/mairwunnx/ctxray
        script:
          - ctxray test --report-dir test-results/ctxray
        artifacts:
          - test-results/ctxray/**
```

The step runs `ctxray test` in ctxray's image, and Bitbucket shows each failed check from the JUnit report in `test-results/`.

## GitHub Actions

The action [`MairwunNx/ctxray-action`](https://github.com/MairwunNx/ctxray-action) installs ctxray, caches the harnesses `ctxray.lock` pins, and runs `ctxray test`:

```yaml
- uses: actions/checkout@v7
- uses: MairwunNx/ctxray-action@v0
```

The action installs the ctxray of its own version: `@v0.99.2` installs ctxray 0.99.2. A major tag like `@v0` follows the newest release of that major version, and a pre-release never moves it. Pin an exact tag when you want CI to change only on your say, or set `version` to install another ctxray than the action's own.

### Inputs

| Input | Default | What it does |
|---|---|---|
| `version` | the action's own version | The ctxray version to install, like `0.1.0` |
| `args` | `test` | What to run, as arguments to `ctxray`: `test --layer L1-L3`, `inspect`, `diff --base origin/master` |
| `working-directory` | `.` | The project's folder, where `ctxray.lock` lies |
| `cache` | `true` | Cache the harnesses `ctxray.lock` pins between runs |
| `download-base` | GitHub Releases | Where the releases live, for a mirror. Same as `CTXRAY_DOWNLOAD_BASE` in `install.sh` |

The action splits `args` on spaces, so a single argument can't hold a space. Pass such values through the config or an environment variable instead.

The action runs on Linux, macOS, and Windows runners, on x64 and arm64. It installs through `install.sh` (or `install.ps1` on Windows) into the runner's temporary folder and adds it to `PATH`, so later steps can call `ctxray` too.

From 1.0.0 on, these change only with a new major version: the inputs and their defaults, `ctxray` on `PATH` for the later steps, the step failing when ctxray fails, the `ctxray-fix` artifact, and the `ctxray/fix` branch. A minor version may add an input.

### Tests on every push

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

In CI, ctxray writes the console output plus JSON, JUnit, Markdown, and HTML reports into `.ctxray/report/`. On GitHub it also appends the Markdown summary to the job's summary page, so you see the result without opening the log. The artifact step keeps the HTML report for anyone who wants the details.

### What a pull request changes

`ctxray diff` compares what each harness loads on the pull request with what it loaded on the base branch. It needs the base branch's history, so check out with `fetch-depth: 0`:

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

`ctxray diff` only reports: it exits with 0 whatever changed. To put the same comparison into the job summary and the HTML report next to the test results, run the tests with `--base` instead:

```yaml
      - uses: MairwunNx/ctxray-action@v0
        with:
          args: test --base origin/${{ github.base_ref }}
```

### Real models on a schedule

L6 Activate sends prompts to a real model many times, which costs money. Run it on a schedule with a key from your repository secrets, and cap the spend with `--budget` in US dollars:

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

Once the budget is spent, the tests that haven't started yet are skipped with the reason “budget spent”, and the run doesn't fail on that alone. The harness itself never sees the key: ctxray's proxy adds it on the way to the model. [Enterprise](Enterprise#llm-gateways-and-keys) lists which variable serves which provider, and how to go through a gateway instead.

### Replay on every pull request

Record the model's answers once with `--record`, commit the cassettes, and every pull request replays them for free. [Writing Tests](Writing-Tests) explains recording and where the cassettes live.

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

Replay needs no key and no network: L1–L5 run as always, and L6–L7 play back the recorded answers.

### Fixes from ctxray fix

With `fix: true` the action runs [`ctxray fix`](Commands#fix) after the run and hands back what it fixed. Nothing ever lands on the default branch itself:

- **A pull request** gets the text fixes as suggestions in one review, on the lines it adds, and the summary as the review's text. A suggestion already on its line isn't posted again. A move or an encoding change can't be a suggestion, so the patch goes to the `ctxray-fix` artifact.
- **With `fix-commit: true`**, a pull request gets the fixes as a commit to its own branch instead. Check out that branch with `ref: ${{ github.head_ref }}`: the merge commit GitHub checks out by default can't go back to it. GitHub doesn't start workflows for a commit the job's token pushes on its own: the pull request shows **Approve workflows to run**.
- **A push to the default branch** gets a pull request from the branch `ctxray/fix`. The next push updates the same pull request. The token opens it only with **Allow GitHub Actions to create and approve pull requests** on in the repository's or organisation's Actions settings.
- **A token that can't write**, like a fork's, leaves the patch in the `ctxray-fix` artifact.

In a matrix, each job names its artifact `ctxray-fix-<job>-<index>`, so the jobs' patches don't clash. The action keeps the patch and the harness cache after a failed run too.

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

| Input | Default | What it does |
|---|---|---|
| `fix` | `false` | Run `ctxray fix` after the run and hand back the result as described above |
| `fix-commit` | `false` | On a pull request, commit the fixes to its branch instead of suggesting them |
| `fix-ai` | `false` | Let an AI harness fix what needs the meaning of the text too, with [`ctxray fix --ai`](Autofix) |
| `fix-args` | none | More arguments for `ctxray fix`, like `--harness codex`. They split on spaces |
| `token` | `github.token` | The token the action reviews, pushes, and opens pull requests with |

With `fix-ai: true`, an AI harness also takes what needs the meaning of the text, as the `autofix` section of your config sets it up. Put the key in the step's `env` under the name `autofix.apiKeyEnv` gives. The model runs once per job: the same run gives the suggestions, the commit, and the pull request. [Autofix](Autofix#in-ci-with-a-corporate-gateway) has an example with a corporate gateway.

## GitLab CI

Each release carries a template, `ctxray.gitlab-ci.yml`. Include it and extend its hidden job `.ctxray`:

```yaml
include:
  - remote: https://github.com/MairwunNx/ctxray/releases/latest/download/ctxray.gitlab-ci.yml

ctxray:
  extends: .ctxray
```

`latest` follows every release. To pin one, name its tag: `https://github.com/MairwunNx/ctxray/releases/download/v0.1.0/ctxray.gitlab-ci.yml`. In a closed network, keep a copy of the template in a project of your own and include it from there:

```yaml
include:
  - project: platform/ci-templates
    ref: main
    file: ctxray.gitlab-ci.yml

ctxray:
  extends: .ctxray
```

### What the template does

The `.ctxray` job runs `ctxray test $CTXRAY_ARGS` in the image `ghcr.io/mairwunnx/ctxray:<version>`, which holds ctxray, git, Node, ripgrep, curl, and jq. It hands `junit.xml` to GitLab as a JUnit report, so the merge request shows each failed test in its test summary.

The job keeps `.ctxray/report/` as an artifact, even when it fails, and the merge request links to it as “ctxray report”. The folder holds the HTML report `index.html`, the Markdown summary `summary.md`, `report.json`, and `junit.xml`. Download it and open `index.html`: with GitLab Pages on, the artifact browser opens the page right away.

| Variable | Default | What it does |
|---|---|---|
| `CTXRAY_IMAGE` | `ghcr.io/mairwunnx/ctxray:<version>` | The image the job runs in. Point it at your registry's mirror, or at an image with the harnesses inside |
| `CTXRAY_ARGS` | empty | Extra arguments to `ctxray test`, like `--layer L1-L3` |
| `CTXRAY_CACHE_DIR` | `$CI_PROJECT_DIR/.ctxray-cache` | The harness cache. GitLab caches only inside the project's folder |

Set them wherever suits you: in the top-level `variables` of your `.gitlab-ci.yml`, in the job that extends `.ctxray`, or in the project's CI/CD settings. The template keeps its defaults at the top level, because GitLab ranks a job's variables above the top-level ones.

The job caches `.ctxray-cache/` with a key built from `ctxray.lock`, so a new lockfile starts a fresh cache. It saves the cache even when a check fails: the harnesses don't change with your findings, and the next run takes them from the cache. ctxray never counts `.ctxray-cache/` and `.ctxray/` as project files, so the cached harness builds stay out of L1 lint and out of the project copy L4 launches on. Add `.ctxray-cache/` to your `.gitignore` anyway if you don't want `git status` to list it.

### Merge requests

To compare with the merge request's target branch, fetch the whole history and pass the merge base:

```yaml
ctxray:
  extends: .ctxray
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  variables:
    GIT_DEPTH: "0"
    CTXRAY_ARGS: --base $CI_MERGE_REQUEST_DIFF_BASE_SHA
```

### Fixes from ctxray fix

The template has a second hidden job, `.ctxray-fix`, that runs [`ctxray fix`](Commands#fix). `CI_JOB_TOKEN` can't comment or open merge requests, so give the job a project access token with the `api` and `write_repository` scopes, in a masked variable `CTXRAY_FIX_TOKEN`:

```yaml
include:
  - remote: https://github.com/MairwunNx/ctxray/releases/latest/download/ctxray.gitlab-ci.yml

ctxray-fix:
  extends: .ctxray-fix
```

- **A merge request** gets the text fixes as suggestions on the lines it adds, and the summary as a note. The next pipeline updates the note and skips the suggestions already in place. A fix outside the lines the merge request adds, or one a suggestion can't show, like a move, stays in the patch, and the job log says so. The job keeps `ctxray-fix.patch` and `ctxray-fix.json` as artifacts.
- **With `CTXRAY_FIX_COMMIT: "true"`**, a merge request gets the fixes as a commit to its source branch instead.
- **The default branch** gets a merge request from the branch `ctxray/fix`. The next pipeline updates it. Nothing ever lands on the default branch itself.
- **Without `CTXRAY_FIX_TOKEN`**, the patch stays in the job's artifacts.
- **With `CTXRAY_FIX_AI: "true"`**, an AI harness also takes what needs the meaning of the text, with [`ctxray fix --ai`](Autofix) and the `autofix` section of your config. Put the key in the masked variable `autofix.apiKeyEnv` names. The model runs once per pipeline.
- **`CTXRAY_FIX_ARGS`** passes more arguments to `ctxray fix`, like `--harness codex`.

The job needs merge request pipelines for suggestions: add `merge_request_event` to your `workflow: rules`. It runs in the same image, which holds the curl and jq the job talks to GitLab's API with. A commit the job pushes starts a new pipeline, and that one finds nothing left to fix.

### Real models on a schedule

Store the key as a masked CI/CD variable, and let the job run only in scheduled pipelines:

```yaml
ctxray-activation:
  extends: .ctxray
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"
  variables:
    CTXRAY_ARGS: --layer L6 --backend real --budget 5
```

From 1.0.0 on, these change only with a new major version: the file `ctxray.gitlab-ci.yml` in each release, the hidden jobs `.ctxray`, `.ctxray-fix`, and `.ctxray-base`, the variables `CTXRAY_IMAGE`, `CTXRAY_ARGS`, `CTXRAY_CACHE_DIR`, `CTXRAY_FIX_TOKEN`, `CTXRAY_FIX_COMMIT`, `CTXRAY_FIX_AI`, and `CTXRAY_FIX_ARGS` with their defaults, the cache of `.ctxray-cache/` with its key from `ctxray.lock`, the artifacts `.ctxray/report/` with `junit.xml` as the JUnit report, `ctxray-fix.patch`, and `ctxray-fix.json`, the link “ctxray report” in a merge request, and the branch `ctxray/fix`. A minor version may add a variable.

## Bitbucket Pipelines

Each release carries a template, `ctxray.bitbucket-pipelines.yml`. Bitbucket can't include a file from elsewhere, so copy its `definitions` into your `bitbucket-pipelines.yml` and refer to the steps from your pipelines:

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

The `ctxray` step runs `ctxray test $CTXRAY_ARGS` in ctxray's image, caches the harnesses with a key built from `ctxray.lock`, and keeps `.ctxray/report/` as an artifact. It copies `junit.xml` into `test-results/`, where Bitbucket finds it for its test view. Bitbucket starts the image without its entrypoint, so the steps call `ctxray` themselves. A branch under `branches` replaces `default`, so name both steps for the main branch.

Bitbucket saves the cache only after a step that passed, and never overwrites one: the first green run fills it, and a new `ctxray.lock` gives it a new key. Until then each run downloads the harnesses again. The `ctxray-fix` step doesn't download the artifacts of earlier steps, so the test view counts only the tests the `ctxray` step ran.

On a self-hosted runner, add `runs-on` to the steps, like `runs-on: [self.hosted, linux.arm64]`, and make sure the runner can pull the image.

### Fixes from ctxray fix

The `ctxray-fix` step runs [`ctxray fix`](Commands#fix). Give it a repository access token with the `pullrequest:write` and `repository:write` scopes, in a secured variable `CTXRAY_FIX_TOKEN`:

- **A pull request** gets a comment with the fixed text on each line it adds that a fix changes, and the summary as a comment. Bitbucket's API can't post a suggestion that the review applies with a click, so you copy the text. The next pipeline updates the summary and skips the comments already in place.
- **With `CTXRAY_FIX_COMMIT: "true"`**, a pull request gets the fixes as a commit to its source branch instead. Bitbucket merges the target branch into the clone of a pull request, so the step goes back to the pull request's own commit first.
- **The main branch** gets a pull request from the branch `ctxray/fix`. The next pipeline updates it. Nothing ever lands on the main branch itself.
- **Without `CTXRAY_FIX_TOKEN`**, the patch stays in the step's artifacts, `ctxray-fix.patch` and `ctxray-fix.json`.
- **With `CTXRAY_FIX_AI: "true"`**, an AI harness also takes what needs the meaning of the text, with [`ctxray fix --ai`](Autofix). Put the key in the secured variable `autofix.apiKeyEnv` names. The model runs once per step.
- **`CTXRAY_FIX_ARGS`** passes more arguments to `ctxray fix`, like `--harness codex`.
- **`CTXRAY_BITBUCKET_API`** points the step at another address of the Bitbucket API, like a proxy.

Bitbucket doesn't start pull request pipelines for a pull request from a fork, so a fork gets no fixes.

From 1.0.0 on, these change only with a new major version: the step anchors `ctxray` and `ctxray-fix`, the cache `ctxray` in `.ctxray-cache` with its key from `ctxray.lock`, the variables `CTXRAY_ARGS`, `CTXRAY_FIX_TOKEN`, `CTXRAY_FIX_COMMIT`, `CTXRAY_FIX_AI`, `CTXRAY_FIX_ARGS`, and `CTXRAY_BITBUCKET_API`, the files `test-results/ctxray.xml`, `.ctxray/report/`, `ctxray-fix.patch`, and `ctxray-fix.json`, and the branch `ctxray/fix`. A minor version may add a variable.

## Any other CI

Two ways work everywhere: the Docker images, or `install.sh`.

**The image.** Run the job in `ghcr.io/mairwunnx/ctxray:<version>`: it runs every layer. The image's entrypoint is `ctxray`, so reset it where your CI runs a script inside the container. [Getting Started](Getting-Started#docker) lists the tags.

**The script.** Pin the version, so every run installs the same build:

```sh
curl -fsSL https://github.com/MairwunNx/ctxray/releases/download/v0.1.0/install.sh | CTXRAY_VERSION=0.1.0 sh
export PATH="$HOME/.local/bin:$PATH"
ctxray test
```

Then do what the action and the template do for you:

1. Cache the folder `ctxray cache dir` prints, with a key built from the hash of `ctxray.lock`.
2. Keep `.ctxray/report/` as an artifact, and hand `.ctxray/report/junit.xml` to your CI's test view.
3. Make sure your CI sets `CI`, or pass `--ci` ([below](#what-changes-in-ci)).

**Fixes.** `ctxray fix --json` prints the result as the [`fix` schema](https://github.com/MairwunNx/ctxray/releases/latest/download/fix.schema.json) describes it: the findings, the files it changed, `suggestions` as line ranges and their new text, and a `summary` in Markdown. With `--dry-run --base <rev>`, the suggestions keep to the lines the change adds against that revision, so a review can take them. `git diff` after `ctxray fix` is the patch. Jenkins and the rest have no ready job yet: post the suggestions with your platform's API, and pass it a token of its own the way `CTXRAY_FIX_TOKEN` works for GitLab.

## What changes in CI

ctxray takes a run for CI when `CI`, `GITLAB_CI`, or `GITHUB_ACTIONS` is set to anything other than empty, `0`, or `false`. `CI=false` switches CI mode off by hand.

| | Locally | In CI |
|---|---|---|
| Output | live view in a terminal | plain lines a log can keep |
| Reporters | `console` | `console`, `json`, `junit`, `markdown`, `html` |
| `ctxray.lock` | a mismatch with the config is only mentioned | `--frozen`: a mismatch fails the run |
| GitHub job summary | – | the Markdown summary is appended when `GITHUB_STEP_SUMMARY` is set |

The CI reporters apply only while your config sets no `reporters`, and `--reporter` overrides both. [Reporters and Reports](Reporters-and-Reports) describes each file.

The `--ci` flag does all of this on any machine, `--frozen` included. Pass it when your CI sets none of the variables.

## Caching harnesses

The harnesses are the slow part of a cold run: Claude Code, Codex, and the others weigh hundreds of megabytes together. ctxray installs the builds `ctxray.lock` pins into its cache on first use and takes them from there afterwards. `ctxray cache dir` prints the folder, which is exactly what a CI cache step needs:

```yaml
- id: harness-cache
  run: echo "dir=$(ctxray cache dir)" >> "$GITHUB_OUTPUT"
- uses: actions/cache@v6
  with:
    path: ${{ steps.harness-cache.outputs.dir }}
    key: ctxray-${{ runner.os }}-${{ runner.arch }}-${{ hashFiles('ctxray.lock') }}
- run: ctxray harness install
```

The action does exactly this when `cache` is `true`. `ctxray harness install` as its own step is optional: `ctxray test` installs on first use too, but a separate step shows the download apart from the tests. [Harnesses](Harnesses#the-cache) covers the cache folders and `CTXRAY_CACHE_DIRS`.

## A prebuilt image with the harnesses

A runner that may not reach npm, or a pipeline that shouldn't wait for downloads, needs the harnesses inside its image. Each release carries `harnesses.Dockerfile` for that. Put it into your project and build it there:

```sh
docker build -f harnesses.Dockerfile -t registry.example.com/ci/ctxray .
```

The file starts from `ghcr.io/mairwunnx/ctxray:<version>`, copies `ctxray.config.ts` and `ctxray.lock`, and runs `ctxray harness install --frozen` into `/opt/ctxray/harnesses`, which it names in `CTXRAY_CACHE_DIRS`. If your config is a `.jsonc` file or extends other files, change the `COPY` line to match. The harnesses come from your registry under your licences: ctxray's own images never carry them.

**Pin the image by digest.** A release never pushes its version tag again, so `<version>` always names one image. To hold your build to exactly that image, look up its digest and add it to the `FROM` line:

```sh
docker buildx imagetools inspect ghcr.io/mairwunnx/ctxray:<version>
```

```dockerfile
FROM ghcr.io/mairwunnx/ctxray:<version>@sha256:<the Digest line above>
```

**Runtimes for your MCP servers.** From L4 up, the harness starts your project's MCP servers inside the container. The image holds Node, so a server you start with `npx` or `node` runs as it is. A server on another runtime needs that runtime in the image: without it the harness loses the server and its tools. Add the runtime to `harnesses.Dockerfile` right after `FROM`:

```dockerfile
# Python, and uv for servers started with uvx
RUN apt-get update \
  && apt-get install -y --no-install-recommends python3 \
  && rm -rf /var/lib/apt/lists/*
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# Bun, for servers started with bun or bunx
RUN npm install -g bun
```

Any other runtime goes in the same way. The image is Debian 13, so `apt-get install` brings what Debian ships, and `COPY --from` takes a tool that comes as an image.

Rebuild the image whenever `ctxray.lock` changes. Then point CI at it: `CTXRAY_IMAGE` on GitLab, `container:` on GitHub, the job image elsewhere.

From 1.0.0 on, these change only with a new major version: the image `ghcr.io/mairwunnx/ctxray` for `linux/amd64` and `linux/arm64`, its tags `<version>` and `latest` and their older `-runtime` aliases, the entrypoint `ctxray`, the working folder `/work`, the commands `git`, `node`, `rg`, `curl`, and `jq` on `PATH`, root as the default user and a run under any user ID, and the folder `/opt/ctxray/harnesses` that `harnesses.Dockerfile` names in `CTXRAY_CACHE_DIRS`. The versions of Node and of the Debian packages move with updates.

## Exit codes

Scripts and pipelines can branch on these numbers, and they stay the same across releases:

| Code | Meaning |
|---|---|
| `0` | Everything passed |
| `1` | A test or a check failed |
| `2` | An unknown command, flag, or argument, or an unknown `--base` revision |
| `3` | The config is missing or invalid |
| `4` | A harness, the network, or the file system let the run down: `ctxray doctor` found an error, `ctxray harness install` couldn't install, or a command that needs the network runs offline |
| `5` | A bug in ctxray. The message links to the issue tracker |
| `130` | Ctrl-C or SIGINT |

## L4 and up need a sandbox

From L4 up, ctxray launches the real harness on a copy of your project. In headless mode a harness starts the project's MCP servers and hooks without asking, so the project's code runs. On macOS ctxray confines the run's writes with `sandbox-exec`. Linux and Windows have no such sandbox: there the CI container, or a runner that's thrown away after the job, is the sandbox.

Hosted runners on GitHub and GitLab are throwaway machines, so they're fine. On a self-hosted runner, run the job in a container. `ctxray doctor` says which case your machine is: “No sandbox on this system: run L4 and up in a container, as CI does”.
