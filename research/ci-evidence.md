# Research: CI evidence available from GitHub (ticket #4)

Question: what evidence does GitHub expose that can answer "CI green" for a specific PR
revision, deterministically? Scope is evidence and a candidate model; the product decision
belongs to ticket #8.

Method: GitHub's own documentation and its published GraphQL schema only, accessed
2026-12-02. GitHub docs currently show `X-GitHub-Api-Version: 2026-03-10` in every REST
example ([check runs](https://docs.github.com/en/rest/checks/runs)), so field names below are
the 2026-03-10 surface. Where a statement is my inference rather than documented text it is
marked **[INFERENCE]**.

## 1. Two independent evidence channels

GitHub has two distinct status-check types, and a complete evidence model must read both
([Status checks](https://docs.github.com/en/pull-requests/reference/status-checks)):

| Channel | Detail | Produced by | Read with |
| --- | --- | --- | --- |
| Check runs / check suites | Output, annotations, per-job granularity | GitHub Apps, including GitHub Actions | `GET /repos/{o}/{r}/commits/{ref}/check-runs`, `.../check-suites` |
| Commit statuses | `context` → `state`, no app identity | External services and integrations | `GET /repos/{o}/{r}/commits/{ref}/status`, `.../statuses` |

Documented facts that constrain any design:

- "GitHub Actions generates checks, not commit statuses, when workflows are run", and the PR
  **Checks** tab is populated only from checks, not commit statuses
  ([Status checks](https://docs.github.com/en/pull-requests/reference/status-checks)).
- Statuses carry `state` ∈ `error`, `failure`, `pending`, `success` plus a `context` string;
  the combined status endpoint returns `failure` if any context is `error`/`failure`,
  `pending` **if there are no statuses or a context is pending**, `success` if the latest
  status for all contexts is `success`
  ([Commit statuses](https://docs.github.com/en/rest/commits/statuses#get-the-combined-status-for-a-specific-reference)).
  So an empty status list reads as `pending`, never as green — but that also means "no status
  channel configured" and "CI not started" are indistinguishable on the status channel alone.
- "Anyone with write permissions to a repository can set the state for any status check in the
  repository" ([Status checks](https://docs.github.com/en/pull-requests/reference/status-checks));
  for checks, `check_run.app.id` / `app.slug` records the producer, for statuses no app field
  exists in the API response ([Commit statuses schema](https://docs.github.com/en/rest/commits/statuses)).
- If a required name exists as *both* a check and a commit status, "both must pass when that
  name is required" ([Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
  Name-keyed evaluation must therefore not collapse the two channels.

## 2. Vocabulary: statuses vs conclusions

A check run has a `status` and, once `completed`, a `conclusion`. The API `status` enum is
`queued`, `in_progress`, `completed`, `waiting`, `requested`, `pending`; `conclusion` is
`success`, `failure`, `neutral`, `cancelled`, `skipped`, `timed_out`, `action_required`,
`stale`, or `null`
([Check runs](https://docs.github.com/en/rest/checks/runs)).
GitHub's own table adds the UI-only status `expected` ("waiting for a status to be reported")
and documents that `stale` is set only by GitHub ("took too long")
([Status checks](https://docs.github.com/en/pull-requests/reference/status-checks)).

Only these conclusions satisfy a required check: `success`, `skipped`, `neutral`
([About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging):
"Required status checks must have a `successful`, `skipped`, or `neutral` status"; confirmed
verbatim as "Successful check statuses are `success`, `skipped`, and `neutral`" in
[Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
`neutral` and `skipped` are "treated as a success for dependent checks in GitHub Actions"
([Status checks](https://docs.github.com/en/pull-requests/reference/status-checks)).
A skipped *job* reports success; a workflow skipped by path/branch filtering leaves its
checks **pending**, and "a job that is skipped will report its status as 'Success'"
([Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).

Check *suites* add one conclusion check runs cannot have: `startup_failure`, and may also be
`stale` ([Check suites schema](https://docs.github.com/en/rest/checks/suites)). Suite status is
`queued`/`in_progress`/`completed`/`waiting`/`requested`/`pending` or `null`.

`action_required` means "the check run provided required actions upon its completion"
([Status checks](https://docs.github.com/en/pull-requests/reference/status-checks)) — a
human-action state, not a code failure.

## 3. How required checks are configured (and how to read that config)

Two mechanisms, both readable by the App:

- **Branch protection**: `GET /repos/{o}/{r}/branches/{branch}/protection` →
  `required_status_checks.strict`, `.contexts[]` (legacy), `.checks[] = {context, app_id}`,
  `.enforcement_level`
  ([Branch protection](https://docs.github.com/en/rest/branches/branch-protection)).
  `app_id` is the app-pinned source: "you can select an app that has recently set this check as
  the expected source of status updates. If the status is set by any other person or
  integration, merging won't be allowed"
  ([About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)).
- **Rulesets**: `GET /repos/{o}/{r}/rules/branches/{branch}` returns rules of type
  `required_status_checks` with `parameters.required_status_checks[] = {context,
  integration_id}` and `strict_required_status_checks_policy`
  ([Repos rules](https://docs.github.com/en/rest/repos/rules)). The app-pinning rule is the
  same, with the extra documented precondition that the app "must be installed in the
  repository with the `statuses:write` permission, must have recently submitted a check run,
  and must be associated with a pre-existing required status check in the ruleset"
  ([Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-status-checks-to-pass-before-merging)).
- `strict` / `strict_required_status_checks_policy` (require branch up to date) changes *which
  commit* must be green: strict means the merge result against the current base must pass, not
  just the head commit ([About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)).
- A required name can only be configured if it "must have completed successfully in the chosen
  repository during the past seven days" and if a check and a status share the name both count
  ([Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
  Consequence: renaming or deleting a workflow leaves a required context that can never report
  again — a permanent "expected" (missing) state.

Per-PR alternative to parsing config: GraphQL exposes `isRequired(pullRequestId |
pullRequestNumber): Boolean!` on both `CheckRun` and `StatusContext`, and `Commit.statusCheckRollup`,
`PullRequest.statusCheckRollup`, `PullRequest.mergeStateStatus`
([published GraphQL schema](https://docs.github.com/public/fpt/schema.docs.graphql),
[objects#statuscheckrollup](https://docs.github.com/en/graphql/reference/objects#statuscheckrollup)).
`isRequired` is the only first-class, per-PR "is this check required" field GitHub documents;
REST has `required` only on individual status objects
([Commit statuses](https://docs.github.com/en/rest/commits/statuses)).

REST also returns `mergeable_state` on the PR but documents it only as a string
([Pulls](https://docs.github.com/en/rest/pulls/pulls)); GraphQL documents the enum:
`CLEAN` "Mergeable and passing commit status", `UNSTABLE` "Mergeable with non-passing commit
status", `BLOCKED`, `BEHIND` "The head ref is out of date", `DIRTY`, `DRAFT`, `HAS_HOOKS`,
`UNKNOWN` ([enums#mergestatestatus](https://docs.github.com/en/graphql/reference/enums#mergestatestatus)).
`BLOCKED` does not say *why* it is blocked (checks vs reviews), so it cannot replace check-level
evidence.

## 4. Which revision is being evaluated (the hard part)

A PR has two candidate revision SHAs:

- `head.sha` — the PR branch head.
- `merge_commit_sha` — the test merge commit (`refs/pull/N/merge`), created when the PR is
  mergeable; `null`/absent while `mergeable` is `null` (background computation) or on conflict
  ([Pulls: get a pull request](https://docs.github.com/en/rest/pulls/pulls)).

GitHub documents that either can be the one that must pass:

> "Test merge commit has a status → The test merge commit [must pass]; Test merge commit has no
> status → The head commit" — [Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks).

For Actions specifically, `pull_request` workflows run with `GITHUB_SHA` = "last merge commit on
the `GITHUB_REF` branch" and `GITHUB_REF` = `refs/pull/PULL_REQUEST_NUMBER/merge`; the head
commit is `github.event.pull_request.head.sha`
([Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)).
So check runs produced by `pull_request` workflows are attached to the merge commit, not the
head **[INFERENCE, strongly implied by GITHUB_SHA + per-job check runs]**. A gate keyed only on
`head.sha` will therefore see "missing" for a green Actions PR.

### Stale checks after a new commit

- Checks are attached to a commit SHA; "Required checks must pass on the latest commit SHA.
  Checks from earlier commits don't satisfy the requirement"
  ([Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
  A push produces a new SHA, hence new suites; old runs remain queryable under the old SHA
  (they are not deleted on push), so a naive "any completed run named X on this PR" search is
  wrong — the SHA must be matched exactly.
- Actions does not run `pull_request` workflows at all while the PR has a merge conflict
  ([Events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)),
  so the merge-commit evidence can be permanently absent and the head SHA still fine.
- Required-check evaluation uses "the latest check suite for each workflow" on the commit. A
  check run created by `GITHUB_TOKEN` can land in an *older* suite, "can still appear as
  successful when you list check runs for the commit", yet not satisfy the requirement
  ([Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
  Therefore "list check runs → all success" is not sufficient evidence for required-check
  satisfaction; the suite identity matters.
- Checks/workflow data is retained only for the configured retention period
  ([Status checks](https://docs.github.com/en/pull-requests/reference/status-checks)), so very
  old evidence degrades into "missing".

### Rerun semantics

- Re-runs use the same `GITHUB_SHA`/`GITHUB_REF` as the original event, use the original
  actor's privileges, are capped at 50 per run, and must happen within 30 days
  ([Re-running workflows and jobs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)).
  Same SHA ⇒ reruns are *not* distinguishable by SHA; `run_attempt` on the workflow run is the
  counter ([Workflow runs](https://docs.github.com/en/rest/actions/workflow-runs)).
- Rerequesting a check suite "resets its status to queued and clears the conclusion"; a single
  rerequested check run leaves the run itself unchanged but resets and re-queues its suite
  ([Check suites](https://docs.github.com/en/rest/checks/suites),
  [Check runs](https://docs.github.com/en/rest/checks/runs)).
- Practical consequence: after a rerun, old and new check runs with the same `name` coexist on
  the same SHA. "Latest" must be resolved by `completed_at` (then `id`), and an in-flight rerun
  shows as `queued`/`in_progress` — the evidence flips from green to pending without the SHA
  changing.

## 5. Identifying the expected producing app or workflow

- Check runs: `check_run.app.id` + `app.slug` always name the producer; `check_run.name` is the
  check name (job name for Actions); `check_suite.id` groups them
  ([Check runs](https://docs.github.com/en/rest/checks/runs)).
- Suite → workflow run: `GET /repos/{o}/{r}/actions/runs?check_suite_id=<id>` returns the run(s)
  with `workflow_id`, `run_attempt`, `event`, `head_sha`, `status`, `conclusion`
  ([Workflow runs](https://docs.github.com/en/rest/actions/workflow-runs)). "GitHub Actions
  creates a separate check suite for each workflow run"
  ([Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)),
  so this lookup is 1:1 in practice and yields the workflow identity deterministically.
- Not every Actions workflow counts as PR evidence: the run must be triggered by `push`,
  `pull_request`, `pull_request_review`, `pull_request_target`, `deployment`, or
  `deployment_status`; checks from e.g. `workflow_dispatch` "do not appear in the pull request's
  checks section" and "do not satisfy a required status check"
  ([Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
  The workflow `event` field is therefore part of the validity test.
- Config-side expectation is `(context, app_id|integration_id)`; check-side identity is
  `(name, app.id)`. They are the same key space, which is what makes app-pinned matching
  possible at all.

## 6. Fork PRs and missing-check cases

- Workflows on PRs from forks "will not run automatically, and might need to be approved first";
  by default all first-time contributors require approval; `pull_request_target` always runs
  ([Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository#controlling-changes-from-forks-to-workflows-in-public-repositories)).
  Until approval there is no run and no check run, so required checks read as `expected`/missing.
- Runs "awaiting approval for more than 30 days expire and are marked as failed"
  ([Approving workflow runs from forks](https://docs.github.com/en/actions/managing-workflow-runs/approving-workflow-runs-from-public-forks)).
  The list-workflow-runs `status` filter accepts `action_required`, so the awaiting-approval
  run is visible there ([Workflow runs](https://docs.github.com/en/rest/actions/workflow-runs))
  — mapping that state to a conclusion on the *check* channel is **[INFERENCE]**.
- Fork PRs get no secrets and a read-only `GITHUB_TOKEN` in `pull_request` workflows
  ([Events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)),
  so CI may legitimately be absent or partial; "missing" must not be treated as red or green.
- The Checks API "only looks for pushes in the repository where the check suite or check run
  were created. Pushes to a branch in a forked repository are not detected and return an empty
  `pull_requests` array and a null value for `head_branch`"
  ([Check suites](https://docs.github.com/en/rest/checks/suites)). So: query the *base* repo;
  do not expect `check_suite.pull_requests` to map a fork PR, and map SHA→PR from your own PR
  state instead.
- The `pull_request` webhook payload is "empty for merged pull requests and pull requests that
  come from forked repositories"
  ([Events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)),
  another reason not to rely on payload-embedded PR references.

## 7. "Is this revision fully evaluated?"

Documented building blocks:

- `check_suite` webhook action `completed` means "All check runs in a check suite have
  completed, and a conclusion is available"
  ([Webhook events](https://docs.github.com/en/webhooks/webhook-events-and-payloads#check_suite)).
  Per-suite completion is therefore the atomic "this producer is done" signal.
- A suite that has not settled has `status` in `queued`/`in_progress`/`waiting`/`requested`/
  `pending` and `conclusion: null`
  ([Check suites](https://docs.github.com/en/rest/checks/suites)).
- GraphQL `StatusCheckRollup.state` is `ERROR`, `EXPECTED`, `FAILURE`, `PENDING`, `SUCCESS`
  ([enums#statusstate](https://docs.github.com/en/graphql/reference/enums#statusstate)):
  `EXPECTED` is the documented representation of a required context that has not reported,
  `PENDING` of one still running, and it is computed by GitHub across both checks and statuses.
  This is the only single field that covers "required but absent".
- `PullRequest.mergeStateStatus` collapses to `CLEAN` / `UNSTABLE` / `BLOCKED` / `BEHIND` /
  `DIRTY` / `UNKNOWN` but does not separate checks from reviews
  ([enums#mergestatestatus](https://docs.github.com/en/graphql/reference/enums#mergestatestatus)).
- Webhooks are not a safe sole source: delivery failures are retried/redeliverable, the
  `X-GitHub-Delivery` header is repeated on redelivery, and handlers are expected to respond
  within 10s and queue
  ([Best practices for using webhooks](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)).
  **[INFERENCE]** Ordering is not guaranteed by contract, so any webhook-driven gate must
  re-read state from the API rather than trust the payload/arrival order.

## 8. Candidate evidence model (for ticket #8 to accept or reject)

### Inputs (all read with the App's installation token)

| # | Read | Fields used |
| --- | --- | --- |
| 1 | `GET /repos/{o}/{r}/pulls/{n}` | `head.sha` (H), `merge_commit_sha` (M), `base.ref`, `draft`, `mergeable`, `mergeable_state` |
| 2 | `GET /repos/{o}/{r}/branches/{base}/protection` and `GET /repos/{o}/{r}/rules/branches/{base}` | `required_status_checks.checks[] {context, app_id}`, `.contexts[]`, `.strict`; rules `required_status_checks.required_status_checks[] {context, integration_id}`, `strict_required_status_checks_policy` |
| 3 | `GET /repos/{o}/{r}/commits/{sha}/check-runs?filter=all&per_page=100` (paginate by `total_count`) | `name`, `app.id`, `app.slug`, `status`, `conclusion`, `head_sha`, `completed_at`, `check_suite.id`, `id` |
| 4 | `GET /repos/{o}/{r}/commits/{sha}/check-suites?per_page=100` | `id`, `status`, `conclusion`, `app.id`, `head_sha`, `latest_check_runs_count` |
| 5 | `GET /repos/{o}/{r}/commits/{sha}/status` | combined `state`, `statuses[] {context, state, required, created_at}` |
| 6 | optional: `GET /repos/{o}/{r}/actions/runs?check_suite_id=<id>` | `workflow_id`, `event`, `run_attempt`, `status`, `conclusion`, `head_sha` |
| 7 | optional cross-check: GraphQL `commit(oid: $sha) { statusCheckRollup { state } }`, `checkRun.isRequired(pullRequestNumber:)` | rollup `state`, `isRequired` |

`check-runs` and `check-suites` are Checks:read; `/status` is Commit statuses:read;
`/actions/runs` is Actions:read
([permissions required for GitHub Apps](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)).

### Step 1 — bind to a revision

1. Pick evidence SHA `E`:
   - if `M != null` and M has any check run or status for a required context → `E = M`;
   - else `E = H`.
   (Mirrors the documented test-merge-commit rule in
   [Troubleshooting](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks).)
2. Staleness test: re-read the PR after collecting evidence. If `head.sha` changed, or the
   chosen `E` is no longer in `{H, M}`, discard everything and restart. This is the only sound
   defence against the `synchronize` race, and it must happen *after* the API reads, not before.

### Step 2 — resolve each expected context

Expected set `R` = union over branch protection + rulesets for `base.ref` (deduplicated by
`(context, app_id|integration_id)`); if `R` is empty, `UNKNOWN` — a repo without required checks
gives no deterministic definition of green unless the App carries its own expected list.

For each `(context, app)` in `R` on SHA `E`:

| Observation | Result |
| --- | --- |
| check run with `name == context` and (`app.id == app` when pinned) exists, `status != completed` | `RUNNING` |
| … `status == completed`, `conclusion ∈ {success, neutral, skipped}` | `PASS` |
| … `conclusion ∈ {failure, timed_out, cancelled, stale, startup_failure}` | `RED` |
| … `conclusion == action_required` | `NEEDS_HUMAN` |
| … `conclusion` null or unknown to this model | `UNKNOWN` |
| only a check run for that name exists with a *different* `app.id` than pinned | `MISSING` (source mismatch) |
| commit status with `context == context` exists (and name collision rules require it) | fold its `state`: `success → PASS`, `error`/`failure → RED`, `pending → RUNNING` |
| nothing on `E`, but the context reported on another SHA of the same PR | `STALE` |
| nothing anywhere | `MISSING` |
| duplicate runs for one `(name, app)` | keep max `completed_at`, tie-break max `id`; a newer non-completed run wins |

Suite-level guard (only when the producer is Actions): the run must be the latest suite for its
workflow, and the workflow's `event` must be in the PR-eligible set; otherwise the run is
`STALE`/`UNKNOWN` even if it says `success` — this is the documented
`GITHUB_TOKEN`-created-check pitfall.

### Step 3 — determinism guard (fully evaluated)

`evaluated(E) = true` iff all hold:

1. no check suite on `E` has `status != completed` (equivalently: no `queued`/`in_progress`/
   `waiting`/`requested`/`pending` suite), and `latest_check_runs_count` sums are settled;
2. combined commit status `state != pending` (remember: empty ⇒ `pending`);
3. `isRequired`-selected contexts (or `R`) all resolved to `PASS`/`RED`/`NEEDS_HUMAN`, none
   `RUNNING`/`MISSING`/`STALE`/`UNKNOWN`;
4. `mergeable != null` (GitHub's mergeability job finished) and, if used, rollup
   `state ∈ {SUCCESS, FAILURE, ERROR}` rather than `PENDING`/`EXPECTED`.

If (1)–(4) hold, the answer is final for `E`. Otherwise the answer is "not yet", with a reason
code (`RUNNING`, `MISSING`, `STALE`, `UNKNOWN`).

### Step 4 — state machine

| State | Condition |
| --- | --- |
| `GREEN` | evaluated(E) ∧ every expected context `PASS` ∧ no `RED`/`NEEDS_HUMAN` |
| `RED` | evaluated(E) ∧ any context `RED` |
| `NEEDS_HUMAN` | any `action_required` (fork approval, manual gate); distinct from `RED` so #8 can decide whether to treat it as blocking |
| `RUNNING` | any expected context or suite unsettled, SHA stable |
| `MISSING` | an expected context has never reported on any PR SHA |
| `STALE` | evidence only exists on a SHA that is no longer `H`/`M`, or on a non-latest suite |
| `UNKNOWN` | no required-check config, unrecognized enum value, mergeability not computed, or API read incomplete |

`GREEN`/`RED`/`NEEDS_HUMAN` are terminal for a revision; `RUNNING`/`MISSING`/`STALE`/`UNKNOWN`
are retryable. A retry must re-run from Step 1 (cheap: one PR read guards everything else).

### Why this shape

- It never infers green from absence (status channel returns `pending` on empty; check channel
  returns an empty list).
- It distinguishes "the producer hasn't spoken yet" (`MISSING`/`EXPECTED`) from "the producer
  said no" (`RED`) from "somebody is still working" (`RUNNING`) — the three cases GitHub itself
  treats differently.
- It keys on the SHA, not the PR, which is the only way "stale after a new commit" is
  detectable given that old check runs are still listed.
- It treats the app identity as part of the key, matching GitHub's own app-pinned requirement.

## 9. Caveats worth carrying into #8

1. `filter=latest` on the check-runs endpoint is documented only as "Filters check runs by their
   completed_at timestamp. latest returns the most recent check runs"
   ([Check runs](https://docs.github.com/en/rest/checks/runs)); the docs do not state the
   dedupe key. Use `filter=all` and group locally on `(name, app.id)` rather than depending on
   undocumented behaviour.
2. The API `status` enum has no `expected` value, while the UI table does
   ([Check runs](https://docs.github.com/en/rest/checks/runs) vs
   [Status checks](https://docs.github.com/en/pull-requests/reference/status-checks)). "Expected"
   must be computed as "required context with no reported run", not read off a field.
3. `stale` as a *conclusion* (GitHub killed a slow run) and stale-as-in-superseded-SHA are
   different things with the same English word; keep them separate in code and in the trail.
4. Required checks only cover the branches/rulesets that apply; a PR targeting an unprotected
   branch yields `UNKNOWN`, not `GREEN`.
5. Merge queue (`merge_group`) runs evaluate a synthetic merge-group SHA, not `H` or `M`
   ([Events: merge_group](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#merge_group)).
   Increment 1 has no merge behavior, so this can be ignored — but it is the reason a future
   "merging" capability cannot reuse this model unchanged.
6. `BLOCKED` in `mergeStateStatus` is ambiguous (checks vs reviews); the check-level model above
   is the disambiguator, `mergeStateStatus` is only a cross-check.
7. Every claim here is about hosted GitHub (github.com) documentation; GHES versions could
   differ in enum values (`startup_failure` in particular is newer).
