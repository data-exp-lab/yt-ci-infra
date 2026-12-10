# yt-ci-infra

Infrastructure for running yt's full answer-test suite on demand on [Jetstream2](https://jetstream-cloud.org/),
against the ~200 GB benchmark dataset collection, without paying for an idle big VM.

Jetstream2 bills by instance state, not CPU use, and shelved instances cost nothing. So: one tiny
always-on **controller** watches the yt repo's Actions queue, and one big **worker** stays shelved
until a job needs it. The worker registers as an ephemeral GitHub runner, takes one job, and exits;
the controller shelves it again after a grace period.

The workflow file and the test-runner script live in the yt repo. This repo only knows how to wake
a machine and hand it a runner config.

```
 GitHub (yt repo)                      Jetstream2 allocation
 maintainer dispatches (Actions tab)   ┌──────────────────────────────────────┐
   │                                   │ private network, outbound-only       │
   ▼                                   │  ┌──────────────┐   OpenStack API    │
 resolve job (ubuntu-latest)           │  │ controller   │──────────────┐     │
   │ pins the SHA to test              │  │ m3.tiny      │              ▼     │
   ▼                                   │  │ always on    │  unshelve / shelve │
 answer-tests job queued               │  │ floating IP  │              │     │
 runs-on: [self-hosted, jetstream]     │  └──────┬───────┘              ▼     │
   │  (controller polls)               │         │ jitconfig   ┌──────────────┐│
   └──────────────────────────────────▶│         └────────────▶│ worker m3.xl ││
   ▲ runner registers, runs one job    │                       │ shelved idle ││
   └───────────────────────────────────────────────────────────│ ephemeral    ││
                                       │                       └──────┬───────┘│
                                       │                       ┌──────▼───────┐│
                                       │                       │ data volumes ││
                                       │                       │ datasets:    ││
                                       │                       │  read-only   ││
                                       │                       │ answers:     ││
                                       │                       │  read-write  ││
                                       │                       └──────────────┘│
                                       └──────────────────────────────────────┘
```

## Layout

| path | runs on | what |
|------|---------|------|
| `controller/` | m3.tiny | Python service: reconcile loop, idle shelver, runner-config endpoint. `uv`-managed. |
| `worker/` | m3.xl | One-time provisioning and the per-boot script that mounts volumes and runs one job. |
| `infra/` | your laptop / the worker | `openstack` CLI script to create everything; dataset list extractor; volume seeding; networking and security-group rationale. |
| `docs/deploy.md` | | Standing it up from nothing, once per allocation. Ends with the first-run checklist; an appendix covers standing it up against a fork. |
| `docs/operations.md` | | Recurring tasks: rotate credentials, rebuild the worker, force a shelve, find logs. |
| `docs/yt-contract.md` | | What the workflow in yt-project/yt expects of the worker, and the dispatch inputs. The workflow itself lives in yt. |

## Controller in one screen

These run on the controller instance, after SSHing in, as the `yt-controller` service user with
`/etc/yt-controller/env` loaded (see `docs/deploy.md` step 4 for the invocation). `run` and
`serve` are what systemd runs and only make sense there, since the worker reaches the endpoint
over the private network. The rest only call out to the GitHub and OpenStack APIs, so they also
work from a laptop that has the token and `clouds.yaml`, which is handy for a `--dry-run`.

```
yt-controller status                 # queue depth, runner busy, worker state, what it would do
yt-controller reconcile-once --dry-run
yt-controller run                    # what the systemd service runs: loop + endpoint
yt-controller idle-shelver           # timer-driven backstop, independent of the loop
yt-controller shelve | unshelve      # manual, waits for the transition
```

The decision is a pure function of (queued jobs, runner busy, worker status, idle time); see
`controller/src/yt_controller/reconcile.py` and its tests. Secrets live in `/etc/yt-controller/env`
(template: `controller/env.example`), never in this repo. The worker holds no secrets at all.

## Development

```
cd controller
uv sync
uv run pytest -q
uv run ruff check src tests
```

Nothing here talks to a live cloud except the `openstack.py` and `github.py` clients, which are
exercised by `yt-controller status` once credentials exist.

## License

BSD 3-Clause, see `LICENSE`.
