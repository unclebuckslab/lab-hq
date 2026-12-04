# The Lab Desk app is live and gets its own session

Made Dec 4, 2026, in the planning Project. Approved by Garrett on Dec 4.

| Decision | Reason |
| --- | --- |
| The Lab Desk app went live on Dec 4 at its own address on the lab's domain, behind sign-in limited to the founder | Carries out 2026-12-03-lab-admin-app. Garrett approved each Cloudflare change in chat: the sign-in rule, the database, the deploy and the address |
| The app gets its own Claude Project and its own build session, "Lab Desk", which owns the `app/` folder of lab-desk | Every other lab project has its own Project. The planning Project is for decisions, not building, and the app's next work is all building |
| The chief of staff keeps the rest of lab-desk and all lab-level decisions, including decisions about the app | One place for decisions |
| Approving from the app stays switched off until the founder says to turn it on | He has not yet seen the live pages |
| The app's handoff, deploy steps and folder rules live in lab-desk under `app/` | Private details stay out of this public repo (2026-11-25-private-out-of-public) |

## Follow-up

- `handbook/SESSIONS.md` gains the Lab Desk row in the same pull request as this entry.
- The app reads eight lab repos with a key that expires after 90 days. Renewing it is the founder's job; the Lab Desk session reminds him in mid-February 2027.
- Still open from 2026-12-03-lab-admin-app: the `handbook/AGENT_SAFETY.md` section 2 rule must be revisited in its own decision before newsletter or social publishing is built.
