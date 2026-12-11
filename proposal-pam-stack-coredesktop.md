# Host-owned PAM stacks through pam_coredesktop

## Status, scope and relationships

**Under discussion; not selected or implemented.** This records the
2026-12-07 discussion of moving PAM execution out of a confined login manager.
`pam_coredesktop.so`, service names and protocol operations below are working
names. The configuration examples are design drafts, not installable login
support. No new VM inspection, PAM transaction, graphical login, logout or
security-boundary test accompanied this discussion.

The candidate is a thin PAM module inside the snap, a host-owned PAM worker
outside its confinement, and an explicit connection between that worker and
the actual session launch. The intended result is more than a remote password
check: preserve the supported host stack's authentication, account, credential,
session and cleanup behavior without exposing shadow files or sensitive
setuid helpers to the confined consumer.

This document owns the full-stack forwarding proposal, persistent transaction,
PAM policy drafts and host-PAM launch-context alternatives. Related documents:

- [Login research](research-session-login.md#host-pam-forwarding-and-session-state)
  owns the source findings, revisions and inspection limits supporting this
  discussion. The summaries below are source-derived, not working-demo results.
- [Helper-path forwarding](proposal-pam-chkpwd-rpc.md) remains a narrower
  alternative. Neither proposal supersedes the other by implementation or
  selection. The full-stack adapter avoids depending on `pam_extrausers`
  taking its helper path under confined root.
- [IPC](proposal-ipc.md) owns transport, app-scoped connection mediation and
  general privileged-service requirements. No transport is selected here.
- [Login-manager](proposal-login-manager.md) owns the earlier confined-PAM
  models and general login authority. Its model B trusts the login provider's
  PAM result; this alternative instead retains that result in the host and
  binds launch to it. The two contracts must not be silently combined.
- [Future homed integration](proposal-systemd-homed.md) records the requirement
  not to block a hypothetical Ubuntu adoption: backend-independent PAM, home
  activation visibility, lifetime and home-independent reauthentication.
  It is not a decision to adopt homed or a claim of tested compatibility.
- [Base integration](proposal-base-integration.md) owns packaging/composition;
  [session setup](proposal-session-setup.md) owns provider registration and
  environment publication for independently started user services.

The goal remains stock `core26`, with no desktop-specific additions to its
boot-base payload. An experimental base-shipped daemon is not a resolution of
production packaging. No OverlayFS, unconfined exec transition from GDM, or
arbitrary provider command/module execution is proposed.

## Alternatives before writing a new module

### SSSD for authentication and account checks

`pam_sss` plus SSSD's PAM proxy provider can run a selected host PAM target.
The relevant domain settings are `auth_provider = proxy`,
`access_provider = proxy`, `chpass_provider = proxy` and `proxy_pam_target`.
These are not a complete configuration: an identity provider and consistent
Core `files`/`extrausers` lookup are also required. The documented default
access provider is `permit`, not forwarded host account checks. The target
must not include `pam_sss` recursively.

In the inspected SSSD revision, the proxy starts/ends a PAM transaction per
request, uses a constrained password conversation, and returns success for
setcred/open-session/close-session without forwarding those operations to its
target stack. This is a limit of that backend, not a claim that SSSD's native
Kerberos or other providers lack richer authentication/credential handling.
See the [source findings](research-session-login.md#host-pam-forwarding-and-session-state).

SSSD remains a candidate for **host authentication with local session setup**.
Its `forward_pass` option can supply the password to a following local wallet
module, provided stack ordering does not skip that module. Socket mediation,
caller-account restrictions and confined wallet startup still need integration.
Its UID/domain trust controls are not the proposed snap-app login/self-unlock
roles, and its existing IPC is not the secret-FD transport in the IPC proposal.

Using `pam_sss` with a new Core daemon would require implementing SSSD's
protocol; it is not a configurable generic RPC client. A dedicated adapter is
worth exploring for a persistent full host stack, rather than reimplementing
SSSD's wire protocol solely to reuse its client module.

### Keep authentication remote but session setup local

This is the smaller alternative: forward authentication/account checks, keep
local wallet/session modules and GDM's fork/credential sequence. It does not
remove the session stack's privileges and packaging from the snap. It remains
an option if full host ownership costs more than the confinement benefit.

## Proposed architecture and authority

```text
CONFINED GDM SNAP                           UNCONFINED DOMAIN

GDM worker                                 host login service
  |                                          |
  libpam                                     dedicated worker for login T
  |                                          |-- one host pam_handle_t
  pam_coredesktop.so <-- authorized IPC ---->|-- approved host PAM stack
  |                                          |-- session state and cleanup
  |
  session child / lifetime proxy <---------->|-- launch and supervision
                                                   |
                                              launcher child
                                                   |
                                              normal snap entry
                                                   |
                                              confined session bootstrap
```

The host service starts independently, not as a child inheriting GDM's
seccomp filter, AppArmor label or mount namespace. A dedicated **process** per
login isolates blocking modules and process-wide changes such as groups,
limits and umask. A single multithreaded daemon must not run all PAM stacks in
one shared process context.

The host authorizes the caller, maps its app/role and requested PAM service to
an approved host policy, and resolves the target identity. Neither a mounted
policy file nor the client module is an authorization boundary: an authorized
app can implement the protocol itself. A claimed `PAM_SERVICE`, UID, session
ID or interface connection is not independent authority.

Requirements:

- Separate password-login, greeter, self-unlock and explicitly enabled
  autologin roles. A locker must not select another account or open a login.
- Keep the host policy directory, modules, worker binary and IPC endpoints
  host-controlled. Never accept arbitrary module paths, configuration trees,
  shell commands or `runAsUid` from the client.
- Bind transaction operations to authenticated app identity and a stable
  controller-process reference, not only a UID or a reusable numeric PID.
- Gate launch on host-held authentication/account/session state. Resolve the
  registered provider/app/revision under the desktop-session contract; a
  client's success boolean is insufficient.
- Bound conversations, transactions, FDs, secret reads and expensive checks.
  Fail closed on transport/authorization errors; no alternate local verifier.
- Validate seat/VT and PAM-item inputs. Do not import arbitrary client
  environment into a privileged worker or launch user-controlled code during
  pre-authentication. Clear unneeded secrets and privileged descriptors.

Moving PAM does not make GDM untrusted or prevent credential theft by its UI.
If GDM retains arbitrary UID/GID or launch powers, those remain deliberate
trust concessions. Removing unused permissions requires reviewing its actual
remaining code paths, not merely changing its PAM files.

## PAM adapter and conversation

All entry points use the same remote transaction:

| Module entry point | Host operation |
| --- | --- |
| `pam_sm_authenticate()` | `pam_authenticate()` |
| `pam_sm_acct_mgmt()` | `pam_acct_mgmt()` |
| `pam_sm_setcred()` | `pam_setcred()` with validated establish/refresh/reinitialize/delete flags |
| `pam_sm_open_session()` | `pam_open_session()` |
| `pam_sm_close_session()` | `pam_close_session()` |
| `pam_sm_chauthtok()` | Explicitly mapped password-change operation, below |

The host conversation callback relays prompts to the local module, which calls
GDM's existing conversation callback. Preserve echo-on/off styles, information
and error messages, batches, repeated exchanges, cancellation and PAM results
such as `PAM_NEW_AUTHTOK_REQD`. Extra GDM conversation extensions and optional
authentication methods need separate support decisions; do not silently flatten
all exchanges into a single password prompt.

Use the IPC proposal's secret-bearing channel, not passwords in argv, tracing
or ordinary message fields. Select one primary transport; a private socket or
mediated bus can carry a stateful protocol. FD support and AppArmor receive/use
rules must be tested, not inferred from protocol support alone.

Synchronize only supported PAM items/environment: resolved username, validated
seat/VT/display context and selected outputs needed by GDM/the bootstrap.
Host modules' private data stays on the host handle. Do not export
authentication tokens merely to make the client resemble the host stack.
The [snap-local keyring variant](#snap-local-gnome-keyring-hooks-with-host-core-pam)
adds a deliberate local password-token contract for a local consumer, not
arbitrary host-state export.

### Password-change phase mapping

The local module receives `PAM_PRELIM_CHECK` and `PAM_UPDATE_AUTHTOK` callbacks;
host `pam_chauthtok()` runs both phases itself. Forwarding both callbacks as
independent complete calls would be wrong.

For a local password stack containing **only this adapter**, the proposed
mapping is: check authorization/backend readiness during local preliminary
processing, then invoke the complete host `pam_chauthtok()` once during local
update and relay its conversations/results. The host still performs its own
preliminary checks before changing anything. This is not a transparent
phase-by-phase relay, and needs testing for expiry, cancellation and retries.
Adding other local password-changing modules would require another design.

## Persistent transaction and cleanup

Attach connection, opaque transaction identifier, owner-process identity and
lifecycle state to the local PAM handle with `pam_set_data()`. Every module
entry point retrieves that object; there is no global current login. Its
cleanup callback releases the remote transaction at `pam_end()`.

The host worker retains its real `pam_handle_t`, resolved identity, credential
and session-open state, controller association and eventual launch association.
PAM modules retain private data and cleanup callbacks there. Persistence means
one live transaction, not serialization to disk or keeping passwords for the
whole desktop session.

```text
pam_start()
  -> authentication and account checks
  -> required password change, if any
  -> target group context / pam_setcred()
  -> pam_open_session()
  -> authorized launch and desktop lifetime
  -> pam_close_session()
  -> pam_setcred(PAM_DELETE_CRED)
  -> pam_end()
worker exits
```

This is the successful path, not permission for a client to call operations in
any order. Track partial progress and unwind only what was established. Define
allowed authentication retries and identity changes; do not allow a client to
swap the authenticated account before launch.

### Forks, disconnects and failure

- A fork copies local module state and descriptors. A child destroying its
  copy must not close the parent's remote login. Track owner PID/process
  identity and PAM cleanup flags, including `PAM_DATA_SILENT`; do not rely on
  flags alone to prove ownership. Any ownership transfer must be explicit.
- Socket credentials describe the opener, not necessarily a later inheritor
  or FD recipient. Reauthorize new connections and define credential changes;
  the original connection does not magically become a user-session identity.
- Client loss before login cancels the conversation and unwinds the worker.
  After session opening it triggers the agreed stop/cleanup path.
- EOF alone is insufficient if another process holds a duplicate FD. Combine
  the lifetime protocol with stable controller-process monitoring.
- Worker death destroys the PAM handle. A supervisor can stop known resources,
  but cannot recreate arbitrary module callbacks or claim native PAM cleanup
  occurred. Initial recovery should fail closed rather than serialize/resume.
- Broker restart, disconnect/removal and provider refresh need explicit drain,
  interruption or worker-retention policy. Keep a worker's selected policy and
  module view coherent for its lifetime; a live replacement is not atomic
  across all PAM file opens.
- Do not blindly retry password changes, session opening or launch after a
  lost reply. Define duplicate-request handling and bounded fallback cleanup.

## What must persist, and what must be inherited

| State | Proposed owner / propagation |
| --- | --- |
| Host PAM handle, module-private data and cleanup callbacks | Host worker for the entire login; never copied as opaque structures to GDM. Optional snap-local hooks retain their own data on the separate local handle. |
| UID/GID and supplementary groups | Host resolves and establishes them for the launcher; ordinary identity changes are application duties, not automatically performed by `pam_setcred()`. |
| PAM-specific credentials | Established and cleaned up by supported modules; process/resource inheritance and accessibility need validation. |
| Umask, limits, audit identity and kernel session keyring | Established in the host launch context, inherited where appropriate and checked after snap entry. |
| PAM environment | Selected values propagated explicitly; sanitize client inputs and distinguish host paths from snap-visible paths. |
| Logind session and seat/VT | Actual registration and process association; setting `XDG_SESSION_ID` alone is insufficient. |
| Terminal and launch FDs | Explicit ownership and bounded handoff; close privileged/duplicate descriptors. |
| AppArmor, seccomp and snap namespace | Intentionally established afresh for the provider app, not inherited from GDM. |

A PAM transaction, logind session, POSIX session/process group and shared
`systemd --user` instance are different things. The user manager may already
exist because of SSH or linger. Its services are not all children of the
login worker and do not acquire that worker's context by inheritance.

### Wallets and credential establishment

In the inspected sources, GNOME Keyring can save the password during auth and
retrieve it at session opening; KWallet similarly saves a password and starts
its daemon with derived unlock material during session opening. Their setcred
functions are no-ops. This is auth-to-session state, not a reason to equate
`pam_setcred()` with wallet unlock.

When the wallet module runs in the host stack, the host handle preserves that
state. The [snap-local keyring variant](#snap-local-gnome-keyring-hooks-with-host-core-pam)
instead retains it on GDM's local PAM handle, without host keyring policy.
In either case, daemon availability, startup confinement, socket paths,
environment and access from the desktop still need integration. An approved
PAM module spawning a daemon unconfined must not silently substitute for the
intended confined desktop service. Losing automatic unlock does not destroy
stored wallets; later manual unlocking may still work.
Password-change synchronization is a separate check, and passwordless login
cannot be assumed to supply a wallet decryption secret.

`pam_setcred()` can establish module-specific credentials such as tickets or
extra group grants. It is distinct from GDM's ordinary UID/GID transition.
The Linux kernel session keyring established by `pam_keyinit` is also distinct
from GNOME Keyring or KWallet password stores.

## Launch-context alternatives

### Full host worker owns PAM and launch

**Recommended for exploration, not selected:** after successful session setup,
the same host worker forks the registered bootstrap launcher. The child
performs the agreed terminal/process setup, drops remaining privileges, closes
unneeded FDs and invokes the normal snap entrypoint. The parent retains PAM
state and watches the child. It must not run arbitrary snap content unconfined.

This is closest to native GDM's PAM-before-fork inheritance. Snap entry still
may alter cgroups, environment or other state; inheritance must be checked at
the final app, not merely before exec. In particular, verify service hardening
and `NoNewPrivileges` against the actual privileged launcher/helper paths.

### Reconstruct context for an independently started service

A host worker could open PAM while PID 1 or user systemd starts the bootstrap
elsewhere. UID, environment and some limits can be supplied explicitly, but
this does not transfer arbitrary PAM module state, keyring membership, audit
identity or terminal relationships. Adding `PAMName=` creates a separate PAM
transaction, not adoption of the interactive one.

This is an alternative for a deliberately limited supported stack, not native
PAM equivalence. Its transfer/reconstruction contract may cost more than
launching directly from the PAM worker. Starting a per-login worker through
systemd **before** it runs PAM and forks is different and remains compatible
with the preferred candidate.

### Retain local session setup

The earlier split alternative leaves process-affecting session modules and
launch in GDM, with remote authentication/account checks only. It reduces
host-launch work but does not meet the full host-PAM objective. It is not
rejected or superseded.

## Tying host launch to confined GDM

### A. Confined lifetime proxy

GDM continues to watch a real child, which represents the host-launched
bootstrap. The proxy sends stop requests and exits on actual completion, not
merely a successful launch reply. Distinguish process creation, desktop
readiness and session completion.

Bind it to the existing transaction through an authorized, preferably private
FD handoff. An environment transaction ID may identify the login but must not
be a bearer launch credential. GDM/helpers must preserve only the intended
FDs, and the host must validate association with the controller and registered
session. The adapter's private PAM data is not a public GDM launch API; a
companion IPC/integration hook is needed.

Normal completion:

```text
bootstrap exits -> host reports -> proxy exits -> GDM child watch
    -> forwarded PAM close -> credential deletion -> pam_end -> worker exits
```

GDM stop flows through the proxy to the real bootstrap. Proxy/controller loss
must trigger teardown without waiting forever for a missing close request.
The host retains the handle long enough for normal GDM cleanup, with bounded
fallback. Stop only the associated login/desktop resources, not unrelated
sessions or the shared user manager indiscriminately.

This preserves much of GDM's wait/signal model, but a changed desktop `Exec=`
is **not proven sufficient**. `gdm-wayland-session` performs registration, and
GDM resolves its caller's display session using process/UID information, not
just an environment ID. Options are adapting that registration path, moving
wrapper duties to the host-launched side, or providing a reviewed process
association. Multiple logins for one UID must not select the wrong display.

### B. Explicit brokered-session backend in GDM

Modify GDM's worker so start/stop/completion refer directly to a broker-owned
session object instead of a dummy child. `pam_coredesktop` can still forward
PAM operations; a companion host-session API handles launch.

This makes ownership, readiness and failure handling explicit and can remove
unused local credential/terminal operations. It costs a larger GDM patch:
audit child-PID/process-group assumptions, reauthentication, registration and
VT switching, and maintain the integration across versions. It is a candidate
long-term design, not a requirement for the first prototype.

### C. Host-managed GDM session worker

Keep the daemon and greeter confined, but have the host service independently
start a trusted GDM session worker. Reuse its native PAM-to-fork implementation
rather than reimplementing it; `pam_coredesktop` may then be unnecessary for
GDM itself.

Worker creation, private protocol, credentials, supervision and launch still
need adaptation. The protocol is GDM/version-specific, and the host must
approve the exact binary and policy: this is not permission for GDM to exec
arbitrary provider code unconfined. It is less reusable for SDDM but may avoid
more duplicated login code for a GDM-only implementation. Preserve it as an
alternative to the generic Core worker.

### VT and terminal ownership

Choose one owner per operation; avoid two competing login launchers:

| Operation | Candidate division |
| --- | --- |
| Display/seat selection | GDM, checked by the host. |
| VT allocation/reservation | GDM or host, not both. |
| PAM seat/VT metadata | Host worker from validated context. |
| Real session's controlling terminal/POSIX session | Host launcher child. |
| VT activation and return to greeter | Coordinated with GDM. |
| Terminal FD/resource release | Explicit lifetime owner. |

A bounded GDM patch could retain allocation/activation and hand validated
terminal context to the host. Its proxy child must not perform conflicting
controlling-terminal setup. A larger backend could move allocation/setup to
the host. Neither choice is selected or tested.

### Snap tracking and the independent user-service graph

The inspected snapd code can move a launched app into a snap-named transient
scope. Initial inheritance of the host worker's logind scope is therefore not
proof of the final app's association. Preserve snap refresh tracking, device
mediation, GDM/logind/compositor session lookup and cleanup together. Do not
solve one by bypassing tracking or blindly moving cgroups.

The existing experimental broker starts an unrelated system service with a
UID and small environment, without PAM/client descriptors. It is not already
this PAM-context launcher. Its detached-scope cleanup limitations remain.

GNOME's user-systemd services need not all become descendants of the host
worker. Keep the [session-setup phases](proposal-session-setup.md#proposed-separation)
for registered units, preparation and later environment publication. Define
which bootstrap/seat-owning processes require which session association;
shared user services do not inherit every login worker's state.

## Draft PAM filesystem views

**Password-login-only sketches.** They require the host worker, authorization,
conversation and launch contract above. They are not complete GDM startup or
proof of stock-base module availability.

### Confined snap view

Read-only prepared `/etc/pam.d/gdm-password`:

```pam
#%PAM-1.0

auth       requisite    pam_coredesktop.so
account    requisite    pam_coredesktop.so
password   requisite    pam_coredesktop.so
session    requisite    pam_coredesktop.so
```

The auth entry also supplies `pam_sm_setcred()`; there is no separate setcred
configuration type. No local verifier/session fallback or wallet module is
present in this full-host variant. The
[snap-local keyring variant](#snap-local-gnome-keyring-hooks-with-host-core-pam)
below extends this view without moving the core session stack back into GDM.

Read-only `/etc/pam.d/other`:

```pam
#%PAM-1.0

auth       requisite    pam_deny.so
account    requisite    pam_deny.so
password   requisite    pam_deny.so
session    requisite    pam_deny.so
```

Audit vendor-policy search paths: a discovered vendor service can prevent
fall-through to `other`. A directory mount is a snap-namespace view, generally
not an app-private one; inventory all affected consumers and includes. The
adapter must match the snap's PAM ABI and have its dependencies available.
Mount preparation does not authorize IPC or change the host's PAM directory.

`gdm-launch-environment` needs a separate host-authorized greeter identity and
session-class policy. Autologin, screen unlock, initial setup, fingerprint,
smartcard and non-GNOME flows need explicit contracts; do not alias them to
the password-login role. Missing support fails closed. A test PAM client can
exercise the first draft before claiming complete GDM boot support.

### Unconfined worker view

Prepare a host-controlled directory with the selected base's current common
policies and an approved service file. Either present it read-only at
`/etc/pam.d` in the host worker's private mount namespace, preserving required
base entries/includes, or use `pam_start_confdir()` with a private directory.
Neither requires replacing SSH/console policy globally. The backend view
must not include `pam_coredesktop` recursively.

Illustrative `/etc/pam.d/coredesktop-password` in that view, **with host-side
keyring hooks**. The [snap-local alternative](#snap-local-gnome-keyring-hooks-with-host-core-pam)
omits all three keyring entries here; do not combine both arrangements:

```pam
#%PAM-1.0

auth       requisite    pam_nologin.so
auth       substack     common-auth
auth       optional     pam_gnome_keyring.so

account    include      common-account

password   include      common-password
password   optional     pam_gnome_keyring.so use_authtok

session    required     pam_loginuid.so
session    optional     pam_keyinit.so force revoke
session    required     pam_limits.so
session    required     pam_env.so
session    optional     pam_umask.so
session    required     pam_unix.so
session    required     pam_systemd.so class=user type=wayland
session    optional     pam_gnome_keyring.so auto_start
```

Design choices and limits:

- Auth `substack` keeps successful short-circuiting inside common-auth from
  skipping the following wallet module. It also contains requisite failures,
  so the optional wallet auth hook can run after failed authentication; it
  must not start a session, and has no `auto_start` here. Test these effects.
- Password policy uses `include`: a requisite failure must stop before the
  wallet password-update hook, not continue after a failed primary change.
  Revalidate jumps/short-circuiting whenever the selected common policy changes.
- Reuse selected Core common authentication/account/password policy, including
  lockout/quality behavior, rather than implement password policy in the RPC
  service. Validate extrausers identity, expiry and password-change behavior.
- Explicit session entries avoid running `pam_systemd` twice through an
  additional common-session include. They are proposed policy, not a verbatim
  native stack. In particular, logind registration is required here rather
  than optional as in the inspected base common-session.
- The host controls session type/class and validates inputs that could override
  module options. Locale and other distribution/provider-specific policy need
  review before claiming native-stack parity.
- Wallet failure remains optional; successful login need not imply automatic
  unlock. For KDE substitute reviewed KWallet auth/session entries, not an
  assumed equivalent GNOME password-change hook.
- All modules, libraries, configuration and daemon executables must exist in
  the host worker view. Stock core26 does not gain desktop modules simply
  because a client snap mounts a forwarding policy.
- Rebuild policy composition for selected base/provider revisions and define
  refresh/rollback behavior. A one-time copy must not hide future base fixes.

### Snap-local GNOME Keyring hooks with host core PAM

**Possible integration method, discussed 2026-12-07; not selected or tested.**
Keep core authentication, account checks, credentials and session setup in the
host worker, but load `pam_gnome_keyring.so` only in confined GDM's mount
namespace. This differs from the authentication-only split: the host can still
own the core PAM session and real desktop launch context.

```text
confined GDM / local PAM handle                 host PAM handle
    |
    pam_coredesktop --------------------------> core authentication/account
    |                                           credentials/session setup
    pam_gnome_keyring
    |
    local password state -> permitted keyring daemon control
```

Both handles persist. The local module's saved password stays on the local
handle through auth/session callbacks; no opaque host PAM data is transferred.
Source and packaging evidence is recorded in
[login research](research-session-login.md#snap-local-keyring-packaging-and-token-access).

Illustrative replacement for the confined `/etc/pam.d/gdm-password`:

```pam
#%PAM-1.0

auth       requisite    pam_coredesktop.so forward_pass
auth       optional     pam_gnome_keyring.so

account    requisite    pam_coredesktop.so

password   requisite    pam_coredesktop.so

session    requisite    pam_coredesktop.so
session    optional     pam_gnome_keyring.so auto_start
```

`forward_pass` is a **proposed pam_coredesktop option**, not implemented support.
The host view omits its keyring auth/password/session entries. The local
`other` deny policy and separate greeter/unlock/autologin roles remain unchanged.
This is not a complete GDM configuration or a local fallback for host failure.

**Token and ordering contract:**

- Host authentication must succeed before the local keyring auth hook runs.
  For a supported password-login flow, the adapter deliberately makes the
  login password available as local `PAM_AUTHTOK`, with a consistent resolved
  username. Relaying conversation messages alone does not populate that item.
- The implementation must identify the actual login password, not treat the
  last echo-off answer as one: it could be an OTP or smartcard PIN. A defined
  client-side password path is a candidate. Host-token export needs separate
  integration because an ordinary host PAM application cannot read
  `PAM_AUTHTOK` through the module-only API. Passwordless login supplies no
  automatic decryption secret.
- Local `pam_gnome_keyring` can retain its own copy until session opening.
  Bound its lifetime and clear adapter copies after use; do not retain secrets
  for the whole desktop lifetime or log them.
- The host session hook completes first. Before the local keyring session
  hook, the adapter supplies only the validated user/runtime context needed
  in the snap namespace. Failure of a required host step prevents continuation.

**Environment and launch handoff:** agree the user's home, runtime directory,
control-socket location and namespace mappings. Verify the module's compiled-in
daemon path and dependencies; staging a binary does not map its absolute path.
Host and snap-private runtime paths must not be assumed interchangeable.

If local startup sets `GNOME_KEYRING_CONTROL` or another required PAM environment
value, the host launcher does not inherit it. Either use an agreed socket path
visible to the desktop or publish selected, validated outputs before desktop
launch through the session-setup handoff. Do not copy the entire local PAM or
snap environment into the privileged host worker.

**Daemon ownership alternatives:**

1. **Direct PAM startup**, as shown with `auto_start`. Shipping GDM, the module
   and daemon together simplifies visibility but does not grant permission.
   The daemon normally inherits GDM's app confinement on direct exec; declaring
   a separate keyring app, even in the same snap, does not select that profile.
   Review user-credential operations, storage, socket/D-Bus access, lifetime and
   refresh tracking, and the risk of a long-lived daemon retaining GDM's
   privileged app permissions.
2. **Independently started keyring app**, a candidate to investigate before
   widening GDM's daemon permissions. Arrange daemon readiness and permit the
   local PAM module to reach its control socket. Omit `auto_start` from the
   local session entry. Readiness must precede that hook, not depend on a
   bootstrap launched only after `pam_open_session()` returns. Missing-daemon
   behavior must be bounded; optional unlock failure can lead to a later prompt.

Co-packaging is neither required nor sufficient. A different snap may provide
an independently running daemon through a shared, mediated control socket;
the module itself must still be ABI-compatible and visible in GDM's namespace.
The inspected runtime stages GDM, the PAM module and keyring payload, while the
session snap already declares a keyring app with Secret Service/keyring D-Bus
slots. Choose one daemon owner instead of starting competing instances. Neither
existing packaging nor same-snap membership proves this startup/unlock path.

**Password changes remain a separate limitation.** The sketch intentionally
has no local `password ... pam_gnome_keyring.so use_authtok` hook. Adding it
requires extending the adapter's single-local-module phase mapping and making
the correct old/new tokens available only with the required success ordering.
Until then, an account password change may leave the wallet using its previous
password. Do not claim synchronization or expired-password parity.

Additional validation for this variant: confirm host policy has no keyring
hooks; verify local token availability/clearing and correct username; test
rejected authentication/account/session steps, missing daemon, wrong socket
mapping and passwordless flows; record the actual daemon UID/profile and D-Bus
owner; verify desktop access, environment publication, logout/refresh and no
duplicate daemon; test password changes before enabling a synchronization hook.

## Complexity and open decisions

| Work | Assessment |
| --- | --- |
| Basic PAM entry points and forwarding | Moderate; much smaller than the login subsystem. |
| Conversation, password phases and result semantics | Moderate; security-sensitive compatibility work. |
| One process/handle per transaction | Moderate; no arbitrary PAM-state serialization needed. |
| App roles, ownership, forks, disconnects and revocation | High. |
| Host launch context, terminal and GDM integration | High; principal architectural work. |
| Wallet daemon paths, environment and confinement | Medium-high. |
| Crash, logout, refresh and rollback correctness | High. |

The smallest full-host exploration is one worker owning PAM and launch plus a
confined lifetime proxy, accepting a bounded GDM patch where needed. Compare
it with a host-managed existing GDM worker before committing to duplicated
login logic. Neither is selected. An authentication-only SSSD experiment is
smaller but does not validate this full-session proposal.

Decisions still needed: supported authentication methods and PAM modules;
first GDM integration option; VT owner; process/cgroup association; precise
transaction-to-launch handoff; wallet service ownership; transport; provider
packaging on stock core26; greeter/autologin/unlock separation; and accepted
interruption/recovery policy. No generic arbitrary-module compatibility or
unchanged-GDM guarantee is made.

## Validation before selection

Active work requires separate approval. Suggested gates:

1. **Persistent PAM test client:** successful/rejected password, unknown user,
   lockout, account expiry, required password change, quality retries,
   cancellation and backend loss. Prove auth-to-session state persists and
   secrets are cleared without appearing in argv/logs/ordinary IPC fields.
2. **Authorization:** wrong app/account/service, self-unlock escalation,
   transaction swapping/reuse, malformed FDs, identity changes, duplicate
   operations and missing connection. No launch after failed required steps.
3. **Harmless confined bootstrap:** launch from the host worker and record
   real/effective/saved IDs, groups, limits, umask, audit identity, kernel
   keyring, environment, terminal/process-group state, cgroup and logind
   association, AppArmor, seccomp and namespace at the final app.
4. **Two-way lifetime:** normal exit, GDM stop, proxy loss, controller fork,
   duplicate FDs, worker/broker crash and lost completion. Verify PAM close/
   credential deletion when possible; identify residual resources after hard
   failure instead of claiming callbacks survived it.
5. **GDM integration:** registration, readiness, VT activation/return, correct
   display for concurrent users and multiple logins for one UID, pre-existing
   SSH/linger manager, greeter separation and no unintended local fallback.
6. **Real desktop and wallets:** compositor seat/device control, independent
   user-service setup, GNOME/KDE separately, automatic unlock and password
   synchronization where supported, socket/environment visibility and exact
   daemon confinement. Passwordless flows require their own unlock assessment.
7. **Lifecycle/packaging:** stock-base dependencies, policy/module ABI and
   revision coherence, provider stop/disconnect/refresh/rollback, snap tracking
   and device policy, bounded cleanup without killing unrelated sessions,
   retained console/SSH recovery.

Record repository revisions and, for any later VM test, host, snapd version,
date, active operations and unverified paths. A passing password RPC test is
not evidence of a working full host PAM session.
