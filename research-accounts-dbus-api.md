# org.freedesktop.Accounts D-Bus API: surface, consumers and base wiring

## Scope and question

The desktop login stack needs the `org.freedesktop.Accounts` system-bus
service. [proposal-accounts-thin-service.md](proposal-accounts-thin-service.md)
plans a thin standalone reimplementation shipped in the core26 base; this
research records what that API surface is, what GDM actually consumes, and
how a base-shipped, D-Bus-activated system service is wired today. All
observation, no design.

## Evidence and limits

Read-only inspection on 2026-11-26: archive sources (`apt-get source`) in a
throwaway `ubuntu:26.04` (resolute) container, `unsquashfs` listings of the
2026-11-26 core26 desktop base snap and its chisel manifest, and the
`snapd-work-desktop` fork at `1d6e61f102`.

| Key | What | Revision |
| --- | --- | --- |
| API XML + deb wiring | `accountsservice 23.13.9-8ubuntu5.2` (resolute-updates) | archive |
| GDM | `gdm3 50.1` source (resolute) | archive |
| Client lib | `libaccountsservice0` source (same accountsservice package) | archive |
| Base | `core26_20261126+desktop_amd64.snap` (`build-artifacts/2026-11-25/core26-full-JZFK2g4b/`), SHA-256 `8a42e580…` | `core-base-desktop` `f6e143e3` |
| Snapd fork | `snapd-work-desktop`, interface `accountsservice` | `1d6e61f102` |

Not verified: live calls from a running greeter on a VM; the full set of
consumers beyond GDM (see open items in the proposal). GDM links
libaccountsservice as a library; the D-Bus traffic below is what that library
issues, not a fresh GDM-side observation.

## API surface (from the interface XML)

Manager `org.freedesktop.Accounts` (path `/org/freedesktop/Accounts`):

- Methods: `ListCachedUsers → ao`; `FindUserById(x) → o`; `FindUserByName(s) → o`;
  `CreateUser(s name, s fullname, i accountType) → o`; `CacheUser(s) → o`;
  `UncacheUser(s)`; `DeleteUser(x id, b removeFiles)`; `GetUsersLanguages → as`.
- Signals: `UserAdded(o user)`; `UserDeleted(o user)`.
- Properties (read): `DaemonVersion(s)`, `HasNoUsers(b)`, `HasMultipleUsers(b)`,
  `AutomaticLoginUsers(ao)`.

User objects `org.freedesktop.Accounts.User` (paths `/org/freedesktop/Accounts/User*`):

- Write methods (25): `SetUserName`, `SetRealName`, `SetEmail`, `SetLanguage(s)`,
  `SetLanguages(as)`, `SetFormatsLocale`, `SetInputSources`, `SetXSession`,
  `SetSession`, `SetSessionType`, `SetLocation`, `SetHomeDirectory`, `SetShell`,
  `SetXHasMessages`, `SetXKeyboardLayouts`, `SetBackgroundFile`, `SetIconFile`,
  `SetLocked`, `SetAccountType`, `SetPasswordMode(i)`, `SetPassword(s,s)`,
  `SetPasswordHint`, `SetAutomaticLogin`, `GetPasswordExpirationPolicy`,
  `SetPasswordExpirationPolicy`, `SetUserExpirationPolicy`.
- Read properties (26): `Uid(t)`, `UserName`, `RealName`, `AccountType(i)`,
  `HomeDirectory`, `Shell`, `Email`, `Language`, `Languages(as)`, `Session`,
  `SessionType`, `FormatsLocale`, `InputSources(aa{ss})`, `XSession`, `Location`,
  `LoginFrequency(t)`, `LoginTime(x)`, `LoginHistory(a(xxa{sv}))`,
  `XHasMessages(b)`, `XKeyboardLayouts(as)`, `BackgroundFile`, `IconFile`,
  `Saved(b)`, `Locked(b)`, `PasswordMode(i)`, `PasswordHint`,
  `AutomaticLogin(b)`, `SystemAccount(b)`, `LocalAccount(b)`.
- Signal: `Changed`.

## What GDM consumes (GDM 50.1 via libaccountsservice)

