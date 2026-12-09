# Security baseline

The lab's minimum security setup. Every project starts from it; every item can be checked by looking at a file or a setting. Written from the December 9, 2026 audit ([decision](../decisions/2026-12-09-security-baseline.md)). Where this file and another handbook file differ, the stricter rule wins.

The starter files are in [templates/project/](../templates/project/). Findings are named by category only; details stay in the private audit reports.

## 1. Repo hygiene

Every repo has these on day one.

- [ ] `.gitignore` covers `.env`, `.env.*`, `.dev.vars`, `*.pem`, `*.key`, `node_modules/`, and data dumps and local databases (`*.sqlite`, `*.db`, `*.dump`). The template has the full list. If the repo already has one, merge; don't replace.
- [ ] `SECURITY.md` says how to report a problem privately.
- [ ] `.github/CODEOWNERS` covers `.github/`, `.claude/`, `CLAUDE.md` and `SECURITY.md`, so the files that steer agents can't change without the owner's review.
- [ ] `.github/dependabot.yml` covers `github-actions` plus each package ecosystem in use (`npm`, `pip`).
- [ ] Dependabot alerts and security updates are on. On public repos, secret scanning and push protection are on too.
- [ ] Blank issues are off on public repos.
- [ ] Main is protected where the plan allows it: pull request required, no force push, no deletion. Where the plan doesn't allow it (private repos today), the rule is held by habit; say so in the repo's decision log.

## 2. GitHub Actions

- [ ] Every workflow declares the narrowest `permissions:` it needs, at the top (`contents: read`) and raised per job, never per workflow. A workflow with no `permissions:` block fails review.
- [ ] Every job sets `timeout-minutes`.
- [ ] Third-party actions are pinned to a full commit SHA with the version in a comment. First-party `actions/*` are pinned too; `dependabot.yml` keeps the pins current.
- [ ] Never put `${{ github.event.* }}`, `${{ inputs.* }}`, `${{ github.head_ref }}`, `${{ github.ref_name }}` or any step output built from them inside `run:`. Pass them through `env:` and quote the variable. This covers issue titles and bodies, branch names, workflow inputs and file names.
- [ ] No `pull_request_target`, and no `issue_comment` trigger that runs code with secrets.
- [ ] Workflows started by public issues check that the author is the owner or a collaborator before doing anything.
- [ ] A scheduled job that commits to `main` is listed as a pre-authorized data bot ([GOVERNANCE](GOVERNANCE.md), approval tiers) and writes only to its data folders. Anything else pushes to a data branch or opens a pull request. A job that commits is the only job with `contents: write`.
- [ ] Jobs that hold a secret don't run on code from forks, and don't print the secret or run with `set -x`.

## 3. Secrets and tokens

- [ ] Files hold secret names only, never values. Values live in GitHub Actions secrets, Cloudflare secrets and the password vault.
- [ ] Every token is fine-grained, scoped to as few repos as possible, and expires within 30 days ([GOVERNANCE](GOVERNANCE.md), credentials). A longer lifetime needs a decision entry.
- [ ] Every token's expiry date (never its value) is listed in `lab-desk/token-expiry.md`.
- [ ] Who holds what: the founder holds the password vault and every account login. Agents hold only the tokens a task needs, read-only by default. Workers hold only the secrets their own code reads.
- [ ] If a key leaks: rotate it first (issue a new one, update the secret store), then remove the old one and the leaked text. Treat anything that was ever pushed as exposed, even if the commit is deleted. Note it in the project's decision log.
- [ ] Spend caps are set where the provider allows them (Anthropic Console, Cloudflare budget alert).

## 4. Public and private

Before any repo goes public, all of these are true.

- [ ] No personal data: no home address, phone, family details, or personal email.
- [ ] No personal bets, trips, plans, holdings, balances or other money details.
- [ ] No employer material: no names of clients, accounts, figures or internal knowledge.
- [ ] No secrets, and the full git history has been scanned, not just the current files.
- [ ] No private plans in handbook or instruction files. Agent instruction files in public repos are public.
- [ ] The commit author email is the GitHub noreply address on every commit. Turn on "Keep my email addresses private" and "Block command line pushes that expose my email" before the first commit; git history can't be cleaned afterward without rewriting it.
- [ ] A contact address shown on a public page is one made for that purpose.

Personal projects stay out of lab repos, and private data stays out of public ones ([2026-11-25-private-out-of-public](../decisions/2026-11-25-private-out-of-public.md)).

## 5. Connectors and unattended tasks

