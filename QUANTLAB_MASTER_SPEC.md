# QuantLab — Master Product, Architecture & Execution Specification

**Owner:** Haseem  
**Version:** 0.2 — public Windows repository addendum, 2026-12-27  
**Repository:** `quantlab` (independent Git repository)  
**Status:** Planning; all implementation items are unstarted until verified in code  
**Companion:** `INSTAVEST_MASTER_SPEC.md` in the separate `instavest` repository

> This is the living source of truth for scope, architecture, contracts, UI, engineering standards and deliverables. It consolidates the Quant Platform Strategy conversation and its latest saved plan; implementation details below are proposed defaults. Change this document with the code when decisions evolve. Do not interpret the roadmap as permission to implement everything at once.

## 1. Vision and outcomes

QuantLab is an independently usable quantitative modeling, derivatives pricing and risk engineering workbench. It is not a trading bot, an order execution platform, a brokerage or simply a Black–Scholes calculator.

**Career objective:** develop demonstrable Java backend engineering, quantitative finance, mathematical modeling, numerical methods, reliability and performance skills. Haseem should be able to explain the algorithms, design tradeoffs and failure cases in SWE/quant developer interviews, not merely show working AI-generated code.

**Product outcomes**
- Price European options analytically; compute and validate sensitivities.
- Infer implied volatility (IV), process option chains, visualize smiles and surfaces.
- Represent portfolios, aggregate risk in defensible units, explain P&L and reprice under shocks.
- Simulate path-dependent options; compare variance reduction, accuracy and runtime.
- Extend to fixed income, VaR/Expected Shortfall, calibration and numerical derivatives models.
- Expose versioned, independently testable APIs for QuantLab UI and Instavest.
- Demonstrate numerical correctness, reproducible benchmarks, documented assumptions and a complete local demo.

**Boundary:** QuantLab owns reusable quantitative calculations, model assumptions, validation and API contracts. Instavest owns accounts, transaction imports, holdings, news/filings, market-data acquisition, sentiment, semantic search and AI explanations. Instavest sends necessary inputs via the QuantLab API; QuantLab does not need access to personal accounts or Instavest's database. QuantLab has its own UI and research/sample data. No private TD Securities data, code, screenshots or models.

### 1.1 Scope gates

| Gate | Meaning | Required scope |
|---|---|---|
| Alpha | Core working vertical slice | Q1: tested Black–Scholes, Greeks, REST, minimal independent UI |
| MVP | Demonstrable options analytics | Q1 + Q2: IV solver, normalized chain, smile/surface, docs, CI |
| Resume-ready v1 | Independent risk workbench | Q1–Q4: risk, P&L explain, scenario, Monte Carlo, reliability, initial benchmarks |
| Mature POC | Deeper quant capabilities | Q5–Q8 and Q10, according to capacity |
| Optional specialization | Only after core is solid | Q9 market microstructure; simulated ticks/WebSockets if justified |

No production trading, execution, real-money recommendations, paid data requirement, microservices, Kafka, Redis, Spark, Kubernetes or cloud spending for MVP. Revisit infrastructure only through a documented decision. Older plans included streaming and caching; the latest strategy defers them.

## 2. Execution sequence across both projects

Budget: approximately five hours/week. The latest combined strategy is 13–15 months, not a deadline; the total scope is ambitious. Use deliverable gates rather than calendar promises.

| Period | Primary focus | Outcome |
|---|---|---|
| Months 1–2 | QuantLab Q1–Q2 | Pricing, Greeks, IV, volatility visualization |
| Months 3–4 | Instavest V1–V2 | Manual finance and CSV portfolio tracker |
| Months 5–6 | QuantLab Q3–Q4 | Portfolio risk and Monte Carlo foundations |
| Months 7–8 | Instavest V3–V4 | Market data and QuantLab integration |
| Months 9–12 | Instavest V5–V9 | Intelligence, semantic search, local AI |
| Months 13–15+ | QuantLab Q5–Q8/Q10, Instavest V10–V12 | Advanced quant and polished POCs |

Q1 plus a narrow Q2 slice comes first. Do not start an Instavest implementation in parallel until QuantLab pricing is demonstrated and the first API contract is documented. Early Instavest sketches are fine. Dates may slip; surface that honestly.

## 3. Technology decisions

| Area | Baseline | Rationale / deferred alternative |
|---|---|---|
| Language | Java 21 | Primary engine; records, generics, sealed interfaces only as useful |
| Build | Maven multi-module + Maven Wrapper | Simple IntelliJ import; Gradle is viable but use one build system |
| API | Spring Boot 3.x compatible with Java 21, REST | Familiar backend skills; pin current stable version at scaffold |
| Research | Python, NumPy, SciPy, pandas/Polars, pytest, notebooks | Independent numerical exploration/validation, not Java wrappers |
| UI | React, TypeScript, Vite; Plotly for surfaces/diagnostics; AG Grid Community or native table | Backend-first; use readily maintained UI components |
| Data | Versioned synthetic CSV fixtures; Parquet + DuckDB for research when useful | No broker feed dependency; PostgreSQL only when durable saved portfolios/runs justify it |
| Testing | JUnit 5; Spring integration tests; Vitest + targeted browser tests | Model and contract correctness before polish |
| Performance | JMH; JFR; async-profiler optional | Establish baselines before optimization |
| Deployment | Docker Compose optional per phase; GitHub Actions | Local-first, repeatable CI; no elaborate orchestration |

Pin exact dependency versions during Q1.0, document versions and upgrade only intentionally. Prefer a minimal dependency set; check library licenses. No dependency that silently supplies the main pricing/IV algorithms as black boxes; a normal CDF or proven math primitive may be used with attribution and tests.

