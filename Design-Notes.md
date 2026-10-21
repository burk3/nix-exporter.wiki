# Design Notes

Facts about Nix and Linux the exporter relies on, found while building it (October 2026, on juicy-j with Determinate Nix 3.23.3 / Nix 2.35.3, freddie-kane, and nixpkgs' upstream Nix 2.34.9 and 2.35.3 in the test VMs). The research script that gathered most of them is [`research/probe.sh`](https://github.com/burk3/nix-exporter/blob/master/research/probe.sh).

## Who asked for a build

- **Worker titles.** The Nix daemon forks one worker per client connection and writes the client's PID over the worker's `argv[1]` (`src/nix/unix/daemon.cc`: "For debugging, stuff the pid into argv[1]"). It is `strncpy`d over the original argument (`--daemon` upstream, `--option` under Determinate), so it is NUL-padded and truncated to that argument's length. Reading `/proc/<worker>/cmdline` gives the client without any socket inspection.
- **determinate-nixd does not proxy connections.** The worker owns the accepted socket on `/nix/var/nix/daemon-socket/socket`, and the socket's peer is the client process itself.
- **Remote clients.** An ssh-ng client is `nix-daemon --stdio` running as the ssh user, whose ancestor is an `sshd-session` holding the TCP connection; the peer address in `/proc/net/tcp{,6}` (matched by socket inode) identifies the client host. Legacy `ssh://` builders run `nix-store --serve` instead. Hydra's `localhost` machine also runs `nix-store --serve` locally, with no sshd above it, so "remote" requires an sshd peer.
- **Root without the daemon.** `nix build` as root on the default store builds in-process: the build's parent is the `nix` (or `nix-build`) process itself.
- **Sandboxed builds stay under the worker.** Upstream clones the builder with `CLONE_PARENT` (`linux-derivation-builder.cc`), so the build's top process has the worker as its parent.

## `active-builds/`

- Only Determinate Nix writes it; upstream 2.34.9 and 2.35.3 have no `active-builds/` and no `nix ps`. Without it, builds are found from processes: a process with a build UID whose parent does not have one is the top of a build.
- One root-only JSON file per local build: `{"type":"build","nixPid":…,"mainPid":…,"mainUser":{"name":…,"uid":…},"startTime":…,"clientPid":null,"clientUid":null,"cgroup":null,…}`. Builds offloaded to another machine get no entry.
- `clientPid` and `clientUid` were null on Determinate 3.23.3 even for direct daemon clients.

## Build users

- `build-users-group = nixbld`: builds run as `nixbld<N>`.
- `auto-allocate-uids = true`: nameless UIDs from `start-id` (872415232) to `start-id + id-count`; active-builds shows `"mainUser":{"name":null,"uid":872415232}`.
- Builds needing `uid-range` run in a user namespace with their own cgroup, `<daemon unit cgroup>/nix-build-uid-<uid>`. No controllers are enabled in the unit's `cgroup.subtree_control`, so those cgroups have `cpu.stat` but no `memory.*`.
- With `use-cgroups = true`, upstream moves the daemon itself into `<unit>/nix-daemon`; the exporter then reads the parent so builds are still counted.

## Remote builder slots

- Each slot is a file in `/nix/var/nix/current-load/` named after the machine's store URI with `/` replaced by `_`, plus `-<slot>` (e.g. `ssh-ng:__remotebuild@juicy-j.dab-ling.ts.net-0`). A slot in use is held as `FLOCK ADVISORY WRITE` by `nix __build-remote`. `main-lock` and `*.upload-lock` are not slots. Files for machines no longer configured stay behind.
- Nix names the file from `storeUri.render()`, which re-encodes and sorts query parameters; the exporter does not, so URIs with several query parameters may never match.
- **btrfs device numbers.** For a file on btrfs, `stat` reports the subvolume's device (e.g. `0:43`), but `/proc/locks` reports the filesystem's (e.g. `00:21`, i.e. `0:33`), the same one `/proc/self/mountinfo` shows. Matching locks on `stat`'s device never matches on btrfs, so the exporter takes the device of the mount holding `current-load/` from mountinfo.
- Hydra's queue runner does its own scheduling and does not use `current-load/`.

## GC roots and dead paths

- `nix-store --gc --print-roots` prints each link quoted, as a C++ path (`"/a/b" -> /nix/store/…`), with `"` and `\` escaped, in both Determinate 2.35.3 and upstream 2.34.8. `{censored}` (runtime roots seen by non-root clients) is bare.
- Running it deletes stale `gcroots/auto` links and stale `temproots/` files, as a GC does. That is why there is no stale-root metric: the profiles collector runs it every minute.
- The exporter runs Nix tools with `NIX_REMOTE=daemon`: under `ProtectSystem=strict` a root client could not open the local store, and through the daemon root's roots are uncensored.
- `nix-store --gc --print-dead` took 49.6 s of CPU on juicy-j and holds the GC lock, so the exporter walks the `Refs` table itself (about 0.5 s for 186k paths) with roots from `--print-roots` plus `temproots/`, following `keep-derivations` / `keep-outputs`.
- Home-manager profiles live under `~/.local/state/nix/profiles`, not `/nix/var/nix/profiles/per-user`; profiles are found from root links ending in `-<N>-link`.

## Store database

- `db.sqlite` is in WAL mode and world-readable. A read-only SQLite connection still needs to create or map `db.sqlite-shm`/`-wal` when the daemon has none open, so the collector unit has `ReadWritePaths=/nix/var/nix/db`. The exporter only opens the DB read-only.
- On juicy-j: aggregate queries over `ValidPaths` and a count over 1.5M `Refs` rows each take under 0.3 s. `ultimate = 1` marks paths built locally.

## Upkeep logs

Line formats the upkeep collector parses:

- GC: `N store paths deleted, X KiB freed`
- GC, Determinate: `note: hard linking is currently saving 71.2 GiB`; upstream: `note: currently hard linking saves 1.50 MiB`
- optimise: `2.2 GiB freed by hard-linking 618926 files`

The unit's last run is found with `systemctl show --timestamp=unix` (`InvocationID`, `ExecMainStartTimestamp`, `ExecMainExitTimestamp`, `Result`) and its lines with `journalctl _SYSTEMD_INVOCATION_ID=…`. determinate-nixd's own disk-pressure GC only logs that it is enabled, so it is not tracked.

## Not done yet

- Event metrics (build counts, durations, substitution) need an event source: Determinate's JSON log socket (`--option json-log-path`, consumed by determinate-nixd) or a `post-build-hook`.
- Per-origin build CPU: with `use-cgroups`, Nix reads each build cgroup's CPU time before deleting it and returns it in the build result (`cpuUser`/`cpuSystem`), but only to the client. Worth checking whether Determinate's JSON log carries those fields.
