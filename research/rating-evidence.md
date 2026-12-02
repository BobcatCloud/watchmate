# Research: rating evidence from GitHub

Scope: what Increment 1 can obtain from GitHub for the **Security** (change-level security impact/exposure) and **Blast Radius** (what happens if the change is wrong, including reversibility) ratings, inside the settled App surface from ticket #3: Metadata read, Contents read, Pull requests read/write, Checks read/write, Statuses read, and **no Administration read**. Self-hosted GitHub App on github.com. Docs and API behaviour read 2026-12-02; REST API version `2026-03-10` (unversioned requests default to `2022-11-28`, supported to 2028-03-10) ([API versions](https://docs.github.com/en/rest/about-the-rest-api/api-versions)).

## Decision summary

- Both ratings are computable only as **evidence-backed estimates**, not determinations. Four API families carry almost all the load inside the settled surface: PR files/diff, base/head file contents, branch rulesets, and the dependency-graph diff.
- Supply-chain evidence is stronger than expected: the dependency-graph diff returns added dependencies **with known vulnerabilities** and requires only Contents read. Dependabot/scanning alert APIs are not required for the two ratings; they add in-repo scan results only if the surface widens.
- Blast-radius evidence is strongest where the repository has **rulesets**: required checks/workflows/deployments, merge-queue grouping and bypass actors are all readable with Metadata read.
- Everything about **runtime exposure** is absent: deployment records, environment protection, feature-flag state, traffic, data volume, and whether security scans are even enabled. These must be operator-supplied or rated `unknown`.
- Absence of an alert, a check, or a permission must never be read as "safe". The App cannot see scan coverage (`security_and_analysis` is admin-only), classic branch protection, or whether a secret is live.

## Findings

