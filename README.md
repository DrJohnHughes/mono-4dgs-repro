# mono-4dgs reproduction: stretch clip, preset A

A static results page comparing an independent local run of
[mono-4dgs](https://github.com/itsmetamike/mono-4dgs) (one RTX 3090, pipeline default settings) with the
developers' published run on the same clip ([Pexels 5510095](https://www.pexels.com/video/a-woman-stretching-5510095/)).

- `index.html`, `app.js`, `style.css`: adapted from the mono-4dgs site template (MIT, see `LICENSE-mono-4dgs.txt`).
- `runs/presetA/`: our run (121 `.splat` frames plus step videos).
- `runs/developers/`: the developers' published run, from their public repository, for comparison.
- `compare/`: side-by-side videos for each pipeline step.

Served as-is by GitHub Pages (branch `main`, folder `/`).
