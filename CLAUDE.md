# CLAUDE.md

Notes for working on **University Archive**, 28 projects, labs and coursework from university and an internship, made
by Akulav. Each top-level folder is a separate, finished project (C#, C, Python, Elixir, JavaScript, Unity, …) with
its own README. The root `README.md` is the index and the highlights page.

## Rules

- **This is an archive, not an active codebase.** Don't refactor, modernize, upgrade dependencies or "fix" old
  projects unless asked. Changes are usually to READMEs, the root index, or adding a new project folder.
- Built binaries and Unity runtime data (`*_Data/`, `Runnable_Data/`, `.dll`) are committed on purpose so projects
  run without building. Don't delete them.
- Some projects are deliberately simple or insecure by modern standards (e.g. the old `OfflinePasswordManager`;
  its maintained successor is the `offline-password-manager` repo / SeePass). Describe them honestly, don't patch them.
- When adding a project: new top-level folder, its own README, and an entry in the root `README.md`.

## Release

The shared convention is in `docs/RELEASING.md`: note changes under `## [Unreleased]` in `CHANGELOG.md`; for a
release turn them into `## [X.Y.Z] - YYYY-MM-DD` (new project = minor, README/docs fix = patch), set the same number
in `VERSION`, check with `bash .github/scripts/version.sh`, commit as `vX.Y.Z: <summary>`, push a `vX.Y.Z` tag.
`.github/workflows/ci.yml` checks the version, that every top-level folder is linked from `README.md` and has its own
README, and that relative links in the root documents work; `release.yml` reruns it, verifies tag = `VERSION` and
publishes the release with the changelog notes, GitHub's source archives and `university-archive-X.Y.Z-SHA256SUMS.txt`.
The network protocols of cloud-service, PR-LAB-1, the RTP labs and safe_udp are documented in `docs/API.md`.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships. It is local only (`graphify-out/` is git-ignored).

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a question about a project. Read raw files only for lines the graph or an earlier read already located.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
