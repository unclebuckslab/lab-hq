# The Lab Desk app: a control-center layout and a new look

Made Dec 4, 2026, in the Lab Desk Project, after the founder's first look at the live app. Approved by Garrett on Dec 4.

| Decision | Reason |
| --- | --- |
| The app is laid out as a control center: a sidebar on every page, an Overview, and tabs for Systems, Operations, Publishing and Costs, with each project on its own page | The first version was a stack of status boxes. It showed little of how the lab is built, how the engines run, or what each part of the operation needs |
| Systems shows each pipeline left to right: where the data comes from, the engines that work it, where the founder reviews, where it goes out. A part the app can't read yet says "Not connected yet" | A map with made-up lights would be worse than no map |
| Operations groups the work by job (legal, site and infrastructure, content, marketing, money, media and research), each task held by the founder, Claude or an engine. A task is shown only if it is on record | The lab is run job by job across every project |
| The look changes to graphite with one blue-violet accent, thin dividers and list rows instead of boxes, and small status dots. It stays dark | Garrett, Dec 4: the green-on-black first version was hard to read and didn't look right. Approved from a mockup |
| Links to anything outside the app open in a new tab | Garrett, Dec 4 |
| A merge to the app's main branch deploys it automatically, the same way the lab site deploys. Preview copies stay off | Garrett connected it on Dec 4. Every change is still a pull request he merges |

## Supersedes

- The palette line of 2026-12-03-lab-admin-app's build ("matches the Forecast Desk page"). Everything else in that decision stands.

## Follow-up

- Built one pull request at a time in lab-desk: the shell and Overview first, then Systems, Operations, project pages with tabs, then Publishing and Costs.
- The app's handoff in lab-desk `app/` records the deploy setup.
