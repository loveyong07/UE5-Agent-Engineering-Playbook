# Publishing the Repository

The public repository is `loveyong07/UE5-Agent-Engineering-Playbook`, with `main` as its default branch. The initial English README has already been committed. The first full-content commit should add the remaining repository files and synchronize the README with this release snapshot.

## Local PowerShell workflow

After extracting the archive, open PowerShell in the repository folder and run:

```powershell
git status
git add .
git commit -m "docs: publish verified UE5 agent engineering cases"
git push origin main
```

If the remote contains commits not present locally, fetch and reconcile them before pushing. Do not force-push over an existing branch.

## Before tagging a release

- Confirm the public license decision.
- Recover the exact successful Python Root Component access expressions for `UE59-PY-001`.
- Add sanitized minimal reproduction assets where they materially improve reproducibility.
- Keep C1S explicitly scoped to single-sample Editor static placement.
- Recheck all case statuses and public references.
