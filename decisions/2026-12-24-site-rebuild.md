# The site rebuild, and a daily DorkGraphs post

Made Dec 24, 2026, in the Lab Site Project, after a study of 13 lab and studio sites and the site's own code. Approved by Garrett on Dec 24.

| Decision | Reason |
| --- | --- |
| The menu is Work, Latest, Thoughts, About. Latest lists everything the lab has published, newest first | The labs worth learning from run on a dated stream of work. Ours was a list of projects |
| Fir, slate and moss may fill whole sections. Rust stays on the signup button | More color without a new palette |
| Drafting notes show on previews only, never on the live site | `[VOICE PENDING]` was printing on nearly every live page |
| Notebook entries cover what the agents did, what the founder checked, AI spend and what broke. No hours | Hours were retired on Nov 25 ([decision](2026-11-25-status-not-hours.md)). PRINCIPLES.md principle 2 is changed to match |
| Congress Cards shows a blank sample card until the LLC and insurance are in place | No real member goes on the site before then |
| AI Money Report issue 001 is published on the site in full, free | Any paywall comes after a few free issues ([launch legal](2026-11-24-launch-legal.md)) |
| Each day the DorkGraphs run makes charts, it creates a post on the site showing them, at `/dorkgraphs/daily/<date>` | Garrett, Dec 24: the charts were being made every day and shown nowhere |
| The run opens the post as a pull request, and Garrett's yes publishes it. Sensitive topics are left off unless he names them | A human approves anything public (principle 5). Whether daily posts publish without his yes is his to decide; until he does, they wait |
| The registry gains three public fields: `question`, `stage_note` and `next_up` | The site shows each project's question and where it stands |

## Supersedes

- The cadence row of [2026-11-24-dorkgraphs-website-first](2026-11-24-dorkgraphs-website-first.md) for daily chart posts. Full reports keep their own cadence.

## Follow-up

- Garrett writes one `question` per project.
- lab-site: the rebuild. dorkgraphs: the daily post script and runbook v4.1.

## Added later on December 24 (Garrett, in chat)

- *(Superseded by [2026-12-27-project-formats](2026-12-27-project-formats.md): issues are weekly.)* **DorkGraphs is a daily post, tracked by date.** Each day has one entry titled `12/24/2026 - DorkGraphs`, shown as a slideshow with each chart beside its explanation. Single reports sit in the day they were published and keep their own pages. This replaces "one full report a week" as the site's structure.
- **The Denver tool works on the site itself**, at `/denver`, on its project page and on the home page. The lab's Worker serves it from its GitHub Pages build in code, which carries out [2026-11-25-denver-stable-url](2026-11-25-denver-stable-url.md) without a separate Cloudflare route. Merging the lab-site pull request is his approval of that change.
