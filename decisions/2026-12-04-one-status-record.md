# One status record: the registry, read by the Lab Desk app

Made Dec 4, 2026, in the Lab Desk Project. Approved by Garrett on Dec 4.

| Decision | Reason |
| --- | --- |
| `registry/` is the one record of where each project stands: its stage, its next milestone, and each milestone's status and target date | Two records drift. The Lab Desk app had started keeping its own hand-typed dates beside the registry |
| The Lab Desk app reads the registry and keeps no status or dates of its own. Its private catalog in lab-desk holds only what can't be public: links, costs, private notes, and which milestones belong to which project | Nothing private in public repos (2026-11-25-private-out-of-public) |
| Milestones gain a `target` date, or `null` when none is set | The app needs dates to say what is coming and what is late. Launch dates are public already |
| Each project's own session keeps its milestones current in its own pull requests, as before. The app flags where the record and the work disagree: a target that passed without the milestone done, a milestone due within two weeks and not started, or one marked in progress while its code hasn't changed in ten days | A chief of staff checks the record against reality rather than trusting either alone |
| `est_hours` and `actual_hours` stay as history and are not updated | Retired by 2026-11-25-status-not-hours. Other readers of the registry are not changed by this decision |

## Follow-up

- `registry/README.md`, `registry/validate.py` and `CLAUDE.md` are updated in the same pull request.
- S2's target (Jan 8, 2027) comes from the app's earlier hand-typed date for "LLC and insurance in place". The founder confirms or changes it.
- lab-desk: the app switches to reading the registry in its next pull request.
