# Phase 0 — primitive verification results

Captured 2026-08-30 against `pbkimdev/runtime-scheduler-lab` (public) and the
public callee in `pbkimdev/runtime-scheduler`. All runs are on GitHub-hosted
runners. `ImageOS=ubuntu24` means `ubuntu-24.04` (what `ubuntu-latest` resolves
to today); `ImageOS=ubuntu22` means `ubuntu-22.04`.

Job `labels` values below come from `GET /repos/{owner}/{repo}/actions/runs/{id}/jobs`.
Note that `gh run view --json jobs` does **not** expose a `labels` field; only the
REST jobs API does.

| ID | Outcome | Run URL(s) | Observation |
|---|---|---|---|
| E1 | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304840905 | `runs-on: ${{ vars.TEST_LABEL }}` with `TEST_LABEL=ubuntu-latest` ran. Jobs API: `name=probe conclusion=success labels=['ubuntu-latest']`. Log: `ImageOS=ubuntu24 runner.name=GitHub Actions 1000000436 runner.os=Linux runner.arch=X64`. A bare `vars.X` expands in `runs-on`. |
| E2 (missing) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304842068 | `runs-on: ${{ vars.MISSING \|\| 'ubuntu-latest' }}`. Jobs API: `name=missing conclusion=success labels=['ubuntu-latest']`. Log: `job=missing ImageOS=ubuntu24`. |
| E2 (empty) | inconclusive | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304842068 | GitHub **refuses** empty variable values. `gh api -X POST repos/pbkimdev/runtime-scheduler-lab/actions/variables -f name=SET_TO_EMPTY -f value=""` returned `{"message":"Variable value cannot be empty.","documentation_url":"https://docs.github.com/rest/actions/variables#create-a-repository-variable","status":"422"}`. `SET_TO_EMPTY` therefore never existed, so the `empty` job is indistinguishable from the `missing` job: `name=empty conclusion=success labels=['ubuntu-latest']`, log `job=empty ImageOS=ubuntu24`. The empty-string case is untested because the platform cannot represent it. |
| E2 (label) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304842068 | `SET_TO_LABEL=ubuntu-22.04`. Jobs API: `name=label conclusion=success labels=['ubuntu-22.04']`. Log: `job=label ImageOS=ubuntu22`. |
| E2 (text) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304842068 | `\|\|` returns the operand, not a boolean. Log lines: `SET_TO_LABEL_resolved=[ubuntu-22.04]`, `MISSING_resolved=[ubuntu-latest]`, `SET_TO_EMPTY_resolved=[ubuntu-latest]`, `raw_SET_TO_EMPTY=[]`, `raw_MISSING=[]`. An undefined `vars.X` renders as the empty string and is falsy. |
| E3 | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304843422 | `ROUTE_JSON=["ubuntu-22.04"]`, `runs-on: ${{ fromJSON(vars.ROUTE_JSON) }}`. No parse error. Jobs API: `name=probe conclusion=success labels=['ubuntu-22.04']`. Log: `ImageOS=ubuntu22`. A JSON array in a variable is a usable label-list source. |
| E4a | verified (shape A viable) | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304844667 | **`needs.<job>.outputs` survives a failed job.** Graph 1 (`a_sets_then_fails`, `conclusion=failure`): `b` → `conclusion=skipped` (its `outputs.x == ''` guard was false), `c` printed `graph1 c x=[set]`. Graph 2 (`a_fails_before_output`, `conclusion=failure`): `b2` → `conclusion=success`, printed `graph2 b2 RAN x=[]`; `c2` printed `graph2 c2 x=[]`. So an output written before the failure is readable downstream; one never written reads as empty. Both criteria for shape A hold. |
| E4b | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304845747 | `a conclusion=failure`; `b` (`if: always() && needs.a.result == 'failure'`) → `conclusion=success`, log `b RAN result=failure`. Control: `a_ok conclusion=success`, `b_ok conclusion=skipped`. |
| E4c (`pass`) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304850878 | `primary conclusion=success`, `fallback conclusion=skipped`, `verdict conclusion=success`. Log: `report: work_outcome=[success]` then `VERDICT primary.result=success primary.work_outcome=[success] fallback.result=skipped` / `verdict: ok`. |
| E4c (`workload_fail`) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304945059 | `continue-on-error: true` kept the job green while surfacing the workload failure. `primary conclusion=success`, `fallback conclusion=skipped`, `verdict conclusion=failure`. Log: `work: failing the workload`, `report: work_outcome=[failure]`, `VERDICT primary.result=success primary.work_outcome=[failure] fallback.result=skipped`, `verdict: workload failed`, `##[error]Process completed with exit code 1.` |
| E4c (`infra_fail`) | verified with deviation | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304950396 | Job-level routing worked as designed, but `work_outcome` was **not empty**. `primary conclusion=failure`, `fallback conclusion=success`, `verdict conclusion=success`. Log: `pre: simulating a job dying before the work step`, `report: work_outcome=[skipped]`, `fallback RAN ImageOS=ubuntu24`, `VERDICT primary.result=failure primary.work_outcome=[skipped] fallback.result=success`, `verdict: ok`. Because `report` carries `if: always()`, it still ran after `pre` failed and captured `steps.work.outcome == 'skipped'`. See Surprises. |
| E10 (fork PR) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33305004160 (PR #1) | **Repository variables are not exposed to fork pull requests.** Log: `TEST_LABEL=[]`, `head_repo=paulbkim-dev/runtime-scheduler-lab fork=true`, `event=pull_request ImageOS=ubuntu24`. Jobs API: `name=probe conclusion=success labels=['ubuntu-latest']` — the job only landed anywhere because of the `\|\| 'ubuntu-latest'` fallback. The run needed **no** manual approval: `event=pull_request status=completed conclusion=success head_repository=paulbkim-dev/runtime-scheduler-lab`. |
| E10 (same-repo control) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33305008040 (PR #2) | Log: `TEST_LABEL=[ubuntu-latest]`, `head_repo=pbkimdev/runtime-scheduler-lab fork=false`, `event=pull_request ImageOS=ubuntu24`. Jobs API: `labels=['ubuntu-latest']`. The variable is present on a same-repo PR, confirming the fork case is a fork restriction and not a general `pull_request` restriction. |
| E11a (a-public) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304847112 | A public org repo **can** call a public reusable workflow in a sibling org repo. `uses: pbkimdev/runtime-scheduler/.github/workflows/lab-linux-probe.yml@main` resolved and executed; job `name=call / probe conclusion=success`. No policy error was emitted. |
| E11b (run 1) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304847112 | Lab `LAB_ROUTE=ubuntu-22.04`; `pbkimdev/runtime-scheduler` had no `LAB_ROUTE`. Callee log: `LAB_ROUTE=[ubuntu-22.04] repo=pbkimdev/runtime-scheduler-lab ImageOS=ubuntu22`. Jobs API: `labels=['ubuntu-22.04']`. `vars` inside a called reusable workflow resolves in the **caller's** repository context, and `github.repository` is also the caller. |
| E11b (run 2) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304955892 | With `LAB_ROUTE=ubuntu-24.04` additionally set on `pbkimdev/runtime-scheduler`, the callee still printed `LAB_ROUTE=[ubuntu-22.04] repo=pbkimdev/runtime-scheduler-lab ImageOS=ubuntu22` and the jobs API still reported `labels=['ubuntu-22.04']`. The caller's value wins; the callee repo's own variable is invisible. The `runtime-scheduler` variable was deleted afterwards. |
| E14 (binding) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304848403 | `runs-on` is bound at run creation. With `QUEUE_LABEL=lab-no-such-runner` the job sat at `status=queued conclusion=None labels=['lab-no-such-runner']`. `QUEUE_LABEL` was changed to `ubuntu-latest` at 09:48:51Z; polls at 09:50:59, 09:51:19, 09:51:40, 09:52:00, 09:52:21 and 09:52:41 every one returned `status=queued conclusion=None labels=['lab-no-such-runner']`. The queued job never picked up the new value and never started. Cancelled afterwards: `{"conclusion":"cancelled","status":"completed"}`. |
| E14 (fresh run) | verified | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33305146862 | A new dispatch with `QUEUE_LABEL=ubuntu-latest` picked up the new value immediately: `status=completed conclusion=success labels=['ubuntu-latest'] runner=GitHub Actions 1000000461`, log `ImageOS=ubuntu24`. |
| E15 | contradicted | https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304849582 | **A re-run re-evaluates the variable; it does not reuse the original attempt's label.** Attempt 1 with `RERUN_LABEL=ubuntu-22.04`: `conclusion=failure labels=['ubuntu-22.04'] runner=GitHub Actions 1000000447`. `RERUN_LABEL` was then set to `ubuntu-24.04` and `POST /actions/runs/33304849582/rerun-failed-jobs` was called. Attempt 2 (`/attempts/2/jobs`): `name=probe conclusion=success labels=['ubuntu-24.04'] runner=GitHub Actions 1000000457`. The re-run landed on **ubuntu-24.04 (the new value)**, so the job's own guard (`exit 1` when `ImageOS=ubuntu22`) no longer tripped. |
| E16 | verified | run 1 https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304919643 · run 2 https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304927505 · run 3 https://github.com/pbkimdev/runtime-scheduler-lab/actions/runs/33304937468 | `concurrency: {group: e16, cancel-in-progress: false}` keeps a pending slot of depth one. Snapshot right after the third dispatch: run 1 (`createdAt 09:47:47Z`) `in_progress`, run 2 (`09:48:02Z`) `pending`, run 3 (`09:48:16Z`) `queued`. Final: run 1 `completed success`, run 2 `completed cancelled`, run 3 `completed success`. Run 3 displaced run 2 in the pending slot and run 2 ended cancelled, exactly as predicted. |

## Surprises

- **GitHub will not store an empty variable value.** `POST .../actions/variables`
  with `value=""` returns HTTP 422 `Variable value cannot be empty.` The
  "variable set but empty" state that E2 was meant to probe is not reachable
  through the REST API, so that branch of the design cannot be exercised and the
  empty-string case remains untested.
- **E4c `infra_fail` produced `work_outcome=[skipped]`, not an empty string.**
  The brief expected the output to be empty when the job dies before the work
  step. Because the `report` step is `if: always()`, it still executed after
  `pre` failed and recorded `steps.work.outcome == 'skipped'`. Any consumer that
  distinguishes "no work happened" by testing `== ''` will be wrong here; it must
  test for `'skipped'` (or for `needs.primary.result == 'failure'`) instead. This
  also independently reconfirms the E4a finding that outputs survive a failed job.
- **E14 and E15 disagree about when `runs-on` is bound, and that is the sharpest
  result in this batch.** A run that is already queued keeps the label it was
  created with, indefinitely (E14: still `lab-no-such-runner` almost four minutes
  after the variable changed). But `rerun-failed-jobs` re-evaluates the
  expression against the variable's *current* value (E15: attempt 1 on
  `ubuntu-22.04`, attempt 2 on `ubuntu-24.04`). A re-run is therefore not a
  replay of the original allocation decision, and any design that treats "re-run
  the failed job" as idempotent routing is unsound.
- **The fork PR ran without a manual approval gate.** The fork
  (`paulbkim-dev/runtime-scheduler-lab`) belongs to an account with access to the
  upstream org, so the usual first-time-contributor approval prompt did not
  appear. This means E10 confirms the *variable* restriction but does **not**
  exercise the approval path an untrusted outside contributor would hit.
- **Variables are silently absent on fork PRs rather than failing loudly.** The
  fork run printed `TEST_LABEL=[]` and still succeeded, because
  `|| 'ubuntu-latest'` caught it. Without that fallback the `runs-on` would have
  resolved to the empty string. A routing scheme built on `vars` needs a literal
  default or fork PRs will break in a way that is easy to miss.
- **`gh run view --json jobs` has no `labels` field.** Reading the labels a job
  was actually allocated against requires the REST jobs API
  (`gh api repos/.../actions/runs/<id>/jobs`). Worth knowing for any tooling that
  wants to audit allocation after the fact.

## Artifacts left behind

Repository variables on `pbkimdev/runtime-scheduler-lab` (final values):

| Variable | Final value |
|---|---|
| `TEST_LABEL` | `ubuntu-latest` |
| `SET_TO_LABEL` | `ubuntu-22.04` |
| `ROUTE_JSON` | `["ubuntu-22.04"]` |
| `QUEUE_LABEL` | `ubuntu-latest` (started as `lab-no-such-runner`) |
| `RERUN_LABEL` | `ubuntu-24.04` (started as `ubuntu-22.04`) |
| `LAB_ROUTE` | `ubuntu-22.04` |

`SET_TO_EMPTY` was never created — GitHub rejected it.

Other artifacts:

- Fork `paulbkim-dev/runtime-scheduler-lab`, kept in place as instructed. It
  holds branch `fork-pr-probe`.
- Branch `same-repo-pr-probe` in the lab repo, plus `same-repo-probe.txt` on it.
- PR #1 (fork PR probe) and PR #2 (same-repo control) — both **closed**, neither
  merged.
- `pbkimdev/runtime-scheduler` holds only `.github/workflows/lab-linux-probe.yml`
  and a one-line `README.md`. Its temporary `LAB_ROUTE` variable was deleted; the
  repo now has no variables.
- The E14 run 33304848403 was cancelled (the only cancellation performed). No
  runs were left in flight: a final sweep of the last 30 runs reported
  `total=18 live=0`.
