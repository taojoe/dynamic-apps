# UPSTREAM — dynamic-apps fork 来源

- Upstream repository: `https://github.com/rivet-dev/dynamic-apps.git`
- Upstream base commit: `6118a9a49ef3a6f0c83c13abf0c1627473ea5931`
  - subject: `docs: publish docs with the website's sync-repo script instead of a CI sync (#308)`
  - date: 2026-11-08
- Owner fork repository (clone verified via SSH on 2026-12-28):
  - origin: `git@github.com:taojoe/dynamic-apps.git`
  - branch `main` == `6118a9a49ef3a6f0c83c13abf0c1627473ea5931` (no fork-specific commits yet)
- Vendored state: directly tracked source under `vendors/dynamic-apps/` (not a git submodule; no
  root `.gitmodules` / gitlink changes). All differences from the base commit are in
  `fork.diff` and summarised in `PATCHES.md` / `F7-FORK-PATCHES.md`.
- Fork branch (`f7-rivet3`): rebuilt and pushed from base `6118a9a` with the same vendored
  patch set (upstream PR #307 head `e6b77ec864cb34a734fa0b54b6510b2da1f9b870` adapted to
  RivetKit/agentOS 3.1.6, route Request init fix, vendor docs + LICENSE, build VM inode limit /
  chunked bundle writes / preinstalled node_modules mount). The exact pinned commit is recorded by
  the superproject gitlink (`.gitmodules` + `git submodule status`); `fork.diff` is the diff from
  upstream base `6118a9a` to this tree.
- License / copyright:
  - At base `6118a9a` the upstream repository tree contains no `LICENSE` / `NOTICE` file
    (`git ls-files` and GitHub license API both report none).
  - Every package manifest (`packages/*/package.json`) declares `"license": "Apache-2.0"`; upstream
    copyright/license fields are preserved unchanged.
  - This vendor adds `LICENSE` containing the standard Apache License 2.0 text to preserve and
    document that declared license; this addition is part of `fork.diff`.
- Sync / update policy:
  - Do not overwrite `UPSTREAM.md`, `PATCHES.md`, `F7-FORK-PATCHES.md`, `fork.diff`, or `LICENSE`.
  - Rebase the F7 compatibility patch set (see `PATCHES.md`) onto a new upstream base commit, update
    this file + `fork.diff`, and re-run the build/test commands in `../README.md`.
  - No `node_modules/`, `dist/`, `.env`, secrets, or build artifacts are tracked in this directory.
