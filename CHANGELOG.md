# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3](https://github.com/davidborzek/promtag/compare/v0.1.2...v0.1.3) (2026-12-30)


### Bug Fixes

* **deps:** update module github.com/urfave/cli/v3 to v3.17.0 ([#29](https://github.com/davidborzek/promtag/issues/29)) ([f8dbef4](https://github.com/davidborzek/promtag/commit/f8dbef4020c079a65bc5c5e2a3b2faa642e1afd0))
* **deps:** update module github.com/urfave/cli/v3 to v3.17.1 ([#31](https://github.com/davidborzek/promtag/issues/31)) ([8610c1b](https://github.com/davidborzek/promtag/commit/8610c1bfdc99c7525d13d995a9202ddd7c508544))

## [0.1.2](https://github.com/davidborzek/promtag/compare/v0.1.1...v0.1.2) (2026-12-25)


### Bug Fixes

* bump go toolchain to 1.26.12 ([#26](https://github.com/davidborzek/promtag/issues/26)) ([70af0f8](https://github.com/davidborzek/promtag/commit/70af0f827b0c6664a767610ea753ea9270606764))
* **deps:** update module github.com/moby/moby/api to v1.56.1 ([#16](https://github.com/davidborzek/promtag/issues/16)) ([1ed33e1](https://github.com/davidborzek/promtag/commit/1ed33e10f15878fc9452e0b903a31622fc9a0606))
* **deps:** update module github.com/moby/moby/api to v1.57.0 ([#22](https://github.com/davidborzek/promtag/issues/22)) ([63641d0](https://github.com/davidborzek/promtag/commit/63641d0b634d9c76b308b9830d67cef94cb8ff33))
* **deps:** update module github.com/prometheus/client_golang to v1.25.0 ([#19](https://github.com/davidborzek/promtag/issues/19)) ([df9e7c1](https://github.com/davidborzek/promtag/commit/df9e7c148e5dca4b070c190027615077b9901777))
* **deps:** update module github.com/testcontainers/testcontainers-go to v0.45.0 ([#21](https://github.com/davidborzek/promtag/issues/21)) ([38982b5](https://github.com/davidborzek/promtag/commit/38982b57ef2e5332e7a186671526221bd31ded87))
* **deps:** update module github.com/urfave/cli/v3 to v3.14.0 ([#18](https://github.com/davidborzek/promtag/issues/18)) ([bc14b52](https://github.com/davidborzek/promtag/commit/bc14b525ee017541d894eae1b57e0a0f56dd8c3e))
* **deps:** update module github.com/urfave/cli/v3 to v3.15.0 ([#24](https://github.com/davidborzek/promtag/issues/24)) ([c42d33d](https://github.com/davidborzek/promtag/commit/c42d33d44938a7e343cffa112ac406434718ff8f))
* use go 1.27 in nix dev shell ([#28](https://github.com/davidborzek/promtag/issues/28)) ([66d6a13](https://github.com/davidborzek/promtag/commit/66d6a1312f27feaadf4b808461e6bf9da5e74099))

## [0.1.1](https://github.com/davidborzek/promtag/compare/v0.1.0...v0.1.1) (2026-09-20)


### Bug Fixes

* bump go toolchain to 1.26.7, add nix dev shell ([#14](https://github.com/davidborzek/promtag/issues/14)) ([c553803](https://github.com/davidborzek/promtag/commit/c553803d2186c49029ca857cd3afd03c8bc83b82))
* **deps:** update module github.com/moby/moby/api to v1.56.0 ([#13](https://github.com/davidborzek/promtag/issues/13)) ([abe6985](https://github.com/davidborzek/promtag/commit/abe6985c4f123d48466f1b6e383a1abc7b77f2ae))
* **deps:** update module github.com/urfave/cli/v3 to v3.12.0 ([#11](https://github.com/davidborzek/promtag/issues/11)) ([e22bd7c](https://github.com/davidborzek/promtag/commit/e22bd7c6460d27047db7fb9ce7175a4138ac0899))

## [0.1.0] - 2026-08-09

Initial release.

### Added

- Event-driven reconcile over the Docker API (debounced, with periodic resync).
- Rules from container labels: `promtag.rules` (singleton group) and
  `promtag.rules.<name>` (named groups); each is validated and rendered to its
  own file.
- Owns the rules directory — orphaned files are pruned to match running containers.
- Reloads Prometheus via the `--web.enable-lifecycle` endpoint after changes.
- `promtag_*` metrics on `/metrics` and a `/healthz` liveness probe.
- Configuration via `PROMTAG_*` environment variables.
- Multi-arch image (`linux/amd64`, `linux/arm64`) on `ghcr.io/davidborzek/promtag`.
