# Report Worker

The in-game **Feedback**, **Report a bug** and **Report this error** buttons send
reports to a small **Cloudflare Worker** (`server/report-worker/`). The worker
files each report as a GitHub issue labelled `anonymous`, so players don't need a
GitHub account. It runs on Cloudflare's free plan, which allows 100,000 requests a day.

It is not part of the release zip.

## Setup (once)

You need [Node.js](https://nodejs.org) and a free Cloudflare account. Run these
commands in `server/report-worker/`:

1. `npx wrangler login`
2. `npx wrangler kv namespace create REPORTS`, then copy the printed `id` into `wrangler.toml`.
3. Create a **fine-grained GitHub token**:
   - Repository access: only `Eternum-IC`
   - Permissions: **Issues: Read and write**, nothing else
   - Expiration: as long as allowed. **Note the date**, because reports stop when the token expires.
4. `npx wrangler secret put GITHUB_TOKEN` and paste the token.
5. `npx wrangler secret put SALT` and type any long random text.
6. `npx wrangler deploy`. It prints the worker's address.
7. Put `<address>/report` into `REPORT_URL` in `ui/report.rpy`, then commit and release.
8. On GitHub, create the labels `anonymous` and `feedback`.

To **renew the token**, create a new one and repeat step 4.

## Test

```
curl -X POST https://<your-worker>.workers.dev/report -H "User-Agent: Eternum-IC test" -d "{\"kind\":\"feedback\",\"text\":\"Test from curl\"}"
```

## Limits and privacy

- `LIMITS` in `worker.js`: 5 reports per sender per hour and 200 per day in total, plus size limits.
- The sender is stored only as a salted hash of IP address and hour, and only for one hour. Nothing else is stored.
- Text from players can't @mention anyone.

**If the worker gets abused:** lower the limits and run `npx wrangler deploy`
again. Or empty `REPORT_URL` in the next release; the game then falls back to the
GitHub issue forms, which need an account.
