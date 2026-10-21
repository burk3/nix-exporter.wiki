nix-exporter is a Prometheus exporter for the Nix store and daemon. The [README](https://github.com/burk3/nix-exporter#readme) covers using it; these pages cover how it is built, released and tested, and why it works the way it does.

- [[CI and Releases]]: the GitHub Actions workflows, FlakeHub versions, and how to cut a release.
- [[Testing Notes]]: the NixOS VM and container tests, what each covers, and the test-environment workarounds.
- [[Design Notes]]: facts about Nix and Linux the exporter depends on, found while building it.

The original design spec and implementation plan are in the repo under [`docs/superpowers/`](https://github.com/burk3/nix-exporter/tree/master/docs/superpowers).
