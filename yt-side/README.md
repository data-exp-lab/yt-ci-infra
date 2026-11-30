# yt-side files

Reference copies of the files that live in the **yt repo**, not here. GitHub only reads
workflows from the repository they run in, so the canonical versions are:

| copy here | destination in yt | status |
|-----------|-------------------|--------|
| `answer-tests.yml` | `.github/workflows/answer-tests.yml` | new file |
| `nose_runner.py` | `tests/nose_runner.py` | modified; replace the whole file |
| `ci_install.sh` | `tests/ci_install.sh` | modified; replace the whole file |

They are kept here because they are the contract between the yt repo and this
infrastructure: the runner label, the mount paths, the Python version, the status context,
and the tools the job expects on the worker (`gh` for the status steps, `uv`, `libfuse2`),
which `worker/provision.sh` installs. GitHub-hosted runners have `gh` preinstalled; a
self-hosted one does not.
When any of those change, change both copies. During v0/v1 the live copies are on the fork
`chrishavlin/yt`; see `docs/deploy.md` step 5.

## What the workflow does

- Trigger: `workflow_dispatch` only, from the Actions tab or `gh workflow run`. GitHub
  restricts dispatch to users with write access, so that is the whole authorization story:
  untrusted code never reaches the worker unless a maintainer chooses to run it.
- `resolve` (on `ubuntu-latest`, free): turns the `pr` or `ref` input into a SHA and pins it,
  so a later push to the PR does not change what runs. A bad PR number or ref fails here
  before the worker is woken up.
- `answer-tests` (on `[self-hosted, jetstream]`): checks out exactly that SHA, then mirrors
  the nose answer job that `build-test.yaml` used to have: `ci_install.sh` with
  `--extra=full --group=nosetest` on `PYTHON_VERSION`, the nose `collections.Callable`
  patch, `test_data_dir` set from `$YT_TEST_DATA_DIR`, `tests/nose_runner.py` with
  `NUM_WORKERS` sized to the flavor. Uploads the per-group xunit XML and posts a commit status
  `answer-tests` on the SHA so the result appears in the PR's checks. The status is skipped
  when `repo_overlay` names another repo (see "Overlaying the harness").

Dispatch inputs:

