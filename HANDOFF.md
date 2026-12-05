# Handoff

Newest section first. Each section records the repo state on that date and what
is left to do.

## 2026-12-05: first handoff

### State
- `main` is at `7f52af8` (2026-11-26, #7 gitignores the 1 GB
  `floating-luxury-hologram` `asset.glb`).
- Manifest-driven pipeline that turns logo SVGs (`source/`: Big Eazy v1-v3,
  ESS, Munchies and Mimosas) into 3D assets and renders under `renders/`, with
  a viewer in `viewer/`. Build scripts are in `package.json`
  (`build:logo`, `build:spin`, `build:all-concepts`, and others).
- The repo is large (about 540 MB of renders). Clone with
  `--filter=blob:none` and a sparse checkout.
- No open PRs or issues.

### Next steps
1. Large GLB outputs stay out of git (see #7). Keep new renders under the size
   limits or gitignore them.
2. Read the README display notes (22-23.6 inch single-fan hologram) before
   changing presets.
