# ServeProof — Final Product Definition & Hackathon Build Spec

**Event:** India AI Fest 2027  
**Track:** PS2 — Verify What You Pay For: Open Monitor for AI Inference Services  
**Decision date:** 1 January 2027  
**Product status:** Finalised concept and build scope; implementation and performance claims remain to be validated  
**Team:** 2 engineers  
**Working name:** ServeProof

---

## 1. Final decision

Build **ServeProof**, an independent, buyer-side monitor that checks whether an AI inference endpoint continues to deliver the service its customer expects.

ServeProof is designed for a situation where an inference API remains reachable and returns HTTP 200 responses, but the service behind it has materially changed. The provider might route requests to a different model, alter prompts or decoding behaviour, reduce serving capacity, introduce throttling, or cause task quality to regress.

A normal uptime check will not catch these changes. Application tracing can help explain what happened inside a customer's application, but it does not necessarily provide an independent, recurring check of the upstream inference service.

**ServeProof sends controlled probes to the endpoint, compares current behaviour with a calibrated baseline and records the evidence.**

### One-line pitch

> **ServeProof independently monitors the behaviour, task quality and serving performance of AI inference endpoints, detects material changes, and produces tamper-evident evidence for the buyer.**

### Product category

Buyer-side inference service assurance and contract monitoring.

### Primary user

An engineering, platform or procurement team that depends on a third-party inference API or an external inference provider and needs to know whether the service they consume has materially changed.

### Initial target customers

1. AI application companies using external model APIs.
2. Enterprises purchasing model API or inference capacity contracts.
3. Inference resellers and managed AI infrastructure providers.
4. Teams operating production workflows where a silent quality or latency regression has measurable business impact.

### The core problem

An endpoint can remain online while the effective service changes. A provider-side health check may still pass even when the buyer experiences:

- A model or model-version change.
- A quality regression caused by routing, prompt or serving changes.
- Increased latency, reduced throughput, throttling or more errors.
- A behavioural or performance shift that may be consistent with a precision or inference-stack change.

The buyer needs an independent signal, not just a provider's status page.

---

## 2. What ServeProof is — and what it is not

### ServeProof is

- An external monitor for OpenAI-compatible inference endpoints.
- A recurring probe system with fixed and rotating test prompts.
- A task-quality checker using buyer-defined canaries.
- A capacity and latency monitor that measures streaming and non-streaming requests.
- A statistical change detector that accounts for normal output variation.
- An evidence recorder that signs captured observations and makes later edits detectable.
- A tool that reports evidence, confidence and limitations rather than pretending to know hidden provider internals.

### ServeProof is not

- A general LLM observability or tracing platform.
- A provider-side infrastructure monitoring agent.
- A model-weight scanner.
- A cryptographic proof that a remote provider executed a particular checkpoint.
- A universal detector that can always identify exact model family, model version or quantisation bit-width.
- A load-testing tool intended to stress production endpoints without limits.
- A replacement for contractual SLAs, provider audits or trusted hardware attestation.

This boundary is important. ServeProof measures what a buyer can observe from the endpoint. It does not claim access to hidden weights or provider infrastructure.

---

## 3. The product's central idea

ServeProof combines four kinds of evidence instead of relying on a single fingerprint or health check.

### 3.1 Behavioural fingerprint

A selected probe suite is sent repeatedly to the endpoint. ServeProof compares the distribution of current responses with the calibrated baseline.

Signals can include:

- Normalised response text and structural features.
- Output length and token usage.
- JSON/schema conformance.
- Selected semantic or embedding features, where useful.
- Token log-probabilities when the endpoint exposes them.
- Model-reported metadata, treated as an untrusted hint unless independently attested.

The detector should use repeated samples. One different answer is not enough to declare a model change.

### 3.2 Task-quality canaries

Behavioural change does not always mean quality has become worse. ServeProof therefore lets the buyer define a small set of tasks that represent the service they care about.

Examples:

- Return a valid JSON object matching a schema.
- Extract a known entity or field from a controlled input.
- Complete a deterministic arithmetic or transformation task.
- Follow a required tool-call or output-format constraint.
- Answer a domain-specific test with a known acceptable result.

Prefer deterministic graders. Use an LLM judge only for genuinely open-ended tasks, and label its score as an evaluator estimate rather than ground truth.

### 3.3 Capacity and latency probes

ServeProof measures service performance independently of application tracing.

Capture, where available:

- Time to first token (TTFT).
- Inter-token latency (ITL) and/or time per output token (TPOT).
- End-to-end request latency.
- Output tokens per second.
- Request success and error rate.
- Timeouts, 429 responses and 5xx responses.
- Throughput under a bounded concurrency level.

Separate cold-start observations from steady-state observations. Do not compare unlike request sizes or concurrency conditions.

### 3.4 Signed evidence ledger

Each probe event is serialised canonically and linked to the previous event using a SHA-256 hash chain. The resulting evidence bundle is signed using Ed25519.

The bundle should contain:

- Endpoint identifier and non-secret configuration.
- Probe-suite and contract version.
- Probe timestamp and monitor version.
- Request metadata and a privacy-safe request reference.
- Response hash and selected redacted observations.
- Measured latency, token and error fields.
- Detector output, threshold and evidence window.
- Alert category, confidence and explanation.
- Hash-chain and signature material.

