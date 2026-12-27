# Public GitHub repository safety

- Never commit real brokerage/bank CSV exports, account numbers, statements, personal financial data, database backups, credentials, authentication tokens, private .env, or employer code/data.
- Use deterministic synthetic demo fixtures and properly licensed content. Cite data provenance.
- Never copy proprietary brand assets or UI graphics; create original designs.
- Inspect `git diff --cached` before committing. Secret deletion in a later commit does not purge Git history; rotate compromised credentials immediately.
- Keep default local services loopback-bound, no exposed database and no cloud service/data transfers without authorization.
- Keep private dumps and source datasets outside public Git even if .gitignore excludes their paths.
