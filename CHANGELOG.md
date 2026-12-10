# Changelog

All notable changes to this project will be documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Python 3.14 and 3.15 are supported and tested.** The classifiers and the
  `ci.yml` matrix stopped at 3.13 while 3.15 is current; both versions are added, taking
  the matrix from 12 legs to 18 across ubuntu, macos and windows. `requires-python` stays
  `>=3.10`, since it is a floor and was already correct. The package has no runtime
  dependencies — all ten source modules import only the standard library — so there was
  nothing else to advance. Verified on both runtimes outside the sandbox: ruff 0.17.7 clean,
  mypy 2.4.1 clean over 11 source files, 136 tests passed and 1 skipped (`pwsh` absent from
  the machine), and `scripts/bundle.py --check` reproducible.
- The planned CI matrix in `docs/SPEC.md` names `macos-15` instead of `macos-14`, which GitHub
  retires on 2026-11-02.

## [0.5.0] - 2026-05-16

### Added

- **Forge per-type fetchers** (`36e4daa`): `src/get_installer/forge.py`
  parses the registry.json `forge` block and builds release-asset
  URLs for github, gitlab, codeberg, gitea, and bitbucket. 18 new
  tests cover parse + per-forge URL builders + dispatcher.
  Bundled into single-file installer.py via the bundler's
  MODULE_ORDER.
- **Sigstore signing — live implementation** (`36e4daa`):
  `verify.sign_bundle_with_sigstore` is no longer a stub. Per
  ADR-0001 (docs/adr/0001-sigstore-key-management.md), uses the
  GitHub Actions workflow OIDC keyless flow via the `sigstore`
  CLI. 120s timeout, raises `SecurityError` on Fulcio/Rekor
  unreachable. `--apply` is implemented; existing `dry_run=True`
  default behaviour unchanged.

### Architecture decisions

- **ADR-0001** (`docs/adr/0001-sigstore-key-management.md`)
  records the keyless-signing decision, the verification command
  with `--cert-identity` URL, and the rotation-not-applicable
  rationale.

## [0.4.0] - 2026-05-16

### Added

