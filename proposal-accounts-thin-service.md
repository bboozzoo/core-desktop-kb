# Thin org.freedesktop.Accounts service in the core26 base

Status: **under discussion**. The thin replacement has not been built. The
current desktop base instead stages a source-built real daemon; an
[archive-built daemon with helper compatibility](proposal-accounts-compat.md)
is another alternative. The D-Bus surface and its consumers are recorded in
[research-accounts-dbus-api.md](research-accounts-dbus-api.md).

## Idea

Ship a small standalone service in the core26 base snap that implements the
`org.freedesktop.Accounts` system-bus API instead of the real accountsservice
daemon (previously a provider snap, commit `c791afc`, in the 2026-11-26
model). The service runs unconfined like other base daemons; snapd mediates **client**
access with AppArmor D-Bus rules. It is D-Bus activated
(`org.freedesktop.Accounts.service` + a `Type=dbus` systemd unit, exactly the
wiring the base already uses for hostname1/login1/PolicyKit1).

GDM's needs come first (read the user list, user properties, session/language
writes — see the research doc); every other method returns a
`org.freedesktop.DBus.Error.NotSupported` error until implemented.

## Assumptions (stated, not yet validated)

- The service is a base-process running effectively unconfined, matching how
  `message-bus`, `polkitd`, `systemd-*` already run from the base. Authorization
  for privileged operations is delegated to polkit, not AppArmor.
- It is standalone, not owned by snapd (snapd-owned remains an alternative;
  the deciding factors — packaging, upgrade coupling with the base, reuse of
  snapd's D-Bus tooling — are open).
- The base build can carry it as a compiled part (the base already compiles Go
  for `session-broker` and Rust for generators), so no chisel slice is needed
  (none exists for accountsservice on chisel's `26.04` branch).

## GDM-first API scope

From the research doc, the methods/properties GDM reaches through
libaccountsservice:

- Implement first: `FindUserByName`, `FindUserById`, `CacheUser`,
  `UncacheUser`, `ListCachedUsers`, `UserAdded`/`UserDeleted` signals;
  user-object property reads (at minimum `Uid`, `UserName`, `RealName`,
  `AccountType`, `HomeDirectory`, `Shell`, `Language`, `Session`,
  `SessionType`, `IconFile`, `Locked`, `PasswordMode`, `SystemAccount`,
  `LocalAccount`, `Saved`); `SetLanguage`, `SetSession`, `SetSessionType`;
  `org.freedesktop.DBus.Properties` get/getAll and `PropertiesChanged`;
  `Changed` signal.
- `org.freedesktop.DBus.Error.NotSupported` for now: `CreateUser`,
  `DeleteUser`, `SetPassword`, `SetPasswordMode`, `SetAccountType`,
  `SetRealName`, `SetIconFile`, `SetAutomaticLogin`, expiration policies,
  and the remaining setters. libaccountsservice treats a D-Bus error as a
  failed call, so callers degrade gracefully.

## Sketch design

- Language: Go (single static binary, matches the UC toolchain and the base's
  existing Go parts; pure D-Bus implementation without GLib). C/GLib remains
  an alternative if reuse of upstream test tooling matters.
- User-db reads: parse `passwd`/`group` (+ `/var/lib/extrausers` equivalents)
  directly with NSS-order semantics (`files systemd extrausers` in the base's
  nsswitch.conf), or via cgo NSS; no direct write access initially.
- User-object paths: `/org/freedesktop/Accounts/User<UID>` (the pattern
  `/org/freedesktop/Accounts{,/User[0-9]*}` the fork's interface already
  targets).
- State: in-memory first; persist GDM-written session/language selections
  later in `/var/lib/AccountsService/users/*` (real-daemon file format) so
  machines keep their choices across base refreshes. `/var/lib/AccountsService`
  must be seeded writable like other base state (factory/writable pattern the
  fat base already used).
- Change detection: inotify on the passwd/extrausers files to emit
  `UserAdded`/`UserDeleted`/`Changed` (required for the greeter to refresh).
- Privileged ops stay polkit-authorized when they are implemented
  (`org.freedesktop.PolicyKit1.Authority.CheckAuthorization`; polkitd is in
  the base); the GDM write subset needs no polkit in upstream.

## Base build changes (core-base-desktop)

New part emitting: the binary (e.g. `/usr/libexec/accounts-daemon` or a new
name — see open items), `usr/share/dbus-1/system-services/org.freedesktop.Accounts.service`,
`usr/lib/systemd/system/accounts-daemon.service` (+ `dbus-…` alias),
`usr/share/dbus-1/system.d/org.freedesktop.Accounts.conf`, and factory seeding
for the writable state directory. nsswitch.conf already covers extrausers.

## Snapd side (mediation)

The fork's `accountsservice` interface (`snapd-work-desktop` `1d6e61f102`) is
written for a **confined provider snap** on the slot side; with the service in
the base the slot recipe (extrausers rw, helper execs, seccomp, peer-less
receive) is obsolete and the daemon needs no confinement at all. What remains
is the **client (plug) recipe**: confined greeter/runtime snaps connecting to
`org.freedesktop.Accounts`. The plug rules must not pin
`peer=(label=SLOT_SECURITY_TAGS)` — the activated service is an unconfined
base process (the existing code comments already flag activation caveats).
Options, to validate: rework `accountsservice` to a plug-only interface with
unconfined-peer rules, or grant the same via the generic `dbus` interface on
the system bus.

## Phasing and validation

1. P1: activation wiring + read subset + signals; validate with `gdbus`
   calls and the GDM greeter on a desktop VM (user list renders, login works).
2. P2: `SetLanguage`/`SetSession`/`SetSessionType` + persistence.
3. P3: admin-facing subset (`SetRealName`, `SetAccountType`, `SetPassword`,
   `CreateUser`/`DeleteUser` for a first-boot wizard) with polkit.
4. P4: whatever else `gnome-control-center`/Shell need; remaining methods stay
   `NotSupported`.

`chpasswd` is not on the GDM-first critical path: nothing GDM calls changes
passwords, so the 1017 extrausers chpasswd (see
[login-accountsservice.md](login-accountsservice.md)) lands only with P3's
`SetPassword`. P1/P2 need the base's stock `passwd_bins` chpasswd as-is.

Acceptance can reuse the accountsservice snap's existing smoke coverage
(`/usr/libexec/accounts-daemon` bus smoke) against the base payload.

## Open items

- Name of the binary/unit vs the real daemon's, and migration from either
  the base-shipped daemon or the former provider snap (two services must not
  own the bus name during a transition image).
- `DaemonVersion` value to report; whether any consumer gates on it.
- Whether NSS ordering (`files` before `extrausers`) matches the expected
  local-account set (extrausers UID range vs system accounts).
- Arm64 build and sizes (base growth for the thin binary is expected to be
  well under the +2.7 MiB of the full accountsservice chain — see
  [login-accountsservice.md](login-accountsservice.md)).
- Refresh/rollback semantics for `/var/lib/AccountsService` state across base
  swaps.
- snapd-owned alternative: what snapd already provides for D-Bus service
  mediation and whether owning the service there changes the migration story.

## Related documents

- [research-accounts-dbus-api.md](research-accounts-dbus-api.md) — API
  surface, GDM consumer mapping, base wiring pattern, current image state.
- [login-accountsservice.md](login-accountsservice.md) — payload and backend
  sizing for the accountsservice-in-base question.
- [proposal-accounts-compat.md](proposal-accounts-compat.md) — alternative
  retaining the archive daemon with private helper replacements.
- [proposal-base-integration.md](proposal-base-integration.md) — general base
  composition contracts this would join.
