# GNOME login, PAM and the host/runtime boundary

## Evidence and limits

Read-only inspection on 2026-11-19 of the Arch Linux host `galeon`
(GDM `51.1.1-1`, systemd `262.2-1`) and the Ubuntu Core VM
`ubuntu@vsock%59467` (`ubuntu-Standard-PC-Q35-ICH9-2009`, snapd
`2.76.3+g78dca3a.78dca3a`). The VM has `core26-desktop`,
`gnome-desktop-runtime` and `ubuntu-desktop-session` at revision `x1`,
and stock `core26` at revision `750`. Evidence includes installed PAM
policies, snap payloads, `systemctl show`, `loginctl`, `findmnt`, process
labels and boot journal entries. Source inspected read-only:

- `GNOME/gdm`, `main`, `eb66ded7b195f48a4853447a987147b6a861f9c3`:
  [`daemon/gdm-session.c`](https://github.com/GNOME/gdm/blob/eb66ded7b195f48a4853447a987147b6a861f9c3/daemon/gdm-session.c)
  and [`daemon/gdm-session-worker.c`](https://github.com/GNOME/gdm/blob/eb66ded7b195f48a4853447a987147b6a861f9c3/daemon/gdm-session-worker.c).
  This is upstream source, **not** a verified build match for either machine.
  The VT and credential-transition paths were also checked in the upstream
  `50.0` tag, `7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e`, in the same files.
- `GNOME/gnome-session`, `50.0`,
  `9d3b90ab0de1a3b479f8628446ac3e5b08cd71c1`:
  `gnome-session/{leader-main,leader-systemd,service-main}.c` and
  `tools/gnome-session-ctl.c`. The session snap builds this release with
  local patches; the tagged source alone is not the installed binary.
- `GNOME/mutter`, `50.0`,
  `e25c42e63234a9e3480567ab46ecf20fcefdf938`:
  `src/backends/meta-launcher.c` and
  `src/backends/native/meta-device-pool.c`. The installed Mutter build was
  not matched to this source.
- `canonical/core-base-desktop`, `desktop/26`,
  `fea653f29ef06a43d10460c788f0a8aa01687a39`: files under
  `variants/desktop/static/` and `hooks/` cited below.
- `canonical/ubuntu-desktop-session-snap`, `desktop/26`,
  `2697819d8c35678b5b1d9494c99b24f36d218f63`:
  `snap/snapcraft.yaml`, `scripts/run-session.sh`,
  `patches/gnome-session-environment-broker.patch` and `README.md`.
- `canonical/ubuntu-core-desktop`, `main`,
  `cc7069d64915dbd0f8d7cb8c97e2ba410745225a`: `build.sh`,
  `ubuntu-core-desktop-26-amd64-dangerous.json`.
- `canonical/ubuntu-core-desktop-snapd` (local `snapd-work-desktop`),
  `desktop/26`, `78dca3acd0dcc04b738a24b07e9dae7c7dc66c72`:
  `snap/validate.go`, `interfaces/mount/spec_test.go`, and
  `interfaces/builtin/{gdm,login_session_control,wayland}.go`. The credential
  follow-up also inspected `snap/system_usernames.go`,
  `overlord/snapstate/check_snap.go`, `osutil/user.go` and
  `interfaces/{apparmor,seccomp}/{backend,template}.go` at this revision.
  The strict-login-manager follow-up additionally inspected
  `interfaces/builtin/{systemd_user_control,desktop_launch}.go`,
  `snap/snapenv/snapenv.go` and `cmd/snap-confine/snap-confine.c`.

A **2026-11-20 read-only credential follow-up** used the same VM endpoint,
hostname and snapd version, with stock `core26` revision `646` installed
rather than the earlier `750`. It inspected `ps` identities/labels,
`/proc/PID/status`, `getent`, NSS configuration and GDM service/profile
settings. Its process IDs and credential snapshot below are distinct from
the 2026-11-19 session observations. No credential-changing syscall was
traced, and GDM's tagged source was not matched to the installed binary.

A further **2026-11-20 read-only source review** examined uninterrupted
confinement and the proposed `login-manager` interface. It reused the VM
evidence above without a new VM inspection, and added:

- `sddm/sddm`, tag `v0.21.0`,
  `63780fcd79f1dbf81a30eef48c28c699ab15aded`:
  `src/daemon/Greeter.cpp`, `src/helper/{HelperApp,UserSession}.cpp` and
  `services/sddm.service.in`. This was not matched to an installed KDE build.
- `roddhjav/apparmor.d`, `main`,
  `fcf47c7111e3b4bd4c2c083ce603850415352dd2`:
  `apparmor.d/groups/kde/{sddm,sddm-greeter,sddm-xsession}`. These are
  third-party policy examples, not policies verified on Ubuntu Core.

In those 2026-11-19/20 inspections, no new graphical login, logout,
refresh, stock-`core26` image, or strict GDM/SDDM snap prototype was run.
The installed `gnome-desktop-runtime` was inspected on the VM; its separate
source repository was not inspected. A separate 2026-11-24 interface-smoke
VM inspection is recorded below; it was not a graphical login test.
For the observed boot and confinement path, see
[research-session-startup.md](research-session-startup.md); for the service graph, see
[research-session-services-model.md](research-session-services-model.md).

## Normal GDM → PAM → logind → desktop path

**Upstream source and host observation:** GDM brokers greeter verification
through a `gdm-session-worker` process. The worker calls `pam_start()` with
the selected service name, then (for password login) `pam_authenticate()`,
`pam_acct_mgmt()`, `pam_setcred()` and `pam_open_session()` as the exchange
advances. PAM conversation prompts and replies pass between worker and
greeter via GDM's session broker; the greeter does not itself call PAM.
After a successful open, the worker launches the selected session command
through `gdm-wayland-session` for Wayland. On cleanup it calls
`pam_close_session()` if the session reached the open state. These are
conditional steps, not a claim that every authentication reaches launch
(GDM source: `daemon/gdm-session{,-worker}.c`).

The **PAM service file** chooses authentication, account and session
modules; it is not the GNOME session definition. `pam_systemd.so` in the
session stack registers the login with the host's `systemd-logind` and
arranges its session scope, seat association and user runtime directory.
Logind starts or reuses the separate `user@UID.service` system unit, whose
`systemd --user` manages the user's services. User-manager processes are
not generally children of the GDM-launched session process; the manager
can outlive a graphical login if another login or linger keeps it running.
See [pam_systemd(8)](https://www.freedesktop.org/software/systemd/man/latest/pam_systemd.html),
[systemd-logind.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-logind.service.html)
and [user@.service(5)](https://www.freedesktop.org/software/systemd/man/latest/user@.service.html).

**Host check:** Arch GDM runs `/usr/bin/gdm` via `gdm.service`.
`/usr/lib/pam.d/gdm-password` includes `system-local-login`, reaching
`pam_systemd.so` through `/etc/pam.d/system-login`. The observed Wayland
login uses PAM service `gdm-password`, `session-4.scope` under
`user-1020.slice`, and a separate `user@1020.service` (`PAMName=systemd-user`).
Arch keeps the vendor GDM PAM service under `/usr/lib/pam.d`; Ubuntu Core's
installed service files are under `/etc/pam.d`. Do not generalize one
distribution's vendor-file path to the other.

### PAM password-helper contracts and selection

**Read-only source review, 2026-12-04; not a new VM observation.** In
`linux-pam/linux-pam` tag `v1.7.4`, commit
`a9eba8dc365abcf52e747240a67c280cf7050bfd`,
[`pam_unix_auth.c`](https://github.com/linux-pam/linux-pam/blob/a9eba8dc365abcf52e747240a67c280cf7050bfd/modules/pam_unix/pam_unix_auth.c)
gets the authentication token from PAM. Its
[`support.c`](https://github.com/linux-pam/linux-pam/blob/a9eba8dc365abcf52e747240a67c280cf7050bfd/modules/pam_unix/support.c)
conditionally forks its build-time `CHKPWD_HELPER` with `USER nullok` or
`USER nonull`, writes the password followed by NUL to its stdin pipe and
reads its exit status. It also invokes the helper with an empty password
when checking blank-password eligibility. For account checks,
[`pam_unix_acct.c`](https://github.com/linux-pam/linux-pam/blob/a9eba8dc365abcf52e747240a67c280cf7050bfd/modules/pam_unix/pam_unix_acct.c)
executes `USER chkexpiry` and reads both exit status and a decimal days-left
value on stdout. The
[`unix_chkpwd.c`](https://github.com/linux-pam/linux-pam/blob/a9eba8dc365abcf52e747240a67c280cf7050bfd/modules/pam_unix/unix_chkpwd.c)
helper rejects terminal stdin and restricts a non-root real UID from checking
another user's shadow entry. These sources were not matched to the installed
base build.

Ubuntu `pam`, branch `ubuntu/resolute`, commit
`b4638e8184dcdb6f868756d0b1cde03e38bb3609`,
[`debian/patches/extrausers.patch`](https://git.launchpad.net/ubuntu/+source/pam/plain/debian/patches/extrausers.patch?id=b4638e8184dcdb6f868756d0b1cde03e38bb3609)
adds `pam_extrausers` as a copy of `pam_unix` for
`/var/lib/extrausers/{passwd,shadow}`. Its module similarly calls
`/usr/sbin/pam_extrausers_chkpwd` with `USER nullok`, `USER nonull` or
`USER chkexpiry`; authentication sends the NUL-terminated password on
stdin and takes the helper exit status, while expiry returns status and a
textual integer plus newline on stdout. The implementations differ in
input bounds and error behavior; identical semantics were not established.
The local `canonical/core-base-desktop` experiment branch,
`83652232e72d49d6722bf5a16a8dfdf42c22f84f`,
`static/etc/pam.d/common-auth` tries `pam_extrausers.so` before
`pam_unix.so`; `common-account` includes `pam_unix.so`, not
`pam_extrausers.so`. Strings from the separately inspected local extracted
base payload (`../build-artifacts/tmp-inspect/base26-new/`) show both
`/usr/sbin` helper paths; its exact package build was not established, and
this does not show whether either helper was executed.

**Helper-selection limit:** Ubuntu's extrausers `passverify.c` tries direct
shadow lookup first. On failure it returns `PAM_UNIX_RUN_HELPER` only if
the module has non-root effective UID or its SELinux condition applies; a
root GDM worker can return `PAM_AUTHINFO_UNAVAIL` without executing the
helper. Upstream `pam_unix` also attempts a direct lookup where configured,
but has different fallback behavior. The actual confined GDM and locker
helper paths, package build options and shadow-read failures were **not
traced**. See the [brokered-check proposal](proposal-pam-chkpwd-rpc.md)
for a candidate IPC/drop-in design, not an observed facility.

### GNOME Shell lock/unlock and PAM write boundaries

**Read-only source/policy review, 2026-12-10; not a VM unlock trace.**
`GNOME/gnome-shell`, tag `50.0`,
`aecaec6ad79e5f77e19d590d746d0f4c06825420`,
[`js/ui/screenShield.js`](https://github.com/GNOME/gnome-shell/blob/aecaec6ad79e5f77e19d590d746d0f4c06825420/js/ui/screenShield.js),
[`js/ui/unlockDialog.js`](https://github.com/GNOME/gnome-shell/blob/aecaec6ad79e5f77e19d590d746d0f4c06825420/js/ui/unlockDialog.js),
[`js/gdm/authPrompt.js`](https://github.com/GNOME/gnome-shell/blob/aecaec6ad79e5f77e19d590d746d0f4c06825420/js/gdm/authPrompt.js)
and [`js/gdm/util.js`](https://github.com/GNOME/gnome-shell/blob/aecaec6ad79e5f77e19d590d746d0f4c06825420/js/gdm/util.js);
`GNOME/gdm`, tag `50.0`, `7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e`,
[`daemon/gdm-session.c`](https://github.com/GNOME/gdm/blob/7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e/daemon/gdm-session.c),
[`daemon/gdm-session-worker.c`](https://github.com/GNOME/gdm/blob/7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e/daemon/gdm-session-worker.c)
and [`daemon/gdm-manager.c`](https://github.com/GNOME/gdm/blob/7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e/daemon/gdm-manager.c).
The inspected GNOME Shell source was not matched to the installed session
snap; GDM's tagged source was not matched to its packaged binary.

GNOME Shell's shield makes the screen modal and sets logind's locked hint;
its unlock dialog uses `AuthPromptMode.UNLOCK_ONLY` and asks GDM for an
`OpenReauthenticationChannel` for the logged-in user. Shell does **not**
call PAM itself. GDM creates a separate reauthentication conversation,
using either the existing login worker or a temporary reauth channel if the
session is frozen. On a successful path the worker calls `pam_start()`,
`pam_authenticate()`, `pam_acct_mgmt()` and `pam_setcred()` with
`PAM_REINITIALIZE_CRED`; it can call
`pam_chauthtok()` if an account check requires a new token. GDM's reauth
branch reports verification complete **instead of** invoking
`pam_open_session()`; worker cleanup calls `pam_end()` but not
`pam_close_session()` because this transaction never opened a session. The
original login's PAM/logind session remains. GDM then requests logind to
unlock that existing session. These are source paths, not evidence that an
Ubuntu Core screen was successfully unlocked.

For **ordinary verification** the Unix/extrausers modules need the password
record or a trusted checker with access to it, not writable shadow files.
For **password changes**, the selected password module needs a privileged
writer for its database; the `*chkpwd` helpers do not implement this. Local
`canonical/core-base-desktop`, branch `bboozzoo/desktop-login-experiment`,
`83652232e72d49d6722bf5a16a8dfdf42c22f84f`,
`static/etc/pam.d/common-password` selects `pam_extrausers.so` or
`pam_unix.so`; their target records are in `/var/lib/extrausers/shadow`
and `/etc/shadow`, respectively. The earlier VM's `/etc/shadow` was
read-only; this review did not test a password change through GDM.

Other state is separate from shadow: this base's `static/etc/pam.d/common-auth`
includes `pam_faillock` `preauth`/`authfail`/`authsucc`, conditionally skipped
by `static/usr/lib/core/lockout-not-enabled.sh` unless
`/etc/writable/account-locked.enable` exists. When enabled, the module can
write/clear failure records, normally under `/var/run/faillock`, not shadow
([`pam_faillock(8)`](https://man7.org/linux/man-pages/man8/pam_faillock.8.html),
[`faillock.conf(5)`](https://man7.org/linux/man-pages/man5/faillock.conf.5.html),
mutable manuals consulted 2026-12-10). Login session hooks such as
`pam_systemd` and GNOME Keyring have their own integration/state needs;
reauthentication does not rerun the PAM **session** stack. No complete
installed-policy write inventory or AppArmor/mount-namespace test was done.

### Host PAM forwarding and session state

**Read-only source/API review, 2026-12-07; not a VM observation.** This
follow-up examined SSSD reuse, wallet state and the consequences of moving
PAM into a separate process. No packaged Ubuntu build was matched to these
upstream revisions, and no authentication, socket authorization or session
launch was exercised. The candidate design and acceptance tests live in
[the full-stack PAM proposal](proposal-pam-stack-coredesktop.md).

| Reference | Repository, branch/tag and commit | Inspected paths |
| --- | --- | --- |
| SSSD | `SSSD/sssd`, `master`, `c7060a512cf25964bb217aad27fb80f83ceed76c` | `src/providers/proxy/{proxy_auth,proxy_child}.c` |
| Linux-PAM | `linux-pam/linux-pam`, `v1.7.4`, `a9eba8dc365abcf52e747240a67c280cf7050bfd` | `libpam/pam_item.c` |
| GNOME runtime | `canonical/gnome-desktop-runtime`, `bboozzoo/desktop-login-experiment`, `567d8c32108ebc76ec46255b5e2ddab0f9db059d` | `snap/snapcraft.yaml` |
| Session snap | `canonical/ubuntu-desktop-session-snap`, local `bboozzoo/desktop-login-experiment`, `2697819d8c35678b5b1d9494c99b24f36d218f63` | `snap/snapcraft.yaml` |
| GNOME Keyring | `GNOME/gnome-keyring`, `main`, `45834efc60c21573e7c913d5f25192e5a45ac714` | `pam/gkr-pam-module.c` |
| KWallet PAM | `KDE/kwallet-pam`, `master`, `6013e535c8524a88aef1358bbfe37037c5bf53f7` | `pam_kwallet.c` |
| systemd | `systemd/systemd`, `v258`, `781d9d0789379d1ea1f2ecefb804d41e9c8b6c38` | `src/login/pam_systemd.c` |
| GDM | `GNOME/gdm`, `50.0`, `7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e` | `daemon/gdm-session-worker.c`, `daemon/gdm-wayland-session.c`, `daemon/gdm-manager.c` |
| Base | `canonical/core-base-desktop`, local `bboozzoo/desktop-login-experiment`, `83652232e72d49d6722bf5a16a8dfdf42c22f84f` | `static/etc/pam.d/common-{auth,account,password,session}`, `session-broker/cmd/desktop-session-lookup/launch.go` |
| Snapd | local `snapd-work-desktop` (origin `bboozzoo/snapd`), `bboozzoo/desktop-login-experiment`, `4c855acc0bab0a5f78822b6687f4ff29823901f6` | `sandbox/cgroup/tracking.go`, `cmd/snapd/cli/cmd_run.go` |

API documentation consulted on the same date:
[`pam_set_data(3)`](https://man7.org/linux/man-pages/man3/pam_set_data.3.html),
[`pam_setcred(3)`](https://man7.org/linux/man-pages/man3/pam_setcred.3.html),
[`pam_start_confdir(3)`](https://man7.org/linux/man-pages/man3/pam_start_confdir.3.html),
[`pam_chauthtok(3)`](https://man7.org/linux/man-pages/man3/pam_chauthtok.3.html),
[`pam_sm_chauthtok(3)`](https://man7.org/linux/man-pages/man3/pam_sm_chauthtok.3.html),
[`pam_sss(8)`](https://man.archlinux.org/man/pam_sss.8.en) and
[`sssd.conf(5)`](https://man.archlinux.org/man/sssd.conf.5.en).
These are mutable manual-page references, not a snapshot or a verified match
to Core's installed libraries.

**SSSD proxy behavior:**
[`proxy_auth.c`](https://github.com/SSSD/sssd/blob/c7060a512cf25964bb217aad27fb80f83ceed76c/src/providers/proxy/proxy_auth.c)
dispatches authentication, account and password-change requests to a child,
but returns success for setcred/open-session/close-session without invoking
the target stack. In
[`proxy_child.c`](https://github.com/SSSD/sssd/blob/c7060a512cf25964bb217aad27fb80f83ceed76c/src/providers/proxy/proxy_child.c),
`call_pam_stack()` starts and ends a PAM handle per request. Its normal
conversation answers echo-off prompts with the supplied password and rejects
other styles; password changes use a separate constrained conversation. This
is not a persistent, general interactive PAM relay. It does not describe the
capabilities of SSSD's native Kerberos or other backends.

The SSSD manuals document a proxy PAM target for authentication, account and
password changes; `access_provider` defaults to `permit`. `pam_sss` offers
`forward_pass` for subsequent local modules. Documented trusted-caller controls
are UID/domain based, with UID 0 always admitted to the PAM responder; they
are not evidence of snap-label or self-account enforcement. Core extrausers
identity integration and the complete effective socket policy were not tested.

**Wallet state:** GNOME Keyring's
[`gkr-pam-module.c`](https://github.com/GNOME/gnome-keyring/blob/45834efc60c21573e7c913d5f25192e5a45ac714/pam/gkr-pam-module.c)
reads `PAM_AUTHTOK` during auth. If unlock needs a daemon and auth does not
request auto-start, it stores `gkr_system_authtok` with a cleanup callback.
Session opening retrieves it, can start/unlock the daemon and clears it.
KWallet's
[`pam_kwallet.c`](https://github.com/KDE/kwallet-pam/blob/6013e535c8524a88aef1358bbfe37037c5bf53f7/pam_kwallet.c)
also saves the password during auth and retrieves it during session opening
to derive unlock material and start its daemon with a pipe/socket handoff.
Both modules' setcred functions return success without credential work.
**Inference:** putting those deferred-unlock paths entirely behind the
inspected SSSD proxy loses their auth-to-session continuity and session hook;
it does not destroy wallet contents. Keeping the modules in the local handle
alongside `pam_sss` is a different arrangement, not a verified confined setup.

**PAM state versus process state:** `pam_set_data()` associates private data
and a cleanup callback with a handle; callbacks run on replacement or
`pam_end()`, with flags including `PAM_DATA_SILENT` relevant to forked cleanup.
`pam_setcred()` concerns module-specific credentials, not automatic ordinary
UID/GID/default-group setup. The module password API has preliminary/update
callbacks while the application API performs the complete password change.
`pam_start_confdir()` permits a separate service-policy directory.

In systemd's
[`pam_systemd.c`](https://github.com/systemd/systemd/blob/781d9d0789379d1ea1f2ecefb804d41e9c8b6c38/src/login/pam_systemd.c),
the D-Bus session-creation path uses the calling process's pidfd, or the
caller-relative PID form. The module retains session-related data/environment
for cleanup. **Inference:** merely copying the returned session ID to another
process does not reproduce registration or inherited process state.

**GDM and launch association:** the worker's PAM-before-fork/credential and
child-watch behavior is described [below](#credential-transition-and-confinement).
The rechecked `gdm-wayland-session.c` sends `RegisterSession` to GDM, and
`gdm-manager.c` resolves the sender's display session using its PID/UID through
`get_display_and_details_for_bus_sender()`. An environment ID alone is not the
registration contract. No proxy-side registration, same-UID concurrent-session
selection or terminal handoff was tested.

**Local experiment limits:** Base's common-session contains `pam_umask`,
`pam_unix` and optional `pam_systemd`; its common-auth/password also include
lockout/quality policy. The experiment's `systemdRunCommand()` starts a new
system service as a UID with a small environment and no PAM/client FDs, not a
child inheriting a live PAM worker's context. Snapd's tracking code can move
an app into a snap-named transient scope. **Inference:** a new host worker's
initial cgroup inheritance alone cannot establish the final snap process's
logind association or full cleanup behavior. The earlier detached-scope test
limits remain; no new process/cgroup or device-policy test was performed.

#### Snap-local keyring packaging and token access

**Same-date read-only follow-up, 2026-12-07:** the runtime's snapcraft file at
`567d8c3` stages `gdm3`, `libpam-gnome-keyring` and `gnome-keyring`, with per-file
layouts for GDM policies and `pam_gnome_keyring.so`. Its declared apps are GDM
and a session leader, not a separate keyring app. The session snap at `2697819`
declares `gnome-keyring-daemon`, with `dbus-freedesktop-secrets`,
`dbus-gnome-keyring` and `dbus-freedesktop-impl-portal-secret` slots. These are
source packaging facts, not observations of a running daemon or effective
socket policy. Full repository/branch revisions are in the table above.

GNOME Keyring's inspected module reads the token from its own handle, stores
it locally when deferring unlock and uses the PAM environment during daemon
startup. Linux-PAM's
[`libpam/pam_item.c`](https://github.com/linux-pam/linux-pam/blob/a9eba8dc365abcf52e747240a67c280cf7050bfd/libpam/pam_item.c)
restricts `pam_get_item()` access to `PAM_AUTHTOK` and `PAM_OLDAUTHTOK` to module
context; an application call returns `PAM_BAD_ITEM`. **Inference:** merely
relaying a remote conversation does not establish the local token consumed
by the keyring module, and environment produced on a local handle does not
automatically reach a host-owned launcher.

No direct-PAM-started daemon label, compiled-in daemon path in the packaged
build, control-socket sharing, token handoff, keyring unlock or password change
was tested. The [snap-local hooks proposal](proposal-pam-stack-coredesktop.md#snap-local-gnome-keyring-hooks-with-host-core-pam)
records a possible integration method, not implemented support.

## Observed Ubuntu Core VM

**Authentication and session registration:** A root GDM worker from
`/snap/gnome-desktop-runtime/current/usr/libexec/gdm-session-worker` runs
under the **host `gdm` AppArmor profile**, not a runtime snap-app profile.
The base's `/etc/pam.d/gdm-password` includes `common-auth`,
`common-account` and `common-session`; `common-auth` uses
`pam_extrausers.so` and `common-session` calls `pam_systemd.so`. These
common files, `pam_systemd.so`, logind and `user@.service` are also present
in the VM's installed stock `core26`; comparison found no differences in
the inspected `common-auth`, `common-account` and `common-session` files.
Stock `core26` did **not** contain the inspected GDM-specific PAM service
files, `gdm.service` or `/etc/apparmor.d/gdm`.

The boot journal records `pam_unix` opening the greeter's
`gdm-launch-environment` session, `pam_extrausers` authentication and
`pam_unix` opening the `ubuntu` user's `gdm-password` session. Logind
registered the greeter on `seat0` as class `greeter`, and the Wayland
`ubuntu` session as class `user` (`session-2.scope`). Its user manager runs
separately as `user@1000.service` (`PAMName=systemd-user`); SSH logins for
that UID share it. The journal also records `pam_systemd` failing to set
ambient capabilities and **ignoring** the error: the graphical session
nevertheless started. This is evidence for the observed boot, not a trace
of the entire authentication conversation.

### Separate 2026-11-24 interface-smoke VM

**Active VM preparation and interface connections, read-only inspection after
connection.** On host `galeon`, a separate persistent QEMU overlay booted a
fresh GNOME image at `root@127.0.0.1:59487` (vsock CID 59487), hostname
`localhost`, snapd `2.76.3`, kernel `7.0.0-44-generic`, date 2026-11-24.
The root SSH shell reported `unconfined`. The boot base was the older
`core26-desktop` snap `20261108+desktop`, **not stock `core26` or the new
Base broker package**. Host `gdm.service` remained active; the confined
runtime snap's `gdm` daemon remained disabled. The image was built using
`canonical/ubuntu-core-desktop`, branch `bboozzoo/desktop-login-experiment`,
commit `cc7069d64915dbd0f8d7cb8c97e2ba410745225a` plus an
uncommitted brand-ID change in its model JSON. The old Base snap's exact
source revision was not independently established.

Inputs included `canonical/ubuntu-core-desktop-snapd` at local branch
`bboozzoo/desktop-login-experiment` commit `28b17d2ddf` (files
`interfaces/builtin/{desktop_session,login_manager,session_manager}.go`,
`cmd/snap-update-ns/change.go`, `daemon/api_desktop_sessions.go`),
`canonical/gnome-desktop-runtime` at `e6b4bec08cf1` (`snap/snapcraft.yaml`),
and `miracle-wm-org/miracle-wm` at `cde1dd30ff86` (`snap/snapcraft.yaml`,
`session/usr/share/wayland-sessions/miracle-wm-snap.desktop`). The snapd
artifact predates the subsequent `4568856e3b` change granting extra
session-manager user-systemd methods; do not infer those methods were tested
here. The artifact reports plain version `2.76.3`, not its git revision.

After seeding, the three new connections were made manually:
`gnome-desktop-runtime:login-manager` to `:login-manager`,
`miracle-wm:session-manager` to `:session-manager`, and
`gnome-desktop-runtime:desktop-session` to
`miracle-wm:desktop-session`. The root-only snapd
`GET /v2/desktop-sessions?id=miracle-wm.miracle-wm-snap&login=gnome-desktop-runtime.gdm`
returned HTTP 200 with provider `miracle-wm`, app `miracle-wm-session`,
revision `x1` and its revision-specific source/target paths. The same
request as `nobody` returned HTTP 403; an unknown session ID and the
unprivileged greeter app as login selector each returned HTTP 404. In a
`snap run --shell gnome-desktop-runtime.gdm` namespace, the file
`/usr/share/wayland-sessions/miracle-wm.miracle-wm-snap.desktop` contained
the fixed client `Exec=` and matched the provider source file's device/inode
(`1818:3086`). The host had no such miracle-wm session file. This verifies
one connected file mount in that snap namespace, not that GDM selected it.
A later active disconnect of only that new `desktop-session` connection
made the file absent in the GDM snap namespace; reconnect restored the
connection and the readable file. This did not test a login in progress or
provider refresh.
The snap shell could not read `/proc/self/attr/current` directly. A later
host-side `/proc`/`ps` observation of its `sleep 8` diagnostic child recorded
`snap.gnome-desktop-runtime.gdm (enforce)`, UID/GID 0, `Seccomp: 2` with two
filters and `NoNewPrivs: 0`. This is evidence for a **snap-shell diagnostic
process**, not for a running confined GDM worker or successful login.

For user-context tests, root used `useradd --extrausers` to create the
`login-test` account (UID/GID 1000, `sudo` group) in this disposable overlay;
its initial random password was recorded mode 0600 outside every
repository, and a disposable public key permits SSH. A key-based SSH login
as that account succeeded and reported an `unconfined` shell; logind listed
its user session and user manager. No password value or private key was
committed. This was **active account provisioning**, not evidence that GDM
can authenticate or switch to that user.

**Later account preparation, active on the same VM:** on 2026-11-24 the owner
chose simpler disposable test passwords. `chpasswd` updated the
`login-test` extrausers shadow entry; root also created `ubuntu` via
`useradd --extrausers` (UID/GID 1001, `sudo` group). Both NSS password hashes
matched their respective owner-chosen test inputs when recomputed locally;
password-based SSH or GDM authentication was **not** verified. The older
external random-password record is superseded but retained. Root's
`/etc/passwd` and `/etc/shadow` resolve to the read-only
`core26-desktop` squashfs. Plain and encrypted `chpasswd` attempts for
root failed without changing its hash. The existing root SSH key still
works; the owner chose a separate reproducible image build rather than a
live host-wide shadow bind mount. No password or private key was committed.

**Manual experiment setup:** after checking none of the three target names
existed in host user-unit paths, root created new symlinks in
`/run/systemd/user/` for `miracle-wm-session.target`,
`miracle-wm-session-shutdown.target` and `miracle-wm-xdg-autostart.target`.
Each points to the installed `miracle-wm` revision `x1` under
`/snap/miracle-wm/x1/usr/lib/systemd/user/`. On a fresh SSH login as
`login-test`, `systemctl --user show` reported all three `LoadState=loaded`
with `FragmentPath` under `/run/systemd/user/`. No target was started.
These temporary, revision-pinned links are **manual VM setup**, not
snapd-owned registration or a stock-base integration contract; they will
not survive reboot. No existing host unit was replaced or deleted.

**Confined-bootstrap diagnostic, not a desktop startup:**
`snap run --shell miracle-wm.miracle-wm-session` timed out before entering
`snap-confine`
with the session bus set, both as root and as `login-test`; the
`miracle-wm.miraclemsg` shell worked. For both users, a bounded
`busctl --user` call to
`org.freedesktop.portal.Documents.GetMountPoint` timed out after six
seconds. In the inspected snapd source (`cmd/snap/cmd_run.go` at
`28b17d2ddf`), apps declaring the `desktop` plug synchronously activate
the document portal before snap confinement/tracking. **Inference:** the
unresponsive portal blocks that pre-launch step; the exact server failure
was not traced. Unsetting `DBUS_SESSION_BUS_ADDRESS` for one diagnostic
invocation let the bootstrap snap shell run, but is not a session fix.
Observed from host `/proc`/`ps` while that shell slept: label
`snap.miracle-wm.miracle-wm-session (enforce)`, UID/GID 1000, `Seccomp: 2`
with two filters. A separate `miracle-wm.miraclemsg` snap-shell diagnostic
under the SSH user had the same enforcing/seccomp boundaries and ran in
`user@1000.service/app.slice/snap.miracle-wm.miraclemsg-<UUID>.scope`,
not the SSH login scope. This is snap app tracking for a helper, **not**
evidence that an independently launched compositor can control the graphical
logind seat. No compositor binary or graphical session was launched. Subsequently, the
VM's snapd snap was actively refreshed from revision `x1` to `x2` using an
amd64 artifact built from the experiment branch at `c247320180` (SHA-256
`877a80a6b1c8f10b5d8b9e1191447f05f48f7f3108581eec05a813bda6ceb100`);
it still reports version `2.76.3`. With a normal session bus as `login-test`,
`snap run --shell miracle-wm.miracle-wm-session` then logged a Documents
portal `context deadline exceeded` warning after five seconds, entered
`snap-confine`, created a transient snap tracking scope and exited the test
shell successfully. A later host-side sample of this normal-bus shell showed
`snap.miracle-wm.miracle-wm-session (enforce)`, UID/GID 1000, `Seccomp: 2`
with two filters, in `user@1000.service/app.slice/snap.miracle-wm.miracle-wm-session-<UUID>.scope`.
Host GDM stayed active and the snap GDM daemon inactive;
the three manual connections persisted. This verifies the bounded **portal
method reply** and snap-shell startup, not the compositor, a graphical seat
or the proposed broker. The deadline does not bound initial session-bus
connection/authentication. That `x2` artifact predates the later app-only-role hardening. The VM was
then actively refreshed to snapd revision `x3`, built from the experiment
branch at `d7f98c7daed8f41340324ccee7f63e6e7f115832` (artifact SHA-256
`fc4ba62743538cc037bfe03b593393a5a186b39101787ef8bdadb70faec4fbeb`).
The manual connections persisted, host GDM stayed active and the snap GDM
daemon disabled. Generated AppArmor policy contained `JobRemoved` for
`miracle-wm-session` but not for `miracle-wm` or `miraclemsg`; the GDM snap
namespace still showed the session file. A normal-bus `miracle-wm-session`
snap shell again started after a five-second portal warning. This checks
runtime policy selection for those installed apps; no deliberately unscoped
or component-hook snap was installed to test the hardening, and no GDM login
or compositor was attempted.

**Systemd child-launch diagnostic, active on the same VM:** under root
`setpriv --no-new-privs`, `systemd-run --system --collect --pipe
--uid=login-test -p RuntimeMaxSec=20s` started a short-lived `/bin/sh`
through PID 1. Inside the unit, UID/GID were 1000, supplementary groups
included `sudo`, `NoNewPrivs: 0`, and the cgroup was the transient system
service; stdout reached the caller and the unit was collected on exit.
With an SSH login holding the user manager open and bounded
`XDG_RUNTIME_DIR`/user-bus values, the same invocation pattern ran
`/usr/bin/snap run --shell miracle-wm.miraclemsg` as UID 1000 and reached
its snap shell. This demonstrates that a broker with
`NoNewPrivileges=true` can *ask PID 1* to start a separate user process that
then enters normal snap tooling. It was a hand-run control, not a broker
request, the registered `miracle-wm-session` app, a graphical seat or a
logout/lifetime test. `--pipe` relayed standard I/O; no PAM or extra file
descriptors were passed.

**Stop gate failed for that independent launch path:** a second short-lived
`systemd-run --system --collect --pipe` proof started
`snap run --shell miracle-wm.miraclemsg` as `login-test` under transient
system unit `core-desktop-stop-proof-1795518276.service` (MainPID 29124).
Its confined `sleep 12` child (PID 29197) ran instead in
`user@1000.service/app.slice/snap.miracle-wm.miraclemsg-<UUID>.scope`.
Stopping the *system* transient unit left PID 29197 alive after a one-second
check. Root sent `SIGTERM` to that experiment-owned PID and confirmed it
exited; host GDM stayed active. These are active VM observations on snapd
revision `x3`, not proof about a graphical login or real compositor.
`--pipe` relayed standard I/O but did **not** make stopping the launching
unit terminate the independently tracked *shell child*. This test provides
no cleanup link from that `StopUnit` to such descendants.

**Control with a direct snap app, same VM:** a disposable, strictly confined
`core26` test snap `core-desktop-lifetime-probe` (revision `x1`, SHA-256
`fd5daeb7d62c5fc0ccc3bbe23aeefb83bf0b33a9dda07d7d57263bfa1448ec3b`)
was built from unversioned scratch files outside Git at
`../desktop-lifetime-probe/{meta/snap.yaml,bin/linger}` and installed only
in the overlay. Its `linger` script ends in `exec /usr/bin/sleep 20`;
there is no source branch/commit for this disposable fixture. With the same root
`setpriv --no-new-privs systemd-run --system --collect --pipe
--uid=login-test` launch, the confined `sleep` (PID 29809) was *also* the
system unit's `MainPID` despite running in a snap scope under
`user@1000.service`. Stopping that unit terminated the confined PID. A
separate `--wait --pipe` invocation with `RuntimeMaxSec=3s` reported
`Finished with result: timeout` and killed its direct app after about three
seconds; no probe-labelled process remained. Thus stop/cap behavior differed
between the diagnostic shell-child case and a direct exec-style app. Neither
case exercised the registered miracle-wm bootstrap, GDM's PAM login or
broker-crash recovery. The disposable test snap and build files were left
in place; no user artifacts were removed.

**Second registered provider, active VM setup:** a separate disposable
strict snap `desktop-session-probe` (revision `x1`, SHA-256
`f880c7e0cb70886d1ff43a8f274e186c0f307bef9f0502cee6f93d16db4c15b4`)
was packed from unversioned scratch files outside Git at
`../desktop-session-probe/{meta/snap.yaml,bin/linger,usr/share/wayland-sessions/probe.desktop}`.
Its `linger` app ends in `exec /usr/bin/sleep 20`, declares an app-scoped
`session-manager` plug, and is the `desktop-session` slot's registered app.
The disposable VM connected that slot to the existing GDM consumer plug
without disconnecting miracle-wm. The root-only snapd lookup for
`desktop-session-probe.probe` returned HTTP 200 with app `linger`, revision
`x1` and the expected source/target paths. The GDM snap namespace saw the
probe file at the same device/inode (`1819:8`) as its provider source while
the miracle-wm file remained visible. This validates two independent
publication connections in one consumer snap; no Base broker launch or GDM
session choice was exercised. The test snap was left installed. Later, with
no provider app running, a separate `desktop-session-probe` revision `x2`
was installed from unversioned scratch files at
`../desktop-session-probe-v2/` (artifact SHA-256
`e76d7ffbd6c486fa91c086820a48d6f8981cefd76773d93a222177cb31d0678c`).
The `linger` app now ends in `exec /usr/bin/sleep 8`; its connection
persisted. The root-only snapd query returned provider revision `x2`, and
the GDM snap namespace file matched the new source inode (`1825:8`), not
the retained x1 source (`1819:8`); miracle-wm's file remained visible.
This verifies an idle-provider refresh/publication update, not refresh of
an active login or brokered process.

**Policy-only broker gate (before the second provider test):** the overlay
was actively refreshed to snapd
revision `x4`, built from `canonical/ubuntu-core-desktop-snapd` branch
`bboozzoo/desktop-login-experiment` commit `b64cf8ce67627af4193074393b46acb771f655b2`
(artifact SHA-256
`ef9293c1ed6e78da4ec9b1b5f1e85600cbe3022fdd1b92a4b961f33c1c59cf65`).
The generated `snap.gnome-desktop-runtime.gdm` AppArmor profile contained
system-bus `Lookup`, `Launch`, `Stop` send and `Finished` receive rules for
the fixed broker name/path; the separate GNOME greeter app profile did not.
The host GDM service remained active, the confined GDM daemon inactive and
the desktop-session connection persisted. There was **no installed Base
broker service** in this older boot base, so no broker D-Bus call, launch or
login was exercised by this policy check.

**Broker-loss policy gate:** the overlay was then actively refreshed to snapd
revision `x5` from branch `bboozzoo/desktop-login-experiment` commit
`772a3b5158df81faf6feeb3a416e1b0895ee5f7f` (artifact SHA-256
`971aa4ef3be480a1fcfbebf75cdc7d17df7365affc99f36e0ee21232da1579aa`).
Generated AppArmor policy for `gnome-desktop-runtime.gdm` now also contained
a system-bus `NameOwnerChanged` receive rule from `org.freedesktop.DBus`;
the separate greeter app profile did not. Both manually connected session
providers remained connected, host GDM stayed active and snap GDM inactive.
No broker was started, so signal delivery on an actual broker restart was
**not** verified by this profile inspection.

**Confined client packaging and greeter lifetime:** an active attempt to
refresh `gnome-desktop-runtime` was denied because the host GDM greeter still
ran `gnome-desktop-runtime.ubuntu-desktop-session` from revision `x1`.
Stopping host `gdm.service` alone did **not** terminate that greeter leader:
its `gnome-session-init-worker` remained under the greeter user's independent
`user@UID.service/app.slice/snap.gnome-desktop-runtime.ubuntu-desktop-session-<UUID>.scope`.
Restarting host GDM before the old user scope had drained created additional
greeter sessions. Old greeter names could disappear from NSS while logind
still listed their numeric UIDs; `loginctl terminate-user <old UID>` then
failed to look up that user. Terminating the specific greeter logind sessions
and waiting for their snap-scoped leaders to exit finally cleared the block.
No regular graphical user session was stopped, and root SSH remained usable.

The runtime refresh then succeeded to revision `x2` from
`canonical/gnome-desktop-runtime` branch `bboozzoo/desktop-login-experiment`
commit `fa92c5d29e003abb98334514848d9cb4fb634917` (artifact SHA-256
`e9fbc2b7be8483a46cf03e22816947f0258a3e7adaf4f1967017800715bd9714`).
Host GDM restarted with one greeter session; the confined snap GDM daemon
remained disabled, and both `desktop-session` connections persisted. The
packaged executable at
`/snap/gnome-desktop-runtime/x2/usr/libexec/core-desktop-login-client` was
visible and executable at `/usr/libexec/core-desktop-login-client` inside a
`gnome-desktop-runtime.gdm` snap shell running as `login-test` (UID 1000).
Invoking it with an invalid session ID returned its own validation error.
This verifies the client layout and executable path, **not** a broker Launch,
GDM PAM flow or session lifetime. The VM's old boot base still lacks the
new Base broker; it was not started for this check.

**Source provenance after the 2026-11-24 rebase (read-only Git inspection):**
the Base commits cited in the following VM trials come from the pre-rebase
experiment based on `desktop/26`. They remain reachable from
`bboozzoo/desktop-login-experiment-desktop26-backup` at `3c07b0e80d`.
The current experiment branch instead starts at `canonical/core-base`
`upstream/main` commit `b580313afeb0` and ends at `ff0d0f0` (broker code
through `7ff73d0`, then the build helper); none of the old `desktop/26`
commits are in its ancestry. The clean broker-only Base was not built or
booted for these trials.

**Hand-staged read-only broker boundary:** on that older boot base, root
manually staged a Base `session-broker/` binary compiled from
`canonical/core-base-desktop`, branch `bboozzoo/desktop-login-experiment`,
commit `1e16b2b3a89a95d61c1124a5c2d617aec1558519`, plus an
experiment-owned system unit and D-Bus policy under writable `/etc`.
The unit ran as root with `NoNewPrivileges: 1`, was not enabled at boot and
exported **Lookup only**; no Launch or GDM service selection was made.
Five confined GDM snap-shell `Lookup` requests returned `AccessDenied`.
The broker's open-fd count rose from 7 to 12, with five new
`anon_inode:[pidfd]` descriptors. It was stopped. After a later manually
staged binary built from Base commit `bf5884ed32de8b74e7db09068df13573fcd8031b`
closed D-Bus `ProcessFD` values, five more denied requests left its fd count
unchanged at 6. This is active VM evidence of the original fd leak and its
runtime fix, **not** of a successful lookup.

Read-only `org.freedesktop.DBus.GetConnectionCredentials` inspection of a
live `gdbus monitor` process in the GDM snap app profile showed UID 1000,
`LinuxSecurityLabel` bytes for
`snap.gnome-desktop-runtime.gdm (enforce)\0`, and a `ProcessFD`.
The old broker authentication passed the full string to a resolver expecting
exactly `snap.<instance>.<app>`; **inference from source:** that enforcement
suffix explains the rejected valid caller. After a later manually staged
binary from Base commit `3c07b0e80de4ebe4a4c9f7cb5eca714c9c9f0ec9`
(artifact SHA-256
`ea465446bcabd16ae14fe7e2e10a0cbacb86f1b0cd44b5db10f0e97bd8486395`)
stripped exactly ` (enforce)`, the **Lookup-only** service accepted calls
from the confined GDM app shell as UID 1000. It returned registered
`desktop-session-probe`/`linger` at x1, then x2 after the idle refresh,
and `miracle-wm`/`miracle-wm-session` at x1. The same request from the
unconfined `login-test` SSH shell returned `AccessDenied`; `Launch` returned
`UnknownMethod` while the service was manually started without its
experiment opt-in. The service's post-lookup fds were sockets, not leaked
pidfds. This validates the connected-app lookup and sender-label boundary
on that VM, **not** session launch, the live caller's mount namespace or
logout. `ProcessFD` offers a possible process-identity handle for later
research; no pidfd-based authorization or namespace check was implemented.

**Manually opted-in Launch trial, not GDM login:** with snapd revision `x5`,
GNOME runtime `x2` and probe provider `x2`, root manually started the
hand-staged Base broker under a separate experiment-only unit with
`CORE_DESKTOP_SESSION_LAUNCH_EXPERIMENT=1` and `NoNewPrivileges: 1`.
Requests for an unknown session ID from the confined GDM app shell and a
request from the unconfined `login-test` SSH shell were denied without a
provider process. The confined client was then run as `login-test` (UID 1000)
from inside `gnome-desktop-runtime.gdm` confinement for the registered
`desktop-session-probe.probe` entry. The Base broker's systemd-run unit had
`MainPID=51648`, the same PID as the direct `linger` app after it entered
`snap.desktop-session-probe.linger (enforce)` with `Seccomp: 2` and two
filters in its separate `user@1000.service` snap scope. The eight-second
probe exited successfully according to the broker's system-unit journal;
no probe-labelled process remained. Host GDM stayed active and the confined
GDM daemon remained disabled.

**Completion failed:** the GDM-side client did not receive `Finished` and
hit its outer 26-second diagnostic timeout. Kernel audit recorded an
AppArmor `dbus_signal` receive denial for
`io.snapcraft.DesktopSessionLookup.Finished` to
`snap.gnome-desktop-runtime.gdm`: the signal's bus peer name was the broker's
*unique* name `:1.576`, whereas the snapd x5 policy required its well-known
`io.snapcraft.DesktopSessionLookup` name. The client's subsequent Stop got
`stop denied` because the broker had already removed the exited unit's
handle. The opted-in broker was stopped after confirming no remaining probe
processes. This proves independent confined process creation for one
short-lived registered app, **not** a working proxy completion channel,
logout, miracle-wm compositor or PAM-backed GDM login. A narrower receive
rule relying on the client's unique-owner check was committed as
`canonical/ubuntu-core-desktop-snapd` branch
`bboozzoo/desktop-login-experiment` commit
`5050b5129a943b797e64e28ad1f81c6282a490eb`.

**x6 completion and stop checks, active on the same VM:** snapd was refreshed
to revision `x6` from that commit (artifact SHA-256
`78c412ca81bc417d2208bd1a2d360da7169f40863146b5ed39db3ff4e71b29d5`).
The GDM app's generated policy now permits `Finished` from the broker's
unique bus sender by matching its path/interface/member and unconfined
label; the greeter has no broker authority. The manually opted-in Base
service remained separate from host GDM. Running the confined client as
`login-test` against registered probe provider `x2` again launched a direct
`linger` app as UID/GID 1000, with enforcing
`snap.desktop-session-probe.linger`, `Seccomp: 2` and two filters. Its PID
(53658) matched the broker-owned system unit's `MainPID` despite the snap
tracking scope under `user@1000.service`. After eight seconds, `Finished`
reached the client, which exited with status 0. No probe process remained.

In a second run, root sent `SIGTERM` only to the verified confined client
(PID 53916). Its Stop request ended the direct probe app (PID 53926) within
two seconds; the client exited with status 0, and no probe process remained.
Gracefully stopping the broker unit during another run also ended the probe;
the client observed broker loss and exited with status 1. In a separate
crash test, root sent `SIGKILL` only to the experiment broker process
(PID 54400). The client again observed broker loss and exited with status 1,
but the confined probe (PID 54570) was **still alive one second later**.
It exited naturally within the next ten seconds; no probe process remained
and host GDM stayed active. These are bounded trials with a short-lived
direct app, not proof of immediate broker-crash cleanup or of the
miracle-wm bootstrap. The crash left the opt-in broker unit failed; it was
not automatically restarted.

**Miracle-wm SSH-context control, active on the same VM:** the VM manually
connected `miracle-wm:hardware-observe`, `login-session-control` and
`raw-input` to Core; `opengl` and `session-manager` were already connected.
`desktop` and `desktop-legacy` had no implicit Core slot and stayed
unconnected. The `login-test` SSH session had no graphical seat
(`XDG_SEAT` empty). With the opt-in broker restarted, the confined GDM-app
client requested the registered `miracle-wm.miracle-wm-snap` entry from
`miracle-wm-org/miracle-wm` branch `bboozzoo/desktop-login-experiment`
commit `cde1dd30ff863e0a61e1e983c7f012ec86b3890b` (snap revision `x1`).
The broker's system unit had `MainPID=56591`; after the five-second
Documents-portal warning, its journal recorded Mir's
`Exception while creating graphics platform` / `Failed to find any
platforms for current system`. Kernel audit for that PID recorded
`snap.miracle-wm.miracle-wm-session` as UID 1000 and AppArmor-denied reads
of `libxkbcommon.so.0.13.1`, `libpcre2-8.so.0.14.0` and `libm.so.6`
under `/snap/core26/750/usr/lib/x86_64-linux-gnu/`. Mir server-platform
modules were present in the miracle-wm snap. The unit exited status 1
(after about seven seconds); the client returned 1 through its completion
path. No miracle-wm process remained, host GDM stayed active and the opt-in
broker was stopped.

**Read-only journal/profile follow-up for PID 56591:** Mir reported loading
modules from the packaged `mir/server-platform` path and discovering its
X11, Wayland, GBM-KMS and atomic-KMS drivers. It then logged
`Not using logind for session management: Logind TakeControl call failed:
Only owner of session may take control`, `Failed to find the current VT`
and `No session management supported`. Both KMS drivers found the VM's
`/dev/dri/card1` but reported `Failed to open device node: Permission denied`
and marked the environment unsupported. The generated snap profile granted
`/dev/dri/card[0-9]* rw`; no AppArmor denial of the DRM node was seen in
this sample. Additional denied base-library reads included libevdev, libelf,
libpciaccess, libexpat and libzstd, but this inspection did not establish
whether any was fatal rather than a loader fallback. **Inference:** the
SSH user's missing active seat/VT is the strongest observed explanation for
the DRM/platform failure; base-library denials remain a separate unresolved
policy question. Plugin dependencies and a real graphical-seat launch were
not traced or verified.

**Inspection limits:** no GDM password login or GDM PAM credential transition,
successful miracle-wm compositor/graphical seat, automatic user-unit
registration/startup, real graphical logout, reliable broker-crash cleanup,
refresh during an active login, or stock-`core26` boot was tested. Broker
Launch, completion and proxy Stop were verified for the short-lived direct
probe app; miracle-wm's only observed Launch exited on graphics-platform
failure, not an interactive desktop lifetime.
The model's device-serial request failed for the custom brand; seeding and
host GDM nevertheless reached active state. A snap-store unknown-interface
warning was also present; neither warning was investigated as a login
failure. The earlier VM's 2026-11-19/20 process observations above belong to
a different boot and must not be attributed to this experiment.

### Clean upstream-based Base build, 2026-11-24 (host, not VM)

**Active host build:** on the Arch build host, Snapcraft 9.2.1 with LXD
built `canonical/core-base-desktop`, branch
`bboozzoo/desktop-login-experiment`, committed source
`7ff73d0ae0ed7c9b31a1ca38fd1770cfdb62779a`, directly based on
`canonical/core-base` `upstream/main`
`b580313afeb0ec449192937b16a234acf663813c`. The fresh source archive
is retained at
`/home/maciek/work/canonical/core-desktop/build-artifacts/2026-11-24/desktop-base-check.IqQDZdQq/output2/source.tar`
(SHA-256 `38794c427f8294da004fcdcbaa7ba6afbec3602d781aec05b99e3441527507e0`),
with tool/input hashes in `output2/provenance.txt`. The resulting
`output2/core26-desktop_20261124+desktop_amd64.snap` is 66,383,872 bytes,
SHA-256 `2d148c5bb2db28570dd235f996bcc9662cb259b0ec0d59ee08e3d04f40bcc4ed`.
The broker-only hook test passed during the build. The reproducible build
helper was committed **after** this artifact as `ff0d0f07d6ae70107947e210dc1742f3e3d0fc5a`;
this artifact's archived input is still `7ff73d0`.

**Historical `core26-desktop` image trial, 2026-11-24:** the earlier image
used a custom Base named `core26-desktop`, SHA-256
`d1b651c656b44d41117b53819c07aa4be785c07f2de526a0931e4313e741f6e0`.
Its workspace is retained under
`/home/maciek/work/canonical/core-desktop/build-artifacts/2026-11-24/desktop-login-clean-image-20261124-437fdASg/`;
a compatibility symlink remains at its old `$HOME` path. Root SSH on port
59497 worked, snapd seeding completed, and GDM was disabled/inactive; host
`gdm.service` did not exist. User logs from this debug trial showed the GDM
`gdm.schemas` layout failure described below. At the owner's request, QEMU
PID 3196 was stopped with ACPI powerdown and the trial's `pc.img` and
`pc-clean-login-trial.qcow2` were removed; logs, provenance, source, snaps
and OVMF varstore remain. This was the wrong `core26-desktop` target image.
The older persistent VM disks were not changed.

**Current custom `core26` Base build:** `core-base-desktop` branch
`bboozzoo/desktop-login-experiment`, commit `4f08620656c42cc02cd9fdf05f4b9ba8e09d04c6`,
now builds a broker-enabled Base snap **named `core26`** (a local custom
build, not the Store Base). Artifact:
`/home/maciek/work/canonical/core-desktop/build-artifacts/2026-11-24/core26-broker-rebuild-20261124-Rm3xujPa/output-parent/output/core26_20261124+desktop_amd64.snap`,
SHA-256 `aea8c2aa130c734b4a5530c47303c1a275379a9372e0040e763c01eb0576f733`.
It contains the dormant broker binary, unit and bus policy, but no host GDM
or desktop PAM files. Follow-up commit `b447ea7d2d8a4c3dfc5e3bde6f58768c23c4fa0a`
adds the GDM NSS account `gdm` with UID/GID 200 and an empty `/var/lib/gdm`
stub only in the desktop variant; it adds no writable home mount. The rebuilt
`core26` snap is
`/home/maciek/work/canonical/core-desktop/build-artifacts/2026-11-25/core26-gdm-identity-only-8k1a9WNT/output-parent/output/core26_20261125+desktop_amd64.snap`
(SHA-256 `0114086c19d7e66e2c59d1c7bd613122eb55ba953d083f5f0ee93d08a556ed8b`).
Hook tests passed. It was copied to the VM as
`/var/tmp/core26-gdm-identity-only-b447ea7_amd64.snap` with matching hash,
but has not been installed.

**Current signed-model image build, 2026-11-24:** image source
`canonical/ubuntu-core-desktop` commit `d010d19944130c31cb6050cd1ea80e5b62aea1cd`
used the user-signed model assertion
`/home/maciek/work/canonical/core-desktop/ubuntu-core-desktop/ubuntu-core-desktop-26-amd64-dangerous.model`
(SHA-256 `3494ead2b38debb282dc60f849f79581a31eda47e26ae631ee0dfcf0707d254c`),
whose base is `core26` and whose snap list omits `core26-desktop`. The build
completed with `core26` x1, snapd 2.78, GDM runtime and miracle-wm; the user
requested skipping `accountsservice` and `provd`, both of whose old snaps
require `core26-desktop`. Image:
`/home/maciek/work/canonical/core-desktop/build-artifacts/2026-11-24/core26-broker-image-signed-model-YY6C2G67/source/build-core26-broker-image-20261124/pc.img`,
SHA-256 `78522d2048536e484ce4d38acdc28f44163a2afad473db26116216a797afffbe`.
The seed manifest lists `core26 x1` and no `core26-desktop`, `accountsservice`
or `provd`. The mode-0600 build log and provenance manifests remain outside
Git. The image itself was not booted by this session; the user reports a VM
is available. A later read-only SSH check at `vsock%59467` showed custom
`core26` x2, GDM runtime x2 in devmode, and the GDM service inactive. The
`gdm` service account/group are present at UID/GID 200; `login-test` and
`ubuntu` are absent. `root` exists as UID 0, but its shadow password is locked
on this VM. Default `ssh root@vsock%59467` authentication failed; root access
with the experiment's client key succeeded. The source Base creates root with
a locked hash (`hooks/000-provide-uids-gids.chroot`); the image builder sets a
password only while building its custom Base copy (`build.sh`, `usermod
--prefix`). The VM's image origin and whether a previous refresh changed its
root hash were not independently established. PAM, GDM startup, graphical
seat and broker lifetime remain unverified.

### Confined GDM runtime build, 2026-11-24 (host, not VM)

The initial amd64 build from runtime commit `c04c78ab66` is retained under
`build-artifacts/2026-11-24/gnome-desktop-runtime-c04c78a-CDjKk0xT/`
(SHA-256 `d32f5fc7c44e53dbeaec490e8f23898f612b108d89f8641a2ae366c74a6dada5`);
it lacked the GDM schemas layout. After the user's journal report, runtime
commit `c4d3baaf7dca4089ab1fcf390e5e7a94e9edb1fd` added a per-file
`/usr/share/gdm/gdm.schemas` mapping and built a replacement snap at
`build-artifacts/2026-11-24/gnome-runtime-gdm-schemas-20261124-FfpI8utU/output/gnome-desktop-runtime_0.1_amd64.snap`
(SHA-256 `b3584f24314e08df5ad647c7f2b683105e3767186baa2b064d7a96ba9400b62d`).
Packed manifest inspection confirmed the mapping source exists and GDM stays
disabled. A later VM log showed the settings backend still nil. Runtime
commit `da396a9ea6db779a618c027559eaaab3b888154a` adds a per-file
`/etc/gdm3/custom.conf` mapping and a private tmpfs at `/var/lib/gdm`; the
new snap is at
`build-artifacts/2026-11-25/gnome-runtime-gdm-tmpfs-0YYQi7Ns/output/gnome-desktop-runtime_0.1_amd64.snap`
(SHA-256 `c78e6766cd1052b1568b580caa8269fbfea61aa0a4a6056096a045854e2f7b85`).
It was copied to the VM at
`/var/tmp/gnome-desktop-runtime-gdm-tmpfs-a3dc446_amd64.snap` with matching
hash, not installed. Snapcraft's accepted layout syntax did not expose a
`mode` override; tmpfs uses its snapd default. Runtime writability as UID
gdm remains unverified.

`gdm-system-bus` is a system D-Bus **slot** scoped to the disabled `gdm` app.
The runtime does not declare a `gdm-system-bus` plug. GNOME Shell has the
app-scoped `gdm-session-control` plug and `desktop` rules that permit the
specific GDM methods needed for session registration, greeter setup and
reauthentication/screen locking. The standard D-Bus slot publishes the
service name; there is no `system:dbus` slot to connect to. Adding a regular
`dbus` plug would grant name-level AppArmor access rather than these
method-scoped permissions, so is not currently selected.

### Snapd rebase/build, 2026-11-24 (host, not VM)

`canonical/ubuntu-core-desktop-snapd`
`bboozzoo/desktop-login-experiment` is based on `upstream/master`
`4ceeceeb88e2e0153a234c5205d0d7c378bdc11d`; 11 experiment commits were
transplanted without replaying `desktop/26` history. One follow-up commit
`f05a8baffd18d4992e7a372bee5db282898db5fb` adapted the connected-session API
to current `naming.InstanceName` types and current test credential helpers.
The pre-rebase tip remains at
`bboozzoo/desktop-login-experiment-pre-master-20261124`
(`6a89c17878`). `go test ./daemon ./interfaces/builtin ./interfaces/policy
./interfaces/seccomp` and `go vet ./daemon ./interfaces/builtin` pass. A new
amd64 snapd 2.78 built from `f05a8baffd` is at
`build-artifacts/2026-11-24/snapd-core26-gdm-rebuild-20261124-6xUxH4nB/output2/snapd-core26-gdm-amd64.snap`
(SHA-256 `14b3e6888a8e76d1849520d0d606d642294072b275ca92fab9cda4a4d25634b9`).
The older x6 and `6a89c17878` artifacts are retained but stale. The new
snapd was used for the signed-model image build below; no boot has tested it.

### Credential transition and confinement

**Source-derived, not syscall-traced:** in GDM 50.0's ordinary Linux path,
the worker resolves the target account's UID, GID, home and shell. During
accreditation, `_change_user()` stores the target UID/GID and calls
`setgid()` and `initgroups()`, before `pam_setcred()`. The later
`pam_open_session()` path asserts effective UID 0. When starting the
session, the worker forks; the child calls `setuid(worker->uid)` before
executing the session command. The worker parent can retain root UID while
its child runs as the target user. Source:
[`daemon/gdm-session-worker.c`](https://github.com/GNOME/gdm/blob/7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e/daemon/gdm-session-worker.c),
particularly `_lookup_passwd_info()`, `_change_user()`, and the session
open/start paths (lines 1474–1706, 1985–2055 and 2237–2267).

**User-provided VM log, 2026-11-24 13:53:** snap GDM exited before settings
initialization with `Unable to read schemas file: Failed to open file
“/usr/share/gdm/gdm.schemas”: No such file or directory`. The packed runtime
snap contains `$SNAP/usr/share/gdm/gdm.schemas`, but its GDM app has no
layout mapping for the absolute host path `/usr/share/gdm/gdm.schemas`.
**Inference, strongly supported by source/layout comparison:** this missing
per-file layout explains the namespace-local lookup failure; no layout fix
or retry has yet been tested. The separate session snap's
`/usr/share/gdm/greeter` layout is for GNOME Shell and does not populate the
GDM app's namespace.

**User-provided VM log, 2026-11-25 06:51:** after the schema layout was
present, GDM advanced to `gdm_settings_get_value: assertion
'settings->backends != NULL' failed`. This is a missing settings backend,
not a dconf-session problem. In GDM 50.1 source (GNOME/gdm tag `50.1`, commit
`31ab23d8f0cbfb350a4ed4d8cfaab4716e38f963`),
`common/gdm-settings-desktop-backend.c::gdm_settings_desktop_backend_new()`
returns `NULL` unless its path is a regular file. `common/gdm-settings.c`
adds the backend only if it can construct one for `GDM_CUSTOM_CONF` or
`GDM_RUNTIME_CONF`. Ubuntu defaults these to `/etc/gdm3/custom.conf` and
`/run/gdm3/custom.conf`; the package stages `$SNAP/etc/gdm3/custom.conf`, but
without a layout GDM cannot see that file. Read-only SSH confirmed neither
config file is in the Base namespace, while the prior installed runtime did
not have the custom.conf layout. **Inference:** GDM therefore had neither
backend. The per-file custom.conf layout and `/var/lib/gdm` tmpfs are in the
new snap listed above but have not been installed, so the proposed fix is
unverified. The separate `Failed to find
the GDM group` warning is a Base NSS issue; the user/group snap is copied to
the same VM but also not installed.

**PAM success is not itself the Unix-user transition.** PAM performs
module-specific authentication, account, credential and session work;
GDM explicitly changes the Unix credentials in this path. PAM modules run
inside the caller's confinement, not outside it. Authentication success
cannot make an otherwise forbidden credential-changing syscall permitted.

**VM follow-up, 2026-11-20:** real/effective UID and GID agreed for each
listed process:

| Process | PID / parent PID | UID:GID | AppArmor label |
| --- | --- | --- | --- |
| `gdm3` | 18261 / 1 | 0:0 | Host `gdm` profile, enforcing |
| `gdm-session-worker` | 19947 / 18261 | 0:1000 | Host `gdm` profile, enforcing |
| `gdm-wayland-session` | 20057 / 19947 | 1000:1000 | Host `gdm` profile, enforcing |
| `gnome-session-init-worker` | 20112 / 20057 | 1000:1000 | `snap.ubuntu-desktop-session.ubuntu-desktop-session`, enforcing |

The first three processes reported `Seccomp: 0`, `Seccomp_filters: 0` and
`NoNewPrivs: 0`. The worker and Wayland helper had supplementary groups
`4 24 27 30 46 100 1000`. The host `gdm` profile explicitly permits
`capability setuid` and `capability setgid`, plus execution transitions for
the session wrapper and snap launcher. Sources: live process/service
inspection and `core-base-desktop:variants/desktop/static/etc/apparmor.d/gdm`
at the revision cited above.

This supports a transition to the target user **before entering the session
snap**, not a session snap changing itself from root into the login user.
The snapshot is consistent with the source sequence, but does not trace
its syscalls. Executing a binary stored in a runtime snap does not make
GDM a strictly confined snap daemon: here it is a host-managed process
under a host AppArmor profile, with no seccomp filter on the inspected
GDM process chain.

**The observed endpoint does not prove uninterrupted confinement.** The
same host profile uses `ix` for GDM, its worker and the Wayland helper, but
explicitly permits these unconfined exec transitions:

```apparmor
/usr/bin/core-desktop-session-wrapper.sh Ux,
/snap/snapd/*/usr/bin/snap Ux,
```

The current ordinary-login path therefore passes through an unconfined
setup wrapper before entering the session snap. The profile also uses
`Ux` for `dbus-daemon`, `gnome-keyring-daemon` and the runtime's
initial-setup `gnome-session` path. Its capabilities and inherited-exec
rules are useful evidence for a confined credential transition; copying
this profile would not implement an entirely confined login-manager snap.
Source: the same `etc/apparmor.d/gdm`; the wrapper path is detailed in
[research-session-startup.md](research-session-startup.md#greeter-to-the-logged-in-ubuntu-session).

The inspected snapd supports a small allowlist of `system-usernames`, not
arbitrary login accounts; its policy differs with declared usernames and
connected interfaces. This is not a blanket claim that snaps cannot change
UID. Changing UID does not itself change an AppArmor label or remove an
inherited seccomp filter. These are distinct from account registration; see
[the account research](research-base-integration.md#accounts-and-session-launch-authority).
A different execution model is discussed in the
[confined-leader proposal](proposal-login-manager.md#execution-model), not
verified by this snapshot.

### Session leader and the user service graph

**Observed:** GDM selects the runtime's Wayland `ubuntu.desktop` entry, whose
`Exec` calls `/usr/bin/gnome-session --session=ubuntu`. The base wrapper
enters `/snap/bin/ubuntu-desktop-session`; `run-session.sh` then execs the
session snap's own patched GNOME Session 50.0 leader. That leader prepares
its session environment and execs `gnome-session-init-worker` (the local
patch redirects the worker path into the session snap). The live init-worker
(PID 5110) is a child of `gdm-wayland-session`, **not** of user systemd.

**Source-derived startup, checked against the live target:** the worker
checks for an existing `graphical-session.target`, calls user systemd's
`ResetFailed`, then `StartUnit("gnome-session@ubuntu.target", "fail")`.
The VM's active target requires `org.gnome.Shell@ubuntu.service` and
`gnome-session-manager@ubuntu.service`. User systemd starts both through
snap entrypoints; the inspected Shell (PID 5653) and session-manager
service (PID 5597) are not children of the GDM-launched leader. The
session-manager service provides GNOME's D-Bus session-management process;
it is **not** the init-worker. Sources: [GNOME Session leader](https://github.com/GNOME/gnome-session/blob/9d3b90ab0de1a3b479f8628446ac3e5b08cd71c1/gnome-session/leader-systemd.c),
[session-manager entry point](https://github.com/GNOME/gnome-session/blob/9d3b90ab0de1a3b479f8628446ac3e5b08cd71c1/gnome-session/service-main.c),
`ubuntu-desktop-session-snap:snap/snapcraft.yaml:1511-1550`, its
`patches/gnome-session-environment-broker.patch:315-346`, and the VM's
`systemctl --user show gnome-session@ubuntu.target`.

**Source-derived lifetime, live FIFO verified:** after starting the target,
the init-worker remains in a main loop, holding
`$XDG_RUNTIME_DIR/gnome-session-leader-fifo` open. The user manager runs
`gnome-session-monitor.service` (`gnome-session-ctl --monitor`) and holds
the other FIFO end. Both live processes (PIDs 5110 and 5481) had FDs to
`/run/user/1000/snap.ubuntu-desktop-session/gnome-session-leader-fifo`.
On a termination signal, the leader requests
`gnome-session-shutdown.target` and notifies the monitor. The monitor
signals `STOPPING=1` to systemd; when it exits, the leader waits for
`graphical-session-pre.target` to become inactive before exiting. If the
leader disappears first, FIFO hangup also triggers monitor-side teardown.
GDM watches its session child and cleans up when it exits. Thus the
init-worker cannot simply start the target and exit without changing the
current login/lifecycle contract. This shutdown behavior was **not**
actively tested on the VM. Sources:
[leader-systemd.c](https://github.com/GNOME/gnome-session/blob/9d3b90ab0de1a3b479f8628446ac3e5b08cd71c1/gnome-session/leader-systemd.c)
and [gnome-session-ctl.c](https://github.com/GNOME/gnome-session/blob/9d3b90ab0de1a3b479f8628446ac3e5b08cd71c1/tools/gnome-session-ctl.c).

### VT and display-device handoff

**Source-derived sequence:** for a new `seat0` login, GDM's worker uses
`VT_OPENQRY` to allocate a VT, sets `XDG_VTNR` and `PAM_TTY` before
`pam_open_session()` registers the session with logind, then switches to
that VT with `VT_ACTIVATE`/`VT_WAITACTIVE` **before** launching the
session command. GDM's `NEW_VT` mode expects the session compositor to
use logind for display/input device access. Sources:
[GDM 50.0 session selection](https://github.com/GNOME/gdm/blob/7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e/daemon/gdm-session.c)
and [worker](https://github.com/GNOME/gdm/blob/7aa5c1a3d73b51b9ccf89c51d33bfa53cc57d52e/daemon/gdm-session-worker.c).

**Observed result:** the VM's user session is active on `seat0`, `tty2`,
`VTNr=2`; `/sys/class/tty/tty0/active` also says `tty2`. The greeter and
user have **separate** Shell/Mutter processes and separate user managers.
**Inference from that separation:** there is no GDM-to-user-Shell greeter
buffer transfer; the seat/display-device access changes, and the user's
compositor produces its own frames. Logind's
[session controller API](https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.login1.html)
provides `TakeControl`, `TakeDevice` and device pause/resume on session
switch. Mutter 50.0's
[`meta-launcher.c`](https://github.com/GNOME/mutter/blob/e25c42e63234a9e3480567ab46ecf20fcefdf938/src/backends/meta-launcher.c)
selects the graphical logind session and requests control;
[`meta-device-pool.c`](https://github.com/GNOME/mutter/blob/e25c42e63234a9e3480567ab46ecf20fcefdf938/src/backends/native/meta-device-pool.c)
requests device FDs.
The Shell app declares `login-session-control` and a Wayland-server slot;
the connected snapd interfaces grant relevant logind D-Bus and tty/DRM
policy (`ubuntu-desktop-session-snap:snap/snapcraft.yaml:353-391`,
`snapd-work-desktop:interfaces/builtin/{login_session_control,wayland}.go`).

**Boundary:** Shell runs under `user@1000.service`, outside the graphical
`session-2.scope`. Its inspected environment has `XDG_VTNR=2` but **no**
`XDG_SESSION_ID`; logind reports the user's `Display=2`. Mutter's tagged
source falls back to `sd_uid_get_display()` when it cannot obtain a
session from its environment or PID. This explains a possible route for
Shell to find session 2, **not** a traced call sequence in the VM. Neither
an actual VT switch nor device-FD acquisition was syscall-traced.

**Where runtime-owned login metadata becomes visible:**

| Kind | Runtime payload | Host-facing integration actually observed |
| --- | --- | --- |
| Wayland login entry | `usr/share/wayland-sessions/ubuntu.desktop`, whose `Exec` is `/usr/bin/gnome-session --session=ubuntu` | `/usr/share/wayland-sessions/ubuntu.desktop` is a base-owned symlink into the runtime snap. GDM can find it through the host path. |
| GNOME session description | `usr/share/gnome-session/sessions/ubuntu.session` | GNOME consumes this after launch; it is distinct from the Wayland login entry and the PAM service. |
| User service graph | `usr/lib/systemd/user/`, including `gnome-session-manager@.service` | The base-supplied pre-snap login wrapper links `$XDG_RUNTIME_DIR/systemd/user.control` to that directory, then reloads the **host user manager**. Base-provided drop-ins still change several unit commands to snap app entrypoints. |
| GDM PAM policy | No `gdm-*` files in this installed runtime revision: its `etc/pam.d` is empty | Regular files in the read-only `core26-desktop` root at `/etc/pam.d/gdm-*`; not currently read out of runtime content. |

The runtime ownership of session definitions and upstream units is real,
but **ownership is not registration**. The intended direction of putting
GDM PAM policy in the runtime must be distinguished from this VM's
installed payload. The `ubuntu.desktop` symlink and the `user.control`
link prove that two types of metadata are already consumed from the
runtime; they do not prove that GDM PAM policy is. Sources:
`core-base-desktop:variants/desktop/static/{etc/pam.d/gdm-password,
usr/share/wayland-sessions/ubuntu.desktop,
usr/bin/core-desktop-session-wrapper.sh,
usr/lib/systemd/user/gnome-session-manager@.service,
usr/lib/systemd/user/gnome-session-manager@ubuntu.service.d/core-override.conf}`;
VM `/snap/gnome-desktop-runtime/current/` and effective user-unit paths.

## Service identities and the SDDM comparison

**Observation/source:** the dedicated `gdm` account is the greeter identity,
not the identity of the privileged authentication worker. The VM's GDM
daemon and worker retained root UID. Account provisioning and authority to
launch a session as an authenticated user are separate requirements; neither
requires baking every identity into the boot-base squashfs. See the
[extrausers/account findings](research-base-integration.md#registering-service-identities).

**SDDM source:** `Greeter.cpp` selects user `sddm`; `HelperApp.cpp` asserts
root UID before authentication. On Linux, `UserSession::setupChildProcess()`
in `UserSession.cpp` sets the target GID, combines PAM-established and user
supplementary groups with `setgroups()`, then calls `setuid()` before the
session command executes. SDDM therefore has the same broad privileged
helper/greeter/target-user split. It launches the selected desktop's
bootstrap, not inherently GNOME's init-worker. Sources at the SDDM revision
above: [greeter](https://github.com/sddm/sddm/blob/63780fcd79f1dbf81a30eef48c28c699ab15aded/src/daemon/Greeter.cpp),
[helper](https://github.com/sddm/sddm/blob/63780fcd79f1dbf81a30eef48c28c699ab15aded/src/helper/HelperApp.cpp),
[user-session child](https://github.com/sddm/sddm/blob/63780fcd79f1dbf81a30eef48c28c699ab15aded/src/helper/UserSession.cpp).

**AppArmor comparison:** no SDDM profile was found in the four inspected
local source trees (base, image, session snap and desktop snapd). The image
repository's `build.sh:457-487` generates a host `sddm.service` with no
`AppArmorProfile=` setting; this is not a live KDE confinement observation.
The external [SDDM profile](https://github.com/roddhjav/apparmor.d/blob/fcf47c7111e3b4bd4c2c083ce603850415352dd2/apparmor.d/groups/kde/sddm)
grants setuid/setgid capabilities, lets `sddm-helper` inherit confinement,
and uses separate greeter/session profiles and confined shell subprofiles.
Some paths use `PUx`, permitting an unconfined fallback. This is a useful
policy reference, not a drop-in strict-snap policy or proof of a completely
confined SDDM login path.

## Existing snapd interface support and gaps

These are source findings from the 2026-11-20 strict-login-manager review,
using the Snapd revision and files cited in the evidence section above.
They are the **pre-experiment baseline**, not the permissions of the later
`login-manager` implementation. Read-only inspection of
`canonical/ubuntu-core-desktop-snapd`, branch
`bboozzoo/desktop-login-experiment`, commit
`6a89c1787820c551f4b4f2b30a67da1fa1c8f197`, finds an app-scoped
GDM password/greeter prototype with `setuid`, `setgid`, `setgroups`, PAM
module and logind socket grants and matched strict-GDM/GNOME Shell bus
rules. `canonical/gnome-desktop-runtime`, same branch, commit
`c04c78ab667f8c7344ea1b9d5fd217a18e8a8b00`, stages the PAM module
and helper layouts and declares a standard GDM system-bus slot. Focused
source tests and manifest expansion passed; no new snap was installed or
live PAM/seat/bus exchange verified by this inspection. The clean Base
still lacks a `gdm` greeter account and its state.

### Accounts and credential policy

**Existing support and gap:** Snapd has Core/extrausers-aware account creation,
but `system-usernames` is a small allowlist with restricted supported scopes.
Declaring `gdm` or `sddm` is not an existing arbitrary-account API. For declared
users, seccomp rules are generated for those identities and root; the inspected
root snippet permits `setgroups(0, ...)`, not arbitrary supplementary groups.
This generation path does not establish arbitrary supplementary-group setup
for a login worker. See Snapd `snap/system_usernames.go`,
`overlord/snapstate/check_snap.go`, `osutil/user.go` and
`interfaces/{apparmor,seccomp}/{backend,template}.go`.

### Logind and GDM IPC

**Existing support and gap:** `login-session-control` grants selected login1
calls but does not include `CreateSession` in its manager-method list. The
current `gdm` interface is a **client** interface whose rules expect the host
`gdm` label, not a new snap provider's label or bus registration. GDM's private
GDBusServer
is not a bus daemon that automatically enforces per-method AppArmor D-Bus
rules. Sources: Snapd `interfaces/builtin/{gdm,login_session_control}.go`;
Base `variants/desktop/static/etc/apparmor.d/gdm`; the
[GDM VT paths above](#vt-and-display-device-handoff).

### User-manager control

**Existing support and gap:** `systemd-user-control` has relevant rules, but
some are selected using specific app security tags such as
`snap.<instance>.ubuntu-desktop-session`. A new login-manager app cannot assume
it receives them unchanged. Neither this hard-coded selection nor the broad
`desktop-launch` grants define the proposed generic contract. Sources: Snapd
`interfaces/builtin/{systemd_user_control,desktop_launch}.go` and
[research-desktop-launch.md](research-desktop-launch.md#3-starttransientunit-is-not-restricted-to-tracking-scopes).

## Filesystem and packaging limits

The **older VM boot Base** supplies GDM PAM policies, its host service and
profile, the `gnome-session` wrapper and user-unit drop-ins; the new
upstream-based broker-only Base lacks those files. The image model names
`core26-desktop`. KDE's image integration copies display-manager PAM files
into root and factory `/etc/pam.d` (`ubuntu-core-desktop:build.sh:319-357`);
this is image-time integration, not runtime-snap registration. These ownership
boundaries are also inventoried in [research-base-integration.md](research-base-integration.md).

At the inspected Snapd revision, `/etc` layout destinations are allowed and
bind-file at `/etc/foo.conf` is tested (`snap/validate.go:1072-1128`,
`interfaces/mount/spec_test.go:166-185`). A snap layout affects that snap's
namespace, not the host user manager. This is source support for a mechanism,
not a tested GDM PAM layout. The inspected stock `core26` lacks
`pam_gnome_keyring.so`; the GNOME runtime experiment now stages and maps its
own module, but successful module loading, ABI compatibility and credentials
are not established by that source change.

## Related proposals

[The login-manager proposal](proposal-login-manager.md) covers a strict snap
retaining a confined session leader.
[Base integration](proposal-base-integration.md#login-provider-packaging-alternatives)
compares host-managed and snap-local PAM views. Account registration, policy
registration and authenticated session-launch authority remain distinct;
none is established merely by putting payload in a runtime snap.
The [IPC proposal](proposal-ipc.md) compares privileged-service transports
and describes a preferred, untested hybrid; the
[PAM helper proposal](proposal-pam-chkpwd-rpc.md) owns the helper-check use case.
The [full-stack PAM proposal](proposal-pam-stack-coredesktop.md) covers a separate
host-owned transaction and launch context, SSSD alternatives, policy drafts and
GDM integration options; it is not evidence of implemented support.
