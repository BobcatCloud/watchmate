# Research: rating calibration

Scope: what is measurable about rubric-based LLM ratings (especially for code review), which
calibration methods are practical for a small self-hosted deployment, and what Increment 1 may
defensibly claim about a categorical rating. Sources are primary papers, first-party vendor
documentation, and industrial deployments; every factual claim carries a source tag resolved in
`## Sources`. Where a conclusion is a design inference rather than a measured result it is marked
**[inference]**.

## Findings

### 1. Run-to-run reliability is poor for verdicts and moderate for rubrics, and temperature 0 does not fix it

- Repeated identical pairwise judgments flip on 11–14% of re-runs on average; the newest models
  flip as often as 2024 models. About 11 repeated trials are needed to stabilize a scalar verdict,
  and forced-choice verdicts diverge from scalar scores on the same item. Position-order effects
  decide 21–41% of matched comparisons even when a first-position check reports the judge as
  unbiased. [S1]
- A reliability audit across six frontier models, five prompt formats, two orders, three
  temperatures, and ten repetitions found verdicts changing across identical replications at
  temperature zero; order swaps flip the majority of verdicts on challenging items; the most
  deterministic judge achieved perfect consistency by repeating the same wrong verdict and agreed
  with ground truth 51% of the time. Reliability was item-specific, not model-level. Notably,
  moving from pairwise win-rate to holistic rubric scoring improved trustworthiness more than any
  single prompting intervention. [S2]
- Two small open-weight judges scored with the same rubric three times per item were 97.3% and
  92.3% self-consistent, yet correlated with human scores at Pearson 0.275 and 0.340. High
  self-consistency is therefore not evidence of validity. [S3]
- Eight code-quality judges (four LLMs × strict/objective/lenient roles, 3,000 scoring records,
  250 samples) reached only moderate inter-judge consistency: ICC = 0.457–0.565, i.e. the judges
  are not interchangeable. Role-prompt "attitude" shifted scores with Cohen's d > 0.9 in most
  comparisons. [S4]

Decision consequence: a single sample of a categorical rating is not a reliable measurement.
Report a per-item stability estimate (e.g. 3 samples, exact agreement) and never treat one
sample as deterministic, even at temperature 0.

### 2. Scale granularity changes the label, and finer scales do not buy reliability

- Crossing 2 formats × 4 ranges (3, 5, 11, 21 points) × 2 signs across 3 tasks and 5 LLMs, changing
  one scale design element shifted normalized scores by about 0.10 on average and moved roughly
  20% of texts into a different category. Rubric-based prompting did **not** reduce this
  sensitivity. [S5]
- Comparing humans and LLMs on three scales and six benchmarks with intraclass correlation, the
  0–5 scale gave the strongest human–LLM absolute agreement; scale choice substantially shifted
  human–LLM agreement even when within-group panel reliability was high. [S6]
- Across 10 reasoning models, changing the rating scale alone shifted measured bias by up to 0.93
  points on a 1–7 scale; model identity was the dominant source of variance, and design choices
  shifted leniency by up to 28.9 percentage points. [S7]
- No located study compares 3- versus 4- versus 5-level *categorical severity* labels for code
  review; the LLM scale studies use 3/5/11/21-point and 0–10 scales, so a 4-level design is
  untested. The closest evidence says every additional boundary is a decision the judge makes
  unstably, and recategorization rates around 20% are the expected cost of changing the scale.
  [S5][S6][S7]

Decision consequence: pick one ordinal scale (3 levels + `unknown` is the smallest that still
distinguishes "no issue", "worth a look", "act now" **[inference]**), freeze it, and never compare
ratings produced under a different scale. Do not add a 4th or 5th level without a measured gain in
agreement on a labeled sample.

### 3. Anchoring is strong, and warnings do not remove it

- Feeding prior scores or revision metadata as context anchors judgments toward those values:
  |Cohen's d| up to 0.71 across 192,000 evaluations; on categorical industry data, anchored
  metadata blocked 48% of error corrections and flipped 10.18% of correct judgments to a wrong
  label. Neither chain-of-thought nor an explicit "ignore the metadata" warning removed the
  effect. [S8]
