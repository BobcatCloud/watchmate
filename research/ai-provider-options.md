# AI provider options for Increment 1 review

**Ticket:** #2 — *Research: AI provider options for Increment 1 review*
**Status:** research input for the provider decision (ticket #6); not a decision
**Snapshot date:** 2026-12-02. All prices and model names are the vendor-published values on that date and will drift.
**Scope:** a self-hosted, BYOK GitHub App that sends a PR diff plus selected repository files to a model and expects a validated findings schema. Review-only; no merge behavior.

Claims are tagged **[C]** confirmed by a primary source, or **[I]** inference/planning assumption. Sources are numbered in §13.

---

## 1. Bottom line

- **All three hosted providers can do the job technically.** Each supports schema-constrained JSON output, a context window of at least 1M tokens on current flagship models, official SDKs, and per-token billing. The meaningful differences are data-retention defaults, published rate-limit behaviour, price shape near the context limit, and how much review-specific quality evidence exists. [C]
- **Review quality is the bottleneck, not provider capability.** A 150-sample study of five models found the best F1 on *real* PRs was 0.066; security issues were found ~70% of the time, logic bugs ~25%, performance bugs ~0%. Cheap models were not worse than expensive ones. [C] A separate GitHub benchmark found that a multi-model ensemble improved precision/recall and *lowered* cost per review. [C]
- **No provider publishes precision/recall for code review on its current models.** Google publishes comparative cybersecurity/coding/long-context benchmark scores; Anthropic publishes agentic-coding scores and a customer anecdote; OpenAI publishes cybersecurity evaluations but no review metric. [C] These are weak proxies for review quality. [I]
- **Candidate recommendation:** Anthropic **Claude Sonnet 5.5** as the Increment 1 default, behind a provider-neutral adapter, with a hard per-review input cap and a monthly spend cap. At 200 PRs/month the modelled cost is ~$15/month (range ~$8–25); at 1,000 PRs/month ~$75/month. [I]
- **Why Anthropic:** cleanest default retention (prompts/outputs not retained by default; no training without permission), stable constrained-decoding structured outputs, 1M context at flat per-token pricing, published per-model rate limits, and an official token-counting endpoint. [C] The review-specific study also happens to include Claude models, though it predates the 5.5 generation. [C]
- **Keep Google and OpenAI as supported alternates, not as the default.** Google Gemini 4 Neon is cheaper than Gemini 4 Carbon and has the strongest published long-context score, but its list price is higher than Sonnet 5.5; OpenAI is viable if the operator accepts `store=false` plus 30-day abuse logs or gets ZDR approval. [C]
- **Local model path is an air-gap option, not the default.** Qwen3.8-27B is Apache-2.0, 262k native context, and runs under Ollama/vLLM with grammar-constrained JSON output, but it shifts GPU operations onto the operator and has no review-specific evaluation. [C]

---

## 2. Comparison table

Prices are USD per 1M tokens, standard tier, vendor list price on 2026-12-02. "Structured output" means schema-constrained decoding, not prompt-only JSON.

| | **Anthropic** | **OpenAI** | **Google** | **Local (Qwen3.8-27B)** |
|---|---|---|---|---|
| Current review-class model | Claude Sonnet 5.5; Haiku 5.5; Opus 5.5 | GPT-6.2 Sol; GPT-6.1 Terra; GPT-6.2 Astra | Gemini 4 Neon; Hydrogen; Carbon | Qwen3.8-27B |
| Price (in/out) | Sonnet 5.5 $2/$10; Haiku 5.5 $0.10/$0.50 (≤100k prompt), $0.50/$2.50 (>100k); Opus 5.5 $4/$20 [2] | Sol $2/$10; Terra $1/$5; Astra $8/$40 [9] | Neon $3/$15; Hydrogen $1.50/$7.50; Carbon $4/$20 [18] | $0 marginal; capex/electricity [I] |
| Structured output | `output_config.format` JSON Schema, constrained decoding, stable; strict tool use [1] | `text.format` JSON Schema, strict mode, constrained decoding [10] | `response_format` JSON Schema, constrained decoding [20] | Ollama `format`; vLLM `structured_outputs`/`response_format` [26][28] |
| Schema gotchas | No recursive schemas, no `oneOf`, no numeric/string length constraints, `additionalProperties:false` required [1] | Strict subset; `additionalProperties:false` required; refusals/incomplete responses must be handled [10] | Very large/deep schemas rejected; `minLength`/`maxLength`/`uniqueItems` stripped and unenforced [20] | Model-dependent; schema in prompt improves reliability [26] |
| Context window | 1M on 4.6+ models incl. Sonnet 5.5; 128k max output [3] | 1,050,000; 922k max input; 128k max output [11][12][13] | 1,048,576 unified; 65,536 default sync output, up to 1M with long decode [19] | 262,144 native, extensible to 1M; Ollama defaults 4k–256k by VRAM [25][27] |
| Long-input price behaviour | Flat across 1M; Haiku 5.5 charges 5× input and output above 100k prompt [2] | Input/cache double and output ×1.5 for the whole request above 272k input [11][12] | Flat per-token; output price includes thinking tokens [18][19] | Fixed hardware; context costs VRAM and latency [I] |
| Review-specific quality evidence | Included in the 5-model study (Sonnet 4.6/Haiku 4.5); no current-model review benchmark [30] | Included via GPT-5.4 mini; no current-model review benchmark [30] | Not in the study; vendor CWE-bench/long-context scores only [24] | No review-specific evidence; vendor SWE-bench Pro 61.7 [25] |
| Data used for training | No without express permission [5] | No since 2023-03-01 unless opt-in [14] | No on paid tier; yes on free/unpaid [22] | No third party; operator controls [C/I] |
| Default retention | Prompts/outputs not retained by default; Covered Models 30 days; flagged content up to 2 years [5] | Abuse logs 30 days; Responses app state 30 days unless `store=false`; ZDR on approval [14] | Paid logs prompts/responses for a limited period for abuse prevention; DPA [22] | None off-box [I] |
| Rate limits | Per-model RPM/ITPM/OTPM by tier; Start 4k RPM / 2M ITPM for Sonnet 5.5; monthly spend cap $500 Start [4] | Per-model RPM/TPM by tier; Build 5k RPM / 1M TPM; Launch 10k/4M; Grow 15k/40M [11] | Per-project, tiered, "not guaranteed"; spend caps $250/$2k/$20k+; 429 RESOURCE_EXHAUSTED [21] | GPU throughput; no vendor limit [I] |
| Retry/timeout | SDK retries 2×, 0.5–8s backoff, honours `retry-after`; stream requests >10 min [6] | SDK retries 429/503; honour `Retry-After`; background mode for long jobs [15][16] | Implement backoff on 429; long decode for long output [21] | Operator-controlled [I] |
| Adapter complexity | Low–medium: Messages API, one schema field, token-count endpoint [1][7] | Medium: Responses API, `store=false`, refusal/incomplete handling [10][14] | Medium: Interactions API (`v1beta`), different request shape, opaque limits [23] | High operationally: GPU, serving, model updates, context config [27][28] |

---

## 3. Structured output for a validated findings schema

A findings schema is flat: an array of `{file, start_line, end_line, severity, category, title, body, suggestion?}`. All four paths can express it without recursion or exotic constraints.

### 3.1 Anthropic

- **Mechanism:** `output_config.format = {type:"json_schema", schema:{...}}`; responses are constrained during decoding, so JSON syntax and required fields are guaranteed. The same grammar pipeline backs `strict: true` tool use. Status is **stable** on the Claude API and major clouds. [C] [1]
- **Limits that matter:** no recursive schemas, no `oneOf`, no `minimum`/`maximum`/`minLength`/`maxLength`, no array constraints beyond `minItems` 0/1, `additionalProperties` must be `false`, no external `$ref`. Unsupported features return HTTP 400. [C] [1]
- **Operational note:** required properties are emitted before optional ones; the schema is cached for up to 24 hours, and the first request with a new schema pays extra latency while the grammar compiles. The API also injects a system prompt describing the output format, so input tokens are slightly higher, and changing the schema invalidates prompt cache for the thread. [C] [1]
- **Verdict:** the findings schema fits comfortably. Put enum values in `category`/`severity`, keep `suggestion` optional, and validate line ranges in application code because numeric bounds are not enforced. [I]

### 3.2 OpenAI

- **Mechanism:** `text.format = {type:"json_schema", name, schema, strict:true}` on the Responses API (or `response_format` on Chat Completions); constrained decoding guarantees schema adherence for completed, non-refusal output. [C] [10]
- **Limits:** strict mode requires `additionalProperties:false`; supports a JSON Schema subset with up to 5,000 object properties and 10 nesting levels; 120k total characters across names/enums; 1,000 enum values. [C] [10]
- **Failure modes:** refusals and `max_output_tokens` truncation are explicit states; the caller must check `status`/`incomplete_details` and the refusal content block. [C] [10]
- **Verdict:** technically equivalent for this schema, but the adapter must handle three outcomes (parsed, refusal, incomplete), not just "parse JSON". [I]

### 3.3 Google

- **Mechanism:** `response_format = {type:"text", mime_type:"application/json", schema:{...}}` on the Interactions API; the schema is compiled into a state machine that constrains token generation. [C] [20]
- **Limits:** very large/deeply nested schemas can be rejected with `400 INVALID_ARGUMENT`; `minLength`, `maxLength`, `minProperties`, `maxProperties`, `uniqueItems`, `contains`, `minContains`, `maxContains` are **stripped and not enforced**; `minItems`/`maxItems` are enforced. Validate stripped constraints client-side. [C] [20]
- **Verdict:** works, but its failure mode is a compile-time 400 rather than a per-field 400, so keep the schema shallow and test it against the chosen model. [I]

### 3.4 Local

- **Ollama:** `format` accepts a JSON Schema; decoding is grammar-constrained. The docs recommend also passing the schema in the prompt to ground the model. Ollama's *cloud* does not support structured outputs, but local serving does. [C] [26]
- **vLLM:** `structured_outputs` (xgrammar/guidance) or OpenAI-compatible `response_format`; supports JSON schema, regex, choice, grammar, structural tags. For Qwen3-family reasoning models, structured output can be disabled unless the server is started with `--structured-outputs-config.enable_in_reasoning=True`. [C] [28]
- **Caveat:** grammar validity is guaranteed; semantic correctness is not. A local 27B model can emit schema-valid but wrong findings. [I]

---

## 4. Long-context handling of a diff plus selected files

### 4.1 Window sizes and price cliffs

| Provider / model | Context | Max output | Price cliff |
|---|---|---|---|
| Claude Sonnet 5.5 | 1M tokens | 128k | None; flat $2/$10 [2][3] |
| Claude Haiku 5.5 | 1M tokens | 128k | Prompt >100k: $0.50/$2.50 (5× input, 5× output) [2] |
| Claude Opus 5.5 | 1M tokens | 128k | None; flat $4/$20 [2][3] |
| GPT-6.2 Sol / Astra / Terra | 1,050,000 | 128k | Request >272k input: input ×2, cache ×2, output ×1.5 [11][12][13] |
| Gemini 4 Carbon / Neon / Hydrogen | 1,048,576 unified | 65,536 sync; up to 1M long decode | None; flat per-token [19] |
| Qwen3.8-27B local | 262,144 native, 1M extensible | Model/serving dependent | VRAM/latency, not price [25] |

A representative review of a 1,200-line diff plus 12 changed files and related files is ~70k input tokens; a very large PR can reach ~180k. All hosted models fit that in one request without crossing OpenAI's 272k cliff; only Haiku 5.5 crosses its 100k cliff. [I]

### 4.2 Context quality, not just context size

- Anthropic's own docs warn that accuracy and recall degrade as token count grows ("context rot"), and recommend curating context rather than maximising it. [C] [3]
- Google's model card reports GraphWalks (256k–1M BFS) F1: Gemini 4 Carbon 96.2%, GPT-6 Astra 71.8%, Claude Opus 5.5 66.8%. [C] [24] This is a synthetic long-context retrieval task, not review quality.
- The review study found diff size is the dominant predictor of review quality: F1 falls from 0.657–0.800 on diffs under 10 lines to 0.043–0.070 above 50 lines. [C] [30]
- **Implication:** a 1M window does not make a 1,000-line PR reviewable. Chunk by hunk/function, retrieve only the relevant surrounding files, and keep the per-call prompt bounded (e.g., 120k tokens). The provider choice matters less than the context-selection design. [I]

---

## 5. Review quality evidence

This section deliberately separates review-specific evidence from coding/security benchmark proxies.

### 5.1 Review-specific evidence (primary, independent)

**"Bigger Isn't Always Better: A Comparative Evaluation of LLMs for Automated Code Review"** (arXiv 2606.15689, April 2026). 150 samples: 100 mutation-injected bugs and 50 real bug-fix PRs from eight open-source repos; five models from three providers; deterministic matching plus an LLM judge; external validation on the Martian Code Review Benchmark. [C] [30]

Key results:
- Best F1 on **real PRs only** was **0.066** (Claude Haiku 4.5); other models 0.007–0.050. On synthetic mutations the same models scored 0.753–0.847 — a 92–99% degradation. [C]
- Category recall: security ~70% for all models; logic 12.7–24.5%; architecture 13.6–33.3%; best-practice 0–6.7%; performance 0% for four of five models. [C]
- Claude Haiku 4.5 beat Claude Sonnet 4.6 on F1 (0.365 vs 0.343), recall (+18%), and cost per review ($0.003 vs $0.010), while Sonnet had higher precision (0.558 vs 0.486). [C]
- Ensembling by union *hurt* F1: models largely found the same bugs, so a second model added false positives without new true positives. [C]
- Diff size dominated: F1 0.657 on <10-line diffs vs 0.043 on >150-line diffs. [C]

Caveats: it evaluates Sonnet 4.6 / Haiku 4.5 / GPT-5.4 mini, not the 5.5/6.2 generation; the judge is Claude Opus 4.6; real-PR ground truth is extracted from fix diffs, which is a proxy for "what a reviewer should have caught". [C/I]

**GitHub ReviewBench** (October 2026). 219 PRs from 187 repos across 19 languages, multi-source golden set, published rubric and LLM judge (Claude Sonnet 5), 96.6% agreement with independent senior-engineer re-labelling. It evaluates *review agents/tools*, not raw providers. GitHub reports that a multi-model ensemble improved precision 4.45% offline / 8.0% online, recall 12.88% / 13.58%, and lowered cost per review 23.7% / 8.0%. [C] [31]

**Synthesis:** review quality is low and noisy across the board; bigger models do not reliably help; chunking and verification matter more than model tier; a cheap first pass plus a stronger adjudicator is a plausible cost/quality win. This is consistent with both sources. [C/I]

### 5.2 Provider-published coding/security benchmarks (proxies, vendor-run)

| Benchmark | Gemini 4 Carbon | GPT-6 Astra | Claude Opus 5.5 |
|---|---|---|---|
| CWE-bench | 71.0% | 68.0% | 67.0% |
| FrontierSWE 2 | 61.2% | 65.5% | 62.3% |
| Terminal-Bench 4.0 | 65.2% | 59.1% | 59.6% |
| GraphWalks 256k–1M F1 | 96.2% | 71.8% | 66.8% |

Source: Google DeepMind Gemini 4 Carbon model card, published 2026-11-10; scores as of October 2026. Vendor-run and comparative; methodology at the linked evals page. [C] [24]

- Anthropic reports Opus 5.5 at 66.4% Terminal-Bench 4.0, 54.4% FrontierCode v1.1, and quotes Deloitte: "caught 72% of known bugs in code reviews vs Opus 5's 56% at high effort." The latter is a customer testimonial, not an audited benchmark. [C] [8]
- OpenAI's GPT-6.2 system card reports SEC-Bench Pro 86.75% and ExploitBench V8 100% at max effort, plus UK AISI synthetic vulnerability discovery 88.6%. These measure exploit/vulnerability capability, not review precision or comment quality. [C] [17]
- **No provider publishes review-specific precision/recall/F1 for its current models.** Treat all of the above as directional only. [C/I]

### 5.3 What this means for provider choice

Because benchmark leadership does not translate into review quality, the provider decision should weight:
1. structured-output reliability and schema expressiveness;
2. data-retention terms for private source code;
3. cost predictability at the context sizes we will actually send;
4. adapter and operational simplicity;
5. published rate limits and retry semantics.

Quality should be handled by architecture: diff chunking, file selection, a verification/dedupe pass, and our own evaluation set built from real PRs. [I]

---

## 6. Pricing, token accounting, and cost predictability

### 6.1 List prices (USD / 1M tokens)

| Model | Input | Cached input | Output | Long-input behaviour |
|---|---:|---:|---:|---|
| Claude Sonnet 5.5 | 2.00 | 0.10 | 10.00 | flat to 1M [2] |
| Claude Haiku 5.5 (≤100k) | 0.10 | 0.01 | 0.50 | >100k: 0.50 / 2.50 [2] |
| Claude Opus 5.5 | 4.00 | 0.20 | 20.00 | flat to 1M [2] |
| GPT-6.2 Sol | 2.00 | 0.10 | 10.00 | >272k: input ×2, output ×1.5 [12] |
| GPT-6.1 Terra | 1.00 | 0.05 | 5.00 | >272k: input ×2, output ×1.5 [13] |
| GPT-6.2 Astra | 8.00 | 0.40 | 40.00 | >272k: input ×2, output ×1.5 [11] |
| Gemini 4 Neon | 3.00 | 0.30 (implicit cache) | 15.00 | flat [18] |
| Gemini 4 Hydrogen | 1.50 | 0.15 | 7.50 | flat [18] |
| Gemini 4 Carbon | 4.00 | 0.20 | 20.00 | flat [18] |
| Qwen3.8-27B local | 0 | 0 | 0 | capex/electricity [I] |

### 6.2 Token accounting differences

- **Thinking/reasoning tokens are billed as output.** Anthropic explicitly bills thinking tokens as output tokens [2]; Gemini's output price explicitly includes thinking tokens [18]. OpenAI reasoning models report reasoning tokens in output usage, but the pricing page reviewed does not spell out the billing treatment, so verify it on the first invoice. [C/I] [11] This is the largest source of cost variance for a review prompt that asks the model to reason about a diff.
- **Anthropic's newer tokenizer produces ~30% more tokens for the same text** on Claude 4.7 and later (which includes 5.5). Do not reuse token counts measured on older models or other providers. [C] [7]
- **Anthropic exposes a token-counting endpoint** (`/v1/messages/count_tokens`) that accepts system prompts, tools, images, and PDFs; the count is an estimate and system-added tokens are not billed. [C] [7]
- **Prompt caching** is available on all three: Anthropic cache reads at 0.05×–0.1× input depending on model; OpenAI cached input at 5% of input on the current 6.x models; Gemini implicit caching at a 95% discount for prompts ≥4,096 tokens. Cache writes cost more than base input (Anthropic 1.25× for 5 min, 2× for 1 hour; OpenAI has 30 min/12 h write prices). [C] [2][9][23]
- **Batch pricing** is 50% off on all three, but a PR review is latency-sensitive and not a good batch fit. [C] [2][9][18]

### 6.3 Cost model (planning estimate)

Assumptions **[I]**, chosen to be explicit and adjustable:

- Review unit sizes (input tokens include system prompt + schema + diff + selected files):
  - **S:** 14k input, 1k visible output, 2k thinking = 3k billed output
  - **M:** 32k input, 1.5k visible, 2k thinking = 3.5k billed output
  - **L:** 70k input, 2.5k visible, 3.5k thinking = 6k billed output
  - **XL:** 180k input, 3k visible, 5k thinking = 8k billed output
- No caching benefit (conservative), no batch discount.
- Traffic mix: 70% S, 25% M, 5% L. 200 PRs/month base case.

**Cost per review (USD):**

| Model | S | M | L | XL | 200 PRs/mo (mix) | 1,000 PRs/mo |
|---|---:|---:|---:|---:|---:|---:|
| Claude Sonnet 5.5 | 0.058 | 0.099 | 0.200 | 0.440 | **15.07** | **75** |
| Claude Haiku 5.5 | 0.0029 | 0.0050 | 0.0100 | 0.110 | **0.75** | **3.77** |
| Claude Opus 5.5 | 0.116 | 0.198 | 0.400 | 0.880 | **30.14** | **151** |
| GPT-6.2 Sol | 0.058 | 0.099 | 0.200 | 0.440 | **15.07** | **75** |
| GPT-6.1 Terra | 0.029 | 0.050 | 0.100 | 0.220 | **7.54** | **38** |
| Gemini 4 Neon | 0.087 | 0.149 | 0.300 | 0.660 | **22.61** | **113** |
| Gemini 4 Hydrogen | 0.044 | 0.074 | 0.150 | 0.330 | **11.30** | **57** |
| Gemini 4 Carbon | 0.116 | 0.198 | 0.400 | 0.880 | **30.14** | **151** |
| Qwen3.8-27B local | 0 | 0 | 0 | 0 | capex | capex |

**Envelope:** applying ±50% token-volume uncertainty and the ~30% tokenizer difference, budget **$8–25/month at 200 PRs** and **$40–125/month at 1,000 PRs** for Sonnet 5.5. Even the high end is small relative to engineering time; cost is not the binding constraint. [I]

**Cost controls:**
- Cap input tokens per review (e.g., 120k) and chunk or summarise above that. This avoids OpenAI's 272k surcharge and Haiku 5.5's 100k surcharge, and bounds the worst case. [I]
- Set `max_tokens`/`max_output_tokens` explicitly; OTPM rate limits are based on actual output, not `max_tokens`. [C] [4]
- Use Anthropic's token-count endpoint before sending, or the provider's usage object after, and record both input and output tokens in the decision trail. [C] [7]
- Configure a monthly spend cap at the provider. Anthropic has tier spend caps; OpenAI and Google have organisation/project spend limits. [C] [4][15][21]

---

## 7. Data handling for private source code

| | **Anthropic** | **OpenAI** | **Google** | **Local** |
|---|---|---|---|---|
| Training on API content | No without express permission [5] | No since 2023-03-01 unless opt-in [14] | No on paid tier [22] | None [C] |
| Default retention | Prompts/outputs not retained by default; Covered Models require 30 days; flagged content up to 2 years [5] | Abuse logs 30 days; Responses app state 30 days by default unless `store=false`; ZDR/MAM on approval [14] | Paid: logs prompts/responses for a limited period for abuse prevention; DPA applies [22] | None off-box [I] |
| Zero-data-retention option | Legacy ZDR available on request; EFS ZDR in beta [5] | ZDR or Modified Abuse Monitoring on approval [14] | Not documented on the Gemini API terms page; paid tier has abuse logs [22] | N/A |
| Sub-processor/region | Global by default; US-only inference `inference_geo:"us"` at 1.1× price [2] | Data residency options, 10% uplift for models released after 2026-03-05 [9][14] | Paid required for EEA/CH/UK API clients; data may be stored transiently in any Google facility [22] | Operator's own infrastructure |
| Structured-output artefact | JSON schema cached up to 24 h; prompts/outputs not stored [1] | Schema processed by API; no persistent schema cache documented [10] | Schema compiled to state machine; no persistent schema cache documented [20] | Local grammar cache [I] |

**Reading:** Anthropic has the strongest *default* position for private code: no training, no prompt/output retention by default, ZDR available, and a documented schema-only cache. OpenAI is acceptable but requires deliberate configuration (`store=false`, ideally ZDR approval) to avoid 30-day application-state retention. Google's paid tier does not train on content but does log prompts/responses for abuse prevention for a limited period, and the Gemini API terms do not document a ZDR arrangement. Local has no third-party exposure but makes the operator responsible for disk, logs, and model supply chain. [C/I]

For a self-hosted product that may review proprietary code, this ordering is a legitimate tie-breaker when benchmark differences are noise. [I]

---

## 8. Adapter complexity, rate limits, timeouts, retries

### 8.1 Adapter surface

| Concern | Anthropic | OpenAI | Google | Local |
|---|---|---|---|---|
| Auth | `x-api-key` + `anthropic-version` [1] | Bearer key [10] | `x-goog-api-key` or OAuth [23] | none / local token |
| Endpoint shape | `POST /v1/messages` [1] | `POST /v1/responses` (or Chat Completions) [10] | `POST /v1beta/interactions` [23] | `POST /api/chat` or OpenAI-compatible `/v1` [26][28] |
| Schema field | `output_config.format` [1] | `text.format` [10] | `response_format` [20] | `format` / `response_format` [26][28] |
| Usage fields | `usage.input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`, `output_tokens` [4] | `usage` on response [10] | provider usage metadata [I] | server metrics [I] |
| Long request | stream above ~10 min; Batches API [6] | background mode; Batches API [16] | long decode; Batch API [19] | operator timeout |
| Error model | typed 400/401/403/404/413/429/500/504/529; `retry-after`; `x-should-retry` [6] | typed error codes; `Retry-After`; 429/503 retryable [15] | 429 `RESOURCE_EXHAUSTED`; 400 `INVALID_ARGUMENT` for schema rejection [20][21] | connection/GPU errors |

All three hosted APIs are ordinary HTTPS+JSON, so one adapter interface with a normalized request/response is realistic. The differences are mechanical, not architectural. [I]

### 8.2 Rate limits

- **Anthropic:** limits are per model and tier, measured in RPM, input tokens/minute (uncached only), and output tokens/minute. Start tier for Sonnet 5.5: 4,000 RPM, 2,000,000 ITPM, 400,000 OTPM; monthly spend cap $500. Cached tokens do not count toward ITPM, so prompt caching effectively raises throughput. A ramp limit can return 429 on a sharp increase even below the published limits. [C] [4]
- **OpenAI:** per-model, per-tier RPM/TPM. Build: 5,000 RPM / 1,000,000 TPM; Launch: 10,000 / 4,000,000; Grow: 15,000 / 40,000,000 for GPT-6.2 Sol and Astra. A `slow_down` 429 can occur on a rapid ramp even under the limits. [C] [11][12][15]
- **Google:** limits are per project, tiered, and the docs say "specified rate limits are not guaranteed and actual capacity may vary"; limits are viewed in AI Studio rather than published as a fixed per-model table. Spend-based limits apply on a rolling 10-minute window: $10 (Tier 1), $200 (Tier 2/3). Hitting one returns 429 `RESOURCE_EXHAUSTED`. [C] [21]
- **Local:** no vendor rate limit; throughput is GPU-bound and requests may queue. Concurrency, context length, and model size determine latency. [I]

For a reviewer that processes one PR at a time, all hosted limits are ample. The practical risk is a burst of PRs after a push, not steady-state RPM. [I]

### 8.3 Timeouts and retries

- **Anthropic:** SDK retries up to 2 times (3 attempts), honours `retry-after`, otherwise exponential backoff 0.5–8 s; retries connection errors, timeouts, 408/409/429/5xx; does not retry mid-stream errors. Non-streaming requests expected to exceed 10 minutes are rejected by the SDK; use streaming or the Batches API. [C] [6]
- **OpenAI:** official SDKs automatically retry eligible 429/503 responses, subject to retry settings; honour `Retry-After` as a minimum and add jitter; do not retry quota/billing errors; background mode for long jobs. [C] [15][16]
- **Google:** the docs describe 429 handling and backoff, but the SDK retry behaviour is not documented in the pages reviewed; implement bounded exponential backoff with jitter and treat `INVALID_ARGUMENT` as non-retryable. [C/I] [21]
- **Local:** set an application-level deadline; restart/queue on GPU OOM; no provider retry semantics. [I]

**Recommendation:** put retry policy in the adapter (bounded attempts, respect `retry-after`, jitter, no retry on 4xx except 408/409/429), disable or account for SDK retries to avoid nested retry loops, and record the final error class in the decision trail. This is provider-neutral and small. [I]

---

## 9. Local-model path (Qwen3.8-27B)

**Why this model:** current open-weight coding model, Apache-2.0, 27B dense, native 262,144-token context extensible to 1M, available in Ollama (`qwen3.8:27b`, `qwen3.8:27b-mlx`), and supported by vLLM/SGLang. [C] [25][29]

**What it gives you:**
- No source code leaves the operator's infrastructure; no third-party training or retention. [C/I]
- Schema-constrained JSON via Ollama `format` or vLLM `structured_outputs`; OpenAI-compatible server mode. [C] [26][28]
- Vendor-reported SWE-bench Pro 61.7, Terminal-Bench 2.1 73.0, QwenSWEBench 79.0 — competitive on coding benchmarks, but vendor-run with a Claude Code harness. [C] [25]

**What it costs:**
- **Hardware:** 27B parameters at 4-bit is roughly 14–18 GB of weights [I], plus KV cache. Ollama's guidance is <24 GiB VRAM → 4k context, 24–48 GiB → 32k, ≥48 GiB → 256k, and it recommends ≥64k context for coding agents. [C] [27] A 64 GB unified-memory Mac Studio or a 32–48 GB GPU workstation is the realistic floor. [I]
- **Operations:** model downloads, serving uptime, GPU drivers, context configuration, upgrades, and evaluation. This is a real ongoing burden for a self-hosted GitHub App. [I]
- **Quality:** no review-specific evaluation exists for this model; coding benchmarks are not review precision. Expect more schema-valid but wrong findings than a frontier model, and plan a verification pass. [I]
- **Context:** 262k native is enough for a large PR, but the KV cache at 256k may exceed consumer VRAM; Ollama's default context is lower than the model maximum. [C] [27]

**Cost model:** marginal cost per review is ~$0, but fixed cost is real. Example **[I]**: $6,000 workstation amortised over 36 months = $167/month, plus ~$15/month electricity; at 200 PRs/month that is ~$0.91/review, versus ~$0.075/review for Sonnet 5.5. Break-even versus Sonnet is roughly 2,400 reviews/month, before counting operator time. At 1,000 PRs/month local is still more expensive than the API on this model. Local only wins on air-gap/regulatory requirements, not economics. [I]

---

## 10. Candidate recommendation

### 10.1 Default: Anthropic Claude Sonnet 5.5

**Configuration:**
- Model: `claude-sonnet-5-5`.
- One review call per PR (or per chunk for large PRs), `output_config.format` with the findings JSON Schema, `max_tokens` bounded (e.g., 8k), streaming enabled.
- Input cap: 120k tokens per call; above that, chunk by file/hunk and merge findings with a dedupe pass.
- Prompt includes the diff, changed-file contents, a small set of retrieved related files, repository conventions, and the findings schema; do not stuff the whole repo.
- Record `usage` (input, cache read/write, output) and the model ID in the decision trail.

**Why:**
1. **Data handling:** no training without permission, no prompt/output retention by default, ZDR available; the schema-only cache is a bounded artefact. This is the cleanest default for private source code. [C] [5]
2. **Structured output:** stable, constrained decoding, schema cache, and a schema subset that fits the findings object. [C] [1]
3. **Cost:** $2/$10 with a flat 1M window; ~$0.10 per medium review and ~$15/month at 200 PRs. No long-context cliff until 1M, unlike OpenAI's 272k surcharge or Haiku's 100k surcharge. [C] [2]
4. **Operations:** published per-model rate limits, token-count endpoint, standard retry semantics, streaming for long requests. [C] [4][6][7]
5. **Quality evidence:** the independent review study includes Claude models and found cheap Claude models competitive; Anthropic publishes agentic-coding scores and a customer review anecdote. Not decisive, but no worse than alternatives. [C] [8][30]

**Risks:**
- Anthropic's Opus 5.5 announcement says most cybersecurity tasks are re-routed to Opus 4.8 under its safeguards, while routine bug-finding/fixing in the SDLC remains available. If security review is a core Increment 1 prompt, validate that Sonnet 5.5's safeguards do not degrade it, or test Opus 4.8/5.5 explicitly. [C] [8]
- No current-model review benchmark; quality must be measured on our own PR set. [I]
- Vendor lock-in is mitigated by the adapter, not by the contract. [I]

### 10.2 Supported alternates

- **Google Gemini 4 Neon** — $3/$15, 1M unified context, strong published long-context and CWE-bench scores, paid-tier no-training terms. Best alternate if an operator already has Google Cloud billing or prioritises the published long-context score. Caveat: it is more expensive per token than Sonnet 5.5, its rate limits are not published as guaranteed numbers, and paid-tier abuse logs exist. [C] [18][21][22][24]
- **OpenAI GPT-6.2 Sol** — same list price as Sonnet 5.5, 1.05M context, strong cybersecurity evals. Viable if the operator already has OpenAI. Requires `store=false` and acceptance of 30-day abuse logs unless ZDR is approved. [C] [12][14][17]
- **Local Qwen3.8-27B** — air-gap/regulatory option only. Not the default on cost, quality evidence, or operational simplicity. [C/I]

### 10.3 Explicitly not recommended for Increment 1

- **Opus 5.5 / Gemini 4 Carbon / GPT-6.2 Astra as the default.** They cost 2–4× more per review and the review-specific evidence does not show a proportional quality gain. Use them only for a measured escalation/verification pass. [C/I] [2][9][18][30]
- **A multi-model ensemble in Increment 1.** GitHub's ensemble result is promising, but the independent study found union-ensembling hurt F1; the difference is likely verification/dedupe vs naive union. This is an experiment for Increment 2, not a v1 requirement. [C] [30][31]
- **Whole-repo stuffing.** Context rot and the diff-size effect argue against it; retrieval and chunking are cheaper and better. [C] [3][30]

---

## 11. Cost envelope for the decision ticket

| Scenario | Reviews/month | Sonnet 5.5 | GPT-6.2 Sol | Gemini 4 Neon | Local (amortised) |
|---|---:|---:|---:|---:|---:|
| Small team | 200 | ~$15 (range $8–25) | ~$15 | ~$23 | ~$182 fixed |
| Department | 1,000 | ~$75 (range $40–125) | ~$75 | ~$113 | ~$182 fixed |
| Heavy use | 5,000 | ~$377 | ~$377 | ~$565 | ~$182 fixed + ops |

Local fixed cost assumes $6,000 capex/36 months + $15/month electricity; it ignores operator time. All hosted figures use the S/M/L mix in §6.3 and exclude caching and batch discounts. [I]

**Budget guardrails:** provider spend cap, 120k input cap per call, `max_tokens` cap, per-PR token budget recorded in the trail, and an alert when a single review exceeds the 95th percentile. [I]

---

## 12. What would change the recommendation

1. **A current-model review benchmark** showing a material precision/recall gap between providers on real PRs. None exists today. [C/I]
2. **Anthropic security safeguards** materially reducing security-review quality for Sonnet 5.5; then test Opus 4.8 or Gemini 4 Neon on our own security prompts. [C/I]
3. **A requirement for zero data retention without a sales conversation.** Anthropic ZDR is on request; OpenAI ZDR is on approval; Google's Gemini API terms do not document ZDR. If the operator cannot get a ZDR arrangement, the local path becomes the only strict option. [C]
4. **Very large PRs (>272k tokens) as the normal case.** Then Google's flat 1M pricing or Anthropic's flat 1M pricing beats OpenAI's surcharge; but chunking is still the better answer. [C]
5. **Price changes.** The snapshot is 2026-12-02; all three vendors have changed prices within the last year. Re-check before committing the envelope. [C]

---

## 13. Sources

All accessed 2026-12-02.

1. Anthropic, *Structured outputs* — https://platform.claude.com/docs/en/build-with-claude/structured-outputs
2. Anthropic, *Pricing* — https://platform.claude.com/docs/en/about-claude/pricing
3. Anthropic, *Context windows* — https://platform.claude.com/docs/en/build-with-claude/context-windows
4. Anthropic, *Rate limits* — https://platform.claude.com/docs/en/api/rate-limits
5. Anthropic, *API and data retention* — https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
6. Anthropic, *Claude API errors* — https://platform.claude.com/docs/en/api/errors
7. Anthropic, *Token counting* — https://platform.claude.com/docs/en/build-with-claude/token-counting
8. Anthropic, *Introducing Claude Opus 5.5* — https://www.anthropic.com/claude-opus-5-5
9. OpenAI, *Pricing* — https://developers.openai.com/api/docs/pricing
10. OpenAI, *Structured model outputs* — https://developers.openai.com/api/docs/guides/structured-outputs
11. OpenAI, *GPT-6.2 Astra* — https://developers.openai.com/api/docs/models/gpt-6.2-astra
12. OpenAI, *GPT-6.2 Sol* — https://developers.openai.com/api/docs/models/gpt-6.2-sol
13. OpenAI, *GPT-6.1 Terra* — https://developers.openai.com/api/docs/models/gpt-6.1-terra
14. OpenAI, *Data controls in the OpenAI platform* — https://developers.openai.com/api/docs/guides/your-data
15. OpenAI, *Error codes* — https://developers.openai.com/api/docs/guides/error-codes
16. OpenAI, *Rate limits* — https://developers.openai.com/api/docs/guides/rate-limits
17. OpenAI, *GPT-6.2 System Card* — https://deploymentsafety.openai.com/gpt-6-2-astra-sol
18. Google, *Gemini Developer API pricing* — https://ai.google.dev/gemini-api/docs/pricing
19. Google, *Gemini 4 Carbon* — https://ai.google.dev/gemini-api/docs/models/gemini-4-carbon
20. Google, *Structured outputs* — https://ai.google.dev/gemini-api/docs/structured-output
21. Google, *Rate limits* — https://ai.google.dev/gemini-api/docs/rate-limits
22. Google, *Gemini API Additional Terms of Service* — https://ai.google.dev/gemini-api/terms
23. Google, *Choosing a model* — https://ai.google.dev/gemini-api/docs/choosing-a-model
24. Google DeepMind, *Gemini 4 Carbon model card* — https://deepmind.google/models/model-cards/gemini-4-carbon/
25. Qwen, *Qwen3.8-27B model card* — https://huggingface.co/Qwen/Qwen3.8-27B
26. Ollama, *Structured Outputs* — https://docs.ollama.com/capabilities/structured-outputs
27. Ollama, *Context length* — https://docs.ollama.com/context-length
28. vLLM, *Structured Outputs* — https://docs.vllm.ai/en/latest/features/structured_outputs.html
29. Ollama, *qwen3.8* — https://ollama.com/library/qwen3.8
30. Shivam Pankaj Kumar, Swati Bararia, Kislay Raj, *Bigger Isn't Always Better: A Comparative Evaluation of LLMs for Automated Code Review*, arXiv:2606.15689, April 2026 — https://arxiv.org/html/2606.15689
31. GitHub, *ReviewBench: An open benchmark for AI code review*, October 5, 2026 — https://github.blog/ai-and-ml/github-copilot/reviewbench-an-open-benchmark-for-ai-code-review/

---

## 14. Confidence ledger

| Claim | Confidence | Basis |
|---|---|---|
| All four paths support schema-constrained JSON | High | Vendor docs, explicit |
| Context windows are ≥1M on hosted flagships | High | Vendor docs |
| Anthropic has the strongest default retention | Medium-high | Docs say no default prompt/output retention; ZDR on request; flagged content exception |
| OpenAI Responses API defaults to 30-day app state | High | Data-controls table says 30 days unless `store=false` |
| Google paid tier does not train on content but logs for abuse | High | Terms of service, explicit |
| Review quality is low and diff-size-dominated | Medium-high | One 150-sample study plus GitHub benchmark; older models |
| Cheap models are competitive for review | Medium | Study covers Haiku 4.5 vs Sonnet 4.6; not current generation |
| Sonnet 5.5 costs ~$15/month at 200 PRs | Medium | Arithmetic on explicit token assumptions; ±50% |
| Local break-even ~2,400 reviews/month | Medium | Depends on $6,000 capex assumption and token mix |
| Anthropic security safeguards may affect security review | Medium | Announcement says most cybersecurity tasks re-route to Opus 4.8; routine SDLC bug-finding remains |
| No current-model review benchmark exists | Medium-high | Search of vendor sites and primary benchmark sources; absence of evidence, not proof |

---

*Prepared for ticket #2. The provider choice and cost envelope belong to ticket #6; this document is input to that decision.*
