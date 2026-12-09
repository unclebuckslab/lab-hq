# Templates

`project/` holds the starting files for a new lab project repo.

## Starting a project

1. Add the project to `registry/projects.yaml` (stage `define`) and run `python registry/validate.py`.
2. Create the repo in the `unclebuckslab` org, empty.
3. Copy everything in `project/` into it, including `.github/`.
4. Replace every `PROJECT NAME` and fill in `CLAUDE.md` first: purpose, type, playbook, point of view.
5. Follow the playbook for the project's type.

From milestone M3, the `new-project` skill does steps 1, 3 and 4.

## Security starter files

`project/` also carries the lab's security baseline ([handbook/SECURITY_BASELINE.md](../handbook/SECURITY_BASELINE.md)):

- `.gitignore`: keeps secrets, dependencies and data dumps out of git. If the new repo already has one, merge the lines in.
- `SECURITY.md`: how to report a problem privately.
- `.github/dependabot.yml`: weekly updates for Actions and packages. Delete the ecosystems the project doesn't use.
- `.github/CODEOWNERS`: asks the owner to review changes to workflows, agent files and `CLAUDE.md`.
- `.github/workflows/security.yml`: minimal permissions, a timeout, and a secret scan that uses only first-party actions. Check its SHA-pin note before the first run.

Run the baseline's new-project checklist after step 3.
