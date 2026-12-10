# The contract with the yt repo

The answer-test job is defined in **yt-project/yt**, not here. GitHub only reads workflows
from the repository they run in. Three files there depend on this infrastructure:

| file in yt (`main`) | role |
|---------------------|------|
| [`.github/workflows/answer-tests.yml`](https://github.com/yt-project/yt/blob/main/.github/workflows/answer-tests.yml) | the dispatch-only workflow that runs on the worker |
| [`tests/nose_runner.py`](https://github.com/yt-project/yt/blob/main/tests/nose_runner.py) | runs the nose answer groups and unittests; group filter, exit code, store handling |
| [`tests/ci_install.sh`](https://github.com/yt-project/yt/blob/main/tests/ci_install.sh) | installs deps and yt; skips `sudo apt-get` when `YT_CI_SKIP_SYSTEM_DEPS=1` |

This page lists what each side expects of the other. If one of these changes, change both
sides together. Read the files in yt for anything else; this page does not copy them.

## What the workflow expects of the worker

| item | yt side | this repo |
|------|---------|-----------|
| runner label | `runs-on: [self-hosted, jetstream]` | `RUNNER_LABEL` in `/etc/yt-controller/env` (`controller/env.example`) |
| dataset location | reads `$YT_TEST_DATA_DIR` from the runner environment; fails if it is unset | `worker/boot-runner.sh` exports it from `/etc/yt-runner/env` |
| supplementary data | sets `supp_data_dir` to `$YT_TEST_DATA_DIR/supp_data` | `infra/datasets.json` entries with `unpack_to: supp_data` (`operations.md`, "Dataset pre-flight") |
| answer stores | `nose_runner.py` hardcodes `<test_data_dir>/answers` | the symlink `/mnt/yt-data/answers` → `/mnt/yt-answers/answers` (`infra/seed-data-volume.sh`) |
| Python | `PYTHON_VERSION` job env (`3.10`); stores are prefixed `py310_` | `worker/provision.sh` installs the interpreter (`operations.md`, "Change the Python version the suite runs on") |
| `uv` | `uv run`, `ci_install.sh` | installed for the `runner` user by `provision.sh`; `boot-runner.sh` puts it on `PATH` |
| `gh` | status steps call `gh api .../statuses` | installed by `provision.sh` (GitHub-hosted runners have it; self-hosted ones do not) |
| system libraries | `YT_CI_SKIP_SYSTEM_DEPS=1`, since the runner user has no sudo | `libfuse2` installed by `provision.sh` |
| parallelism | `NUM_WORKERS = nproc - 2` | the worker flavor |

The commit status context is `answer-tests`. It is posted on the tested SHA, so it appears in
the PR's checks.

## Dispatch inputs

The workflow runs only on `workflow_dispatch`. GitHub restricts dispatch to users with write
access, so untrusted code reaches the worker only when a maintainer chooses to run it.

| input | meaning |
|-------|---------|
| `pr` | PR number; tests its current head SHA |
| `ref` | any ref or SHA (for bisecting, tags, the last-known-good commit); ignored if `pr` is set |
| `groups` | comma-separated `tests/tests.yaml` answer-test keys; blank = everything, `none` = no answer groups |
| `unittests` | default on; runs the `other_tests` jobs (unittests and cookbook). `groups=none` with this unticked fails in `resolve` |
| `store_missing` | default off; a group with no store keeps the answers this run generates (`operations.md`, "Answer stores") |

The `resolve` job runs on `ubuntu-latest` and pins the SHA, so a bad `pr` or `ref` fails there
before the worker is woken. A later push to the PR does not change what runs.

The workflow steps always come from the branch chosen in "Use workflow from". `pr` and `ref`
only choose the code that is checked out. To try a change to the workflow itself, push a branch
to yt-project/yt and dispatch from it; a branch on a fork does not appear in that dropdown.

## `nose_runner.py` by hand

The workflow passes everything through environment variables; the flags are for manual runs.

| flag | env fallback | effect |
|------|--------------|--------|
| `--groups a,b` | `YT_TEST_GROUPS` | only those `answer_tests` keys; unknown keys exit nonzero before anything runs. `none` alone runs no answer groups |
| `--unittests` / `--no-unittests` | `YT_UNITTESTS` | the `other_tests` jobs. Default: yes, unless real groups are named |
| `--store-missing` / `--no-store-missing` | `YT_STORE_MISSING` | keep stores generated for groups that have none (default off: those groups fail) |
| `--num-workers N` | `NUM_WORKERS` | parallel nose processes (default 6) |

It exits 1 naming the failed runs. A group whose datasets are missing is skipped in a full
run. When `--groups` names that group, the run fails instead.

From a yt checkout on the worker, as the `runner` user (cwd must be readable by `runner`, see
the uv gotcha in `deploy.md`):

```
. /etc/yt-runner/env
export PATH="$HOME/.local/bin:$PATH" MPLCONFIGDIR=tests
sync_args="--extra=full --group=nosetest --reinstall-package yt" UV_PYTHON=3.10 YT_CI_SKIP_SYSTEM_DEPS=1 source tests/ci_install.sh
find .venv/lib/python3.10/site-packages/nose -name '*.py' -exec sed -i -e 's/collections.Callable/collections.abc.Callable/g' '{}' ';'
uv run --no-sync yt config set --local yt test_data_dir "$YT_TEST_DATA_DIR"
uv run --no-sync yt config set --local yt supp_data_dir "$YT_TEST_DATA_DIR/supp_data"
uv run --no-sync python tests/nose_runner.py --groups local_art_004
```

`--reinstall-package yt` is needed on a persistent work directory. yt's editable install
compiles its Cython extensions in place, checkout's clean removes the `.so` files, and uv
reuses its cached build without recompiling. The result is
`ModuleNotFoundError: yt.geometry.selection_routines` on the second run.
