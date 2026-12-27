# Windows desktop + laptop setup — QuantLab

**Status:** Planned development environment; no application build has been tested yet.

Both computers can have different Microsoft accounts. Use the same GitHub account to clone and push. The MacBook is for ChatGPT/Codex web view, not a development machine.

## Install on both Windows computers
1. Git for Windows; verify in PowerShell with `git --version`.
2. IntelliJ IDEA Community or Ultimate. Choose **Java 21 JDK** (Temurin is a suitable option); check `java -version` and `javac -version`.
3. Node.js LTS/npm for React; verify with `node --version` and `npm --version`. Pin exact version when frontend code is scaffolded.
4. Python, a project virtual environment and lockfile manager when Python modules begin; verify `python --version`.
5. Codex CLI using OpenAI's current official Windows setup instructions, signed into the same ChatGPT account. Use the IntelliJ terminal; no paid IDE plugin is necessary.
6. Docker Desktop with required Windows virtualization/WSL2 backend when PostgreSQL is needed. Verify `docker version` and `docker compose version`; no paid Docker or cloud database for personal development.
7. GitHub authentication through Git Credential Manager or GitHub CLI. Avoid storing secrets in repositories.

## Clone both repos (PowerShell)
```powershell
New-Item -ItemType Directory -Force -Path "$HOME\source\quant-projects" | Out-Null
Set-Location "$HOME\source\quant-projects"
git clone https://github.com/HaseemArshad/quantlab.git
git clone https://github.com/HaseemArshad/instavest.git
```

Open each repo in its own IntelliJ window. Read root AGENTS.md and PROGRESS.md; open current milestone. Before switching PCs, commit and push work. At the new PC, fetch/pull first. Git does not synchronize uncommitted edits, running programs or local storage.

## Proposed local ports — not running yet
| Service | Host port |
|---|---:|
| QuantLab API | 8081 |
| QuantLab UI | 5173 |
| Instavest API | 8082 |
| Instavest UI | 5174 |
| PostgreSQL host | 5433 (container 5432) |
| Ollama later | 11434 |

Use localhost/127.0.0.1 binding to avoid exposing finance services. Start Java/Spring and UI natively; Docker Compose for infrastructure when necessary.

## PostgreSQL data across computers
Instavest schema is managed by Flyway Community SQL migrations through Spring Boot, and default demo rows by deterministic synthetic seed scripts. The Compose definition and migrations sync in Git; **Docker named volumes and DB rows do not**. Use free pg_dump/pg_restore and securely transfer private backups outside GitHub only when you need identical database records. No shared/cloud database or same Microsoft account needed.

## Next action
Clone QuantLab, verify installed tools, then have Codex inspect `AGENTS.md`, `QUANTLAB_MASTER_SPEC.md` and `docs/deliverables/Q00-project-foundation.md` and propose Q00 scaffolding. Actual commands for launching/testing code must be added only after that code exists.
