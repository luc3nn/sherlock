# Finding #2 PoC: mutable action ref (`@main`)

The real workflow pins a third-party action to a mutable branch:
`uses: sdushantha/github-action-push-to-another-repository@main` at
`.github/workflows/update-site-list.yml:36`, with `SSH_DEPLOY_KEY` and
`API_TOKEN_GITHUB` handed to that action at `:38-39`. Because the ref is a
branch, whoever can push to the action repository's `main` controls the code
that runs next to those secrets — no commit, review, or diff in this repository
is required to change what executes.

This PoC reproduces exactly that shape inside `luc3nn/sherlock` with dedicated
`poc/*` branches, using the same repository as the "third-party action" so no
external repo is touched.

## Branches and commits

| branch | role | head commit |
| --- | --- | --- |
| `poc/action-main` | stands in for the third-party action's default branch; holds `.github/actions/canary/action.yml` | v1 `914dfd37a8928a940404570245bee265b8abc904` → v2 `7fe27764997a638badd98fc6d422c6b1a6a1bf62` |
| `poc/finding2` | the caller; `.github/workflows/poc-finding2.yml` uses the action via `@poc/action-main` | run 1 `f1cae2efaea4767168319eec3ab884a4b8b857d7`, run 2 `ba1e0793e8ff74f7d6a45721797fda86aaaf6499` |

The two action commits are parent/child: `7fe2776` has parent `914dfd3` and
changes only `.github/actions/canary/action.yml`.

## Results

| run id | caller sha | action ref sha | conclusion | observable evidence |
| --- | --- | --- | --- | --- |
| [47712974634](https://github.com/luc3nn/sherlock/actions/runs/47712974634) | `f1cae2e` | `914dfd3` (v1) | **success** | step "Call the action through a mutable branch ref" → `success`; summary shows slot lengths and 4-char prefixes only |
| [47713072574](https://github.com/luc3nn/sherlock/actions/runs/47713072574) | `ba1e079` | `7fe2776` (v2) | **failure** | the *same* step → `failure`; summary publishes the caller's env values verbatim, then `exit 1` |

The caller workflow is byte-identical across both runs: its git blob is
`8c8d315367652588676926b6d75c22fb392148f6` in both commits
(`f1cae2e:.github/workflows/poc-finding2.yml` == `ba1e079:...`), and the
`uses:` string still reads `...canary@poc/action-main`. The only tree change
between the two caller commits is the one-line `poc/finding2/.trigger` file,
which exists solely to produce a second `push` event: unauthenticated
`POST .../actions/runs/{id}/rerun` returns `401 Requires authentication`, and
`workflow_dispatch` likewise needs a token.

Action file blobs: v1 `4c5856f006bc1d9760ae7afc85d33c723aceb472`, v2
`c36b96014d9da0db94b96d1d6824e3a42f590754`.

Runs 1 and 2 are the proof. Any later push to this branch (including this
README commit) re-runs the same workflow blob against the still-v2 action and
fails the same way; that is expected and does not change the comparison.

### What the action does

- **v1** (commit A): prints `canary v1`; writes a summary table with the
  length and first four characters of `SSH_DEPLOY_KEY` and `API_TOKEN_GITHUB`,
  plus whether `secrets.GITHUB_TOKEN` resolved; `exit 0`.
- **v2** (commit B): prints `canary v2`; writes
  `EXFIL-SIMULATION: <value>` lines containing the full values it was given;
  `exit 1`.

The action is a composite action (`runs.using: composite`), makes no network
calls, and writes nothing outside `$GITHUB_STEP_SUMMARY`.

## Why fake creds

The caller fills the two env slots with literal fakes
(`FAKE-DEPLOY-KEY-CANARY-5f3a9c1e-donotuse`, `ghp_FAKECANARY...`). GitHub only
masks registered secrets, so these literals render in the job summary: the
read-and-publish path becomes visible without ever touching luc3nn's real
`SSH_DEPLOY_KEY` or `API_TOKEN_GITHUB`. In the real workflow the same two
slots are populated from `secrets.*` at
`.github/workflows/update-site-list.yml:38-39`, so a substituted action would
read the real values through exactly the same environment variables.

`GITHUB_TOKEN_PROBE: ${{ secrets.GITHUB_TOKEN != '' }}` is passed the same way
and only ever exposes the boolean, never the token.

## Reproduce / inspect

```bash
# both PoC branches
git ls-remote origin 'refs/heads/poc/*'

# runs on the caller branch, newest first
curl -s 'https://api.github.com/repos/luc3nn/sherlock/actions/runs?branch=poc/finding2' \
  | jq -r '.workflow_runs[] | "\(.id) \(.head_sha) \(.conclusion)"'

# per-step conclusions for one run
curl -s 'https://api.github.com/repos/luc3nn/sherlock/actions/runs/47712974634/jobs' \
  | jq -r '.jobs[].steps[] | "\(.number) \(.name) -> \(.conclusion)"'

# caller workflow blob must be identical at both caller commits
git rev-parse f1cae2e:.github/workflows/poc-finding2.yml \
              ba1e079:.github/workflows/poc-finding2.yml

# action history behind the mutable ref
git log --oneline origin/poc/action-main
git log --oneline origin/poc/finding2
```

Anonymous API access to run metadata works; `.../actions/runs/{id}/logs`
returns `403` without authentication, so the public machine-readable signal is
the run/job conclusion. The job summary text is visible at the run URL above.

## Cleanup

```bash
git push origin --delete poc/action-main poc/finding2
```

## What this proves and does not prove

Proves:

- A `uses:` ref pointing at a branch is code substitution at a distance: the
  caller's workflow, its blob SHA, and its `uses:` string never changed, yet
  the executed code changed from "print lengths, exit 0" to "publish values,
  exit 1", and the public run conclusion flipped from success to failure.
- Whatever the caller places in the step's `env:` — including
  `secrets.SSH_DEPLOY_KEY` / `secrets.API_TOKEN_GITHUB` in the real workflow —
  is readable by the action and can be written to the job summary, i.e. the
  secret slots are reachable by the substituted code.

Does not prove:

- Exfiltration of luc3nn's real deploy key or API token. That was deliberately
  not attempted; only literal fakes were used, and no network calls were made.
- Anything about the real action repository's security. It was read via the
  public API only (`runs.using: docker`, image `Dockerfile`, default branch
  `main`, last push 2024-06-20) and never cloned or executed.
- That the real workflow would succeed if run: it additionally requires the
  `output/` directory from `devel/site-list.py`, and its final step would push
  to `sherlock-project/sherlockproject.xyz` with live credentials.