## 4. Repository and IDE organization

Use two sibling Git repositories in one parent directory, not a single shared history. QuantLab has Maven modules; the React and Python subdirectories are separate ecosystems, not Java Maven modules.

```text
quant-projects/                          # Local parent, not a Git repository
  quantlab/                               # Git repository
    AGENTS.md                             # Short coding-agent instructions
    QUANTLAB_MASTER_SPEC.md                # This file
    README.md
    pom.xml
    mvnw / mvnw.cmd / .mvn/
    quant-engine-java/
      pom.xml
      src/main/java/com/quantlab/engine/
        common/                           # Units, validation, errors
        instrument/                       # Option, Equity, Bond, Swap...
        market/                           # Market inputs, curves, snapshots
        pricing/                          # Models and pricers
        greeks/
        volatility/
        portfolio/
        risk/
        simulation/
        calibration/
      src/test/java/com/quantlab/engine/
    quant-api/
      pom.xml
      src/main/java/com/quantlab/api/
        config/
        pricing/                          # Controller, DTO, mapper, use case
        volatility/
        portfolio/
        simulation/
        errors/
      src/test/
    quant-ui/
      package.json
      src/
        app/                              # Router, shell, theme
        features/{pricing,volatility,portfolio,scenarios,simulation,curves,risk,benchmarks}/
        shared/{api,components,charts,types,format}/
        test/
    research-python/
      pyproject.toml
      notebooks/
      src/quantlab_research/
      tests/
    market-data/
      sample-data/                        # Licensed/synthetic fixtures only
      schemas/
      options-chains/
      yield-curves/
    benchmarks/
      pom.xml                             # JMH Maven module, scheduled Q10
      src/main/java/
      results/                            # Summaries, environment and run metadata
    docs/
      architecture/
      model-documentation/
      design-decisions/
      api/openapi.yaml                    # Versioned contract, introduced Q1
      demos/
    compose.yaml                          # Only when useful
    .env.example
    .github/workflows/ci.yml
  instavest/                              # Separate Git repository
```

The tree is a destination, not an instruction to generate empty directories. Add structure when a phase needs it. Open QuantLab's root pom in IntelliJ IDEA Community and use Java 21. IntelliJ can open the two repos in separate windows or attach projects to a workspace; Maven module hierarchy is within QuantLab. Use npm/Vite and Python from terminal as needed. Never make a parent repository or commit IDE caches, build outputs, datasets or secrets.

## 5. System architecture and data flow

```mermaid
flowchart LR
  U[QuantLab React UI] -->|JSON REST v1| A[Spring Boot quant-api]
  I[Instavest backend] -->|JSON REST v1| A
  A --> M[Request validation and DTO mapping]
  M --> E[Pure Java quant-engine]
  E --> P[Pricing and Greeks]
  E --> V[IV and curves]
  E --> R[Portfolio risk and scenarios]
  E --> S[Simulation and calibration]
  F[Synthetic / authorized market fixtures] --> A
  F --> PY[Python independent reference and research]
  PY --> T[Reference vectors and diagnostics]
  T --> E
  E --> B[JMH tests and JFR profiling]
```

**Layer responsibilities and dependencies**
1. Engine: pure deterministic library, no Spring annotations, HTTP, filesystem, logging side effects, DB or UI; depend only on numerical primitives and explicit inputs. Domain input validation here protects non-HTTP consumers.
2. API: controllers parse/validate request DTOs, map to domain, call application use cases, translate errors and format responses. No numerical formula in controller/repository. Model version metadata and request IDs at boundary.
3. UI: calls only API, formats model results without recomputing their meaning. Client-side units conversion only if unambiguous and tested. Handle loading, empty, invalid, unavailable and nonconverged states.
4. Research: independent Python reference implementation, exploratory notebooks, synthetic chains, plots, frozen CSV/JSON vectors. Not a runtime dependency for core pricing.
5. Benchmarks: separate from runtime service, call pure engine with reproducible fixture sizes; measure service latency separately.
6. Optional storage: projects/portfolios saved only when justified; do not create a database simply for stateless valuation.

**Proposed local defaults:** API 8081, UI 5173; configurable. Instavest API 8082/UI 5174. Use explicit allow-listed local CORS or Vite dev proxy. No public listener by default. Running QuantLab alone must never require Instavest.

### 5.1 Core domain model

| Model | Required fields / behavior |
|---|---|
| Instrument | Stable identifier, currency, type; sealed subtypes or interface, no unnecessary inheritance |
| EuropeanOption | underlyingId, CALL/PUT, strike, expiry/explicit tenor; contract multiplier belongs to position |
| MarketInputs | underlying spot, continuous risk-free rate, continuous dividend yield, volatility, timeToExpiry, marketAsOf; immutable |
| PriceResult | fairValue per unit, currency, model, assumptions, warnings |
| Greeks | delta, gamma, vega, theta, rho with explicitly defined units |
| ImpliedVolResult | status, impliedVolatility nullable on failure, solver, iterations, residual, bracket, tolerance |
| OptionQuote | underlying, strike, expiry, call/put, bid/ask/observed price, spot, market timestamp, source |
| Portfolio / Position | portfolioId (optional), positionId, instrument, signed quantity, multiplier, market snapshot reference |
| RiskFactor | identifier + shock unit (spot fractional, volatility absolute, rate absolute, time years) |
| MarketSnapshot | timestamp, per-risk-factor values; no implicit current prices; source/quality metadata |
| Scenario / ScenarioResult | immutable named shocks, baseline/repriced value and P&L, position contributions and coverage |
| SimulationConfig | seed, paths, steps, variance reduction mode, optional parallelism; bounds checked |
| SimulationResult | estimate, standard error, confidence interval, paths, seed, runtime metadata |
| Curve | asOf, currency, pillars, day-count convention, input quote convention, interpolation/extrapolation policy |
| RiskMeasureResult | method, horizon, confidence, loss convention, observations and warnings |
| CalibrationResult | fitted parameters, objective, residuals, constraints, convergence status |

