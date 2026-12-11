# Future systemd-homed integration

## Status and scope

**Forward-compatibility requirement agreed on 2026-12-07; homed adoption is
hypothetical, not selected or implemented.** If Ubuntu adopts systemd-homed
for user home management, the Core Desktop login design must provide a clear
integration path rather than block it. This is not a request to introduce
homed now or make it a prerequisite for the first login prototype.

This note assumes the candidate [host-owned PAM stack](proposal-pam-stack-coredesktop.md),
which remains under discussion. The [login research](research-session-login.md#host-pam-forwarding-and-session-state)
owns the existing source findings and their revision/inspection limits.
No new VM inspection, PAM transaction or homed login was performed for this
note. Compatibility below is a design assessment, not a working-demo result.

## Integration path

The intended path is host policy and account infrastructure integration,
without a homed-specific protocol in the confined login manager:

```text
confined login manager
    | PAM operations and conversation
    v
persistent unconfined PAM worker
    |-- pam_systemd_home --> host systemd-homed --> user home
    |-- pam_systemd      --> host logind
    `-- authorized launch --> confined desktop session
```

The upstream [pam_systemd_home manual](https://www.freedesktop.org/software/systemd/man/latest/pam_systemd_home.html)
documents authentication, account checks, password changes and session/home
activation management for homed users. The [homed manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-homed.service.html)
describes its managed homes and user records; [nss-systemd](https://www.freedesktop.org/software/systemd/man/latest/nss-systemd.html)
provides identity lookup, not home activation. These are mutable upstream
manuals consulted on 2026-12-07, not a match to an installed Ubuntu build.

**Design assessment:** the proposed persistent host PAM handle is a suitable
place for this module's private state and resource references. Ubuntu could
compose a homed-aware host policy while the client continues forwarding PAM
operations. The proposal's current Unix/extrausers-oriented policy draft is
not that policy, and adding a module does not migrate existing accounts.

## Constraints on the login design

- **Backend-independent PAM contract:** do not require shadow/extrausers
  records or reduce authentication to one password check. Preserve interactive
  conversations, account results and password-change semantics. Keep host
  module state on one live handle through session close and `pam_end()`.
- **Prepare the home before launch:** gate desktop startup on successful host
  session preparation. Ensure the activated home is visible after snap entry,
  including when a snap mount namespace already exists. Host activation alone
  is not proof of confined visibility.
- **Own the full lifetime:** retain the login's home reference while needed,
  then release it through PAM teardown. Account for concurrent logins,
  independently managed user services and worker/controller failure; do not
  unmount a home just because one bootstrap exited or kill unrelated sessions.
- **Propagate reviewed outputs:** support resolved identity and required PAM
  environment outputs without freezing the contract to today's backend.
  Continue validating inputs and binding launch to host-held login state;
  backend flexibility must not grant arbitrary host operations to the client.
- **Leave a home-independent reauthentication path:** if Ubuntu later enables
  homed's suspend-time home locking, the authentication components needed to
  unlock it must operate without accessing that home. The module manual
  explicitly requires this for suspend reauthentication; screen locking alone
  is not evidence of support. This need not be implemented in the first prototype.

## Dependencies and validation

Host packaging of homed, PAM/NSS modules, writable storage and service access
remains an Ubuntu/base integration decision, subject to the
[stock-core26 goal](proposal-base-integration.md). Account provisioning,
greeter discovery, UID/group resolution and coexistence or migration policy
also need integration. None is supplied merely by the PAM adapter.

Before claiming compatibility, validate a homed-managed user's interactive
login, account/password-change flows, home visibility in fresh and reused snap
namespaces, and logout with concurrent sessions and independent user services.
Exercise cancellation and worker loss to establish actual cleanup behavior.
If suspend-time home locking is selected, test unlock without access to the
home. Reuse the [host-PAM validation gates](proposal-pam-stack-coredesktop.md#validation-before-selection)
for authorization, launch association, wallets and recovery.

The architecture should be checked against these constraints before selection;
end-to-end homed testing can follow when the backend is available. No
homed-specific RPC, immediate account migration or generic arbitrary-module
compatibility guarantee is proposed.
