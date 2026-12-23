# Local files: what to keep, what to delete

Most of this folder's size is not in git. Check this list before cleaning up.

The private repo `AltarBeastiful/partition-player-private`, cloned next to this one, backs up the "cannot be rebuilt"
list and Claude Code's project memory. Run `./sync.sh backup` there after changing any of them.

## Keep: cannot be rebuilt

- `.scratch/`: specs and tickets. Not in this repo.
- `data/`, `backend/data/`: the user's own scores.
- `backend/tests/data/`: test fixtures. Not in this repo.
- `bench/out/songs/voice_piano/scans/`: the PDFs are downloaded by hand from IMSLP (see `bench/songs/pin_scan.py`).
- `bench/out/model/rec*.json`: recorded model answers. Recording them again costs money.
- `.maestro/playbooks/*/Working/`: untracked baselines and logs. Ask the user before deleting.

## Keep: rebuildable, but slowly or not exactly

- `.venv-oemer/`: the benchmark's Python (verovio, music21, cairosvg), despite its name. Pinned in `bench/requirements.lock`.
- `bench/out/songs/`, `bench/out/chords/`, `bench/out/lyrics/`: pages and run outputs. A run costs about
  20 s of recognition a page, and scoring, review and `replace.py` read its outputs.
- `backend/.venv/`, `frontend/node_modules/`: needed to work on the project.

## Safe to delete

- `__pycache__/`, `.pytest_cache/`, `frontend/dist/`, `*.log` at the root.
- `bench/out/**/homr_input.png` that is byte-identical (`cmp`) to `../preprocessed.png`.
- `.venv-homr/` (the first engine comparison, see `bench/RESULTS.md`).
- Git worktrees that are clean and whose branch is merged into `main` (`git worktree remove`, then `prune`).
