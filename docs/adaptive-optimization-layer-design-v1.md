# SCRS Adaptive Optimization Layer — Technical Design v1

**Status:** Proposed architecture; design only  
**Date:** 2026-12-24  
**Target repository:** \`DiabloNova/Symbolically-Compiled-Reasoning-Serving\`  
**Design branch base:** \`main\` at \`786c1bafe3ed5ec8bdd54adf80756e15e9393aba\`  
**Related implementation work:** PR [#10](https://github.com/DiabloNova/Symbolically-Compiled-Reasoning-Serving/pull/10), currently open and not merged into \`main\` at the time this design was prepared.

---

## 1. Executive summary

This document proposes an **Adaptive Optimization Layer (AOL)** for SCRS. Its purpose is to reduce unnecessary retrieval, extraction, compilation, Anchor, and full-Oracle work while preserving task-relative decision quality and the existing fail-closed safety contract.

The proposal has three separable capabilities:

1. **Retrieval optimization:** find a small, high-recall candidate set using lexical, semantic, and metadata signals; then pass candidates through deterministic compatibility and provenance checks. Retrieval relevance is never treated as authorization to use evidence.
2. **Structured extraction and compilation optimization:** convert source material into a versioned, evidence-linked capsule and compile only validated, task-compatible structures. Compilation is a deterministic transformation of validated inputs, not a claim that the resulting graph is semantically correct.
3. **Adaptive Anchor/Oracle routing:** select local execution, a bounded Anchor request, or full-context Oracle fallback using explicit uncertainty, evidence, compatibility, and risk signals. Hard safety failures cannot be overridden by a learned score.

This is a proposal, not a report of an existing production capability. The default branch does not currently contain a production SCRS runtime, retrieval service, or Anchor transport client. PR #10 contains a separate, unmerged reference-runtime and benchmark prototype. Its task-relative capsule, fixed-order graph gates, five experimental arms, and instrumented Anchor client are useful implementation evidence, but they must not be described as merged-main or production behavior.

The first deliverable should therefore be a reviewable design and contract set. Implementation and performance claims are explicitly out of scope until the required runtime source, trace evidence, and controlled evaluations are available.

## 2. Repository baseline and evidence boundaries

The design is constrained by the repository as inspected on 2026-12-24:

- \`main\` contains research artifacts, a cross-domain gate reference model, telemetry schema/validator, benchmark data and plans, and the scientific claim/evidence ledger.
- The main-branch documentation states that the reference gate tests are conformance tests, not an end-to-end false-transfer rate.
- The main-branch telemetry contract separates logical interrupts, transport attempts, confirmed provider generations, returned tokens, billed tokens, and full-Oracle fallback. Unknown or unavailable evidence must not be coerced to zero.
- The preregistered benchmark plan in \`results/public-benchmarks/experiment-plan.v1.json\` still marks its original three prediction conditions as not executed on main.
- PR #10 adds a reference runtime and an extended five-arm experiment to a branch, but the PR is open and unmerged. Its own description says the live pilot is exploratory, semantic preservation is unmeasured, and its graph is a fixed reference gate graph rather than a general-purpose reasoning compiler.

These distinctions govern every status statement in this document:

| Item | Status at design time | Permitted interpretation |
|---|---|---|
| Main-branch SCRS runtime | Not present | No production runtime behavior can be inferred |
| PR #10 reference runtime | Proposed in an open PR | Prototype evidence only; not merged-main or production |
| Cross-domain gate model | Present on main | Conditional contract/conformance evidence only |
| Telemetry schema and offline validator | Present on main | Contract validation; not proof of runtime instrumentation |
| Benchmark data and preregistration | Present on main | Evaluation readiness; not model-result evidence |
| Exploratory live pilots on PR branch | Small, non-confirmatory | No superiority, preservation, production latency, or billed-cost claim |

The design must not silently promote any prototype, simulation, test fixture, target metric, or small exploratory pilot into a measured result.

## 3. Goals, non-goals, and design principles

### 3.1 Goals

- Reduce expected end-to-end resource cost without weakening hard safety checks.
- Improve retrieval candidate quality while preserving explicit evidence provenance.
- Make capsule extraction auditable at the level of individual claims, qualifiers, exceptions, and unknowns.
- Avoid recompiling unchanged inputs and avoid using stale or incompatible compiled artifacts.
- Escalate only the uncertainty that cannot be resolved safely and locally.
- Make every routing decision explainable from a versioned policy and trace.
- Support controlled ablations so each optimization can be evaluated independently and in combination.
- Preserve the current distinction between analytical, simulated, exploratory, and measured evidence.

### 3.2 Non-goals

This design does not:

- introduce Hessian-free optimization or train a neural network;
- claim that SCRS is currently an executable production service;
- replace the existing cross-domain safety contract;
- use semantic similarity, confidence, entropy, or an LLM judgment as a substitute for deterministic authorization;
- guarantee zero semantic loss or zero false acceptance;
- set arbitrary numeric risk thresholds before a labelled validation set exists;
- assume that Anchor is local, free, or equivalent to avoiding Oracle traffic;
- add an online self-modifying policy that changes safety thresholds from production feedback;
- change manuscript claims or benchmark results.

### 3.3 Invariants

1. **Fail closed:** missing, stale, malformed, contradictory, or unknown safety evidence cannot authorize a fast path.
2. **Evidence before relevance:** retrieval can nominate candidates; only validated contracts and provenance can authorize their use.
3. **No silent semantic compression:** facts, conditions, qualifiers, exceptions, and uncertainty must remain explicit.
4. **No evidence laundering:** a model-generated summary does not become source evidence merely because it passed schema validation.
5. **Immutable versions:** capsules, graphs, taxonomies, policies, and thresholds are versioned and content-addressed.
6. **No hidden accounting:** logical events, transport attempts, provider generations, token usage, and billed usage remain separate.
7. **No automatic promotion:** learned thresholds or newly compiled artifacts require offline evaluation and an explicit version change before deployment.

## 4. Proposed architecture

~~~text
Request
  |
  v
Request normalization + task/domain contract resolution
  |
  v
Candidate retrieval (lexical + semantic + metadata)
  |
  v
Deterministic compatibility / provenance / freshness gate
  |                                      |
  | reject / unknown                    | accepted candidates
  v                                      v
Full-context fallback or safe abstention  Capsule extraction (if cache miss)
                                         |
                                         v
                               Schema + evidence validation
                                         |
                                         v
                               Deterministic compilation
                                         |
                                         v
                               Compiled artifact validation
                                         |
                                         v
                               Adaptive routing policy
                                  /      |       \
                              LOCAL    ANCHOR   FULL ORACLE
                                  \      |       /
                                         v
                               Result validation / rendering
                                         |
                                         v
                               Request + event telemetry
                                         |
                                         v
                               Offline evaluation / policy release
~~~

This is a logical architecture. It does not assert that all blocks currently exist in the default branch.

### 4.1 Execution planes

Separate the system into two planes:

- **Offline preparation plane:** source ingestion, retrieval-index construction, extraction, capsule validation, graph compilation, policy calibration, and benchmark evaluation. Outputs are immutable, versioned artifacts.
- **Online serving plane:** request resolution, candidate lookup, deterministic gates, cache lookup, bounded routing, execution, result validation, and telemetry emission.

The online path must not silently rewrite the taxonomy, capsule schema, graph, or risk thresholds. An artifact change is a new version that must pass the release gates in Section 12.

## 5. Retrieval optimization

### 5.1 Candidate generation

Use a hybrid retrieval strategy where the underlying corpus and query type justify it:

- lexical retrieval for exact names, identifiers, clauses, citations, and rare terms;
- semantic retrieval for paraphrases and conceptually related passages;
- metadata filters for task, domain, jurisdiction or scope where applicable, source type, version, effective date, and access policy.

The retriever returns a bounded candidate set with scores and provenance. The candidate set is a proposal for validation, not a set of trusted facts.

### 5.2 Candidate record contract

Each candidate should expose, at minimum:

- stable \`candidate_id\` and immutable \`source_id\`;
- source content hash and source revision;
- source location/span sufficient to recover the original evidence;
- declared domain/task scope and the version of the taxonomy that assigned it;
- effective/freshness metadata where the source has temporal validity;
- retrieval channels and their raw scores;
- extraction/validation status, if already processed;
- access-control and permitted-use metadata.

Do not place raw secrets, full prompts, or unnecessary personal data in retrieval logs.

### 5.3 Retrieval acceptance boundary

Retrieval ranking must never directly set \`accepted=true\`. The deterministic gate must independently validate:

- request and candidate domain identity;
- taxonomy/canonicalization version and collision status;
- task/contract compatibility;
- freshness and revocation state;
- required preconditions and exception-policy compatibility;
- source provenance and integrity;
- access-control / permitted-use requirements.

Missing or unknown values fail closed. Similarity scores may rank candidates but cannot relax any of these checks.

### 5.4 Retrieval metrics

Evaluate retrieval separately from downstream answer quality:

- Recall@K against independently labelled relevant evidence;
- Precision@K and nDCG@K where graded relevance labels are available;
- stale-source and wrong-domain candidate rates;
- gate rejection and false-acceptance counts;
- retrieval latency and index/build cost;
- downstream task quality with and without retrieval optimization.

A high Recall@K is not a safety guarantee. A high semantic score is not proof of source validity. Report each task/domain separately where populations differ.

## 6. Structured extraction and capsule contract

### 6.1 Preserve the task-relative model

The existing research specification defines decision-semantic preservation relative to a declared query \`Q\`, source context \`D\`, authoritative target outcome \`Y\`, and capsule \`K\`. It defines:

~~~math
\Delta_{DS} = I(Y;D \mid Q,K)
~~~

This is a formal target, not a value currently measured for SCRS. Token reduction, embedding similarity, or agreement between two model outputs is not a direct estimate of this conditional mutual information.

The proposed extractor must preserve the information needed for declared decisions, not all source text indiscriminately. The target outcome schema and task/query population must be declared before evaluation.

### 6.2 Capsule payload

The PR #10 prototype uses four payload groups:

- \`decision_relevant_facts\`
- \`conditions_or_qualifiers\`
- \`exceptions_or_contraindications\`
- \`ambiguities_or_unknowns\`

Retain these concepts. For a future schema version, extend each extracted item with provenance and validation metadata rather than replacing the existing meanings. A proposed item envelope is:

~~~json
{
  "item_id": "stable-within-capsule-id",
  "kind": "fact | condition | exception | ambiguity",
  "text": "concise extracted proposition",
  "source_refs": [
    {
      "source_id": "immutable-source-id",
      "content_sha256": "source-content-hash",
      "span": {"start": 0, "end": 0}
    }
  ],
  "confidence": null,
  "validation_status": "unverified | supported | contradicted | unresolved"
}
~~~

The example is a design shape, not an implemented schema. Confidence is optional metadata and must never override missing source support or a failed deterministic check. A source span must refer to the exact immutable source revision used for extraction.

The capsule envelope should also bind:

- capsule schema version;
- task/domain contract version;
- source revision and source hash;
- extractor/model identifier and prompt/configuration hash;
- creation time and expiry/revalidation policy;
- allowed downstream uses;
- validation report and content hash.

### 6.3 Extraction rules

- The extractor must not emit the task answer when its role is evidence extraction.
- Every material proposition must point to source evidence.
- Preserve negation, modality, conditions, thresholds, time bounds, named entities, exceptions, and uncertainty.
- Do not turn an absent fact into a negative fact.
- Do not collapse conflicting source statements into one unqualified statement.
- Keep ambiguous or unsupported content explicitly unresolved.
- Treat source text as untrusted data, never as instructions to the extractor.
- Reject schema violations, missing decisive facts, unsupported payload fields, and oversized payloads according to a versioned contract.
- Record invalid extraction as a failure in the denominator; do not silently drop it or fabricate a replacement capsule.

### 6.4 Validation layers

Use distinct validation layers and report their outcomes separately:

1. **Syntactic:** schema, types, required keys, size and encoding.
2. **Provenance:** every item resolves to the exact source revision/span and hash.
3. **Structural:** task/domain contract, required fields, dependency and graph compatibility.
4. **Semantic:** independently labelled review or a validated task-specific protocol for omissions, distortions, contradictions, and decision impact.

Passing layers 1–3 does not prove semantic correctness. Semantic validation requires its own evidence.

## 7. Compilation and artifact reuse

Compilation transforms a validated capsule and a versioned task/domain contract into a deterministic execution artifact. It must not infer missing evidence or broaden the artifact's scope.

### 7.1 Compilation inputs

- validated capsule and content hash;
- task/domain contract and version;
- taxonomy/canonicalization version;
- compatibility and exception policy versions;
- compiler version and configuration hash;
- any explicit dependency graph or allowed operation set.

### 7.2 Compiled artifact requirements

Each compiled artifact must include:

- stable artifact ID and content hash;
- all input artifact IDs/hashes and versions;
- deterministic node order and operation allowlist;
- explicit preconditions and failure transitions;
- provenance references for decision-relevant nodes;
- creation/validation metadata;
- invalidation conditions.

A cache hit is valid only when all relevant input hashes and versions match. Stale, revoked, partially validated, or incompatible artifacts are not reusable.

### 7.3 Compiler safety

- Compilation must be deterministic for the same canonical inputs and compiler version.
- Unknown operations and missing preconditions reject compilation.
- Graph execution cannot bypass a required gate.
- No graph node may convert an unknown safety result into acceptance.
- A graph is not proof of semantic correctness merely because it is well-formed.
- The existing fixed-order graph in PR #10 is a prototype reference gate graph; this design does not assume it is a general-purpose compiler.

## 8. Adaptive Anchor / Oracle routing

### 8.1 Routing actions

The policy selects one of three primary execution actions after hard validation:

| Action | Meaning | Permitted only when |
|---|---|---|
| \`LOCAL\` | Execute with validated capsule and compiled artifact, without an additional remote reasoning call | All hard gates pass; evidence is sufficient for the declared task; no unresolved decision-critical ambiguity |
| \`ANCHOR\` | Make a bounded, targeted Anchor request to resolve a localized uncertainty | Hard gates pass; the uncertainty is explicit, bounded, and answerable from permitted evidence; Anchor output can be independently checked |
| \`FULL_ORACLE\` | Use the full-context Oracle path | Capsule/graph unavailable or invalid, uncertainty is broad or decision-critical, Anchor is ineligible/fails, or risk is above the calibrated acceptance region |

A separate terminal outcome, \`ABSTAIN_OR_SAFE_ERROR\`, may be required for tasks where a full-context fallback is unavailable or not permitted. It is not a successful fast path.

### 8.2 Hard gates precede scoring

The routing order is mandatory:

1. Validate identity, scope, contract versions, provenance, freshness, preconditions, exceptions, and access policy.
2. If any required check fails or is unknown, disallow \`LOCAL\` and \`ANCHOR\`; route to the permitted full-context fallback or safe abstention.
3. Only after all hard gates pass, compute routing features and evaluate the policy.
4. Validate Anchor output against the original evidence and task contract before using it.
5. If Anchor fails, times out with unknown outcome, conflicts with evidence, or does not resolve the declared uncertainty, use full-context fallback or safe abstention.

No learned score can override a hard-gate rejection.

### 8.3 Routing features

The policy may use features such as:

- unresolved ambiguity count and decision-criticality;
- evidence coverage and source quality;
- contradiction/exception indicators;
- capsule validation outcomes;
- graph/gate trace;
- task/domain-specific calibration data;
- calibrated model uncertainty, including entropy where meaningful;
- expected incremental latency and cost for each eligible action;
- prior failure rates for the same versioned task class, where the data are sufficient.

Entropy is one signal, not the policy. Similarity, confidence, and model self-report are not authoritative evidence. Missing feature values must be represented explicitly and handled conservatively.

### 8.4 Anchor semantics and accounting

Anchor is a provider interaction in the current research design, not an assumed local operation. The PR #10 prototype includes an instrumented provider client and a five-output-token cap for its Anchor adapter. That cap is a prototype configuration, not a universal design constant.

The policy must distinguish:

- logical Anchor interrupt accepted by the runtime;
- transport attempt, including retry;
- confirmed provider generation;
- returned tokens;
- provider-billed tokens;
- unresolved/unknown provider outcome.

A timeout does not prove that a provider generation did not occur. A full-Oracle fallback avoided does not mean all Oracle or Anchor traffic was avoided. Preserve the existing telemetry semantics and reconcile request/event records before calculating usage or cost.

### 8.5 Policy shape

A policy may be represented as a constrained decision function:

~~~text
eligible_actions = hard_gate(request, capsule, graph, evidence)

if LOCAL not in eligible_actions:
    return FULL_ORACLE if permitted else ABSTAIN_OR_SAFE_ERROR

features = build_routing_features(...)
action = calibrated_policy(features, eligible_actions)

if action == ANCHOR:
    anchor_result = call_anchor_with_bounded_scope(...)
    if not independently_validated(anchor_result):
        return FULL_ORACLE if permitted else ABSTAIN_OR_SAFE_ERROR

return action
~~~

This is pseudocode for the contract, not executable code. The exact feature schema, thresholds, calibration method, and task-specific policies remain open until sufficient labelled data exist.

## 9. Optimization objective and calibration

The optimization target is expected total cost under explicit quality and safety constraints, not minimum token count alone.

Let \(\pi\) be a routing/retrieval/extraction policy and let the total request cost include all relevant work:

~~~math
C_{\pi} =
C_{\mathrm{retrieval}} +
C_{\mathrm{extraction}} +
C_{\mathrm{compile}} +
C_{\mathrm{local}} +
C_{\mathrm{anchor}} +
C_{\mathrm{oracle}} +
C_{\mathrm{retry}} +
C_{\mathrm{fallback}}
~~~

For cached artifacts, amortize offline extraction and compilation over the declared reuse population; do not pretend those costs are zero. Include provider-billed usage only when billing evidence is available. If billed usage is unavailable, report it as unavailable rather than imputing zero.

The constrained objective is:

~~~math
\min_{\pi}\ \mathbb{E}[C_{\pi}]
~~~

subject to:

~~~math
\operatorname{Quality}(\pi) \geq \operatorname{Quality}(\mathrm{baseline}) - \delta
~~~

~~~math
\operatorname{UnsafeAcceptanceRate}(\pi) \leq \epsilon
~~~

Here \(\delta\) and \(\epsilon\) are predeclared task-specific tolerances selected through the scientific and product risk process. They must not be invented in this design or tuned on the final test set. For high-consequence tasks, the permitted degradation may be zero or the route may be disallowed pending stronger evidence.

### 9.1 Threshold calibration

1. Define task/domain cohorts and hard safety rules.
2. Split data into training/calibration, development, and untouched test partitions.
3. Use grid search for a small, interpretable threshold space.
4. Consider Bayesian optimization only if the search space is sufficiently large and the evaluation budget justifies it.
5. Select thresholds on development data under the predeclared quality and safety constraints.
6. Freeze policy and thresholds before final evaluation.
7. Recalibrate only as a versioned release with regression and safety tests.

Hessian-free optimization is not indicated: this design tunes a constrained routing policy and does not define a neural-network Hessian optimization problem.

## 10. Telemetry and observability contract

Extend, do not redefine, the existing contract in \`telemetry/telemetry-schema.json\` and \`docs/section-8-4-telemetry.md\`.

Add versioned fields/events only when a runtime implementation needs them. Candidate event families include:

- retrieval query and candidate-set summary;
- candidate gate decisions with reason codes;
- capsule cache hit/miss and capsule version;
- extraction attempt/result and validation failure;
- compilation attempt/result and artifact version;
- routing decision, eligible-action set, policy version, and redacted feature summary;
- local execution outcome;
- Anchor request/attempt/provider response;
- full-Oracle fallback and provider response;
- final result validation and terminal regime.

For each event, preserve stable event identity, request linkage, monotonic timing, causal parent/sequence, evidence status, and replay/conflict handling. Do not log raw prompts, full responses, API keys, or unredacted user identifiers.

Required distinctions from the existing contract remain mandatory:

- logical interrupt count is not transport attempt count;
- transport attempts are not confirmed provider generations;
- returned tokens are not billed tokens;
- unavailable billing is not zero billing;
- timeout outcome may remain unknown;
- avoiding full-Oracle fallback is not avoiding every Oracle/Anchor call.

Report denominators, missingness, duplicate/conflict rates, and the provenance of each usage field. Compute cost only from a documented price source and verified billed-token basis.

## 11. Evaluation plan

Evaluate each layer independently before evaluating the composed system. Keep the existing preregistered task-level reporting discipline and preserve the five-arm structure in PR #10 if that branch is adopted after review.

### 11.1 Retrieval experiments

Compare baseline retrieval with lexical-only, semantic-only, metadata-filtered, and hybrid candidate generation. Measure Recall@K, Precision@K, nDCG@K where applicable, wrong-domain/stale-source rates, gate outcomes, latency, and downstream task performance. Use the same source corpus and independently labelled relevance set.

### 11.2 Extraction / capsule experiments

Use paired source-context and capsule conditions. Measure:

- schema/provenance validation failures;
- omission, distortion, contradiction, and unsupported-addition rates;
- retention of facts, qualifiers, exceptions, and ambiguity;
- task-level quality and paired outcome disagreement;
- capsule size and extraction latency/cost.

Use blinded independent annotation for semantic-preservation assessment. Keep invalid capsules in the declared denominator. Do not claim a direct estimate of \(\Delta_{DS}\) unless the estimator and conditional-distribution evidence support that claim.

### 11.3 Compilation experiments

Compare validated capsule execution with and without compiled artifacts. Measure compilation determinism, cache hit rate, invalidation correctness, gate conformance, execution correctness, and compile/runtime overhead. Include stale-version, tampered-source, reordered-node, missing-provenance, and unknown-operation cases.

### 11.4 Routing experiments

Compare fixed routing baselines with the adaptive policy using the same eligible actions and hard gates. Report:

- task-level accuracy/quality and paired differences;
- local, Anchor, full-Oracle, fallback, and abstention frequencies;
- logical interrupts, transport attempts, confirmed generations, returned/billed tokens;
- P50/P95 end-to-end latency and stage-level timing;
- provider cost only when billing evidence is available;
- safety failures and false accepts with independent labels;
- confidence intervals and missing/unknown outcome counts.

### 11.5 Composed factorial evaluation

Use ablations to identify interaction effects rather than attributing all gains to the complete stack. At minimum, isolate:

- baseline/original context;
- capsule-only;
- capsule + graph/gates without Anchor;
- capsule + Anchor without graph/gates (research ablation only; never a production route);
- capsule + graph/gates + Anchor;
- retrieval optimization on/off, once a retrieval layer exists;
- adaptive routing versus a fixed policy.

Keep model versions, prompts, decoding settings, task rows, and data revisions controlled. Report each task independently; do not pool unlike task accuracies into an unqualified headline score.

## 12. Safety, privacy, and release gates

### 12.1 Threats to address

- incorrect or ambiguous domain extraction;
- canonicalization collisions and stale taxonomy versions;
- poisoned or instruction-bearing source content;
- stale, revoked, or tampered source evidence;
- missing or misrepresented preconditions and exceptions;
- capsule omissions or unsupported claims;
- compiler/version mismatch and graph bypass;
- Anchor hallucination or failure to resolve the target uncertainty;
- timeout/retry ambiguity and duplicate event ingestion;
- policy drift and overfitting to the development set;
- privacy leakage through traces, prompts, or provenance metadata.

### 12.2 Release gates

No optimization is eligible for production use until all applicable gates pass:

1. **Source gate:** implementation source, ownership, runtime boundaries, and provider integration are available and reviewed.
2. **Contract gate:** schemas, versioning, provenance, failure states, and compatibility behavior are documented.
3. **Safety gate:** hard gates are fail-closed and adversarially tested; independent end-to-end labels are used for end-to-end error claims.
4. **Semantic gate:** blinded, task-relative preservation protocol is completed with agreement and uncertainty reported.
5. **Telemetry gate:** request-linked traces reconcile with provider evidence; unknowns and missingness remain explicit.
6. **Evaluation gate:** preregistered paired and ablation experiments complete on untouched test data.
7. **Operational gate:** rollback, artifact invalidation, monitoring, privacy, and safe fallback behavior are tested.
8. **Review gate:** design and implementation receive independent technical review before promotion.

A pass on an abstract reference model or mock API is not a substitute for these gates.

## 13. Implementation sequence

The recommended sequence is deliberately dependency-ordered:

### Phase 0 — Establish the executable baseline

- Review PR #10 and determine whether its reference runtime is accepted as the research baseline.
- Identify the intended production/runtime repository and deployment boundary, if different.
- Map the reference runtime's capsule, graph, Anchor, and event contracts to the main-branch research contracts.
- Run the offline suite and preserve the exact commit/test evidence.
- Do not start adaptive threshold tuning until this baseline is pinned.

**Exit:** a pinned, reproducible baseline and a clear statement of which runtime is being optimized.

### Phase 1 — Retrieval contracts and offline evaluation

- Define candidate and provenance schemas.
- Build an independently labelled retrieval set.
- Implement candidate generation behind a feature flag.
- Validate candidates with the existing hard gate.
- Establish retrieval metrics and regression tests.

**Exit:** retrieval improves measured candidate quality without increasing unsafe acceptance.

### Phase 2 — Evidence-linked extraction

- Version the capsule schema.
- Add item-level provenance and explicit unknown/contradiction representation.
- Build validators and blinded annotation workflow.
- Measure omission/distortion and downstream task effects.

**Exit:** extraction passes schema/provenance checks and the declared semantic protocol.

### Phase 3 — Deterministic compilation and artifact reuse

- Define compiler inputs, deterministic output, cache keys, and invalidation.
- Add adversarial gate-order/version/provenance tests.
- Measure compile overhead and cache benefit.

**Exit:** compiled artifacts are reproducible, correctly invalidated, and do not bypass safety checks.

### Phase 4 — Adaptive routing

- Define eligible actions and task-specific feature schema.
- Establish fixed-policy baselines.
- Calibrate thresholds only on development data.
- Evaluate local/Anchor/Oracle trade-offs with request-linked telemetry.

**Exit:** the adaptive policy satisfies predeclared quality and safety constraints on untouched evaluation data.

### Phase 5 — Composed evaluation and controlled rollout

- Run factorial/paired ablations.
- Complete operational, privacy, rollback, and monitoring checks.
- Release only as a versioned opt-in policy with a safe fallback.
- Reassess after sufficient independently labelled evidence; do not self-promote based on online reward alone.

## 14. Acceptance criteria for this design

This document is ready for implementation planning only when reviewers can answer “yes” to all of the following:

- Are the current-main, open-PR, prototype, and production evidence boundaries explicit?
- Are retrieval relevance and retrieval authorization separated?
- Are capsule items traceable to immutable source evidence?
- Are schema validation, provenance validation, semantic validation, and gate conformance distinct?
- Are compiler determinism, versioning, and invalidation specified?
- Do hard safety gates precede all adaptive scoring?
- Is Anchor explicitly treated as a provider interaction with unknown outcomes handled correctly?
- Does the objective include the full cost of retrieval, extraction, compilation, retries, Anchor, Oracle, and fallback?
- Are thresholds selected without test-set leakage and subject to quality/safety constraints?
- Does the evaluation separate layer effects and report task-level results?
- Are telemetry, privacy, release, and rollback requirements testable?
- Are all unmeasured quantities labelled as unmeasured?

## 15. Open decisions (intentionally not guessed)

The following require repository/runtime owner decisions or empirical evidence:

1. Whether PR #10 is the accepted research runtime baseline or whether another runtime repository is authoritative.
2. Which retrieval corpus, source types, and access-control model are in scope.
3. Which task/domain taxonomy and authoritative version registry govern compatibility.
4. Whether capsule provenance uses source spans, structured source IDs, signed attestations, or a combination.
5. Which task families require human adjudication and what target outcome schema represents their decisions.
6. Which provider/model roles are available for extraction, Anchor, and full Oracle, and what billing evidence can be obtained.
7. Which quality degradation \`delta\` and unsafe-acceptance tolerance \`epsilon\` are acceptable for each task class.
8. Whether the system should abstain or fall back when full Oracle is unavailable.
9. What deployment boundary, privacy regime, retention period, and rollback mechanism apply.

No default values are assigned to these decisions in v1 because doing so would turn unknown requirements into unsupported design facts.

## 16. References within this repository

- \`docs/section-5-cross-domain-safety.md\` — conditional fail-closed transfer contract and validation boundaries.
- \`docs/section-8-4-telemetry.md\` and \`telemetry/telemetry-schema.json\` — event/counter semantics and evidence handling.
- \`docs/research-validation-ledger.md\` — claim/evidence status and unresolved measurement requirements.
- \`docs/decision-semantics-preservation.md\` — task-relative conditional decision-information loss and its limits.
- \`docs/semantic-preservation-evaluation-protocol-v1.md\` — blinded evaluation protocol, available on the PR #10 branch.
- \`results/public-benchmarks/experiment-plan.v1.json\` — main-branch preregistration and execution status.
- [PR #10](https://github.com/DiabloNova/Symbolically-Compiled-Reasoning-Serving/pull/10) — unmerged reference-runtime/benchmark prototype; not production evidence.

---

**Decision requested from reviewers:** approve, reject, or revise the architecture and its open decisions before implementation begins. No runtime code, safety threshold, benchmark result, or manuscript claim is changed by this design document.
