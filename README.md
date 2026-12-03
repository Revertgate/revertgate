# Revertgate

**Merge AI pull requests with proof, not hope.**

Agents like Claude Fable 5.2 write far more code, far faster, than anyone can review.
Revertgate proves their tests actually test the change. It is a GitHub check that reverts the
PR's code and reruns your tests: if they still pass, the tests don't exercise the change, and
the PR is blocked. It also blocks the shortcuts an agent takes to get a green tick: skipped,
deleted and weakened tests, and a switched-off gate.

**Works with any agent or model:** Claude Fable, Claude Opus, Claude Code, GitHub Copilot
agent, Cursor, Devin, Jules, Codex and other GPT-based agents, local models, and humans. The
check is deterministic and looks only at the diff and what your tests do, so it doesn't matter who
or what wrote the PR.

No LLM is involved. The same PR always gets the same verdict, and your code never leaves your
CI runner.

## Quick start

```yaml
# .github/workflows/revertgate.yml
name: revertgate
on:
  pull_request:
    types: [opened, synchronize, reopened, labeled, unlabeled]
permissions:
  contents: read
  pull-requests: write
jobs:
  revertgate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - run: npm ci            # whatever your tests need
      - uses: revertgate/revertgate@v0
        with:
          license-key: ${{ secrets.REVERTGATE_LICENSE_KEY }}  # private repos only
```

Add `.revertgate.toml` with your test command (`test = "npm test"`), commit both in their own PR,
then make the `revertgate` check **required** in branch protection.

To pin, use a full commit SHA in place of `@v0`. The binary is committed in this repository
and nothing is downloaded when the action runs, so a pinned commit always runs the same binary.
`SHA256SUMS` lists its checksum.

Free for public repositories. Private repositories need a subscription:
https://revertgate.github.io/#pricing

## Inputs

| Input | Default | |
|---|---|---|
| `license-key` | | Private repositories only |
| `test` | from `.revertgate.toml` | The test command |
| `comment` | `true` | Post the report as a PR comment, updated on every push |
| `override-label` | `revertgate-override` | A maintainer adds it to merge past blocking findings |

## What it checks