Prefer immutable records for value objects. Use doubles for quantitative floating-point math and explicit tolerances; never compare floats with exact equality unless testing exact invariants. Use BigDecimal with explicit scale/rounding only if later storing actual monetary amounts; this is theoretical model output. No fabricated quotes or implied precision.

### 5.2 Model conventions (baseline — document changes before implementation)

- Rates, yields, annualized vol and spot shocks are decimal fractions (0.20 = 20%). Time is year fractions. Q1 request takes explicit nonnegative timeToExpiry; deriving dates/day-count is a separate feature (initial ACT/365F if implemented).
- Black–Scholes–Merton European option with continuous yield q; discounting at constant continuously compounded r; define spot S > 0, strike K > 0, T >= 0, sigma >= 0. Negative rates allowed when finite; no NaN/Infinity. At T=0 return payoff, with boundary Greek conventions/warnings. At sigma=0 use deterministic-forward limiting case, document ambiguous sensitivities; do not divide by zero.
- Call C = S exp(-qT) N(d1) - K exp(-rT) N(d2); put P = K exp(-rT) N(-d2) - S exp(-qT) N(-d1). d1 = [ln(S/K)+(r-q+sigma²/2)T]/(sigma sqrt(T)); d2 = d1-sigma sqrt(T).
- Greeks: delta = dV/dS; gamma = d²V/dS²; vega = dV/dsigma per 1.00 absolute volatility; rho = dV/dr per 1.00 rate; theta = dV/dcalendar time per year (negative derivative w.r.t. remaining tenor). UI can show vega/rho per 1 percentage point (= raw × 0.01), theta per day (= annual / 365) with labels. Option outputs per unit; portfolio total signed quantity × multiplier × value. Group exposures by risk factor/currency; never sum unlike underlying deltas as if identical economic exposures. No mixed-currency total without explicit FX conversion or breakdown.
- Implied vol obeys no-arbitrage price bounds for model inputs, handles intrinsic/upper-limit boundary explicitly, bracketed bisection, safeguarded Newton with fallback, max iterations and absolute/relative tolerances. Report unbracketed, nonconverged or invalid distinctly; no fake IV.
- Historical returns: specify simple/log, price adjustment, date alignment, currency, missing data rules, annualization basis and benchmark. VaR/ES losses positive by convention; document horizon, confidence and quantile/interpolation method. Regime and sample limitations visible.
- P&L explain: exact full reprice difference minus first/second order approximations; residual is expected and not hidden. Explicit time and volatility/rate shock units.
- Monte Carlo: risk-neutral GBM for baseline, discount payoff, seed and sampling algorithm defined. For antithetic pairs, estimate standard error from pair averages; control variates document estimation method. Barrier monitoring discrete vs continuous explicitly labeled; do not imply exact continuous barrier price from discretized simulation.

## 6. API design and integration contract

All routes below are planned, not currently running. Implement only with their phase. Base `/api/v1`; expose OpenAPI and contract examples. JSON using camelCase, ISO-8601 UTC instants, decimal numeric inputs, explicit currency and units. POST for calculations with complex body; GET for read-only metadata; no auth in localhost-only prototype until security boundary changes.

| Method + path | Phase | Request / result |
|---|---|---|
| GET /api/v1/models | Q1 | Implemented models, versions, input ranges/conventions |
| POST /api/v1/pricing/black-scholes | Q1 | European option inputs → price, Greeks |
| POST /api/v1/pricing/batch | Q1+ | Bounded list, per-item results/errors |
| POST /api/v1/volatility/implied | Q2 | BSM input + observedPrice + solver options → IV diagnostics |
| POST /api/v1/volatility/surface | Q2 | Option quotes and interpolation settings → grid/validity mask, diagnostics |
| POST /api/v1/portfolio/greeks | Q3 | Positions + snapshot → per-position/risk-factor sensitivities |
| POST /api/v1/portfolio/scenarios | Q3 | Positions + snapshot/shocks → baseline/repriced P&L and contributions |
| POST /api/v1/portfolio/pnl-explain | Q3 | Positions + baseline/new snapshots → exact/approx/residual |
| POST /api/v1/simulation/monte-carlo | Q4 | Instrument + market + simulation config → estimate + uncertainty |
| POST /api/v1/curves/build | Q5 | dated pillars/quotes → inspectable curve |
| POST /api/v1/pricing/bond | Q5 | cash flows, curve/yield → price, duration, convexity |
| POST /api/v1/pricing/swap | Q5 | legs + discount/projection conventions → valuation |
| POST /api/v1/portfolio/risk | Q6 | positions or aligned returns + risk config → VaR/ES and coverage |
| POST /api/v1/portfolio/risk/backtest | Q6 | observed losses + historic forecasts → exceptions |
| POST /api/v1/calibration/fit | Q7 | quotes + model + bounds → parameters + fit diagnostics |
| POST /api/v1/pricing/tree | Q8 | instrument + tree config → price/Greeks |
| GET /actuator/health | Q1 | health only; avoid exposing sensitive env/actuator endpoints |

Instavest integration uses the agreed six routes: pricing/black-scholes, volatility/implied, portfolio/greeks, portfolio/risk, portfolio/scenarios, simulation/monte-carlo. No reliance on URL for unavailable phase; communicate supported models/capabilities.

**Example Q1 request contract**

