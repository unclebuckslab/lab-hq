# The Lab Desk app

Made Dec 3, 2026, in the planning Project, after an audit of every lab repo the same day. Approved by Garrett on Dec 3.

| Decision | Reason |
| --- | --- |
| One private app is the founder's home base: where every project stands, what needs him, the work to review, where the work lives, and what it costs | The Lab Desk page was hand-updated and has been frozen since Nov 24. The generated `STATUS.md` from 2026-11-25-one-founder-desk was recorded and never built |
| It is a full app on the lab's Cloudflare account, behind sign-in, built with Claude. It is not a Claude artifact | It has to hold a sign-in, keep a record of every approval, and act on an approval |
| Approvals are in from the first version. It extends the phone review page into the single approval surface. Every approval is logged. Code merges stay in GitHub | Carries out 2026-11-25-one-founder-desk |
| An approval can trigger publishing, added in stages: record the yes, then the lab site, then the newsletter, then social | Each stage needs more setup than the one before |
| Every publish shows exactly what goes out, asks for a second confirm, and is blocked unless the pre-publish checks pass | A mis-tap must not be able to publish |
| It updates within about a minute of a change, from GitHub and Cloudflare, with no hand-updated status | Hand-updated status is what failed |
| Every status is a plain sentence. Workflow names, run counts and error text stay out of view unless asked for | The founder runs the lab from this page, often on a phone |
| It covers the lab only. The founder's personal projects are left out | Garrett, Dec 3 |

## What a lab project is

A lab project is something made for people other than the founder, published or meant to be published under the Uncle Buck's Laboratory name. The app tracks three groups.

| Group | Meaning | In the app |
| --- | --- | --- |
| Products | Public work under the lab name | Status, review, approve, publish |
| Experiments | Private work that might become a product | Status and review, no publishing |
| Lab operations | What keeps the lab running | Status and to-dos |

## Supersedes

- The `STATUS.md` and BOARD.md parts of 2026-11-25-one-founder-desk.
- The Lab Desk parts of 2026-11-24-one-record.

## Follow-up

- Repos: lab-desk (the app, under `app/`), lab-hq (this record).
- The app's catalog, including which projects are experiments, lives in private lab-desk until the registry's private fields move there (2026-11-25-private-out-of-public). The public registry is not changed by this decision.
- `handbook/AGENT_SAFETY.md` section 2 says no agent holds credentials for email sending or social posting. Publishing stages 3 and 4 need that rule revisited in their own decisions before they are built.
- `handbook/SESSIONS.md`, `GOVERNANCE.md` and `SYSTEM_OF_RECORD.md` still describe BOARD.md, the Lab Desk page and the Founder Desk queue. They are corrected in the handbook cleanup (2026-11-25-handbook-cleanup).
