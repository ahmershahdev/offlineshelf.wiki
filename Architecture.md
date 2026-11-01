# Architecture

```
browser --> nginx (web) --> Flask API --> MariaDB
                               |
                               +--> Redis queue --> RQ worker --> Wikimedia APIs
                                         ^
                               scheduler + (hourly)
```

| Code | Role |
|---|---|
| `backend/app/core/` | List logic: the four builders, combinations, title normalising. Plain Python, 100% branch coverage |
| `backend/app/wiki/` | The only code that calls Wikimedia: User-Agent, maxlag, retries, continuation |
| `backend/app/jobs/` | Builds, exports (HTML and ZIM), emails, schedules, stalled-job recovery |
| `backend/app/api/` | Flask blueprints; the contract is `docs/openapi.yaml` |
| `frontend/` | React, TypeScript and Tailwind; prerendered public pages and the `/app` client |

Key rules: titles and IDs only, never article text in the database; a failed build never replaces the last good version; every input has a limit. Details and every decision: [docs/architecture.md](https://github.com/ahmershahdev/offlineshelf/blob/main/docs/architecture.md); the core interface: [docs/core-contract.md](https://github.com/ahmershahdev/offlineshelf/blob/main/docs/core-contract.md).
