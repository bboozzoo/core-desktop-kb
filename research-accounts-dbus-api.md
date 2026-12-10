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
issues, not a fresh GDM-side observation. The method-semantics and
authorization sections below come from the same revision's `daemon.c` and
`user.c` implementations (`daemon_local_*` handlers, `user_set_*` handlers),
read-only, so they describe the archive build's behaviour, not upstream
variants.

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

## Method semantics (expected functionality)

The daemon keeps an in-process cache of user objects (username → user,
`priv->users` in `daemon.c`) and hands out object paths
(`/org/freedesktop/Accounts/User<UID>`). Clients read/write those objects via
`org.freedesktop.Accounts.User` and `org.freedesktop.DBus.Properties`; changes
travel as signals. Reading is open to any caller; privileged writes are
polkit-authorized (next section).

Manager methods:

| Method | Expected functionality |
| --- | --- |
| `FindUserByName(s) → o` | Resolve a username to the user's object path, loading it on demand; error if absent. |
| `FindUserById(x) → o` | Same, by UID. |
| `CacheUser(s) → o` | Load the user, mark it **cached**, return its path. Only cached (non-system) users are returned by `ListCachedUsers`, and the daemon keeps cached users alive across its internal reloads. Greeters call this so the account shows up in the login list and its data stays warm. |
| `UncacheUser(s)` | Clear the cached flag, drop the user's saved state (it stops appearing in `ListCachedUsers`). |
| `ListCachedUsers → ao` | Object paths of all cached, non-system users — the greeter's user list. |
| `CreateUser(s name, s fullname, i accountType) → o` | Create an account (on UC: extrausers via the shadow helper), return its path, emit `UserAdded`. `accountType` 0=standard, 1=administrator. |
| `DeleteUser(x id, b removeFiles)` | Delete the account, optionally with home; emit `UserDeleted`. |
| `GetUsersLanguages → as` | Languages in use across non-system users, frequency-sorted (language-selection UIs). |

Signals: `UserAdded(o)` / `UserDeleted(o)` fire when a record appears or
disappears (the daemon watches passwd/extrausers, so external changes trigger
them too). Manager properties: `DaemonVersion(s)` (daemon version string),
`HasNoUsers(b)`, `HasMultipleUsers(b)`, `AutomaticLoginUsers(ao)` (paths of
autologin-enabled users, read by GDM's autologin handling).

User-object read properties:

| Group | Properties |
| --- | --- |
| Identity | `Uid(t)`, `UserName`, `RealName`, `AccountType(i)` (0 standard, 1 admin), `HomeDirectory`, `Shell`, `SystemAccount(b)`, `LocalAccount(b)` |
| Locale/session | `Language`, `Languages(as)`, `FormatsLocale`, `InputSources(aa{ss})`, `Session`, `SessionType`, `XSession`, `Location` |
| Look | `IconFile`, `BackgroundFile`, `XKeyboardLayouts(as)` |
| Login stats | `LoginFrequency(t)`, `LoginTime(x)`, `LoginHistory(a(xxa{sv}))`, `XHasMessages(b)` |
| Access flags | `Locked(b)`, `PasswordMode(i)` (0 regular, 1 set-at-login, 2 disabled), `PasswordHint`, `AutomaticLogin(b)`, `Saved(b)` (user configured at least once through this API) |

User writes, by function:

- Locale/session: `SetLanguage`, `SetSession`, `SetSessionType` (persist the
  user's selection; the GDM-needed set), plus `SetLanguages`, `SetFormatsLocale`,
  `SetInputSources`, `SetLocation`.
- Identity: `SetRealName`, `SetUserName` (rename), `SetEmail`,
  `SetHomeDirectory`, `SetShell`.
- Display: `SetIconFile`, `SetBackgroundFile`, `SetXKeyboardLayouts`,
  `SetXHasMessages` (the unread-messages dot), `SetXSession`.
- Credentials/access (admin): `SetPassword(s password, s hint)`,
  `SetPasswordHint`, `SetPasswordMode(i)`, `SetLocked(b)`, `SetAccountType(i)`,
  `SetAutomaticLogin(b)`.
- Expiry (admin): `GetPasswordExpirationPolicy`, `SetPasswordExpirationPolicy`,
  `SetUserExpirationPolicy`.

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

## Polkit authorization

Yes — the daemon polkit-checks every privileged method, and the mapping is
declared in the interface XML:

- Caller identity: the daemon resolves the caller via
  `GetConnectionUnixUser`/`GetConnectionUnixProcessID` on the bus (the fork's
  confined-daemon slot policy grants those; a base-shipped unconfined
  service just performs the lookup).
- Authorization: `org.freedesktop.PolicyKit1.Authority.CheckAuthorization`
  (`polkit_authority_check_authorization`, `daemon.c`), with one of three
  actions: `org.freedesktop.accounts.user-administration` (admin ops:
  `CreateUser`, `DeleteUser`, `CacheUser`, `UncacheUser`, `SetPassword`,
  `SetAccountType`, `SetLocked`, `SetAutomaticLogin`, expiry setters),
  `org.freedesktop.accounts.change-own-password` (own `SetPassword`/
  `SetPasswordMode`), `org.freedesktop.accounts.change-own-user-data`
  (own `SetRealName`, `SetLanguage`, `SetSession`, `SetIconFile`, …). The
  self-vs-other routing is per handler (`user.c`: same caller →
  `change-own-*`, otherwise `user-administration`).
- Declarative part: the per-method action comes from annotations on the
  interface XML; unannotated accesses (reads, getters) are allowed by default
  (`user.c`). The action policy files ship with the package
  (`usr/share/polkit-1/actions/org.freedesktop.accounts.policy`).
- Side channel: the daemon watches the polkit authority's `Changed` signal so
  cached authorization decisions are dropped when policy changes (the fork's
  slot policy grants this receive for the confined daemon).

Thin-service implication (inference): with the service unconfined in the
base, polkit is the only authorization gate for admin ops — the same trust
model as the real daemon on a normal Ubuntu host, and a plain D-Bus call
since `polkitd` is already in the base. The GDM-fired subset (`SetLanguage`/
`SetSession`/`SetSessionType` on the user themself) resolves without a polkit
agent prompt, so the thin service's P1/P2 need no polkit interaction;
admin ops (P3) need the service to act as a polkit client.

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

- [proposal-accounts-compat.md](proposal-accounts-compat.md) — proposed
  archive-built daemon with helper compatibility.
- [proposal-accounts-thin-service.md](proposal-accounts-thin-service.md) — the
  thin base service plan built on this surface.
- [login-accountsservice.md](login-accountsservice.md) — payload sizing and the
  helper-backend question for putting accountsservice into the base.
