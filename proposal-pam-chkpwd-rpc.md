# Brokered PAM password checks through helper-path drop-ins

## Status and scope

**Under discussion; not selected or implemented.** This proposal concerns
password and account-expiry checks by confined GDM and screen lockers. It does
not replace PAM or authorize session launch. The helper contracts and the
root-worker caveat are documented in
[login research](research-session-login.md#pam-password-helper-contracts-and-selection).
The [general IPC proposal](proposal-ipc.md) owns transport alternatives and
flow diagrams. Its hybrid approach is now preferred for exploration, but
neither this PAM binding nor its transport has been selected or tested.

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
    → mediated IPC → unconfined base service → privileged check
```

Bind-mount an **unprivileged** integration executable over each fixed helper
path in the consuming snap's mount namespace. The host's original helpers
remain outside that namespace; neither GDM nor the locker gets permission to
execute them or read shadow files. One drop-in implementation may serve both
paths if it identifies the requested database from its invoked path. The
service lives in the base, outside the requesting snap's confinement, and
performs the privileged check; a confined requester must reach it only
through a narrowly authorized interface connection.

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

**Authorization is at the service, not in the drop-in.** Limit callers to
connected, explicitly authorized GDM/locker apps; the service must verify the
requested account against the caller's role. A locker acting for a user must
not become an oracle for other accounts. A trusted root GDM worker may need
to check a selected login account; that broader authority must be deliberate,
not inferred from an arbitrary username supplied over IPC. Invoking a real
helper from a root service bypasses its ordinary same-UID check, so blindly
forwarding requests would grant too much authority. Keep greeter and ordinary
user-session apps out of the login-worker connection; only the intended
locker app may receive the narrower self-check capability.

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
status/stdout, and service failure. Test that an unauthorized app or locker
cannot check another account, and that no password appears in argv, IPC
message fields or logs. No such VM test or security boundary check was done
in this review.
