# Security baseline

Drafted Dec 9, 2026, from the six-part audit of every lab and personal repo and the Cloudflare account. Not yet approved: it takes effect when the founder merges the pull request.

## What the audit found

Counts only. Details are in the private audit reports.

| Area | Result |
| --- | --- |
| Secrets in files or history (15 repos checked) | 0 live credentials found |
| Critical findings | 0 |
| High findings | 9 across the six reports (some overlap): no protection on main for public repos, and not possible on private ones by plan; private-looking material in two public personal repos; SMS keys in a public repo run from public issues; a token longer than the 30-day rule; a build-time dependency flaw in the site; an unprotected staging Worker with a database and mail sending; no account-level two-factor enforcement |
| Medium findings | About 35: unpinned Actions, workflows with no timeout or no `permissions:` block, event text inside `run:` lines (4 workflows), scheduled jobs committing to main, missing security headers, no rate limit on signup, email-spoofing protection missing on the root domain, TLS and HSTS settings, and others |
| Low and informational | About 60 |
| Workflows | 34 checked; 1 with no `permissions:` block; 10 with no timeout; 8 of the 10 repos with workflows use unpinned Actions |
| Repos missing `SECURITY.md`, `CODEOWNERS` or `dependabot.yml` | All of them |
| Repos with no `.gitignore` or none covering secret files | Most of them |
| Dependabot alerts on | Almost none |
| Not checked | One personal repo (no access), org-level settings, Actions secret lists, account API tokens, full history of one repo |

## What this sets

| Decision | Reason |
| --- | --- |
| [handbook/SECURITY_BASELINE.md](../handbook/SECURITY_BASELINE.md) is the lab's minimum: repo hygiene, Actions rules, secrets and tokens, public vs private, connectors, Cloudflare, untrusted text, a new-project checklist and a quarterly review | Every item is checkable, and new projects start from the best structure instead of being fixed later |
| `templates/project/` carries the starter `.gitignore`, `SECURITY.md`, `dependabot.yml`, `CODEOWNERS` and a `security.yml` workflow | A new repo gets the baseline by copying one folder |
| lab-hq gets the same files, and its eval workflow passes event data through `env:` | The repo that holds the rules should follow them |
| The baseline is the rule going forward. Existing repos adopt it one pull request at a time, each by its own session | Work stays in the repos each session owns ([SESSIONS](../handbook/SESSIONS.md)) |
| Nothing in this pull request changes a GitHub, Cloudflare or connector setting | Those are founder-only |

## Still open for the founder

These are open, not decided. Each needs the founder's call; none is acted on by this pull request.

| Item | What's open |
| --- | --- |
| Robinhood and Gmail connectors | Set money, trading and email-sending tools to "Always ask" for unattended tasks, or restrict the connectors to read-only |
| Public repos exposing private data | Two personal public repos publish a bet log, bankroll rules, and trip dates with a companion flag. Keep public, make private, or publish aggregates only |
| `ao-api-staging` Worker | Confirm it is still wanted. If not, turn off `workers.dev` and previews or delete it. If so, put it behind Access |
| Two-factor and zone settings | Account-level two-factor enforcement, Full (strict) SSL, minimum TLS 1.2, HSTS, DNSSEC, SPF and DMARC on the root domain, Access session length |
| GitHub plan vs branch protection | Private repos can't be protected on the current plan. Pay for a plan that allows it, or record "pull requests by habit" for private repos |
| Token lifetime, 30 vs 90 days | GOVERNANCE says 30 days. The lab-desk token is set to 90. Reissue, or approve an exception until the GitHub App replaces it |
| Astro 7 upgrade | The site's Astro version has known advisories. Upgrade to Astro 7, or hold and note the reason |
| Signup rate limiting | Add a bot check or rate limit to the newsletter signup before signups open |
| Also open | Ruleset on lab-hq and the other public repos; secret scanning on public repos; the author-email setting for new commits; the pre-authorized data-bot list |

## Follow-up

- The `new-project` skill points at the baseline checklist in a later pull request.
- After merge, each session opens its own repo's adoption pull request from the baseline.
- First quarterly review: first week of April 2027.
