# CI and Releases

## Workflows

| workflow | runs on | does |
|---|---|---|
| `.github/workflows/ci.yml`, job `unit-tests` | every push to `master`, every pull request | `nix build .#checks.<system>.package` on `x86_64-linux` (`ubuntu-latest`) and `aarch64-linux` (`ubuntu-24.04-arm`). The package is a crane build, which runs `cargo test` inside the build. |
| `.github/workflows/ci.yml`, job `flakehub-rolling` | pushes to `master`, after both unit-test jobs pass | publishes a rolling version to FlakeHub |
| `.github/workflows/flakehub-tagged.yml` | pushes of tags like `v0.1.0`; or run by hand with a `tag` input | checks the tag against `Cargo.toml`, runs the x86_64 unit tests, publishes that tag to FlakeHub |

The NixOS tests (`checks.x86_64-linux.vm` and `.container`) are not run in CI; see [[Testing Notes]].

Nix is installed with `DeterminateSystems/determinate-nix-action` and publishing uses `DeterminateSystems/flakehub-push`. Both are pinned to versions in the workflow files. FlakeHub authenticates with the workflow's GitHub OIDC token (`permissions: id-token: write`), so no secret is stored in the repo.

GitHub-hosted runners are free for public repositories, and publishing public flakes to FlakeHub is free.

## FlakeHub versions

There are two version series, kept apart on purpose:

| series | from | example | consumer URL |
|---|---|---|---|
| rolling | every push to `master` that passes CI | `0.0.11+rev-fb37c47…` | `https://flakehub.com/f/burk3/nix-exporter/0.0` |
| releases | tags `vX.Y.Z` | `0.1.0` | `https://flakehub.com/f/burk3/nix-exporter/0.1` |

Rolling versions are `0.0.<number of commits on master>`, set by `rolling-minor: 0`. If they used the default minor of 1 they would share the `0.1` range with tagged releases, and `…/0.1` would resolve to whichever is higher, usually a master build. With rolling at `0.0`, tagged releases always sort above master builds. The rolling job checks out full history (`fetch-depth: 0`) because the version counts commits.

## Cutting a release

1. Bump `version` in `Cargo.toml`, and let `Cargo.lock` follow (`nix develop -c cargo build`).
2. Commit and push to `master`.
3. Tag that commit to match, with a `v`: `git tag v0.1.0 && git push origin v0.1.0`.

The tag workflow fails, without publishing, if the tag (minus the `v`) differs from the `Cargo.toml` version.

To publish an existing tag again (for example after a FlakeHub outage), run "Publish tags to FlakeHub" from the Actions tab with the tag name.

## Requiring the VM test on pull requests

Not set up yet. When `master` is protected and changes go through squash-merged PRs:

1. Add a job to `ci.yml` that runs only on `pull_request` and builds `.#checks.x86_64-linux.vm`. The Determinate action enables KVM on public repositories, so nothing else is needed. Expect about 5–8 minutes on a hosted runner (about 4 on juicy-j).
2. In the branch protection rule or ruleset for `master`, mark that job and both `unit-tests` jobs as required status checks.

Do not put `paths:` filters on a required job: a PR that skips the job never reports the check, and the merge waits for it forever.

Require `vm`, not `container`. The VM test is the only one that runs the hardened systemd units, auto-allocated build UIDs and `uid-range` builds; the container test would also need the host daemon settings described in [[Testing Notes]].