GDM talks to the service only through libaccountsservice (`ActUserManager` /
`ActUser`). Its own source uses: `act_user_manager_get_default`,
`act_user_manager_get_user` (by name), `act_user_manager_cache_user`;
`act_user_get_language/session/session_type`, `act_user_is_loaded`,
`act_user_is_local_account`, `act_user_is_nonexistent`; writes
`act_user_set_language`, `act_user_set_session`, `act_user_set_session_type`.

Translated to the D-Bus API (libaccountsservice's generated proxies,
`act-user-manager.c`/`act-user.c`):

- `FindUserByName` / `FindUserById`, `CacheUser` / `UncacheUser`,
  `ListCachedUsers`, `UserAdded`/`UserDeleted` signals (manager refresh).
- User-object property reads (real name, icon, language, session, session
  type, account type, local/system flags, locked, saved, …) via
  `org.freedesktop.DBus.Properties`.
- Writes GDM needs: `SetLanguage`, `SetSession`, `SetSessionType`.
  (The greeter's remembered-session and language selection flow through these.)

GDM does **not** use: `CreateUser`, `DeleteUser`, `SetPassword`,
`SetPasswordMode`, `SetAccountType`, `SetRealName`, `SetIconFile`,
expiration/lock/autologin methods, or the admin-oriented properties. Note the
other desktop consumers (GNOME Shell user menu, gnome-control-center, a
first-boot wizard) would need more; local desktop repos
(`ubuntu-desktop-session-snap`, `ubuntu-core-desktop`, provd) contain no
AccountsService D-Bus code today — only build/CI scripts reference it.

## Base wiring for a D-Bus-activated system service

The current core26 desktop base already runs the whole pattern; a new service
only adds files:

- `usr/share/dbus-1/system-services/` already holds activated services
  (`org.freedesktop.{hostname1,locale1,login1,network1,PolicyKit1,resolve1,
  systemd1,timedate1}.service`, netplan, wpa_supplicant). Each `[D-BUS
  Service]` entry names `Exec`, `User=`, and optional `SystemdService=`; e.g.
  PolicyKit1 → `Exec=/usr/lib/polkit-1/polkitd --no-debug`, `User=root`,
  `SystemdService=polkit.service`.
- Matching `dbus-org.freedesktop.*.service` systemd units (alias
  `Type=dbus`, `BusName=...`) plus `dbus.service`/`dbus.socket` are present.
- `usr/share/dbus-1/system.d/` confs gate ownership and access (root owns
  the name; default policy allows sends to the name and the
  Properties/Introspectable interfaces).
- `polkitd` + `polkit.service` + actions live in the base, so a service can
  call `org.freedesktop.PolicyKit1.Authority` for authorization.
- `etc/nsswitch.conf` already reads `files systemd extrausers` for
  passwd/group/shadow, so a user-db read through NSS (or direct passwd-file
  parsing) sees extrausers accounts.

The real accountsservice deb is the model for the activation files:
`org.freedesktop.Accounts.service` (`Exec=/usr/libexec/accounts-daemon`,
`User=root`, `SystemdService=accounts-daemon.service`) and
`accounts-daemon.service` (`Type=dbus`, `BusName=org.freedesktop.Accounts`,
`StateDirectory=AccountsService`, plus the hardening block). Its system.d
conf is: root may own `org.freedesktop.Accounts`; default policy allows
sends to the name and the `org.freedesktop.DBus.{Properties,Introspectable}`
interfaces on both manager and user paths.

## Current image state (context)

The 2026-11-26 "final" image (`build-artifacts/2026-11-25/core26-image-final-Y2CIyk3w`,
provenance `d010d19…`) ships accountsservice as a **provider snap**
(`accountsservice-full-bxZrNeWu`, commit `c791afc`) on top of the slim base
`f6e143e3` — not in the base. A base-shipped thin service would replace that
snap in the model; see the proposal's migration section.

## Related documents

- [proposal-accounts-thin-service.md](proposal-accounts-thin-service.md) — the
  thin base service plan built on this surface.
- [login-accountsservice.md](login-accountsservice.md) — payload sizing and the
  helper-backend question for putting accountsservice into the base.