- Rubric *scale direction* matters: reversing score anchors without changing criteria produced
  widespread disagreement (violations of "semantic faithfulness"), and averaging both anchor
  directions reduced dependence on one direction without hurting human alignment. [S9]
- Rubric ordering is a second, orthogonal bias: when several criteria are scored in one prompt,
  the order of the criteria shifts the scores; score-option order biases judges toward the first
  or last option, with the direction model-specific. A small number of random permutations
  attenuates the bias. [S10]
- Few-shot anchors can raise consistency (GPT-4 position consistency 65.0% → 77.5%) but the
  authors warn high consistency may not mean high accuracy and that examples can introduce new
  biases. [S11]

Decision consequence: never put a prior WatchMate rating, a human review verdict, a severity
guess, CI status, or author identity in the rating prompt. Keep one canonical rubric order, and
run a two-order (or reversed-anchor) audit sample rather than permuting every production call.

### 4. Judges carry verbosity, self-preference, style, and identity biases with measurable but model-dependent sizes

- MT-Bench documented position bias (GPT-4: 65.0% consistency under swap, 30% biased to first),
  self-enhancement (GPT-4 favored itself by 10% win rate; Claude-v1 by 25%), and verbosity
  (a "repetitive list" attack fooled GPT-4 only 8.7% of the time but Claude-v1 and GPT-3.5 91.3%).
  [S11]
- Self-preference is causally linked to self-recognition: fine-tuning experiments show a linear
  correlation between an LLM's ability to recognize its own outputs and how much it favors them.
  [S12]
- LLM-judge preferences did not correlate with concrete safety, world-knowledge, or
  instruction-following measures; judges prioritized style over factuality and safety. [S13]
- Explicit candidate gender labels changed yes-vote probability by 1.05–1.73 percentage points and
  reversed 2.5–3.3% of decisions relative to an unspecified-identity baseline, varying by model.
  [S14]
- No located study measures authorship or style bias for LLM judgment of *code review*; the
  closest evidence is style-over-substance in general judging [S13] and small identity effects in
  a non-code task [S14]. Treat code-review authorship bias as unmeasured **[inference]**.

Decision consequence: strip author/login, commit message tone, PR description rhetoric, and
generated-by markers from the rating prompt; keep the diff and repository context only. Do not
assume a same-family judge is neutral about AI-generated code.

### 5. Prompt format sensitivity is large enough to swamp rating differences

- Meaning-preserving prompt-format changes produced performance differences of up to 76 accuracy
  points on LLaMA-2-13B, persisted with larger models, more few-shot examples, and instruction
  tuning, and correlated only weakly across models. [S15]
- This is the same mechanism behind the scale/order effects above [S5][S9][S10]: a rating is a
  property of (model, prompt, rubric, order), not of the code alone.

