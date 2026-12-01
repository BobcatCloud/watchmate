# Research: secret scanning and redaction tooling (ticket #5)

Status: research note, not a decision. The pipeline choice belongs to ticket #9
("Define the decision-trail and redaction model"). All sources accessed 2026-12-02.
Versions measured locally: gitleaks 8.30.1, trufflehog 3.100.1, detect-secrets 1.5.0.

Constraints taken from the map and PRD: the application is proposed
AGPL-3.0-only; review is language-agnostic; secrets must be excluded from models,
logs, and retained evidence; the trail must record scanner inputs, outputs,
exclusions, and completeness; one image with separate process roles is preferred.

## Bottom line

Use **gitleaks as a pinned, statically linked binary inside the review-worker
image**, an **operator-owned rules file**, and an **in-process redaction pass** that
masks finding byte-spans in the exact payload about to be sent to the provider,
looping until a re-scan is clean. Findings never block a review; only a failed,
timed-out, or still-dirty scan blocks the provider call. GitHub secret scanning is
supplementary evidence at most (plan-gated, asynchronous, read-only API), and
detect-secrets / trufflehog / a hand-rolled scanner lose on integration and
determinism for Increment 1.

The rest of this note is the evidence and the concrete pipeline.

## Comparison

| | gitleaks | trufflehog | detect-secrets | GitHub secret scanning | small in-process scanner |
|---|---|---|---|---|---|
| License / SPDX | MIT ([LICENSE](https://github.com/gitleaks/gitleaks/blob/master/LICENSE), [SPDX MIT](https://spdx.org/licenses/MIT.html)) | AGPL-3.0 ([LICENSE](https://github.com/trufflesecurity/trufflehog/blob/main/LICENSE), [SPDX AGPL-3.0-only](https://spdx.org/licenses/AGPL-3.0-only.html); GitHub labels it `AGPL-3.0`) | Apache-2.0 ([LICENSE](https://github.com/Yelp/detect-secrets/blob/master/LICENSE), [SPDX Apache-2.0](https://spdx.org/licenses/Apache-2.0.html)) | service, not a dependency; repository plan gates availability ([docs](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)) | own code, no third-party license |
| AGPL-3.0-only compatibility | Compatible (permissive; MIT/Expat is GPL-compatible per [FSF](https://www.gnu.org/licenses/license-list.en.html#Expat)); keep copyright notice | Same license family; no conflict. Note FSF's caveat that AGPLv3 and GPLv3 code cannot be mixed in either direction, which does not apply here ([FSF](https://www.gnu.org/licenses/license-list.en.html#AGPL)) | Compatible: Apache-2.0 is GPLv3-compatible ([FSF](https://www.gnu.org/licenses/license-list.en.html#apache2), [ASF](https://www.apache.org/licenses/GPL-compatibility.html)); keep LICENSE/NOTICE | n/a | n/a |
| Form | single static Go binary, 19.8 MB measured, no dynamic deps; official Dockerfile copies it onto Alpine ([Dockerfile](https://github.com/gitleaks/gitleaks/blob/master/Dockerfile)) | 30.6 MB binary, official image `trufflesecurity/trufflehog` ([README](https://github.com/trufflesecurity/trufflehog#docker)) | Python package, `pip install detect-secrets`; 27 plugins enabled in a default baseline; 33 MB venv measured | REST API only, no scanning call | TypeScript module |
| Scan diffs / selected files | `dir` takes **one** path; `git` scans `git log -p` ranges; `stdin` scans a stream ([README](https://github.com/gitleaks/gitleaks#commands)). `stdin` reports `File: ""` and stream-relative line numbers (measured), so path rules and true line numbers need file mode | `filesystem` accepts multiple paths ([README](https://github.com/trufflesecurity/trufflehog#usage)); `git --since-commit/--branch` for ranges ([README](https://github.com/trufflesecurity/trufflehog#13-scan-in-ci)) | `scan`, `--all-files`, `detect-secrets-hook` for staged files ([README](https://github.com/Yelp/detect-secrets#scanning-staged-files-only)) | scans pushed commits and raises alerts; cannot be pointed at an arbitrary payload ([REST docs](https://docs.github.com/en/rest/secret-scanning/secret-scanning)) | native: any string/slice |
| Custom rules | TOML `[[rules]]` with `regex`, `secretGroup`, `entropy`, `keywords`, `path`, plus global/rule `[[allowlists]]`; can `extend` the built-in config ([README](https://github.com/gitleaks/gitleaks#configuration)) | YAML custom detectors marked **alpha**; verification via webhook; regex+keyword required ([README](https://github.com/trufflesecurity/trufflehog#custom-regex-detector-alpha)) | Python plugin classes and config, custom plugin `path`; can disable built-ins ([README](https://github.com/Yelp/detect-secrets#usage-in-other-python-scripts)) | regex custom patterns, per repo/org, requires Secret Protection, dry-run sample up to 1000 ([docs](https://docs.github.com/en/code-security/secret-scanning/using-advanced-secret-scanning-and-push-protection-features/custom-patterns/defining-custom-patterns-for-secret-scanning)) | whatever is written; no corpus |
| Rule corpus | 222 rules in the default config ([config](https://github.com/gitleaks/gitleaks/blob/master/config/gitleaks.toml)) | 700+ detectors ([README](https://github.com/trufflesecurity/trufflehog#what-is-credential-verification)) | 27 plugins in default baseline (measured) | GitHub-maintained partner/provider patterns + custom | starts at zero |
| Measured speed, 402 files / 2.76 MB | 0.28–0.33 s wall, 18–36 ms in-scanner | 1.23–1.28 s wall, 22.6 ms in-scanner **with `--no-verification`** | 1.45–1.49 s wall | network call, alert latency not measured | not measured; sub-ms per file expected |
| Redaction support | `--redact[=percent]` redacts **report/log output only**, not input; JSON keeps byte columns (`StartColumn`/`EndColumn`), so caller can mask spans ([README](https://github.com/gitleaks/gitleaks#commands)) | JSON includes `Redacted` and `Raw` (raw present unless filtered); verification needs the raw credential | baseline stores SHA-1 `hashed_secret` + line number only, no columns (measured) | alerts only; no payload redaction | native spans |
| False-positive handling | config allowlists by path/regex/stopword; `gitleaks:allow` comments, which can be ignored with `--ignore-gitleaks-allow`; baseline file ([README](https://github.com/gitleaks/gitleaks#configuration)) | verification against the issuing API (network); `--results=verified/unverified/unknown`; `trufflehog:ignore` comments ([README](https://github.com/trufflesecurity/trufflehog#what-is-credential-verification)) | baseline + `audit` labelling; heuristic filters ([README](https://github.com/Yelp/detect-secrets#auditing-a-baseline)) | alert dismissal states (`false_positive`, `used_in_tests`, …) ([REST docs](https://docs.github.com/en/rest/secret-scanning/secret-scanning)) | own allowlists |
| Completeness reporting | human-readable log line with scanned bytes; JSON is findings-only; skipped-too-large file warning on stderr (measured) | structured JSON logs include `chunks`, `bytes`, `scan_duration` (measured); SARIF output buffers all results ([README](https://github.com/trufflesecurity/trufflehog#4-scan-a-github-repo-for-only-verified-secrets-and-get-json-output)) | baseline has no coverage metadata | alerts, no coverage metadata for our payload | trivial to emit |
| Integration cost | copy binary into app image, exec per job; Go library exists but undocumented in README and module path is legacy (`github.com/zricethezav/gitleaks/v8`, [go.mod](https://github.com/gitleaks/gitleaks/blob/master/go.mod)) | copy 30 MB binary/image; network egress for verification unless disabled | add Python runtime + venv to a Node/TS image; or run a Python sidecar | add `Secret scanning alerts` read permission to the GitHub App; private repos need GitHub Secret Protection | no runtime; code to own and test |

Two measured false-positive data points on the same corpus: gitleaks reported only
the GitHub-PAT-shaped token and ignored the AWS documentation example key because
the default config allowlists secrets ending in `EXAMPLE`
([config line](https://github.com/gitleaks/gitleaks/blob/master/config/gitleaks.toml));
trufflehog (verification off) reported the same single token; detect-secrets
reported both, i.e. one false positive for this corpus
([plugins](https://github.com/Yelp/detect-secrets/tree/master/detect_secrets/plugins)).

## License reading

- **MIT / Apache-2.0 into an AGPL-3.0-only work**: both are compatible with GPLv3
  ([FSF Apache entry](https://www.gnu.org/licenses/license-list.en.html#apache2),
  [ASF compatibility note](https://www.apache.org/licenses/GPL-compatibility.html)),
  and AGPLv3's terms are GPLv3 plus the §13 network-source paragraph
  ([FSF AGPL entry](https://www.gnu.org/licenses/license-list.en.html#AGPL),
  [AGPL §13](https://www.gnu.org/licenses/agpl-3.0.html)). Obligations are notice
  retention (MIT), LICENSE/NOTICE inclusion (Apache-2.0), and corresponding source
  for the AGPL work itself.
- **trufflehog (AGPL-3.0)**: same license as the proposed application, so embedding
  or shipping the binary does not create a new licensing conflict. If the binary is
  conveyed in the image, its source offer rides along with the application's own
  AGPL source publication. The FSF's AGPL-vs-GPLv3 non-mixing caveat is about GPLv3
  code, not AGPLv3 code.
- **Arm's-length execution** of a scanner as a subprocess is generally treated as
  separate programs rather than a derivative work [INFERENCE]; the AGPL source-offer
  obligation for a conveyed binary still applies regardless. Final dependency and
  copyright review is explicitly a release gate in the map, not an Increment 1 build
  decision.

## Candidate pipeline

```
GitHub PR event (head SHA)
  → CI-green gate (already required)
  → context selection: changed files, hunks, PR title/body, commit messages, size caps
  → write selected post-image files to a 0700 temp dir at repo-relative paths
  → PASS 1  gitleaks dir --config <operator.toml> --redact --report-format json
            (path-aware rules; evidence: findings + per-file inventory)
  → assemble provider payload as ordered, labelled text segments
  → PASS 2  gitleaks stdin on the concatenated payload (no path rules, exact bytes)
  → mask finding byte-spans in the payload segments; repeat PASS 2 (max 3)
  → require zero residual findings
        clean      → provider request with the redacted payload only
        not clean  → status=incomplete; NO provider call; post "review unavailable"
  → persist redacted payload (content-addressed) + scan record + findings metadata
  → delete temp dir in finally
```

Why two passes: path-based rules (`.env`, `*.pem`, lockfiles) only fire when
gitleaks sees a file path, and `stdin` mode loses paths and true line numbers
(measured: `File: ""`, diff-relative lines). But the submission gate must cover the
**exact bytes** leaving the process, including removed diff lines, PR body, and
commit messages — which is what PASS 2 does. Masking in PASS 2 needs no raw secret:
gitleaks' `--redact` blanks `Match`/`Secret` in the report while keeping
`StartLine`/`StartColumn`/`EndColumn`, and those columns are 1-based **byte** offsets
with an exclusive end (verified with a multi-byte character: `café` shifted the
column by one per extra byte).

### Redaction mechanics

- Replace each span with `[REDACTED:<rule-id>]`; keep newlines inside multi-line
  spans so downstream line references stay stable.
- Apply replacements from the highest byte offset downward so earlier offsets remain
  valid.
- Re-scan after masking. If findings remain (overlapping rules, nested spans,
  repeated occurrences), mask again; after 3 passes mark the run incomplete rather
  than sending anything.
- Evidence keeps rule id, path, line/column span, entropy, and the gitleaks
  `Fingerprint` (`path:rule:line`); never the matched text. The stored payload is the
  redacted payload, so "before retention" and "before provider submission" are the
  same artifact, not two divergent copies.
- Mask every finding regardless of confidence. A false positive costs a masked
  token; a false negative costs a leak, so bias to over-masking.

### Scanner invocation (security-relevant flags)

- `--config <operator.toml>`: always explicit. Without it, gitleaks falls back to
  `(target path)/.gitleaks.toml` ([README](https://github.com/gitleaks/gitleaks#load-configuration)),
  i.e. a contributor could ship a config that disables rules.
- `--gitleaks-ignore-path <operator dir>`: do not read the repo's `.gitleaksignore`.
- `--ignore-gitleaks-allow`: ignore `gitleaks:allow` comments in PR content, which
  are otherwise an unauthenticated suppression channel.
- `--exit-code 0`: findings then exit 0 and only real errors are non-zero (measured:
  leak=0, bad config/missing path=1), so exit status separates "found" from "failed".
- `--redact=100`, `--max-target-megabytes`, `--timeout`, `--no-banner`; run as
  non-root with a read-only temp dir, no network, CPU/memory/time limits.
- Do **not** run `gitleaks git` on the customer repo: it shells out to `git log -p`
  ([README](https://github.com/gitleaks/gitleaks#git)) and inherits untrusted git
  config risk; trufflehog documents exactly this class of issue (CVE-2025-41390,
  [README](https://github.com/trufflesecurity/trufflehog#10-scan-a-local-git-repo)).
  Scan a temp directory instead.

### Completeness record

Per review, persist alongside the redacted artifact:

- scanner name/version, rules file SHA-256, enabled-rule count;
- input inventory: path, bytes, SHA-256 of each scanned file;
- exclusions with reason (`too_large`, `binary`, `not_selected`, fetch failure);
- findings: rule, path, start/end line and column, entropy, fingerprint;
- redaction passes, residual finding count (must be 0), duration, exit codes;
- status: `clean` | `incomplete` | `failed`.

`clean` is required before the provider call and before the decision is recorded as
reviewed. `incomplete` produces an explicit "analysis incomplete" check rather than a
passing review. This matches the PRD rule that incomplete analysis can never read as
success.

### False positives and gaps

- Central, reviewed allowlists in the operator TOML (paths, regexes, stopwords), with
  the config hash in evidence so a suppression is auditable.
- No per-PR triage and no contributor-supplied baselines: an FP only masks text, so
  it does not need an approve/reject workflow.
- Known blind spots to document: regex/entropy detection only; base64/other encodings
  are not decoded by default (`--max-decode-depth` defaults to 0,
  [README](https://github.com/gitleaks/gitleaks#commands)); secrets already in the
  base branch are out of scope because only the PR's selected context is scanned.
- Detection is best-effort; the PRD's "redacted secret scanning" is evidence, not a
  guarantee that a PR contains no secrets.

### GitHub secret scanning: supplementary only

Availability is plan-gated for private repositories (GitHub Secret Protection on Team
or Enterprise Cloud) while public repositories scan automatically
([docs](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)).
The REST API exposes existing alerts (list/get/update) and needs the "Secret scanning
alerts" repository permission (read); it can 404 when scanning is unavailable
([REST docs](https://docs.github.com/en/rest/secret-scanning/secret-scanning)).
Custom patterns are configured per repository/organization and require Secret
Protection ([docs](https://docs.github.com/en/code-security/secret-scanning/using-advanced-secret-scanning-and-push-protection-features/custom-patterns/defining-custom-patterns-for-secret-scanning)).
Consequences: it cannot scan a payload before submission, alerts are produced by
GitHub's push-time pipeline rather than our request, and enabling it adds an App
permission plus a paid-plan dependency. Treat it as optional enrichment in the trail;
never as the redaction gate.

## Rejected for Increment 1

- **trufflehog**: correct license and strong detector corpus, but its differentiator
  is live verification — it sends candidate credentials to the issuing service
  ([README](https://github.com/trufflesecurity/trufflehog#what-is-credential-verification)),
  which is the opposite of "do not transmit secrets" and makes results depend on
  network and credential liveness. With `--no-verification` it is a heavier gitleaks
  (30 MB, ~1.25 s wall vs ~0.3 s measured), and custom detectors are alpha.
- **detect-secrets**: Apache-2.0 and a usable Python library, but it needs a Python
  runtime in a TypeScript service image, reports only line numbers and SHA-1 hashes
  (weaker redaction input), and was ~5× slower on the same corpus.
- **Hand-rolled scanner**: cheapest runtime, but starts at zero rules against
  gitleaks' 222 and needs its own FP tuning and maintenance. Only reconsider if
  subprocess execution is impossible in the deployment sandbox.

## Measurements

Corpus: 402 files, 2,762,000-ish bytes of generated TypeScript plus a README, one
GitHub-PAT-shaped token and the AWS documentation example key; 3 runs each, warm
cache, arm64 Linux, bash `time`, wall clock.

| command | wall clock | in-scanner | findings |
|---|---|---|---|
| `gitleaks dir --redact -f json bench` | 0.284 / 0.326 / 0.326 s | 18 / 32.5 / 35.7 ms | 1 |
| `detect-secrets scan --all-files bench` | 1.448 / 1.489 / 1.491 s | n/a | 2 |
| `trufflehog filesystem bench/src --no-verification --json` | 1.228 / 1.260 / 1.284 s | 22.6 ms | 1 |

Artifact sizes: gitleaks binary 19.8 MB (static, stripped); trufflehog binary
30.6 MB; detect-secrets venv 33 MB (591 `.py` files). gitleaks default config:
3,209 lines, 222 rules.

Caveats on the numbers: wall clock is dominated by process startup (gitleaks ~0.25 s,
trufflehog ~1.2 s), so per-PR cost is small either way; trufflehog with verification
enabled would add network round-trips per candidate; detect-secrets ran with
`--all-files` because it refuses to scan a non-git directory otherwise (measured);
the corpus is synthetic, so rule hit rates are not representative.

## Open points for ticket #9

1. Whether `incomplete` scanning blocks only the provider call or also the posted
   check, and the exact wording of the "analysis incomplete" result.
2. Whether to request the `Secret scanning alerts` permission at all, given install
   friction and plan gating.
3. Placeholder format shown to the model (`[REDACTED:rule]` vs a neutral token) and
   whether the model should be told redaction happened.
4. Rules-file ownership: operator-mounted config vs image default plus overrides, and
   how config changes are versioned in the trail.
5. Whether the second scan of provider output is needed before retention (input is
   already redacted, so this is likely unnecessary).
