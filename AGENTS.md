# QuantLab — AI coding agent instructions

## Mission and quality bar
- Build a **resume-worthy, technically defensible fintech/quant software product**, not a code-generation demo. Prioritize real functionality, correctness, reliability, measurable performance, architectural clarity and explanations useful in interviews.
- Write **idiomatic, readable, maintainable code with minimal justified complexity**. Favor simple algorithms/data structures and standard libraries; minimize duplication, needless abstractions, dependencies, boilerplate, and excessive line counts without sacrificing correctness. Never code-golf or obscure intent to save lines.
- Follow established project conventions. Implement the smallest cohesive vertical slice that meets the active acceptance criteria. Avoid premature microservices, optional infrastructure, unrelated redesigns or future milestone features.
- Production-style UI is required: responsive layouts, accessible semantics, consistent design system/tokens, purposeful charts/tables, correct financial/quant units, and loading/empty/error/success states. Keep UI behavior testable and do not overbuild visuals before working data paths.

## Token, time and tool efficiency
- Treat context, model usage and user review time as limited. **Read only the files necessary for the current task**: this AGENTS.md, current milestone, relevant PROGRESS.md section and relevant master-spec sections; use targeted search before opening long files. Read the full master spec when entering a new phase or resolving architectural decisions, not repeatedly after every trivial edit.
- First inspect existing code and tests; reuse patterns. Make a short implementation plan, then work incrementally. Avoid repeating explanations, dumping huge file contents, exploring unrelated folders or re-running unchanged expensive checks.
- Prefer focused file edits and focused tests during iteration; run the appropriate broader regression suite once before considering a milestone complete. Do not skip necessary tests to save tokens.
- No speculative tasks, gratuitous dependency upgrades, excessive comments, redundant documentation or giant rewrites. Ask clarifying questions only for consequential ambiguity; otherwise state a reasonable assumption and proceed.
- Responses to the owner: **brief summary, changed files, tests actually run and results, remaining risks, next small action**. Do not paste full files or verbose reasoning unless requested.
- Use low-cost/reasoning-light modes for straightforward edits when selectable; use deeper reasoning for mathematical correctness, architecture, concurrency, security and difficult failures. AGENTS.md itself cannot control account usage or model billing.

## Workflow and progress
- Check git status before editing. Work on one scoped milestone and keep the existing full project roadmap intact. Separate proposed designs from working code.
- Update PROGRESS.md **with every meaningful implementation commit or completed step**, noting the milestone, validated change, tests and next task; update deliverable acceptance checklists only on verification. Avoid adding progress noise for formatting-only changes.
- Prefer small, reviewable, logically complete commits. Never invent test results, latency numbers, throughput, savings, feature completion or benchmark claims. Get approval before material architecture/API/accounting/numerical/security changes. Whenever working on a deliverable or task section use a new branch. Then make PRs and merge them into the /main branch. Right now we will just use feature branches and /main.
- Public GitHub: **never** commit credentials, .env, real personal financial records, proprietary third-party assets, sensitive employer code/data or private PostgreSQL backups. Review staged changes for secrets. No push/deploy unless authorized.
- Work on two Windows clones with Community-compatible IntelliJ tooling (Ultimate optional), Java 21/Maven Wrapper, PowerShell-first instructions, pinned project dependencies and repo-relative paths. Git syncs commits, not running databases or uncommitted changes.

## QuantLab-specific engineering
- Java 21: use records for immutable DTOs/value carriers where appropriate, clear interfaces, constructor injection, explicit units, numerically stable algorithms, and minimal allocations only when profiling supports optimization. Keep engine pure Java and API as adapter.
- Python validation: type hints, NumPy/SciPy vectorization where appropriate, reproducible fixtures, independent reference calculations and focused pytest coverage. Don't duplicate the Java production engine as an unrelated second implementation.
- Quant credibility: known analytical benchmarks, Greeks finite-difference checks with justified tolerances, IV convergence/bracketing, Monte Carlo reproducibility and documented p50/p95/p99 benchmarks when measured. Financial models require explicit assumptions and units.
- UI: trading/risk workbench with credible instrument controls, data tables, chart interactions, loading/empty/error states, keyboard access, responsive layout and clear analytical units. Make it original, not a copied trading product.

## Additional repository boundaries
- Before edits: inspect git status; read QUANTLAB_MASTER_SPEC.md, PROGRESS.md, the relevant docs/deliverables/ milestone and the Windows setup guide. Plans are not implemented features.
- Work on one scoped task; propose approach, changed files and tests before implementation; seek approval for material architectural, API, financial or model assumptions.
- Keep quant-engine-java pure Java; Spring DTO/REST in quant-api; validate numerics with independent references; no PostgreSQL in Q00.
- Java 21 + Maven Wrapper, React strict TypeScript when introduced, IntelliJ Community-compatible PowerShell workflow on Windows desktop and laptop.
- Public GitHub: commit synthetic/licensed fixtures only; never secrets, private bank/brokerage exports, employer materials, local database dumps or proprietary graphics. Keep services local.
- Run real relevant tests; record outcomes and gaps. Keep status docs accurate. The explicit user request to update these AGENTS.md files authorizes this documentation commit only.