1. **Change shape is available, complete only up to documented caps.** `GET /repos/{owner}/{repo}/pulls/{pull_number}/files` returns per-file `filename`, `status`, `additions`, `deletions`, `changes`, `sha`, `previous_filename`, and `patch`; the response includes at most **3,000 files**, 30 per page by default ([list PR files](https://docs.github.com/en/rest/pulls/pulls#list-pull-requests-files)). Totals live on the PR object (`changed_files`, `additions`, `deletions`) ([get a PR](https://docs.github.com/en/rest/pulls/pulls#get-a-pull-request)). Consequence: set an "incomplete evidence" flag whenever `changed_files` exceeds the files actually returned; a partial file list must not yield a confident security rating.

2. **The per-file `patch` is optional, so binary and oversized files can be evidence gaps.** In the `diff-entry` schema only `filename`, `sha`, `status`, `additions`, `deletions`, `changes`, `blob_url`, `raw_url`, `contents_url` are required; `patch` and `previous_filename` are not. Binary diffs have **no `patch` property**, and large diffs may time out or return 5xx for diff media types ([compare commits](https://docs.github.com/en/rest/commits/commits#compare-two-commits), [get a commit](https://docs.github.com/en/rest/commits/commits#get-a-commit)). Contents fallback is bounded: 1 MB or smaller supports all JSON features, 1–100 MB only the `raw` media type, above 100 MB unsupported ([get repository content](https://docs.github.com/en/rest/repos/contents#get-repository-content)). Consequence: a changed binary or an unreadable large file is `unknown`, not "no security impact".

3. **Rename/delete/copy detection is explicit, but rename detection is a similarity heuristic.** `status` is an enum (`added`, `removed`, `modified`, `renamed`, `copied`, `changed`, `unchanged`), and renamed entries carry `previous_filename` ([list PR files](https://docs.github.com/en/rest/pulls/pulls#list-pull-requests-files)). Git decides renames by similarity (`-M<n>`, e.g. `-M90%`); GitHub's exact threshold is not documented ([git-diff](https://git-scm.com/docs/git-diff#Documentation/git-diff.txt---find-renamesn)). Consequence: a rename plus heavy edit can surface as delete+add. Treat `previous_filename` as a hint, not an identity guarantee.

4. **Generated/vendored status is not exposed by the API.** The GraphQL changed-file type (`PullRequestChangedFile`) exposes only `path`, `changeType`, `additions`, `deletions`, `viewerViewedState` (live schema introspection, 2026-12-02; REST adds `patch`/`previous_filename`). GitHub's own detection is heuristic: Linguist ships **168 path regexes** for vendored files and **40 generated-file predicates**, and repositories can override both via `.gitattributes` (`linguist-generated`, `linguist-vendored`, `linguist-language`, `linguist-documentation`) ([vendor.yml](https://github.com/github-linguist/linguist/blob/main/lib/linguist/vendor.yml), [generated.rb](https://github.com/github-linguist/linguist/blob/main/lib/linguist/generated.rb), [Linguist overrides](https://github.com/github-linguist/linguist/blob/main/docs/overrides.md), [customizing diffs](https://docs.github.com/en/repositories/working-with-files/managing-files/customizing-how-changed-files-appear-on-github)). Consequence: parse `.gitattributes` and keep a small built-in list (lockfiles, minified assets, `vendor/`, `third_party/`, `dist/`); everything else is unknown, not source.

5. **Path classification is reliable only for files GitHub itself defines; security semantics are not path-visible.** GitHub fixes the workflow location (`.github/workflows`) and the CODEOWNERS search order; application-internal layout (auth, crypto, data access) is convention only ([workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)). GitHub's own vulnerability detection is semantic, not path-based: CodeQL supports ten language families (C/C++, C#, Go, Java/Kotlin, JavaScript/TypeScript, Python, Ruby, Rust, Swift, GitHub Actions workflows) ([CodeQL languages](https://docs.github.com/en/code-security/reference/code-scanning/workflow-configuration-options)). Path classification uses only `filename`/`previous_filename` and is therefore language-agnostic by construction, but that is also its limit: it cannot see semantics. [INFERENCE] Path rules can be high-precision for `.github/workflows/**`, lockfiles and manifests; medium for `migrations/`, `terraform/`, `helm/`; low for `auth/`, `crypto/`, `payments/` because naming varies by codebase and monorepo. Path rules must be operator-overridable per repository.

6. **Dependency changes and their known vulnerabilities are available inside the settled surface.** `GET /repos/{owner}/{repo}/dependency-graph/compare/{base}...{head}` requires **Contents read** and returns `change_type` (`added`/`removed`), `manifest`, `ecosystem`, `name`, `version`, `scope` (`runtime`/`development`), `license`, `package_url`, `source_repository_url`, and a `vulnerabilities[]` array with `severity`, `advisory_ghsa_id`, `advisory_summary`, `advisory_url` ([dependency diff](https://docs.github.com/en/rest/dependency-graph/dependency-review#get-a-diff-of-the-dependencies-between-commits)). The dependency graph itself is available for public, private and forked repositories on all plans, but is **not enabled by default** ([dependency graph](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-the-dependency-graph), [security features](https://docs.github.com/en/code-security/getting-started/github-security-features)). Consequence: this is the primary supply-chain signal; an upgrade appears as remove+add, and development-only vulnerabilities should weigh less than runtime ones.

7. **Dependency-graph coverage is broad but has known holes.** Supported ecosystems include npm, pnpm, Yarn, pip, Poetry, Go modules, Maven, Gradle, Cargo, Composer, NuGet, RubyGems, pub, Swift, Bazel, OpenTofu/Terraform, and GitHub Actions workflows ([supported ecosystems](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/dependency-graph-supported-package-ecosystems)). Actions workflows are manifests only if they live in `.github/workflows`, and Actions alerts are generated only for semver references, **not SHA-pinned actions**; some formats (e.g. two-document `pnpm-lock.yaml`) are not detected. Consequence: SHA-pinned actions, vendored dependencies, unsupported ecosystems and disabled dependency graphs fall back to manifest parsing — lower confidence.

8. **Global advisories are a no-permission fallback for vulnerability lookup.** `GET /advisories` requires **no permissions** and accepts `affects=package1,package2@1.0.0` for up to 1,000 packages, plus `ecosystem`, `severity`, `cwes`, `type` and date filters; each advisory carries affected version ranges and patched versions ([global advisories](https://docs.github.com/en/rest/security-advisories/global-advisories#list-global-security-advisories)). Consequence: when the dependency graph is disabled, parse manifests and resolve versions, then query advisories. Resolution errors (ranges, lockfile drift, transitive pins) make this medium confidence, not high.

9. **Dependabot alerts are free on all plans, but their API is outside the settled surface.** Dependabot alerts and security updates are listed as available for all GitHub plans ([security features](https://docs.github.com/en/code-security/getting-started/github-security-features)); the API requires the `Dependabot alerts` repository permission (read) ([Dependabot alerts API](https://docs.github.com/en/rest/dependabot/alerts#list-dependabot-alerts-for-a-repository)). Consequence: this adds existing-repository posture, not change-level impact. The dependency diff already answers "did this PR introduce a vulnerable dependency?".

10. **Code scanning, secret scanning and repository advisories are outside the surface and mostly plan-gated.** Code scanning is free for public repositories, and for organization-owned repositories only with GitHub Code Security (Team/Enterprise Cloud); its API requires `Code scanning alerts` read ([code scanning](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning), [code scanning API](https://docs.github.com/en/rest/code-scanning/code-scanning#list-code-scanning-alerts-for-a-repository)). Secret scanning is free for public repositories; organization-owned private/internal repositories need GitHub Secret Protection on Team/Enterprise Cloud (user-owned private repositories only on GHEC with Enterprise Managed Users or on GHES); its API requires `Secret scanning alerts` read ([secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning), [secret scanning API](https://docs.github.com/en/rest/secret-scanning/secret-scanning#list-secret-scanning-alerts-for-a-repository)). Repository security advisories are public-repository only, and their API requires `Repository security advisories` read ([repository advisories](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories), [advisories API](https://docs.github.com/en/rest/security-advisories/repository-advisories#list-repository-security-advisories)). Scan enablement is also invisible: `GET /repos/{owner}/{repo}` omitted the `security_and_analysis` block for a public repository this account does not administer and included it for a repository it owns (2026-12-02), and managing that block requires repository admin or organization owner/security-manager rights ([get a repository](https://docs.github.com/en/rest/repos/repos#get-a-repository)); an App with Metadata read has neither. Consequence: the App cannot claim "no known vulnerabilities/alerts" — only "no evidence available".

11. **Rulesets reveal whether security gates are required, without alert permissions.** `GET /repos/{owner}/{repo}/rules/branches/{branch}` requires **Metadata read**, returns rules from repository *and* organization rulesets, and includes `code_scanning`, license-compliance, required-workflow and required-deployment rules with their parameters ([get rules for a branch](https://docs.github.com/en/rest/repos/rules#get-rules-for-a-branch); rule catalogue at [available rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)). Consequence: for private repos with Code Security, the ruleset tells you that code scanning is a merge gate even though the alert contents are unreadable.

12. **Secret-like content is detectable from the diff, with known reliability limits.** GitHub documents that secret-scanning precision levels are estimated from each pattern's typical false-positive rate (High/Medium), separates provider, generic and AI-detected patterns, and lists generic patterns such as private keys and database connection strings ([supported patterns](https://docs.github.com/en/code-security/secret-scanning/introduction/supported-secret-scanning-patterns)). An empirical study warned that naive entropy/regex scanning produces high false positives, and its multi-stage validated regexes reached ~99% precision on matched patterns ([NDSS 2019](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_04B-3_Meli_paper.pdf)). Consequence: provider formats (`AKIA…`, `ghp_…`, `xoxb-…`, PEM private-key headers, credentialed connection URLs) are strong diff-local evidence; generic high-entropy hits are weak and should be surfaced as evidence gaps, not findings. Diff-only scanning also misses secrets already in history and secrets added then removed within the PR.

13. **CI and infrastructure anti-patterns are syntactically detectable in the diff.** Workflow files must be stored in `.github/workflows` ([workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)); GitHub recommends pinning actions to a **full-length commit SHA** because tags can be moved ([secure use](https://docs.github.com/en/actions/reference/security/secure-use)); `pull_request_target` has documented security risks ([events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request_target)). Workflow `permissions:`, `uses:`, `secrets.` and checkout refs are plain YAML, readable with Contents read. Consequence: a changed workflow that adds an unpinned `uses:`, `permissions: write-all`, or `pull_request_target` with PR-head checkout is strong, diff-local security evidence — independent of language.

14. **Rulesets are the richest blast-radius source inside the surface.** With Metadata read the branch-rules response yields: required status checks with `context` + `integration_id` and `strict_required_status_checks_policy`; the `pull_request` rule (`required_approving_review_count`, `require_code_owner_review`, `require_last_push_approval`, `required_review_thread_resolution`, `allowed_merge_methods`, `dismiss_stale_reviews_on_push`); required workflows with `path`, `ref`, `sha` and **`repository_id`** (a workflow may live in another repository); required deployments with `required_deployment_environments`; and `merge_queue` with `grouping_strategy` (`ALLGREEN`/`HEADGREEN`) ([get rules for a branch](https://docs.github.com/en/rest/repos/rules#get-rules-for-a-branch)). Ruleset objects also expose `bypass_actors` and `current_user_can_bypass` ([rulesets](https://docs.github.com/en/rest/repos/rules#get-all-repository-rulesets)). Consequence: gate strength, merge batching, external workflow dependencies and who can bypass are knowable without Administration read. `HEADGREEN` in particular means only the group head must pass required checks — a weaker gate than per-PR checks.

15. **Rulesets and classic protection are plan-gated, and classic protection details are not readable.** Rulesets are available in public repositories on Free and in public+private repositories on Pro/Team/Enterprise Cloud ([available rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)); protected branches follow the same public-Free / private-paid split ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)). Every classic branch-protection endpoint requires **Administration read**; the dedicated endpoint returned 404 to a non-admin token and 401 anonymously on 2026-12-02 ([branch protection API](https://docs.github.com/en/rest/branches/branch-protection#get-branch-protection)). `GET /repos/{owner}/{repo}/branches/{branch}` requires only **Contents read** and returns `protected`; in observation on 2026-12-02 it also returned a partial `protection.required_status_checks` (contexts and checks with `app_id`) to an **anonymous** caller for `cli/cli@trunk`, while `GET .../protection` returned 404 to a non-admin token ([branches API](https://docs.github.com/en/rest/branches/branches#get-a-branch)). The partial subset is not documented as a stable contract: use it as corroboration only; rulesets remain the documented baseline (#8).

16. **Deployment and environment state are outside the surface.** Deployments require `Deployments` read and can be filtered by `sha`, `ref`, `environment` and `task` — directly answering "was this commit deployed, and where" ([deployments API](https://docs.github.com/en/rest/deployments/deployments#list-deployments)). Environments and their protection rules require `Actions` read ([environments API](https://docs.github.com/en/rest/deployments/environments#list-environments)). Environment availability is plan-gated: public repos on all current plans; private/internal only Pro/Team/Enterprise; required reviewers and wait timers on private repos only for Enterprise ([manage environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)). Consequence: the single strongest blast-radius fact — "is this running in production?" — is `unknown` in Increment 1 unless the surface widens.

17. **Releases and tags give shipped-state and immutability evidence.** Releases require Contents read and expose `tag_name`, `target_commitish`, `draft`, `prerelease`, `immutable`, `published_at` ([releases API](https://docs.github.com/en/rest/releases/releases#list-releases)); repository tags require Metadata read ([tags](https://docs.github.com/en/rest/repos/repos#list-repository-tags)). Immutable releases (public preview) lock the tag and assets after publication: the tag cannot be moved or deleted while the release exists, and the tag name cannot be reused after deletion ([immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)). Consequence: if the PR's merge commit is an ancestor of a release tag, the change is already published; if that release is immutable, publication is irreversible and rollback requires a new version. Ancestry is testable with `GET /compare/{tag}...{merge_sha}` (Contents read).

18. **CODEOWNERS is readable, but ownership must be computed; revert evidence is heuristic.** CODEOWNERS is searched in `.github/`, repository root, then `docs/` (first found), is read from the **base branch**, is capped at 3 MB, and the **last matching pattern wins** ([CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)); a syntax-errors endpoint exists with Contents read ([CODEOWNERS errors](https://docs.github.com/en/rest/repos/repos#list-codeowners-errors)). Reverting a merged PR creates a **new PR** and requires write access ([reverting a PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/reverting-a-pull-request)); GraphQL exposes only `revertUrl`/`revertResourcePath`, no structured "reverted by" link (live schema introspection, 2026-12-02). Revert detection must therefore scan commit messages/PR titles ("This reverts commit …", `Reverts #N`) — a convention, not an API contract — or use search (30 requests/min; code search only indexes the default branch) ([search rate limits](https://docs.github.com/en/rest/search/search#rate-limit)). Consequence: revert history is corroborating evidence of reversibility, never proof.

19. **Collection is rate-bound and must budget content reads.** Installation tokens get 5,000 requests/hour, scaling +50 per repository/user above 20 with a 12,500 cap; GitHub Enterprise Cloud installations get 15,000; secondary limits allow ~900 points/minute ([rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)). Directory contents are capped at 1,000 files and recursive trees at 100,000 entries / 7 MB with `truncated: true` ([contents](https://docs.github.com/en/rest/repos/contents#get-repository-content), [trees](https://docs.github.com/en/rest/git/trees#get-a-tree)); compare shows up to 300 changed files for the entire comparison, only on the first page ([compare](https://docs.github.com/en/rest/commits/commits#compare-two-commits)). Consequence: use `patch` for all files and full contents only for high-signal paths within a per-PR budget; cache by blob `sha`; record every skipped read as an evidence gap. A 2,000-file PR with base+head reads would consume most of an installation's hourly budget.

20. **Existing security check runs are free-rider evidence.** Check runs require only `Checks` read and expose `output.title`, `output.summary`, `output.text` and annotations ([check runs API](https://docs.github.com/en/rest/checks/runs#get-a-check-run)). If a repository already runs a dependency-review, secret-scanning or SAST workflow, its check-run output may contain vulnerability summaries. Content is producer-defined free text, so parse opportunistically and label it medium reliability; never treat a passing security check as proof of absence.

### Reversibility evidence

GitHub never proves reversibility; it only moves the prior. Use positive evidence for `reversible`, and require an explicit destructive signal or operator declaration for `irreversible`.

| Class | Evidence that supports it | What still defeats it |
|---|---|---|
| `reversible` | Code/config-only change: no migration, IaC or deploy files (Finding 1); a comparable change was reverted before (Finding 18); change is gated by a flag in the diff | Flag state unknown; revert may conflict ([reverting a PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/reverting-a-pull-request)); hidden runtime coupling |
| `reversible with effort` | Touches deploy/IaC/release config, lockfiles, or a migration with an up/down pair; no deployment record; release is mutable | Rebuild/redeploy may not be atomic; old artifact may be unavailable; environment state unknown (Finding 16) |
| `irreversible` | Destructive schema/data change (`DROP`, `TRUNCATE`, type narrowing, backfill) in a migration path; merge commit already in a published **immutable** release; operator declares non-rollbackable | Lexemes can be false positives in tests/fixtures; migration may be additive despite the path; release may not contain the merge |
| `unknown` | Binary/oversized file with no `patch`; migration compatibility unknown; deployment state or flag state unavailable | — |

Release evidence: `immutable` is on the release object ([releases API](https://docs.github.com/en/rest/releases/releases#list-releases)); tag/asset locking semantics are documented ([immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)). Merge-in-release is testable with `GET /compare/{tag}...{merge_sha}` ([compare](https://docs.github.com/en/rest/commits/commits#compare-two-commits)).

## Signal inventory

Availability legend: **API** = inside the settled surface; **API+perm** = needs a permission outside it; **API+plan** = needs a plan/product; **Infer** = derived from in-surface data plus heuristics; **Operator** = must be configured; **No** = unavailable. Reliability is this report's assessment of how safely the signal can drive a rating, not a GitHub metric. Permission and plan citations are in the corresponding findings; endpoint-level permission blocks are in the REST docs under Sources.

| Category | Signal | Availability | Permission / plan | Reliability |
|---|---|---|---|---|
| Change shape | Changed paths, status, per-file additions/deletions/changes | API | Pull requests (read) | High; 3,000-file cap |
| Change shape | Per-file patch hunks | API | Pull requests (read) | High for text; absent for binary/oversized |
| Change shape | Rename / delete / copy | API | Pull requests (read) | High for status; rename is similarity heuristic |
| Change shape | Binary file detection | Infer | Pull requests (read) | Medium: absent `patch`, extension, blob NUL check |
| Change shape | Generated / vendored classification | Infer | Contents (read) | Medium: `.gitattributes` + Linguist-like rules |
| Change shape | Language of a path | API + Infer | Metadata (read) for `/languages`; extension map | Medium |
| Change shape | Executable-bit / mode change | Infer | Contents (read), tree API | Medium; not in files API |
| Change shape | Submodule pointer change | Infer | Contents (read) | Medium; supply-chain blind spot |
| Supply chain | Added/removed dependencies + manifests + scope | API | Contents (read); graph must be enabled | High |
| Supply chain | Known vulnerabilities for added deps | API | Contents (read); graph enabled | High; reachability unknown |
| Supply chain | SBOM (SPDX), async report | API | Contents (read) | High; async, report retained ~1 week, sync endpoint closed 2026-11-13 |
| Supply chain | Global advisory lookup by package/version | API | No permissions | High for advisory data; version resolution is ours |
| Supply chain | Dependabot alerts (existing posture) | API+perm | Dependabot alerts (read); all plans | High |
| Supply chain | Dependency review product | No (API) | Public free; org Team+ Code Security | n/a |
| Supply chain | Code scanning alerts | API+perm+plan | Code scanning alerts (read); public free / Team+ Code Security | High when licensed |
| Supply chain | Secret scanning alerts | API+perm+plan | Secret scanning alerts (read); public free / Team+ Secret Protection | High when licensed |
| Supply chain | Repository security advisories | API+perm | Repository security advisories (read); public repos only | High but public-only |
| Supply chain | Secret-like strings in added lines | Infer | Pull requests / Contents (read) | High for provider formats; low for generic |
| Supply chain | Action references / unpinned `uses:` | Infer | Contents (read) | High (syntax) |
| Security surface | CI workflow changes (`.github/workflows/**`) | API | Contents (read) | High (GitHub-defined path) |
| Security surface | IaC / deploy files (`Dockerfile`, `*.tf`, `helm/`, `k8s/`) | Infer | Contents (read) | Medium (convention) |
| Security surface | Policy files (`CODEOWNERS`, `SECURITY.md`, rulesets-as-code) | Infer | Contents (read) | Medium–High |
| Security surface | Auth / authorization paths | Infer | Contents (read) | Low–Medium (naming) |
| Security surface | Crypto / key-handling paths | Infer | Contents (read) | Low–Medium (naming) |
| Security surface | Sensitive-data / fixture / seed paths | Infer + Operator | Contents (read) + config | Low without operator data classes |
| Security surface | Repository visibility (public leak exposure) | API | Metadata (read) | High |
| Security surface | Security feature enablement (`security_and_analysis`) | No | Repo admin / org owner or security manager | n/a; absent for non-admins |
| Security surface | Security check-run output from existing CI | API | Checks (read) | Medium (producer-defined text) |
| Blast radius | CODEOWNERS owners for changed paths | API + Infer | Contents (read) | Medium–High; must implement matching |
| Blast radius | Required checks + app ids + strict policy | API | Metadata (read) | High |
| Blast radius | Required pull-request reviews / code-owner review | API | Metadata (read) | High |
| Blast radius | Required workflows (incl. external repo/ref/sha) | API | Metadata (read) | High |
| Blast radius | Required deployment environments | API | Metadata (read) | High (names only) |
| Blast radius | Merge queue + grouping strategy | API + plan | Metadata (read); public org / private GHEC | High where available |
| Blast radius | Ruleset bypass actors | API | Metadata (read) | High |
| Blast radius | Classic branch protection rules | API+perm | Administration (read) | High but blocked |
| Blast radius | Branch is protected (boolean) | API | Contents (read) | High; rule details not contractual |
| Blast radius | Deployment records (`sha`, `environment`) | API+perm | Deployments (read) | High but blocked |
| Blast radius | Environments + protection rules | API+perm+plan | Actions (read) | High but blocked; plan-gated |
| Blast radius | Releases / tags / shipped state | API | Contents / Metadata (read) | High |
| Blast radius | Immutable release | API | Contents (read) | High |
| Blast radius | Revert commits / revert PRs | Infer | Pull requests / Contents (read), search | Medium (message convention) |
| Blast radius | Migration / schema-change paths | Infer | Contents (read) | Medium (framework convention) |
| Blast radius | Destructive SQL / backfill lexemes | Infer | Contents (read) | Medium; test/fixture false positives |
| Blast radius | Feature flags / kill switches | Operator | n/a | n/a |
| Blast radius | Service/module map, criticality, traffic | Operator | n/a | n/a |

## What must be operator-supplied or unknown

**Operator-supplied configuration (not derivable from GitHub).**
- Critical-path and service map: which directories are auth, payments, data, or externally consumed APIs, and which modules are shared libraries. Monorepos defeat path heuristics; GitHub has no service catalogue.
- Production topology and deployment expectations: what "deployed" means for this repository, which environments are production, and whether a merge auto-deploys.
- Feature-flag inventory and kill switches, including which flags gate the changed code and whether they are on in production.
- Data classification and volumes: which tables/files hold regulated or user data, expected row counts, backup/restore policy, and migration rollback policy.
- External consumers: public API/SDK/schema compatibility promises, pinned clients, and release channels.
- Security scan coverage: which scanners run, on which paths, and whether the repository is licensed for Code Security / Secret Protection. GitHub will not tell a non-admin App.
- Expected checks for repositories without rulesets (the additive operator list already decided in #8).
- Revert/rollback runbooks and maintenance windows.

**Unknown today but obtainable if the surface widens (permission- or plan-blocked).**
- Deployment state and environment protection: `Deployments` read + `Actions` read; environment reviewers/wait timers may still need a paid plan.
- Classic branch protection details: `Administration` read. The partial `branches/{branch}` object is not a contract.
- Existing vulnerability and secret posture: `Dependabot alerts`, `Code scanning alerts`, `Secret scanning alerts` read; Code/Secret Security licences for private repositories.
- Repository security advisories only cover public repositories, so they cannot fill the private-repository gap even if the permission is added.
- Scan enablement flags: `security_and_analysis` requires repository admin or org owner/security manager.
- Issue content linked from the PR: the settled surface has no `Issues` permission, so intent is limited to the PR body, commits and reviews.

**Not knowable from GitHub at all — rate `unknown`, never guess.**
- Exploitability and reachability of a vulnerable dependency or a code path; whether untrusted input actually reaches a sink.
- Whether a detected credential is live, already revoked, or valid for a privileged account (validity checks need Secret Protection).
- Whether a schema migration is backward-compatible, whether a backfill completed, and whether rollback would lose writes.
- Runtime configuration, traffic volume, SLO impact, and downstream fan-out.
- Whether a feature flag is enabled, and whether a rollback would be safe under current data.
- Author intent beyond what the PR body, commits and reviews state.
- Whether absent alerts mean "clean" or "not scanned/not licensed/not permitted".

**Rating rules that follow from the evidence.**
1. Rate `unknown` when a required input is permission-blocked, plan-blocked, above a size cap, binary, or unreadable; do not convert absence into a low rating.
2. Treat path-based security classes as **exposure indicators**, not findings. The rubric in #7 requires a concrete failure mode; a path only supplies context.
3. Give dependency vulnerabilities high weight only when `scope=runtime` and the manifest/lock evidence is complete; downgrade when the graph is disabled or the ecosystem is unsupported.
4. Treat unpinned actions, `pull_request_target`, `write-all` and similar workflow patterns as strong syntactic evidence; they are documented anti-patterns, not heuristics.
5. For reversibility, require positive evidence for `reversible` (code-only change, revert history, flag gate) and reserve `irreversible` for destructive migrations, immutable published releases, or operator-declared non-rollbackable operations. Default to `reversible with effort` only when the change touches deploy/infra config but no data.
6. Record evidence completeness (files read vs changed, contents skipped, permissions missing) alongside both ratings so the trail can distinguish "assessed" from "assessed with gaps".

## Sources

GitHub REST and GraphQL:
- https://docs.github.com/en/rest/pulls/pulls#list-pull-requests-files
- https://docs.github.com/en/rest/pulls/pulls#get-a-pull-request
- https://docs.github.com/en/rest/commits/commits#compare-two-commits
- https://docs.github.com/en/rest/commits/commits#get-a-commit
- https://docs.github.com/en/rest/repos/contents#get-repository-content
- https://docs.github.com/en/rest/git/trees#get-a-tree
- https://docs.github.com/en/rest/repos/repos#list-repository-languages
- https://docs.github.com/en/rest/repos/repos#list-repository-tags
- https://docs.github.com/en/rest/repos/repos#list-codeowners-errors
- https://docs.github.com/en/rest/repos/rules#get-rules-for-a-branch
- https://docs.github.com/en/rest/repos/rules#get-all-repository-rulesets
- https://docs.github.com/en/rest/dependency-graph/dependency-review#get-a-diff-of-the-dependencies-between-commits
- https://docs.github.com/en/rest/dependency-graph/sboms#request-generation-of-a-software-bill-of-materials-sbom-for-a-repository
- https://docs.github.com/en/rest/dependency-graph/sboms#fetch-a-software-bill-of-materials-sbom-for-a-repository
- https://docs.github.com/en/rest/dependabot/alerts#list-dependabot-alerts-for-a-repository
- https://docs.github.com/en/rest/code-scanning/code-scanning#list-code-scanning-alerts-for-a-repository
- https://docs.github.com/en/rest/secret-scanning/secret-scanning#list-secret-scanning-alerts-for-a-repository
- https://docs.github.com/en/rest/security-advisories/global-advisories#list-global-security-advisories
- https://docs.github.com/en/rest/security-advisories/repository-advisories#list-repository-security-advisories
- https://docs.github.com/en/rest/deployments/deployments#list-deployments
- https://docs.github.com/en/rest/deployments/environments#list-environments
- https://docs.github.com/en/rest/releases/releases#list-releases
- https://docs.github.com/en/rest/branches/branches#get-a-branch
- https://docs.github.com/en/rest/branches/branch-protection#get-branch-protection
- https://docs.github.com/en/rest/checks/runs#get-a-check-run
- https://docs.github.com/en/rest/search/search#rate-limit
- https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
- https://docs.github.com/en/rest/about-the-rest-api/api-versions
- https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps

GitHub product docs:
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners
- https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- https://docs.github.com/en/actions/reference/security/secure-use
- https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request_target
- https://docs.github.com/en/code-security/getting-started/github-security-features
- https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-the-dependency-graph
- https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/dependency-graph-supported-package-ecosystems
- https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-dependency-review
- https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning
- https://docs.github.com/en/code-security/reference/code-scanning/workflow-configuration-options
- https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning
- https://docs.github.com/en/code-security/secret-scanning/introduction/supported-secret-scanning-patterns
- https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories
- https://docs.github.com/en/code-security/security-advisories/working-with-global-security-advisories-from-the-github-advisory-database/about-the-github-advisory-database
- https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases
- https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/reverting-a-pull-request
- https://docs.github.com/en/repositories/working-with-files/managing-files/customizing-how-changed-files-appear-on-github
- https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests

First-party code and research:
- https://github.com/github-linguist/linguist/blob/main/lib/linguist/vendor.yml
- https://github.com/github-linguist/linguist/blob/main/lib/linguist/generated.rb
- https://github.com/github-linguist/linguist/blob/main/docs/overrides.md
- https://git-scm.com/docs/git-diff#Documentation/git-diff.txt---find-renamesn
- https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_04B-3_Meli_paper.pdf

Observed live API behaviour (2026-12-02, read-only):
- `GET https://api.github.com/repos/cli/cli/branches/trunk` (anonymous) returned `protected: true` plus a partial `protection.required_status_checks`; `GET .../branches/trunk/protection` returned 401 anonymous / 404 for this non-admin token.
- `GET https://api.github.com/repos/cli/cli` omitted `security_and_analysis`; the same field was present for a repository this account administers.
- GraphQL introspection of `PullRequest`, `PullRequestChangedFile`, `MergeStateStatus` and `PullRequestChangedFile.changeType` on 2026-12-02.