- [ ] Any connector tool that moves money, trades, sends email or posts to social media is set to "Always ask" for every unattended or scheduled task.
- [ ] Scheduled tasks get read connectors only, unless the task's issue says otherwise and the founder has approved it.
- [ ] No key for money, trading, email sending or social posting goes into a repo, a Worker or an app ([AGENT_SAFETY](AGENT_SAFETY.md), least privilege). Where a Worker has a send binding, it is listed with its owner and purpose in the project's handbook.
- [ ] Brokerage connectors are used read-only. Order and approval tools are never called.

## 6. Cloudflare

- [ ] Every private hostname sits behind Cloudflare Access with a named-person policy. No "Everyone" or bypass rules. Access sessions are 24 hours to 7 days.
- [ ] `workers.dev` and preview URLs are off on every Worker that isn't meant to be public. A Worker with a preview URL that's on is covered by an Access app.
- [ ] No public staging Workers. A staging Worker either has a custom hostname behind Access or doesn't exist.
- [ ] SSL mode is Full (strict). Minimum TLS version is 1.2. HSTS is on. DNSSEC is on.
- [ ] SPF, DKIM and DMARC are set on the root domain, and on any subdomain that sends mail. If the root sends no mail, SPF is `-all` and DMARC is `p=reject`. Check what sends mail as the root before publishing either.
- [ ] Public forms and signup paths have a rate limit or a bot check before they open.
- [ ] Two-factor is on for the Cloudflare login, the GitHub account and the password vault. A hardware key where it's offered.
- [ ] A Worker's `ACTIONS_ENABLED`-style switches stay off until the founder turns them on.
- [ ] Every Cloudflare change is made by the founder, or by an agent after a yes in chat, one step at a time.

## 7. Untrusted text

- [ ] Anything that reads untrusted text (web pages, filings, emails, outside issues, scraped data, job postings) has read tools only and returns schema-checked output. Readers never get tools that write, run commands or send ([AGENT_SAFETY](AGENT_SAFETY.md), section 1).
- [ ] Scraped data is quarantined: a check at pull time flags fields that read like instructions to an AI ("ignore", "you are", "never refer to") and sets those rows aside before anything else reads them. Flagged text is reported, never followed.
- [ ] Text from a public page is escaped before it's rendered, and links are checked for `https://` before they're used.
- [ ] Browser-driving agents never read untrusted pages and hold write access to databases or accounts in the same session.

## 8. New-project checklist

One page. Run it when the repo is created, before the first agent works in it.

1. [ ] Copy `templates/project/` in, including `.gitignore`, `SECURITY.md`, `.github/dependabot.yml`, `.github/CODEOWNERS` and `.github/workflows/security.yml`.
2. [ ] Merge the template `.gitignore` with any existing one.
3. [ ] Pin every action in every workflow to a full commit SHA. Check each has `permissions:` and `timeout-minutes`.
4. [ ] Search workflows for `${{` inside `run:` and move each into `env:`.
5. [ ] Turn on Dependabot alerts and security updates. If public, turn on secret scanning and push protection.
6. [ ] Protect `main` if the plan allows. If not, record "pull requests by habit" in the decision log.
7. [ ] List each secret by name in the project handbook. List each token's expiry in `lab-desk/token-expiry.md`.
8. [ ] If any job commits to `main`, add it to the pre-authorized data bot list.
9. [ ] Decide public or private. If public, run section 4 in full.
10. [ ] If it has a hostname, put it behind Access (private) or add rate limits (public), and turn off `workers.dev` and previews.
11. [ ] Any agent that reads outside text gets read tools only.
12. [ ] Commit author email is the noreply address.

## 9. Quarterly review

Run in the first week of January, April, July and October. Record the result in the weekly briefing and any change as a decision entry.

1. [ ] Every repo: Dependabot and secret-scanning alerts open, and any older than 30 days.
2. [ ] Every workflow: `permissions:`, `timeout-minutes`, SHA pins, no `${{` in `run:`. Compare with the last review.
3. [ ] Scheduled jobs that commit to `main` match the pre-authorized list.
4. [ ] Every token: expiry within 30 days, scope still the narrowest, listed in `token-expiry.md`. Remove tokens nobody uses.
5. [ ] Secret scan of full history on every public repo.
6. [ ] Public repos: re-read section 4 against what's there now.
7. [ ] Connectors: money, trading, email-sending and social tools still on "Always ask" for unattended tasks.
8. [ ] Cloudflare: list Workers, hostnames, Access apps and DNS records. Anything not in a project handbook gets an owner or gets removed. Re-check section 6.
9. [ ] Account: two-factor still on, members and outside collaborators still right, API tokens listed and trimmed.
10. [ ] Dependencies: open major-version upgrades, and anything flagged critical or high.
11. [ ] Agent files in `.claude/` and `config/agents.yaml`: tools still match each role's read or act boundary.
12. [ ] Spend caps still match what the founder intends.
