# IPC bindings for privileged Core Desktop operations

## Status and scope

**Under discussion; hybrid approach preferred by the user, not a selected or
implemented contract.** The 2026-12-04 discussion favours several Varlink
sockets alongside a dedicated private D-Bus bus. They would be parallel ways
to reach narrowly scoped host services, not a universal forwarding daemon.
Names, paths, methods and interface roles below are illustrative.

The proposed common mechanism is a snap-interface-controlled binding between
a confined app and a privileged provider outside that app's confinement.
It does not grant direct execution of sensitive host helpers, expose shadow
files, or provide a generic privileged `Exec(path, argv)` operation. It need
not replace existing desktop IPC or established system-bus APIs.

The [PAM helper proposal](proposal-pam-chkpwd-rpc.md) owns the helper contract,
module-selection prerequisites and PAM-specific tests. Its supporting
[login research](research-session-login.md#pam-password-helper-contracts-and-selection)
remains the evidence for `unix_chkpwd` and `pam_extrausers_chkpwd`. This document
owns the general transport comparison, hybrid binding model and IPC tests.

## Preferred direction: two transports, one binding model

```text
                         snap interface connection
                                    |
                      snapd installs app-scoped policy
                      and any required namespace mounts
                                    |
                 +------------------+------------------+
                 |                                     |
       selected socket access               selected D-Bus methods
                 |                                     |
  confined helper / native client          confined native client / helper
                 |                                     |
                 v                                     v
  /run/core-desktop/auth-self               /run/core-desktop/bus
  /run/core-desktop/auth-login              host-managed private bus
                 |                                     |
     direct Varlink requests                 mediated D-Bus messages
                 |                                     |
                 v                                     v
     password-check provider                  session-launch provider
     outside consumer confinement             outside consumer confinement
                 |                                     |
     validate caller and account              validate caller and operation
                 |                                     |
          privileged check                         permitted launch
```

This is a possible allocation, not a requirement to implement authentication
only over Varlink or launch only over D-Bus. Choose one primary transport per
capability initially; do not add equivalent endpoints or an automatic fallback
that could bypass the stronger policy. Existing experimental system-bus
services would not move merely because this proposal exists.

Use Varlink for small, direct request/reply capabilities whose access boundaries
map naturally to separate sockets. Use the private bus when callers need
different method permissions, named services, signals or connection-lifetime
tracking. Varlink can also stream replies; signals alone do not require D-Bus.

### What snapd would bind

A connected interface would define:

- The consumer app security tags allowed to reach the capability, not a
  snap-wide grant to every app, hook or greeter process.
- The exact socket endpoint or bus name/path/interface/method set.
- Namespace visibility and an optional unprivileged helper-path drop-in.
- Required AppArmor and seccomp permissions, plus connect/disconnect and
  refresh behaviour.

The provider remains responsible for the operation. Snapd need not relay its
requests, receive passwords or incorporate its privileged implementation.
Start with existing snapd interface machinery rather than a new generic
service-registration language or a broad `core-desktop` plug.

`/run/core-desktop/` is an example host-owned namespace. A
`/run/snapd/core-desktop/` directory is an alternative if snapd owns its
lifecycle; that name would not mean snapd handles the traffic. Consumers must
not be able to replace the socket, its parent directory or the bus endpoint.
Mount visibility is not itself authorization.

## Several sockets with Varlink

### Endpoints follow authority boundaries

| Example endpoint | Intended caller | Authority |
| --- | --- | --- |
| `auth-self` | Authorized user-session locker app | Check only the caller's account. |
| `auth-login` | Authorized login-worker app | Check a selected login account under an explicit login role. |
| `session-launch` | Authorized session-launch app, if using Varlink | Launch only a permitted session under its separate contract. |

`tool.unix_chkpwd` is a reasonable experiment name, but names describing
capabilities avoid making a particular host executable the long-term API.
The two authentication sockets could be served by one daemon. The accepted
listener determines the allowed operation set; a request field cannot upgrade
an `auth-self` connection to the login role.

AppArmor socket permissions do not inspect Varlink method names or JSON
arguments. If two operation sets require different snap interface grants,
separate sockets provide distinct entry points; the provider must still
validate the caller and account. Merely adding another Varlink interface on
the same socket does not create a new confinement boundary.

### Example: unix_chkpwd replacement

```text
CONFINED APP / SNAP MOUNT NAMESPACE          HOST PROVIDER

GDM worker or locker
       |
       v
PAM -> pam_unix.so
       |
       | exec only if PAM takes helper path
       v
/usr/sbin/unix_chkpwd
(unprivileged drop-in, not host setuid tool)
       |
       | connect to auth-self OR auth-login
       | Varlink: operation, account, options, password-FD index
       | SCM_RIGHTS: pipe containing password bytes
       +---------------------------------------> password-check service
                                                   |
                                            peer identity + role
                                            account/option checks
                                                   |
                                                   v
                                            real host unix_chkpwd
                                            or reviewed check backend
                                                   |
       <-------------------------------------------+
       | structured result / error
       v
helper-compatible exit status and stdout
       |
       v
PAM receives result; transport failure is not success
```

Systemd socket activation could retain the listening endpoints and start the
provider on demand. Accepting a connection supplies an opportunity to read
kernel-provided credentials (`SO_PEERCRED`) and its security label
(`SO_PEERSEC`/`aa_getpeercon`, subject to target support). A UID alone does not
identify a snap app. If process inspection is needed, use a stable process
reference rather than trusting a potentially recycled numeric PID.

The proposed password channel is a passed pipe FD, not a JSON password string.
The UAPI Varlink specification describes FD passing, but library support and
compatibility with the installed stack remain unverified. The provider must
validate FD count/type, bound reads and waiting time, and reject malformed or
unexpected descriptors. This is a local Unix-socket API; a remote bridge is
not an acceptable implicit substitute for a transport that supports FDs.

The drop-in is an adapter, not an authorization boundary: an authorized app
can implement its own client. Running the real helper as root may bypass its
ordinary same-UID restriction, so the provider must enforce the account
restriction before invoking it. Root UID alone does not confer the login role.

**PAM prerequisite:** a mount replacement only intercepts an actual helper
execution. The inspected extrausers root-worker path can fail without calling
its helper. Neither transport fixes that; retain the separate PAM review.
The exact helper options, results and expiry output stay in the PAM proposal.

## Dedicated private D-Bus bus

### Host-wide, available before login

Use one host-managed bus for authorized greeter/login and user-session
consumers, not a bus whose lifetime depends on a successful graphical login.
Providers can remain separate processes with distinct names and privileges.

```text
CONFINED CLIENTS                    PRIVATE BUS                  HOST SERVICES

locker -- VerifySelf -----------> socket access + bus policy
                                          |
                                 AppArmor method check
                                          +--------------------> PasswordCheck
                                                                  |
                                                        sender credentials
                                                        account authorization
                                                                  |
                                                           privileged check

GDM worker -- VerifyLoginAccount -> same checks -----------------> PasswordCheck

launcher -- Launch -------------> same checks ------------------> SessionLaunch

unconnected app ---------------> DENIED by generated access policy
```

This diagram is the D-Bus alternative for the authentication capability, not
a proposal to duplicate both authentication APIs in the initial hybrid.

### A distinct AppArmor bus policy domain

The accessibility bus is a source precedent for a custom bus type: AT-SPI
sets `<type>accessibility</type>`, and D-Bus AppArmor queries carry a bus-type
string. A possible configuration fragment is:

```xml
<type>io.snapcraft.CoreDesktop</type>
<listen>unix:path=/run/core-desktop/bus</listen>
<auth>EXTERNAL</auth>
<apparmor mode="required"/>
```

This is **not a complete bus configuration or tested policy**. A namespaced
type follows the D-Bus documentation's recommendation for custom types.
`core-desktop` with rules using `bus=core-desktop` is the shorthand discussed;
with the fragment above, rules would instead use
`bus=io.snapcraft.CoreDesktop`. The daemon's configured type and policy must
agree. Creating an AppArmor abstraction alone does not create a mediated bus.

A minimal abstraction could grant necessary bus setup operations. Connected
interfaces would add only their selected service methods, for example
`io.snapcraft.PasswordCheck1.VerifySelf` for a locker and
`VerifyLoginAccount` for a login worker. The exact peer/name rules, including
unconfined-provider and activation behaviour, require target validation.

| Policy layer | Responsibility |
| --- | --- |
| Host bus configuration | Allowed connections, service-name ownership, routing and monitoring. Default-deny except for required traffic. |
| Snap-generated AppArmor | Which confined app can send which service/path/interface/member calls, and receive required signals. |
| Provider | Caller role, requested account/resource, argument validation and operation-specific authority. |

Providers obtain caller identity through the bus using the authenticated
unique sender, not a UID, PID or role supplied in arguments. AppArmor does not
compare an account argument with the sender's UID. The provider must do that.
For root login workers, the broader role must be granted deliberately to an
identified app. Processes sharing that app's profile are not distinguished
merely by different executable names.

The private type separates these grants from rules explicitly scoped to
`bus=system` or `bus=session`. It does **not** defeat rules with an unrestricted
bus selector, unconfined callers or complain-mode policy; audit the complete
generated profile. In particular, snapd already has some bus-independent
same-snap rules. Bus policy must prevent consumers from impersonating host
providers, and the service must have an explicit policy for non-snap callers.

Clients connect explicitly to the private address without replacing their
normal system/session-bus environment. Ordinary system-bus activation and
systemd `Type=dbus` readiness cannot simply be assumed to target the new bus.
Initially use explicitly managed providers with deliberate startup/readiness
ordering; custom activation can be evaluated separately. Require mediation
rather than silently starting an unmediated bus. Do not copy the accessibility
bus's permissive routing or ownership policy.

## Options and trade-offs

| Option | Pros | Cons / limits | Discussion status |
| --- | --- | --- | --- |
| One socket, possibly served by snapd | One discovery point; a snapd-owned dispatcher can consult connection state directly. | All callers reach the same dispatcher; per-operation authorization is custom code. Desktop protocol handling, secrets and failures could become coupled to snapd. | Alternative; not preferred. |
| Existing system bus, separate services | Existing activation, tooling, FD passing and method mediation; closest to the session-lookup experiment. | Shares the existing policy domain and infrastructure; broad existing grants need auditing. | Viable simpler alternative; not preferred for the dedicated domain. |
| Dedicated private bus | Separate policy domain; method-aware mediation; authenticated sender identities, names, signals and FD passing. | Another daemon and policy lifecycle; custom address, startup and activation integration; argument authorization still belongs to services. | Preferred hybrid component. |
| Several Varlink sockets | Direct connections; small typed/discoverable APIs; socket activation; independent endpoint permissions and provider lifetimes. | No AppArmor method inspection; services need peer/role checks; FD-library support and established-connection revocation need testing. | Preferred hybrid component; authentication pilot candidate. |
| Several sockets with a custom protocol | Can exactly fit a tiny helper contract and avoid a Varlink library. | We own framing, parsing, errors, evolution and tooling. Generalizing repeats work Varlink already defines. | Retained fallback if an actual constraint rules out Varlink. |
| Peer-to-peer D-Bus | D-Bus types and FD passing without a bus daemon. | A GDBusServer is not a mediating message bus; D-Bus encoding alone does not enforce `dbus` AppArmor method rules. Needs its own caller/operation checks. | Alternative, not equivalent to the private-bus proposal. |
| Hybrid: direct sockets plus private bus | Matches transport and permission granularity to each capability; no universal privileged dispatcher. | Two transport stacks and lifecycle models to maintain; duplicated capabilities could drift in policy. | User-preferred direction; still under discussion and untested. |

Existing service APIs with polkit remain appropriate for interactive
administrative actions. Polkit is an authorization mechanism, not a replacement
for transport mediation, and must not accidentally prompt during greeter or
locker password checks. Direct execution of the sensitive host setuid helper
from the confined consumer remains rejected.

### Avoid an implicit gateway

The hybrid has two parallel routes, not D-Bus forwarding every request to
Varlink. A generic bridge makes downstream peer credentials identify the
bridge, not the original app. It would need a separate, trusted delegation
protocol and would enlarge the authorization boundary. Likewise, handing out
connected socket FDs turns them into delegable capabilities and raises identity
and revocation questions. Neither is needed for the initial design.

## Shared security and lifecycle requirements

- A connected interface authorizes a capability, not every argument. For
  strictly confined callers, successful mediation is a connection signal only
  if the complete policy has no other grant to the same operation. An
  `is-connected` assertion from the client is not evidence. If a provider
  queries snapd, bind the lookup to authenticated app identity and the exact
  interface/endpoint, not just the snap name.
- Connections identify their opener. Do not reuse an inherited connection
  across UID/profile changes or assume a passed FD identifies its current
  writer. Test both socket and bus-client behaviour at credential transitions.
- Define revocation for established connections and in-flight work. Removing a
  socket path or mount does not close an existing connection. Test what policy
  reload actually revokes; close or reauthorize retained connections where
  needed. Long-running session handles need their own lifetime contract.
- Fail closed on missing credentials, provider/bus loss and authorization
  failures. Bound connections, message size, FDs, request duration and costly
  password checks. Rate-limit abusive callers without creating an easy global
  login lockout. Do not blindly retry non-idempotent operations after a lost
  reply.
- Keep secrets out of argv, message fields, tracing and logs. FD transfer is
  not protection from a malicious privileged provider or a sufficiently
  privileged bus monitor; keep those components in the stated trust boundary.
- Providers should have only their required host privileges and suitable
  service hardening. Running outside the consumer's confinement does not
  justify one root daemon with every desktop capability.

## Packaging and open decisions

The experiment's existing pattern places the unconfined provider in the base.
The target remains **stock `core26` without desktop-specific additions**.
Neither transport resolves where provider binaries, units, bus policy and
helper adapters should ultimately ship. See
[base integration](proposal-base-integration.md) for the composition choices.
A generic base facility, snapd-delivered integration, or a separately managed
provider would each require review; this proposal selects none of them.

Before implementation, decide:

1. The first capability and its primary transport; separate Varlink
   authentication endpoints are a candidate, subject to the PAM prerequisite.
2. App-scoped roles, endpoint ownership, and how any provider-side role lookup
   follows snap connection changes without trusting consumer claims.
3. Socket directory and bus type, provider packaging, startup, refresh and
   rollback ownership, and supported client/provider protocol combinations.
4. Varlink implementation/FD support and the private bus implementation's
   actual AppArmor support. The source precedent below is for `dbus-daemon`,
   not a blanket claim about every D-Bus implementation.
5. Disconnect semantics, non-snap caller policy, resource limits and secret
   handling. No universal registry, proxy or runtime policy DSL is required
   to test the first binding.

## Validation before selection

1. Trace the actual PAM/helper path as required by the PAM proposal before
   assuming the drop-in can intercept authentication.
2. Test connected and unconnected apps, including sibling apps in one snap
   and different snaps with the same UID. Deny provider-name/socket spoofing;
   deny wrong-role requests even from UID 0. Test locker attempts against
   other accounts and both password databases.
3. For Varlink, validate listener-specific method restrictions, peer labels,
   malformed JSON, unknown operations, FD count/type errors, stalled pipes,
   message limits and library interoperability. Check helper status mapping.
4. For the private bus, verify the configured type matches AppArmor rules;
   deny unauthorized methods, ownership and monitoring. Verify that existing
   system/session-bus grants do not grant this access. Test failure to start
   without required mediation, and service identity during startup/restart.
5. Disconnect interfaces with live connections and in-flight requests; test
   credential changes, inherited/passed connections, provider crashes, bus
   restart, timeouts and resource exhaustion. Confirm no successful password
   check can arise from a transport error and no secret reaches logs or argv.
6. Boot through greeter and locker use, then refresh/rollback client, provider
   and snapd independently. Verify namespace paths, service ordering and the
   chosen packaging arrangement against the stock-base goal.

No private-bus deployment, Varlink provider, security-boundary test or PAM VM
trace was performed for this proposal.

## Source basis and inspection limits

Read-only source and documentation inspection on **2026-12-04**; no new VM
findings are asserted here. The following are precedents and constraints,
not evidence that the proposed hybrid is implemented:

- Snapd experimental worktree `../snapd-work-desktop`, origin
  `bboozzoo/snapd` (upstream `snapcore/snapd`), branch
  `bboozzoo/desktop-login-experiment`,
  `4c855acc0bab0a5f78822b6687f4ff29823901f6`:
  `interfaces/builtin/login_manager.go` contains system-bus method grants for
  the session-lookup broker; `interfaces/builtin/gdm_support.go` has filesystem
  socket rules for userdb; `interfaces/apparmor/template.go` includes both
  bus-scoped and bus-independent rules. These do not implement the new bus.
- `canonical/core-base-desktop`, branch
  `bboozzoo/desktop-login-experiment`,
  `83652232e72d49d6722bf5a16a8dfdf42c22f84f`:
  `session-broker/cmd/desktop-session-lookup/{main,launch}.go` obtains UID and
  security label through `GetConnectionCredentials`;
  `variants/desktop/static/usr/share/dbus-1/system.d/io.snapcraft.DesktopSessionLookup.conf`
  controls ownership and routing. Its authentication path rejects UID 0, so
  it cannot be reused unchanged for root GDM workers. Existing experiment
  results and limits belong to [login research](research-session-login.md).
- `GNOME/at-spi2-core`, branch `main`,
  `0a784ebd176cab8156a73770de41f76afe5ef2ea`,
  [`bus/accessibility.conf.in`](https://github.com/GNOME/at-spi2-core/blob/0a784ebd176cab8156a73770de41f76afe5ef2ea/bus/accessibility.conf.in):
  source precedent for `<type>accessibility</type>`, not a security-policy
  template for privileged operations.
- D-Bus source mirror `itemis/dbus`, branch `master`,
  `cd97bcd6286101c1ed8da4346408fb26c96b4678`,
  [`bus/apparmor.c`](https://github.com/itemis/dbus/blob/cd97bcd6286101c1ed8da4346408fb26c96b4678/bus/apparmor.c):
  `build_common_query` includes the bus-type string in AppArmor queries.
  This reference source was not matched to the target Core binary.
- [D-Bus daemon documentation](https://dbus.freedesktop.org/doc/dbus-daemon.1.html):
  custom bus configuration, `<type>`, AppArmor `required` mode and mediation.
  [UAPI.20 Varlink IPC](https://uapi-group.org/specifications/specs/varlink/),
  displayed version 0.1: direct connections, socket activation, peer
  authentication, FD passing and protocol evolution. These web documents were
  read on the inspection date and are not pinned package-version guarantees.
