[Русская версия](Getting-Started-RU)

ctxray is one executable with no runtime to install. Pick the channel you already use, then follow [Your first session](#your-first-session) on your own repository.

## Install

### npm

```sh
npm install -g @mairwunnx/ctxray
```

Or run it once without installing:

```sh
npx @mairwunnx/ctxray inspect
bunx @mairwunnx/ctxray inspect
```

The `@mairwunnx/ctxray` package holds a small `ctxray` launcher and the types for your editor. The executable itself comes in a platform package, one per system, the way esbuild and Biome ship theirs: npm installs only the one whose `os`, `cpu`, and `libc` match your machine.

| Platform package | For |
|---|---|
| `@mairwunnx/ctxray-linux-x64`, `@mairwunnx/ctxray-linux-arm64` | Linux with glibc |
| `@mairwunnx/ctxray-linux-x64-musl`, `@mairwunnx/ctxray-linux-arm64-musl` | Alpine and other musl systems |
| `@mairwunnx/ctxray-darwin-arm64`, `@mairwunnx/ctxray-darwin-x64` | macOS |
| `@mairwunnx/ctxray-windows-x64`, `@mairwunnx/ctxray-windows-arm64` | Windows |

The launcher runs on Node 18 or newer, or on Bun, and hands over to the executable. If it says npm didn't install a binary for your platform, you probably installed with `--omit=optional`: reinstall without it. If it warns that the launcher and the binary have different versions, reinstall to line them up.

To get the types in `ctxray.config.ts` and your tests, add the package to the project as well. ctxray runs the tests without it.

```sh
npm install -D @mairwunnx/ctxray
```

From 1.0.0 on, these change only with a new major version: the package `@mairwunnx/ctxray` with its `ctxray` command, the platform packages above with their names, and the editor types the package brings. A minor version may add a platform package.

### Homebrew

On macOS and Linux:

```sh
brew install mairwunnx/tap/ctxray
```

### Scoop

On Windows:

```sh
scoop bucket add mairwunnx https://github.com/MairwunNx/scoop-bucket
scoop install mairwunnx/ctxray
```

### Install scripts

On macOS and Linux:

```sh
curl -fsSL https://github.com/MairwunNx/ctxray/releases/latest/download/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://github.com/MairwunNx/ctxray/releases/latest/download/install.ps1 | iex
```

Both scripts pick the build for your system, download it with `SHA256SUMS`, and refuse to install when the checksum doesn't match. `install.sh` puts `ctxray` into `~/.local/bin`. When that folder isn't on your `PATH`, as in macOS's zsh, the script prints the line that adds it for your shell. Running a script again replaces the installed version with the one it downloads. `install.ps1` puts `ctxray.exe` into `%LOCALAPPDATA%\Programs\ctxray` and adds it to your user `PATH`, so open a new terminal afterwards.

These variables change what the scripts do:

| Variable | What it does | Default |
|---|---|---|
| `CTXRAY_VERSION` | Installs this version, like `0.1.0` | the latest release |
| `CTXRAY_DOWNLOAD_BASE` | Downloads from a mirror instead of GitHub. The mirror keeps GitHub's layout: `<base>/latest/download/<asset>` and `<base>/download/v<version>/<asset>` | `https://github.com/MairwunNx/ctxray/releases` |
| `CTXRAY_INSTALL_DIR` | Where the executable goes | `~/.local/bin`, or `%LOCALAPPDATA%\Programs\ctxray` on Windows |
| `CTXRAY_LANG` | The language of the script's messages, `en` or `ru` | your system's language |

```sh
curl -fsSL https://github.com/MairwunNx/ctxray/releases/latest/download/install.sh \
  | CTXRAY_VERSION=0.1.0 CTXRAY_INSTALL_DIR=/usr/local/bin sh
```

**Alpine and other musl systems.** `install.sh` picks the musl build by itself. That build links against `libstdc++` and `libgcc`, which Alpine leaves out, so install them first:

```sh
apk add libstdc++ libgcc
```

The script still installs ctxray without them, and tells you what to add.

**Older x64 processors.** The regular Linux x64 build needs AVX2. On a Linux x64 machine without it, `install.sh` takes `ctxray-linux-x64-baseline.tar.gz` instead. npm and Homebrew can't tell such a machine apart, so there use the script or the release archive.

On macOS under Rosetta, the script installs the native Apple silicon build, which runs faster.

From 1.0.0 on, these change only with a new major version: the commands `brew install mairwunnx/tap/ctxray` and `scoop install mairwunnx/ctxray` from the bucket `https://github.com/MairwunNx/scoop-bucket`, the scripts `install.sh` and `install.ps1` under `releases/latest/download/` with their variables `CTXRAY_VERSION`, `CTXRAY_DOWNLOAD_BASE`, and `CTXRAY_INSTALL_DIR` and their folders `~/.local/bin` and `%LOCALAPPDATA%\Programs\ctxray`, and the release assets `ctxray-<platform>.tar.gz`, `ctxray-windows-<cpu>.zip`, and `SHA256SUMS`. A minor version may add a platform.

### Docker

One image on `ghcr.io/mairwunnx/ctxray`, for `linux/amd64` and `linux/arm64`, runs every command and every layer. It holds ctxray, git, Node, and ripgrep. Its tags are `latest` and `<version>`. The older `runtime` and `<version>-runtime` tags point at the same image.

Mount your project at `/work`, the image's working folder:

```sh
docker run --rm -v "$PWD:/work" ghcr.io/mairwunnx/ctxray inspect
docker run --rm --security-opt seccomp=unconfined -v "$PWD:/work" ghcr.io/mairwunnx/ctxray test
```

**Your user.** The image runs as root, so on Linux the reports it writes into `.ctxray/` would belong to root. Pass your own user and group, and the files stay yours:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/mairwunnx/ctxray test
```

The image runs under any user ID, even one its `/etc/passwd` doesn't know. git in the image reads the mounted project whoever owns it, so `.gitignore` holds in a CI container too.

**Codex needs `--security-opt seccomp=unconfined`.** Codex runs each command in a sandbox of its own, built on bubblewrap, and that sandbox needs a user namespace. Docker's default seccomp profile forbids one, so without the option no command of Codex runs, and its L5 to L7 tests fail on skills that are fine. ctxray names the sandbox's refusal under such a test, and `ctxray doctor` run in the container checks for it up front. The other harnesses don't need the option. The container itself stays the sandbox around the run.

The image never carries the harnesses themselves: ctxray installs the ones your `ctxray.lock` pins. To bake them into your own CI image, see [CI Integration](CI-Integration).

### Release archives and offline machines

Each [release](https://github.com/MairwunNx/ctxray/releases) carries one archive per platform: `ctxray-<platform>.tar.gz`, or `.zip` on Windows. The names hold no version, so `releases/latest/download/<asset>` always points at the newest.

| Platform | Archive |
|---|---|
| Linux x64, arm64 (glibc) | `ctxray-linux-x64.tar.gz`, `ctxray-linux-arm64.tar.gz` |
| Linux x64 without AVX2 | `ctxray-linux-x64-baseline.tar.gz` |
| Linux musl | `ctxray-linux-x64-musl.tar.gz`, `ctxray-linux-arm64-musl.tar.gz` |
| macOS | `ctxray-darwin-arm64.tar.gz`, `ctxray-darwin-x64.tar.gz` |
| Windows | `ctxray-windows-x64.zip`, `ctxray-windows-arm64.zip` |

An archive is a complete offline bundle. Next to the executable it holds the JSON Schemas in `schemas/`, the GitLab template `ctxray.gitlab-ci.yml`, `harnesses.Dockerfile`, and the Claude Code plugin as `ctxray-claude-plugin.zip`. Carry one archive into a closed network and you have everything ctxray ships. For the harnesses on such a machine, see `ctxray harness pack` in [Enterprise](Enterprise).

```sh
tar -xzf ctxray-linux-x64.tar.gz
./ctxray --version
```

### Verify a download

Every release lists the SHA-256 of each file in `SHA256SUMS`. Check the files you downloaded against it:

```sh
sha256sum --check --ignore-missing SHA256SUMS            # Linux
shasum -a 256 --check --ignore-missing SHA256SUMS        # macOS
```

`SHA256SUMS` is signed with Sigstore, keylessly, by the release workflow. The signature sits next to it as `SHA256SUMS.sigstore.json`. Check it with cosign, and you know the checksums came from ctxray's own release run:

```sh
cosign verify-blob SHA256SUMS \
  --bundle SHA256SUMS.sigstore.json \
  --certificate-identity-regexp '^https://github.com/MairwunNx/ctxray/\.github/workflows/release\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Every release file also carries a GitHub build provenance attestation. The GitHub CLI checks it file by file:

```sh
gh attestation verify ctxray-linux-x64.tar.gz --repo MairwunNx/ctxray
```

The release also carries `ctxray.cdx.json`, a CycloneDX SBOM of the dependencies the executable bundles.

## System requirements

ctxray runs on macOS, Linux, and Windows, on x64 and arm64. A project of usual size needs **1 GB of memory**, enough for every layer and every harness with room to spare. The tightest that still works is 768 MB, or 512 MB without Gemini CLI. A repository of 70,000 files or more wants up to 3 GB, as [the table for large repositories](#large-repositories) shows.

| What runs | Memory | Time |
|---|---|---|
| `inspect` and `test` L1–L3 for Claude Code, a small project | 110 MB | 0.1 s |
| The same for all five harnesses | 380 MB | 0.4 s |

Gemini CLI costs the most: ctxray counts its tokens with the Gemma vocabulary, and loading it takes about 300 MB. The other harnesses count with o200k, which fits in a few megabytes.

L4–L7 launch the harness itself, and its memory adds to ctxray's own:

| Harness | One session | On disk in the cache |
|---|---|---|
| Claude Code | 300 MB | 280 MB |
| Codex | 180 MB | 420 MB |
| Gemini CLI | 230 MB | 100 MB |
| OpenCode | 560 MB | 200 MB |
| Cursor CLI | 530 MB | 400 MB |

ctxray runs one session at a time. An L6 or L7 test with [`concurrency`](Configuration#concurrency) above 1 runs several side by side, and each extra one adds a session from the table: `concurrency: 4` with OpenCode wants about 2.5 GB.

### Large repositories

Memory and time grow with the files ctxray lists and the globs it matches. Every row covers all five harnesses, except L4–L5, which runs one:

| What runs | 70,000 files, 360 rules | Android project, 90,000 files |
|---|---|---|
| `inspect` | 620 MB, 2.7 s | 1.0 GB, 7.2 s |
| `test` L1–L3 with a test that resolves every file | 2.0 GB, 18 s | 2.6 GB, 29 s |
| `test` L4–L5, one harness | 310–760 MB, 38–50 s | 1.2–1.3 GB, 81–106 s |
| `diff` | 740 MB, 11 s | 1.2 GB, 24 s |
| `fix` | 490 MB, 2.6 s | 1.5 GB, 45 s |
| `fix --ai` with a recorded answer | 780 MB, 67 s | 2.3 GB, 174 s |

Each session works in its own copy of the project. On macOS ctxray clones it in about a second, on Linux `cp --reflink=auto` shares blocks on Btrfs and XFS and copies every file elsewhere. [`cache.globs`](Configuration#cache) trades memory for speed: `0` keeps every glob answer, which runs faster on a large repository and takes more memory.

The executable takes 130 MB on disk. The numbers are peak memory per process on Linux arm64 in Docker, the minimums come from `docker run --memory`. macOS comes out within a few dozen megabytes of them. The large repositories were measured on macOS with an Apple M4 Max. Windows isn't measured yet.

## Your first session

The steps below run on the payments example from ctxray's own fixtures: a Kotlin project with rules, skills, and MCP servers for Claude Code, Codex, Gemini CLI, OpenCode, and Cursor. Your repository works the same way.

### 1. See what your agents load

Run `inspect` in the project root:

```sh
ctxray inspect
```

ctxray reads the files of every harness and prints what each one loads, without launching any of them. Add `--files` to say which files the agent works with, and the rules for them load too:

```sh
ctxray inspect --harness claude-code --files app/src/main/kotlin/payments/Charge.kt
```

```text
 ~/payments · the agent starts in .
 and works with app/src/main/kotlin/payments/Charge.kt

 Claude Code                                       ≈ 286
   Rules                                           ≈ 219
     CLAUDE.md                                      ≈ 63  always · cwd
     AGENTS.md                                      ≈ 23  always · import:CLAUDE.md
     .claude/rules/style.md                         ≈ 12  always
     app/CLAUDE.md                                  ≈ 23  path · nested:app/src/main/kotlin/payments/Charge.kt
     .claude/rules/payments.md                      ≈ 15  path · glob:**/payments/**/*.kt
     …
   Skills                                           ≈ 48
     refunds                                        ≈ 19  .claude/skills/refunds/SKILL.md
     android-build                                  ≈ 18  app/.claude/skills/android-build/SKILL.md
     …
   Commands                                         ≈ 19
     changelog                                            .claude/commands/changelog.md
   MCP servers                               after a run
     github                                               .mcp.json
     jira                                                 .mcp.json
   System prompt and built-in tools          after a run

   ⚠ .claude/rules/web.md  No file in the repository matches frontend/**/*.tsx, so the rule never loads  dead-rule

 ≈ marks a local estimate with the o200k_base+calibrated:claude-sonnet-5-5 tokenizer
 The system prompt, built-in tools, and MCP tool schemas get counted once ctxray launches the harness
```

Here is how to read it:

- **≈ and the numbers.** Each piece shows its tokens. ctxray counts them locally, so they're estimates and carry ≈. The footer names the tokenizer behind them. [Concepts](Concepts#tokens) explains the counting.
- **Activation and reason.** The last column of a rule says when it loads and why it loaded now. `always · cwd` loads in every session started here. `path · nested:…` loaded because the agent works with a file below that folder, `path · glob:…` because a file matched the rule's glob, `import:CLAUDE.md` because `CLAUDE.md` imports it. An unconditional rule in `.claude/rules` shows just `always`. [Concepts](Concepts#activation) lists every kind and reason.
- **Skills and commands** show where they come from. The skill's tokens are what the model sees in the skill list: its name and description, not the whole body.
- **after a run.** Reading files can't tell what an MCP server's tools cost, or how long the harness's own system prompt is. ctxray counts those once it launches the harness, in [layer L4](The-Loadout-Stack).
- **Warnings.** A line with ⚠ names the file, says what's wrong, and ends with the check's id, here `dead-rule`. The id is what you name to turn a check down in [Configuration](Configuration).

Run `inspect` without `--harness` and you'll also see `harness-differences` warnings, like “Codex doesn't read this file, and nothing it reads says the same, so the harnesses get different instructions”. [Concepts](Concepts#the-harness) explains them.

### 2. Create a config and a test

```sh
ctxray init
```

```text
 ✓  created  ctxray.config.ts
 ✓  created  ctxray/loadout.ctxray.ts

 Next: describe your agent setup in ctxray/loadout.ctxray.ts and run ctxray test
```

`ctxray.config.ts` names the harnesses to test, Claude Code and Codex to start with:

```ts
import { defineConfig } from "@mairwunnx/ctxray";

export default defineConfig({
  harnesses: {
    "claude-code": {},
    codex: {},
  },
});
```

`ctxray/loadout.ctxray.ts` checks that each harness loads its root rules file:

```ts
import { expect, rule, suite, test } from "@mairwunnx/ctxray";

// The root rules file each harness reads.
const rootRules: Record<string, string> = { "claude-code": "CLAUDE.md", codex: "AGENTS.md", "gemini-cli": "GEMINI.md" };

suite("loadout", () => {
  test.resolve("the root rules file loads for every file", async ({ harness, resolve }) => {
    const loadout = await resolve({ files: ["README.md"] });
    expect(loadout).loads(rule(rootRules[harness] ?? "AGENTS.md"));
  });
});
```

`init` never overwrites a file that exists, unless you pass `--force`. When the project has a `.gitignore`, `init` adds `.ctxray/` to it: reports and traces land there. [Configuration](Configuration) covers every key, and [Writing Tests](Writing-Tests) the test API.

### 3. Run the tests

```sh
ctxray test
```

```text
 ctxray 0.1.0  ·  2 harnesses  ·  backend: mock

 ctxray checks
 ├─ L1 lint       project files
 │  ├─ claude-code    ✓ 1 warning
 │  └─ codex          ✓ 7 warnings
 └─ L4 assemble   starting context
    ├─ claude-code    ✓ ≈ 17,043 tokens
    └─ codex          ○ no codex on PATH

 loadout
 └─ L3 resolve    the root rules file loads for every file
    └─ every harness  ✓

 ⚠ claude-code › L1 lint › project files
     .claude/rules/web.md  No file in the repository matches frontend/**/*.tsx, so the rule never loads  dead-rule
 …

 Layers   L1 lint      ✓ 2/2 passed
          L3 resolve   ✓ 2/2 passed
          L4 assemble  ✓ 1/2 passed · 1 skipped
 Total    5 passed · 1 skipped  ·  1.5 s
```

ctxray runs its own checks next to your tests. L1 lints the files of each harness, and L4 launches each harness against a mock model to measure the context it really starts with. That launch costs nothing: no model is called. Your test ran at L3, which only reads files. [The Loadout Stack](The-Loadout-Stack) explains every layer.

Codex was skipped at L4 because this machine has no `codex` on its `PATH`. The next step fixes that. Before L4, `ctxray doctor` checks that git, the network, and the cache are in place.

### 4. Pin the harnesses and commit `ctxray.lock`

```sh
ctxray harness add claude-code codex
```

```text
 ✓  claude-code  2.1.311 (stable)  added
 ✓  codex        0.169.0 (latest)  added

 Wrote ctxray.lock
```

`ctxray.lock` records the exact version of each harness and the checksum of its build for every platform. ctxray installs a pinned harness into its own cache on first use, so your machine and CI run the same builds. Run `ctxray test` again and Codex passes L4 too:

```text
 └─ L4 assemble   starting context
    ├─ claude-code  ✓ ≈ 17,021 tokens
    └─ codex        ✓ ≈ 8,227 tokens
```

Commit the config, the lockfile, and the tests:

```sh
git add ctxray.config.ts ctxray.lock ctxray/
git commit -m "test: check what the agents load"
```

[Harnesses](Harnesses) covers `harness install`, `upgrade`, and the cache.

### 5. Run it in CI

In CI, or with `--ci`, ctxray turns on `--frozen` by itself: a lockfile that doesn't match the config fails the run. Add the GitHub Action or the GitLab template next, as [CI Integration](CI-Integration) shows.