```json
{
  "instrument": "OPTION",
  "underlyingPrice": 100.0,
  "strikePrice": 100.0,
  "timeToExpiry": 1.0,
  "riskFreeRate": 0.05,
  "dividendYield": 0.0,
  "volatility": 0.20,
  "optionType": "CALL",
  "currency": "USD",
  "marketAsOf": "2026-01-02T15:00:00Z"
}
```

**Illustrative response shape** (approximate analytical benchmark price/Greeks for the above inputs; timestamp illustrative)

```json
{
  "model": "BLACK_SCHOLES",
  "modelVersion": "1.0.0",
  "price": 10.45058,
  "currency": "USD",
  "greeks": {
    "delta": 0.63683, "gamma": 0.01876,
    "vega": 37.52403, "theta": -6.41403, "rho": 53.23248
  },
  "units": {"vega":"per 1.0 volatility","theta":"per year elapsed","rho":"per 1.0 rate"},
  "marketAsOf": "2026-01-02T15:00:00Z",
  "calculatedAt": "2026-01-02T15:00:01Z",
  "assumptions": ["European exercise", "constant continuous rate, yield and volatility"],
  "warnings": [],
  "status": "OK",
  "convergence": {"status": "NOT_APPLICABLE"}
}
```

Canonical real API must include model/version, calculation timestamp, market input/as-of, units, assumptions, warnings, convergence state where applicable. For complex portfolio requests, define position IDs, signed quantity, multiplier, currency and snapshot ID/map. Response references IDs so UI can join without position-order dependency. Avoid hand-entering numerical outputs as code fixtures without independent calculation.

**Errors:** 400 malformed request; 422 valid JSON but impossible model inputs or unsupported instrument; 413 configured size limits; 503 unavailable service. Nonconvergence is an explicit result (with nullable value, residual, status) rather than silently zero; decide API-wide whether constrained business failures use 422 vs typed status and document. Standard problem payload: type, title, status, detail, instance, requestId, fieldErrors. No stack traces. Set limits for batch items, chain rows, paths × steps, concurrency and timeouts. Heavy jobs may later move to job IDs, status and cancellation; not needed for Q1.

**Compatibility:** additive optional fields only within v1, enum changes tested, breaking semantic/units changes version API or model distinctly. Snapshot schema examples + contract tests in both repos; Instavest never imports QuantLab Java internals. Timeouts configurable; no aggressive retries for CPU-heavy POST; surface unavailable rather than fabricated numbers.

## 7. UI product specification

**Design direction:** original professional quant research terminal — a dense but readable workbench, not a replica of a commercial terminal. Use common finance-dashboard conventions and independently licensed UI inspiration. Use public Reddit, YouTube walkthroughs, open-source project screenshots and research plots as reference for information architecture; don’t trace exact proprietary screens, logos or assets. Collect inspiration in docs/demos/ui-references.md (URL, observed interaction, adapted design, license if reused). Actual moodboard and reference selection are a future task, not conducted yet.

