# Archive AccountsService with extrausers helper compatibility

Status: **under discussion**. This proposes using the Ubuntu 26.04 archive-built
AccountsService daemon unchanged, not changing the daemon's source or claiming
that account operations have been tested. It is an alternative to the
source-built daemon currently staged in the desktop base (`core-base-desktop/snapcraft.yaml`)
and the [thin reimplementation](proposal-accounts-thin-service.md).

## Evidence and limits

Read-only inspection on 2026-12-10, host Arch Linux; no VM or image test:

- [login-accountsservice.md](login-accountsservice.md) records the Ubuntu
  `accountsservice 23.13.9-8ubuntu5.2` archive binary's compiled-in helper
  paths and argv, the base's shadow/extrausers support, and the stock
  `chpasswd` gap (archive and base inspection dated 2026-11-25/26).
- [research-accounts-dbus-api.md](research-accounts-dbus-api.md) records the
  daemon's D-Bus API, polkit authorization and activation files.
- `core-base-desktop`, branch `bboozzoo/desktop-login-experiment`, commit
  `83652232e72d49d6722bf5a16a8dfdf42c22f84f`: `snapcraft.yaml`
  (`desktop-accounts-daemon` part), `patches/accounts-extrausers.patch`,
  `Makefile` and `hooks-build/100-factory-files.build` currently build a
  patched daemon, seed `/var/lib/AccountsService` writable and provide the
  extrausers database. This proposal would replace the daemon build, not
  install a second owner of `org.freedesktop.Accounts`.
- `accountsservice-snap`, branch `bboozzoo/desktop-login-experiment`, commit
  `c791afc32b29729bada6734be4999af0706bf999`:
  `chpasswd/chpasswd-guard.c` documents and guards against multi-record
  `SetPassword` input; `snap/snapcraft.yaml` stages an extrausers-aware
  `chpasswd.real`. These are precedents, not a base integration.
- Local `systemd.exec(5)` (host systemd 262) documents `BindReadOnlyPaths=`
  as unit-private bind mounts that imply a mount namespace. Compatibility
  with the **archive unit's** hardening and the Core Desktop guest's systemd
  is not verified.

## Proposed packaging

Stage the archive `accountsservice` deb payload (daemon, D-Bus activation,
systemd unit, bus policy, polkit action, templates) and only the runtime
libraries not already in the base. Keep the existing writable state and NSS/PAM
extrausers wiring. Do not stage the archive `adduser`/`perl-base` dependency:
provide a small helper accepting only the daemon's known invocation instead.
The archive daemon calls absolute paths, so `$PATH` changes will not redirect
it. A package dependency on `libaccountsservice0` is not proof the daemon
needs that client library at runtime; check ELF dependencies when staging.

Stage distinct helpers such as `/usr/libexec/accountsservice/adduser.compat`,
`userdel.compat` and `chpasswd.compat`. Map them to the compiled-in paths in
**accounts-daemon.service only**, not with base-wide `/usr/sbin` symlinks:

```ini
[Service]
BindReadOnlyPaths=/usr/libexec/accountsservice/adduser.compat:/usr/sbin/adduser
BindReadOnlyPaths=/usr/libexec/accountsservice/userdel.compat:/usr/sbin/userdel
BindReadOnlyPaths=/usr/libexec/accountsservice/chpasswd.compat:/usr/sbin/chpasswd
```

The D-Bus activation file must start this unit. The bind destinations must
exist; `/usr/sbin/adduser` is absent from the current base and may need a
placeholder in its read-only rootfs. The other two destinations already hold
shadow binaries. The unit's child processes inherit its mounts; other system
services retain their normal tools. Private helper filenames may be symlinks
to their implementations, but symlinking over the base-wide `/usr/sbin/userdel`
or `/usr/sbin/chpasswd` would change unrelated callers and is not proposed.

## Helper contracts to validate

| Archive daemon call | Proposed helper behaviour |
| --- | --- |
| `/usr/sbin/adduser --quiet --disabled-password --gecos <real name> <name>` | Accept only this form; create the user in extrausers via the base's `useradd --extrausers`, preserving private group, home/skel, GECOS, locked-password, account defaults and failure semantics. The daemon's separate `usermod` group operations must still work. Do not assume a simple argv substitution is equivalent to Debian `adduser`. |
| `/usr/sbin/userdel -f [-r] -- <name>` | Accept only the daemon's forms; invoke the **original** shadow `userdel` at a separate private path with `--extrausers`, preserving `-r` home removal and failure reporting. The wrapper must not recurse into its bind-mounted path or delete a files/NSS account. The daemon calls `userdel`, **not** `deluser`. |
| `/usr/sbin/chpasswd -e` with one `name:crypt\n` record on stdin | Reject multiple records, separators and unexpected options before invoking an extrausers-aware password writer. Adapt the existing guard to a base-owned path and stage a maintained 1017-patched `chpasswd` per architecture, or validate another safe extrausers writer. Stock base `chpasswd` cannot update extrausers here. Do not log hashes. |

Do not accept arbitrary helper arguments just because the caller is root.
Check the unit's `ProtectSystem=`, `ReadWritePaths=` and other sandboxing:
`/var/lib/extrausers` must be writable for these operations, and home
creation/removal must reach the intended writable filesystem. A bind mount
changes the helper's executable, not the unit's filesystem write permissions.
The archive daemon's D-Bus/polkit authorization remains in place; compat
helpers are **not** a substitute for it.

## Alternatives and trade-offs

- **Current source-built daemon:** reverses the archive's `adduser` patch and
  adds `--extrausers` to `useradd`/`userdel` in `daemon.c`. Fewer helper shims,
  but builds AccountsService from source in the base build and still leaves
  `SetPassword` to address.
- **Archive `adduser` plus perl-base:** avoids an `adduser` compatibility
  implementation but adds the measured ~2.7 MiB compressed dependency delta
  (see [sizing](login-accountsservice.md)) and needs extrausers configuration
  and the provider snap's adduser fixes. The `userdel` and `chpasswd` paths
  still need attention.
- **Thin service:** implements only selected D-Bus behaviour; more API and
  authorization work, not the least-effort way to retain the archive daemon.

## Validation before selection

1. Inspect the exact archive binary, unit, dependencies and helper argv for
   each target architecture; fail packaging if they change unexpectedly.
2. In a disposable image, verify D-Bus activation, the unit's mount mappings
   (`/proc/<pid>/mountinfo` or a unit-local check), and that a separate system
   process still sees the unmodified `userdel` and `chpasswd`.
3. Exercise `CreateUser` (standard and admin), `DeleteUser` both with and
   without home removal, and `SetPassword` with valid and injected input;
   check NSS, extrausers files, group membership, home ownership and login.
   Check failed operations leave no partial account or unintended file edits.
4. Exercise greeter reads/session settings, polkit denial and base refresh/
   rollback with persistent AccountsService state. Repeat on amd64 and arm64.

No archive helper replacement, base package staging or VM behaviour has been
implemented or verified by this proposal.

## Related documents

- [login-accountsservice.md](login-accountsservice.md) — archive payload,
  helper argv, extrausers support and sizing.
- [research-accounts-dbus-api.md](research-accounts-dbus-api.md) — real daemon
  API, authorization and activation.
- [proposal-accounts-thin-service.md](proposal-accounts-thin-service.md) —
  alternate implementation, not a prerequisite.
- [proposal-base-integration.md](proposal-base-integration.md) — base
  composition and writable state contracts.
