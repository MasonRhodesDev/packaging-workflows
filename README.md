# packaging-workflows

Reusable GitHub Actions workflows shared by MasonRhodesDev projects. One
place to fix CI; callers consume it as a **semver contract**, not a shared
commit SHA.

**Version:** see `VERSION`. Current major is **v1**.

## Pinning (callers)

```yaml
uses: MasonRhodesDev/packaging-workflows/.github/workflows/release.yml@v1
```

| Ref | What you get |
|---|---|
| `@v1` | Latest compatible 1.x (recommended) |
| `@v1.0` | Latest 1.0.x patch |
| `@v1.0.0` | That release only |

Do not copy one commit SHA across repos. Each caller pins a major (or
minor) and gets compatible workflow fixes when packaging-workflows
releases. A breaking change to `workflow_call` inputs, required secrets,
or fail-closed behavior is a **new major** (`@v2`).

Release packaging-workflows with an immutable `vMAJOR.MINOR.PATCH` tag.
CI then moves the floating `vMAJOR` and `vMAJOR.MINOR` tags (see
`.github/workflows/float-tags.yml`).

## Workflows

| Workflow | Purpose | Key inputs |
|---|---|---|
| `rust-ci.yml` | fmt → clippy → test → build in an `archlinux` container | `pacman-deps`, `cargo-flags` |
| `arch-package.yml` | `makepkg` + namcap; PR builds snapshot this repo unless `skip-head-snapshot` | `pkgbuild-dir`, `publish`, `skip-head-snapshot` |
| `rpm-check.yml` | SRPM from HEAD → `rpmbuild --rebuild` (runs `%check`) → gating rpmlint in a `fedora` container | `spec-name` |
| `release.yml` | On tag: Arch + RPM gates → GitHub Release → COPR submit → arch-repo dispatch. COPR and `ARCH_REPO_TOKEN` are required when `rpm: true`. Missing secrets fail the release. COPR projects are created from CI if absent. | `pkgbuild-dir`, `spec-name`, `rpm`, `copr-project`, `copr-enable-net`; secrets `COPR_CONFIG` (required for rpm repos; token expires ~180d), `COPR_WEBHOOK_URL` (fallback), `ARCH_REPO_TOKEN` (required) |
| `security.yml` | cargo-deny (advisories/licenses/bans/sources) over every crate of the workspace, also when the root manifest is itself a package. Crates outside `[workspace] members` are not checked. | none |
| `tag-release.yml` | On push to main: next version from Conventional Commits since the last tag (breaking = major, `feat` = minor, `fix`/`perf`/`revert` = patch; one level lower before 1.0.0), tags the commit, starts the caller's release workflow on the tag. Other commit types release nothing. | `release-workflow`; caller grants `contents: write`, `actions: write` |
| `crates-publish.yml` | `cargo publish --locked` on a `v*` tag | secret `CARGO_REGISTRY_TOKEN` (required; org Actions secret) |

## Per-repo contract

Every packaged repo provides:

- `packaging/PKGBUILD` — `source=("$pkgname-$pkgver.tar.gz::https://github.com/MasonRhodesDev/$pkgname/archive/v$pkgver.tar.gz")` with a real `sha256sums` of that archive (not `SKIP`; CI rejects `SKIP`). CI drops a `git archive` snapshot next to it so makepkg never downloads during PR builds.
- `packaging/<name>.spec` + `packaging/<name>.rpmlintrc` + `packaging/build-srpm.sh` — hyprstate-style vendored-cargo SRPM build with the four-way version gate (spec = Cargo.toml = Cargo.lock = PKGBUILD).
- `dist/` — canonical systemd units and other payload files with **packaged** paths (`/usr/bin`, never `%h/.local/bin`).
- `.copr/Makefile` — `make srpm` entry point so COPR rebuilds on its own GitHub webhook.
- Thin caller workflows in `.github/workflows/` (see below).

## Example callers

```yaml
# .github/workflows/ci.yml
name: CI
on: { push: { branches: [main] }, pull_request: }
jobs:
  ci:
    uses: MasonRhodesDev/packaging-workflows/.github/workflows/rust-ci.yml@v1
    with:
      pacman-deps: pipewire alsa-lib   # if needed
```

```yaml
# .github/workflows/release.yml
name: Release
on: { push: { tags: ['v*'] } }
permissions: { contents: write }
jobs:
  release:
    uses: MasonRhodesDev/packaging-workflows/.github/workflows/release.yml@v1
    secrets: inherit
```

```yaml
# .github/workflows/tag.yml — optional: release from commit messages instead of a hand-pushed tag
name: Tag
on: { push: { branches: [main] } }
permissions: { contents: write, actions: write }
jobs:
  tag:
    uses: MasonRhodesDev/packaging-workflows/.github/workflows/tag-release.yml@v1
```

With `tag.yml`, the release workflow also needs `workflow_dispatch:` in its
`on:`, and passes `version-from-tag: true` so the tag sets `pkgver`. The tag
is then the one version every channel publishes. `version-from-tag` stamps
the PKGBUILD only: a repo with a version in `Cargo.toml` or an RPM spec
still fails the version gate until those match the tag, so such repos keep
tagging by hand for now.

## Release flow (any repo)

```mermaid
flowchart TD
    tag["tool repo: git push tag vX.Y.Z"]

    subgraph releasewf ["release.yml (workflow_call)"]
        archpkg["job arch-package: calls arch-package.yml — version gate (tag = pkgver = Cargo.toml), git archive HEAD snapshot, makepkg, namcap"]
        coprjob["job copr"]
        update["job update-arch-repo (needs: arch-package)"]
        archpkg --> update
    end

    tag -->|"thin caller: uses packaging-workflows/release.yml@v1, secrets: inherit"| releasewf
    archpkg -->|"publish: true — gh release create + upload"| asset["GitHub Release asset (.pkg.tar.zst)"]
    coprjob -->|"copr-cli submit; create project if missing"| coprbuild["COPR build"]
    update -->|"repository_dispatch: package-released (ARCH_REPO_TOKEN required)"| publish["arch-repo publish.yml"]
    asset -->|"gh release download '*.pkg.tar.zst'"| publish
    publish -->|"repo-add + deploy-pages"| pages["GitHub Pages x86_64 repo"]
    pages -->|"pacman -Syu"| pacuser["user pacman ([mason] repo)"]
```

1. Bump version (Cargo.toml + spec + PKGBUILD `pkgver`) — one commit.
2. `git tag vX.Y.Z && git push --tags`
3. CI attaches the `.pkg.tar.zst`, submits the SRPM to COPR (creating the
   project if needed), and [arch-repo](https://github.com/MasonRhodesDev/arch-repo)
   republishes `[mason]`. Both channels are required; do not `copr-cli` from a
   laptop. Org secrets: `COPR_CONFIG`, `ARCH_REPO_TOKEN`.

Crate libraries (xdg-paths, logind-session, hypr-ipc) publish to crates.io from
CI, not a laptop. Org secret: `CARGO_REGISTRY_TOKEN`. Caller:

```yaml
# .github/workflows/release.yml
name: Release
on: { push: { tags: ['v*'] } }
jobs:
  crates:
    uses: MasonRhodesDev/packaging-workflows/.github/workflows/crates-publish.yml@v1
    secrets:
      CARGO_REGISTRY_TOKEN: ${{ secrets.CARGO_REGISTRY_TOKEN }}
```
