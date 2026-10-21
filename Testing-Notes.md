# Testing Notes

## What runs where

| check | how | time on juicy-j | in CI |
|---|---|---|---|
| `package` | crane build; runs the unit tests | under a minute (about 3 min cold on a hosted runner) | yes |
| `system-manager` | builds a system-manager config using `systemManagerModules.default` | short | no |
| `vm` | NixOS test, two QEMU VMs (`builder`, `client`), 2 GiB each | about 4 min | no |
| `container` | the same test as systemd-nspawn containers | about 2.5 min | no |

Run one with `nix build -L .#checks.x86_64-linux.vm`. A cached result is not re-run; add `--rebuild` to run it again. To poke at a failing test, build `.#checks.x86_64-linux.vm.driverInteractive` and run `./result/bin/nixos-test-driver`.

Most of each test's time is waiting. Every build subtest runs a derivation that sleeps 30 seconds so the exporter can see it in progress, and the test polls `/metrics` until values appear (collectors run every 2 s in the test, liveness every 10 s, pings every 4 s).

## What the NixOS test checks

Both backends share `nix/test.nix`. `builder` serves ssh-ng builds to `client`.

- a local build through the daemon by user `alice` shows as `nix_builds_active{origin="local",client="alice"}`, and build memory is non-zero;
- root building in-process with `nixbld` users on `client` shows as `client="root"`;
- a `uid-range` build gets its own `nix-build-uid-*` cgroup and is attributed normally (VM only);
- a build from `client` shows on `builder` as `origin="remote"` with the client's host name, as a remote session, and on `client` as `nix_builds_offloaded{machine="ssh-ng://remotebuild@builder"} 1`; the builder ping is up;
- `nix-exporter print-dead` equals `nix-store --gc --print-dead` (minus paths that are not valid; see below), and `nix_store_dead_paths` equals that count;
- running `nix-gc.service` and `nix-optimise.service` produces the upkeep metrics;
- the system profile and profile-kind GC roots are reported;
- the daemon cgroup CPU counter increases, every collector reports success, and `promtool check metrics` accepts the output on both machines.

The test machines run nixpkgs' upstream Nix, which has no `active-builds/` directory, so the test covers the process-based build discovery. The `active-builds/` path (Determinate Nix) is covered by unit tests and by running on juicy-j.

## VM backend workarounds

- **`virtualisation.useNixStoreImage = true`.** With the default store (the host's store over 9p as the overlay's lower layer), `nix-store --optimise` fails with `Stale file handle` when renaming its temporary links. An erofs store image avoids that.
- **Creating the system profile.** Test VMs boot without `/nix/var/nix/profiles/system`, so the profiles subtest creates it with `nix-env -p /nix/var/nix/profiles/system --set /run/current-system`.
- **Comparing dead paths.** `nix-store --gc --print-dead` reports every unregistered entry in `/nix/store`, and the test VM's store shows paths it never registered (the driver closure, files the test script references). The test removes those with `nix-store --check-validity --print-invalid` before comparing.
- `nix-optimise` sometimes logs `No space left on device` for individual links in the VM; the run still succeeds and reports freed bytes.

## Container backend

The host needs the daemon settings the NixOS manual lists for container tests:

```nix
nix.settings = {
  auto-allocate-uids = true;
  extra-system-features = [ "uid-range" ];
  experimental-features = [ "auto-allocate-uids" "cgroups" ];
};
```

Differences from the VM backend, and why:

- **Classic build users on `builder`.** The container's user namespace maps only 65536 IDs, so auto-allocated build UIDs (from 872415232) cannot be set inside it: the daemon fails with `error: setting uid: Invalid argument`. `uid-range` builds need 65536 IDs of their own, so that subtest is skipped. The VM test covers both.
- **`hardening = false`.** systemd's namespacing options (`ProtectSystem=` and friends, `DynamicUser=`) can't be applied inside systemd-nspawn in the Nix sandbox; `serve` runs as `nobody` instead.
- **Optimise is expected to fail.** The container's store is one bind mount per store path, so hard-linking across them fails with `Invalid cross-device link`. The test checks that the exporter reports `nix_upkeep_last_success{unit="nix-optimise.service"} 0` instead of checking freed bytes.

Container-only setup in `nix/test.nix`:

- `/nix/store` in the container is the sandbox's store, owned by an unmapped UID, so the daemon can't use it (`changing ownership of path "/nix/store": Operation not permitted`). At boot the test mounts a tmpfs owned by the container's root, bind-mounts the system closure into it, and moves it over `/nix/store` (the `ro` store mount option is dropped).
- There is no Nix database, so the closure is registered with `nix-store --load-db`, as qemu-vm does.
- The snakeoil ssh key the test script installs is added to `system.extraDependencies`, so it is in the container's store.
- nixpkgs' container config socket-activates sshd, so `sshd.service` never starts; the builder sets `services.openssh.startWhenNeeded = false`.
- ssh refuses systemd's `ssh_config.d` include (`Bad owner or permissions`) because store paths keep the sandbox's owner, so `programs.ssh.systemd-ssh-proxy.enable = false`.
- The nspawn test base sets `UsePAM = false`, and without PAM sshd refuses a locked account; `remotebuild` gets `hashedPassword = "*"`.
