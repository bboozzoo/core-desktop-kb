# AccountsService and the core26 base: payload sizing and helper backend

## Scope and question

The desktop login stack needs `org.freedesktop.Accounts` (accounts-daemon).
Because of its specific nature it is a candidate for inclusion in the
`core26` boot base, so this note answers two sizing questions before any
decision: how large accountsservice is including its dependencies, and how
much a core26 base snap would grow by carrying it. A second question is
whether the perl-based `adduser` helper (the daemon's CreateUser backend) can
be swapped for shadow's `useradd` & friends, which the base already ships.

Nothing here is a decision; base composition contracts are owned by
[proposal-base-integration.md](proposal-base-integration.md).

## Evidence and limits

Inspection was read-only (2026-11-25, host Arch Linux): `apt-get` closures
and `dpkg-deb -x` extractions inside a throwaway `ubuntu:26.04` (resolute)
container, `unsquashfs -ll` listings, the built base snap's chisel
`manifest.wall`, and `mksquashfs` of extracted payloads. No image was built
or booted; compressed-snap growth figures are a standalone squashfs of the
delta, not a repacked base snap.

| Key | What | Evidence pointed at |
| --- | --- | --- |
| Base | `core-base-desktop` @ `2714eaa3b3e6c723ea24ddc208000fd65d428929` (broker-only `core26` desktop build) | `snapcraft.yaml` slices; built snap `core26_20261124+desktop_amd64.snap`, 66,383,872 B, SHA-256 `aea8c2aa130c734b4a5530c47303c1a275379a9372e0040e763c01eb0576f733` (`build-artifacts/2026-11-24/core26-broker-rebuild-20261124-Rm3xujPa/`) |
| Snap | `accountsservice-snap` @ `c791afc` (core26 base switch) | built snap `accountsservice_23.13.9-8ubuntu5.2_amd64.snap`, 2,441,216 B, SHA-256 `7f0b5976…` (`build-artifacts/2026-11-25/accountsservice-core26-654CDewj/`) |
| Archive | Ubuntu resolute (26.04), `resolute-updates` | `accountsservice 23.13.9-8ubuntu5.2`, `shadow 4.17.4` source, `chisel-ubuntu-core` `26.04` branch slice index |
| Fat-base historical | `core26-desktop_20261108+desktop.snap`, 84,635,648 B (`../desktop-login-snap-inputs/`) | listing only |

Not verified: a repacked base snap with the payload, any boot test, or the
behavioral equivalence of the `useradd` backend (inference section).

## Sizing: accountsservice and its dependency closure

`accountsservice 23.13.9-8ubuntu5.2` Depends: `default-dbus-system-bus |
dbus-system-bus`, `libaccountsservice0 (= same version)`, `libc6`,
`libglib2.0-0t64 (>= 2.83.0)`, `libpolkit-gobject-1-0 (>= 0.99)`; transitives
add `libdbus-1-3`, `libsystemd0`, `libapparmor1`, `libffi8`, `libexpat1`,
`libatomic1`, `libpcre2-8-0`.

### Packages new to the base (measured, amd64)

| package | .deb | extracted | files | contents |
| --- | ---: | ---: | ---: | --- |
| accountsservice | 72,650 B | 343,764 B | 22 | `usr/libexec/accounts-daemon`, unit, user-templates, dbus conf/services/interfaces, polkit action, language-tools |
| libaccountsservice0 | 62,844 B | 225,806 B | 3 | client library (pulled by the Depends above) |
| adduser | 194,420 B | 348,586 B | 59 | `usr/sbin/adduser` (perl) + `Debian::Adduser*` |
| perl-base | 1,850,590 B | 7,730,677 B | 623 | `usr/bin/perl` + interpreter modules |
| **total** | **2,180,504 B** | **8,648,833 B** | | |

### Already in the base rootfs (zero growth)

Verified by soname (or chisel slice) in the built `core26` snap: `libc6`,
`libglib2.0-0t64` (`libglib-2.0.so.0.8800.0`), `libpolkit-gobject-1-0`,
`libdbus-1-3` (`libdbus-1.so.3.38.3`), `libsystemd0`, `libapparmor1`,
`libffi8`, `libexpat1`, `libatomic1`, `libpcre2-8-0`, `dbus` (slice
`dbus_services`), `libnss-extrausers` (with `pam_extrausers`), and the whole
shadow toolchain (`passwd_bins` slice): `useradd`, `usermod`, `userdel`,
`groupadd`, `groupdel`, `groupmod`, `chage`, `passwd`, `chpasswd`.

### Net base-snap growth

- Current base rootfs: 215,673,153 B (~205.7 MiB); snap 66,383,872 B (63.3 MiB).
- Full chain (whole debs staged): rootfs **+8,648,833 B (+4.0%)**; standalone
  squashfs of the delta **2,834,432 B (2.70 MiB, +4.3% of the snap)**. In-snap
  growth may differ slightly (the base is one squashfs; perl-base text
  compresses well).
- Daemon-only minimum (accountsservice + libaccountsservice0): extracted
  569,570 B (0.54 MiB), squashfs 159,744 B (~0.15 MiB) — but see the helper
  requirement below.

Corroboration: the separate provider snap (2.44 MiB, staging
accountsservice + libnss-extrausers + adduser + perl-base) and the chisel
slice index: no `accountsservice`/`adduser` slices exist on chisel's `26.04`
branch (`perl-base.yaml` does), so a base integration is not slice-aligned
today; it would mean new slices or a `stage-packages` part.

## Why perl-base is in the closure

The daemon itself is a C binary (`usr/libexec/accounts-daemon`, ELF, GLib).
It execs compiled-in absolute helper paths; its strings include
`/usr/sbin/adduser`, `/usr/sbin/chpasswd`, `/usr/sbin/usermod`,
`/usr/sbin/userdel`, `/usr/bin/chage`, `/usr/bin/passwd`. `/usr/sbin/adduser`
is `#! /usr/bin/perl -T` and needs `Getopt::Long`, `utf8` and the
`Debian::Adduser{Common,Logging,Retvalues}` modules (those ship in the adduser
deb; everything else comes from perl-base). `chpasswd`/`usermod` are C and
already in the base. So perl-base (7.7 MiB of the 8.6 MiB delta) exists
solely to run that one perl script, whose argv the daemon fixes at build time:
`adduser --quiet --disabled-password --gecos <fullname> <username>`.

## Helper backend: `useradd` & friends instead of perl `adduser`

Observation, source: upstream (freedesktop) accountsservice creates users with
`/usr/sbin/useradd -m -c <realname> [-G <admin_groups>] -- <username>`; the
Ubuntu archive build replaces that with the adduser call above via the Debian
packaging patch
`debian/patches/debian/Create-and-manage-groups-like-on-a-debian-system.patch`
(`src/daemon.c`), and adds group membership through `usermod`. That single
Debian patch is the only reason the closure contains adduser + perl-base.
`userdel` (DeleteUser) is upstream behaviour, not patch-added.

The base already ships every shadow binary the daemon could exec (see the
zero-growth list), all C, from `passwd_bins` (shadow 4.17.4).

### extrausers support is Ubuntu-patched, per tool

The `--extrausers` machinery is **not** upstream shadow, which contains no
"extrausers" at all (verified against the pristine pre-patch sources), and
**not** Debian's; it is the Canonical-authored Ubuntu patch series
`1010_extrausers.patch` (also adds the `try_extrausers` auto-switch in
`usermod.c`/`passwd.c`: when `/var/lib/extrausers/passwd` exists the tools
switch dbname), `1011_extrausers_toggle.patch`, `1013_extrausers_deluser.patch`,
`1014_extrausers_delgroup.patch`, `1016_extrausers_gpasswd.patch`. Per tool:

| tool | extrausers behaviour (resolute shadow 4.17.4) |
| --- | --- |
| usermod, passwd | automatic fallback to `/var/lib/extrausers/*` |
| useradd, userdel, groupadd/del, gpasswd | `--extrausers` flag |
| chpasswd | none — needs the 1017-patched rebuild the accountsservice-snap fork already builds (C, per-arch) |

### The core26 base already wires extrausers (verified, `core-base-desktop` `f6e143e3`)

Read-only inspection of the repo and the built `core26_20261126+desktop` snap
confirms the base carries the extrausers user database, NSS and PAM wiring:

- Slices `libpam-modules-bin_extrausers` and `libnss-extrausers_libs`
  (`snapcraft.yaml` lines 178/187) pull `pam_extrausers.so`,
  `pam_extrausers_chkpwd/_update` and `libnss_extrausers.so.2`.
- `hooks/013-setup-extrausers.chroot` creates
  `/var/lib/extrausers/{passwd,shadow,group,gshadow}` (640 `root:shadow`),
  rewrites nsswitch to `passwd/group/shadow: files systemd extrausers`, and
  verifies `pam_extrausers.so` in `/etc/pam.d/common-{auth,password}`;
  `hooks/010-fixup-permissions.chroot` chowns `pam_extrausers_chkpwd`
  `root:shadow` 2755; `hooks-build/100-factory-files.build` factory-seeds
  `/var/lib/extrausers` into the writable overlay.
- The built snap shows the PAM lines live in `/etc/pam.d/common-auth` /
  `common-password`, and `useradd`/`userdel` respond to `--extrausers`.
- `chpasswd` is **not** extrausers-aware in the current base: it is the plain
  `passwd_bins` slice cut. Confirmed live on the core26 VM (2026-11-26):
  `echo '<user>:<crypt>' | sudo chpasswd -e` fails with `cannot lock
  /etc/passwd; try again later`, while `passwd` (which has the `try_extrausers`
  auto-switch) works. The accountsservice-snap comments claiming the base
  "bakes the 1017 extrausers-fallback build" describe the old
  fat/desktop-variant lineage (`variants/desktop/static/usr/sbin/chpasswd`)
  and are stale for this base — the 1017 build lives in accountsservice-snap
  as `chpasswd.real` (amd64, md5 `91b60d39…`) / `chpasswd.real-arm64` (md5
  `c459c705…`), built from ucd-ppa resolute shadow 4.17.4 + the patch series
  + 1017 and verified under qemu-user. A base-shipped daemon's `SetPassword`
  (`chpasswd -e`) therefore requires that 1017 build in place of the
  `passwd_bins` chpasswd.

### Perl-free delta (measured)

Switching CreateUser back to upstream `useradd` removes adduser + perl-base
from the payload: rootfs delta **+569,570 B (0.54 MiB)**, compressed ~0.15 MiB
instead of +8.25 MiB / 2.70 MiB.

### Inference — a switch needs a build, not a config (untested)

- The helper paths are compiled into the daemon, so "using useradd" means
  building the daemon without the Debian patch (or with a compensating patch),
  i.e. the resolute archive deb is not usable as-is for the slim path.
- `useradd` has no auto-extrausers fallback (flag only), so the daemon's
  CreateUser/DeleteUser call sites would need `--extrausers` appended; this
  is a small C-level patch like the one the fork already maintains for
  chpasswd. `usermod`/`passwd` already switch automatically.
- Behavioural deltas versus adduser to validate: gecos via `-c`, home+skel
  via `-m`, admin groups via `-G` at creation, locked-password semantics of
  "no `-p`" vs `--disabled-password`, and error paths. `chage` showed no
  extrausers support in the archive — password-expiry operations on
  extrausers accounts are an open check.

## Open questions

- Sizes for arm64 (payload ratio may differ; the snap already builds per-arch).
- Whether a repacked base with the full chain (or the slim chain) boots and
  serves `org.freedesktop.Accounts` from the boot base, with the 1017
  chpasswd and the extrausers seeding in place.
- State: `/var/lib/AccountsService` must be writable; base squashfs is
  read-only, so the fat base's factory/writable seeding approach is the
  precedent to confirm (size-neutral).

## Related documents

- [proposal-accounts-compat.md](proposal-accounts-compat.md) — proposed use of
  the archive daemon with unit-private extrausers helpers.
- [proposal-base-integration.md](proposal-base-integration.md) — where in the
  base composition such payload would land, and its contracts.
- [research-session-login.md](research-session-login.md) — `org.freedesktop.Accounts`
  absence during GDM startup on the VM (`ServiceUnknown`), the original
  driver for providing the daemon.
