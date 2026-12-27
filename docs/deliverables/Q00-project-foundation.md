# Q00 — QuantLab project foundation

**State:** PLANNED. This document is the first deliverable specification; application scaffolding and tests have not been run. Consult QUANTLAB_MASTER_SPEC.md for full scope and later milestones.

## Objective
Create a minimal Java 21 Maven multi-module workspace: pure-Java quant-engine-java, Spring Boot quant-api, runnable health endpoint and meaningful automated tests. No pricing mathematics until Q01.

## Constraints
- Windows desktop and laptop, same GitHub account, different Microsoft accounts acceptable.
- IntelliJ Community-compatible implementation; Ultimate-only functionality is optional.
- Java 21, Windows Maven Wrapper (mvnw.cmd), pinned supported dependency versions when scaffolded.
- Public GitHub: no personal financial exports, secrets, employer materials, backups or unlicensed assets.
- Quant engine must not depend on HTTP, Spring or persistence. No database/Docker in this milestone.

## Work breakdown
- [ ] Inspect both Windows environments and repository; check tool versions before choosing framework/plugin versions.
- [ ] Propose exact module/package architecture and first tests; request approval for material design decisions.
- [ ] Scaffold minimal project and build/test wrappers.
- [ ] Implement minimal local health endpoint and automated smoke test.
- [ ] Verify engine compiles/test runs independently of Spring.
- [ ] Write and execute PowerShell build/run/test commands in README.
- [ ] Run tests locally and reproduce on the other Windows PC.
- [ ] Create GitHub Actions build verification once local tests pass.
- [ ] Update PROGRESS.md and any architectural decision record with actual observed results.

## Acceptance criteria
- [ ] Clean clone builds/test-runs on Windows using IntelliJ Community-compatible tooling.
- [ ] API health responds on local port and relevant tests pass.
- [ ] Project docs describe only verified commands and versions.
- [ ] Pure calculation engine has no Spring/DB dependency.
- [ ] Public repository contains no private data or secrets.

## Learning objectives
Maven/Java module ownership, Spring Boot startup, dependency boundaries, test strategy, local environment consistency, Git/CI and debugging.

## Initial Codex task
Read AGENTS.md, QUANTLAB_MASTER_SPEC.md, PROGRESS.md, docs/setup/WINDOWS_DEVELOPMENT.md, and this document. Inspect Git status and available Windows tools. Propose the smallest Q00 implementation plan, specific files, dependencies, tests and risks. Do not expand to later Q/V milestones without approval.
