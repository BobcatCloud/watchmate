# Research: GitHub App surface for review-only operation

- Ticket: #3 (research input for decision ticket #12)
- Accessed: 2026-12-02, against current `docs.github.com` (REST API versions listed below)
- Scope: facts only. No product decision is made here; the permission/event/output choice belongs to #12.
- Method: primary GitHub documentation only. Every claim links to the page that owns it.

## Bottom line (candidate minimum, for #12 to accept or reject)

| Surface | Candidate minimum | Why |
|---|---|---|
| Permissions | `metadata: read` (baseline), `contents: read`, `pull_requests: write`, `checks: write` | Read code/diff, subscribe to PR events, post one review or check-run summary with inline findings, create/update check runs |
| Events | `pull_request` (`opened`, `synchronize`, `reopened`, `ready_for_review`, `closed`) + `check_suite` (`completed`) for CI gating | One durable trigger per reviewable revision, plus a language-agnostic "CI finished" signal |
| Output | One check run per head SHA carrying the summary and a **capped** annotation set (≤50/request, suggest 20), or one `COMMENT` review with capped inline comments | Check runs are updateable per SHA and usable as a required check; reviews are conversational but immutable except the body |
| Dedup | `X-GitHub-Delivery` as the idempotency key | GitHub documents it as unique per event; redelivery reuses it |
| Auth | App JWT → 1-hour installation token, optionally narrowed to repos/permissions | Installation tokens cannot exceed the installation grant |
| API version | `X-GitHub-Api-Version: 2026-03-10` | Currently supported; unversioned requests still default to `2022-11-28` |

Hard exclusions: no `contents: write` (this is what gates merge), no `administration`, no `actions`/`workflows`, no `members`, no `issues: write`, no `statuses: write` unless legacy commit statuses must be honored.

---

## 1. Minimum permissions

Permissions are declared on the app registration and granted per installation; an installation token can be narrowed below the grant but never widened. Apps have no permissions by default and GitHub directs integrators to select the minimum ([Choosing permissions for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)). The endpoint-by-permission mapping below is from [Permissions required for GitHub Apps](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps).

