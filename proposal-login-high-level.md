# Proposed login flow: confined login manager and session snaps

## Status and scope

**Production model under discussion, not selected or implemented end-to-end.** Overview from 2026-11-24
of the brokered alternative in
[proposal-login-manager.md](proposal-login-manager.md#model-b-broker-launched-leader-in-its-own-snap).
The earlier [leader-inside-login-manager model](proposal-login-manager.md#model-a-leader-inside-login-manager-confinement)
and the [host-managed login-provider alternative](proposal-base-integration.md#login-provider-packaging-alternatives)
remain alternatives.

The later [host-owned PAM stack proposal](proposal-pam-stack-coredesktop.md)
adds a different authentication/launch-context boundary. The diagrams below
still describe confined-worker PAM and a separate launch broker, not that
new persistent-host-worker alternative; no architecture has been selected.

This document owns the overview diagrams, not a separate API or design.
`login-manager`, `session-manager` and `desktop-session` are provisional
interface names. The diagrams assume stock `core26`, a confined GDM and a
GNOME session provider; they are not observations of the running VM.
The greeter, initial setup and non-GNOME desktops need their own validation.

Supporting source revisions and inspection limits are in the
[login-manager evidence](proposal-login-manager.md#status-and-evidence).
The existing PAM and leader/monitor behavior is recorded in
[login research](research-session-login.md); the proposed launch and lifetime
broker has not been implemented or tested end-to-end. An earlier 2026-11-24 SSH attempt did not authenticate.
A later, read-only SSH baseline on 2026-11-24 reached
`ubuntu@vsock%59467` on `ubuntu-Standard-PC-Q35-ICH9-2009`, with snapd
`2.76.3+g78dca3a.78dca3a`: the SSH shell was `unconfined`, the host
`gdm.service` was active and launched `/snap/gnome-desktop-runtime` content,
and no experimental broker, interface or login was verified. The later
[interface-smoke VM](research-session-login.md#separate-2026-11-24-interface-smoke-vm)
checked a different image; neither inspection verifies the proposed login
flow. The diagrams remain proposals, not observations of those VMs.

## Connections and roles

Arrows mean **plug connects to slot**, not process parentage or data flow.
The login provider handles privileged authentication; the session provider's
app runs as the authenticated user with separate, narrower authority.

```text
 LOGIN-MANAGER SNAP                         HOST / SNAPD
 +-----------------------------+           +-----------------------------+
 | login-manager plug ---------+---------->| login-manager slot          |
 |                             |           | PAM, credentials, seat,     |
 |                             |           | launch-service API access   |
 |                             |           +-----------------------------+
 | desktop-session plug -------+-----+
 +-----------------------------+     |
                                     v
 SESSION PROVIDER SNAP
 +-----------------------------------------------------------------------+
 | desktop-session slot                                                  |
 |   Session files associated with a registered bootstrap app             |
 |                                                                       |
 | Bootstrap app: gnome-session -> gnome-session-init-worker               |
 |   session-manager plug ------------------------------+                 |
 |                                                     |                 |
 | Desktop apps and unit definitions                    |                 |
 |   gnome-session-service, gnome-shell, monitor, ...     |                 |
 +-----------------------------------------------------+-----------------+
                                                       |
                                                       v
                                           HOST / SNAPD
                                           +-----------------------------+
                                           | session-manager slot        |
                                           | User-desktop startup,       |
                                           | state and lifetime control  |
                                           +-----------------------------+
```

The provider may be the session snap or a runtime snap exposing a real snap
app. Executing its content inside GDM would not activate that app's plugs.
The greeter UI does not automatically receive `login-manager` authority.
See [interface roles](proposal-login-manager.md#interface-roles) and
[trust concessions](proposal-login-manager.md#purpose-and-trust).

## Session publication and registration

The new publication interface would mount individual session files read-only
in the login-manager snap's namespace. It would not merge whole provider
directories or expose their user units to the host manager automatically.

```text
 Provider's desktop-session slot
       |
       +-- per-file mount profile ----------------------------------+
       |                                                            v
       |   LOGIN-MANAGER SNAP NAMESPACE
       |   /usr/share/wayland-sessions/<provider-session>.desktop
       |     Exec=<generic launch client> <registered-session-id>
       |
       +-- trusted app registration --------------------------------+
                                                                    v
           HOST LAUNCH-SERVICE LOOKUP
           <registered-session-id> -> <provider snap.app + revision>

 Separate registration:
 provider's user units / activation metadata
       |
       +----> host user-manager / bus registration, before startup
```

The entry above is illustrative; whether the provider supplies it or snapd
generates it is open. Missing mount targets, collisions, revision ownership
and helper packaging belong to
[base integration](proposal-base-integration.md#session-provider-publication-and-launch-integration).
Generic client/service packaging is undecided; desktop names and provider
paths must not be hard-coded into stock `core26`.

## Authentication and startup

This is a process/IPC sketch, not a final cgroup layout. `(U)` identifies
the same user manager in both places. GDM opens the PAM
session before launching the client. The independent launch service then
starts the bootstrap with the login user's credentials and its own snap
sandbox; it does not perform a second PAM login.

```text
 LOGIN-MANAGER SNAP                         HOST LOGIND
 confined                                  independent service
 +---------------------------------+       +------------------------------+
 | GDM                             |       | Registers login/seat/VT      |
 |  |                              |       |                              |
 |  +-- privileged PAM worker      |       | Starts or reuses             |
 |       +-- authenticate          |       | user@UID.service (U)         |
 |       +-- establish groups      |       |                              |
 |       +-- pam_open_session()    +------>|                              |
 |       |                         |       +------------------------------+
 |       +-- fork; change UID      |
 |            |                    |
 |            v                    |
 |       gdm-wayland-session       |
 |            |                    |
 |            +-- execute Exec=    |
 |                 |               |
 |                 v               |
 |       launch client / proxy     |
 |       login user; STAYS ALIVE   |
 +-----------------+---------------+
                   |
                   | system D-Bus: launch(session-id, login context)
                   | AppArmor gates authorized login-manager snap apps
                   v
 +---------------------------------------+
 | HOST SESSION-LAUNCH SERVICE            |
 | system-D-Bus activated                 |
 |                                       |
 | Resolve registered app/revision       |
 | Establish login user's credentials    |
 | Launch through normal snap entrypoint |
 | Return handle; watch launched process |
 +------------------+--------------------+
                    |
                    | independent snap sandbox
                    v
 SESSION PROVIDER SNAP                              HOST USER MANAGER (U)
 +---------------------------------------+          +----------------------+
 | Confined bootstrap app                |          | systemd --user       |
 |                                       |          |                      |
 | gnome-session                         |          | Registered desktop   |
 |   prepare local environment           |          | units already known  |
 |   exec init-worker                    |          |                      |
 |              |                        |          |                      |
 |              v                        | StartUnit| gnome-session@...    |
 | gnome-session-init-worker              +--------->|   target             |
 |   start desktop target                |          +----------+-----------+
 |   monitor lifetime; STAY ALIVE         |                     |
 +---------------------------------------+                     | snap
                                                               | entrypoints
                                                               v
                                                    +----------------------+
                                                    | Confined desktop apps|
                                                    | Monitor, session     |
                                                    | service, Shell, ...  |
                                                    | Each app's policy    |
                                                    +----------------------+
```

The proxy remains GDM's session command; the bootstrap is **not its child**.
A successful launch or `StartUnit` reply is not session completion. The
service returns a handle/lifetime connection rather than holding one D-Bus
method call open for the whole login. See the
[launch contract](proposal-login-manager.md#launch-service-authorization-and-lifetime).

Provider registration and shared environment preparation must precede the
services that consume them. The [session-setup proposal](proposal-session-setup.md#proposed-separation)
describes registration, preparation and later display/audio publication
using the earlier model's final-exec choice; adapting that ordering to the
brokered launch remains required. A new user manager is not guaranteed:
SSH, linger or another login may already have started it.

## Two lifetime connections

Keep the generic login-lifetime channel separate from GNOME's existing FIFO.
`gnome-session-init-worker` is the bootstrap leader, not GDM's PAM worker or
the separate `gnome-session-service` desktop process.

```text
 GENERIC LOGIN LIFETIME

 GDM worker
     | watches child
     v
 gdm-wayland-session
     | watches child
     v
 launch proxy <===== broker lifecycle API =====> launch service
                                                    | watches process
                                                    v
                                            GNOME init-worker

 GNOME-INTERNAL DESKTOP LIFETIME

 GNOME init-worker <===== existing FIFO =====> GNOME monitor
                                                   |
                                                   | user-systemd service
                                                   v
                                            desktop unit graph
```

No inherited GNOME FIFO is required for this first version. A passed FD could
implement the separate broker connection, but FD passing does not bypass
AppArmor receive/use checks. Duplicate endpoints must not prevent hangup.
Details are in [runtime and lifetime requirements](proposal-login-manager.md#runtime-environment-and-session-lifetime).

## Stop and logout

Termination must travel from GDM's process tree to the independent leader.
The broker can send the signal; the proxy need not gain general cross-snap
signal-sending authority.

```text
 GDM / login-scope termination
          |
          | SIGTERM reaches helper/proxy
          v
     launch proxy -- stop request --> launch service
                                           |
                                           | SIGTERM
                                           v
                                    GNOME init-worker
                                           |
          +--------------------------------+-------------------------+
          |                                                          |
          v                                                          v
 D-Bus: start shutdown target                               FIFO notification
          |                                                          |
          v                                                          v
    systemd --user                                             GNOME monitor
          |                                                          |
          +--------------------> desktop teardown <------------------+
```

Normal desktop logout travels back as completion, not as an explicit Unix
signal from the leader to GDM. FIFO hangup is an FD event, not Unix `SIGHUP`.

```text
 Desktop logout / user-systemd teardown
      |
      v
 GNOME monitor exits, closing FIFO
      |
      | FIFO hangup
      v
 GNOME init-worker waits for teardown, then exits
      |
      v
 Launch service observes exit and reports completion
      |
      v
 Launch proxy exits -> Wayland helper exits -> GDM closes PAM / cleans up
```

Proxy disappearance must also trigger teardown if it cannot request a stop.
Broker failure must not orphan the desktop or leave a proxy waiting forever.
The exact cgroup/logind association, crash recovery and FD protocol remain
open. Acceptance checks belong to
[login-manager validation](proposal-login-manager.md#validation-before-claiming-support),
including generated policy for every bootstrap/monitor app, fresh and reused
user managers, refresh, disconnect and recovery.

## Experiment plan (2026-11-24)

**Active experiment, not a selection of this production design.** Use the
`bboozzoo/desktop-login-experiment` branches of the local snapd, Base, GNOME
runtime, miracle-wm, GNOME session and image repositories. The initial VM is
still booted from `core26-desktop`; this test does not establish that stock
`core26` can supply the needed generic integration.

1. Define and test the provisional interface contracts in the snapd fork:
   restricted `login-manager` and `session-manager` system slots, plus
   `desktop-session` provider registration and per-file publication. Reject
   arbitrary provider commands, path traversal and conflicting registrations.
   For this experiment the broker should query snapd to identify the provider
   app/revision owning a published session file and verify its live connection;
   file existence or a provider-supplied `Exec=` is not authorization by itself.
   The provisional prototype uses a provider file at
   `usr/share/wayland-sessions/<session>.desktop`, strictly validates its
   contents, and permits only a fixed Base-owned launch client and a
   snapd-derived session ID. This is a test choice, not a selected API.
   For the miracle-wm trial, the explicitly connected `session-manager` app
   may call `StartTransientUnit`, `SetEnvironment`, `UnsetEnvironment` and
   `UpdateActivationEnvironment`: these can cause arbitrary user services to
   execute outside the snap sandbox. This is an accepted **experiment-only
   trust concession**, not approved-target-only control; tighten it before
   claiming a production interface. For a separate, bounded broker launch
   proof, the owner chose `systemd-run --system --collect --pipe` to let PID 1
   start the registered app as the caller's user while the root broker keeps
   `NoNewPrivileges=true`. `--pipe` is for standard I/O, not PAM credentials
   or arbitrary descriptor passing. Revision pinning, logind-seat association
   and broker-crash recovery remain open; the trial must not imply they work.
2. In parallel, confine the miracle-wm snap, package GDM as a confined GNOME
   runtime app, and prepare a generic broker/client in the experimental Base.
   Coordinate the entry format and launch protocol before wiring these parts.
3. Connect the provider and login snaps, build them with the updated snapd,
   then stage in a disposable VM. Preserve SSH recovery; do not treat a
   successful install or visible session entry as a successful login.
4. Check authentication failures and success, session selection, real snap
   labels and credentials, logind/seat identity, bootstrap startup and user
   units, logout/stop, broker/proxy failure and reconnect. Record untested
   refresh, removal and stock-base paths explicitly.

A broker that runs arbitrary provider `Exec=` text or leaves the desktop
running after its login proxy disappears fails this experiment's trust and
lifetime gates. In the 2026-11-24
[VM stop check](research-session-login.md#separate-2026-11-24-interface-smoke-vm),
`systemd-run --collect --pipe` launched a confined `snap run --shell`
child that **survived** stopping its launching system unit. A separate direct
exec-style strict snap app became the system unit's `MainPID` despite moving
to snap tracking scope; `StopUnit` and `RuntimeMaxSec` did terminate that
process. For the proposed proxy-to-leader lifetime link, `StopUnit` is
therefore conditional on proving the *actual* confined leader remains that
unit's `MainPID`. Before GDM activation, verify this for the registered
bootstrap, stop on proxy loss and completion on leader exit; broker crash
recovery and revision changes remain separate unverified gates. The owner
accepted a **manually opted-in, disposable-VM-only Launch API** despite a
possible orphan if the app forks or validation fails after PID 1 starts it.
Do not treat `RuntimeMaxSec` on the launching system unit as a bound for a
detached snap scope; keep root SSH recovery and monitor the actual leader
for this trial. Do not enable confined GDM or claim working logout from that
API. **Upstream design question:** could the broker allocate a snap-named
scope which snapd then adopts, preserving snap process tracking, device-cgroup
mediation and systemd ownership? This is a TODO for discussion, not an
implemented behavior or a local cgroup naming workaround.
The current VM launcher uses QEMU `-snapshot`. The owner approved creating
an independent, non-destructive persistent overlay/VM for a boot-base
replacement; the existing VM and disks should remain unchanged.

### Source progress and limits

On 2026-11-24, **active source work, not a working login**:

- `canonical/ubuntu-core-desktop-snapd`, branch
  `bboozzoo/desktop-login-experiment`, rebased onto current `upstream/master`
  `4ceeceeb88e2e0153a234c5205d0d7c378bdc11d`, has 11 experiment commits
  plus the post-rebase compatibility follow-up `f05a8baffd` above master:
  `9f25f38c45`, `ae81ca5945`, `a405bcfa88`, `f1341fb14b`, `7df00f8d24`,
  `eb2592d82a`, `9aabf80c12`, `02cf9f70c0`, `d03531a36e`, `54178260f7`,
  `f32d8493b9` and `f05a8baffd`. The pre-rebase tip is
  preserved at `bboozzoo/desktop-login-experiment-pre-master-20261124`:
  `interfaces/builtin/{login_manager,session_manager,desktop_session}.go`,
  `cmd/snap-update-ns/change.go` and `daemon/api_desktop_sessions.go` provide
  app-only role declarations (including rejection of component hooks),
  validated per-file mount intent and a root-only, point-in-time
  connected-app/revision query and narrowly scoped broker D-Bus calls and
  broker-loss receive rules. The latest source adds GDM-app-scoped
  password/greeter PAM, credential-transition and logind policy, plus
  GNOME Shell sends matched by strict-GDM receive rules. These source rules
  do not prove a successful PAM login, validate method arguments or make the
  Base launch service available. Rebase exposed upstream API differences;
  focused daemon, builtin, policy and seccomp tests plus vet pass. A fresh
  amd64 snapd 2.78 artifact from `f05a8baffd` is at
  `/home/maciek/work/canonical/core-desktop/build-artifacts/2026-11-24/snapd-core26-gdm-rebuild-20261124-6xUxH4nB/output2/snapd-core26-gdm-amd64.snap`
  (SHA-256 `14b3e6888a8e76d1849520d0d606d642294072b275ca92fab9cda4a4d25634b9`)
  and was used in the latest image build. The pre-rebase snapd artifact from
  `6a89c17878` is stale and was not installed.
  The full host-Go daemon suite has an
  unrelated JSON-error-text mismatch. Live namespace updates passed for
  connection, disconnection and an idle provider refresh; active-login
  refresh was not tested.
- `miracle-wm-org/miracle-wm`, branch `bboozzoo/desktop-login-experiment`,
  commit `cde1dd30ff`: `snap/snapcraft.yaml`, `session/usr/bin/miracle-wm-snap-session`
  and `session/usr/share/wayland-sessions/miracle-wm-snap.desktop` package a
  strict provider and confined bootstrap; the amd64 snap built. Its user units
  were registered only by temporary, revision-pinned VM links, **not** by
  snapd-owned host user-unit registration. A bounded broker launch from an
  SSH user reached the strictly confined compositor, but Mir's logind
  `TakeControl` failed without a graphical seat/VT and DRM node open was
  denied. Packaged drivers were discovered. Validate an authenticated
  graphical seat before changing Mir's plugin path or broadly extending
  policy; separately resolve the observed base-library read denials before
  claiming a working session.
- `canonical/gnome-desktop-runtime`, same branch, commits `e6b4bec08c`,
  `fa92c5d29e`, `c04c78ab66`, `c4d3baa` and `da396a9`: `snap/snapcraft.yaml`
  stages GDM PAM files, narrow keyring/worker layouts, per-file layouts for
  `/usr/share/gdm/gdm.schemas` and `/etc/gdm3/custom.conf`, a **disabled**
  confined daemon with app-scoped login/session plugs and a
  GDM-owned system D-Bus slot; the confined client is in `login-client/`.
  The replacement amd64 snap has SHA-256
  `b3584f24314e08df5ad647c7f2b683105e3767186baa2b064d7a96ba9400b62d` and
  was seeded in the latest unbooted image. A subsequent snap from `da396a9`
  with the custom.conf mapping has SHA-256
  `878488190f76d61a1c9091da48096f16819d08578b5f9cca95161d15a77e5bd9`;
  it was copied to the VM's `/var/tmp` for manual install but has not been
  installed. The settings-backend assertion was source-traced to absent
  custom/runtime keyfile backends, not a dconf session. The earlier
  `c04c78ab66` snap (SHA-256
  `d32f5fc7c44e53dbeaec490e8f23898f612b108d89f8641a2ae366c74a6dada5`)
  lacks the schemas layout. The earlier snap's
  [VM check](research-session-login.md#separate-2026-11-24-interface-smoke-vm)
  verified only the client's layout/executable path in the GDM app namespace.
  PAM, credentials, seat and safe host-to-snap GDM handover remain untested.
  Host GDM stop alone did not drain its independent greeter user scopes,
  so a future refresh must account for those live snap processes.
- `canonical/core-base-desktop`, same branch, rebased onto
  `canonical/core-base` `upstream/main` `b580313afeb0`, builds a local
  customized Base **named `core26`**. The project keeps the upstream core26
  tree plus the small broker, dormant unit and system-bus policy; it is not
  the unmodified Store Base. The new amd64 snap from commit `4f08620` has
  SHA-256 `aea8c2aa130c734b4a5530c47303c1a275379a9372e0040e763c01eb0576f733`.
  `session-broker/` contains tested lookup/recheck and a manually opted-in,
  disposable-VM-only Launch/Stop prototype with known detached-scope limits.
  The broker stays dormant and Lookup-only by default. The older `core26-desktop`
  build remains only as historical evidence; it is not the selected new Base.
  The VM trial hand-staged a broker from the
  pre-rebase tip `3c07b0e80d`, retained on
  `bboozzoo/desktop-login-experiment-desktop26-backup`, because the older
  `core26-desktop` boot base lacks it. A confined GDM app shell reached the
  read-only Lookup and obtained connected provider revisions. A manually
  opted-in VM trial launched a registered short-lived probe app with its own
  strict snap label as UID 1000. Snapd x5 denied the broker's `Finished`
  signal; after commit `5050b5129a` was installed as x6, completion,
  client Stop and graceful broker stop passed for that direct app. Killing
  the broker made the client exit but left the probe alive until its natural
  exit. No real GDM login or desktop lifetime was verified. System-D-Bus
  labels can gate the trusted login app, but do not prove the current
  holder's PID, mount namespace or lifetime after FD
  transfer. The VM's D-Bus daemon returned a `ProcessFD`; using it for a
  stronger identity check remains a separate unimplemented design option.
- `canonical/ubuntu-core-desktop`, same branch, commits `75c3b41542`,
  `94fbf7b`, `afcd5c4` and `d010d19`: the guarded build mode now accepts the
  owner's signed model assertion and builds with the local Base named
  `core26`. The signed assertion path was
  `ubuntu-core-desktop/ubuntu-core-desktop-26-amd64-dangerous.model`
  (SHA-256 `3494ead2b38debb282dc60f849f79581a31eda47e26ae631ee0dfcf0707d254c`);
  it names no `core26-desktop`. The rebuilt image is at
  `/home/maciek/work/canonical/core-desktop/build-artifacts/2026-11-24/core26-broker-image-signed-model-YY6C2G67/source/build-core26-broker-image-20261124/pc.img`
  (SHA-256 `78522d2048536e484ce4d38acdc28f44163a2afad473db26116216a797afffbe`).
  The seed manifest lists `core26` and not `core26-desktop`. The owner asked
  to omit `accountsservice` and `provd`, whose old snaps require the retired
  base name. The image has not been booted; root, PAM, GDM, seat and session
  lifetime remain unverified.

A separate test image was built from the **older** `core26-desktop` payload,
with the modified snapd and provider snaps. It booted, and the new
connections, root-only query, multiple per-file mounts, an idle provider
refresh, confined client layout and manually opted-in broker probe passed
the [active VM check](research-session-login.md#separate-2026-11-24-interface-smoke-vm).
One registered probe app launched and completed independently; its proxy
Stop also worked, but broker crash did not stop the app immediately. No
confined GDM login, miracle-wm desktop or graphical logout was verified.
Build artifacts, signed model assertion and VM images remain outside this
knowledge base. The custom Base, rebased snapd, GDM runtime, gadget and
optional snaps are pinned by SHA-256 in the external mode-0600 build
manifests. The built image uses the owner-selected disposable root password
`root`; that password has not been tested by booting this new image. The
owner selected **manual strict-GDM startup in a new disposable VM**, with
the daemon disabled at boot. Provision `login-test` and `ubuntu` in
extrausers after boot before attempting login. GNOME Shell keeps the existing
method-scoped GDM AppArmor rules; no standard name-wide D-Bus plug was added.
This remains an experiment, not a production service-selection, account or
session-lifetime contract. The older VM and its read-only Base shadow were
not changed, and this new image has not yet been booted.
