# Contributing

The full guide is [CONTRIBUTING.md](https://github.com/ahmershahdev/offlineshelf/blob/main/CONTRIBUTING.md). In short:

1. Open an issue for anything bigger than a small fix.
2. `cp .env.example .env && npm run dev` for hot reload (needs Docker, uv and Node 24).
3. Run the same checks as CI: Ruff, mypy and pytest in `backend`; lint, typecheck and Vitest in `frontend`.
4. Tests use MariaDB and Redis, never SQLite, and never call live Wikimedia APIs (recordings and fakes instead). `backend/app/core` stays at 100% branch coverage.
5. One change per pull request, branches `feat/`, `fix/`, `docs/`, `chore/`, short imperative commit messages.

Security issues: [SECURITY.md](https://github.com/ahmershahdev/offlineshelf/blob/main/SECURITY.md), never a public issue.
