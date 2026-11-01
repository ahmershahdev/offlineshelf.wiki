# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Build stays `queued` | The worker isn't running or can't reach Redis: `docker compose logs worker` |
| Build `failed`: "Gave up after 5 retries ... maxlag" | Wikimedia (often Wikidata) is lagging. The job retries after 1, 5 and 15 minutes; build again later |
| Build `failed`: "The build stopped before it finished" | The worker restarted mid-build. Build again |
| Build `failed`: "The SPARQL query timed out" | Narrow the query or add a `LIMIT` |
| Build `failed`: "more than 100,000 articles" | Lower the category depth or split the list and combine |
| Combination `failed`: "has no ready version yet" | Build the source list named in the reason first |
| Can't delete a list (409) | A combination uses it; delete the combination first |
| Monthly lists don't rebuild | `docker compose logs scheduler` should show the hourly check |
| No failure emails | `OFFLINESHELF_SMTP_HOST` is empty or the provider rejected the sender (worker log) |
| CSRF error behind a proxy | `OFFLINESHELF_SITE_URL` must match the public address exactly |
| Everyone shares one rate limit | Set `OFFLINESHELF_TRUSTED_PROXIES` to the real number of proxies |
| Export download answers 410 | It expired after 7 days; make a new one from the same version |

Health check: `curl http://localhost:8080/api/v1/health` should answer `{"status": "ok", ...}`.
