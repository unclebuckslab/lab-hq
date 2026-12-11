# Apify as an access route for lab data

Made Dec 11, 2026, in the Uncle Buck Laboratory Project. Garrett asked for the wiring on Dec 11; the rules below take effect when he merges this pull request.

| Decision | Reason |
| --- | --- |
| Apify is an access route, like the Internet Archive: it fetches from the original publisher, and the publisher stays the credit and the `sources.yaml` record | A scraper is never the source a figure is credited to |
| First wiring: Google Trends into DorkGraphs (leads), the Website Content Crawler into the AI Money Report (proposed rows for private deals), and Rotten Tomatoes plus Google Trends into a private forecasting project. This replaces the Dec 10 planning note that limited Apify to two projects | These are the highest-impact uses found in the Dec 10–11 review ("Apify top picks for the lab: impact simulation"), and Garrett asked for all of them on Dec 11 |
| Merging a pipeline's PR approves its scheduled data commits as pre-authorized data refreshes; code changes still go through PRs | GOVERNANCE approval tiers |
| Scraped data is internal unless its `sources.yaml` record says `publish: true`. Google Trends stays `publish: false` until the founder settles its commercial-use question | The license questions are still open |
| One token, `APIFY_TOKEN`, held as a GitHub organization secret and in 1Password. Never in a file, a chat or a log | One secret to rotate; matches SECURITY_BASELINE |
| Every Apify pipeline pins its actor, caps items and run time, fails closed (skips with a clear message when the token is missing, never writes empty data as ok), and saves dated snapshots it never overwrites | The Nov 25 review's "quiet failure became a public one" risk |
| Every actor is test-run once before a pipeline depends on it; niche actors keep a documented fallback | Many store actors have a handful of users |
| Apify MCP: Garrett connects the Apify connector in Claude (OAuth) for chats. Repos carry a `.mcp.json` that exposes Apify's docs and at most the pinned actors that repo uses, never the tool that runs any actor, so a session can't spend outside a pipeline's caps or pull web text into a session with write tools | Red-team review on Dec 11 found the open actor tool bypassed every cost cap |
| Spending starts on Apify's free plan ($5 a month, hard stop). Moving to a paid plan is a founder decision | MONEY_RULES |

## Follow-up

- Each project PR (dorkgraphs `apify-google-trends`, ai-money-report `apify-website-crawler`) is reviewed and merged by the founder. After merge, its `sources.yaml` pipeline path is updated to the real one.
- Founder: confirm the Google Trends commercial-use question and the tier for `company-newsrooms`.
- The Apify MCP connector follows SECURITY_BASELINE section 5: it is used for reading and test runs, not for unattended tasks without approval.