- **`forge` field in registry.json schema** (Phase D, Round 3 #19):
  optional `forge: {type, owner, repo, release_tag_template,
  asset_pattern}` block per version. Informational today; v0.5 wires
  per-forge fetchers (GitHub Releases, GitLab Releases, Codeberg,
  Gitea). Backward-compatible.
- **Sigstore signing scaffold** (Phase F, Round 2 #16): new
  `[sigstore]` opt-in extras + `verify.sign_bundle_with_sigstore`
  skeleton. Dry-run returns the planned .sigstore path; apply
  raises NotImplementedError pointing at the pending
  key-management ADR.
- **REPO-PROPOSAL-admin.md** (Phase M, Round 4 #23): scope, stack,
  routes, and bootstrap checklist for the sibling
  `simtabi/get-installer-admin` Laravel repo when someone takes
  that on.

### Why minor not patch

The `forge` schema field is a backward-compatible addition but
opens the door for a class of new fetchers, so minor is the
appropriate semver bump.

## [0.3.2] - 2026-05-16

### Fixed — release workflow

- `pypa/gh-action-pypi-publish` uploads everything in `dist/` via
  `twine upload dist/*`. The v0.3.1 release run failed when twine
  rejected `dist/SHA256SUMS` as an invalid distribution. Same risk
  for `dist/installer.py` and its sidecars. Fixed by:
  - Keeping `dist/` strict (only `.whl` + `.tar.gz` at PyPI-upload
    time).
  - Moving the single-file bundle output to `bundle/installer.py`.
  - Reordering: SHA256SUMS is computed AFTER the PyPI upload step.
  - Adding `rm -rf dist/__pycache__` belt-and-suspenders after
    `python -m build`.

The v0.3.1 tag exists but never reached PyPI; v0.3.2 is the first
published release containing the Phase L + hardening features
listed under 0.3.1 below.

## [0.3.1] - 2026-05-16

### Added — SPEC Phase L

- **`--env-file PATH`** flag + auto-discovery: load `KEY=VALUE`
  env vars from a file before reading any `$GET_INSTALLER_*` var.
  Search order: explicit flag → `$GET_INSTALLER_ENV_FILE` → `./.env`.
  Existing shell env vars take precedence (Docker Compose / Foreman
  semantics).
- New stdlib-only loader at `get_installer/env_file.py`. Bundled
  into the single-file `installer.py` via the existing bundler.

### Added — SPEC Phase H (hardening)

- Explicit `ssl.SSLContext` with `minimum_version=TLSv1_2`,
  `check_hostname=True`, `verify_mode=CERT_REQUIRED` on every
  `fetch_https` call. Modern Python defaults to this; pinning
  removes a downgrade-attack surface.
- 600s (10-minute) timeouts on every long-running
  `subprocess.run()` (`git clone`, post-install steps, install
  commands). A hung child surfaces as an error instead of blocking
  forever.

### Fixed

- **`Registry.from_url` cache-age clamp**: Windows mtime skew can
  put a freshly-renamed file slightly in the future of
  `time.time()`. The age comparison now clamps negative values to
  0 ("just-written = fresh"). `cache_max_age_seconds=0` still
  bypasses the cache (`0 < 0 = False`).
- **`scripts/bundle.py` writes bytes, not text**: previous
  `write_text` translated `\n` → `\r\n` on Windows and produced an
  on-disk SHA that mismatched the recorded sidecar. Now uses
  `write_bytes()` for byte-identical output across platforms.
- **CI matrix cleanup**: dropped `ubuntu-24.04-arm` (paid-tier
  runner leaving runs queued indefinitely; Docker job covers
  linux/arm64 via cross-compile) and `macos-13` (Intel retired).
- **Release workflow fixes**:
  - `shasum -a 256 dist/*` was choking on `dist/__pycache__/` from
    `python -m build`. Switched to explicit-file glob:
    `(cd dist && shasum -a 256 *.whl *.tar.gz installer.py)`.
  - `softprops/action-gh-release` files glob aligned: tarball
    name is `get_installer-*.tar.gz` (underscore, not hyphen).
- **Docker base-image fixes** (Ubuntu 26.04 default):
  - Pinned `python3.12` → meta `python3` (Ubuntu 26.04 ships 3.13
    as default; 3.12 is no longer in resolute's repos).
  - Removed pre-existing `ubuntu` user at UID 1000 before
    `useradd -u 1000 installer` (otherwise exits 4 = UID-in-use).
- **Windows test fixes**:
  - `test_write_log_uses_strict_mode` skipped on Windows (POSIX
    permission semantics don't apply).
  - Two `bash -n` syntax-check tests skipped on Windows (Git-Bash
    can't reliably parse Windows-style paths).
  - Job-level `PYTHONIOENCODING=utf-8` + `PYTHONUTF8=1` so
    subprocess captures round-trip the installer's UTF-8 output.

### Changed

- Node.js 20-deprecated actions bumped past the 2026-06-02 cutoff.
- README badges (CI, PyPI, Python, license).
- CodeQL workflow + issue/PR templates added.
- Repository security toggles enabled.
- SECURITY.md "Threat model" section: TLS 1.2 min + subprocess
  timeout guarantees + "no `shell=True` anywhere" confirmed by
  audit.

## [0.3.0] - 2026-05-14

### Added: Docker PUID/PGID handling + entrypoint privilege drop

Linux Docker has a classic UID/GID failure mode: container UID 0
writes files that appear root-owned on the host filesystem (vs.
macOS/Windows where the Docker VM translates ownership). Fixed by
adopting the LinuxServer.io PUID/PGID convention.

- `Dockerfile`: new `ARG PUID=1000` and `ARG PGID=1000` build args.
  Creates an `installer:installer` user at those numeric IDs. Adds
  `gosu` for non-forking privilege drops.
- `docker/entrypoint.sh` (new): reads runtime `PUID` / `PGID` env
  vars, re-numbers the `installer` user via `usermod` /
  `groupmod`, optionally chowns paths listed in `CHOWN_PATHS`,
  then exec's via `gosu installer`. Refuses `PUID=0`/`PGID=0` (use
  `docker run --user 0:0 --entrypoint <cmd>` to opt into root).
- `docker-compose.yml`: passes `PUID`/`PGID` as both build args
  AND runtime env vars (per LinuxServer.io). `CHOWN_PATHS` env var
  also surfaced.
- `bootstrap/install.sh`: when running inside a container (detected
  via `/proc/1/cgroup` containing `docker|kubepods|containerd`),
  emits a one-line note about volume-permission expectations.
- `docs/distribution/docker.md` (new): full docs covering the
  macOS-vs-Linux distinction, build args, runtime env vars,
  privilege-drop pattern, diagnostic order-of-checks, common
  pitfalls (forgetting --build, CHOWN_PATHS following symlinks,
  WSL2 quirks).

The default `CMD` still runs supervisord as root (needed to bind
port 80 and fork nginx as www-data). The entrypoint is a no-op for
that path. Users wanting fully-non-root containers can override
ENTRYPOINT explicitly per the docs.

### Added: render-env.sh post-write mode verification

`chmod 600` on the output file can silently no-op on filesystems
that don't honour POSIX mode bits (FAT, exFAT, some SMB mounts,
certain Docker bind-mounts). After write, the script reads back
the actual mode via `stat -c` (GNU) or `stat -f` (BSD) and emits
a loud `WARNING` to stderr if the file ended up world-readable.
Belt-and-suspenders for secret protection.

## [0.2.0] - 2026-05-14

### Added: Phase E foundation (signed + auth + rate-limited install URLs)

Registry-driven distribution can now declare per-product access
controls for private / enterprise / domain-locked channels. Three
orthogonal mechanisms compose:

- **Bearer-token auth**: `access.auth.kind="bearer"`, optional
  `required=true`, custom `env_var` and `hint_url`. Token resolves
  CLI > product-env > `$GET_INSTALLER_TOKEN`. Sent as
  `Authorization: Bearer <token>` header; never in URL query.
  `verify.require_auth_token()` raises with a helpful no-token error
  citing the env-var name and the hint URL.
- **HMAC-SHA256 pre-signed URLs**: `access.signed.algorithm` plus
  `query_param`, `expires_param`, `max_skew_seconds`. The installer
  verifies expiry locally (`verify.check_signed_url()`); signature
  itself is server-issued and not re-verified client-side. Matches
  AWS / GCS / Cloudflare R2 pre-signed conventions.
- **Server-side rate-limit hint**: `access.rate_limit_hint` is
  documentation only; the server enforces real limits. Client-side
  429 + `Retry-After` handling was already in `verify.fetch_https`.

Schema (`schemas/registry.schema.json`) gains the `access` block on
products. New public types: `AuthAccess`, `SignedAccess`,
`ProductAccess` (all on `get_installer.*`). `InstallConfig.access`
field exposes the parsed declaration.

Installer flow:

- New `Installer._phase_validate_access` step runs after path /
  command checks. Surfaces auth + signed URL expectations to the
  user before the plan confirmation.
- `--auth-token` already plumbed via `Registry.from_url` for the
  registry fetch; now also passed into `Installer(auth_token=...)`.

Design doc: [`docs/security.md`](docs/security.md) Phase L section
documents the threat model deltas, token resolution order, what's
out of scope (mutual TLS, basic auth, OAuth, token refresh).

22 new tests (verify + config). 87 to 109 pass.

### Added: Homebrew tap distribution channel

- `templates/homebrew-formula.rb.template`: scaffold for the
  `simtabi/homebrew-tap` formulae. Includes placeholders documented
  inline and a `test do` block with version-assertion stub.
- `docs/distribution/homebrew.md`: walks the one-time tap setup
  (`brew tap-new`, `brew create --python`,
  `brew update-python-resources`) plus the release-time workflow that
  bumps the formula on every tag.
- Ported from `simtabi/shimkit/installer/homebrew-formula.rb.template`,
  generalized so any product in `registry.json` can land in the tap.

### Added: bootstrap `--bootstrap-uv` flag

- `bootstrap/install.sh` accepts `--bootstrap-uv` for users on a
  machine with no Python 3.10+ and no uv. Opt-in only; curl-pipes
  Astral's installer (`https://astral.sh/uv/install.sh`) over
  HTTPS+TLS1.2, then runs `uv python install 3.10` and re-resolves
  the interpreter. Complements the existing `--with-python` Python-
  side flag (which requires uv to already be present).
- Without `--bootstrap-uv`, the no-Python error message now lists
  all three install options (uv / pipx / Python) with their URLs,
  matching the friendly fail pattern from shimkit's installer.
- Two new tests in `tests/test_bootstrap_launchers.py`: stub-PATH
  drives the no-Python branch and asserts every URL surfaces; flag
  presence asserts parse-clean.

### Added: bootstrap test coverage (closes §5 I12 + I13)

- `tests/test_bootstrap_launchers.py`: 6 tests covering both launcher
  syntax (`bash -n`, `sh -n`, `pwsh` parse) and end-to-end flow
  against a local HTTP server: SHA-pin match succeeds, SHA-pin
  mismatch aborts BEFORE running `installer.py`, no-pin path warns
  and proceeds.
- `bootstrap/install.sh` gained `INSTALLER_PROTO_OVERRIDE` env var
  (test-only) so the fixture can serve over local HTTP. Loud-warns
  to stderr when set so production usage is visible.

### Added: CI: ARM + reproducibility + Docker multi-arch build

- `.github/workflows/ci.yml` matrix expanded to:
  `ubuntu-latest` (amd64), `ubuntu-24.04-arm` (arm64),
  `macos-latest` (Apple Silicon), `macos-13` (Intel), `windows-latest`.
  Coverage on every PR for amd64 + arm64 + Intel macOS.
- New `bundle` job step verifies byte-reproducibility by building
  twice and `cmp -s`-ing the output. Fails the workflow if the bundle
  drifts (catches future regressions of the timestamp-in-body kind).
- New `docker-multiarch` job builds the Dockerfile for both
  `linux/amd64` and `linux/arm64` via buildx + QEMU on every PR.

### Added: multi-arch + repo essentials

- `Dockerfile` now declares `BUILDPLATFORM`, `TARGETPLATFORM`,
  `TARGETARCH` build ARGs and uses `--platform=$TARGETPLATFORM` on the
  `FROM` line. Builds for `linux/amd64` AND `linux/arm64` from the
  same recipe.
- `scripts/build-multiarch.sh`: buildx wrapper that sets up the
  builder, handles `--load` vs `--push`, and detects host arch for
  local single-arch loads.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1),
  `SECURITY.md` (disclosure to `opensource@simtabi.com`), and
  `.editorconfig` added to match the Simtabi-org required-files
  baseline.
- `MANIFEST.in` for belt-and-braces sdist-content control.
- SPEC.md Phase K rewritten as "Containerization + portable
  deployment (multi-arch)" with a hard requirement that every image
  ships as a manifest list covering both `linux/amd64` and
  `linux/arm64`.

### Added: Phase C (remote registry source)

- `Registry.from_url(url, *, auth_token, fallback_path, cache_dir,
  cache_max_age_seconds, allowed_origins, timeout)`: loads a
  registry from an HTTPS URL with TTL'd disk cache, falls back to
  a local file on fetch failure, enforces the access-control
  origin allowlist.
- `verify.fetch_https` gained an `extra_headers` parameter for
  authenticated requests. Values containing CR/LF raise
  `SecurityError` (HTTP header-injection guard).
- CLI flags `--auth-token` (also reads `$GET_INSTALLER_TOKEN`),
  `--cache-dir`, `--refresh`. `--registry` now accepts both a path
  and an `https://` URL.
- 11 new pytest cases in `tests/test_remote_registry.py`.

### Changed

- `--registry` type changed from `Path` to `str` so URLs work.
  Behaviour for path inputs is unchanged.

### Fixed

- §5 issue **I11**: `allowed_origins` allowlist was dead code (no
  caller of `verify.fetch_https` from the Python side). Resolved by
  Phase C: `Registry.from_url` is now the live caller and passes
  the allowlist through.

## [0.1.0] - 2026-05-14

Initial release as a standalone project. Previously shipped inside
`simtabi/claude-configs` at `installer/`.

### Added
- Registry-driven `curl | sh` installer for distributing Simtabi (and
  vendor-able to any) dev tools.
- Schema v2 registry with multi-product, multi-version layout.
- Per-version `status` (`current` / `deprecated` / `unsupported` /
  `yanked`) with policy enforcement.
- `Journal` rollback / garbage-collector for clean abort on signal or
  exception.
- Bootstrap launchers: POSIX `install.sh` (sh-compatible) +
  PowerShell `install.ps1`.
- `--yes`, `--dry-run`, `--allow-root`, `--with-python`,
  `--no-color`, `--list` CLI flags.
- Rate-limiting + DDoS protection (exponential backoff with jitter,
  Retry-After respect, wall-clock deadline).
- Access control: HTTPS-only, `allowed_origins` allowlist, refuse-root,
  `0700` temp dirs, `0600` logs, `O_CREAT|O_EXCL` against TOCTOU
  symlink hijacks.
- Cross-platform: macOS, Linux, Windows wherever Python ≥ 3.10 runs.
- 43-case pytest suite.

### Renamed (vs the previous `installer/` subproject)
- Project: `installer` → `get-installer`.
- Python module: `installer.core` → `get_installer`.
- CLI: `simtabi-installer` → `get-installer`.
- Schema: `install.schema.json` → `registry.schema.json`.

### Pending (see [`docs/SPEC.md`](docs/SPEC.md))
- Remote API registry source (DB-backed; JSON as fallback).
- Multi-forge metadata in the registry (GitHub / GitLab / Bitbucket /
  Gitea / generic git).
- Domain-locked / enterprise / government tenancy.
- Signed releases (sigstore or GPG).
- Bundle script for vendoring as a single file.
- Web UI / admin panel.
- Mirror support.

[Unreleased]: https://github.com/simtabi/get-installer/compare/v0.5.0...HEAD
