# Local files: what to keep, what to delete

Most of this folder's size is not in git. Check this list before cleaning up.

The "cannot be rebuilt" files are shared between computers through a private repo, see [Sync](#sync).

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

## Sync

`AltarBeastiful/partition-player-private`, cloned next to this repo, holds the "cannot be rebuilt" list and Claude
Code's project memory. This repo is public, so none of those files are committed here.

Run `../partition-player-private/sync.py`:

- on a new computer, after the setup in `README.md`;
- before starting work, to get what another computer changed;
- after a piece of work, alongside the commit and push.

It copies whichever side changed since the last sync, then commits and pushes the private repo.

- **Conflict** (a file changed on both sides): it is named and left alone. Compare the two copies and ask the user
  before using `--mine` (this computer wins) or `--theirs` (the repo wins), which apply to every conflict.
- **Deletions** do not travel: a deleted file comes back on the next sync. To remove one, delete it on each computer
  and from the private repo.
- **A new file or folder that cannot be rebuilt** goes in the list above and in `PATHS` in `sync.py`.