Decision consequence: the prompt and rubric are part of the measurement instrument. Version them
and bind every rating to that version (WatchMate already embeds an analysis revision in findings
per issue #7).

### 6. On hard judgment tasks, strong judges are near chance

- JudgeBench converts difficult knowledge/reasoning/math/coding pairs into objectively labeled
  preference pairs; many strong models, including GPT-4o, performed only slightly better than
  random guessing. [S16]
- G-Eval, the canonical rubric+CoT judge, reached Spearman 0.514 with humans on summarization —
  useful but far from a measurement instrument. [S17]
- Open evaluator models trained for rubric judging (Prometheus 2) achieve the best correlation
  among open evaluators, but that is relative to other evaluators, not an absolute accuracy
  guarantee. [S18]

Decision consequence: do not generalize from "judge agrees with humans on chat quality" to
"judge can rate code risk". Difficulty is task-specific.

### 7. Code-review defect detection: roughly one third of known defects at best

- CR-Bench (584 PRs with a known defect, ground-truth fix, and severity/impact labels) evaluated
  eight agents over four backbones plus Gemini Code Assist: the strongest systems detected about
  33% of known defects (KDDR ≈ 33%); Gemini Code Assist detected 8.1%. [S19]
- On 240 PRs with 739 manually inspected human quality comments, ChatGPT-4 produced ~2.4× more
  comments than humans but found only 10% of the quality issues humans reported; ~40% of its
  *additional* comments pointed to meaningful issues. [S20]
- SWR-Bench (1,000 verified PRs, PR-level context) found current automated review tools
  underperform and are better at functional errors than other categories; multi-review
  aggregation raised F1 by up to 43.67%, i.e. single-pass output is the weak configuration. [S21]
- In production, RovoDev at Atlassian reported 38.70% of its comments triggered later code
  changes (vs. human comments higher), 30.8% lower PR cycle time, and 35.6% fewer human-written
  comments — observational, single-company, not a controlled accuracy measurement. [S22]
- An independent study of 16 GitHub AI review actions (22,000+ comments, 178 repos) found 0.9%–
  19.2% of valid AI comments led to code changes versus 60% for human comments; best tool 19.2%.
  [S23]
- A live user study at Mozilla and Ubisoft (RevMate, LLM + RAG + LLM-as-judge filtering) found
  8.1% and 7.2% of generated comments accepted, another 14.6%/20.5% marked valuable; accepted AI
  comments were as likely as human comments to yield later revisions (74% vs 73%), at a median
  43 s inspection cost per patch. [S24]
- First-party vendor material measures deployment outcomes, not rating validity. GitHub's Copilot
  code review documentation describes capabilities and configuration and does not report a
  measured accuracy or calibration statistic for its review comments [S39]; the industrial papers
  above report resolution/acceptance/cycle time [S22][S23][S24]. None of these establish that a
  *rating* is correct.

Decision consequence: a "no findings" result is the normal, expected output even on defective
code. `low` cannot mean "safe"; it means "this instrument found nothing at this revision".

### 8. Security impact and severity are the weakest link

- SecLLMHolmes (228 scenarios, 8 LLMs, 8 dimensions): responses were non-deterministic even at the
  recommended temperature 0.2; merely renaming functions/variables produced incorrect answers in
  26% of cases, and adding library functions in 17%; no prompting technique was robust. [S25]
- On 240 bug-bounty reports with vendor-validated CVSS vectors, the best prompting configuration
  reached 49.58% exact severity-level accuracy — ten points above always predicting the majority
  class; a fine-tuned 7B model reached at most 56.25%, described as an optimistic upper bound.
  Errors were directional: models overestimated far more than they underestimated and almost
  never recognized low-severity issues. [S26]
- Human security review is itself noisy: two experienced annotators labeling security concerns in
  OpenSSL/PHP reviews reached Cohen's κ = 0.70 and 0.84; developers fixed only 39–41% of raised
  security concerns, with 18–20% left unfixed because reviewers disagreed on the solution. [S27]

Decision consequence: severity is not a calibrated quantity. Keep security findings
evidence-anchored (file, line, CWE-like class, concrete exploit path) and let a human assign
impact; do not emit a numeric CVSS-like score.

### 9. Change risk / blast radius: feature models work, LLM ratings are unvalidated

- A Prime Video deployment-risk model using curated diff-aware features reached average recall
  0.83 and F1 0.81 across production and ApacheJIT; change-volume metrics were noisy, structural
  complexity was the stronger signal. This is a supervised feature model, not an LLM rating. [S28]
- ReDef (3,164 defective / 10,268 clean function-level changes) found code models' predictions
  barely changed under counterfactual diff perturbations (swapped added/deleted blocks, inverted
  polarity), indicating reliance on superficial cues rather than change semantics. [S29]
- No located study validates a zero-shot LLM "blast radius" or "risk" rating against incident
  outcomes. [S28][S29]
- No located study validates an LLM judgment of review effort or "trivial/low-effort change"
  status. Change-volume metrics were noisy risk predictors [S28], and code models' change
  judgments were insensitive to counterfactual diff perturbations [S29]. Review effort should be a
  deterministic heuristic (paths, lines, file types, generated/vendored markers) or `unknown`, not
  an LLM rating.

Decision consequence: blast radius can be *computed* (files, packages, callers, owners, test
coverage, dependency fan-out) but not *judged* reliably by the review model in Increment 1. Ship
a deterministic impact summary; do not label it a rating.

### 10. Humans disagree too, so "human-level" is a weak bar

- In Qt and OpenStack, 11% and 65% of reviews respectively did not reach consensus among reviewers
  and the committer. [S30]
- Human security-comment labeling reached κ = 0.70–0.84 (substantial to almost perfect) only with
  a codebook and adjudication. [S27]
- Standard interpretation bands: κ 0.61–0.80 substantial, 0.81–1.00 almost perfect [S31];
  Krippendorff's α ≥ .800 for reliable coding, .667 as the tentative floor [S32].

Decision consequence: measure agreement against an adjudicated human label set with a written
codebook; a single reviewer's opinion is not ground truth, and "the model disagreed with one
reviewer" is not a defect report.

### 11. Calibration methods that actually move the needle

- **Rubric + CoT (G-Eval)**: best-in-class at its time (Spearman 0.514), but biased toward
  LLM-generated text; useful structure, not calibrated probability. [S17]
- **Custom-criteria evaluator models (Prometheus 2)**: supports direct assessment and pairwise
  ranking against user-defined criteria; best open-evaluator correlation, still relative. [S18]
- **Few-shot anchors**: raised GPT-4 swap consistency 65.0% → 77.5%, with a warning about
  introduced bias and 4× prompt cost. [S11]
- **Rubric/pointwise over pairwise**: holistic rubric scoring was more trustworthy than pairwise
  win-rate under stress testing. [S2] Pairwise also cannot express absolute severity.
- **Self-consistency / multi-sample voting**: semantic self-consistency improves reasoning
  benchmarks [S33]; majority vote improved a self-taught evaluator 88.3 → 88.7 on RewardBench
  [S34]; ~11 trials were needed to stabilize verdicts in the coin-flip study [S1]. For WatchMate,
  3 samples is a cost-bounded stability probe, not a calibration procedure **[inference]**.
- **Verbalized confidence**: for RLHF models, verbalized confidences were better calibrated than
  conditional probabilities on TriviaQA/SciQ/TruthfulQA, often cutting ECE by ~50% [S35] — but
  this measures answer confidence, not rubric-label validity.
- **Semantic entropy**: unsupervised uncertainty over meaning-equivalent generations predicts
  accuracy better than baselines [S36]; needs multiple samples and adds cost.
- **Human adjudication + held-out labeled sample**: the only method that establishes validity for
  *this* rubric on *this* repository. Agreement statistics (κ, α, ICC) are the reportable output.
  [S27][S31][S32]
- **Anchor-set drift monitoring**: re-score a frozen, human-labeled anchor set on every
  model/prompt change. In one evaluation, a silent judge version bump was detected as judge drift
  in 60/60 runs with zero judge-to-system misattribution, while a rolling z-test false-alarmed on
  75% of drift-free streams. [S37]

### 12. Drift is structural, not incidental

- "Changing Anything Changes Everything" (CACE): ML systems have undeclared dependencies, so any
  upstream change can alter all downstream behavior; performance monitoring must watch the
  distribution, not just the code diff. [S38]
- Judge drift is ambiguous between a worse product and a changed judge unless a fixed anchor set
  separates them; the anchor design must out-run the process it guards. [S37]
- Provider model aliases change underneath an API; a pinned model name is not a pinned model
  unless the provider guarantees immutability **[inference]**, and prompt/scale changes are
  known to shift labels by the amounts in Findings 2–3 [S5][S8][S9].

## Merge-signal safety

A `high` rating used as a block is a claim that (a) the finding is real, and (b) everything rated
below `high` is safe to merge. The second half is the dangerous one, because it is a negative
claim that cannot be observed in the review output.

Evidence that blocks are unsafe in Increment 1:

- Defect recall is ~33% at best on known-defect PRs [S19]; AI review comments led to code changes
  in only 0.9–19.2% of cases versus 60% for humans [S23]; ChatGPT found 10% of human-reported
  quality issues [S20]. A `low`/`medium` therefore carries a large, unmeasured false-negative rate.
- Labels move under meaning-preserving changes: 11–14% pairwise flips [S1], 20% recategorization
  from scale changes [S5], 17–26% answer changes from identifier/library edits [S25], 10% of
  correct categorical judgments flipped by anchoring metadata [S8].
- Severity is near chance above the majority class in the best case (~50% exact CVSS level)
  [S26]; security reasoning is non-deterministic at temperature 0.2 [S25].
- Hard judgment tasks put strong judges near random [S16], and judge identity dominates variance
  (ICC 0.46–0.57 across judges) [S4].

What would justify a block (later increments, not Increment 1):

1. A **verifiable** finding class, not a holistic rating: the evidence is in the diff and can be
   checked mechanically (committed secret, dependency with a known advisory, failing required CI,
   obvious null dereference with a reproduction). Deterministic checks should own these.
2. **Measured per-class precision** on a repository-specific labeled set with a lower confidence
   bound above the operator's tolerance, plus a reported false-negative estimate from the same
   set. [S19][S27]
3. **Stability**: ≥3 samples and order-variant agreement above a pre-registered threshold. [S1][S10]
4. **Drift coverage**: anchor-set monitoring on every model/prompt change, with a documented
   rollback. [S37]
5. **Human override and audit**: the block is visible, appealable, and every block is logged with
   the pinned instrument version. [S27]
6. **Fail-closed incompleteness**: missing diff, truncated context, redaction failure, or parse
   failure yields `unknown`, never `low`.

What must be labeled `unknown` (not `low`, not `high`):

- diff truncated, files omitted, generated/vendored/binary code, or context budget exceeded;
- parser/schema failure, provider error, secret redaction failure, or incomplete CI evidence;
- stale base (WatchMate's staleness state per issue #17);
- any axis whose anchor-set agreement is below the tentative floor, or whose 3-sample labels
  disagree;
- security impact requiring runtime configuration, deployment topology, or data-flow knowledge
  not present in the repository.

## Claims

Increment 1 may claim:

- That each dimension carries a categorical `low` / `medium` / `high` / `unknown` label produced
  under a pinned rubric, prompt, and model, with the exact analysis revision recorded.
- That an evidence-quality label reflects the presence of named artifacts — exact file/line span,
  reproduction or triggering input, cited rule/standard, test evidence — and never a model's
  verbalized confidence.
- "On a documented, human-adjudicated sample of N PRs from this repository, the rating agreed with
  human labels at [κ/α/ICC] = X, and `high` had precision P (95% CI [a,b])." — only after the
  validation plan runs.
- "The rating is advisory; `unknown` means the instrument could not see enough to rate."

Increment 1 must not claim:

- a calibrated probability ("80% chance this PR has a security bug"), or any numeric confidence
  derived from a verbalized score [S35][S36];
- authorship, intent, or "AI-generated" detection;
- a safety guarantee, or that `low` means mergeable/safe [S19][S23];
- "human-level review" or parity with human reviewers [S20][S23][S24];
- cross-repository or cross-version comparability of ratings [S5][S15];
- that a `high` block is safe, or that a `low` rating bounds the defect count;
- that the judge is deterministic, or that temperature 0 makes it so [S1][S2][S25].

## Practical validation plan

Minimum credible program for a small self-hosted deployment; all steps are cheap relative to
running reviews.

1. **Freeze the instrument.** Version the rubric text, scale labels and order, model identifier,
   temperature, and prompt template. Store them with each rating. Any change bumps the version and
   invalidates cross-version comparison. [S5][S9][S10][S15]
2. **Build a 50–100 PR anchor set per repository.** Stratify by outcome: merged-clean,
   merged-then-reverted/hotfixed, security-labeled, and trivial changes. Two reviewers label each
   PR's dimension ratings independently from a written codebook; adjudicate disagreements. Report
   Cohen's κ or Krippendorff's α per dimension. Target α ≥ .667 as tentative, ≥ .800 as usable;
   below that, collapse the scale. [S27][S31][S32]
3. **Measure judge–human agreement, not just self-consistency.** On the anchor set, report
   confusion matrices per dimension, exact/adjacent agreement, and per-class precision with
   confidence intervals. A high self-consistency number alone is misleading. [S3][S4]
4. **Probe stability.** Re-run 3 samples on the anchor set; report exact agreement and the fraction
   of items whose label changes. If a material fraction moves, the axis is not stable enough to
   surface as a rating. [S1][S2]
5. **Probe order/anchor sensitivity.** Run one reversed rubric order and one reversed
   scale-direction variant on the anchor set; report label flips. Do not permute every production
   call. [S9][S10]
6. **Audit for excluded signals.** Diff the prompt against a checklist: no prior rating, no human
   verdict, no CI status, no author identity, no PR-description sentiment. Run an ablation on the
   anchor set showing each removal does not change labels. [S8][S13][S14]
7. **Wire drift detection.** Re-score the anchor set on every model or prompt change and compare
   paired labels; alert on a shift larger than the sampling noise. Keep the anchor labels frozen
   and out of the review prompt. [S37][S38]
8. **Publish the claim with the number.** e.g. "On N labeled PRs from this repository, the
   `security` axis agreed with adjudicated human labels at α = X; per-class precision for `high`
   was P with 95% CI [a,b]." No number, no claim.
9. **Cost control.** The anchor set is the only place to spend 3× samples and order variants;
   production reviews stay single-pass. This keeps the audit at a bounded monthly cost rather than
   tripling every review.

Not worth building at this scale: pairwise arena-style comparison (cannot express absolute labels,
needs many trials [S1][S2]); fine-tuning an evaluator (needs the labels this plan first produces
[S34]); semantic entropy or verbalized confidence in production (measures answer uncertainty, not
rubric-label validity, and costs extra samples [S35][S36]); full rubric-order permutation on every
call (3× cost for a bias a fixed order plus one audit variant already bounds [S10]).

## Limits and open questions

- **No direct 3/4/5-level categorical comparison for code review.** The scale evidence is from
  sentiment/toxicity/political-leaning and general NLG; applying the 20% recategorization figure to
  severity labels is an extrapolation. [S5][S6]
- **No validated "blast radius" or "change risk" LLM rating.** Feature-based risk models exist
  [S28]; LLM judgments of change semantics are shown to rely on superficial cues [S29]. A
  zero-shot risk label should be treated as unvalidated.
- **No code-review authorship-bias study.** Style-over-substance is measured in general judging
  [S13]; identity effects are measured in a non-code task [S14]. The code-review case is an
  inference.
- **Industrial numbers are not accuracy measurements.** Atlassian's 38.7% resolution and the
  0.9–19.2% GitHub Actions range measure whether comments caused edits, not whether the judgment
  was correct; they are confounded by tool UX, comment quality, and repo norms. [S22][S23]
- **Human labels are noisy.** κ = 0.70 in one security study and 11%/65% non-consensus in
  Qt/OpenStack show the ceiling on "ground truth" is itself limited. [S27][S30]
- **Provider drift is unobservable from inside the prompt.** A model alias can change without a
  version string; only the anchor set detects it. [S37]
- **Security severity is the least trustworthy axis.** Best exact-level accuracy ~50% and
  directional overestimation make a `high` security rating a triage hint, not a decision. [S26]
- **Open: does repository-specific few-shot anchoring help or just overfit?** Few-shot raised
  consistency but may add bias [S11]; the anchor set can test this, but only after labels exist.
- **Open: does a code-specific judge (e.g. a code-tuned evaluator) beat a general frontier model
  on this rubric?** No head-to-head on WatchMate-like tasks was located; SWR-Bench and CR-Bench
  suggest large headroom for all current systems. [S19][S21]

## Sources

S1. Yagubyan, A. (2026). *The Coin Flip Judge? Reliability and Bias in LLM-as-a-Judge
    Evaluation.* GroundLM 2026, ACL. https://aclanthology.org/2026.groundlm-1.64/
S2. Kumar, V., Rathore, D., Moitra, A. (2026). *All Verdicts are Not Equal: Rethinking LLM Judge
    Reliability.* AACL-IJCNLP 2026. https://aclanthology.org/2026.aacl-long.207/
S3. *When Consistency Does Not Mean Reliability: Evaluating Local LLM Judges Against Human
    Ratings.* arXiv:2609.13824. https://arxiv.org/abs/2609.13824
S4. *AI-as-a-Judge for software quality assessment: Consistency, attitude effects, and complexity
    sensitivity in multi-agent code evaluation.* Software Quality Journal (2026).
    https://link.springer.com/article/10.1007/s11219-026-09785-0
S5. *Change the Number, Change the Answer: Assessing Rating Scale Sensitivity in LLM-Based Text
    Scoring.* arXiv:2610.22187. https://arxiv.org/abs/2610.22187
S6. *Grading scale impact on LLM-as-a-judge: human-LLM alignment is highest on 0–5 grading
    scale.* npj Artificial Intelligence (2026).
    https://www.nature.com/articles/s44387-026-00153-8
S7. *How Much Do LLM-as-a-Judge Design Choices Matter? A Systematic Comparison of Prompt Designs,
    Rating Scales, and Models.* arXiv:2610.05094. https://arxiv.org/abs/2610.05094
S8. Kapetanovic, A. et al. (2026). *Anchoring Bias in LLM-as-a-Judge Systems: Prior Scores
    Compromise Evaluation Independence.* arXiv:2608.25869. https://arxiv.org/abs/2608.25869
S9. *Rubric Semantics or Numerical Priors? Auditing Scale-Direction Bias in LLM Judges.*
    arXiv:2611.25588. https://arxiv.org/abs/2611.25588
S10. *Am I More Pointwise or Pairwise? Revealing Position Bias in Rubric-Based LLM-as-a-Judge.*
     Findings of EMNLP 2026. https://aclanthology.org/2026.findings-emnlp.1444/
S11. Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.*
     NeurIPS 2023 Datasets and Benchmarks. https://arxiv.org/abs/2306.05685
S12. Panickssery, A., Bowman, S. R., Feng, S. (2024). *LLM Evaluators Recognize and Favor Their
     Own Generations.* NeurIPS 2024. https://arxiv.org/abs/2404.13076
S13. *SOS-Bench: Do LLM-judge preferences translate to progress on concrete alignment metrics?*
     arXiv:2409.15268. https://arxiv.org/abs/2409.15268
S14. *LLMs Cannot Be Neutral: How Candidate and Evaluator Identities Affect AI Judgments.*
     arXiv:2611.02692. https://arxiv.org/abs/2611.02692
S15. Sclar, M., Choi, Y., Tsvetkov, Y., Suhr, A. (2024). *Quantifying Language Models' Sensitivity
     to Spurious Features in Prompt Design.* ICLR 2024. https://arxiv.org/abs/2310.11324
S16. Tan, S. et al. (2024). *JudgeBench: A Benchmark for Evaluating LLM-based Judges.*
     arXiv:2410.12784. https://arxiv.org/abs/2410.12784
S17. Liu, Y. et al. (2023). *G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment.*
     EMNLP 2023. https://arxiv.org/abs/2303.16634
S18. Kim, S. et al. (2024). *Prometheus 2: An Open Source Language Model Specialized in Evaluating
     Other Language Models.* EMNLP 2024. https://arxiv.org/abs/2405.01535
S19. *CR-Bench-v2: Evaluating the Real-World Utility of AI Code Review Agents.* arXiv:2611.02566.
     https://arxiv.org/abs/2611.02566
S20. *Studying Quality Improvements Recommended via Manual and Automated Code Review.*
     ICPC 2026. https://arxiv.org/abs/2602.11925
S21. Zeng, Z. et al. (2026). *SWR-Bench: Assessing LLM Performance in Real-World Code Review
     Comment Generation.* FSE 2026. https://arxiv.org/abs/2509.01494
S22. *RovoDev Code Reviewer: A Large-Scale Online Evaluation of LLM-based Code Review Automation
     at Atlassian.* ICSE-SEIP 2026. https://arxiv.org/abs/2601.01129
S23. *Does AI Code Review Lead to Code Changes? A Case Study of GitHub Actions.* arXiv:2508.18771.
     https://arxiv.org/abs/2508.18771
S24. *Impact of LLM-based Review Comment Generation in Practice: A Mixed Open-/Closed-source User
     Study.* arXiv:2411.07091. https://arxiv.org/abs/2411.07091
S25. Ullah, S. et al. (2024). *LLMs Cannot Reliably Identify and Reason About Security
     Vulnerabilities (Yet?)* IEEE S&P 2024. https://arxiv.org/abs/2312.12575
S26. *Narratives Mislead: An Empirical Study of How LLMs Misjudge CVSS Severity in Bug Bounty
     Reports.* arXiv:2610.24623. https://arxiv.org/abs/2610.24623
S27. *Toward effective secure code reviews: an empirical study of security-related coding
     weaknesses.* Empirical Software Engineering (2024).
     https://link.springer.com/article/10.1007/s10664-024-10496-y
S28. *Deployment Risk Assessment Using Diff-Aware Features: A Case Study at Prime Video.*
     arXiv:2607.06766. https://arxiv.org/abs/2607.06766
S29. *ReDef: Do Code Language Models Truly Understand Code Changes for Just-in-Time Software
     Defect Prediction?* arXiv:2509.09192. https://arxiv.org/abs/2509.09192
S30. Hirao, T. et al. *The Impact of a Low Level of Agreement among Reviewers in a Code Review
     Process.* NAIST. https://naist-se.github.io/pastpublications/naistse-1134.pdf
S31. Landis, J. R., Koch, G. G. (1977). *The Measurement of Observer Agreement for Categorical
     Data.* Biometrics 33(1):159–174. https://doi.org/10.2307/2529310
S32. Krippendorff, K. (2004). *Reliability in Content Analysis: Some Common Misconceptions and
     Recommendations.* Human Communication Research 30(3):411–433.
     https://doi.org/10.1111/j.1468-2958.2004.tb00738.x
S33. Wang, X. et al. (2023). *Self-Consistency Improves Chain of Thought Reasoning in Language
     Models.* ICLR 2023. https://arxiv.org/abs/2203.11171
S34. Wang, T. et al. (2024). *Self-Taught Evaluators.* arXiv:2408.02666.
     https://arxiv.org/abs/2408.02666
S35. Tian, K. et al. (2023). *Just Ask for Calibration: Strategies for Eliciting Calibrated
     Confidence Scores from Language Models Fine-Tuned with Human Feedback.* EMNLP 2023.
     https://arxiv.org/abs/2305.14975
S36. Kuhn, L., Gal, Y., Farquhar, S. (2023). *Semantic Uncertainty: Linguistic Invariances for
     Uncertainty Estimation in Natural Language Generation.* ICLR 2023.
     https://arxiv.org/abs/2302.09664
S37. *Who Drifted: the System or the Judge? Anytime-Valid Attribution in LLM Evaluation
     Pipelines.* arXiv:2606.15474. https://arxiv.org/abs/2606.15474
S38. Sculley, D. et al. (2015). *Hidden Technical Debt in Machine Learning Systems.* NeurIPS 2015.
     https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems
S39. GitHub Docs. *Copilot code review.*
     https://docs.github.com/en/copilot/concepts/agents/code-review
