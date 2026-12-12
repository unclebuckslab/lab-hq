# DorkGraphs may use the AI Money Report's cleared sources

Made Dec 12, 2026, in the DorkGraphs Project. Garrett said to clear them in chat; this takes effect when he merges this pull request.

| Decision | Reason |
| --- | --- |
| `dorkgraphs` is added to `used_by` on six sources the AI Money Report already uses: `ecb-fx`, `warn-california`, `warn-washington`, `warn-texas`, `pjm-capacity` and `private-deals` | DorkGraphs' leads were drawing on government macro data only. Layoff notices, private AI deals and power-auction prices cover the money and work questions people are asking |
| Tiers, licenses and conditions don't change. DorkGraphs follows each record as written, including the Nov 23 WARN ruling (facts from the notices only) and reported-figure wording for the tier R sources | A source's facts live in the registry; one record serves every project |
| `nasdaq-market` (not cleared) and `company-newsrooms` (`publish: false`) are not added | DorkGraphs publishes what it charts, and neither record allows that yet |

## Follow-up

- DorkGraphs reads the AI Money Report's existing snapshots for these sources where it can, instead of pulling them a second time (2026-11-21 data-layer decision).
