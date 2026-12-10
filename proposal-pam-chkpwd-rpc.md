# Brokered PAM password checks through helper-path drop-ins

## Status and scope

**Under discussion; not selected or implemented.** This proposal concerns
password and account-expiry checks by confined GDM and screen lockers. It does
not replace PAM or authorize session launch. The helper contracts and the
root-worker caveat are documented in
[login research](research-session-login.md#pam-password-helper-contracts-and-selection).
The [general IPC proposal](proposal-ipc.md) owns transport alternatives,
flow diagrams and the [execution-context model](proposal-ipc.md#execution-contexts).
Its hybrid approach is preferred for exploration, but neither this PAM binding,
its transport nor the target-account worker discussed below has been selected
or tested.

The [full-stack PAM proposal](proposal-pam-stack-coredesktop.md) records the
2026-12-07 alternative: a dedicated forwarding module and a persistent host
PAM worker, with explicit session-launch integration. It avoids relying on the
helper fallback but adds session ownership and lifecycle work. This narrower
helper-check design remains an alternative, not a superseded implementation.
[GNOME Shell unlock](research-session-login.md#gnome-shell-lockunlock-and-pam-write-boundaries)
is a separate GDM reauthentication transaction, not a fresh PAM session;
GNOME Shell does not directly invoke these PAM helpers.

The 2026-12-04 review was read-only. Source references: `linux-pam/linux-pam`,
tag `v1.7.4`, `a9eba8dc365abcf52e747240a67c280cf7050bfd`,
`modules/pam_unix/{pam_unix_auth.c,support.c,pam_unix_acct.c,unix_chkpwd.c,passverify.c}`;
Ubuntu `pam`, branch `ubuntu/resolute`,
`b4638e8184dcdb6f868756d0b1cde03e38bb3609`,
[`debian/patches/extrausers.patch`](https://git.launchpad.net/ubuntu/+source/pam/plain/debian/patches/extrausers.patch?id=b4638e8184dcdb6f868756d0b1cde03e38bb3609);
local `canonical/core-base-desktop`, branch
`bboozzoo/desktop-login-experiment`, `83652232e72d49d6722bf5a16a8dfdf42c22f84f`,
`static/etc/pam.d/{common-auth,common-account}` and
`hooks/010-fixup-permissions.chroot`. Upstream PAM source was not matched to
the installed base binaries. Strings from the separately inspected local
extracted base payload (`../build-artifacts/tmp-inspect/base26-new/`, exact
package build not established) show the two `/usr/sbin/*chkpwd` paths, not
their execution in a confined login.

## Proposed path

```text
confined GDM / locker → PAM → pam_unix.so or pam_extrausers.so
    → /usr/sbin/{unix_chkpwd,pam_extrausers_chkpwd}  [snap namespace: drop-in]
    → mediated IPC → unconfined base service → authorized worker → check
```

Bind-mount an **unprivileged** integration executable over each fixed helper
path in the consuming snap's mount namespace. The host's original helpers
remain outside that namespace; neither GDM nor the locker gets permission to
execute them or read shadow files. One drop-in implementation may serve both
paths if it identifies the requested database from its invoked path. The
service lives in the base for this experiment, outside the requesting snap's
confinement, and arranges the check in an explicitly chosen execution context;
a confined requester must reach it only through a narrowly authorized
interface connection.

The drop-in must preserve the helper-facing protocol: exactly a username and
`nullok`/`nonull` or `chkexpiry` as arguments; a NUL-terminated password on
stdin for authentication (including an empty-token check); PAM-compatible
exit statuses; and, for expiry, decimal days remaining plus newline on
stdout. The two implementations are similar, **not identical** in limits and
error handling. An IPC request should identify the operation and database
without exposing the password in argv or logs. D-Bus with a passed pipe FD
for the password is one candidate; a private socket is another. FD passing
and mediation have not been tested for these consumers. Transport loss must
fail closed, not turn into a successful PAM check.

**Scope limit:** ordinary checks need no writable shadow access in the
confined caller, but this drop-in does not handle all writes in the PAM stack.
When lockout policy is enabled, `pam_faillock` records/clears failure tallies
separately. GDM's reauthentication path can call `pam_chauthtok()` when an
account check requires a password change; login can do the same. The Base's
`common-password` supports both Unix and extrausers password updates, which
need their own privileged writer and cannot be forwarded through
`unix_chkpwd`/`pam_extrausers_chkpwd`. Reauthentication omits
`pam_open_session()`, not authentication, account or conditional password
change. These are dependencies for a complete login/unlock design, not new
capabilities of this helper-check proposal; see the
[full-stack alternative](proposal-pam-stack-coredesktop.md) and
[research findings](research-session-login.md#gnome-shell-lockunlock-and-pam-write-boundaries).

**Authorization is at the service, not in the drop-in.** Limit callers to
connected, explicitly authorized GDM/locker apps; the service must verify the
requested account against the caller's role. A locker acting for a user must
not become an oracle for other accounts. A trusted root GDM worker may need
to check a selected login account; that broader authority must be deliberate,
not inferred from an arbitrary username supplied over IPC. Invoking a real
helper with real UID 0 bypasses its ordinary same-UID check, so blindly
forwarding requests would grant too much authority. Keep greeter and ordinary
user-session apps out of the login-worker connection; only the intended
locker app may receive the narrower self-check capability.

### Pre-login execution context

**Proposed candidate, 2026-12-07; not verified:** after authorizing the caller
and account, the host service could start a short-lived worker with the target
account's credentials and invoke the real host helper there. For a non-root
target, using that account's real UID could preserve the helper's normal
same-account restriction. It does not authorize the original caller to select
that account; the service must establish that separately. A narrowly privileged
host check with explicit account policy remains an alternative.

This worker would not require an existing user manager, user bus or graphical
session. It must not open a PAM session, start user-controlled services or load
user configuration, and it must work without access to the user's home. A
successful helper result is only one result within GDM's PAM stack, not session
creation or launch authorization. The host must protect the worker and its
result path from target-user interference; an ordinary user-managed verifier
is not a trusted authentication authority.

Dropping to the account UID alone may remove the authority needed to read
shadow. The helper's actual packaged setuid/setgid mechanism, mount flags and
AppArmor transition must be verified. Inherited `NoNewPrivileges` prevents
setuid/setgid elevation at exec and cannot be unset by the child. In particular,
the existing base `desktop-session-lookup.service` at the source revision above
sets `NoNewPrivileges=true`: its hardening cannot be copied blindly into this
worker path. See the IPC proposal's
[platform references](proposal-ipc.md#source-basis-and-inspection-limits).
Do not resolve that conflict by widening the confined consumer's privileges.

Before choosing this candidate, measure real/effective/saved IDs, groups and
confinement before and after helper exec; verify database access and result
integrity. Test pre-login operation with user services absent, inherited
`NoNewPrivileges`, incorrect target accounts and same-UID process interference.
Both Unix and extrausers helpers need their own checks. No such execution test
was performed in this follow-up.

### Prerequisite: does PAM reach the helper?

A mount drop-in only intercepts an `execve()` that actually occurs. Ubuntu's
`pam_extrausers` first tries to read the extrausers shadow record directly.
In the inspected source, if that fails while the module has effective UID 0,
it can return `PAM_AUTHINFO_UNAVAIL` **without invoking** its helper. `pam_unix`
also attempts direct shadow lookup where configured, although its fallback
logic differs. Confinement alone must not be assumed to force the helper path.
Any design that changes module behavior to make the fallback reliable needs
separate review; no direct access to either shadow database is proposed here.

### Alternatives and validation

The earlier D-Bus-first preference is superseded by the
[hybrid IPC discussion](proposal-ipc.md): dedicated Varlink sockets alongside
a private policy-mediated bus, with one primary transport per capability.
This changes the exploration preference, not the implementation status.

- **Separate Varlink sockets:** candidate first PAM binding, separating
  self-account checks from login-worker authority. Requires precise peer
  identity, role/account checks and verified password-FD support.
- **D-Bus with FD passing:** retained alternative for method-level mediation;
  verify the bus, receiving service and AppArmor policy permit passing the
  input FD without exposing the secret as a message argument. The dedicated
  private bus is preferred for the general IPC domain; the existing system
  bus remains an alternative. Neither PAM transport is selected.
- **Direct execution of the host helper from the consumer:** rejected; it
  widens a sensitive privileged execution permission to a confined requester.

Before selection, trace both PAM modules under the actual confined root GDM
worker and each intended locker: verify helper invocation (or lack of it),
namespace-visible paths and confinement transitions. Check valid/invalid and
empty passwords, unknown users, both databases, `nullok`/`nonull`, expiry
status/stdout, lockout tally behavior and service failure. Establish what
happens on an expired password requiring `pam_chauthtok()`; a check-only
adapter must not be mistaken for a password-update implementation. Test
that an unauthorized app or locker cannot check another account, and that
no password appears in argv, IPC
message fields or logs. No such VM test or security boundary check was done
in this review.