| Permission | Level | Endpoints this buys | Needed for |
|---|---|---|---|
| Metadata | read | `GET /repos/{owner}/{repo}`, collaborators, languages, etc. | Repository identity/metadata. No write level is required by anything in this design |
| Contents | read | `GET /repos/{owner}/{repo}/contents/{path}`; `GET /repos/{owner}/{repo}/git/blobs/{file_sha}`, `/git/trees/{tree_sha}`, `/git/commits/{commit_sha}` | Fetching base/head file content for a language-agnostic review. `contents: write` is **not** needed and would also enable `PUT /repos/{owner}/{repo}/pulls/{pull_number}/merge` |
| Pull requests | write | `POST /repos/{owner}/{repo}/pulls/{pull_number}/reviews`, `POST .../pulls/{pull_number}/comments`, `PATCH/DELETE .../pulls/comments/{comment_id}`, plus read endpoints (`GET /pulls/{pull_number}`, `/files`, `/reviews`) | Subscribing to `pull_request`; posting a review summary and inline comments. Read-only would suffice if the app emitted check runs only |
| Checks | write | `POST /repos/{owner}/{repo}/check-runs`, `PATCH /repos/{owner}/{repo}/check-runs/{check_run_id}`, `GET /commits/{ref}/check-runs`, annotations | Creating the check run that carries the summary/annotation output and can act as a required check. `checks: write` also grants read, and apps with write access are automatically subscribed to the `check_run` webhook ([check_run event](https://docs.github.com/en/webhooks/webhook-events-and-payloads#check_run)) |
| Commit statuses | read | `GET /repos/{owner}/{repo}/commits/{ref}/status` | Only if the CI gate must also honor legacy commit statuses. `status` events require this permission ([status event](https://docs.github.com/en/webhooks/webhook-events-and-payloads#status)); skip if the repo uses Checks-based CI |

Notes:
- `pull_requests: write` lets the app create reviews and edit/close PRs, but **not** merge: `PUT /pulls/{pull_number}/merge` and `merge-async` are listed under **Contents: write** in the permission table, not Pull requests ([Permissions required](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)).
- The Checks write API is available only to GitHub Apps; OAuth apps and users can read checks but not create them ([Check runs REST](https://docs.github.com/en/rest/checks/runs)).
- Creating a check run does not require the app to create a check suite first; GitHub creates the suite automatically ("If you create a check run without creating a check suite, GitHub creates the check suite for you automatically") ([Checks guide](https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-checks)).

## 2. Event subscriptions

The `pull_request` event requires at least `pull_requests: read`; the five actions below are all documented actions of that one event ([pull_request event](https://docs.github.com/en/webhooks/webhook-events-and-payloads#pull_request)).

| Event:action | Documented meaning / useful payload | Role in review-only flow |
|---|---|---|
| `pull_request:opened` | PR created; payload has `number`, `pull_request.head.sha`, `.base.sha`, `.draft` | First review |
| `pull_request:synchronize` | "A pull request's head branch was updated" (new commits or base update); includes top-level `before`/`after` SHAs | Re-review the new head SHA |
| `pull_request:reopened` | Previously closed PR reopened | Re-review current head |
| `pull_request:ready_for_review` | "A draft pull request was marked as ready for review" | Start review for drafts that were skipped at `opened` |
| `pull_request:closed` | Closed; `merged` in the payload distinguishes merged from closed-unmerged | Stop/retire pending work for that PR |
| `check_suite:completed` | All check runs in a suite completed; suite conclusion is available; requires `checks: read` (write implied) | Language-agnostic CI-green signal. Payload includes `check_suite.pull_requests` |
| `status` (optional) | Commit status changed; requires `commit_statuses: read` | Only for CI that reports commit statuses instead of checks |

Relevant caveats from the same pages:
- Subscribe to the minimum events; GitHub explicitly recommends this ([Best practices for webhooks](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)).
- A `ping` event is sent when the webhook is created and must be handled ([ping event](https://docs.github.com/en/webhooks/webhook-events-and-payloads#ping)).
- The Checks API "only looks for pushes in the repository where the check suite or check run were created. Pushes to a branch in a forked repository are not detected and return an empty `pull_requests` array" ([Check runs REST](https://docs.github.com/en/rest/checks/runs)). Fork PRs therefore need their own handling decision (#12).
- Payloads are capped at 25 MB; oversized events produce no delivery ([Webhook events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads#payload-cap)).
- `sender` can be the `ghost` placeholder, so do not treat it as an authenticated actor ([same page](https://docs.github.com/en/webhooks/webhook-events-and-payloads#the-sender-property)).

## 3. Webhook signature validation and delivery deduplication

Validation ([Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)):
- Compute HMAC-SHA256 over the **raw request body** with the app's webhook secret; the header is `X-Hub-Signature-256` and the value starts with `sha256=`.
- Compare in constant time (`secure_compare`, `crypto.timingSafeEqual`, `hmac.compare_digest`); never `==`.
- Handle the body as UTF-8; do not let a proxy rewrite body or headers.
- Documented test vector: secret `It's a Secret to Everybody`, payload `Hello, World!` → `sha256=757107ea0eb2509fc211221cce984b8a37570b6d7586c22c46f4379c8b043e17`.
- `X-Hub-Signature` (SHA-1) exists only for legacy compatibility; use the SHA-256 header.

Delivery mechanics:
- Headers include `X-GitHub-Event`, `X-GitHub-Delivery` (GUID), `X-GitHub-Hook-ID`, and installation target headers; `User-Agent` starts with `GitHub-Hookshot/` ([Delivery headers](https://docs.github.com/en/webhooks/webhook-events-and-payloads#delivery-headers)).
- Respond `2XX` within 10 seconds or GitHub terminates the connection and treats the delivery as failed; queue the work ([Best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks), [Handling deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-webhook-deliveries)).
- **GitHub does not automatically redeliver failed deliveries.** Redelivery is manual, limited to the past 3 days, and keeps the same `X-GitHub-Delivery` GUID ([Redelivering webhooks](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks)).
- Therefore store deliveries keyed by `(installation_id, X-GitHub-Delivery)` and treat a repeat as a no-op/replay. Because a dropped delivery is never retried, reconcile by re-fetching PR/check state on startup or on gaps rather than assuming event completeness.
- Use HTTPS and leave SSL verification on; optionally allowlist GitHub's webhook IPs from `GET /meta` ([Best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)).

## 4. Check run vs pull-request review for summary + inline findings

| Property | Check run | PR review (`COMMENT`) |
|---|---|---|
| Posting call | `POST /repos/{owner}/{repo}/check-runs` with `name`, `head_sha`, `output` | `POST /repos/{owner}/{repo}/pulls/{pull_number}/reviews` with `body`, `event`, `comments[]` |
| Summary | `output.title` + `output.summary` (Markdown, max 65,535 chars each) + optional `text` | Review `body` |
| Inline findings | Annotations: `path`, `start_line`, `end_line`, `annotation_level` (`notice`/`warning`/`failure`), `message` (max 64 KB), `title` (max 255) | Review comments: `path`, `body`, `line`, `side` (or deprecated `position`), optional `start_line`/`start_side` |
| Cap | Max **50 annotations per API request**; more require multiple updates, and each update **appends** to existing annotations ([Check runs REST](https://docs.github.com/en/rest/checks/runs)) | No documented per-review comment cap in the endpoint page; normal payload/secondary limits apply |
| Update | `PATCH /check-runs/{id}` can change status/conclusion/output; annotations only append | `PUT /pulls/{n}/reviews/{id}` updates **only the summary body**; comment text via `PATCH /pulls/comments/{id}`; comments deletable; cannot be re-anchored to a new commit |
| Gate | Can be selected as a required status check; required checks must be successful/skipped/neutral ([Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)) | A `REQUEST_CHANGES` review can block merge; `COMMENT` "leaves general feedback without explicitly approving or requesting changes" ([Review decisions](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)) |
| UI | Checks tab and, for annotations, the Files changed tab | Conversation timeline with threaded inline comments |
| Auth | Checks: write, GitHub App only | Pull requests: write |

Additional mechanics that matter:
- Check run `conclusion` values: `action_required`, `cancelled`, `failure`, `neutral`, `success`, `skipped`, `stale`, `timed_out`; `neutral` and `skipped` count as success for required checks ([Status checks reference](https://docs.github.com/en/pull-requests/reference/status-checks)). An incomplete run goes `stale` after 14 days ([Checks guide](https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-checks)).
- A check suite is per app + commit; check runs are attached to the suite for their `head_sha`. GitHub limits same-name check runs in a suite to 1000 and starts auto-deleting the oldest ([Check runs REST](https://docs.github.com/en/rest/checks/runs)).
- Review comments must target lines present in the diff: the docs still explain the diff-relative `position` calculation, but `position` is marked closing down in favor of `line`+`side`; `line` is required unless `subject_type: file` ([Review comments REST](https://docs.github.com/en/rest/pulls/comments)). A 422 is returned for invalid/spammy comments ([Create a review](https://docs.github.com/en/rest/pulls/reviews)).
- A review request with `event: COMMENT` is a normal submitted review, not an approval; `APPROVE` and `REQUEST_CHANGES` are the two events a review-only app should not send.

Candidate posting mechanics for "one summary plus capped inline findings" (for #12):
1. **Check-run-only (recommended candidate).** One check run per head SHA, e.g. name `watchmate/review`; `output.summary` holds the single human-readable summary; at most ~20 annotations (well under the 50/request limit) in the same or one follow-up PATCH; overflow goes as text in the summary. `conclusion: neutral` for "reviewed, findings exist" and `failure` only if the product wants a blocking gate; `success` when clean. Pros: updateable, gate-able, no review-object noise, no approval semantics. Cons: annotations are append-only and non-conversational.
2. **Review-only.** One `COMMENT` review per revision: `body` summary + capped `comments[]` (same ~20 cap). Pros: threaded, resolvable, familiar review UI. Cons: only the summary body is editable; per-push reposts accumulate review objects and stale inline anchors.
3. **Hybrid.** Check run for gate/summary plus a `COMMENT` review for inline threads. Same permissions, but two output surfaces and duplicate maintenance; only worth it if the gate and the conversation must be separate.

## 5. Idempotency keys and update-versus-repost

- GitHub's REST API documentation defines no `Idempotency-Key` header or equivalent; the documented replay handle is the webhook `X-GitHub-Delivery` GUID (unique per event, stable across redelivery) ([Best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)).
- For app state, key work by `(installation_id, repository_id, pull_number, head_sha)`. Check runs additionally expose `external_id`, "a reference for the run on the integrator's system" ([Check runs REST](https://docs.github.com/en/rest/checks/runs)).
- **Check run:** create once per `(app, head_sha, name)` and PATCH by `check_run_id` afterwards. Creating again with the same name does **not** replace the prior run — it adds another run (up to 1000 same-name runs per suite, oldest auto-deleted). Before creating, `GET /repos/{owner}/{repo}/commits/{ref}/check-runs` (Checks: read) recovers the existing run after a crash or lost response. Do not reuse an older revision's run for a new revision: annotations append and line anchors are stale.
- **Re-run requests:** `POST /check-runs/{id}/rerequest` clears the suite conclusion but "the check run itself is not updated"; the app decides whether to reset or update the run ([Rerequest a check run](https://docs.github.com/en/rest/checks/runs)). This is the documented re-run hook, distinct from `synchronize`.
- **Review:** `POST` always creates a new review; there is no idempotent create. Recovery path is list reviews (`GET /pulls/{n}/reviews`) and match the bot's prior review, then `PUT` its body if only the summary changed. Inline comments are separate objects: update text with `PATCH /pulls/comments/{id}`, remove with `DELETE /pulls/comments/{id}` ([Review comments REST](https://docs.github.com/en/rest/pulls/comments)). A comment cannot be moved to a new commit/line; a new revision needs new comments.
- Practical rule: treat every mutating call as at-least-once. After a timeout/5xx, re-read the resource (check runs for the SHA, reviews/comments for the PR) before retrying; retrying a create blindly duplicates output.

## 6. Installation token scope, rate limits, API versions

Token scope ([Generating an installation access token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)):
- Authenticate as the app with a JWT (`Authorization: Bearer <JWT>`), then `POST /app/installations/{installation_id}/access_tokens`.
- Token expires after **1 hour**; an SDK/Octokit can mint and refresh it.
- Optional body `repositories`/`repository_ids` (up to 500) and `permissions` narrow the token. It cannot exceed what the installation granted.
- The token acts as the installation (the app's bot user authors comments/checks), not as a human. No user authorization/OAuth flow is required for review-only operation.
- Caveat: GitHub began a staged rollout on 2026-04-27 of a stateless `ghs_APPID_JWT` token format; do not assume tokens are exactly 40 characters (same page).

Rate limits ([Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)):
- Installation access tokens: minimum **5,000 requests/hour**; for non-GHEC installations, +50/hour per repository over 20 and +50/hour per org user over 20, capped at **12,500/hour**; **15,000/hour** for GitHub Enterprise Cloud organizations.
- Secondary limits: ≤100 concurrent requests; ≤900 points/minute per REST endpoint; content-generating requests ≈80/minute and 500/hour (relevant because each review/check-run post is content creation); 2,000 OAuth token requests/hour.
- On 403/429 honor `retry-after`, then `x-ratelimit-reset`; the response headers are authoritative.

API version ([API Versions](https://docs.github.com/en/rest/about-the-rest-api/api-versions)):
- Send `X-GitHub-Api-Version: 2026-03-10` (currently supported; the Checks/Reviews docs use it in examples).
- Requests without the header default to `2022-11-28`, which is supported until **2028-03-10**.
- An unsupported version returns `410 Gone`; breaking changes only ship in a new version, additive changes appear in all supported versions (so tolerate new fields/enum values).

## 7. What a review-only app must not request

| Must not request | Reason |
|---|---|
| `contents: write` | Enables merging (`PUT /pulls/{n}/merge`, `merge-async`), branch/ref/tag writes, file writes, and auto-merge; review-only needs only read. This is the single permission that would turn the app into a merge actor |
| `administration` (any level) | Branch protection/ruleset and repo settings changes; not needed to review, and dangerous for an app that must not bypass protections |
| `actions` / `workflows` write | Editing/running workflows; not needed. (Reading CI results comes from Checks/commit statuses, not from Actions write) |
| `members` / organization administration | Identity or org policy control; no review use |
| `issues: write` | Only needed if posting issue-style PR comments (`POST /issues/{n}/comments`); the review API lives under Pull requests. Avoid a second comment surface |
| `statuses: write` | Commit statuses are the legacy alternative to checks; writing both duplicates the gate. Read is only needed if the `status` event is subscribed |
| `pull_requests: write` when output is check-run-only | Reviews/comments are the only reason to need write; a check-run-only app can stay at `pull_requests: read` |
| Any account/user permissions or OAuth user authorization | The app acts as the installation; no human token is needed |
| App-managed repository webhooks (`repository_hooks`) | GitHub App webhooks are configured on the app registration, not per repo |
| Auto-merge / merge queue GraphQL mutations | Merge authority sits with `contents: write`; excluded by design in increment 1 |

Note that `pull_requests: write` is still broad: it can close a PR or edit its metadata. The boundary that matters for "no merge behavior" is **Contents: read-only**, because merge and auto-merge are gated on Contents write ([Permissions required](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)).

## 8. Minimum viable set (consolidated)

```
Permissions (repository):
  Metadata        read    (baseline)
  Contents        read
  Pull requests   write   (or read if check-run-only output)
  Checks          write
  Commit statuses read    (only if legacy commit-status CI must gate)

Events:
  pull_request    opened, synchronize, reopened, ready_for_review, closed
  check_suite     completed
  status          (optional, only with commit statuses:read)

Webhook: one app-level URL + high-entropy secret; HMAC-SHA256 validation;
         2xx within 10s; dedupe on X-GitHub-Delivery; reconcile gaps by re-fetch.

REST: Authorization: Bearer <installation token>; Accept: application/vnd.github+json;
      X-GitHub-Api-Version: 2026-03-10
```

## 9. Open questions for #12 (not decided here)

1. Check-run-only vs `COMMENT` review vs hybrid for inline findings; and the numeric cap (the hard ceiling is 50 annotations/request).
2. Gate semantics: `neutral` (non-blocking findings) vs `failure` (blocking) and whether the app's check name should be a required check at all in increment 1.
3. Draft PR policy: skip until `ready_for_review`, or review drafts at `opened`.
4. Fork PR handling: Checks API does not detect pushes to fork branches; decide whether fork PRs are reviewed, skipped, or handled with reduced output.
5. Re-review policy on `synchronize` (always, debounce, or only when the diff changed) and retention of superseded outputs.
6. Where the durable decision trail lives (app DB) versus what is mirrored to GitHub; GitHub checks/review objects are presentation, not the system of record.

## Sources

All accessed 2026-12-02.

- Choosing permissions for a GitHub App — https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app
- Permissions required for GitHub Apps — https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps
- Webhook events and payloads (delivery headers, payload cap, sender, `pull_request`, `check_run`, `check_suite`, `status`, `ping`) — https://docs.github.com/en/webhooks/webhook-events-and-payloads
- Validating webhook deliveries — https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries
- Best practices for using webhooks — https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks
- Handling webhook deliveries — https://docs.github.com/en/webhooks/using-webhooks/handling-webhook-deliveries
- Redelivering webhooks — https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks
- REST API endpoints for check runs — https://docs.github.com/en/rest/checks/runs
- Using the REST API to interact with checks — https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-checks
- REST API endpoints for pull request reviews — https://docs.github.com/en/rest/pulls/reviews
- REST API endpoints for pull request review comments — https://docs.github.com/en/rest/pulls/comments
- Status checks reference — https://docs.github.com/en/pull-requests/reference/status-checks
- About protected branches (required reviews and status checks) — https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- About pull request reviews (review decision types) — https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews
- Generating an installation access token for a GitHub App — https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app
- Rate limits for the REST API — https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
- API Versions — https://docs.github.com/en/rest/about-the-rest-api/api-versions