- Dark navy/slate workspace (#111827, #172133); panels #1E293B; clear off-white text; cyan/teal (#38BDF8/#2DD4BF) for selected series; amber warnings; green/red for gain/loss with explicit signs/text. Original visual identity. Light theme optional.
- Visual hierarchy: left nav, compact context header (instrument, as-of, data source/sample badge), content grid, consistent metric cards and tables. Monospace numbers, tabular digits, accessible contrast, keyboard focus, no overloaded decorative typography.
- Desktop-first (large charts/holdings tables), tablet stacks; mobile supports summaries and input forms; wide charts/tables can intentionally scroll horizontally with labels.
- Avoid heavy frontend study; use chart/table library wrappers and design tokens. UI should serve model understanding, not outrun engine implementation.
- Common states: initial, loading with disabled compute, validation per field, empty, partial quote data, model unavailable, nonconvergence/warnings, stale/as-of; show units in labels. Clear indication synthetic data. Never display incomplete portfolio totals as complete.

| Route/phase | Page design | Key interaction |
|---|---|---|
| / (Q1) | Workbench landing with sample valuations and module links | pick sample, choose instrument; links only enabled for built pages |
| /pricing (Q1) | Input rail; model/price + Greeks cards; payoff chart, value vs spot chart; assumptions drawer | change spot/strike/tenor/vol, calculate, compare call/put, reset fixture |
| /volatility (Q2) | Chain table with expiry/strike/bid/ask/IV/status; smile line; 3D surface or heatmap; diagnostic tab | select expiry, filter invalid points, compare solvers, hover value |
| /portfolio (Q3) | Position grid, value and exposure cards, factor-grouped Greeks | add positions or load demo, signed quantities; calculate |
| /scenarios (Q3) | Shock editor, baseline vs stressed values, waterfall for P&L explain with residual; position-level grid | named scenarios, apply and compare multiple shocks; explicit assumptions |
| /simulation (Q4) | Model/path inputs, estimated price ± CI, distribution/convergence plot; baseline analytical comparison | seed/path count, method, run; cap/cancel later |
| /curves (Q5) | Yield/discount/forward curve chart, pillar table, bond duration/convexity | select curve as-of, shift bps, compare price |
| /risk (Q6) | VaR/ES method comparison, loss distribution, correlation heatmap, backtest exceptions | horizon/confidence selection, coverage indicators |
| /calibration (Q7/Q8) | market vs fitted observations, residual chart, parameters/convergence, model comparison | run fit with bounds; display failure diagnostics |
| /benchmarks (Q10) | Reproducible benchmark runs, latency percentiles, throughput, allocation comparison | compare same workload and environment; download result summaries |

Sample wireframe for /pricing:

```text
┌────────────────────── QuantLab | Pricing Workbench | Synthetic data as of ... ─────┐
│ Pricing  │ Parameters                          │ Price        │ Model: BSM          │
│ Vol      │ [Call / Put]  Spot   Strike          ├──────────────┴────────────────────┤
│ Portfolio│ Tenor (yr)   Rate    Vol    Yield     │ Δ Delta | Γ Gamma | Vega | Θ | Rho│
│ Scenarios│ [Calculate] [Load sample]            ├────────────────────────────────────┤
│ Simulation│ Inputs validation / conventions      │ Option value vs spot | payoff     │
│ ...      │                                     │ (units + baseline marker)          │
│          │                                     ├────────────────────────────────────┤
│          │                                     │ Assumptions · limitations · JSON   │
└──────────┴─────────────────────────────────────┴────────────────────────────────────┘
```

## 8. Implementation roadmap and acceptance criteria

Each numbered task should become one small issue/PR where practical. Check marks may only be changed after tests and demo. First 8–12 weeks are granular; later durations are estimates and should be re-planned from actual progress. At 5 hours/week, prioritize a thin correct vertical slice instead of rushing all submodules.

### Q0 — Setup (week 1, ~5h)

- [ ] Q0.1 Create public Git repo, root README, this spec, concise AGENTS.md, .gitignore and Java 21/Maven wrapper. Confirm working directory before every agent task.
- [ ] Q0.2 Create engine/API modules with compile/test and simple /actuator/health, CI skeleton; keep framework out of engine.
- [ ] Q0.3 Document architecture baseline, local config, test strategy, first fixtures and decisions. No other scaffolding unless needed.
- **Done:** clean clone builds using wrapper; engine test passes; API health responds locally; first commit reviewed; only synthetic data in repo.
- **Learn:** Maven parent/module vs Java package, lifecycle, dependency direction; Git branch/commit, unit vs integration test.

### Q1 — Core derivatives pricing (weeks 2–5)

| Week | Build and verify | Learn personally |
|---|---|---|
| 2 | Q1.1 domain inputs + CALL/PUT BSM pricer; known reference points, put-call parity | Options payoff vs premium; discounting; continuous rate/yield; normal CDF; records/interfaces |
| 3 | Q1.2 analytical Greeks, unit conventions, finite-difference validation and edges (T=0, sigma=0, deep ITM/OTM) | Partial derivatives; bump sizing; numeric precision, immutable models |
| 4 | Q1.3 API controller/service/DTO mapper, request validation, errors, OpenAPI example; engine dependency | Spring dependency injection, REST mapping, DTO vs domain, testing |
| 5 | Q1.4 minimal pricing UI with chart; demo synthetic inputs; independent Python validation; CI | Request lifecycle React→HTTP→Spring→engine; model assumptions, compare reference results |

- [ ] BSM and parity across grid; call/put monotonicity and nonnegative bounds.
- [ ] Greek finite-difference checks with tolerances per scale; document nondifferentiable boundary.
- [ ] Invalid numeric inputs and missing fields produce typed errors; JSON has model metadata; no UI formulas.
- [ ] README with ten-minute demo, sample request, expected price approximate 10.4506 for canonical sample.
- **Gate:** Q1 Alpha runs independently from one clean clone and Haseem explains model, classes and a failing test without agent.

### Q2 — IV and surface (weeks 6–9, extend to 12 if needed)

| Week | Build and verify | Learn personally |
|---|---|---|
| 6 | Q2.1 bisection root solver and no-arbitrage bounds; recover known synthetic vol | Root finding, convergence and bracketing |
| 7 | Q2.2 safeguarded Newton, zero/small vega failure and fallback, compare iterations/accuracy | Derivatives in root solving, tolerances, ill-conditioning |
| 8 | Q2.3 normalized synthetic chain (quotes, expiries, moneyness, IV/error); sort and deduplicate; Python reference | Data validation, missing quotes and interpolation |
| 9–10 | Q2.4 smile/term structure and surface via documented interpolation, mask unsupported areas, Plotly UI; freeze demo | Difference between observation and interpolation, arbitrage limitations |

- [ ] IV round-trip recovers known vol in well-conditioned grid; report solver residual + status and boundary; compare bisection/Newton.
- [ ] Surface handles sparse/invalid quotes; no silent extrapolation; show as-of, source, sample status and interpolation assumptions.
- [ ] Chart/table synchronized to selected expiry; fixture-based deterministic tests.
- **Gate:** MVP demonstrates pricing, Greeks, IV, option chain, smile and surface; API and model docs complete. Stop for Instavest V1–V2 rather than adding all quant modules.

### Q3 — Portfolio risk and P&L explain (target 4–6 weeks, months 5–6 window)

- [ ] Q3.1 Portfolio/Position/MarketSnapshot/RiskFactor, signed quantity and contract multiplier; use immutable collections.
- [ ] Q3.2 Aggregate per instrument, risk factor and currency; exposures grouped, long/short netting tested.
- [ ] Q3.3 Full repricing vs Greek approximation; exact P&L, delta, gamma, vega, theta, rho, residual; test reconciliation.
- [ ] Q3.4 Named scenarios with spot %, vol/rate abs shifts and tenor shift; pure reprice.
- [ ] Q3.5 multi-factor stress scenarios, bounded invalid shocks, compare base/stress and position contributions.
- [ ] Q3.6 API contract, risk grid and waterfall, sample option portfolio with opposite legs and multiple underlyings.
- **Done:** one request yields repeatable results; exact P&L equals contributions; residual shown; invalid or missing market inputs visible; API works from curl without UI.
- **Learn:** aggregation semantics, data structures, interfaces, approximation vs full revaluation, error handling, market risk factors, unit/FX consistency.

### Q4 — Monte Carlo (target 4–6 weeks)

- [ ] Q4.1 Seeded random generator, normal draws and GBM; document simulation measure, discretization.
- [ ] Q4.2 European option estimate + standard error/CI; compare with analytical price.
- [ ] Q4.3 Asian arithmetic average payoff and barrier knock-in/out with discrete monitoring.
- [ ] Q4.4 Antithetic and control variates; compare unbiasedness, error and cost with baseline.
- [ ] Q4.5 Convergence study at increasing sample sizes, confidence interval, benchmark metadata; stable fixed seed tests and statistical envelopes.
- [ ] Q4.6 Parallel paths with bounded executor and independent deterministic RNG streams; test equivalence/tolerance, cancellation later.
- [ ] Q4.7 Simulation API/workbench and docs; maximum paths/steps, timeout, no unbounded allocation.
- **Done:** documented reference results, distribution plot, uncertainty, finite/path boundary tests, reproducible seed, measured serial vs parallel tradeoff.
- **Learn:** stochastic process, risk-neutral valuation, sampling error, confidence intervals, parallelism, random stream independence, memory complexity.

### Q5 — Fixed income and rates (advanced, ~4–6 weeks)

- [ ] Discount/zero curves, pillars and documented interpolation; forward rates and discount factors.
- [ ] Bond cash-flow PV, price/yield solving, duration and convexity; test zero-coupon and par cases.
- [ ] Basic fixed-for-floating swap under explicit single-curve assumptions (multi-curve later).
- [ ] Parallel/nonparallel rate shocks, PV01/DV01 with sign and currency units; compare full reprice.
- [ ] Curves and fixed-income pages/API; dated samples, conventions and diagnostics.
- **Done:** cash flows reconcile PV, yield round-trips, curve inputs validated, bond/swap benchmarks hand-calculated or independently checked.
- **Learn:** time value, day counts, discounting, rate conventions, interest-rate risk.

### Q6 — Advanced risk (advanced, ~4–6 weeks; may move before Q5 for Instavest integration)

- [ ] Historical VaR, parametric VaR and Monte Carlo VaR with explicit horizon/confidence and aligned returns.
- [ ] ES, marginal/component risk (method defined); covariance/correlation, factor decomposition.
- [ ] Out-of-sample VaR backtesting; count exceptions, no look-ahead; report insufficient data.
- [ ] Expose portfolio/risk API with instrument support, aligned observations and coverage; Instavest integration.
- [ ] Compare methods on known synthetic returns and actual licensed historical samples; method assumptions in UI.
- **Done:** known quantile/ES fixtures; sign/scale tests; time alignment, confidence and sample size validation; no guarantees of future loss.
- **Learn:** distributions, tail estimation, diversification, covariance, risk model assumptions, backtesting.

### Q7 — Calibration and optimization (advanced, ~3–4 weeks)

- [ ] Fit simple volatility parameterization using least-squares objective and constraints.
- [ ] Residual diagnostics, sensitivity to initial guess/market quotes, convergence/failure state; compare held-out inputs.
- [ ] API + fitted-vs-observed plots, objective and solver metadata.
- **Done:** recover known synthetic parameters within stated tolerance; prove invalid/nonidentifiable fit is explicitly surfaced.
- **Learn:** optimization, objective choice, ill-conditioning, model risk.

### Q8 — Advanced derivatives models (stretch, ~4–8+ weeks)

- [ ] Binomial and optional trinomial trees with convergence vs BSM.
- [ ] American options, early exercise and numerical Greeks; test American >= corresponding European when assumptions consistent.
- [ ] Stochastic volatility/Heston exploration only after model competence, with independent validated benchmark and limitations.
- **Done:** verified model comparisons; optional experiments can remain research notebooks; do not claim complete models if unfinished.
- **Learn:** lattice recursion, early exercise, discretization, stochastic vol and calibration.

### Q9 — Market microstructure (optional specialization, separate decision)

- [ ] Simulated/authorized trade and quote data, order-book snapshots, spread, VWAP/TWAP, realized/intraday volatility and liquidity metrics.
- [ ] Define sequence, timestamp and missing-event semantics; no live brokerage/order routing.
- [ ] Consider Kafka/WebSocket only if measurable reason; document dependency and demo.
- **Done:** fixture-driven analytics, correct event sequencing, explicitly simulated/limited coverage.

### Q10 — Performance and production engineering (start simple baseline at Q1; mature ~3–5 weeks)

- [ ] JMH microbenchmarks: named workload, warmup/forks, JVM, hardware, sample size, mode; do not confuse microbenchmark with HTTP latency.
- [ ] JFR/profile CPU and allocations; compare sequential vs parallel, p50/p95/p99 service latency under documented workload, throughput, memory.
- [ ] Regression benchmark summaries and measurement uncertainty; tests for thread safety, immutable engine and bounded request sizes.
- [ ] Baseline → hypothesis → change → correctness check → rerun under same conditions; no invented improvement or resume metrics.
- [ ] Local Docker build/compose, health check, logs, architecture diagram, model/API reference, demo fixtures, CI and tagged release.
- **Done:** repeatable benchmark command/results, risk/accuracy tradeoffs explained, demo from clean checkout.

## 9. Engineering rules: Java, Spring, Python, UI

- Name classes by domain responsibility; use meaningful methods and clear parameters, Java records for immutable value objects, interface only when multiple implementations or a clear boundary exists. Favor composition. Avoid 20 patterns for one calculator.
- Use package-by-feature and layered boundary: controller → use-case service → pure engine. No service locator, global mutable state, hidden clock/randomness; inject clock/seed or explicit inputs for deterministic behavior.
- Exceptions for invalid state/input; domain validation independent of HTTP; DTO validation supported by Jakarta Bean Validation where useful; error handler maps errors consistently.
- Use repository abstraction only for actual persistence. No empty repository/entity packages for stateless calculations. If PostgreSQL added use migrations, integration test real DB, credential env vars.
- Python uses typed functions, package + pytest, notebook only as exploration. Export frozen fixtures with input conventions, generator/seed/version; compare with Java independent of same implementation.
- TypeScript strict, explicit typed API clients; validate server shape where appropriate, no any by default. Components small and feature-local; charts present values from API. Accessible controls, error/empty/skeleton states and test IDs only when necessary.
- Single formatting approach per ecosystem, no generated boilerplate/diff noise; meaningful docs and comments explain WHY/units rather than repeating code. No leaked personal CSV or credentials in config, logs, fixtures, screenshots, commits or prompts.
- Prefer small PRs with issue ID, scope, acceptance criteria, tests, screenshots only when UI changed, assumptions/tradeoffs. Do not commit secrets, target/, node_modules/, IDE workspace XML, caches or unrestricted data.

### 9.1 Test matrix

| Layer | Required checks |
|---|---|
| Engine unit | Known reference prices, property/invariant tests, parity, signs, finite differences, invalid inputs and boundary limits |
| Solver/simulation | Known IV round-trip, bracket/zero vega/failure, reproducible seeds, statistical accuracy with documented tolerance |
| Research | Independent reference results, deterministic fixture generation, mismatch report |
| API integration | Happy request, invalid input, units, metadata, JSON schema, error shape, limits, cross-repo contract |
| UI | Render sample response, field validation, loading/error/nonconvergence, labels/units, sample end-to-end |
| Reliability | Deterministic requests, concurrency/thread safety, payload limit, no sensitive logs |
| Perf | Instrumented baseline, power/warm-up assumptions, environment, reproducible runs; avoid brittle timing CI unless controlled |

Use relative/absolute tolerances justified by magnitude, not arbitrary wide thresholds. Never change tolerances simply to turn a failing test green. Include negative tests. No network/API keys required in regular CI.

### 9.2 Runbook baseline (commands to validate once scaffold exists)

```bash
./mvnw clean verify
./mvnw -pl quant-api -am package
java -jar quant-api/target/<actual-built-boot-jar>.jar
# separate terminal
cd quant-ui && npm ci && npm run dev
# tests
npm run test
npm run build
# research
cd ../research-python && python -m pytest
```

Commands are proposed, not asserted to work now; update README and AGENTS.md after verified scaffolding. Docker Compose adds only necessary services. Pin and lock dependencies. Set environment examples with no secrets. CI runs Maven verify, UI lint/type check/test/build, Python pytest when directories exist.

## 10. Vibe coding + learning protocol

**Default 5-hour week:** 45 min read financial/engineering concepts; 45 min design and acceptance criteria; 2h guided implementation; 1h debugging/testing and code review; 30 min notes/demo/commit. If week is short, shrink scope, not verification.

**Every issue workflow**
1. Ask agent to read AGENTS.md and this spec's phase + inspect repository; identify existing state and affected files. No changes in plan-only step.
2. Haseem explains inputs/output, class boundaries, desired tests and one tradeoff in plain language. Agent identifies gaps and proposes minimal plan.
3. Approve small implementation. For finance/math first manually work one reference example; write or meaningfully review core algorithm/test. Agent can generate shell, boilerplate, DTOs, charts, fixtures and repetitive code.
4. Run relevant tests/build; inspect diff and failures. Ask agent to explain code flow from UI → controller → DTO → service → engine → output. Trace one data item. No green claim without actual output.
5. Haseem optionally implements a variation manually (new edge test, model, method, use-case) and answers interview questions. Keep learning notes with decisions and follow-up.
6. Commit scoped changes; update only verified checkboxes/status and architecture/model/API docs; record new assumptions in ADR.
7. Use this ChatGPT project for finance explanations, high-level feature/design research, code-review questions and roadmap updates; use local agent for file edits/test execution. The repo is canonical, not a chat transcript.

**Learning ownership**

| Must understand and be able to implement/explain | AI can accelerate |
|---|---|
| BSM and Greeks, IV iteration, validation, portfolio aggregation, VaR/ES, simulation, tradeoffs | Repetitive DTOs, UI layouts/chart plumbing, fixture builders, doc formatting |
| Java OOP, interfaces, records, generics, exceptions, Collections, streams, concurrency | Scaffold Maven modules, basic Spring config, boilerplate adapters |
| REST/HTTP, service layering, testing, dependency injection, latency analysis | CI YAML, Docker setup after reviewing, test scaffolding |
| Numerical assumptions, tolerances, invariants and failure modes | Suggest edge cases, run test commands, inspect diffs |

**Example prompt for a coding session**

> Read AGENTS.md and QUANTLAB_MASTER_SPEC.md sections 5–6 and Q1.1. Inspect current repository. Do not edit yet. Explain how you would implement the smallest pure Java European BSM pricer and validate known outputs, boundaries, and parity; show files and tests and ask me to choose any material design changes. After approval implement only Q1.1, run relevant tests, report results and diff summary, explain the calculation and one failure mode. Do not start Greeks, UI or new infrastructure.

## 11. Agent bootstrap (copy this short block into repo-root AGENTS.md)

```markdown
# QuantLab agent instructions

- Read QUANTLAB_MASTER_SPEC.md, especially the requested phase and relevant API/model sections; inspect repo and git status before changes.
- Work on one explicit issue. Start with a plan, identify assumptions, and wait for approval if changing scope, architecture, schema, API semantics or model assumptions.
- Keep the Java quant engine pure, independent of Spring, Instavest, network, UI and persistence. API/DTO mappings stay in quant-api. Do not duplicate quant logic in UI or Python runtime.
- Validate numerical outputs against independent reference, test boundaries and documented units. Never invent results, benchmarks, live prices, or mark tasks complete without tests.
- Use Java 21, Maven Wrapper, Spring Boot REST, TypeScript strict. Run ./mvnw verify and relevant UI/Python checks after changing affected modules; use commands actually present in README.
- No secrets, real financial statements, employer code/data, or unlicensed assets. Keep endpoints local by default. Do not add infrastructure, dependencies or breaking contracts without justification.
- Explain algorithms and tradeoffs in review; list changed files, test outcomes, and remaining risks. Update spec/checklist/ADR only for verified decisions/results. Never push or deploy without instruction.
```

This is intentionally short: long master spec is read on demand. A coding-agent skill can be added later for repeated workflows (model validation, API tests, release checklist), not needed for foundational work.

## 12. Documentation, demos and resume evidence

For every implemented model create docs/model-documentation/<model>.md: objective, mathematical assumptions, equations, inputs/units, edge cases, reference, tests, runtime/error tradeoffs, known limitations. Link from README. Record architecture choices as ADRs (context, options, decision, consequences, revisit trigger).

**Release evidence:** clean local setup, sample payloads and inputs, screenshots/demo, OpenAPI contract, architecture + integration diagram, reference validation table, test output, performance report (hardware/JVM, workload, method). CI branch status; tagged milestones (e.g., v0.1-alpha, v0.2-options, v1.0-poc) only when verified.

**Potential resume bullets after work exists:**
- Implemented Java 21 derivatives pricing and analytical Greeks with independently validated IV solvers and explicit convergence diagnostics.
- Built portfolio sensitivity aggregation and full-repricing scenario engine with Greeks-based P&L attribution.
- Implemented seeded Monte Carlo methods and variance reduction; benchmarked numerical accuracy and throughput under documented workloads.
- Published versioned Spring Boot quantitative API integrated by independent financial analytics platform; documented assumptions and tested contracts.

Use actual measured counts/accuracy/latency later; do not claim proposed features.

## 13. Initial backlog, decisions and status

| ID | Status | Next action / decision |
|---|---|---|
| Q0.1 | TODO | Create two sibling folders/repos; put this spec and short agent instructions in QuantLab |
| Q0.2 | TODO | Choose Maven, Java 21 toolchain, verify on laptop; pin compatible Spring Boot version |
| Q1.1 | TODO | Implement independent BSM pure engine with reference vectors and validation |
| Q1.2 | TODO | Greeks conventions and finite difference tests |
| Q1.3 | TODO | Versioned endpoint + OpenAPI |
| Q1.4 | TODO | Minimal original pricing workbench |
| Q2–Q10 | TODO | Re-plan after prior gate |

**Unresolved questions:** exact JDK distribution, Maven artifact coordinates, financial data source licensing/availability, normal CDF implementation/library, storage needs for saved runs, chart/table library versions, which advanced instruments are worth the time, eventual QuantLab API integration readiness, preferred benchmark laptop/JVM. Resolve as each issue requires. Source strategy included Q5–Q10 as extensions; Q9 optional and Q10 is a cross-cutting priority, not a reason to delay correctness.

**Changelog**
- 2026-12-27 v0.1: consolidated two-repo strategy, phase gates, proposed API details, original UI design direction, execution/learning rules; no code implemented.

## Repository environment and publication addendum — 2026-12-27

The original Q/V milestones and full long-term feature scope above remain intact. The original calendar was indicative, not a fixed commitment. Accelerating implementation with Codex never replaces testing, numerical and accounting correctness, and explaining the code.

### Public GitHub
The repositories are public. Use synthetic demo data, licensed content and original visual assets only. Never commit employer code/data, personal brokerage/bank exports, account identifiers, database backups, secret tokens, passwords, private .env files or proprietary third-party UI/assets. Review staged changes and preserve secrets outside Git; removing a secret from a subsequent commit does not erase public history. Keep QuantLab and Instavest independent, communicating only through documented versioned APIs.

### Two Windows computers
The Windows desktop and Windows laptop are independent development environments with the same GitHub account, regardless of their Microsoft accounts. MacBook is for ChatGPT/Codex web views only. All builds must remain compatible with IntelliJ IDEA Community, even while Ultimate is licensed. Use Java 21 and Maven Wrapper (mvnw.cmd), PowerShell-first setup commands, repository-relative paths, standardized .gitattributes/.editorconfig, and pinned Node/Python/build dependencies once scaffolded. WSL2 is optional. GitHub syncs committed code and docs, not uncommitted edits, IDE sessions, local Docker volumes or local Codex conversations. Pull before work, commit/push before switching devices.

### PostgreSQL, Docker and Flyway
Run Java/Spring Boot and React natively for easier IDE debugging. Instavest uses free PostgreSQL in Docker Compose (pinned version, localhost port, named volume) and Flyway Community versioned migrations through Spring Boot. Flyway runs without IntelliJ Ultimate. Deterministic synthetic seed scripts reconstruct demo data on either PC; actual DB rows and volumes remain independent. Use free pg_dump/pg_restore with secure transfer outside public Git when an exact backup is needed. No paid cloud infrastructure required. QuantLab early phases do not require PostgreSQL or Docker.

### Living repository docs
Master specification = full scope, architecture and decisions. AGENTS.md = concise agent rules. docs/deliverables/ = one detailed active Q/V milestone specification, with goals, components, API/DB/UI/math or accounting detail, test cases, acceptance gates and learning outcomes. PROGRESS.md = factually verified state. docs/decisions/ = material ADRs. Documentation bootstrap is NOT evidence that applications, Docker, CI, tests or databases have been built.

Repository: https://github.com/HaseemArshad/quantlab. Status: documentation-only, implementation unverified.
