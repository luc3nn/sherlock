# Finding #2 PoC: mutable action ref (`@main`)

`uses: sdushantha/github-action-push-to-another-repository@main`
(`.github/workflows/update-site-list.yml:36`) pins a third-party action to a
mutable branch. Whoever can push to that branch controls code that runs inside
this repository's workflow, with `SSH_DEPLOY_KEY` and `API_TOKEN_GITHUB`
(`:38-39`) in its environment, and no commit in this repository has to change.

## PoC layout

| branch | role | commit |
| --- | --- | --- |
| `poc/action-main` | stands in for the third-party action's default branch; holds `.github/actions/canary/action.yml` | see below |
| `poc/finding2` | the caller; `.github/workflows/poc-finding2.yml` uses the action via `@poc/action-main` | see below |

Results are recorded below once the live runs complete.

## Method

1. `poc/finding2` references `luc3nn/sherlock/.github/actions/canary@poc/action-main`.
2. Run 1: action code = v1 (prints slot lengths + 4-char prefix, `exit 0`).
3. Push a commit to `poc/action-main` that changes only the action code (v2:
   prints the full fake values, `exit 1`).
4. Run 2: same caller commit, same workflow blob, same ref string — different
   behaviour and a different conclusion.

## Why fake creds

The two env slots are filled with literal fakes
(`FAKE-DEPLOY-KEY-CANARY-...`, `ghp_FAKECANARY...`) rather than
`secrets.SSH_DEPLOY_KEY` / `secrets.API_TOKEN_GITHUB`. GitHub only masks
registered secrets, so the literals render in the job summary: the read and
publish path becomes visible without ever touching luc3nn's real deploy key or
API token. In the real workflow those same slots are populated from
`secrets.*` at `.github/workflows/update-site-list.yml:38-39`, so the action
would read the real values through exactly the same environment variables.
