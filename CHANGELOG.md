# Changelog

What was added to or changed in the University Archive. Versions follow [Semantic Versioning](https://semver.org/):
a new project is a minor version, README and documentation fixes a patch.

## [Unreleased]

## [1.0.1] - 2026-12-21

### Added

- [docs/API.md](docs/API.md): the network protocols of the four projects that have one: cloud-service's TCP messages between the client, gateway and services, PR-LAB-1's crawler and query server, the RTP labs' tweet stream and message broker, and safe_udp's packets, acknowledgements and key agreement. What each message does, how and why.
- `VERSION`, the one place the archive's version is written.

### Changed

- Releases follow the convention shared by every Akulav web app ([docs/RELEASING.md](docs/RELEASING.md)): instead of one `university-archive-vX.Y.Z.tar.gz`, a release has GitHub's source archives (.zip, .tar.gz) and `university-archive-X.Y.Z-SHA256SUMS.txt`.
- CI (`ci.yml`) runs on every push: **Version** (`VERSION` and this changelog agree) and **Checks** (every project folder is linked from the README and has its own README, every relative link in the root documents works).
- README in the shared layout (version, last update and build badges, download link, releases, documentation list).

## [1.0.0] - 2026-12-14

### Added
- The first release: all 28 projects, labs and coursework, each in its own folder with its README, and the root
  README as the index (highlights, every project grouped by kind, how to run each kind).
- Releases on GitHub: pushing a `vX.Y.Z` tag publishes the archive as `university-archive-vX.Y.Z.tar.gz`, with this
  changelog's section as the notes.