The verifier CLI checks that the bundle has not been altered after signing and that the chain is internally consistent.

**Trust boundary:** the signature proves integrity under the signing key. It does not prove that the provider's internal state was truthful, that the endpoint executed a particular model, or that the timestamp came from a trusted time authority.

---

## 4. Final product workflow

1. **Register an endpoint.** The buyer supplies an OpenAI-compatible base URL, model route, authentication secret and safe probe settings.
2. **Define a service contract.** Configure expected task quality, latency bounds, probe cadence, budget and alert sensitivity.
3. **Calibrate a baseline.** ServeProof sends repeated probes and estimates normal response and performance variation.
4. **Monitor continuously.** A scheduler runs fingerprint, quality and capacity probes within the configured budget.
5. **Compare against baseline.** Statistical tests and sequential evidence aggregation look for material shifts.
6. **Classify the event.** ServeProof reports behavioural drift, quality regression, capacity regression or an unclassified service shift.
7. **Review evidence.** The user sees the affected probes, baseline comparison, alert time, probe count and uncertainty.
8. **Export and verify.** The user exports a signed evidence bundle and verifies it locally with the CLI.

### User-facing alert example

**Possible behavioural change detected**

- Endpoint: `production-inference`
- Signal: response distribution differs from baseline
- Supporting evidence: 3 consecutive monitoring windows
- Quality canaries: no material regression detected
- Capacity: within configured bounds
- Confidence: elevated statistical evidence
- Interpretation: a material behavioural shift was observed; the monitor cannot identify the exact hidden cause from black-box output alone.

This is preferable to falsely claiming that the provider swapped a specific model.

---

## 5. Final scope: what we will build

The hackathon prototype will support one clear end-to-end workflow and four controlled fault classes.

### P0 — Required for a credible prototype

| Capability | Required behaviour | Acceptance evidence |
|---|---|---|
| OpenAI-compatible adapter | Send chat-completion requests to a configured endpoint | Unit tests and a working local endpoint |
| Streaming capture | Parse SSE and record TTFT, token timing and completion | Recorded streaming trace with timing fields |
| Baseline calibration | Repeat a fixed probe set and save baseline distributions | Baseline report with sample count |
| Behavioural comparison | Compare current probes with baseline using a statistical distance/test | Reproducible shift detection on controlled data |
| Quality canaries | Run deterministic task checks and score results | Per-canary pass/fail and aggregate score |
| Capacity monitoring | Measure latency, throughput and errors under bounded load | Before/after measurements |
| Fault-injection harness | Change the service behind a stable endpoint URL | Ground-truth event log kept separate from monitor |
| Change alerts | Raise a classified alert with evidence and uncertainty | Alert timeline and detection delay |
| Evidence ledger | Hash-chain events and sign an export | CLI verifies an untouched bundle and rejects a modified one |
| Minimal dashboard | Configure endpoint, view baseline, events and export evidence | Complete demo without fabricated dashboard data |
| Reproducible evaluation | Run stable and fault-injected scenarios | Raw result files and benchmark summary |

### P1 — Include if P0 is stable

- Rotating private canaries.
- Multiple endpoint profiles.
- A second provider adapter beyond the OpenAI-compatible interface.
- More advanced probe-budget optimisation.
- HTML report export.
- Optional model metadata capture.
- A simple alert webhook.

### Explicitly out of scope for the first prototype

- Training a new model.
- Building a general-purpose LLM observability platform.
- Supporting every inference provider.
- Proving exact remote model weights or quantisation.
- Automatically changing provider routes or taking production actions.
- High-volume stress testing.
- Multi-tenant enterprise billing and full SaaS operations.
- A complex RBAC or organisation-management system.

**Build the evidence engine before polishing the dashboard.** A small, reproducible detector is more valuable than a large UI with unverified metrics.

---

## 6. Four fault classes and honest detection claims

The local test harness will introduce known changes behind a stable endpoint URL. The monitor must not receive the ground-truth event directly.

| Fault class | Injection method | Expected observable evidence | What ServeProof may claim |
|---|---|---|---|
| Model or route swap | Switch the backend model while preserving the public endpoint | Repeated response-distribution and possibly metadata shift | Behavioural change detected; model swap is a likely cause only when evidence supports it |
| Quality regression | Change a system prompt or route to a weaker model | Deterministic canary score falls or format/task failures increase | Task-quality regression detected |
| Capacity regression | Add controlled delay, reduce concurrency, inject 429/5xx or queue requests | TTFT, TPOT, p95 latency, throughput or error rate changes | Serving-capacity or latency regression detected |
| Precision / serving-stack shift | Switch a controlled local model between supported precision or serving configurations | Behavioural and/or performance signature changes | Shift consistent with a serving or precision change; exact precision is not proven from black-box evidence |

Do not make exact-cause claims when multiple causes can produce the same observation. An `unknown material drift` outcome is valid and safer than a confident but unsupported diagnosis.

---

## 7. Detection design

### 7.1 Baseline

For each endpoint and probe suite:

- Collect repeated observations under a documented configuration.
- Record prompt version, decoding settings, request size and concurrency.
- Estimate normal response variation and performance distributions.
- Keep a stable control probe to detect monitor-side or environment-side changes.
- Store the baseline version and the data used to create it.