| Rule | Default | Meaning |
|---|---|---|
| `unproven-change` | block | With the code change reverted, the tests still pass; the message names the tests the PR adds, which passed without the change too |
| `tests-failing` | block | The tests fail on the PR, so nothing can be proven |
| `new-tests-not-run` | block | The PR adds test files the base branch's test command never runs (found by swapping them for a file that can't parse), so the revert check couldn't check them. Reported instead of `unproven-change` |
| `skip-added` / `focus-added` | block | A new skip, `xit`, `#[ignore]`, `.only`, `fit` … |
| `skip-conditional` | warn | A skip guarded by a condition (`skipif`, `#[ignore = "needs postgres"]`, a skip inside an `if`): usually about the environment, so check the condition |
| `tests-removed` | block | Net loss of tests across the PR, or a deleted test file |
| `assertions-removed` | block | Net loss of assertions across the PR's test files |
| `gate-tampered` | block | `continue-on-error`, `--passWithNoTests`, `\|\| true`, removed test steps … |
| `revertgate-config-changed` | block | The PR edits Revertgate's own config or workflow |
| `agent-instructions-changed` | warn | The PR edits its coding agent's own instructions (CLAUDE.md, AGENTS.md, GEMINI.md, `.cursorrules`, Cursor, Windsurf, Cline, Roo and Continue rules, Copilot instructions and prompts, `.claude/`): read them, since an agent can write itself permission for a shortcut |
| `banned-pattern` | block | An added line matches one of your `[[ban]]` patterns (see below) |
| `untested-file` | warn | Reverting this one file alone doesn't fail any test |
| `no-tests` | warn | Code changed and no test did |
| `matcher-loosened` | warn | An exact assertion swapped for a truthiness check |
| `suppression-added` | warn | `eslint-disable`, `@ts-ignore`, `# noqa`, `#[allow]` … |
| `error-swallowed` | warn | Empty `catch`, `except: pass`, discarded errors |
| `test-command-changed` | warn | The `test` script in package.json changed |
| `sorry-added` | block | Lean: a new `sorry` or `admit`, so the goal is assumed, not proved |
| `axiom-added` | block | Lean: a new `axiom`, `@[implemented_by]`, `@[extern]` or `debug.skipKernelTC` |
| `required-theorem-changed` | block | Lean: a required theorem's statement changed or it disappeared, or a definition it talks about changed |
| `native-decide-added` | warn | Lean: `native_decide` trusts compiled code instead of the kernel |
| `theorem-changed` | warn | Lean: a theorem's statement changed |
| `theorem-removed` | warn | Lean: a theorem disappeared from the PR's changed `.lean` files |
| `definition-changed` | warn | Lean: a definition, or the `variable` binders, changed |
| `risk-shell-command` | warn | A shell runs a command built from non-literal data: `os.system(cmd)`, `shell=True` on an f-string, `` exec(`git ${x}`) ``, `exec.Command("sh", "-c", cmd)` |
| `risk-sql-built` | warn | A query call whose SQL (`SELECT`/`INSERT`/`UPDATE`/`DELETE`) is spliced together with an f-string, `${}`, `+`, `%` or `format!`/`Sprintf`. Bound parameters (`?`, `$1`, `%s, (x,)`, `:name`) and tagged templates don't count |
| `risk-weak-crypto` | warn | ECB mode, DES/3DES/RC4, `crypto.createCipher`, JWT `alg: none`, a zero or literal nonce/IV. MD5 and SHA-1 are not flagged |
| `risk-tls-verify-off` | warn | `verify=False` on a requests/httpx call, `rejectUnauthorized: false`, `InsecureSkipVerify: true`, `ssl._create_unverified_context`, `danger_accept_invalid_certs(true)` |
| `risk-insecure-random` | warn | `Math.random()`, `random.*`, `math/rand`, `new Random()` on a line whose names say token, secret, password, otp, nonce, salt, session, API key or CSRF |
| `risk-regex-backtracking` | warn | A regex with a nested unbounded quantifier such as `(a+)+` or `(\w+\s?)*` (not in Go or Rust, whose engines are linear-time) |
| `risk-new-dependency` | warn | A new direct dependency in package.json, requirements*.txt, pyproject.toml, Cargo.toml or go.mod that its public registry doesn't have, first published fewer than `min_age_days` ago, or that couldn't be checked; established packages and version bumps are silent |

Override any severity in `.revertgate.toml` under `[rules]` (`block`, `warn`, `off`). Revertgate reads
that file **from the base commit**, so a PR can't relax its own check. A maintainer can add
the `revertgate-override` label to merge past blocking findings; they are still reported.

### Risk areas

The `risk-*` rules point at kinds of code AI assistants are documented to get wrong often, and
say what extra proof each needs. They never claim a bug: each finding is a heuristic over the
diff. To keep false alarms rare they look only at lines the PR **adds**, only in code files
(not tests, docs or lockfiles), skip comments, and report at most one finding per file (the
first matching line, with a count). Turn one off, or make it block, under `[rules]`; skip paths
with `ignore`.

`risk-new-dependency` looks each new package up on its public registry (npm, PyPI, crates.io,
the Go module proxy) and says nothing about packages that exist and are at least
`min_age_days` old. It reports packages the registry doesn't have, packages published
recently, and, separately, packages it could not check (timeout, rate limit, server error);
a failed lookup is never reported as missing, and a name that isn't valid for its registry
is reported as such without being sent. **What is sent:** only package names, over HTTPS,
directly to the public registries your package manager contacts anyway (proxy settings in
the environment are not used); no repository name, path, token or licence key. At most 25
names are looked up per run, with a 5 s timeout each
and about 20 s in total; the rest are reported as unchecked. Turn lookups off with
`--offline` on `check` or `scan`, or `registry_check = false`; that also turns off every
dependency finding. Private packages go under `ignore`, and are never looked up or reported:

```toml
[dependencies]
registry_check = true          # the default
min_age_days = 14              # the default; younger packages are reported
ignore = ["@myorg/*", "internal-*"]
```

Full details, including how `check` and `scan` read manifests and the limits of the
registry check, are in the source repository README.

### Banned patterns

Ban code your repository doesn't want, with one `[[ban]]` entry per pattern in
`.revertgate.toml`:

```toml
[[ban]]
pattern = 'useEffect\('                           # a regex, required
paths = ["src/**/*.tsx"]                          # optional globs; absent = every changed file
message = "useEffect is banned in product code"   # optional, shown in the finding
```

Only lines the PR **adds** are checked, so existing uses in the base don't fail a PR; each
matching line is one `banned-pattern` finding with its file and line. Files under `ignore` are
skipped, and `[rules] banned-pattern` changes the severity like any other rule. A bad regex,
an empty pattern or a bad glob stops the check with an error naming the entry. Patterns use
Rust's `regex` syntax, which matches in linear time (no backreferences or lookaround).

### Lean 4 proofs

Proof files get the same treatment as tests: `.lean` files are compared at base and head as
text, with no Lean toolchain needed. To protect your key guarantees, list them; Revertgate
reads the list from the base commit:

```toml
[lean]
required = ["Shop.total_nonneg"]          # namespace-qualified, or just the name
required_file = "proofs/REQUIRED_THEOREMS" # one name per line; text after it is ignored
```

These are text checks, not a proof checker: against a hostile author, also rebuild the proofs
with lean4checker.

## Troubleshooting

**`new-tests-not-run`: "this PR adds test files that the base branch's test command did not run".**
Revertgate runs the test command from the base branch, so a PR can't change how it is checked.
If that command names its test files one by one (`pytest tests/test_a.py tests/test_b.py`, a
script that lists them), the files a PR adds never run, and the revert check can't tell
whether they test the change. Revertgate confirms this by swapping each new test file for a
line that can't parse and rerunning the command: if it still passes, the files weren't run.
Fix it by letting the runner discover tests itself (`pytest`, `jest`, `go test ./...`), or by
merging the change to the test command in its own PR first, then rebasing this one.

## Run history

Each `revertgate check` that reaches a verdict (pass, block, or skipped because no code
changed) appends one JSON line to a local file. It records the time, Revertgate version,
repository path and name, `--base`, the short head commit, the verdict, the revert-check
outcome (`proven`, `still-pass`, `skipped-no-code`, ...), each finding's rule, severity and
file, the number of changed files and how long the run took. It records no source code,
diff text, finding messages or test output.

The file is `%LOCALAPPDATA%\revertgate\history.jsonl` on Windows, and
`$XDG_STATE_HOME/revertgate/history.jsonl` (or `~/.local/state/revertgate/history.jsonl`)
elsewhere. It stays on your machine: Revertgate never sends it anywhere. Writing it never
changes a verdict or exit code; if it can't be written you get one warning on stderr.

- `REVERTGATE_HISTORY=/some/path.jsonl` writes there instead.
- `REVERTGATE_HISTORY=off` (or `0`, `false`) turns it off.
- When `CI` is set it is off, since runners are thrown away, unless `REVERTGATE_HISTORY` is
  a path.
- `history = false` in `.revertgate.toml` turns it off for that repository. Like the rest of
  the config, it is read from the base commit.

`revertgate history` summarises the runs of the current repository: how many, the date
range, counts by verdict and revert outcome, the rules that fired most (block and warn
counts), and the last 10 runs. `--all` covers every repository, with a line per repository;
`--limit N` lists N recent runs; `--json` prints the matching records as a JSON array.
Unreadable lines are skipped and counted.

## Limits

- A flaky suite can fake either answer.
- A build error with the change reverted counts as "caught".
- Tests inside a source file (Rust `#[cfg(test)]`) are reverted with it; put the tests that
  prove a change in a test file.
- The static detectors are text heuristics; the report says which check found what.
- A PR can edit the workflow file itself. Revertgate flags it, and branch protection with a
  required check plus CODEOWNERS on `.github/` is what stops it merging.

