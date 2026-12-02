# Agent instructions

<!-- engineering-rules:start -->
## Engineering rules (managed – see github.com/davidecundo/engineering)
- The default branch is protected: never push to it directly. Work on a short-lived branch (`claude/<topic>`, `codex/<topic>`, `feat/<topic>`), open a PR; it merges only when CI is green.
- Before every commit run this repo's typecheck, lint and tests.
- Small PRs, one topic each. Never change the default branch or repo settings, never use `gh pr merge --admin` or bypass rules.
- New framework, hosting, database or job runner: propose an ADR in davidecundo/engineering first.
- No secrets in code, commits, issues or PRs. No manual production deploys.
- Code, comments, commits and PR texts in English.
<!-- engineering-rules:end -->