A baseline should not be treated as permanent. Provide a deliberate re-baseline workflow with an audit record.

### 7.2 Behavioural comparison

Start with a transparent statistical approach:

1. Normalise responses without removing meaningful differences.
2. Extract a small set of robust response features.
3. Compare baseline and current samples using a distributional distance such as energy distance.
4. Use a permutation test to estimate whether the observed difference is unusual under the baseline.
5. Aggregate evidence over multiple windows with a sequential method such as CUSUM or another documented sequential test.

Do not alert from a single p-value in isolation. Repeated testing, sample size, multiple probes and endpoint stochasticity all affect false-positive behaviour. The final alert policy must be calibrated on stable periods and holdout prompts.

### 7.3 Quality scoring

Use deterministic checks first:

- JSON parse and schema validation.
- Exact or set-based entity extraction checks.
- Numeric answer tolerance.
- Required field and format checks.
- Tool-call structure and argument checks.
- Domain-specific reference checks.

Report both the overall score and individual canary failures. Averages can hide a critical task regression.

### 7.4 Capacity scoring

Compare like with like. Use the same request-size buckets and concurrency settings for baseline and current windows.

Report p50 and p95 at minimum. Add p99 only when there are enough observations to make it meaningful. Track TTFT separately from generation speed and total request time.

### 7.5 Alert states

Use a small, interpretable state model:

- `healthy`: no material change detected in the current evidence window.
- `watch`: an early or weak signal exists; continue sampling.
- `alert`: evidence crossed the calibrated alert threshold.
- `unknown_drift`: a material shift exists, but the cause is not identifiable.
- `insufficient_data`: not enough valid observations to make a decision.
- `monitor_error`: the monitor itself could not complete or validate the probe.

A missing probe is not evidence that the provider changed. Distinguish endpoint failure from monitor failure.

---

## 8. System architecture

