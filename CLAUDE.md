## Agent skills

### Issue tracker

Local markdown under `.scratch/<feature>/`; the spec is `spec.md`, tickets are `issues/NN-slug.md`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five roles, written as the `Status:` line of an issue file. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the root. See `docs/agents/domain.md`.

### Local files

Before deleting anything untracked or ignored, read `docs/agents/local-files.md`. Run `../partition-player-private/sync.py`
before starting work and after finishing it, as that file explains.