| input | meaning |
|-------|---------|
| `pr` | PR number; tests its current head SHA |
| `ref` | any ref or SHA (for bisecting, tags, the last-known-good commit); ignored if `pr` is set |
| `groups` | comma-separated `tests/tests.yaml` answer-test keys to run; blank = everything, `none` = no answer groups |
| `unittests` | boolean, default on. Runs the `other_tests` jobs (unittests and cookbook) together. Untick for answer groups only. Naming groups now also runs them unless unticked; `groups=none` with this unticked fails in the `resolve` job. |
| `store_missing` | boolean, default off. On: a group with no answer store keeps the answers this run generates, and they are the baseline from then on. Off: such a group fails (its generated store is discarded). Either way a group with no store whose datasets are missing is skipped, not failed (the runner sets yt's `strict_requires` so missing data cannot produce an empty store). A group that has a store and is missing a dataset fails its compare pass. |
| `repo_overlay` | `owner/name` whose code is tested; blank = this repo, no overlay. Setting it (even to this repo) overlays the harness, see below. Another repo is "foreign": it needs `pr` or `ref`, `store_missing` is refused in `resolve`, and no commit status is posted. |

The workflow does not know where the data lives. `YT_TEST_DATA_DIR` and the `PATH` entry for
`uv` are exported into the runner's environment by `boot-runner.sh` on the worker, from
`/etc/yt-runner/env`, and jobs inherit that environment. yt itself does not read
`YT_TEST_DATA_DIR`, which is why the run step still calls `yt config set`.

`PYTHON_VERSION` is a job-level env in the workflow. It drives `UV_PYTHON` for the install and
the path of the nose patch. Answer stores on the worker are prefixed `py310_`, so bumping it
means regenerating them (`docs/operations.md`, "Change the Python version the suite runs on").

### Overlaying the harness

With `repo_overlay` set, the job checks out the code from that repo at the resolved SHA, then
replaces `tests/nose_runner.py` and `tests/ci_install.sh` with the versions on the branch the
workflow was dispatched from (fetched with `gh api` at `github.sha`), before the install step.
Everything else, including `tests/tests.yaml`, the test modules and `pyproject.toml`, comes
from the tested SHA. The job summary records `repo@sha` and, when overlaid, where the harness
came from: a fork run with the overlay posts an ordinary commit status, so the summary is the
only record that the harness was swapped.

| `repo_overlay` | code tested | overlay | stores / status |
|---|---|---|---|
| blank | this repo | no | allowed / posted |
| this repo's `owner/name` | this repo | yes | allowed / posted |
| any other `owner/name` | that repo | yes | refused / skipped |

```
gh workflow run answer-tests --ref yt-jetstream-answer-test -f repo_overlay=chrishavlin/yt -f ref=<old-branch>
gh workflow run answer-tests --ref yt-jetstream-answer-test -f repo_overlay=yt-project/yt -f ref=main
gh workflow run answer-tests --ref yt-jetstream-answer-test -f repo_overlay=yt-project/yt -f pr=NNNN
```

A PR from a third-party fork checks out from the base repo: GitHub keeps PR heads fetchable
there (`refs/pull/N/head`). The overlay also hides upstream changes to `nose_runner.py` and
`ci_install.sh`, so a PR that edits them is tested with this branch's copies.

#### Testing a contributor's branch

The workflow lives on the fork; a contributor's branch lives on their own fork. Both cases
below are foreign runs. Dispatch from the fork's Actions tab (answer-tests, Run workflow, "Use
workflow from" `yt-jetstream-answer-test`) or with `gh`.

**The contributor has a PR on yt-project/yt** (preferred): set `repo_overlay=yt-project/yt` and
`pr` to the PR number, leave `ref` blank. `resolve` pins the PR's current head SHA and checkout
fetches it from yt-project/yt via `refs/pull/N/head`, so the contributor's fork does not matter.

| field | value |
|---|---|
| `pr` | `5123` |
| `ref` | blank |
| `groups` | `local_art_004` (blank = all) |
| `store_missing` | unchecked |
| `repo_overlay` | `yt-project/yt` |

```
gh workflow run answer-tests -R chrishavlin/yt --ref yt-jetstream-answer-test \
  -f repo_overlay=yt-project/yt -f pr=5123 -f groups=local_art_004
```

**No PR yet**: point at their fork and branch directly.

| field | value |
|---|---|
| `pr` | blank |
| `ref` | `fix-amrvac-units` (branch or SHA) |
| `groups` | `amrvac` |
| `store_missing` | unchecked |
| `repo_overlay` | `someuser/yt` |

```
gh workflow run answer-tests -R chrishavlin/yt --ref yt-jetstream-answer-test \
  -f repo_overlay=someuser/yt -f ref=fix-amrvac-units -f groups=amrvac
```

Reading the result:

- `store_missing` must stay unchecked; `resolve` fails the run if it is set. A group the branch
  bumps in `tests/tests.yaml` has no store and fails; that is expected.
- No commit status is posted, so nothing shows on the contributor's commit. The result is the
  run page, its job summary (`someuser/yt@<sha>` plus the overlaid harness SHA) and the
  `answer-tests-xunit-upstream-<sha>` artifact.
- Dispatch `repo_overlay=yt-project/yt ref=main` with the same `groups` first. A group red on
  main is baseline drift, not the contributor's change.
- The SHA is pinned at dispatch; if the contributor pushes again, dispatch again.
- The harness is the fork's (`nose_runner.py`, `ci_install.sh`); their `tests/tests.yaml`, test
  modules and `pyproject.toml` are used as-is.
- The default `github.token` can only read public repos outside the fork, so a private
  contributor fork fails in `resolve` or at checkout.

## Changes to the two yt files

**`tests/nose_runner.py`** gets an argument parser and a real exit code; the job list is
otherwise built exactly as before.

| flag | env fallback | effect |
|------|--------------|--------|
| `--groups a,b` | `YT_TEST_GROUPS` | run only those `answer_tests` keys; unknown keys exit nonzero before anything runs. `none` (alone) runs no answer groups |
| `--unittests` / `--no-unittests` | `YT_UNITTESTS` | run the `other_tests` jobs (unittests and cookbook) together. Default: yes, unless real groups are named with `--groups` |
| `--store-missing` / `--no-store-missing` | `YT_STORE_MISSING` | keep the stores generated for groups that have none (default off: those groups fail). `docs/operations.md`, "Answer stores" |
| `--num-workers N` | `NUM_WORKERS` | parallel nose processes (default 6) |

The filter is applied in memory; `tests/tests.yaml` is never rewritten. The unittests job
still excludes every answer test from the full file, not just the selected groups. Each
`nose.run` result is collected and the script exits 1 naming the failed runs, so the workflow
step fails without parsing xunit XML. (Upstream always exits 0.) Groups whose datasets are
missing are listed as skipped. In a full run they do not affect the exit code; when `--groups`
names them, the run fails, so a new group dispatched by name before its data is seeded is red
rather than a quiet skip. With `--groups none --no-unittests` there is nothing to run and the script exits 1 before starting any worker.

The install step passes `--reinstall-package yt`. yt's editable install compiles its Cython
extensions in place in the source tree; on a self-hosted runner the work directory persists
between jobs, checkout's clean removes those `.so` files, and uv reuses its cached build
without recompiling (`ModuleNotFoundError: yt.geometry.selection_routines` on the second run).
Forcing the rebuild costs a Cython compile per job and is also what makes a `.pyx` change in a
PR take effect.

**`tests/ci_install.sh`** skips its `sudo apt-get` step when `YT_CI_SKIP_SYSTEM_DEPS=1`. The
worker has `libfuse2` from `worker/provision.sh` and the runner user has no sudo. The variable
is unset in every existing workflow, so GitHub-hosted jobs are unchanged.

## Running it by hand on the worker

From a yt checkout as the `runner` user (cwd must be readable by `runner`, see the uv gotcha
in `docs/deploy.md`):

```
. /etc/yt-runner/env
export PATH="$HOME/.local/bin:$PATH" MPLCONFIGDIR=tests
sync_args="--extra=full --group=nosetest" UV_PYTHON=3.10 YT_CI_SKIP_SYSTEM_DEPS=1 source tests/ci_install.sh
find .venv/lib/python3.10/site-packages/nose -name '*.py' -exec sed -i -e 's/collections.Callable/collections.abc.Callable/g' '{}' ';'
uv run --no-sync yt config set --local yt test_data_dir "$YT_TEST_DATA_DIR"
uv run --no-sync yt config set --local yt supp_data_dir "$YT_TEST_DATA_DIR/supp_data"
uv run --no-sync python tests/nose_runner.py --groups local_art_004
```