```mermaid
flowchart LR
    A[Buyer configures endpoint and contract] --> B[Probe scheduler]
    B --> C[OpenAI-compatible adapter]
    C --> D[Inference endpoint]
    D --> E[Response and SSE capture]
    E --> F[Feature extraction]
    F --> G[Behavioural detector]
    F --> H[Quality canary evaluator]
    F --> I[Capacity evaluator]
    G --> J[Evidence aggregator]
    H --> J
    I --> J
    J --> K[Alert and event store]
    K --> L[Hash-chain ledger]
    L --> M[Signed evidence bundle]
    K --> N[Dashboard and report]
    M --> O[Offline verifier CLI]
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| Scheduler | Cadence, budgets, retries, concurrency and endpoint health |
| Provider adapter | Authentication, request construction, streaming and response normalisation |
| Probe registry | Versioned fixed probes, rotating probes and task canaries |
| Capture layer | Raw timing and response metadata with redaction |
| Feature extractor | Behavioural, quality and performance features |
| Detector | Baseline comparison, statistical tests and sequential evidence |
| Event store | Endpoint, contract, baseline, probe and alert records |
| Evidence ledger | Canonical event encoding, hash chain and signature |
| Verifier CLI | Offline integrity and signature verification |
| Dashboard | Endpoint setup, baseline, alert detail and evidence export |

### Suggested implementation stack

- **Frontend:** Next.js, TypeScript, Tailwind and shadcn/ui.
- **API:** FastAPI.
- **Probe workers:** Python async workers using HTTPX and explicit SSE parsing.
- **Statistics:** NumPy and SciPy.
- **Persistence:** SQLite for the first local prototype; PostgreSQL if deployment requires it.
- **Evidence:** canonical JSON, SHA-256 and Ed25519.
- **Local inference:** llama.cpp or Ollama exposing an OpenAI-compatible API.
- **Packaging:** Docker Compose.
- **Tests:** pytest for backend/statistics, Playwright for the end-to-end flow.

Do not add Redis, Kubernetes or a distributed worker fleet unless measured load requires them. They are not needed to prove the core idea.

---

## 9. Data model and evidence semantics

Minimum entities:

- `Endpoint`: base URL, model route label, auth reference, adapter type and status.
- `Contract`: probe cadence, budget, quality thresholds, latency bounds and alert policy.
- `ProbeSuite`: versioned prompts, canaries, expected outputs and grading rules.
- `Baseline`: endpoint, suite version, calibration window and baseline statistics.
- `ProbeRun`: request metadata, timing, response hash, redacted output and status.
- `DetectionWindow`: sample references, statistics, threshold and detector version.
- `Alert`: category, severity, confidence, explanation and supporting evidence.
- `LedgerEvent`: canonical payload, previous hash, current hash and signature metadata.

### Evidence rules

- Never store provider API keys in the browser or in exported reports.
- Do not store raw user production prompts by default.
- Use synthetic or buyer-approved probe inputs.
- Redact secrets and personal data before persistence.
- Preserve enough information to reproduce the detector decision without exposing unnecessary content.
- Include the exact detector and probe-suite versions in each report.
- Record failed probes and retries. Do not silently discard them.
- Include the signing-key identifier and public-key material needed for verification.

---

## 10. Security and operational safeguards

ServeProof accepts user-supplied endpoint URLs, so endpoint validation is a core security requirement.

### Required safeguards

1. Block private, loopback, link-local and cloud metadata IP ranges for hosted deployments.
2. Validate DNS results and re-check destinations after redirects to reduce DNS-rebinding and redirect abuse.
3. Disable redirects by default or validate every redirect target.
4. Keep API credentials server-side and redact them from logs.
5. Apply request timeouts, response-size limits and bounded retries.
6. Use idempotency or unique probe IDs to avoid duplicate event records.
7. Set per-endpoint request, concurrency and token budgets.
8. Make production load probes opt-in and conservative.
9. Provide retention controls and a delete path for stored response content.
10. Separate monitor errors from endpoint errors.

For local development, allow explicitly configured localhost endpoints through a development-only mode. Never carry that bypass into a public deployment.

---

## 11. Evaluation plan: how we prove it works

The evaluation must be reproducible. The test harness knows the injected fault and records ground truth. The monitor does not receive that information.

### Test environment

- One local OpenAI-compatible inference endpoint using a compact model.
- One fault-injection proxy that preserves the public endpoint URL.
- A versioned probe suite of approximately 30–50 prompts.
- Repeated baseline observations.
- Stable control windows with no injected change.
- Separate development and holdout probe sets where feasible.

The RTX 3050 6 GB and MacBook M4 are sufficient for a controlled local prototype with a compact model. Cloud compute is optional, not a dependency.

### Scenarios

1. Stable endpoint over repeated windows.
2. Model or route swap.
3. Quality regression.
4. Latency and throttling regression.
5. Controlled serving or precision change.

Run multiple independent trials for each fault. A single successful demo is not a benchmark.

### Required metrics

| Metric | Definition |
|---|---|
| Detection recall | Fraction of injected events that produce an alert within the evaluation window |
| False-positive rate | Fraction of stable windows incorrectly alerted |
| Precision | Fraction of alerts that correspond to injected events |
| Detection delay | Time from injection to first valid alert |
| Probe cost | Requests and tokens used before detection |
| Quality impact | Change in canary score from baseline |
| Capacity impact | Change in TTFT, TPOT, p50/p95 latency, throughput and error rate |
| Evidence integrity | Whether the verifier accepts original bundles and rejects modified bundles |
| Monitor overhead | Probe traffic and resource usage added by monitoring |

Report denominators and confidence intervals. Do not claim a low false-positive rate from a handful of stable windows. Do not publish a headline accuracy percentage without the test protocol and sample counts.

### Baselines to compare

- **Uptime-only:** endpoint status and HTTP success.
- **Single-probe comparison:** one prompt or one response compared with baseline.
- **Quality-only:** task canaries without behavioural or capacity monitoring.
- **ServeProof:** combined behavioural, quality, capacity and sequential evidence.

The key experiment is whether the combined approach catches more relevant changes, or catches them sooner, at a manageable probe cost without creating unacceptable false alarms.

### Result table — leave blank until measured

| Method | Recall | False-positive rate | Median detection delay | p95 detection delay | Probes per detection |
|---|---:|---:|---:|---:|---:|
| Uptime-only | TBD | TBD | TBD | TBD | TBD |
| Single-probe comparison | TBD | TBD | TBD | TBD | TBD |
| Quality-only | TBD | TBD | TBD | TBD | TBD |
| ServeProof | TBD | TBD | TBD | TBD | TBD |

**Do not fill these cells with targets or simulated numbers.** Publish measured results only after running the experiment.

---

## 12. Differentiation

ServeProof should be positioned against observability products carefully. Tools such as Phoenix, Langfuse, Weave and Opik are useful for tracing and evaluating instrumented applications. ServeProof's intended distinction is not that those tools are incapable of evaluation. It is that ServeProof is designed as an independent, recurring buyer-side check of an upstream inference service contract.

The differentiators are:

1. **Buyer-controlled probes:** the buyer chooses what service behaviour matters.
2. **Three evidence dimensions:** behaviour, task quality and serving capacity.
3. **False-alarm-aware detection:** repeated observations and sequential evidence rather than one-response comparisons.
4. **Visible probe economics:** every alert includes request and token cost.
5. **Tamper-evident evidence:** a portable report can be checked outside the dashboard.
6. **Honest uncertainty:** unknown drift is reported as unknown rather than converted into an unsupported exact model identity.

### What could become the long-term moat

- A growing, labelled corpus of endpoint behaviour under known service changes.
- Calibrated probe suites for different model families and customer tasks.
- Per-endpoint normal-variance profiles and probe-budget optimisation.
- A trusted evidence format and integrations into procurement and incident workflows.

A framework name, statistical test or dashboard is not a moat by itself.

---

## 13. Product interface

The first dashboard should have only four main views.

### A. Endpoints

- Endpoint name and status.
- Last successful probe.
- Current alert state.
- Contract profile and probe budget.

### B. Endpoint detail

- Baseline summary.
- Behavioural drift trend.
- Quality canary score.
- TTFT and latency percentiles.
- Error and throttling rate.
- Recent probe history.

### C. Alert detail

- What changed.
- When the monitor first observed it.
- Evidence windows and sample counts.
- Baseline versus current measurements.
- Confidence and alternative explanations.
- Probe and token cost.
- What the monitor cannot conclude.

### D. Evidence export

- Download signed bundle.
- Show signing-key identifier.
- Verify bundle locally.
- Display pass/fail integrity result.

No fake live metrics. During development, clearly label fixture data and demo mode.

---

## 14. Five-minute demonstration

The demo should tell one story: **the endpoint is still online, but the service has materially changed.**

### 0:00–0:45 — Define the contract

Show the endpoint, expected quality, latency threshold and probe budget.

### 0:45–1:30 — Establish baseline

Run repeated probes against the local endpoint. Show actual baseline samples and measured timing.

### 1:30–2:30 — Hidden change

Use the fault harness to switch the backend model or route while preserving the same public URL. Keep the ground-truth event hidden from the monitor. Show the alert and detection delay.

### 2:30–3:15 — Quality or capacity regression

Inject a controlled prompt/route regression or latency/throttling change. Show the corresponding canary or capacity alert.

### 3:15–4:15 — Verify evidence

Export the signed evidence bundle. Run the verifier CLI. Then modify a copy of one event and show that verification fails.

### 4:15–5:00 — State the limitation

Explain that ServeProof detects observable service changes. It does not prove exact hidden weights or bit-width without provider attestation or trusted metadata.

**Demo reliability:** run the full demo locally in Docker. Keep a recorded fallback, but make the live run the primary demonstration.

---

## 15. Likely jury questions and answers

### How do you know the model changed?

We do not inspect the provider's hidden weights. We observe a statistically significant change in response behaviour across repeated probes. That is evidence of behavioural change. It is not cryptographic proof of a particular checkpoint.

### How do you distinguish a model change from normal randomness?

We estimate normal variation from repeated baseline samples, use multiple prompts and compare distributions rather than relying on one output. Sequential evidence aggregation reduces sensitivity to one-off changes. The false-positive rate must be measured on stable windows.

### Can a provider recognise and game your probes?

Yes. A provider could identify known probes and behave differently for them. Rotating private canaries and harmless randomised values raise the cost of evasion but do not eliminate it. Stronger assurance would require trusted provider attestation or another independent trust mechanism.

### Can you detect quantisation?

A precision change may produce behavioural or performance shifts. From black-box outputs alone, we cannot guarantee the exact bit-width. We report a shift consistent with a serving or precision change unless trusted configuration evidence is available.

### Why not use Phoenix or Langfuse?

They are valuable for tracing and evaluating instrumented applications. ServeProof focuses on independent, recurring checks of the upstream inference endpoint from the buyer's side, including contract thresholds and signed evidence.

### Does the ledger prove the provider did what it claims?

No. It proves that the captured evidence bundle has not been modified after signing under the relevant key. It does not prove the provider's internal state or establish trusted time.

### What happens when the monitor itself fails?

The product separates `monitor_error`, `insufficient_data` and endpoint errors from a service-change alert. A failed probe is not automatically treated as evidence of provider degradation.

---

## 16. Team split

### Engineer A — inference probing and detection

Own:

- OpenAI-compatible probe client.
- SSE parsing and timing capture.
- Probe-suite design and versioning.
- Behavioural feature extraction.
- Baseline statistics and distribution comparison.
- Sequential detector and threshold calibration.
- Fault-injection proxy.
- Benchmark harness and raw result generation.

### Engineer B — product, backend and evidence

Own:

- FastAPI service and persistence.
- Endpoint and contract configuration.
- Scheduler and probe orchestration.
- Event ingestion and alert APIs.
- Canonical JSON and hash-chain ledger.
- Ed25519 signing and verifier CLI.
- Next.js dashboard and report export.
- Docker Compose and end-to-end tests.

### Shared ownership

Both engineers review:

- Threat model and SSRF protections.
- Statistical claims and benchmark methodology.
- Demo script and failure recovery.
- Final product claims and limitations.

Coding agents can accelerate scaffolding, tests and UI work. They should not decide statistical thresholds or invent benchmark results.

---

## 17. Build order and milestones

### Phase 1 — prove the central claim

- Start a local OpenAI-compatible endpoint.
- Implement one probe path with streaming and non-streaming capture.
- Put a fault proxy in front of the endpoint.
- Switch the backend behind the same URL.
- Capture baseline and changed responses.
- Produce a first drift signal.

**Exit criterion:** the monitor can detect one controlled hidden change end-to-end.

### Phase 2 — make the result credible

- Add repeated baseline samples.
- Add deterministic quality canaries.
- Add capacity measurements.
- Add stable control windows.
- Add the remaining fault classes.
- Measure false alarms and detection delay.
- Freeze a first benchmark protocol.

**Exit criterion:** all four fault classes are reproducible and stable windows are evaluated.

### Phase 3 — make evidence independently verifiable

- Canonicalise event payloads.
- Implement SHA-256 hash chaining.
- Sign evidence bundles with Ed25519.
- Build the offline verifier CLI.
- Test tampering, missing events and invalid signatures.

**Exit criterion:** original bundles verify and altered bundles fail.

### Phase 4 — productise the prototype

- Add endpoint and contract setup.
- Add alert timeline and evidence detail.
- Add report export.
- Add security controls and bounded budgets.
- Dockerise the full demo.
- Run Playwright end-to-end tests.

**Exit criterion:** a judge can run the complete flow without developer intervention.

### Phase 5 — freeze and rehearse

- Freeze probe suite and thresholds before holdout evaluation.
- Run repeated trials and preserve raw results.
- Publish metrics with denominators and uncertainty.
- Rehearse the five-minute demo on both available machines.
- Keep a local fallback and recorded backup.

---

## 18. Risks and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| Natural output randomness | Can create false alerts | Repeated baseline samples, distribution tests, sequential thresholds and stable controls |
| Confounded causes | Prompt, routing, model and serving changes can look similar | Report observable category and uncertainty; allow unknown drift |
| Probe overfitting | Provider may recognise known prompts | Rotate private probes and randomise harmless input values |
| Probe cost | Monitoring adds requests and tokens | Expose budgets, cap concurrency and support low-cost cadence |
| Production disruption | Aggressive load tests can affect service | Default to conservative probes; require explicit opt-in for load ramps |
| API differences | Providers vary in streaming and metadata | Start with OpenAI-compatible endpoints and document tested compatibility |
| SSRF | User-supplied URLs can target internal services | Block private/link-local/metadata ranges and validate DNS/redirects |
| Secret leakage | API keys are sensitive | Server-side secret handling and redaction |
| Key compromise | Weakens evidence trust | Protect, rotate and identify signing keys; document trust assumptions |
| Small benchmark | Inflated recall or false-positive claims | Multiple trials, holdout prompts, confidence intervals and raw results |
| Demo network failure | Remote services can rate-limit or fail | Local endpoint and proxy harness as primary demo |
| Scope creep | UI and integrations can consume the schedule | Keep P0 scope fixed; add P1 only after end-to-end proof |

---

## 19. Product and pitch language

### Recommended headline

**Your inference endpoint can be online and still be a different service.**

### Short description

ServeProof is an independent monitor for AI inference services. It periodically probes an endpoint, checks its behaviour, task quality and serving performance against a calibrated baseline, and alerts buyers when material changes appear. Every alert includes supporting measurements, probe cost and a signed evidence trail.

### Differentiation statement

Unlike a basic uptime check, ServeProof tests what the endpoint actually returns and how it performs. Unlike application-only tracing, it can monitor an upstream service from the buyer's side without requiring provider instrumentation.

### Impact statement

ServeProof helps AI teams identify silent service regressions earlier, quantify their effect on task quality and serving performance, and preserve evidence for technical investigation and contract discussions.

### Claims we must not make

- “We prove the provider changed its model weights.”
- “We always identify the exact model or version.”
- “We detect the exact quantisation bit-width from any endpoint.”
- “We have zero false positives.”
- “We achieve 99% accuracy” before a sufficiently sized, documented evaluation.
- “The provider acted maliciously.”
- “We support every inference provider” before compatibility is tested.

---

## 20. Final recommendation

**Proceed with ServeProof on PS2. Do not broaden the product.**

The strongest version is not a dashboard with many metrics. It is a small, independent test instrument that can demonstrate four things:

1. The endpoint was stable during a measured baseline.
2. The service changed behind the same public endpoint.
3. ServeProof detected the change with a measurable probe cost and visible uncertainty.
4. The evidence generated by the monitor can be verified independently.

If the team cannot reliably detect a controlled hidden model or route swap, do not hide that failure behind UI work. Revisit the probe suite and detector first. If the sponsor's test environment makes the core black-box checks impossible, reassess the track only after confirming that constraint.

### The product's north star

> **Detect material changes in the inference service a buyer consumes, with a measured false-alarm rate and a verifiable record of the evidence.**

That is the product. Everything else is secondary.

---

## Appendix A — research references to retain

These references support the technical direction. They are not proof that ServeProof already achieves the reported results.

- **Stability Monitor — Behavioral Fingerprints for LLM Endpoint Stability and Identity (2026):** https://arxiv.org/abs/2603.19022  
  Research direction for black-box endpoint fingerprints, distribution comparison and sequential monitoring. Treat reported results as paper-specific.
- **LLMPrint, ACL 2026:** https://aclanthology.org/2026.acl-long.541/  
  Prompt-derived fingerprint research. It is a research baseline, not a complete operational monitor.
- **Arize Phoenix:** https://github.com/Arize-ai/phoenix
- **Langfuse:** https://github.com/langfuse/langfuse
- **W&B Weave:** https://wandb.ai/site/weave
- **Comet Opik:** https://github.com/comet-ml/opik
- **OpenTelemetry GenAI semantic conventions:** https://opentelemetry.io/docs/specs/semconv/gen-ai/

### Competition references from the research snapshot

- India AI Fest official hackathon page: https://www.indiaaifest.com/ai-hackathon
- Unstop listing: https://unstop.com/hackathons/crp-india-ai-fest-2027-ai-hackathon-internet-and-mobile-association-of-india-1814354

**Date caution:** the research snapshot recorded a conflict between the official event page's 20 January 2027 deadline and the Unstop listing's earlier 10 January 2027 deadline. Confirm the current deadline with organisers and use the earlier date as the internal cutoff until confirmed.

---

## Appendix B — decisions that are now locked

| Decision | Final choice |
|---|---|
| Track | PS2 — AI inference service monitoring |
| Product | ServeProof |
| Product type | Buyer-side inference service assurance |
| Initial protocol | OpenAI-compatible API |
| Core signals | Behaviour, task quality and capacity |
| Detection | Repeated baseline comparison + statistical and sequential evidence |
| Fault classes | Model/route swap, quality regression, capacity regression, serving/precision shift |
| Evidence | Canonical JSON + SHA-256 hash chain + Ed25519 signature |
| Local demo | Compact local endpoint behind a fault-injection proxy |
| Primary success criterion | Reliable detection with measured false alarms, delay and probe cost |
| Main limitation | Black-box observation cannot prove exact remote weights or bit-width |
| First build priority | Hidden-change detection, not dashboard polish |
| Benchmark policy | No fabricated metrics; report measured results only |

---

# Appendix C — Research Foundation, Methods and Product Contribution

## Why ServeProof follows this research

For **ServeProof (PS2)**, the primary research foundation is work on black-box behavioural fingerprinting and sequential monitoring of LLM endpoints. We use additional research on prompt-derived fingerprints and fingerprint evaluation to shape the probes and benchmark design.

The important distinction is that ServeProof is **not simply a reproduction of one paper**. We are building a buyer-side inference monitoring product that combines behavioural change detection with buyer-defined task-quality checks, serving-performance measurements, probe-budget controls and verifiable evidence.

## C.1 Primary research: Stability Monitor

**Paper:** [Behavioral Fingerprints for LLM Endpoint Stability and Identity](https://arxiv.org/abs/2603.19022)  
**Authors:** Jonah Leshin, Manish Shah, Ian Timmis and Daniel Kang.  
**Year:** 2026.  
**Status:** arXiv preprint.  
**System:** Stability Monitor.

### Problem addressed

An LLM endpoint can remain reachable and return successful responses while its effective behaviour changes. Possible causes include:

- Model weights, model family or model-version changes.
- Quantisation changes.
- Inference-engine or kernel changes.
- Routing, caching, batching or hardware changes.
- Sampling and decoding configuration changes.

Ordinary uptime checks do not detect these changes. Latency and throughput monitoring may detect some serving changes, but they do not establish whether the response behaviour has shifted.

### Methodology

1. **Fixed prompt set:** repeatedly send a carefully selected probe set to the endpoint under documented request settings.
2. **Behavioural fingerprint:** collect the resulting output samples and represent the observed output behaviour for each prompt.
3. **Distribution comparison:** use energy distance to compare baseline and current output distributions.
4. **Permutation testing:** estimate whether the observed difference is statistically distinguishable from normal variation.
5. **Sequential change detection:** aggregate evidence across probe cycles to identify persistent changes rather than alerting on every unusual response.

### What ServeProof takes from this work

- Fixed-probe black-box fingerprinting.
- Distribution-based comparison using energy distance.
- Permutation-based significance testing.
- Sequential evidence aggregation and change detection.

The paper reports an 800-inference-request fingerprinting setup. We will treat this as a research reference point, not assume that 800 requests are always necessary or affordable. ServeProof will evaluate a trade-off between probe count, detection performance, false alarms and detection delay.

**Boundary:** behavioural drift is evidence that the observed endpoint has changed. It is not cryptographic proof of exact remote weights, model identity, quantisation bit-width or the provider's internal cause.

## C.2 Fingerprint design: LLMPrint

**Paper:** [Fingerprinting LLMs via Prompt Injection](https://aclanthology.org/2026.acl-long.541/)  
**Authors:** Yuepeng Hu and colleagues.  
**Venue:** ACL 2026, Long Papers.  
**Implementation:** [ACL-LLMPrint repository](https://github.com/hifi-hyp/ACL-LLMPrint).

LLMPrint studies prompt-derived fingerprints that exploit model-specific token preferences. Rather than relying only on ordinary random or manually selected prompts, it explores optimised fingerprint prompts intended to remain useful across post-training and quantisation transformations.

The paper evaluates five base models and approximately 700 post-trained or quantised variants in its experimental setting.

### What ServeProof takes from this work

- Better-informed fingerprint probe design.
- An understanding of model-specific response patterns.
- Robustness tests across post-training and quantisation transformations.
- Awareness of the limits of black-box and gray-box fingerprinting.

**MVP boundary:** ServeProof will not implement the entire LLMPrint framework as a dependency in its first prototype. It is a research direction for improving the fingerprinting layer after a simpler baseline is working. Any code or method reused must be checked for access requirements and licence compatibility.

## C.3 Evaluation reference: SoK and LeaFBench

**Paper:** [SoK: Large Language Model Copyright Auditing via Fingerprinting](https://arxiv.org/abs/2508.19843)  
**Authors:** Shuo Shao, Yiming Li, Yu He, Hongwei Yao, Wenyuan Yang, Dacheng Tao and Zhan Qin.  
**Year:** 2025.  
**Benchmark:** [LeaFBench repository](https://github.com/shaoshuo-ss/LeaFBench).

This work provides a taxonomy and benchmark perspective for evaluating how fingerprints behave when models undergo post-development transformations. The research describes LeaFBench with seven foundation models, 149 model instances and 13 post-development transformations, including quantisation and system-prompt changes.

### What ServeProof takes from this work

The evaluation approach: test both the changes we intend to detect and the benign variations that could cause false alarms. Our experiments should include model or route swaps, quantisation or serving changes where controllable, prompt/configuration changes, and stable control windows.

We should not assume that every fingerprint remains reliable under every transformation. The purpose of the benchmark is to discover where the method works, where it fails and what confounders affect the result.

## C.4 Advanced research direction: ZeroPrint

**Paper:** [Reading Between the Lines: Towards Reliable Black-box LLM Fingerprinting via Zeroth-order Gradient Estimation](https://arxiv.org/abs/2510.06605)  
**Code:** [ZeroPrint repository](https://github.com/shaoshuo-ss/ZeroPrint).

This work explores black-box fingerprinting through semantics-preserving input perturbations and zeroth-order gradient estimation. It is a possible advanced direction for obtaining more informative fingerprints when direct access to model internals is unavailable.

**Decision:** ZeroPrint is not an MVP dependency. First implement and evaluate the Stability Monitor-style baseline. Explore ZeroPrint later only if it offers a measurable improvement in detection quality or query efficiency and its additional dependencies are justified.

## C.5 Statistical methods used in ServeProof

These methods are established statistical tools, not all separate LLM research papers.

| Method | Role in ServeProof |
|---|---|
| Energy distance | Compare baseline and current output distributions. |
| Permutation test | Assess whether an observed distribution shift is statistically significant. |
| CUSUM or another sequential detector | Accumulate evidence for persistent change over time. |
| Confidence intervals | Show uncertainty around measured detection and false-alarm rates. |
| Deterministic grading | Detect buyer-defined task-quality regressions using known answers, schemas or explicit rules. |
| Stable-window evaluation | Measure false alerts when the endpoint has not materially changed. |

A single unusual response or isolated p-value should not automatically trigger a provider-degradation alert. Thresholds and sequential behaviour must be calibrated using stable observations and then evaluated on separate trials or holdout prompts where feasible.

## C.6 How the research becomes the ServeProof product

**Product:** ServeProof — independent buyer-side AI inference service monitoring.

> A provider's endpoint can return HTTP 200 while silently becoming a materially different service. ServeProof probes the endpoint, detects observable changes and preserves evidence for the buyer.

### Product flow

1. **AI inference endpoint:** register an OpenAI-compatible endpoint and its buyer-defined service expectations.
2. **Probe engine:** run fixed and rotating prompts, task-quality canaries and streaming performance measurements.
3. **Behaviour analysis:** compare output fingerprints against a calibrated baseline.
4. **Quality analysis:** grade buyer-defined tasks with deterministic checks wherever possible.
5. **Capacity analysis:** measure TTFT, inter-token latency / TPOT, end-to-end latency, throughput, throttling and errors.
6. **Statistical change detection:** combine baseline comparisons, significance tests and sequential evidence.
7. **Signed evidence ledger:** record probe configuration, timestamps, redacted measurements and detector output using a SHA-256 hash chain and Ed25519 signatures; provide an offline verifier.

### Research-to-product mapping

| Research or technique | Contribution to ServeProof |
|---|---|
| Stability Monitor | Fixed-probe behavioural monitoring, distribution comparison and sequential change detection. |
| LLMPrint | Research direction for more informative and robust fingerprint probes. |
| LeaFBench / SoK | Transformation-aware evaluation and testing for fingerprint confounders. |
| Statistical change detection | Persistent behavioural-drift detection with calibrated false alarms. |
| ServeProof engineering contribution | Buyer-defined quality and capacity checks, probe-budget controls, contract configuration and signed evidence that can be independently verified. |

## C.7 What is and is not novel

Behavioural fingerprinting itself is not claimed as our invention. The cited research already explores black-box fingerprinting and model-change detection.

The proposed ServeProof contribution is the integration of:

1. Black-box behavioural monitoring from the buyer's side.
2. Buyer-defined task-quality canaries.
3. Inference capacity and performance monitoring.
4. Probe-cost-aware detection and explicit measurement of the query budget.
5. Tamper-evident evidence that the buyer can verify independently.

The product gap we are targeting is the operational workflow connecting these capabilities. This is a product and systems-engineering contribution, not a claim to have invented a new fingerprinting algorithm.

## C.8 Recommended study and implementation order

1. **Stability Monitor — highest priority.** Understand fixed-probe fingerprinting, energy distance, permutation testing and sequential change detection. Reproduce a small baseline experiment before building the full product. [Read the paper](https://arxiv.org/abs/2603.19022).
2. **LLMPrint.** Study prompt optimisation, token preferences and fingerprint robustness. [Read the paper](https://aclanthology.org/2026.acl-long.541/) · [Code](https://github.com/hifi-hyp/ACL-LLMPrint).
3. **LeaFBench.** Study transformation-aware fingerprint evaluation and confounders. [Read the paper](https://arxiv.org/abs/2508.19843) · [Code](https://github.com/shaoshuo-ss/LeaFBench).
4. **Implement the statistical baseline.** Build energy-distance comparison, permutation testing and CUSUM or another documented sequential detector. Evaluate using repeated stable windows and controlled fault injections.
5. **Build the ServeProof extensions.** Add deterministic quality canaries, capacity checks, probe-budget controls, signed evidence and the independent verifier.
6. **Explore ZeroPrint later.** Consider it only after the baseline has reproducible measurements.

### Research principle

Make Stability Monitor the core paper to understand and reproduce. Use LLMPrint to inform fingerprint quality and LeaFBench to shape robustness evaluation. ServeProof is the buyer-side product built on top of these research foundations. It must report what it can observe, quantify uncertainty and avoid claiming exact remote model identity without trusted attestation.
