# ServeProof — Product Definition & Hackathon Build Spec

> **Your inference endpoint can be online and still be a different service.**

| | |
|---|---|
| **Event** | India AI Fest 2027 |
| **Track** | PS2 — Verify What You Pay For: Open Monitor for AI Inference Services |
| **Decision date** | 1 January 2027 |
| **Team** | 2 engineers |
| **Status** | Finalised concept and scope. Implementation and performance claims are **not yet validated**. |

---

## Table of contents

1. [The 30-second version](#1-the-30-second-version)
2. [The problem](#2-the-problem)
3. [What ServeProof is, and is not](#3-what-serveproof-is-and-is-not)
4. [The four evidence pillars](#4-the-four-evidence-pillars)
5. [End-to-end workflow](#5-end-to-end-workflow)
6. [System architecture](#6-system-architecture)
7. [Detection design](#7-detection-design)
8. [Signed evidence ledger](#8-signed-evidence-ledger)
9. [Fault classes and honest claims](#9-fault-classes-and-honest-claims)
10. [How ServeProof wins against alternatives](#10-how-serveproof-wins-against-alternatives)
11. [Proposed enhancements](#11-proposed-enhancements)
12. [Scope: P0, P1, out of scope](#12-scope-p0-p1-out-of-scope)
13. [Security safeguards](#13-security-safeguards)
14. [Evaluation plan](#14-evaluation-plan)
15. [Dashboard](#15-dashboard)
16. [Five-minute demo](#16-five-minute-demo)
17. [Jury Q&A](#17-jury-qa)
18. [Team split and schedule](#18-team-split-and-schedule)
19. [Risks](#19-risks-and-mitigations)
20. [Pitch language and claims to avoid](#20-pitch-language)
21. [Final recommendation and locked decisions](#21-final-recommendation)
22. [Appendix A — Research foundation](#appendix-a--research-foundation)
23. [Appendix B — References](#appendix-b--references)

---

## 1. The 30-second version

ServeProof is an **independent, buyer-side monitor** for AI inference endpoints. It sends controlled probes, compares today's behaviour with a calibrated baseline, and records **tamper-evident evidence** of what changed.

```mermaid
flowchart LR
    P["Probe<br/>the endpoint"] --> C["Compare<br/>to baseline"]
    C --> D["Detect<br/>material change"]
    D --> E["Sign<br/>the evidence"]
    E --> V["Verify<br/>offline"]

    style P fill:#e8f1ff,stroke:#3b82f6
    style C fill:#e8f1ff,stroke:#3b82f6
    style D fill:#fff4e0,stroke:#f59e0b
    style E fill:#e9f9ee,stroke:#22c55e
    style V fill:#e9f9ee,stroke:#22c55e
```

> **North star:** Detect material changes in the inference service a buyer consumes, with a **measured** false-alarm rate and a **verifiable** record of the evidence.

**Product category:** Buyer-side inference service assurance and contract monitoring.

**Primary user:** An engineering, platform or procurement team that depends on a third-party inference API and needs to know whether the service they consume has materially changed.

**Initial customers**

| # | Customer | Why they care |
|---|---|---|
| 1 | AI application companies using external model APIs | A silent regression hits their product directly |
| 2 | Enterprises buying model API or capacity contracts | They need evidence for contract discussions |
| 3 | Inference resellers and managed AI infrastructure providers | They need to verify their own upstream suppliers |
| 4 | Teams with production workflows where quality or latency drops cost money | Measurable business impact |

---

## 2. The problem

An endpoint can return **HTTP 200** while the service behind it has materially changed. A status page stays green. The buyer's users notice first.

```mermaid
sequenceDiagram
    autonumber
    participant B as Buyer app
    participant E as Provider endpoint
    participant S as Provider backend

    Note over B,S: Day 1 - service as contracted
    B->>E: request
    E->>S: route to Model A (full precision)
    S-->>E: high-quality, fast answer
    E-->>B: 200 OK

    Note over B,S: Day 30 - silent change
    B->>E: same request
    E->>S: route to Model B / quantised / throttled
    S-->>E: different, weaker or slower answer
    E-->>B: 200 OK (looks identical to a health check)

    Note over B: Uptime check: PASS<br/>Status page: GREEN<br/>Buyer experience: WORSE
```

### What can change silently

```mermaid
mindmap
  root((Silent service change))
    Model
      Model or version swap
      Route to a cheaper model
    Quality
      Prompt or decoding change
      Task regression
    Capacity
      Higher latency
      Throttling and 429s
      More 5xx errors
      Lower throughput
    Serving stack
      Precision or quantisation change
      Inference engine or kernel change
      Batching or caching change
```

The buyer needs an **independent signal**, not just the provider's status page.

---

## 3. What ServeProof is, and is not

| ServeProof **is** | ServeProof **is not** |
|---|---|
| An external monitor for OpenAI-compatible endpoints | A general LLM observability or tracing platform |
| A recurring probe system with fixed and rotating prompts | A provider-side infrastructure agent |
| A task-quality checker using buyer-defined canaries | A model-weight scanner |
| A latency and capacity monitor (streaming and non-streaming) | Cryptographic proof that a provider ran a particular checkpoint |
| A statistical change detector that accounts for normal variation | A universal detector of exact model, version or bit-width |
| An evidence recorder whose edits are detectable | A load-testing tool that stresses production without limits |
| A tool that reports confidence and limitations | A replacement for SLAs, audits or hardware attestation |

**Boundary:** ServeProof measures what a buyer can *observe*. It never claims access to hidden weights or provider infrastructure.

---

## 4. The four evidence pillars

One signal can be fooled. Four independent signals are much harder to explain away.

```mermaid
flowchart TB
    EP(("Endpoint<br/>under test"))
    EP --> B["1. Behavioural fingerprint<br/>Did the response distribution shift?"]
    EP --> Q["2. Task-quality canaries<br/>Can it still do my tasks?"]
    EP --> C["3. Capacity and latency<br/>Is it as fast and available?"]
    B --> L["4. Signed evidence ledger<br/>Can I prove what we saw?"]
    Q --> L
    C --> L

    style B fill:#e8f1ff,stroke:#3b82f6
    style Q fill:#fff4e0,stroke:#f59e0b
    style C fill:#fde8e8,stroke:#ef4444
    style L fill:#e9f9ee,stroke:#22c55e
```

| Pillar | Question it answers | What is measured | Grading approach |
|---|---|---|---|
| **1. Behavioural fingerprint** | Did the *way it answers* change? | Normalised text and structure, output length, token usage, JSON/schema conformance, optional embeddings, logprobs if exposed, model-reported metadata (treated as an untrusted hint) | Energy distance + permutation test + sequential aggregation |
| **2. Task-quality canaries** | Did the *quality on my tasks* change? | JSON validity, entity extraction, deterministic arithmetic, tool-call structure, domain reference answers | **Deterministic graders first.** LLM judge only for open-ended tasks, labelled "evaluator estimate" |
| **3. Capacity and latency** | Did the *serving performance* change? | TTFT, ITL/TPOT, end-to-end latency, tokens per second, success and error rate, timeouts, 429/5xx, throughput at bounded concurrency | Compare like with like: same request-size bucket, same concurrency. Report p50 and p95; p99 only with enough samples |
| **4. Signed evidence ledger** | Can I *prove* what was observed? | Canonical events, SHA-256 hash chain, Ed25519 signature | Offline verifier CLI |

**Why behaviour and quality are separate:** behavioural change does not always mean worse quality, and quality can fall without an obvious fingerprint shift. Reporting both prevents false reassurance and false alarms.

### Example: what each pillar would catch

| Injected change | Behaviour | Quality | Capacity | Uptime check |
|---|:---:|:---:|:---:|:---:|
| Swap to a similar-quality different model | Detects | May stay flat | Flat | Misses |
| Weaker model or worse system prompt | Detects | **Detects** | Flat | Misses |
| Added delay or throttling | Flat | Flat | **Detects** | Misses (HTTP 200) |
| Precision or serving-stack change | May detect | May detect | May detect | Misses |

*(Expected behaviour to be confirmed by the benchmark, not measured results.)*

---

## 5. End-to-end workflow

```mermaid
flowchart TD
    A["1. Register endpoint<br/>base URL, model route, secret, safe probe settings"]
    B["2. Define service contract<br/>quality, latency bounds, cadence, budget, sensitivity"]
    C["3. Calibrate baseline<br/>repeated probes, estimate normal variation"]
    D["4. Monitor continuously<br/>fingerprint, quality and capacity probes within budget"]
    E["5. Compare against baseline<br/>statistical tests + sequential evidence"]
    F{"Material shift?"}
    G["6. Classify the event<br/>behavioural, quality, capacity or unknown drift"]
    H["7. Review evidence<br/>probes, baseline comparison, cost, uncertainty"]
    I["8. Export and verify<br/>signed bundle, offline CLI"]

    A --> B --> C --> D --> E --> F
    F -- no --> D
    F -- yes --> G --> H --> I

    style F fill:#fff4e0,stroke:#f59e0b
    style I fill:#e9f9ee,stroke:#22c55e
```

### Example alert (what the user sees)

> **Possible behavioural change detected**
>
> | Field | Value |
> |---|---|
> | Endpoint | `production-inference` |
> | Signal | Response distribution differs from baseline |
> | Supporting evidence | 3 consecutive monitoring windows |
> | Quality canaries | No material regression detected |
> | Capacity | Within configured bounds |
> | Confidence | Elevated statistical evidence |
> | Interpretation | A material behavioural shift was observed. The monitor cannot identify the exact hidden cause from black-box output alone. |

This is deliberately preferred over falsely claiming "the provider swapped to model X".

---

## 6. System architecture

```mermaid
flowchart LR
    subgraph CFG["Configuration"]
        A["Buyer configures<br/>endpoint and contract"]
    end

    subgraph PROBE["Probing"]
        B["Probe scheduler"]
        R["Probe registry<br/>fixed, rotating, canaries"]
        C["OpenAI-compatible<br/>adapter"]
    end

    D[("Inference<br/>endpoint")]

    subgraph ANALYSE["Analysis"]
        E["Response and SSE capture"]
        F["Feature extraction"]
        G["Behavioural detector"]
        H["Quality canary evaluator"]
        I["Capacity evaluator"]
        J["Evidence aggregator"]
    end

    subgraph EVID["Evidence"]
        K[("Alert and event store")]
        L["Hash-chain ledger"]
        M["Signed evidence bundle"]
        O["Offline verifier CLI"]
    end

    N["Dashboard and report"]

    A --> B
    R --> B
    B --> C --> D --> E --> F
    F --> G
    F --> H
    F --> I
    G --> J
    H --> J
    I --> J
    J --> K
    K --> L --> M --> O
    K --> N
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| Scheduler | Cadence, budgets, retries, concurrency, endpoint health |
| Provider adapter | Authentication, request construction, streaming, response normalisation |
| Probe registry | Versioned fixed probes, rotating probes, task canaries |
| Capture layer | Raw timing and response metadata, with redaction |
| Feature extractor | Behavioural, quality and performance features |
| Detector | Baseline comparison, statistical tests, sequential evidence |
| Event store | Endpoint, contract, baseline, probe and alert records |
| Evidence ledger | Canonical event encoding, hash chain, signature |
| Verifier CLI | Offline integrity and signature verification |
| Dashboard | Endpoint setup, baseline, alert detail, evidence export |

### Suggested stack

| Layer | Choice |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind, shadcn/ui |
| API | FastAPI |
| Probe workers | Python async, HTTPX, explicit SSE parsing |
| Statistics | NumPy, SciPy |
| Persistence | SQLite first; PostgreSQL only if deployment requires |
| Evidence | Canonical JSON, SHA-256, Ed25519 |
| Local inference | llama.cpp or Ollama (OpenAI-compatible API) |
| Packaging | Docker Compose |
| Tests | pytest (backend and statistics), Playwright (end-to-end) |

> Do not add Redis, Kubernetes or a worker fleet unless measured load requires them. They are not needed to prove the core idea.

### Data model

```mermaid
erDiagram
    ENDPOINT ||--o{ CONTRACT : has
    ENDPOINT ||--o{ BASELINE : calibrated_by
    PROBESUITE ||--o{ BASELINE : used_in
    ENDPOINT ||--o{ PROBERUN : receives
    PROBESUITE ||--o{ PROBERUN : defines
    PROBERUN }o--o{ DETECTIONWINDOW : grouped_into
    BASELINE ||--o{ DETECTIONWINDOW : compared_against
    DETECTIONWINDOW ||--o{ ALERT : may_raise
    ALERT ||--o{ LEDGEREVENT : recorded_as
    PROBERUN ||--o{ LEDGEREVENT : recorded_as

    ENDPOINT {
        string base_url
        string model_route_label
        string auth_reference
        string adapter_type
        string status
    }
    CONTRACT {
        string cadence
        string budget
        string quality_thresholds
        string latency_bounds
        string alert_policy
    }
    PROBESUITE {
        string version
        string prompts_and_canaries
        string grading_rules
    }
    BASELINE {
        string calibration_window
        string statistics
    }
    PROBERUN {
        string timing
        string response_hash
        string redacted_output
        string status
    }
    DETECTIONWINDOW {
        string statistics
        string threshold
        string detector_version
    }
    ALERT {
        string category
        string severity
        string confidence
        string explanation
    }
    LEDGEREVENT {
        string canonical_payload
        string prev_hash
        string current_hash
        string signature_meta
    }
```

---

## 7. Detection design

### 7.1 Behavioural detection pipeline

```mermaid
flowchart LR
    S1["Baseline samples<br/>repeated probes"] --> N["Normalise responses"]
    S2["Current samples<br/>latest window"] --> N
    N --> X["Extract robust<br/>features"]
    X --> ED["Energy distance<br/>baseline vs current"]
    ED --> PT["Permutation test<br/>is this unusual under baseline?"]
    PT --> SQ["Sequential aggregation<br/>CUSUM or documented alternative"]
    SQ --> OUT{"Threshold<br/>crossed?"}
    OUT -- no --> W["healthy or watch"]
    OUT -- yes --> A["alert"]

    style PT fill:#fff4e0,stroke:#f59e0b
    style SQ fill:#fff4e0,stroke:#f59e0b
    style A fill:#fde8e8,stroke:#ef4444
```

**Rules**

- Never alert on a single p-value. Repeated testing, sample size, multiple probes and endpoint randomness all change false-positive behaviour.
- The alert policy must be **calibrated on stable periods** and checked on **holdout prompts**.
- Keep a **stable control probe** to separate monitor-side or environment-side changes from provider changes.
- A baseline is not permanent. Provide a deliberate **re-baseline workflow with an audit record**.

### 7.2 Why sequential evidence beats single comparisons

```mermaid
xychart-beta
    title "Illustration only: accumulated evidence over monitoring windows (not measured data)"
    x-axis "Monitoring window" [1, 2, 3, 4, 5, 6, 7, 8]
    y-axis "Accumulated evidence" 0 --> 10
    line [0.5, 0.8, 0.4, 0.7, 2.5, 5, 7.5, 9.5]
```

Isolated noise in windows 1–4 does not trigger an alert. Persistent change after the shift accumulates evidence until it crosses the calibrated threshold.

### 7.3 Quality scoring

Use deterministic checks first:

| Check type | Example |
|---|---|
| Parse and schema | Valid JSON matching a schema |
| Extraction | Exact or set-based entity match |
| Numeric | Answer within tolerance |
| Format | Required fields and structure present |
| Tool use | Tool-call structure and arguments valid |
| Reference | Domain-specific known-answer check |

Report the **overall score and each canary's failure**. Averages can hide a critical regression.

### 7.4 Capacity scoring

- Compare like with like: same request-size buckets and concurrency.
- Track TTFT separately from generation speed and total time.
- Separate **cold-start** from **steady-state** observations.
- p50 and p95 always; p99 only when sample counts justify it.

### 7.5 Alert state machine

```mermaid
stateDiagram-v2
    [*] --> insufficient_data
    insufficient_data --> healthy: baseline ready and enough valid probes
    healthy --> watch: weak or early signal
    watch --> healthy: signal fades
    watch --> alert: evidence crosses calibrated threshold
    alert --> unknown_drift: shift is material but cause not identifiable
    alert --> healthy: re-baseline with audit record
    unknown_drift --> healthy: re-baseline with audit record
    healthy --> monitor_error: monitor cannot complete or validate probe
    watch --> monitor_error: monitor cannot complete or validate probe
    monitor_error --> healthy: monitor recovers
```

| State | Meaning |
|---|---|
| `healthy` | No material change in the current evidence window |
| `watch` | Early or weak signal; keep sampling |
| `alert` | Evidence crossed the calibrated threshold |
| `unknown_drift` | Material shift exists; cause not identifiable |
| `insufficient_data` | Not enough valid observations to decide |
| `monitor_error` | The **monitor** failed, not necessarily the provider |

> A missing probe is not evidence that the provider changed. Endpoint failure and monitor failure are always reported separately.

---

## 8. Signed evidence ledger

Every probe event is serialised canonically and chained to the previous event. The exported bundle is signed with Ed25519.

```mermaid
flowchart LR
    G["Genesis<br/>prev_hash = 0"] --> E1
    subgraph E1["Event 1"]
        P1["canonical payload"]
        H1["hash1 = SHA256(prev + payload)"]
    end
    E1 --> E2
    subgraph E2["Event 2"]
        P2["canonical payload"]
        H2["hash2 = SHA256(hash1 + payload)"]
    end
    E2 --> E3
    subgraph E3["Event N"]
        P3["canonical payload"]
        H3["hashN = SHA256(hashN-1 + payload)"]
    end
    E3 --> SIG["Ed25519 signature<br/>over final hash and metadata"]
    SIG --> BUNDLE[("Evidence bundle<br/>+ public key and key ID")]
    BUNDLE --> VER["Offline verifier CLI"]
    VER --> OK["PASS: untouched"]
    VER --> BAD["FAIL: any edit, gap or bad signature"]

    style OK fill:#e9f9ee,stroke:#22c55e
    style BAD fill:#fde8e8,stroke:#ef4444
```

### What the bundle contains

| Item | Notes |
|---|---|
| Endpoint identifier and non-secret config | Never API keys |
| Probe-suite, contract and monitor versions | Exact versions for reproducibility |
| Timestamp and privacy-safe request reference | No raw production prompts by default |
| Response hash and selected redacted observations | Enough to reproduce the decision |
| Latency, token and error fields | Including failed probes and retries |
| Detector output, threshold, evidence window | Decision is reproducible |
| Alert category, confidence, explanation | Includes what cannot be concluded |
| Hash-chain and signature material, key ID, public key | Everything needed to verify offline |

### Trust boundary

| The signature **proves** | The signature does **not** prove |
|---|---|
| The bundle was not modified after signing, under this key | That the provider's internal state was truthful |
| The hash chain is internally consistent | That the endpoint ran a particular model |
| Events are not missing or reordered | That the timestamps came from a trusted time authority *(see enhancement E2)* |

### Evidence rules

- Never store provider API keys in the browser or exports.
- Use synthetic or buyer-approved probe inputs; redact secrets and personal data before persistence.
- Include exact detector and probe-suite versions in every report.
- Record failed probes and retries. Never silently discard them.
- Include the signing-key ID and public-key material.

---

## 9. Fault classes and honest claims

The test harness introduces known changes **behind a stable endpoint URL**. The monitor never receives the ground truth.

```mermaid
flowchart LR
    M["ServeProof monitor"] -->|"stable public URL"| PX["Fault-injection proxy"]
    PX -->|normal| BA["Backend A<br/>baseline model"]
    PX -.->|"swap / prompt change /<br/>delay / precision change"| BB["Backend B<br/>changed service"]
    GT[("Ground-truth<br/>event log")]
    PX --> GT
    GT -. "kept separate, only used<br/>for scoring afterwards" .-> EV["Evaluation scorer"]
    M --> RES[("Monitor alerts")]
    RES --> EV

    style GT fill:#fff4e0,stroke:#f59e0b
    style EV fill:#e9f9ee,stroke:#22c55e
```

| Fault class | How we inject it | Expected observable evidence | What ServeProof may claim |
|---|---|---|---|
| **Model or route swap** | Switch backend model, keep public endpoint | Response-distribution shift, possibly metadata | Behavioural change detected; model swap is a likely cause **only when evidence supports it** |
| **Quality regression** | Weaker system prompt or weaker model route | Canary score falls, format or task failures rise | Task-quality regression detected |
| **Capacity regression** | Controlled delay, reduced concurrency, injected 429/5xx, queueing | TTFT, TPOT, p95, throughput or error rate change | Serving-capacity or latency regression detected |
| **Precision or serving-stack shift** | Switch a local model between supported precisions or serving configs | Behavioural and/or performance signature change | Shift *consistent with* a serving or precision change. Exact precision is **not** proven |

> Do not make exact-cause claims when several causes produce the same observation. `unknown_drift` is a valid, safer result than a confident but unsupported diagnosis.

---

## 10. How ServeProof wins against alternatives

### 10.1 The gap in the market

```mermaid
quadrantChart
    title Qualitative positioning (judgement, not measured data)
    x-axis "Needs your app or provider instrumentation" --> "Independent buyer-side view"
    y-axis "Narrow signal" --> "Behaviour + quality + capacity + evidence"
    quadrant-1 "Target space"
    quadrant-2 "Deep but app-bound"
    quadrant-3 "Basic checks"
    quadrant-4 "Independent but shallow"
    "Provider status page": [0.15, 0.15]
    "Uptime or ping monitor": [0.75, 0.2]
    "Tracing and eval platforms": [0.25, 0.7]
    "Manual spot checks": [0.7, 0.35]
    "ServeProof": [0.88, 0.88]
```

### 10.2 Capability comparison

> **How to read this:** the competitor columns describe each category's *typical design centre*, based on general knowledge of how these tools are positioned. Many of them are extensible and may cover parts of this with custom work. **Verify against current product docs before presenting.** The ServeProof column is the **target** for the prototype, to be validated by the benchmark.

Legend: ✅ core design goal · ◐ partial or needs custom setup · ❌ not the design goal

| Capability | Provider status page | Uptime / ping monitor | Tracing and eval platforms (Phoenix, Langfuse, Weave, Opik) | Manual spot checks | **ServeProof (target)** |
|---|:---:|:---:|:---:|:---:|:---:|
| Independent of the provider | ❌ | ✅ | ◐ (observes your app's traffic) | ✅ | ✅ |
| Works without instrumenting your app | ✅ | ✅ | ❌ | ✅ | ✅ |
| Recurring, scheduled probing | ◐ | ✅ | ◐ | ❌ | ✅ |
| Detects silent model or route change | ❌ | ❌ | ◐ | ◐ | ✅ |
| Buyer-defined task-quality canaries | ❌ | ❌ | ✅ (evaluations) | ◐ | ✅ |
| TTFT / TPOT / p95 capacity view | ❌ | ◐ | ◐ | ❌ | ✅ |
| Baseline with false-alarm-aware statistics | ❌ | ❌ | ◐ | ❌ | ✅ |
| Separates monitor failure from provider failure | ❌ | ❌ | ❌ | ❌ | ✅ |
| Probe cost shown on every alert | ❌ | ❌ | ◐ | ❌ | ✅ |
| Tamper-evident, offline-verifiable evidence | ❌ | ❌ | ❌ | ❌ | ✅ |
| Honest "unknown drift" outcome | ❌ | ❌ | ❌ | ❌ | ✅ |

### 10.3 Where each alternative is the right tool

| Alternative | Use it for | Why it is *complementary*, not a rival |
|---|---|---|
| Phoenix / Langfuse / Weave / Opik | Understanding what happened **inside your application** | ServeProof checks the **upstream service contract** from outside, without touching your app |
| Uptime monitors | "Is it reachable?" | ServeProof answers "Is it still the *same service*?" |
| Provider SLA and status page | Provider's own reporting | ServeProof gives the buyer an independent record |

### 10.4 Our six differentiators

```mermaid
flowchart TB
    D((ServeProof<br/>differentiators))
    D --> A1["1. Buyer-controlled probes<br/>you choose what matters"]
    D --> A2["2. Three evidence dimensions<br/>behaviour, quality, capacity"]
    D --> A3["3. False-alarm-aware detection<br/>repeated and sequential evidence"]
    D --> A4["4. Visible probe economics<br/>request and token cost per alert"]
    D --> A5["5. Tamper-evident evidence<br/>checked outside the dashboard"]
    D --> A6["6. Honest uncertainty<br/>unknown drift stays unknown"]
```

### 10.5 What could become the long-term moat

A framework name, a statistical test or a dashboard is **not** a moat. These are:

- A growing, **labelled corpus** of endpoint behaviour under known service changes.
- **Calibrated probe suites** for different model families and customer tasks.
- **Per-endpoint normal-variance profiles** and probe-budget optimisation.
- A **trusted evidence format** integrated into procurement and incident workflows.

### 10.6 What is and is not novel

| Claimed as novel | Not claimed |
|---|---|
| The **integration**: buyer-side black-box behavioural monitoring + buyer-defined quality canaries + capacity monitoring + probe-cost-aware detection + independently verifiable evidence | Behavioural fingerprinting itself (prior research exists, see Appendix A) |
| The operational workflow connecting those capabilities | A new fingerprinting algorithm |

This is a **product and systems-engineering contribution**, and we say so openly.

---

## 11. Proposed enhancements

> These are **suggestions added in this revision**. They are not part of the locked P0 scope. Each is sized so the team can decide quickly. Nothing here changes the rule that unmeasured results must never be presented as measured.

### 11.1 Enhancement overview

```mermaid
flowchart LR
    CORE["Locked P0 core<br/>behaviour + quality + capacity + evidence"]
    CORE --> E1["E1 Token-billing audit"]
    CORE --> E2["E2 Trusted time anchoring"]
    CORE --> E3["E3 Contract as code"]
    CORE --> E4["E4 Multi-vantage probing"]
    CORE --> E5["E5 Time-of-day aware baselines"]
    CORE --> E6["E6 Probe camouflage"]
    CORE --> E7["E7 Value-for-money score"]
    CORE --> E8["E8 Open fault-trace dataset"]

    style CORE fill:#e8f1ff,stroke:#3b82f6
    style E1 fill:#e9f9ee,stroke:#22c55e
    style E2 fill:#e9f9ee,stroke:#22c55e
    style E3 fill:#e9f9ee,stroke:#22c55e
```

| ID | Enhancement | What it adds | Why it helps the pitch | Effort | Suggested tier |
|---|---|---|---|---|---|
| **E1** | **Token-billing audit** | Tokenise prompt and response locally and compare with the provider's reported `usage` field | Directly answers **"Verify What You Pay For"**: catches over-counting of billed tokens. Low effort, high relevance to the track name | Low | **Strongly consider for P0/P1** |
| **E2** | **Trusted time anchoring** | Periodically publish the ledger head hash to an external timestamp service (for example an RFC 3161 time-stamp authority) or a public log | Closes the stated gap that signatures do not prove trusted time | Medium | P1 |
| **E3** | **Contract as code** | Service contract defined in a versioned YAML file (thresholds, cadence, budget) that can live in Git and be reviewed | Makes the "service contract" concrete, auditable and CI-friendly | Low | P1 |
| **E4** | **Multi-vantage probing** | Probe from two locations or networks and compare | Separates "the provider changed" from "my network changed" | Medium | P1 / later |
| **E5** | **Time-of-day aware baselines** | Model normal daily load patterns so peak-hour latency is not flagged as a regression | Reduces false alarms on capacity signals | Medium | P1 |
| **E6** | **Probe camouflage** | Randomise harmless input values and vary phrasing so probes are harder to recognise | Addresses the "can a provider game your probes?" question | Low–Medium | P1 |
| **E7** | **Value-for-money score** | Combine canary quality, latency and price into one per-endpoint score | Gives procurement teams a single comparable number (clearly labelled as a derived estimate) | Medium | Later |
| **E8** | **Open fault-trace dataset** | Publish raw, labelled traces from the fault-injection runs | Starts the moat (labelled corpus) and supports reproducibility | Low | After benchmark |

### 11.2 Highlight: E1 token-billing audit

```mermaid
sequenceDiagram
    participant M as ServeProof
    participant E as Endpoint
    participant T as Local tokenizer

    M->>E: probe request
    E-->>M: response + usage.total_tokens (reported)
    M->>T: tokenise prompt and response locally
    T-->>M: independent token count
    M->>M: compare reported vs independent
    Note over M: Persistent gap beyond tolerance<br/>becomes a billing-discrepancy finding
```

**Caveat to state openly:** tokenisers differ by model and provider, so a small gap is normal. The detector should flag *persistent, unexplained* deviation beyond a calibrated tolerance, and the report should say the local tokeniser may not match the provider's exactly.

### 11.3 Highlight: re-baseline with provenance

Because baselines can go stale, every re-baseline is recorded as a ledger event (who, when, reason, old vs new baseline summary). This lets a reviewer see that the monitor was not quietly reset to hide a change.

---

## 12. Scope: P0, P1, out of scope

```mermaid
flowchart TB
    subgraph P0["P0 - required for a credible prototype"]
        a1["OpenAI-compatible adapter"]
        a2["Streaming capture: TTFT and token timing"]
        a3["Baseline calibration"]
        a4["Behavioural comparison"]
        a5["Quality canaries"]
        a6["Capacity monitoring"]
        a7["Fault-injection harness"]
        a8["Classified change alerts"]
        a9["Evidence ledger + verifier CLI"]
        a10["Minimal dashboard"]
        a11["Reproducible evaluation"]
    end
    subgraph P1["P1 - only if P0 is stable"]
        b1["Rotating private canaries"]
        b2["Multiple endpoint profiles"]
        b3["Second provider adapter"]
        b4["Probe-budget optimisation"]
        b5["HTML report export"]
        b6["Alert webhook"]
        b7["Enhancements E1 to E6"]
    end
    subgraph OUT["Out of scope"]
        c1["Training a new model"]
        c2["General LLM observability platform"]
        c3["Every inference provider"]
        c4["Proving exact weights or bit-width"]
        c5["Automatic production actions"]
        c6["High-volume stress testing"]
        c7["Multi-tenant billing, RBAC, full SaaS"]
    end
    P0 --> P1 --> OUT

    style P0 fill:#e9f9ee,stroke:#22c55e
    style P1 fill:#fff4e0,stroke:#f59e0b
    style OUT fill:#f3f4f6,stroke:#9ca3af
```

### P0 acceptance table

| Capability | Required behaviour | Acceptance evidence |
|---|---|---|
| OpenAI-compatible adapter | Send chat-completion requests to a configured endpoint | Unit tests and a working local endpoint |
| Streaming capture | Parse SSE; record TTFT, token timing, completion | Recorded streaming trace with timing fields |
| Baseline calibration | Repeat fixed probes; save baseline distributions | Baseline report with sample count |
| Behavioural comparison | Compare current vs baseline with a statistical distance/test | Reproducible shift detection on controlled data |
| Quality canaries | Run deterministic checks and score | Per-canary pass/fail and aggregate score |
| Capacity monitoring | Measure latency, throughput, errors under bounded load | Before/after measurements |
| Fault-injection harness | Change service behind a stable URL | Ground-truth log kept separate from monitor |
| Change alerts | Classified alert with evidence and uncertainty | Alert timeline and detection delay |
| Evidence ledger | Hash-chain events and sign an export | CLI verifies untouched bundle and rejects a modified one |
| Minimal dashboard | Configure, view baseline, events, export evidence | Complete demo with no fabricated data |
| Reproducible evaluation | Run stable and fault-injected scenarios | Raw result files and benchmark summary |

> **Build the evidence engine before polishing the dashboard.** A small, reproducible detector beats a large UI with unverified metrics.

---

## 13. Security safeguards

ServeProof accepts user-supplied endpoint URLs, so URL validation is a core requirement.

```mermaid
flowchart TD
    U["User-supplied endpoint URL"] --> V1{"Scheme and host valid?"}
    V1 -- no --> X1["Reject"]
    V1 -- yes --> V2["Resolve DNS"]
    V2 --> V3{"Private, loopback, link-local<br/>or metadata IP?"}
    V3 -- "yes (hosted mode)" --> X2["Block"]
    V3 -- no --> V4["Connect with timeout,<br/>size limit, redirects off"]
    V4 --> V5{"Redirect?"}
    V5 -- "yes" --> V3
    V5 -- no --> OK["Probe allowed within budget"]

    style X1 fill:#fde8e8,stroke:#ef4444
    style X2 fill:#fde8e8,stroke:#ef4444
    style OK fill:#e9f9ee,stroke:#22c55e
```

| # | Safeguard |
|---|---|
| 1 | Block private, loopback, link-local and cloud-metadata ranges for hosted deployments |
| 2 | Validate DNS results; re-check destinations after redirects (DNS-rebinding and redirect abuse) |
| 3 | Disable redirects by default, or validate every redirect target |
| 4 | Keep credentials server-side and redact them from logs |
| 5 | Request timeouts, response-size limits, bounded retries |
| 6 | Unique probe IDs or idempotency to avoid duplicate events |
| 7 | Per-endpoint request, concurrency and token budgets |
| 8 | Production load probes are opt-in and conservative |
| 9 | Retention controls and a delete path for stored response content |
| 10 | Monitor errors are separated from endpoint errors |

Localhost endpoints are allowed only through an explicit **development-only mode**. That bypass must never ship in a public deployment.

---

## 14. Evaluation plan

The evaluation must be reproducible. The harness knows the injected fault; the monitor does not.

```mermaid
flowchart LR
    S["Scenario runner"] --> F["Fault-injection proxy"]
    F --> L["Local compact model<br/>OpenAI-compatible"]
    M["ServeProof monitor"] --> F
    S --> GT[("Ground truth log")]
    M --> AL[("Alert log")]
    GT --> SC["Scorer"]
    AL --> SC
    SC --> MET["Recall, false-positive rate,<br/>precision, delay, probe cost"]
    SC --> RAW[("Raw result files")]
```

### Environment

- One local OpenAI-compatible endpoint with a compact model.
- One fault-injection proxy that preserves the public URL.
- A versioned probe suite of roughly 30–50 prompts.
- Repeated baseline observations and stable control windows.
- Separate development and holdout probe sets where feasible.
- The RTX 3050 6 GB and MacBook M4 are sufficient for a controlled prototype. Cloud compute is optional.

### Scenarios

| # | Scenario |
|---|---|
| 1 | Stable endpoint over repeated windows (false-alarm measurement) |
| 2 | Model or route swap |
| 3 | Quality regression |
| 4 | Latency and throttling regression |
| 5 | Controlled serving or precision change |

Run **multiple independent trials** per fault. One successful demo is not a benchmark.

### Required metrics

| Metric | Definition |
|---|---|
| Detection recall | Fraction of injected events that produce an alert within the evaluation window |
| False-positive rate | Fraction of stable windows incorrectly alerted |
| Precision | Fraction of alerts that correspond to injected events |
| Detection delay | Time from injection to first valid alert |
| Probe cost | Requests and tokens used before detection |
| Quality impact | Change in canary score from baseline |
| Capacity impact | Change in TTFT, TPOT, p50/p95, throughput, error rate |
| Evidence integrity | Verifier accepts originals and rejects modified bundles |
| Monitor overhead | Probe traffic and resources added by monitoring |

Report **denominators and confidence intervals**. Do not claim a low false-positive rate from a handful of stable windows. Do not publish a headline accuracy number without protocol and sample counts.

### Methods compared

| Method | What it represents |
|---|---|
| Uptime-only | Endpoint status and HTTP success |
| Single-probe comparison | One prompt or response compared with baseline |
| Quality-only | Canaries without behavioural or capacity monitoring |
| **ServeProof** | Combined behavioural, quality, capacity and sequential evidence |

**Key experiment:** does the combined approach catch more relevant changes, or catch them sooner, at a manageable probe cost, without unacceptable false alarms?

### Result table — leave blank until measured

| Method | Recall | False-positive rate | Median detection delay | p95 detection delay | Probes per detection |
|---|---:|---:|---:|---:|---:|
| Uptime-only | TBD | TBD | TBD | TBD | TBD |
| Single-probe comparison | TBD | TBD | TBD | TBD | TBD |
| Quality-only | TBD | TBD | TBD | TBD | TBD |
| ServeProof | TBD | TBD | TBD | TBD | TBD |

> **Do not fill these cells with targets or simulated numbers.** Publish measured results only after running the experiment.

---

## 15. Dashboard

Only four views. No fake live metrics; fixture data must be clearly labelled as demo mode.

```mermaid
flowchart LR
    A["A. Endpoints<br/>status, last probe, alert state, budget"]
    B["B. Endpoint detail<br/>baseline, drift trend, canary score,<br/>TTFT and percentiles, errors, history"]
    C["C. Alert detail<br/>what changed, when, evidence windows,<br/>baseline vs current, cost, limits"]
    D["D. Evidence export<br/>download bundle, key ID,<br/>local verify, pass/fail"]
    A --> B --> C --> D
```

| View | Must show |
|---|---|
| **A. Endpoints** | Name and status, last successful probe, current alert state, contract profile and probe budget |
| **B. Endpoint detail** | Baseline summary, behavioural drift trend, quality canary score, TTFT and latency percentiles, error and throttling rate, recent probe history |
| **C. Alert detail** | What changed, when first observed, evidence windows and sample counts, baseline vs current, confidence and alternative explanations, probe and token cost, **what the monitor cannot conclude** |
| **D. Evidence export** | Download signed bundle, signing-key ID, local verification, pass/fail integrity result |

---

## 16. Five-minute demo

One story: **the endpoint is still online, but the service has materially changed.**

```mermaid
gantt
    title Five-minute demo timeline
    dateFormat mm:ss
    axisFormat %M:%S
    section Story
    Define the contract            :a1, 00:00, 45s
    Establish baseline             :a2, after a1, 45s
    Hidden change and alert        :a3, after a2, 60s
    Quality or capacity regression :a4, after a3, 45s
    Verify evidence and tamper test:a5, after a4, 60s
    State the limitation           :a6, after a5, 45s
```

| Time | Segment | What to show |
|---|---|---|
| 0:00–0:45 | Define the contract | Endpoint, expected quality, latency threshold, probe budget |
| 0:45–1:30 | Establish baseline | Repeated real probes against the local endpoint, measured timing |
| 1:30–2:30 | **Hidden change** | Fault harness swaps backend behind the same URL; ground truth hidden from the monitor; show alert and detection delay |
| 2:30–3:15 | Quality or capacity regression | Prompt/route regression or latency/throttling; show the matching canary or capacity alert |
| 3:15–4:15 | **Verify evidence** | Export signed bundle, run verifier CLI (PASS), modify a copy of one event, run again (FAIL) |
| 4:15–5:00 | State the limitation | Observable changes only; no proof of exact weights or bit-width without attestation |

**Reliability:** run the full demo locally in Docker as the primary live demo. Keep a recorded fallback.

---

## 17. Jury Q&A

| Question | Answer |
|---|---|
| **How do you know the model changed?** | We do not inspect hidden weights. We observe a statistically significant change in response behaviour across repeated probes. That is evidence of behavioural change, not cryptographic proof of a checkpoint. |
| **How do you separate a change from normal randomness?** | We estimate normal variation from repeated baseline samples, use many prompts, compare distributions rather than single outputs, and aggregate evidence sequentially. The false-positive rate is measured on stable windows. |
| **Can a provider recognise and game your probes?** | Yes. Rotating private canaries and randomised harmless values raise the cost of evasion but do not remove it. Stronger assurance needs provider attestation or another independent trust mechanism. |
| **Can you detect quantisation?** | A precision change may cause behavioural or performance shifts. From black-box output alone we cannot guarantee the exact bit-width. We report a shift consistent with a serving or precision change. |
| **Why not Phoenix or Langfuse?** | They are valuable for tracing and evaluating instrumented applications. ServeProof is an independent, recurring check of the upstream endpoint from the buyer's side, with contract thresholds and signed evidence. They are complementary. |
| **Does the ledger prove the provider did what it claims?** | No. It proves the captured bundle was not modified after signing under that key. It does not prove provider internals or establish trusted time. |
| **What if the monitor itself fails?** | `monitor_error`, `insufficient_data` and endpoint errors are separate from service-change alerts. A failed probe is not automatically provider degradation. |
| **What does it cost to run?** | Every alert reports the requests and tokens used. Budgets and concurrency caps are part of the contract. The trade-off between probe count and detection delay is part of our evaluation. |

---

## 18. Team split and schedule

### Responsibilities

```mermaid
flowchart LR
    subgraph A["Engineer A - probing and detection"]
        a1["OpenAI-compatible probe client"]
        a2["SSE parsing and timing"]
        a3["Probe-suite design and versioning"]
        a4["Feature extraction"]
        a5["Baseline stats and distribution comparison"]
        a6["Sequential detector and calibration"]
        a7["Fault-injection proxy"]
        a8["Benchmark harness and raw results"]
    end
    subgraph B["Engineer B - product, backend, evidence"]
        b1["FastAPI and persistence"]
        b2["Endpoint and contract config"]
        b3["Scheduler and orchestration"]
        b4["Event ingestion and alert APIs"]
        b5["Canonical JSON and hash-chain ledger"]
        b6["Ed25519 signing and verifier CLI"]
        b7["Next.js dashboard and report export"]
        b8["Docker Compose and e2e tests"]
    end
    subgraph S["Shared"]
        s1["Threat model and SSRF protections"]
        s2["Statistical claims and benchmark method"]
        s3["Demo script and failure recovery"]
        s4["Final claims and limitations"]
    end
```

Coding agents can accelerate scaffolding, tests and UI. They must **not** decide statistical thresholds or invent benchmark results.

### Milestones and exit criteria

```mermaid
flowchart LR
    P1["Phase 1<br/>Prove the central claim"] -->|"detects one hidden change end-to-end"| P2["Phase 2<br/>Make it credible"]
    P2 -->|"4 fault classes reproducible,<br/>stable windows evaluated"| P3["Phase 3<br/>Verifiable evidence"]
    P3 -->|"originals verify,<br/>altered bundles fail"| P4["Phase 4<br/>Productise"]
    P4 -->|"a judge can run the full flow"| P5["Phase 5<br/>Freeze and rehearse"]
```

| Phase | Goal | Key work | Exit criterion |
|---|---|---|---|
| 1 | Prove the central claim | Local endpoint, one probe path (streaming and non-streaming), fault proxy, backend switch, first drift signal | Monitor detects one controlled hidden change end-to-end |
| 2 | Make it credible | Repeated baselines, canaries, capacity probes, stable controls, remaining fault classes, measure false alarms and delay | All four faults reproducible; stable windows evaluated |
| 3 | Verifiable evidence | Canonical payloads, hash chain, Ed25519 signing, verifier CLI, tamper/missing-event/bad-signature tests | Originals verify, altered bundles fail |
| 4 | Productise | Endpoint and contract setup, alert timeline, report export, security controls, Docker, Playwright | A judge can run the flow unaided |
| 5 | Freeze and rehearse | Freeze probes and thresholds before holdout, repeated trials, publish metrics with denominators, rehearse on both machines | Demo and fallback ready |

### Suggested 9-day schedule *(proposal — adjust to your real capacity)*

> **Deadline caution:** the research snapshot found a conflict between the official page (20 Jan 2027) and the Unstop listing (10 Jan 2027). Confirm with organisers. Until then, **treat 10 Jan as the internal cutoff**. The schedule below assumes that.

```mermaid
gantt
    title Suggested schedule to the 10 Jan internal cutoff (proposal)
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Engineer A
    Probe client, SSE timing, fault proxy     :a1, 2027-01-02, 2d
    Baseline stats and energy distance        :a2, after a1, 2d
    Permutation test, CUSUM, calibration      :a3, after a2, 2d
    Benchmark runs and raw results            :a4, after a3, 2d
    section Engineer B
    FastAPI, persistence, scheduler           :b1, 2027-01-02, 2d
    Ledger, signing, verifier CLI             :b2, after b1, 2d
    Dashboard and evidence export             :b3, after b2, 3d
    Docker and Playwright                     :b4, after b3, 1d
    section Together
    Phase 1 exit check - one hidden change    :milestone, m1, 2027-01-04, 0d
    Threshold freeze before holdout           :milestone, m2, 2027-01-08, 0d
    Demo rehearsal on both machines           :r1, 2027-01-09, 1d
    Internal cutoff                           :milestone, m3, 2027-01-10, 0d
```

---

## 19. Risks and mitigations

```mermaid
quadrantChart
    title Risk map (qualitative team judgement)
    x-axis "Lower likelihood" --> "Higher likelihood"
    y-axis "Lower impact" --> "Higher impact"
    quadrant-1 "Act first"
    quadrant-2 "Plan mitigation"
    quadrant-3 "Monitor"
    quadrant-4 "Handle routinely"
    "Output randomness": [0.8, 0.8]
    "Confounded causes": [0.7, 0.7]
    "Scope creep": [0.8, 0.6]
    "Small benchmark": [0.65, 0.75]
    "Probe overfitting": [0.5, 0.55]
    "SSRF": [0.3, 0.85]
    "Key compromise": [0.2, 0.7]
    "Demo network failure": [0.4, 0.5]
```

| Risk | Why it matters | Mitigation |
|---|---|---|
| Natural output randomness | Creates false alerts | Repeated baselines, distribution tests, sequential thresholds, stable controls |
| Confounded causes | Prompt, routing, model and serving changes look alike | Report observable category and uncertainty; allow unknown drift |
| Probe overfitting | Provider may recognise known prompts | Rotate private probes; randomise harmless input values (E6) |
| Probe cost | Monitoring adds requests and tokens | Expose budgets, cap concurrency, support low-cost cadence |
| Production disruption | Aggressive load tests can affect service | Conservative defaults; explicit opt-in for load ramps |
| API differences | Providers vary in streaming and metadata | Start with OpenAI-compatible; document tested compatibility |
| SSRF | User URLs can target internal services | Block private/metadata ranges; validate DNS and redirects |
| Secret leakage | API keys are sensitive | Server-side handling and redaction |
| Key compromise | Weakens evidence trust | Protect, rotate and identify signing keys; document trust assumptions |
| Small benchmark | Inflated recall or false-positive claims | Multiple trials, holdout prompts, confidence intervals, raw results |
| Demo network failure | Remote services can rate-limit or fail | Local endpoint and proxy as the primary demo |
| Scope creep | UI and integrations eat the schedule | Fixed P0; P1 only after end-to-end proof |

---

## 20. Pitch language

### Headline

**Your inference endpoint can be online and still be a different service.**

### Short description

ServeProof is an independent monitor for AI inference services. It periodically probes an endpoint, checks behaviour, task quality and serving performance against a calibrated baseline, and alerts buyers when material changes appear. Every alert includes supporting measurements, probe cost and a signed evidence trail.

### Differentiation statement

Unlike a basic uptime check, ServeProof tests what the endpoint actually returns and how it performs. Unlike application-only tracing, it monitors an upstream service from the buyer's side without requiring provider instrumentation.

### Impact statement

ServeProof helps AI teams identify silent service regressions earlier, quantify their effect on task quality and serving performance, and preserve evidence for technical investigation and contract discussions.

### Claims we must **not** make

| ❌ Do not say | ✅ Say instead |
|---|---|
| "We prove the provider changed its model weights." | "We detect statistically significant behavioural change." |
| "We always identify the exact model or version." | "We report an observable category, or unknown drift." |
| "We detect exact quantisation bit-width." | "We detect shifts consistent with a serving or precision change." |
| "We have zero false positives." | "We measure false-positive rate on stable windows, with intervals." |
| "We achieve 99% accuracy." (before a sized evaluation) | "Here are our measured results, protocol and sample counts." |
| "The provider acted maliciously." | "The service observed by the buyer changed." |
| "We support every inference provider." | "Tested with OpenAI-compatible endpoints; compatibility documented." |

---

## 21. Final recommendation

**Proceed with ServeProof on PS2. Do not broaden the product.**

The strongest version is not a dashboard with many metrics. It is a small, independent test instrument that demonstrates four things:

```mermaid
flowchart LR
    S1["1. Endpoint was stable<br/>during a measured baseline"] --> S2["2. Service changed behind<br/>the same public endpoint"]
    S2 --> S3["3. ServeProof detected it with<br/>measurable cost and visible uncertainty"]
    S3 --> S4["4. The evidence can be<br/>verified independently"]
    style S4 fill:#e9f9ee,stroke:#22c55e
```

If the team cannot reliably detect a controlled hidden model or route swap, **do not hide that behind UI work**. Revisit the probe suite and detector first. If the sponsor's test environment makes the core black-box checks impossible, reassess the track only after confirming that constraint.

### Locked decisions

| Decision | Final choice |
|---|---|
| Track | PS2 — AI inference service monitoring |
| Product | ServeProof |
| Product type | Buyer-side inference service assurance |
| Initial protocol | OpenAI-compatible API |
| Core signals | Behaviour, task quality, capacity |
| Detection | Repeated baseline comparison + statistical and sequential evidence |
| Fault classes | Model/route swap, quality regression, capacity regression, serving/precision shift |
| Evidence | Canonical JSON + SHA-256 hash chain + Ed25519 signature |
| Local demo | Compact local endpoint behind a fault-injection proxy |
| Primary success criterion | Reliable detection with measured false alarms, delay and probe cost |
| Main limitation | Black-box observation cannot prove exact remote weights or bit-width |
| First build priority | Hidden-change detection, not dashboard polish |
| Benchmark policy | No fabricated metrics; report measured results only |

---

## Appendix A — Research foundation

ServeProof is **not** a reproduction of one paper. It builds a buyer-side product on top of black-box fingerprinting and sequential monitoring research, and adds buyer-defined quality checks, capacity measurement, probe-budget controls and verifiable evidence.

```mermaid
flowchart TB
    SM["Stability Monitor<br/>fixed probes, energy distance,<br/>permutation test, sequential detection"]
    LP["LLMPrint<br/>prompt-derived fingerprints,<br/>robustness to quantisation and post-training"]
    LB["SoK and LeaFBench<br/>transformation-aware evaluation,<br/>confounders"]
    ZP["ZeroPrint<br/>zeroth-order black-box fingerprinting<br/>(later, optional)"]

    SM -->|"core method"| SP["ServeProof detector"]
    LP -->|"probe-design ideas"| SP
    LB -->|"benchmark design"| EV["ServeProof evaluation"]
    ZP -.->|"only if measurably better"| SP
    SP --> PROD["ServeProof product:<br/>+ quality canaries + capacity probes<br/>+ budgets + signed evidence"]
    EV --> PROD

    style SM fill:#e8f1ff,stroke:#3b82f6
    style ZP fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray: 4 4
```

### A.1 Stability Monitor (primary)

**Paper:** [Behavioral Fingerprints for LLM Endpoint Stability and Identity](https://arxiv.org/abs/2603.19022) — Jonah Leshin, Manish Shah, Ian Timmis, Daniel Kang. 2026, arXiv preprint.

**Method:** fixed prompt set → behavioural fingerprint → energy-distance comparison → permutation test → sequential change detection.

**What we take:** fixed-probe black-box fingerprinting; energy distance; permutation significance; sequential aggregation.

The paper reports an 800-request fingerprinting setup. We treat that as a reference point, not a requirement, and will evaluate the trade-off between probe count, detection performance, false alarms and delay.

**Boundary:** behavioural drift is evidence the endpoint changed. It is not proof of exact weights, model identity, bit-width or provider-internal cause.

### A.2 LLMPrint (fingerprint design)

**Paper:** [Fingerprinting LLMs via Prompt Injection](https://aclanthology.org/2026.acl-long.541/) — Yuepeng Hu and colleagues, ACL 2026 (Long Papers). Code: [ACL-LLMPrint](https://github.com/hifi-hyp/ACL-LLMPrint).

Studies prompt-derived fingerprints exploiting model-specific token preferences, intended to survive post-training and quantisation. **What we take:** better probe design ideas and robustness awareness.

**MVP boundary:** not a dependency in the first prototype. Any reused code or method must be checked for access requirements and licence compatibility.

### A.3 SoK and LeaFBench (evaluation)

**Paper:** [SoK: Large Language Model Copyright Auditing via Fingerprinting](https://arxiv.org/abs/2508.19843) — Shao et al., 2025. Benchmark: [LeaFBench](https://github.com/shaoshuo-ss/LeaFBench).

A taxonomy and benchmark for how fingerprints behave under post-development transformations (7 foundation models, 149 model instances, 13 transformations including quantisation and system-prompt changes).

**What we take:** test both the changes we want to detect **and** benign variations that could cause false alarms. Do not assume any fingerprint is reliable under every transformation.

### A.4 ZeroPrint (later, optional)

**Paper:** [Reading Between the Lines: Towards Reliable Black-box LLM Fingerprinting via Zeroth-order Gradient Estimation](https://arxiv.org/abs/2510.06605). Code: [ZeroPrint](https://github.com/shaoshuo-ss/ZeroPrint).

**Decision:** not an MVP dependency. Explore only after the baseline has reproducible measurements, and only if it improves detection quality or query efficiency enough to justify its dependencies.

### A.5 Statistical methods used

| Method | Role in ServeProof |
|---|---|
| Energy distance | Compare baseline and current output distributions |
| Permutation test | Assess whether a distribution shift is significant |
| CUSUM or another sequential detector | Accumulate evidence for persistent change |
| Confidence intervals | Show uncertainty around detection and false-alarm rates |
| Deterministic grading | Detect task-quality regressions with known answers, schemas or rules |
| Stable-window evaluation | Measure false alerts when nothing changed |

### A.6 Study and implementation order

1. **Stability Monitor** — highest priority. Reproduce a small baseline experiment before building the full product.
2. **LLMPrint** — probe optimisation and token preferences.
3. **LeaFBench** — transformation-aware evaluation and confounders.
4. **Implement the statistical baseline** — energy distance, permutation test, CUSUM; evaluate on stable windows and controlled faults.
5. **Build the ServeProof extensions** — canaries, capacity checks, budgets, signed evidence, verifier.
6. **Explore ZeroPrint later.**

---

## Appendix B — References

**Research**

- Stability Monitor: https://arxiv.org/abs/2603.19022
- LLMPrint (ACL 2026): https://aclanthology.org/2026.acl-long.541/
- SoK / LeaFBench: https://arxiv.org/abs/2508.19843
- ZeroPrint: https://arxiv.org/abs/2510.06605

**Adjacent tools (for positioning)**

- Arize Phoenix: https://github.com/Arize-ai/phoenix
- Langfuse: https://github.com/langfuse/langfuse
- W&B Weave: https://wandb.ai/site/weave
- Comet Opik: https://github.com/comet-ml/opik
- OpenTelemetry GenAI semantic conventions: https://opentelemetry.io/docs/specs/semconv/gen-ai/

**Competition**

- India AI Fest hackathon page: https://www.indiaaifest.com/ai-hackathon
- Unstop listing: https://unstop.com/hackathons/crp-india-ai-fest-2027-ai-hackathon-internet-and-mobile-association-of-india-1814354

*These references support the technical direction. They are not evidence that ServeProof already achieves any reported result.*
