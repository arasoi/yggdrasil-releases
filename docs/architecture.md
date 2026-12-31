# Architecture

> **Yggdrasil** — the world tree. Binaries: `yggd` (control plane), `ygg-agent` (node agent).
> Game definitions are called **seeds**.
>
> Update this document as the system evolves.

## Overview

Yggdrasil manages and launches containerised game servers across multiple physical hosts. It has
two deployable components:

- **Control plane (`yggd`)** — one instance. Owns all persistent state, serves the
  web UI and JSON API, and is the single place a human interacts with the system.
- **Agent (`ygg-agent`)** — one per physical host. Translates control plane intent into
  Docker operations and reports what is actually happening back upstream.

The control plane is authoritative for **intent** (what should be running, where, with what
configuration); each agent is authoritative for **reality** (what is actually running now).

Two properties follow from that split and constrain everything below:

1. **A control plane outage never stops a game server.** Agents keep supervising.
2. **An agent restart never stops a game server.** Docker owns the container lifecycle;
   the agent is a controller that can be replaced underneath running workloads.

```
              Internet                          LAN
                 │
      Cloudflare Zero Trust tunnel
                 │
   Browser ──────┴─────────┐
                           ▼
                ┌───────────────────────┐
                │   Control plane       │   Go single binary
                │   yggd                │   HTTP+UI, gRPC server,
                │                       │   SQLite, scheduler, jobs
                └───────────┬───────────┘
                            │
             persistent mTLS gRPC bidi stream
             (the AGENT always dials out, over LAN)
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
   │  ygg-agent   │  │  ygg-agent   │  │  ygg-agent   │
   └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
          │ Docker API      │                 │
   ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐
   │ pods / vols  │  │ pods / vols  │  │ pods / vols  │
   └──────────────┘  └──────────────┘  └──────────────┘
      host: odin        host: thor        host: loki
```

## Network topology

Agents connect to the control plane over the LAN. The Cloudflare Zero Trust tunnel fronts
the web UI only — it is not in the agent control path, which keeps end-to-end mTLS intact
(Cloudflare terminates TLS at its edge, so an agent connecting through a public hostname
could not present a client certificate to the origin). See ADR-011.

Two consequences for the UI: WebSocket works through the tunnel and carries both console
output (ADR-032) and live state updates (ADR-058) on two separate sockets, and any long-lived
HTTP stream needs a keepalive roughly every 20 seconds to survive idle timeouts — both sockets
ping every 15. One account may hold at most 32 sockets open at once across every socket endpoint;
an upgrade past that is refused with 429 before it is accepted (ADR-179).

What the tunnel forwards is believed only from a trusted peer: `X-Forwarded-Proto` and
`X-Forwarded-Host` count when they come from `http_trusted_proxies` (loopback by default, the
same-host cloudflared case) and are stripped from anyone else, so a LAN client cannot claim
HTTPS or choose the origin an origin check compares against (ADR-180). A connector on another
host has to be listed there. The client's own address comes from exactly one header,
`http_client_ip_header` (`X-Forwarded-For`'s rightmost entry by default, or `CF-Connecting-IP`),
and every other client-address header is stripped even from a trusted peer, since a proxy relays
whatever of those the browser sent.

Remote agents outside the LAN are not supported in v1. When they are needed, the intended
path is Cloudflare private network routing or a WireGuard overlay — both transparent at the
TCP level, so the transport design does not change.

## Entity model

Grouping game servers together has three independent axes, and conflating them produces a
model where every operation must branch on what kind of group it is dealing with. They are
kept separate and compose freely (ADR-017, ADR-018):

| Axis | Concept | Solves | Example |
|------|---------|--------|---------|
| Disk | **Install** | N servers, one copy of the game files | Five ARK maps, one 50 GB install |
| Game state | **Cluster** | N servers sharing a volume and cluster identity | ARK character transfer between maps |
| Composition | **Pod** | One server built from N containers | Dune Awakening: game + database + broker |

```
Seed  (data: how to install, run, and configure a game)
    │
    ├──► Install  (materialised game files on a node, refcounted)
    │        │
    │        ├──► Server A  ─┐
    │        ├──► Server B  ─┼──► Cluster  (shared volume + cluster ID)
    │        └──► Server C  ─┘
    │
    └──► Server D  (no shared install — the image contains everything)
             │
             └──► pod: [ game (primary), postgres, rabbitmq ]
```

**Node** — a host running an agent. Reports capacity, CPU architecture, kernel release,
Docker version, and agent version, all at every handshake rather than once at enrollment.
**Free disk is the exception, refreshed on every heartbeat** (ADR-134), unlike cores and memory
which only change at handshake — it moves while the node stays connected, and a figure only
collected at handshake would describe stale state. `NodeCapacity` was already sent on every
heartbeat and discarded on all of them, so this needed no new poller. A node below
`nodes.disk_low_percent` (default 10) is flagged on its own page, the node list, and the fleet's
node group; an agent too old to report free space reads as unknown rather than full, since the two
must not be confused (conventions.md's node-capacity rules cover the unknown-vs-zero enforcement in
full). Nothing is refused or scheduled on it — an install that will not fit still fails the way it
did, this only makes the reason visible, which matters because low disk surfaces from SteamCMD as
an error naming neither the disk nor the space (ADR-089).
**The heartbeat also carries what the node is doing right now** (ADR-188): the one-minute load
average and the memory in use (`MemTotal − MemAvailable`), both declared on `Heartbeat` from the
first protocol and set by no agent until then, so every node reported zero. They are stored on the
node row on every heartbeat, never at handshake, and shown on the node page's Host card (memory as
a meter beside total, load beside the core count) and on the fleet's node-group summary line — only
for a connected node whose agent reports them. An older agent's zeros read as unknown, not idle:
memory in use is never zero on a measurable host, so it is what decides whether a load of 0.00 is a
quiet node or no reading at all.
May carry an operator-assigned port range (ADR-048); unset means every port on it allocates
from the global default range instead. It also carries **where it can be reached** — the peer
address observed when its agent last dialled in, plus an optional operator override for when
that is not where players connect (ADR-065). `/nodes/{id}` shows all of it and is where the
override, the port range, agent update and removal live.

**Install** — game files materialised once on a node and mounted into every server that
references it. Refcounted; cannot be deleted while referenced. Optional: seeds whose
container image already contains the game have no separate install.

**An install row is one build directory** (ADR-190). It carries a role in its lineage:
`current` (what servers run on, or a shared install's cache), `staged` (a new build being made
beside it, which nothing references yet) or `previous` (a replaced build kept as a library
build). Only a current row is ever handed to a server or checked for updates, and the
shared-identity uniqueness rule applies to current rows alone, so a node can hold several builds
of one seed at once. Each build records the buildid its own SteamCMD manifest names, its size on
disk, the install it was cloned from, and a render key: a digest of the rendered steps that built
it, which decides whether one build can be cloned into another and come out as a fresh run would.
The agent can fill an empty install directory by **cloning** another install on the same node
(protocol 18): a reflink where the filesystem supports it, a real copy otherwise, never a
hardlink, built beside the target and renamed into place, with free space checked against a
reserve kept for running servers, and the source only ever read. This is the foundation for
side-by-side updates, where the new version is built beside the running one and servers are
switched to it with only a restart.

**A node keeps an install library, and a Rebuild downloads beside the running server**
(ADR-192). The `previous` builds a swap or a Rebuild leaves behind, and a per-server build whose
server was deleted or moved, are the node's library: a new install of the same recipe (creation,
a move's target, a realign) starts as a clone of the newest one with the same render key, so
SteamCMD fetches only what changed since; a shared seed whose only builds are previous gets a new
current one cloned from the newest. Download/extract recipes are never cloned or kept. A Rebuild
plans its install before stopping anything: when the seed's install recipe changed and the server
is running a pod on a ready install, the new install is staged beside it like an update and the
swap rebuilds the pod onto it, so the server is down for a restart, not the download; a cluster
rollout's later members join the first member's staging. Retention is the
`installs.keep_previous_builds` setting (0–10, default 1, per node and recipe, pinned builds
aside); `PruneInstallLibrary` removes the rest once nothing uses them and a ten-minute grace has
passed, after each swap, on the swap waiter's two-minute tick (everything unpinned on a disk-low
node), and before a staging is refused for space. No new poller. Library directories sit under
`installs_dir`, which no backup ever includes (ADR-023).

**`/installs` is the library, and a build can be rolled back to, pinned, applied or cancelled**
(ADR-193). The page groups every build by node, then game, then install recipe (fingerprint) —
a Rebuild onto a changed install block stages a build of a new recipe beside the old one's, so a
game on a node can hold more than one lineage — and reads each recipe as a lineage: current,
the staging beside it, previous builds newest first, failed stagings kept for their diagnosis.
Each build shows its role, Steam buildid, size, age and retirement, the servers on it (only those
the viewer may see, the rest counted), and whether it was cloned from build N or downloaded
fresh; node and game filters join the state filter. **Roll back** makes a ready previous build of
the seed's current recipe current again in one transaction (`PromoteForRollback`, which re-checks
the build still exists, so a racing prune is refused rather than half-applied) and moves the
servers on the current build onto it through the update swap: Stop, Destroy, repoint, Provision,
Start, a restart each, nothing downloaded. Automatic updates are paused on the restored build with
a note saying why, or the poller would fetch the build just rolled back from; the update badge
still shows the newer build. A per-server recipe rolls back one server's own build; a build of a
recipe the seed no longer declares is not offered, since its next Rebuild would move it forward
again. **Pin** keeps a build whatever the retention setting. **Apply now** switches in a
downloaded update waiting for players (`/installs/{id}/apply-now`; the older `update` route still
does the same). **Cancel staged update** discards a staging: one downloaded or waiting is deleted
and reclaimed with its swap ended; one still downloading is marked failed and reclaimed when the
agent's job ends, which the hub recognises by `store.StagingCancelledError`. None counts as a
failure. A server's page shows its Game build (buildid, installed, size), Roll back to build N in
its ⋯ menu, and the staged-update banner with Cancel and Apply now, worded as a rebuild for a
Rebuild's staging.

**Every server shows the version of the game it runs** (ADR-198), on its fleet card and in
its page's identity line: what the running game printed, through the seed's `logs.values`
rule marked `version: true`, else the version its `version_check` install downloaded, else its
install's Steam build. One function (`resolveGameVersion`) decides it for both pages, and the
fact it came from is not repeated among the server's other facts. The fleet page loads installs
once per node, not per server. **The build records it too** (ADR-200): when a server reports its
version fact, the hub tells the web layer (`hub.FactObserver`, satisfied by `*web.Server`), which
writes it to the server's install row (`installs.game_version`). `/installs` leads each build with
that version ("98.6 · build 26672069"), a previous build keeps the version it ran, and a stopped
server shows its build's recorded version rather than a Steam build number. A version check's
installed value is shown as the version in its file name, never the URL.

**An install update is staged beside the live install and swapped in with a restart**
(ADR-191). Update install, the update poller and Reinstall (formerly Force clean) create a
`staged` build and an `install_stage` job: a clone of the live build updated in place, or a fresh
download (after two consecutive failures, for a reinstall, for a failed live install, or on an
agent too old to clone). Nothing is stopped while it downloads. The hub verifies the result
(manifest read, `StateFlags` 4, the targeted buildid reached) before it counts; a failure fails
only the staged build and backs off the live install, and touches no server. Once verified, an
`install_swap` job promotes the staged build to current (the old one becomes `previous`) and
moves each server onto it one at a time, under its rebuild lock: Stop, Destroy, a
compare-and-swap repoint of `install_id`, Provision, and Start if it was meant to run — the same
ordering a Rebuild uses, so a player loses a restart, not the download. An automatic update's
swap waits while players are online (`SwapWaiter` re-checks every two minutes); an operator's
applies at once. A member counts as switched only once its node reports the pod on the new build
and settled where it should be (running, or stopped), not when its commands are queued
(ADR-226, protocol 21's `ServerStateChanged.install_id`); a crash there, or 45 minutes without
that report, fails it as switched but not started. Cluster members on per-server installs switch
together. Members, progress and
the swap job survive a control-plane restart and resume on the node's reconnect; desired state is
never changed, so every crash point converges through the existing reconcilers. The legacy
in-place update remains for one release, offered only when staging is refused for disk space.
Previous builds stay until an operator deletes them; reuse and retention are the next phase.

**Server** — the managed unit. What you start, stop, back up, and open a console on.
**Every server is a pod of one or more containers**, with exactly one marked primary.
Single-container servers are pods of one — there is no special case (ADR-017).

**Cluster** — a named group of servers sharing a cluster volume and a cluster ID. Servers
in a cluster remain independently startable; the cluster is shared state, not shared
lifecycle.

**Allocation** — a reserved `(ip, port, protocol)` tuple on a node. First-class rows, since
game servers are port-hungry and split across TCP and UDP. Only containers that declare
ports get them; sidecars are usually internal-only. A seed's ports are either independently
allocated — always the next free port in the node's range, never the seed's declared default,
since a node's range is the operator's statement of which ports work on that host (ADR-061) —
or derived from another port on the same container by a fixed offset, which Valheim's Steam
query port, hardcoded to `game_port + 1` with no way to configure it separately, is what
exists for (ADR-048). A base port and its offset siblings — including a same-number sibling on a
different protocol (Vintage Story's one number on both TCP and UDP) — allocate as one atomic group
(`store.AllocatePortGroup`, ADR-083), so a collision retries the whole group rather than stranding
one member with the other already claimed. An offset must be zero or positive, so a derived port's
number is never below its own base's — zero is the identity case a same-number sibling needs, and
anything negative would put the "base" above its own "derived" port (ADR-109). See conventions.md's
ports-and-allocations rules for the mechanism.

**A port number, once allocated, is claimed on every protocol, not only the one holding it**
(ADR-109) — two servers cannot land on the same number just because one asked on tcp and the
other on udp, and neither can one server's own two ports. The only exception is the
atomically-inserted same-number sibling group above; an operator's own pinned port is held to the
same node-range rule as a seed's declared default, since only an offset-derived port may
legitimately sit outside it. See conventions.md's ports-and-allocations rules for the enforcement.

**A node's port conflicts can be found and repaired from the Allocations page.** A conflict —
a number two unrelated servers both ended up holding, which the rule above no longer permits a
fresh allocation to create — can still exist from before the rule did, or from an operator's
own pin, or a race this project has since closed. `/allocations` groups every reservation by
node, with that node's clusters nested inside it the same way the fleet page groups server
cards (ADR-054's amendment); a node with a conflict shows which port numbers and offers
"Remap conflicting ports", which releases and reallocates only the losing side of each
conflict — the earliest-created holder of a number keeps it — and rebuilds those servers'
pods, sequentially, so the new numbers actually reach the running containers.

The `ip` in that tuple is the **bind** address — always `0.0.0.0` — and part of the row's
unique key. It is not a connect address, and was shown as one until ADR-065: a server's page
read `0.0.0.0:30055/udp`, which is correct about binding and useless to a player. What an
operator hands out is the *node's* address joined to the allocated port, resolved at render
time; a node whose address is not known yet shows the port alone rather than a host nobody
can reach.

**A container always publishes a port to itself**: host and container port are the same
number, because the game binds whatever the seed's command told it to bind and that value is
the allocated port. A seed whose image starts the server itself, and so never reads the seed's
command, has to be handed the port through env instead — Bedrock's `SERVER_PORT`. Getting this
wrong is silent: the server starts, logs nothing wrong, and refuses connections (ADR-061).

**A port may declare a fixed `container_port`, for the one case neither of those covers**
(ADR-150): an off-the-shelf image with no seed-controllable way to change what it listens on at
all, not through the command and not through an env var. Adminer's own standalone server always
binds 8080 regardless of what host port it is published under — the case a database-admin addon
(ADR-147) needs this for. `container_port` publishes the allocated host port to that fixed
number instead of to itself; unset, the ordinary rule above still applies. Found live: a real
FiveM server's Adminer addon showed as `running` and reachable per the container list, yet every
connection was refused, because the allocated host port was being published to itself and
nothing inside the container was listening there — the same silent failure shape ADR-061
describes, one layer further down the stack, where an image gives the seed no lever to pull at
all rather than the wrong one.

**Job** — a long-running operation with streamed progress: install, install update, backup,
restore, server move, agent update. One mechanism rather than six (ADR-021). A side-by-side
update adds two (ADR-191): the staged build's download (`install_stage`) and the build switch
(`install_swap`), the one job the control plane runs itself rather than dispatching to a node.

**An install stuck by a control-plane restart self-heals**, up to a bounded number of attempts,
and stays repairable by hand past that (ADR-106). `ReconcileInterruptedInstalls` (ADR-021,
ADR-101) leaves any install with at least one server still waiting on it ready to retry rather
than marking it failed outright — resuming is sound because SteamCMD's own
`app_update ... validate` reconciles a partial download in place (ADR-091). See conventions.md's
install-lifecycle rules for how the retry cap works and how dispatch (on the install's node
reconnecting, via `RetryStuckInstalls`) divides from this reconciliation. An install genuinely
reported failed by its agent — a real error, not an interruption — is never touched by self-heal
at all, only by the uncapped **Retry** action on `/installs` and on a crashed server's own page.

**An install `validate` calls healthy can still be wrong, and `/installs` offers a way out**
(ADR-142). Retry and self-heal both lean on SteamCMD's own `app_update ... validate` reconciling
a depot in place rather than re-fetching it (ADR-091), which is the right default and is not
infallible — a depot corrupted in a way `validate` does not catch reads as fine forever. **Force
clean** re-dispatches the same install with `InstallStart.force_clean` set, which tells
`Installer.Install` to wipe the directory before running any step even for a method that would
otherwise reconcile in place. Unlike Retry, it carries no state gate: it exists precisely for an
install the state machine still calls `Ready`, and is refused only while a job is genuinely
active on it. Deleting the install and letting it be recreated — ADR-091's own suggested
escape hatch — was never actually reachable for this case, since `DeleteInstall` refuses
unconditionally while any server still references it (ADR-018); Force clean is what that
suggestion needed and did not have until now. **Since ADR-191 it is "Reinstall side by side"**:
the fresh download goes into a staged build beside the live one and is swapped in like any
update, so the live files are kept until the new copy is verified, and it no longer refuses
while servers run.

**A steamcmd install can be checked for an upstream Steam update, manually or on a schedule, and
optionally updated automatically** (ADR-171). "Update install" was, until this, a blind trigger —
it always re-ran SteamCMD's own `app_update ... validate`, with no way to know beforehand whether
anything would actually be fetched. A new bounded request/reply on the agent control channel
(`CheckInstallUpdate`, never a `Job`) asks a node to compare two independent, best-effort
readings: a local read of `appmanifest_<appid>.acf` under the install directory (no container
needed — it is already on the node's disk), and a throwaway container running steamcmd's own
`app_info_print` for the "public" branch's upstream buildid (needs the node's real network path,
unlike seed authoring's host-side Linux-depot check). `internal/control/gameupdate.SteamChecker` —
a fourth background poller, shaped exactly like the backup scheduler — asks this of every steamcmd
install on a configurable interval (default 6 hours), records the result, and shows an "Update
available" badge on `/installs` regardless of whether an operator opted in to anything further.
It checks up to four nodes at once and one install at a time per node, and a check that fails
keeps the install's recorded build, which is the build's identity, while clearing the upstream
one, so a failure never reads as an update (ADR-214).
An install may additionally be opted into `auto_update`, in which case a detected update is
applied automatically through the exact same path the manual "Update install" button always
used — unless a server referencing the install is both running and, per its seed's own
`join`/`leave` player tracking, currently has someone online, in which case the apply waits and
is re-evaluated on the next check rather than bouncing an active session. A seed with no player
tracking at all is not held to that standard — there is no way to know, so it proceeds — an
explicit tradeoff, not an oversight. Since ADR-191 the poller stages the update whatever players
are doing, since staging is invisible to them, and this player gate is applied at swap time
instead. Scoped to `steamcmd`-method installs on a non-beta branch;
`download`/`extract`/`load_image` installs have no seed-declared version concept to check
against, and a beta branch has no verified way yet to check without risking the wrong build.

**A `download`/`extract`-method install can declare its own generic way to check for an
update, since it has no universal API the way SteamCMD gives a steamcmd install** (ADR-172).
`install.version_check` names a `kind` (`json`, walking a small dotted-path-plus-`[N]`/`[-1]`-index
expression, or `regex`, a single-capture-group pattern), a `url` templated the same way an install
step's own is, and an `editable: true` `variable` the extracted value targets — with an optional
`value` template, rendered with `.CheckValue` holding the raw extraction, for an API whose
extracted field is only an ingredient rather than a ready value. `web.FetchVersionCheck` runs this
as a plain outbound HTTPS GET from the control plane itself — unlike Steam's check, nothing here
needs to run on a node, so this feature added no wire protocol field at all. The URL is seed
content, so the fetch goes through `internal/shared/netguard`'s client, which refuses the control
plane's own host and every IANA special-purpose range at dial time (redirects and DNS rebinding
included), and its errors name the host only, never the rendered URL that may carry a templated
secret (ADR-177, ADR-179).
`internal/control/gameupdate.VersionChecker` — a fifth poller, fully independent of
`SteamChecker`'s own columns and due-list, since `SteamChecker.fire` already touches every install
on every tick — checks every install declaring `version_check` on its own configurable interval
(default 12 hours). Unlike Steam's ground-truth manifest read, "installed" here is only the control
plane's own memory of the last value it applied or first observed: the first check ever run
against an install records the server's own value of the managed variable as installed (ADR-199;
it took the upstream value until then, so a server already behind read as current), an ordinary check only
advances the recorded upstream value, and a fetch or parse error leaves both values exactly as they
were rather than zeroing them, since zeroing a memory-based value would erase something nothing
else re-derives. `/installs` shows the identical column shape for both mechanisms, mutually
exclusive per install.

**Applying a version-check update stages it beside the running server, exactly as a Steam update
is staged** (ADR-194, amending ADR-172). It used to rewrite the declared variable and rebuild the
server with the same install row re-fetched in place, so the server was down for the whole
download and a failed fetch left it with no files. Now `ApplyVersionCheckUpdate` renders the
install's steps with the variable set to the upstream value and stages a fresh build (never a clone:
a download or extract clears its directory first, ADR-091) through ADR-191's
`stageInstallUpdate`, recording that value as the staged row's `version_check_installed`. Nothing
is stopped and no server is written. Once the download is verified the swap writes the variable,
and the command it renders, onto the server — after Destroy, before the repoint — and provisions
the pod onto the new build: only a restart's downtime. A failed download leaves the variable as it
was and the server on the version it had. Promotion keeps the staged row's own
`version_check_installed`, so "installed" moves exactly when the server does. A manual apply swaps
as soon as the build is ready; the poller's automatic one stages whoever is online and its swap
waits for no player to be online (the gate moved from the poller to swap time, as Steam's did), and
Apply now, Cancel staged update and the per-install update lock all apply unchanged. Every staging
of a `version_check` seed (an Update, a Reinstall, a Rebuild onto a new recipe) records the
variable's value it was rendered with, so a swap never writes back a version inherited from the
build it replaces. A staging a control-plane restart interrupted is re-dispatched with that recorded value too, never the server's own (which still names the old version), and is failed instead when the seed's install recipe changed in the meantime. A download build a swap replaces is **not** kept for rollback: rolling back
would put the old files under a variable that names the new version, so it is offered neither
rollback nor pin and is removed once its grace period has passed, whatever the retention setting.

**Both mechanisms' badge and action also surface on the server they belong to, not only on
`/installs`** (ADR-173). A server's own page resolves the same `SteamCMDCheckTarget`/
`VersionCheckTarget` scope and renders the same "Update available" wording next to its other
job-status banners (a failed install, a seed that has moved on) — reusing the identical
`POST /installs/{id}/update`/`.../apply-version-update` routes rather than a server-scoped
duplicate, with the operator sent back to the server's own page on success
(`origin=server`+`server_id`, the same convention the Retry-install button already used).
`Install.UpdateBadgeTitle`/`VersionCheckBadgeTitle` live on `store.Install` itself for this
reason, so both pages read one string rather than two that could drift.

**An install-update failure naming a SteamCMD app "state 0x6" after the job is a symptom, and
SteamCMD's own log names the cause** (ADR-189, correcting ADR-173). SteamCMD writes
`StateFlags`/`UpdateResult` 6 into `appmanifest_<appid>.acf` on a failed update and reads that
stale state back on later attempts. On this project's production fleet the cause turned out not to
be disk space at all but Steam refusing anonymous access to a depot's manifest (`'Access Denied'`
in `content_log.txt`, reported by SteamCMD as "No connection") — something no re-download fixes.
**Every steamcmd run now keeps that evidence**: `RunOnceSpec.Collect` copies the tail of
`/opt/steamcmd/Steam/logs/content_log.txt` and `stderr.txt` out of the exited container before it
is removed (a copy, not a bind mount, so the image's own tree is untouched and stays runnable as
any uid), the agent reads the manifest, and both travel on the job (`InstallProgress.steamcmd`,
protocol 17; `jobs.steamcmd`). The diagnosis is classified from the log first
(`internal/shared/steamstate`), with StateFlags as best-effort secondary context, and `/jobs`,
`/installs` and a server's failed-install banner show the cause, the raw values, and the log
behind a disclosure. **A reinstall** (ADR-142's Force clean) helps only when the cause is one a
fresh download gets past; for Access Denied or Invalid platform it fails the same way, so its
confirmation says so and a stuck install does not suggest it. A bare `Missing configuration` is not
one of those: it is as often a transient upstream failure as a depot mismatch, so it reads as
possibly transient with Retry first, and the agent's own retry spans several minutes to absorb it
(ADR-205). Since ADR-191 it builds beside the
live files, so a failed reinstall no longer leaves servers with nothing.
**An Access Denied on the installed build's own manifest is not a closed depot** (ADR-197): an
update in place or on a clone asks for the manifest the files came from, and Steam refuses an
anonymous login one the publisher has moved to a non-public branch, while the new build downloads
fine. Found live on Valheim; such a failure says a fresh download works, and the next staging
downloads fresh instead of copying the old files again. The lineage remembers it (ADR-210): every later
update of that game on that node downloads fresh, so a publisher that keeps moving old builds off
the public branch costs a full download per update instead of a failed attempt and a six-hour
backoff.

**A failing install backs off instead of being re-attempted forever** (ADR-189, amending ADR-171).
The update poller used to re-trigger a failed install on every check, stopping its servers for up
to 45 seconds each time before SteamCMD failed again within seconds. Every install failure now
counts against `installs.consecutive_failures` and opens a window (`next_auto_attempt_at`) of 6,
12, then 24 hours; a fourth failure stops automatic attempts and the install reads **stuck** on
`/installs` and the server page, with Retry (and Force clean, where it can help) as the recovery.
The poller keeps running the read-only check for a failed install so its badge stays current, but
never dispatches one whose window is open, which is stuck, or whose failure predates backoff;
`TriggerInstallUpdate(ctx, id, automatic)` refuses such an automatic attempt itself before stopping
anything, while a manual click always proceeds. Success, and an operator's Update, Retry or Force
clean, reset the count. Since ADR-191 a failed staging counts against the live install it was
staged for, so the same windows apply, and an attempt no longer stops anything in the first place. The stuck state is a badge, not part of the fleet's "needs attention"
rollups: ADR-143's `Stuck()` is about a *server's* desired and observed state, and a server on a
stuck install is usually running fine on its old files.

**An install job's completion provisions before it restarts anyone waiting on it** (ADR-126).
`handleInstallProgress`'s success case reconciles (provisions whatever needs it) before restarting
whoever ADR-106's `AddJobServerRestart` recorded — order that matters when a Rebuild triggered the
job, since `reprovisionServer` destroys a server's pod *before* dispatching the install its new
seed needs, leaving it with zero containers by the time the job succeeds. Restarting first sent a
bare Start racing ahead of the Provision that would have created something to start, failing
silently with `ErrPodNotFound` and leaving the server `offline` with `Desired` stuck at `running`
**permanently** — the reconcile that ran afterward made it look already-settled to the next page
load, so nothing else would have corrected it. Provisioning first closes the race. See
conventions.md's job-lifecycle rules for the full incident account, including why the fix is a
no-op for install-update and restore.

**The fleet page's reconcile-on-load is the safety net, and only for whoever can act on a server**
(ADR-035, ADR-179). Loading `/` or `/servers` still finishes provisioning a server with no
containers whose install is ready — but only for servers the requester holds `servers.lifecycle`
on, and never one a rebuild currently holds, since that reconcile writes config files and
dispatches Provision. A resource-scoped Viewer's page load, and every live re-render of their tab,
does no node work. The ordinary trigger remains the install job's own success
(`ReconcileInstall`, ADR-059).

**A server left `Desired: running` survives a host reboot in the database, but nothing brought
it back until now** (ADR-013, ADR-140). ADR-013 promised this from the day restart authority
moved to the agent — "a host reboot brings servers back through ordinary desired-state
reconciliation rather than a second, separate mechanism" — and no code path ever did it. Docker's
restart policy is `no`, so a container stopped by anything other than the agent's own graceful
path (a host reboot chief among them) stays stopped; a freshly-adopted agent assumes desired
matches whatever it finds running (ADR-012), so nothing on either side ever asked the control
plane to restart it. `Hub.applySnapshot` is the one point every server's `Observed` column for a
reconnecting node holds its fresh, post-reconnect value at once, so `ReconcileRunState` runs
there: for every server whose `Desired` is running and whose freshly-recorded `Observed` is
`offline` or `crashed`, it dispatches the same Start an operator's own button click would.
Deliberately narrower than the drift condition `serverView.Drifting()` already renders
per-server — `installing`, `starting`, `stopping` and `degraded` are all excluded, since each
already has its own owner (an install job, an in-flight command, or the agent's own crash-loop
backoff for a sidecar) that an unconditional Start would race against rather than help. Wired the
same way `RetryStuckInstalls` is (`hub.DesiredStateReconciler`, satisfied by `*web.Server`, set
once from `cmd/yggd`): a hub with none simply does not reconcile run state, and a failure here is
logged and left for an operator to retry by hand, since a server left down is still visible as
drift on its own page.

## Storage layout

```
/var/lib/yggdrasil/installs/<install-id>/                # game files, mounted read-only, refcounted
/var/lib/yggdrasil/servers/<server-id>/                  # per-server writable state (the primary's)
/var/lib/yggdrasil/servers/<server-id>/volumes/<role>/   # a sidecar's own named volumes (ADR-019)
/var/lib/yggdrasil/clusters/<cluster-id>/                # shared cluster volume
/var/lib/yggdrasil/backups/
/var/lib/yggdrasil/agent/                                # agent binary, certs, bootstrap state
```

An install is mounted **read-only** into every server that references it. Paths the game
must write to are bind-mounted over the read-only layer from the server's own directory:

```
/var/lib/yggdrasil/installs/ark-asa-1/                  → /game                  (ro)
/var/lib/yggdrasil/servers/<uuid>/saved/                → /game/ShooterGame/Saved (rw)
/var/lib/yggdrasil/servers/<uuid>/config/               → /game/.../Config        (rw)
/var/lib/yggdrasil/clusters/<uuid>/                     → /cluster                (rw)
```

Docker handles nested bind mounts natively, so this needs no overlayfs and no privileged
mounts. Seeds declare which subpaths are per-server writable. They are the primary's; a sidecar sees its
own volumes, plus, read-only, any writable path it names in `mount_writable` (ADR-242) — a
second map server of the same game reading the settings files the primary is given.

Some games offer native equivalents — ARK's `-AltSaveDirectoryName` separates saves within
one install without any mount trickery. Seeds can use either mechanism; the bind-mount
path is the general fallback that works for games offering nothing.

**Installs are never backed up.** They are reproducible from the seed, and excluding
them keeps backups proportional to actual game state rather than to disk footprint (ADR-023).

**Every directory has an owner that removes it** (ADR-088) — before this, none did, so a fleet
with a scheduled backup (ADR-045) accumulated archives indefinitely and installs had no deletion
route at all. One agent-side command, `ReclaimData`, frees a server directory, an install
directory, or a backup archive, shaped like `DeleteClusterVolume` (ADR-066) since none of these
sit inside the per-server file sandbox (ADR-033). Deleting a server frees its directory and its
archives, a move frees the source node's copy, deleting an install frees its files once nothing
references it, and the scheduler prunes archives past `backups.retention_days` — never a server's
or cluster's newest, which is kept however old it is (ADR-214).

**Which install has an owner depends on whether it is shared** (ADR-096; conventions.md's
ownership rule, backed by `resolveInstall`/`releaseInstall`, states the same distinction). A seed
declaring `shared: false` gets a new install per server that nothing else can ever reference, so
its lifetime is that server's and it is removed with it — on delete, on a move (the install does
not travel, so the source's copy is immediately unreferenced), and on a failed creation. A
*shared* install at refcount zero is deliberately kept as the cached depot the next server from
that seed reuses, staying on `/installs` with its server count reading zero rather than being
removed. The distinction was missed when the list above was drawn up, and a per-server install
stranded 19 GB on every ordinary delete before it was added. Since ADR-192 a ready per-server
steamcmd build is kept as a library build when its server goes, and removed by retention rather
than at once; a shared build the seed's recipe has moved on from goes to the library too.

Reclamation is best-effort: a pre-protocol-4 agent ignores `ReclaimData`, so a caller logs the
failure and still deletes the row rather than refusing — the cost is an orphaned directory an
operator can still remove by hand. Ordering follows whichever check can still refuse: a server's
archives are listed and reclaimed before the row that would cascade them away, while an install's
row goes first, since reclaiming before a refused delete would wipe a still-mounted install. The
agent's own startup sweep, run after adoption, is equally narrow — only a one-shot
installer (ADR-057) that has exited or that carries this node's id (a sweep runs before this process
starts any, so a running one is the dead process's) and an unattached pod network, never a container the control plane simply
didn't mention (ADR-031). See conventions.md's ownership-and-reclamation rules for the full
statement.

The block above is a node's layout, under the *agent's* `data_dir`. The *control plane's* own
`data_dir` is a separate tree:

```
/var/lib/yggdrasil/pki/ca.{crt,key}          # mTLS certificate authority (ADR-028)
/var/lib/yggdrasil/pki/signing.key           # binary-signing key, a distinct trust role (ADR-040)
/var/lib/yggdrasil/pki/settings.key          # encrypts secret settings at rest (ADR-181)
/var/lib/yggdrasil/pki/device.key            # seals sign-in device cookies (ADR-181)
/var/lib/yggdrasil/pki/ssh.key               # signs in to seed scripts' SSH hosts (ADR-253)
/var/lib/yggdrasil/agent-binaries/<sha256>/  # signed agent binaries, content-addressed (ADR-040)
/var/lib/yggdrasil/binary-archive/<channel>  # one saved yggd build per release channel (ADR-056)
/var/lib/yggdrasil/yggd.db                   # SQLite (ADR-005)
```

## Execution model

All game servers run in containers (ADR-010). The `Runtime` interface is retained as a seam
with one implementation, which targets the Docker Engine API rather than Docker specifically —
any daemon speaking that API works, and the conformance suite is what defines "works"
(ADR-030):

```go
// Runtime executes and supervises pods on the local host.
// Implementations must be safe for concurrent use across different server IDs.
type Runtime interface {
    Provision(ctx context.Context, spec PodSpec) error
    Start(ctx context.Context, spec PodSpec) error          // dependency-ordered, health-gated
    Stop(ctx context.Context, spec PodSpec, stop StopSpec) error
    Kill(ctx context.Context, id ServerID) error
    StartContainer(ctx context.Context, id ServerID, role string) error
    Attach(ctx context.Context, id ServerID, role string) (Console, error)
    Exec(ctx context.Context, id ServerID, role string, cmd []string) ([]byte, int, error)
    RunOnce(ctx context.Context, spec RunOnceSpec, out io.Writer) (int, error)
    Stats(ctx context.Context, id ServerID) (map[string]Stats, error)
    Status(ctx context.Context, id ServerID) (PodStatus, error)
    Destroy(ctx context.Context, id ServerID) error
    Adopt(ctx context.Context) ([]PodStatus, error)         // rebuild state from labels (ADR-012)
    Events(ctx context.Context) (<-chan Event, error)       // exit watching beats polling
    ReapOrphans(ctx context.Context) (OrphanReport, error)  // startup leftover sweep (ADR-088)
    LoadImage(ctx context.Context, tarPath string) (ref string, err error)  // op: load_image (ADR-155)
    Endpoints(ctx context.Context, id ServerID, role string, port uint16) ([]string, error) // ADR-216
    StartInstance(ctx context.Context, spec PodSpec, role string) error                  // ADR-247
    StopInstance(ctx context.Context, id ServerID, role string, stop StopSpec) error     // ADR-247
}
```

`Start` and `Stop` take the full `PodSpec` rather than an id, because after an agent restart
container labels carry identity only, never configuration (ADR-012) — the dependency graph
must arrive fresh on every call. The five widenings past the original lifecycle set each
carry their own ADR: `Exec` (ADR-042), `RunOnce` (ADR-057), `ReapOrphans` (ADR-088), `LoadImage`
(ADR-155), `Endpoints` (ADR-216, where a container port can be dialled from the host, for a
tunnel). `RunOnce`, `ReapOrphans` and `LoadImage` are, like `Adopt`, not addressed by server
id at all — what each acts on is not one pod: a throwaway container, the node's own runtime
leftovers, and the node's own image store, respectively.

`PodSpec` carries one or more `ContainerSpec` entries, their dependency edges, mounts, and
allocations. Console attach and stats are role-addressed because a pod has more than one
container to look at.

**A container whose start fails is recreated** (`retryStart`): the agent removes it, creates it
afresh from the spec and tries once more, recreating it again if that fails too, so the container
left behind has never had a start fail on it. A start that failed partway (a host port still held
by a pod being torn down) left a container's networking half set up, and the daemon reused it on
every later start: seen converting a Dune battlegroup, whose Sietch then could not resolve its
database. A container holds nothing of its own that matters, since a pod's state is in its mounts.

**Graceful stop is game-specific.** Most game servers want a console command (`stop`,
`quit`, `exit`) rather than a signal, and losing that distinction corrupts world saves.
`StopSpec` carries `{ConsoleCommand, Timeout, ThenSignal}`: write the command to the primary
container's stdin, wait, escalate to SIGTERM, then SIGKILL.

**A seed can also stop its game over RCON** (`stop.rcon`, ADR-211), for a game that reads nothing
from stdin and does not save on a signal — ARK Survival Ascended under Proton, verified live. The
control plane renders the server's own RCON port and password into `StopSpec.rcon` (protocol 19);
the agent sends the commands to that port on its own host, waits for the exit, and only then falls
back to the console command and the signal.

**The `StopSpec` rides on the stop command, exactly like the `PodSpec` above, and the agent keeps
no copy of it** (ADR-129) — a cached copy here once silently overrode the real spec (populated
from `runtime.DefaultStopSpec()`), so every seed's graceful-stop command went unused in favor of a
bare SIGTERM until the cache was removed. See conventions.md's rule against caching what a
per-command message already carries.

## Pods

Every server is a pod. Most are pods of one; the mechanics below apply uniformly.

**Networking.** Each pod gets a private bridge network named `ygg-pod-<server-id>`, with
each container aliased by its role. The game reaches its database at `postgres:5432`. Only
containers declaring ports publish to the host. A shared network namespace was considered and
rejected — it prevents restarting a sidecar without the primary and turns sidecar port
collisions into an operator problem (ADR-019).

**Start order.** Containers declare `depends_on` with a `started`, `healthy`, or `completed`
condition, plus an optional healthcheck. The agent starts in topological order, waiting on
health gates, and fails the pod with a clear reason on timeout rather than letting the game
crash-loop against an unready database.

**A container can run to completion instead of staying up** (`once: true`, ADR-156) — a
database schema tool, not a persistent service. It is re-run on every `Start`, including a
primary's own crash-loop restart, which calls the full `Start` rather than restarting one
container in place — not merely the first time the pod is ever provisioned, so it must be
idempotent by its own nature. A dependent gates on it finishing, rather than merely starting
or becoming healthy, with `depends_on`'s `completed` condition; unlike `healthy`, which is
accepted against a target with no healthcheck at all and simply times out, `completed` is
validated strictly — its target must declare `once: true`, since waiting for an ordinary
persistent container to "complete" is never something a seed author could have meant. `once`
may not be combined with `primary`: a clean primary exit already ends the server, so a
one-shot primary would not sit correctly exited the way a one-shot sidecar does.

**Stop order is the reverse**, and gets the primary first: graceful-stop the game so it
flushes its writes, *then* tear down the database. The opposite order loses saves.

**Sidecar failure.** A crashed sidecar is restarted with backoff. Exceeding the crash-loop
threshold puts the pod in `degraded` — the primary may still be running, but the server is
not healthy, and that is operationally distinct from both `running` and `crashed`. **A `once`
container's clean exit is exempted from all of this** — it is success, not a crash, and must
never degrade the server for having happened; a non-zero exit is not exempted; it retries and
eventually degrades exactly like any other sidecar failure (ADR-156). Traced against a real
bug rather than designed preventively: before this exemption, every sidecar exit — clean or
not — became the same "sidecar unhealthy" event, and degraded is sticky, so a database schema
tool succeeding at its one job would have degraded the server permanently.

**Sidecars are observable, not independently controllable** (ADR-022). Their logs and
resource stats surface in the UI behind a container selector on the console view; they have
no independent start/stop. The pod owns the lifecycle, so the dependency graph cannot be
violated by hand.

## Clusters

A cluster gives its members a shared volume and a cluster ID. The seed declares how the
game consumes both — for ARK, a `-clusterid=` argument and a `-ClusterDirOverride=` path
pointing at the mounted shared volume.

Cluster members are peers: independently startable, each with its own console, allocations,
configuration, and backups. Fan-out operations ("restart every map") are a convenience over
the members, not a lifecycle the cluster owns.

**Clusters are node-local in v1**, since the shared volume is a local directory. The volume
is nonetheless modeled as a storage backend (`local` now, `nfs` or similar later) with the
cluster's node binding nullable, so cross-node clustering becomes a new backend rather than a
schema change (ADR-020).

Clusters are a first-class `clusters` table with a globally-unique name (ADR-037) and a
recorded `seed_id` naming the game they are for (ADR-102) — the fact everything else about
clusters turned out to need. **A cluster is created from `/clusters`, on its own**, before any
server joins it: a name, a seed filtered to those declaring `cluster.supported`, and a node.
Creating one writes only the row; the shared volume is a directory `ensureMountSources` creates
when the first member's containers are actually built (ADR-018), and the page says so rather
than implying the volume already exists. A cluster's own page has an **Add server** button on its
Members card that opens a chooser: create a new server (the same form for the cluster's game,
already joined to it and aimed at its node, `?seed=&cluster=&node=`, shown only to someone who may
create servers), or add an existing *eligible* one. Each member card carries a leave button for
someone who may manage members; the host or services server is offered only once it is the last
member. A cluster created before its game was recorded takes its members' game. A server joins from a dropdown listing every cluster
for the seed it is being created from, each option naming its node — a mismatch is refused with
a message naming the right node — and an existing server joins or leaves from the cluster's own
page or from `/clusters`, both offering a select of *eligible* servers: same seed, same node,
not already in a cluster.

`/clusters` lists every cluster with its node and members; `/clusters/{id}` is the cluster
itself (ADR-080) and is where one is managed (ADR-066): rename it, add or remove a member, back
it up, set its schedule, or delete it. It needs no new query beyond the eligible-member list —
the same data the list already gathers for every cluster, gathered for one — and shows its
members as the same art cards the fleet uses, since a cluster's members are peers with their own
pages. Its section tabs — Overview, Settings, Files, Access, each gated on its own permission
the way a server's are (ADR-187) — reach `/clusters/{id}/settings` and `/clusters/{id}/files`
(ADR-105), its values and its shared volume, the two things that exist at the cluster level
rather than on any one member; they used to sit in the overview's overflow menu, with no way
across between them.

Every operation there is guarded by something the schema does not enforce, because
`servers.cluster_id` has no foreign key: deleting a cluster is refused while it still has
members (the row would otherwise vanish underneath every one of them, still mounting its
volume), and while a cluster backup or restore is in flight. Removing a member clears the
column *and* rebuilds that server's pod, since the `/cluster` mount and `-clusterid=` argument
are fixed into the container at create time and the column alone changes nothing the game sees.

**A cluster also carries `variables` and `settings`, the same shape a server's own stored
values take, and every member uses them by default** (ADR-103, reworked by ADR-202). A cluster
stores only the names whose value differs from the seed's default, so a name it never changed
keeps following the seed (a seed update still reaches the members); a member's own values win
name for name. One function, `storedFor` (`composeStored`), composes the two layers and every
place that builds a server's resolved variables and settings routes through it — the pod spec,
config files, the connect block, a backup's hooks, an install update, settings import's
comparison. A control the seed marks **`per_server`** (ARK's `map` and `session_name`) is
inherently one server's own: the cluster page does not offer it, a cluster never stores a value
for it, `composeStored` ignores any cluster value for it, and a clustered server always keeps
its own.

`/clusters/{id}/settings` has no tick boxes: every control shows its value (the cluster's, else
the seed default), and a save stores what differs from the seed default. An optional setting
posted at its default is not stored unless the cluster already stores it, since storing it would
make it present and write it into every member's config. A member's own Settings page is where
one control is overridden: a presence-only `manage_<name>` checkbox — checked means this
server's own value wins and is written to its own row, unchecked means the name is left out of
that row and the server follows the cluster. `cluster_default` (ADR-112) is now inert, still
accepted so published seeds keep loading: nothing needs to be pre-seeded when the cluster's
values apply by default. Saving a cluster's values rebuilds every member
sequentially — the same shape a seed rollout already uses (`handleRebuildSeedServers`) and for
the same reason: five maps rebuilding on one node at once turns a routine change into a
coordinated outage — and an offline node or a failed rebuild is reported by name rather than
silently dropped.

**Joining a cluster, and the one-time normalization, drop only overrides that change nothing**
(ADR-202). A server created standalone stores every value, so after joining it would override
the cluster on every name. `planMember` (Rule J) reduces its own maps: a `per_server` name is
always kept; a setting is dropped when it equals what the cluster would give it (the cluster's
stored value, else the seed default, with the same presence); a variable is dropped only when
the cluster itself stores the same value, so a variable equal to the seed default never starts
following a cluster value later. `planPreservesConfig` checks that the rewrite resolves exactly
as before and a failing plan is not applied. A join persists membership and the rewrite in one
transaction before the rebuild. Existing members are reduced once by `NormalizeClusterInheritance`
at startup (migration 00046's `clusters.inheritance_normalized`, set per cluster in the same
transaction as the rewrite, so it never re-runs over an override an operator ticked on purpose);
it rebuilds nothing. One consequence worth knowing: an optional setting is present or absent, so
a standalone server joining a *new* cluster keeps its optional settings pinned until the cluster
stores the same value — existing clusters, which hold their frozen values, normalize fully.

**Joining a cluster at creation starts from full inheritance, not a snapshot of whatever the
creation form happened to show.** The creation form has no per-control toggle of its own — adding
one to every field on a form that can already run to dozens of controls would trade a default
nobody wants for a decision on every field — so `clusterCreationOverrides` decides by comparison
instead: a resolved value equal to what the server would inherit (the cluster's own value for a
name it manages, the seed's default otherwise) is left off the new row entirely, and only a value
that genuinely diverges — ARK's `map`, chosen differently per member — is stored. A server created
into a cluster therefore opens its Settings page with nothing pinned to itself except what
actually needed to be.

**A cluster can run some of a seed's containers once, on its host** (ADR-228). A seed lists them
under `cluster.services` (a Dune battlegroup's database, brokers and director); the cluster's
host, the member with ordinal 0, runs them and every other member's pod leaves them out, with
their ports, their add-on tabs and any `depends_on` edge naming one. Each member holds an
ordinal, the lowest number free when it joined (`servers.cluster_ordinal`), which templates read
as `.ClusterOrdinal`, so a seed derives a per-member identity rather than asking for one. The
host leaves last: it can be neither removed nor deleted while other members remain, since the
services' data lives in its volumes, and it is not reassigned. A server outside a cluster runs
every container, so a standalone server of such a seed is unchanged.

**A seed can put its cluster's members on one network** (`cluster.network: shared`, ADR-228).
Each member's pod joins `ygg-cluster-<cluster id>` instead of its own `ygg-pod-<server id>`
(ADR-019), with containers aliased by role as before, so a member reaches the services its host
runs by the same names it would use inside one pod (`postgres`). The control plane sends only a
flag (`PodSpec.cluster_network`, protocol 22) and the agent derives the name from the pod's
cluster id; the network goes with the last member's Destroy, and the startup reap removes one
nothing references. A node below protocol 22 would keep the pod private, so making a server a
member of such a cluster there is refused, naming the agent update. Seeds without the field, ARK
among them, keep private pod networks.

**Such a cluster shares its members' secrets and orders their lifecycle** (ADR-228). A new cluster
of a seed with services generates its secrets itself; its first member, the host, gives the cluster
its own values (its generated ones win, since its services' data was made with them), and a later
member drops its generated values to inherit the cluster's. Starting a member starts a host nobody
has asked to run first; stopping or killing the host asks first and stops its running members before
it; after a reboot hosts are started before members.

**A cluster's services can run on a server of their own** (ADR-230). A seed naming one of its
services as `cluster.services_primary` gives its cluster a services server: a member flagged
`servers.cluster_services`, with no ordinal, whose pod runs the services and nothing else, that
container its primary (named `primary` on the wire, so nothing may reach it by name). Every other
member, the first included, runs only the game, so restarting or rebuilding one touches nothing
else. `partOf` decides what a server runs (everything, the game only, the services only), and
every rule above that names the host applies to whichever member runs the services. Creating a
cluster of such a seed creates its services server, `<cluster> services`, on the cluster's node.
Its page lists the pod's containers in sections, required services in start order, then the shared maps, then the add-ons (ADR-265), so what the battlegroup needs is not lost among its maps and side-cars.

**A cluster's members can share a writable directory and take turns starting** (ADR-240). A
writable path with `scope: cluster` is mounted from the cluster's volume
(`.ygg-shared/<from>`) for every member instead of each server's own directory, for something the
game downloads into its install that every member needs one copy of (ASA's mods); the cluster
backup leaves it out unless `backup.include` names it, and a member's own backup never has it.
`cluster.serial_start` starts the members on their node one at a time: the agent holds a cluster
start turn from a member's start until it leaves `starting`, and another member's start, a crash
restart included, waits in `starting` for it (protocol 23, `PodSpec.serial_start`).

**A cluster's page shows the game servers its host runs for everyone, and the ports it holds for
servers started on demand** (ADR-229). A seed lists, under `cluster.shared_servers`, the services
players join (a Dune battlegroup's Arrakeen, Harko Village and Deep Desert); each is a card beside
the members with its state, address and host, leading to that container's console on the host. A
seed's `cluster.on_demand` reserves, on whoever runs the services, one run of consecutive ports per
server the cluster may start on demand, under the role `on-demand`: allocated after the pod's own
ports, best-effort, shown as one line rather than a row each.

**A cluster can start those servers itself, one container each** (ADR-247). A seed's
`cluster.on_demand` names a template `container` and a `wanted` tool whose list, keyed, is the
servers wanted now (Dune's stand-in for Funcom's operator records the maps the director asks for).
Whoever runs the services gets one instance of the template per row, in role `<container>-<slot>`
on the lowest free slot of the reservation, its templates reading that slot's ports under the
reservation's names and the row as `.Instance`. `ondemand.Watcher`, the seventh poller, reads every
wanted list every ten seconds and calls `ReconcileOnDemand`, which records each instance in
`server_instances`, starts a new row's (`InstanceStart`, protocol 26), stops a gone row's, an exited
one's or one never reported (`InstanceStop`, SIGTERM then 120 seconds), backs a failing row off, and
forgets them all when the server stops; a rebuild's Destroy clears them too. Every pod spec of that
server carries its instances, marked `ContainerSpec.instance`; the agent's Provision and Start skip
them, Stop takes them down first, and an instance's exit never restarts it, degrades the server or
moves its state. Its container is labelled `ygg.pod.instance` at label schema 2, so an older agent
still adopts every ordinary container. The cluster page shows each as a card beside the shared
servers, leading to its console. The template itself runs nowhere.

**A cluster's members can be rebuilt or updated together from its page** (ADR-241). Its ⋯ menu,
and a banner when a member is behind its seed or a member's install has an update available, offer
**Rebuild all members** (`servers.rebuild` on the cluster) and **Update game files**
(`installs.manage`). Rebuild calls each member's own rebuild in turn, the member running the
services first (`rebuildMembers`, which the cluster settings save uses too); Update stages the
install update once per distinct install the members run on (`updateMembersGame`), so a shared
install is downloaded once and its swap moves each server over with a restart (ADR-191). A member
that could not be rebuilt or updated is named with why.

**The shared volume is deleted only if explicitly asked for**, as a separate checkbox on the
delete, since it is a different loss from the row — for ARK it is every character ever
transferred between those maps. It travels as its own `DeleteClusterVolume` command rather than
a file operation: the file sandbox is rooted at one server's directory and a cluster volume
lives outside every such root (ADR-033). A cluster moves between nodes as a whole, with every member
(ADR-263, "Moving a server to another node" below).

## Zero-downtime updates

Updating Yggdrasil must never stop a running game server. This is a first-class requirement and
constrains the agent's design more than anything else.

### The agent holds no authoritative local state

Every container is labelled at creation:

| Label | Purpose |
|-------|---------|
| `ygg.managed` | Marks the container as Yggdrasil's, so nothing else is ever touched |
| `ygg.server.id` | Server UUID — the join key back to the control plane |
| `ygg.node.id` | Guards against a misconfigured agent adopting foreign containers |
| `ygg.pod.role` | `primary`, or the sidecar's role name |
| `ygg.pod.primary` | Boolean; marks the primary container, read independently of `ygg.pod.role` at adoption |
| `ygg.install.id` | Referenced install, if any |
| `ygg.cluster.id` | Cluster membership, if any |
| `ygg.seed.id` / `ygg.seed.version` | What produced this container |
| `ygg.pod.instance` | Marks an on-demand instance (ADR-247); written only on one, at schema 2 |
| `ygg.schema` | Label schema version, so future agents can migrate old containers |

On startup the agent enumerates labelled containers and rebuilds its world from them —
running pods, their member containers, states, and allocations. There is no local database
and no state file whose loss matters (ADR-012).

What labels cannot carry -- dependency edges, mounts, readiness and crash rules, a `once` flag --
the control plane resends on every reconnect: each seed-driven server the node reports up gets its
current pod spec as a Provision, which on an existing pod replaces the agent's cached spec and
changes nothing else (ADR-207). Without it, the first crash restart after an agent update would run
on the label reconstruction.

Install directories are *data*, not state: the control plane stays authoritative for "install
X exists on node Y at version Z," and any manifest on disk is an integrity check, never
authority.

Console scrollback is rebuilt from Docker's own container log buffer on each attach rather
than persisted by the agent; nothing here is a record the agent is responsible for keeping.

### Restart authority sits in exactly one place

Containers are created with Docker restart policy `no`, and the agent drives all restarts.
The agent itself runs under systemd with `Restart=always`. Splitting authority between
Docker's policy and the agent's crash-loop detection produces servers where neither component
agrees on whether they should be up (ADR-013).

### Agent updates are pushed from the UI

Built in phase 7 (ADR-040, ADR-041). On `/updates`'s Agents section (there is no separate
`/agent-binaries` page — ADR-056 folded it in), an operator either fetches a `ygg-agent` build
straight from the public releases repo (`arasoi/yggdrasil-releases`) for a chosen channel and
architecture, or uploads a custom/patched build directly (ADR-055) — either way, the control
plane signs the digest with its own key — separate from the mTLS CA, since signing artifacts and
issuing node identity are different trust roles (ADR-040) — and stores the bytes
content-addressed by sha256. A fetched binary is verified against that release's published
checksum before signing, the same checksum-only trust `yggd`'s own self-update already uses
(ADR-044); CI never holds a signing key either way. The same page's Nodes table (and, as a
shortcut, each row of the Nodes page) shows an "Update agent" button once a registered binary
for that node's architecture is genuinely ahead of what it runs — ordered by
`version.Compare`, not merely different, so a registered binary that is *behind* a node is
never offered as an update (ADR-056).

Clicking it dispatches `UpdateAgentStart` over the node's existing stream; the agent fetches
the bytes itself over a dedicated `DownloadAgentBinary` RPC on the same authenticated
connection (ADR-041 — not a separate HTTP endpoint, since only the gRPC listener is guaranteed
reachable from a node host), verifies the digest and the control plane's signature against the
public key pinned at enrollment, writes the new binary alongside the current one, and
atomically renames it into place. Since protocol 16 the signature it checks binds the digest to
the version the binary is offered as and to the agent's own architecture
(`internal/shared/binsig`, ADR-183), made fresh at dispatch; the stored bare-digest signature
still rides beside it for agents older than that. It then drains — stops accepting new lifecycle commands,
waits for whatever is already queued to finish, closes its stream cleanly — and exits zero.
systemd's `Restart=always` brings the process back up; it *reconnects* with its existing
certificate (no re-enrollment: identity persists on disk across the restart) and adopts its
pods from container labels exactly as any other restart does (ADR-012). Containers are
untouched throughout; console viewers see a brief reconnect. The previous binary stays on disk
at `<path>.previous` for manual rollback. A job with no successful terminal message of its own
(the process that would send one exits first) resolves when the control plane sees the node
reconnect reporting the new version, or fails after 5 minutes with no such reconnect.

Proven end-to-end against a real control plane and a real agent process, including the failure
path (a tampered checksum is rejected before anything is installed) — see
`internal/integration/agent_update_test.go`. N-1 compatibility now has a **real** range to mean
something against, which it did not when this was written: ADR-077's install-steps work took the
negotiated protocol to 2 while `MinProtocol` stayed 1, so a protocol 1 agent genuinely exists as
a case rather than a hypothesis — it ignores `InstallStart.steps`/`.image` and reads the older
method/url/archive/filename/app_id fields a current control plane still writes alongside the steps.
That pairing is now proven against **real older binaries**, not only against constructed ranges.
`hack/n1-check.sh` walks `version.go`'s own history for the last commit that shipped each
protocol below the current one, builds an agent from each in a git worktree with that commit's
own `VERSION`, and pairs all of them with a current control plane at once. Every protocol from
the floor up negotiates its own version rather than the newest, and every one is flagged as
behind in the UI.

`internal/integration/n1_compat_test.go` keeps its constructed ranges and is not superseded by
this: it can pose a peer *newer* than this binary, and one too old to overlap at all, neither of
which any checkout can produce. What it cannot do is prove that an agent somebody actually
shipped still works, which is the half the script covers.

### `yggd` watches its own release channel and can self-update

`yggd` has no control plane above it, so the agent's signed-fleet-update mechanism above does
not fit it — there is nothing to hold a separate signing key and push a verified binary down.
Instead, an operator opts a running instance into update awareness by setting
`update_channel: develop|qa|main` (empty and disabled by default). The `/updates` page checks
every channel's GitHub release — cached in memory for an hour, checked on page load rather than
by a background poller (the same on-demand philosophy the "Seed-driven provisioning is
reconciled on page load" section below already uses) — and lists all three with the version each
publishes, for both binaries, marking the one this instance watches. The page says when it last
looked and carries a **Check now** button that drops the cache, since an hour is exactly the
wrong TTL in the moment after publishing a release; every other timestamp on the page is a
release's own publication time, which reads like freshness while saying nothing about how old
the answer is. An **Update now** button
appears on the watched channel once what it publishes is actually ahead of the running build
(ADR-056): a higher version number, or the same version number from a different commit (a
rebuild, the ordinary case on `develop` where `VERSION` is bumped by hand per ADR-039). A
channel that has fallen behind reads "Behind" and offers nothing. Only the watched channel can
install, since doing so replaces this running process.

**Switching channels is reversible.** Before moving, the binary this host is running is copied
into a per-channel archive under `<data_dir>/binary-archive/`, filed under the channel it
actually came from — which after a switch and before the update that follows it is *not* the
configured channel, so the archive tracks the running binary's origin separately in
`running.json`. Switch back and the page offers to restore that exact build from disk: no
download, and no dependency on that release still being published. Restoring saves the outgoing
build the same way, so the move works in both directions. An ordinary update archives the binary
it replaces too, making it a rollback point. Only the watched channel can install or restore,
since either replaces this running process; the switch itself is written back to `yggd.yaml`
(`config.SetServerUpdateChannel`) so it survives a restart rather than silently reverting.
See ADR-056.

A channel's published version comes from that release's own `releases.json` manifest, which is
not in `SHA256SUMS` — release.yml generates `SHA256SUMS` from `release/` before writing the
manifest into `public-assets/`. It is a version label, never executed, but it decides which way
an update is offered and what version a fetched agent binary is registered (and, since ADR-183,
signed for) under, so it carries its own release signature, checked whenever a release key is
compiled in. Every binary is still verified against the published checksum before anything is
installed or signed.

**A release's binaries do not necessarily share one version** (ADR-111): a push rebuilds only
the binaries it actually affected, and the rest are carried forward byte-identical at the
version they were last built at — so a yggd-only change no longer restamps the agent binary,
and nodes stop reading "Rebuild ready" for agent code nobody touched. The manifest carries a
per-binary `binaries` map; `channel.version` is the yggd binary's version. Each consumer reads
its own binary's entry: yggd's self-update compares the running build against `binaries.yggd`,
and a fetched agent binary is registered under `binaries.ygg-agent` — the version the node
running it will actually report back, which the agent-update job's completion check depends on
matching. Documentation changes trigger no release at all; the two mirrored docs are synced by
their own workflow (`docs-sync.yml`).

Clicking it downloads the matching binary and the release's `SHA256SUMS`, verifies the checksum,
and atomically replaces the running binary (`internal/control/selfupdate`, the same
stage-then-rename shape as the agent's own `internal/agent/selfupdate`). ADR-044 stopped at HTTPS
plus a published checksum, which proves only that a binary matches what the same release says;
ADR-183 adds a **publisher signature**: CI signs each release's `SHA256SUMS` and `releases.json`
(`SHA256SUMS.sig`, `releases.json.sig`) with an ed25519 key that exists only in an Actions secret,
and `yggd` checks them against public keys compiled into it (`internal/shared/releasesig`) before
installing a binary, before registering a fetched agent binary, and before believing a version
label that decides which way an update is offered. Each signature binds the release tag and file
name as well as the bytes, so one channel's signed manifest cannot be republished as another's.
With no key compiled in — the state until an operator creates one (`docs/installation.md`,
"Release signing") — nothing is checked and `/updates` and the log say so; once one is, the
release workflow refuses to publish unsigned. This is a different key from the control plane's
own binary-signing key (ADR-040), which nodes pin: the release key says CI built the bytes, the
control-plane key says this control plane vouches for them to its own nodes. Once installed, `yggd`
sends itself `SIGTERM` — reusing the graceful-drain shutdown path it already runs for a normal
signal — but only when `INVOCATION_ID` is set in the environment, systemd's marker that
`Restart=always` will actually bring the process back up. Restarting `yggd` never stops a game
server either way, the same "control plane outage never stops a game server" property the
overview above already guarantees; the only visible effect is the UI being briefly unreachable.

**Every release download is bounded and stays on GitHub** (ADR-183). Each read
`internal/control/selfupdate` makes has its own cap — the release listing 4 MiB, `SHA256SUMS`
64 KiB, `releases.json` 1 MiB, the yggd binary 512 MiB, an agent binary 512 MiB, a seed bundle
64 MiB and the seed index 4 MiB — and passing one is `ErrAssetTooLarge` naming what and the cap,
never a truncation that then fails a checksum for no visible reason. Every download, and every
redirect on the way, must be `https` on one of GitHub's own release hosts (`api.github.com`,
`github.com`, `release-assets.githubusercontent.com`, `objects.githubusercontent.com`); the
policy rides on the `Release` value itself, so a hand-built one gets GitHub's rule too, and there
is no exported way to fetch an asset's URL around it. The seed catalog's index goes through the
same path (`selfupdate.FetchAsset`).

### Version skew is permanent, not transient

- The handshake negotiates a protocol version; the control plane supports N-1.
- Protobuf changes are additive only. Field tags are never renumbered or reused.
- Migrations are backward-compatible for one release, since agents reconnect while the
  control plane is mid-restart.
- The UI shows each node's agent version and flags nodes running N-1.

See ADR-014.

## Control channel

The agent always dials out over a persistent mTLS gRPC bidirectional stream. Commands flow
down; events, telemetry, job progress, and console frames flow up. Adding a node is a single
pasted command with no firewall configuration (ADR-002).

**Enrollment.** An operator generates a short-lived, single-use bootstrap token in the UI.
The agent presents it once and receives a client certificate signed by the control plane's
internal CA. The enrollment response records architecture, Docker version, and agent version.

**Multiplexing.** Console sessions and job progress share the one stream, framed in an
envelope carrying a stream ID. File operations share it too but are addressed by command_id
instead: a directory listing or a file's contents is a single bounded request/reply, not an
ongoing session, so the hub's `Call` blocks for the matching reply rather than opening a
sub-stream (ADR-033). One TCP connection per node either way.

**Reconnection.** Exponential backoff with jitter. On reconnect the agent sends a full state
snapshot built from container labels. While a node is disconnected its servers show as
`unknown` rather than `offline` — they are almost certainly still running.

## Credential rotation

Neither the mTLS CA nor the binary-signing key had a rotation story until ADR-052: the CA
package's own comment used to call rotation "disruptive," and closer inspection turned up why —
`Enroll` always mints a brand-new node ID, and `servers.node_id` cascades on delete, so
re-enrolling an already-enrolled node loses every one of its server records while the real
containers, labelled with the old node ID, become permanently un-adoptable (ADR-012's own
adoption rule forbids claiming them). ADR-052 solves the actual blocker — renewing a node's
credentials without losing its identity — as a primitive, then builds both rotations on it.

**`RenewIdentity`** is a unary RPC on `AgentService`, authenticated the same way
`DownloadAgentBinary` already is: the caller's *current* verified client certificate is the only
source of its node ID (`peerNodeID`), so the request carries no claimed identity to trust. It
always refreshes all three trust anchors together — node certificate, CA certificate(s), signing
public key — regardless of which rotation asked for it, which is what lets CA rotation and
signing-key rotation share one mechanism instead of two. The control plane pushes
`RenewIdentityStart` down a node's persistent stream (mirroring `UpdateAgentStart`'s shape); the
agent generates a fresh keypair, calls `RenewIdentity` on its own short-lived connection
(mirroring `DownloadAgentBinary`'s own out-of-band dial), saves the result, and reconnects with
the new credentials — a plain reconnect, not the drain-and-exit a full binary update needs, since
nothing about the running process itself changes.

**CA rotation** is a dual-trust transition, not an instant cutover, because the CA authenticates
both directions of the mTLS handshake:

1. *Begin* generates a new CA and trusts it alongside the current one for verifying incoming node
   certificates, without touching what the control plane's own server certificate presents.
   Already-connected agents, and even a fresh reconnect, are completely undisturbed.
2. Renewal is dispatched to connected nodes (on demand, no poller — the same "reconcile when
   asked" judgment ADR-035 and ADR-044 already apply elsewhere). A node that renews gets a
   certificate signed by the **pending** CA — not the current one, deliberately, since a
   certificate the outgoing CA signed would stop verifying the instant finalize narrows the trust
   pool — and a `ca_certificate` containing **both** CAs concatenated as PEM, so it can keep
   verifying the still-old-CA-signed server certificate right up until finalize actually flips it.
3. *Finalize* promotes the pending CA to current and narrows the pool back to one CA. This takes
   effect on a live `yggd` process with no restart: the server's TLS config is resolved fresh on
   every handshake via `GetConfigForClient` rather than built once, which is also what makes step
   1's dual trust take effect immediately with no second mechanism needed.
4. A node that never renews before finalize is cut off there — its certificate no longer verifies
   against the narrowed pool, and the server's newly-presented certificate no longer matches what
   it has pinned locally either. Recovery is the pre-existing `ygg-agent enroll --force` path,
   with the identity-loss consequence that already implies. *Cancel* is the mirror image, and is
   refused once any node has renewed: that node's certificate was signed by the pending CA,
   which cancel drops from the pool, and renewal is an RPC that needs a certificate that
   verifies, so the node could neither connect nor renew. Finalizing is what keeps it.

**Signing-key rotation** is simpler, since the key is never part of the mTLS handshake — it only
matters when a node verifies a downloaded agent binary. Rotating replaces the key immediately (no
transition window), re-signs every already-registered `agent_binaries` row under the new key from
its stored digest alone (no re-upload), and dispatches renewal to every connected node in the
same action — a node holding the old pinned key cannot verify anything signed after the rotation
until it renews.

The `/security` page is where an operator drives both: CA fingerprint and rotation status, a
per-node renewal table built by re-verifying each node's stored certificate against the current
and pending CA (`CA.Generation` — no stored renewal-status column), and the signing key's
fingerprint and one-click rotation. Proven live end to end, including a full CA rotation cycle
through finalize with the renewed node staying connected throughout, and under `go test -race`
for the concurrency the agent's own credential swap introduces. See ADR-052.

## Server state machine

```
                  ┌──────────┐
                  │ offline  │◄──────────────┐
                  └────┬─────┘               │
                       │ start               │ stop complete
                       ▼                     │
                  ┌──────────┐          ┌────┴─────┐
                  │ starting │─────────►│ stopping │
                  └────┬─────┘  stop    └────▲─────┘
                       │ ready rule matched  │ stop
                       ▼                     │
                  ┌──────────┐───────────────┘
                  │ running  │
                  └──┬────┬──┘
     primary exited  │    │  sidecar crash-looping
                     ▼    ▼
              ┌──────────┐ ┌──────────┐
              │ crashed  │ │ degraded │
              └────┬─────┘ └──────────┘
                   │ restart policy ──► starting

  installing ──► offline          unknown = agent disconnected
```

`starting` covers dependency-ordered sidecar startup and health gates before the primary is
even launched. The agent watches the Docker event stream for exits rather than polling.

**A stale exit event must be recognised, not applied** (ADR-114): a Restart's back-to-back
Stop-then-Start (`server_lifecycle.go`) can relaunch the same container before the Stop's own exit
event is delivered on the runtime's independent async event stream, so `handleExit` now checks
whether the runtime says that role is running *right now* before acting on the event — the same
principle `console.runInstance` uses for a stale attachment (ADR-100). Confirmed live on two real
ARK servers that stayed genuinely running throughout a Restart while yggd reported them offline on
a stale "exited with code 143".

## Data flow

**Control operations** — browser → `yggd` HTTP API → hub → agent stream → Docker. The API
returns as soon as the command is accepted; completion arrives asynchronously as a state
change event pushed to the browser over WebSocket.

**Long-running operations** (install, install update, backup, restore, server move, agent
update) become Jobs. The agent streams progress up the control channel; the control plane
persists job state and relays to any watching browser. A job survives the operator closing their tab and, where
the underlying work permits, an agent reconnect (ADR-021).

**A job that stopped servers to do its work restores their desired state when it fails, however
the failure arrives** (ADR-129). Install-update and restore both stop every server they need out
of the way, set `Desired` to stopped, and record a restart plan. A failure caught synchronously
always put all of that back; a failure reported later by the agent — which is the ordinary case —
did not, so servers stopped by a failed update sat at `Desired = stopped`, which is precisely what
a deliberately stopped server looks like: no drift shown, no attention flag, and a subsequent
Retry that builds its plan from `Desired == running` found nothing to restart, leaving them down
even when it succeeded. Both paths now restore the intent. Whether the server is also *started*
again is decided per job type rather than uniformly — install-update yes, a rebuild's own install
no (its pod was destroyed before dispatch, ADR-126), a failed restore no (the disk may be
half-written, and that is a worse thing to bring a game up on than nothing). A control-plane restart that cuts a restore or move off is one more such failure (ADR-208): an interrupted move's servers get their intent back at startup and are started on their source node when it reconnects, and an interrupted restore waits for the agent's own late verdict, which is now believed.

**Live state** — `hub.EventHub`, the console hub's sibling, fans state changes out to every
open browser tab so a page reflects what the fleet is doing without being reloaded (ADR-058).
It publishes from wherever the control plane already learns something moved: a
`ServerStateChanged`, a `StateSnapshot`'s per-pod records, a node connecting or its stream
tearing down, each of the four job-progress handlers, and — for changes originating in the
control plane rather than at an agent — a lifecycle command's recorded intent and a server
created or deleted.

An event carries **identity, never content**: kind, server id, node id. A browser told that
server X changed re-reads the page it is already on through the ordinary handler and swaps the
regions that moved, so there is exactly one renderer (the Go templates) rather than a second
one in JavaScript that could disagree with it. Pages opt in by marking regions
(`<div data-live="servers-list">`), optionally scoped with `data-live-server` /
`data-live-node`; `static/live.js` does the fetch-and-swap, in the same shape `stats.js`
already uses for the live resource panel.

A subscriber that falls behind has its backlog collapsed into a single `resync` rather than
having events dropped, and the same `resync` is sent unprompted on every connect — so a tab
that reconnects after a laptop wakes, or after `yggd` restarts to self-update, catches up
without a second rule on the client. The socket announces itself only when it is *down*
("reconnecting…"), because a page that looks current while no longer updating is the failure
worth interrupting for.

**A re-read fetches only its regions, and an action updates the page in place** (ADR-221).
live.js names its regions in an `X-Ygg-Regions` header and the server answers with those elements
alone. Every action button posts in the background (`inplace.js`): when the server redirects back
to the same page the regions, plus any `data-region` part outside them an action can change, are
swapped from a region-only re-read, so the page neither reloads nor loses its scroll, sockets or
open groups; a redirect elsewhere or a page the server answers with is shown as the form's own
navigation would have. Without JavaScript every form behaves as before. A live re-read refreshes
the `data-region` parts as well as the regions, since a server's lifecycle buttons and endpoints
change with its state whether or not this page caused it; which events trigger a re-read is still
decided by the scoped regions alone.

Three things are deliberately left outside live regions: the console page (no state badge, and
its own socket already covers it), the Nodes page's one-time enrollment callout (a live re-read
would swap the operator's single-use command away mid-copy), and the stats/graphs panels, which
own the elements `stats.js` and `graphs.js` poll into.

**Console** (phase 3) — the hub attaches to a server's primary container at most once per
role, regardless of how many browser viewers are watching: the first `Subscribe` sends
`ConsoleAttach` and opens the agent-side attachment, later ones join for free and get the
buffered backlog immediately, and the hub fans live frames out to every viewer over its own
websocket. Backlog on attach comes from Docker's own log buffer (`Attach` requests `Logs`
alongside `Stream`), not from anything the agent persists — consistent with the agent holding
no authoritative state (ADR-012).

The agent-side attachment deliberately outlives any single viewer (ADR-032): closing it
whenever the last viewer disconnects would send the container's stdin an EOF it never asked
for, which for a process that treats EOF as "the caller is done" — a shell is the sharpest
example — means walking away from a console can silently kill the server. Detach unbinds
forwarding rather than closing the connection; the connection itself closes only when the
container exits or the agent shuts down.

**A hub-side console session dies with its node's stream** (ADR-072). Its stream_ids mean
nothing to a restarted agent, so when a node's stream tears down — or is displaced by a
reconnect — every console session on that node is closed and its viewers told why. The
browser's ordinary reconnect loop is the recovery path: it resubscribes, which sends a fresh
`ConsoleAttach` once the node is back, and the agent replays its scrollback into the new
session. The terminal resets itself when the first data of a new session arrives (never
eagerly on connect, which would wipe the last readable output while a node is still down), so
a replayed backlog lands in an empty terminal rather than duplicating what was on screen.

The console page itself is a full terminal, not a log tail: xterm.js with a 50k-line
scrollback, ANSI color themed from the same CSS variables as the rest of the UI (so the
terminal and the box it sits in cannot disagree — two different darks there is what once made
the page look like two nested consoles), search with match highlighting (vendored
`@xterm/addon-search`, Ctrl+F), clickable URLs, and refitting driven by a ResizeObserver plus
font readiness rather than a single load-time measurement. Ctrl+C with a selection copies it
instead of sending ETX to the game's stdin — a keystroke that would otherwise shut some
servers down.

**The agent also attaches for itself.** `Watch` opens a server's attachment with no viewer
bound, and every chunk read is passed to an observer whether or not anyone is watching — which
is what makes log-value extraction work at all, since the values worth extracting are printed
during startup, long before an operator opens a console (ADR-067). A viewer arriving later
reuses that same session rather than opening a second one, so this uses the property ADR-032
already relies on rather than adding a second mechanism.

**It attaches to every started server, not only ones whose seeds declare a rule** (ADR-097) —
otherwise a rule-less seed's history would survive only until the first viewer, since the daemon
replays a container's opening burst exactly once. See conventions.md's "Reattaching console
output across restarts" for the two-path (`pump` vs blocking `replay`) mechanism; the cost is one
attachment per running server, cheap because the scanner itself still returns immediately for a
seed with no rules.

**A console session is bound to the container run it attached to, not to the server and role
alone** (ADR-100) — a session outliving the container it attached to answers for a run that no
longer exists, and `Watch` finding it then attaches to nothing at all. That was fixed three times
in eight days, each catching one more way a run ends: a destroyed pod (ADR-095), a crash-loop
restart (ADR-097), then the four transitions *up* that replace nothing and must not close a live
attachment (ADR-098). See conventions.md's "Reattaching console output across restarts" for the
container-id-plus-start-time mechanism that replaced enumeration entirely, and why both halves of
that identity matter.

**A session can narrate before it has anything real to attach to** (ADR-118). Everything above
covers a *started* server; before that — the pod network being created, an image checked or
pulled, a container created, a health-gated dependency being waited on — nothing was shown at
all, so an operator watching a server come up for the first time saw a blank terminal followed by
an abrupt burst of the game's own boot log. `PodSpec.Narrate`, set by `ProvisionServer`'s handler
before any container exists, calls `console.Manager.Narrate` at each of `runtime/docker`'s major
Provision and Start steps; `Narrate` gets-or-creates a session marked `noteOnly` — the same
lock-guarded path `attach` already serialises session creation through, not a second one — and
appends a dim, ANSI-tagged line (`[boot] ...`) to its scrollback. A viewer's `Attach` arriving
while a session is still `noteOnly` binds and replays without waiting on the real attach, which
might be a health-gated dependency away; the real `Watch`, once the primary container actually
exists, reuses the same session — narration and any bound viewer both carry over — and clears
`noteOnly`. Nothing here is seed-authorable: it is infra-level and automatic for every seed, the
same way the container-lifecycle events it narrates are.

**Only one call may ever claim a note-only session's real attach** (ADR-124). The Start path fires
two `Watch` calls for the same server+role close enough together to matter: `startLogScan`, called
directly after the Start command's own `supervisor.Start` returns, and `rewatchOnRestart`, called
from the stream's state-change listener reacting to that same `Start`. Before ADR-124, both could
see a session still `noteOnly`, both would decide they owned the transition to a real attach, and
both would reach `runtime.Attach` and `close(sess.ready)` — the second close panics. `session`
records the claim (`attaching`) under the same lock the `noteOnly` check itself runs, before the
slow `runtime.Attach` call and well before `noteOnly` is actually cleared; a second call landing in
that window now waits on `sess.ready` like an ordinary existing session instead of opening a second
real attach of its own — the same single-opener guarantee ADR-100 already gives every other path
into `attach`.

**A pending attach is still called off when the server stops** (ADR-098), and a destroy still
closes a pod's sessions promptly (ADR-095). Neither is load-bearing now — the comparison above
would catch the same thing at the next attach — but both free an attachment sooner than that.

`internal/agent/logscan` assembles complete lines from those chunks — a container write splits
anywhere, so matching raw chunks would miss any value straddling a read — and matches them against
all four kinds of rule a seed can declare: `logs.values`, `logs.events`, a readiness pattern and a
crash pattern. One assembler rather than four, since a second would be a second place for the
straddled-line bug to live. Each match travels up as a `ServerFact`, which the
control plane stores per `(server, name)` and shows on the server's page and its row in the
fleet list. Facts are discarded the moment a server stops: a Valheim join code from a previous
run is not stale but *wrong*, and would send players to a session that no longer exists.

SteamCMD's progress line needed four independent, layered fixes to reach the UI, each found live
against a real install.

**A line boundary is `\r` as well as `\n`.** SteamCMD redraws its progress line in place with a
`\r` until it moves to the next state, rather than only ever a `\n`. `logscan.Scanner.Feed` held
such a line as an ever-growing unterminated fragment, eventually dropped at `maxLineBytes` and
never matched; `internal/agent/install`'s own sibling line assembler for a SteamCMD install job's
stdout — a second, independent implementation of the same chunk-to-lines problem, needed because
an install runs before any server exists for `logscan` to key by — held it forever with no bound
at all. Both now close a line on a bare `\r` exactly as `\n` does, tracking one bit of carried
state (`afterCR`) so an ordinary CRLF pair split across two reads still collapses to one line
rather than producing a spurious empty one. Live-verified against the current SteamCMD client
build (`docs/steamcmd.md` §5, both via a direct capture and via the real `RunOnce`/`ContainerLogs`
path): a redraw actually arrives as `\r\n` on every line, not a bare `\r` with no `\n` as originally
diagnosed — the fix above handles that CRLF case explicitly and is correct either way, but the
original "bare `\r`" framing no longer describes what crosses the wire.

**Recognising a redrawn line is not the same as receiving it.** `RunOnce`
(`internal/agent/runtime/docker`) created the install container with no TTY, and SteamCMD decides
its buffering via `isatty()`: line-buffered against a real terminal, fully block-buffered (glibc's
multi-KiB default) against anything else — so a redrawn progress line sat inside SteamCMD's own
process buffer, never reaching the container's stdout at all, until the buffer filled or the
process exited. `RunOnce` now allocates a TTY. That also changes how the container's log stream is
framed: a non-TTY container's stdout/stderr are multiplexed with per-chunk headers (`stdcopy.StdCopy`)
so the daemon can tell them apart, while a TTY container's two streams already share one pty with
no such framing — reading a TTY stream with `stdcopy.StdCopy` regardless would corrupt the first
bytes read.

**Even with a TTY, Docker's own `ContainerLogs` follow stream independently withholds a partial,
non-newline-terminated write until a real `\n` arrives or the container exits** — a second,
independent buffering layer in the runtime's own log collector, upstream of anything `RunOnce`'s
`out` writer reads. The fix runs SteamCMD through a shell pipeline rather than execing it directly —
`{ steamcmd ...; echo $? >file; } 2>&1 | tr '\r' '\n'; exit "$(cat file)"` — so every redraw becomes
a real newline-terminated line before it reaches the log collector. Since `tr` itself always exits
0, the real exit code is captured to a file inside the group and re-raised afterward rather than
relying on bash's `pipefail`, which `base-linux`'s `/bin/sh` (Debian's `dash`) does not have.
Building a shell string rather than an argv means every argument is shell-quoted (`shellQuote`, in
`internal/agent/install`) so a seed-supplied value cannot break out of its own argument — asserted
by a real round-trip through `sh -c`, not just by inspection of the escaping.

**The delivery mechanism above works; the filter reading it did not.** SteamCMD's first progress
line for a phase arrives clean (`Update state (0x61) downloading, ...`), but every redraw after it
carries a leading SGR reset the first line never had (`\x1b[0m Update state ...`) — invisible to
`strings.TrimSpace` (ESC is not whitespace), so `strings.HasPrefix(line, "Update state")` matched
line one and silently rejected every line after it, forever. `steamcmdProgress` now strips one or
more leading SGR sequences (`^(\x1b\[[0-9;]*m)+`) before matching, verified against lines captured
live.

**Readiness and crash detection are both log-driven where a seed asks for it** (ADR-077). A
`crash: {mode: log}` rule exists for a failure exit codes cannot see — ARK hanging indefinitely
inside Crashpad with the process alive and nothing exiting (ADR-047) — and a match kills the pod,
so the ordinary exit-and-restart path handles it as the single route to `crashed`. `mode: none` is
the default. See conventions.md's "Player lists and crash detection" section for the safety
mechanics and why a crash pattern's bar is higher than a readiness one.

**A seed can also recognise well-known events** — `logs.events`, `join` and `leave` — which
maintain a player list on the server's page and a count on the fleet list (observed state only;
see the "Player lists and crash detection" section of `docs/conventions.md` for why it is
discarded on stop and shown only when a seed declares the rule).

**A game that prints no join line can be asked who is on instead** (ADR-245). A tool's list
marked `players: true` is read once a minute, on the telemetry collector's tick, on every running
server that runs the tool, and each server's player list becomes exactly its rows
(`web.RefreshPlayers`, `store.ReplaceServerPlayers`, keeping the join time of whoever stayed). In a
cluster tool a row's `ordinal` column names the member a player is on, and a row without one is on
the member that read the list (a Dune battlegroup's services server, which runs its shared maps).
Such a seed tracks players like one with join rules, so fleet cards, a cluster's Players tile,
`/players` and the update swap's wait for an empty server all count them. A list that cannot be
read leaves the lists as they were.

**A join rule may optionally also capture a Steam ID** (ADR-119), the same way it already
captures the player's name. Where present, `internal/control/steam.GetPlayerSummaries`
resolves it to a cached persona name and avatar (`internal/control/web/steam_player_cache.go`, a
24-hour TTL — long enough that routine page views never re-hit Steam, since this is read on every
render rather than fired by an explicit operator action the way the seed-authoring UI's own
1-hour Steam caches are) through `steam.api_key`, the same `KindSecret` setting the authoring UI's
Steam lookups already use. `enrichPlayers` (`internal/control/web/players_enrich.go`) is where a
raw `server_players` row becomes a `playerView` with an avatar; it is best-effort throughout — no
key configured, or a failed lookup, degrades to the plain player list this feature always showed,
never an error — and is called **once per page**, batching every steamid the page is about to show
into a single lookup rather than one per server. This is still Steam only: Epic and Xbox both need
per-title developer credentials this project does not have, and Xbox needs a separate auth chain
from the OIDC sign-in ADR-115 already built. A live view only, too — no history beyond what
`server_players` already held, and no kick/ban/control actions, just visibility.

**A `leave` rule may correlate by a per-session id instead of a shared name** (ADR-127). Matching
a leave against a join by `(server_id, player)` assumes the game prints the same name at both ends
— true for most seeds, and false for Valheim's own PlayFab-era build, whose disconnect line
(`Player connection lost server "...", now N player(s)`) carries no name at all. `join`'s optional
`id` group (alongside `steamid`) captures a stable per-session identifier instead — Valheim's own
ZDO owner number, present on the name-bearing join line and again on every disconnect-time cleanup
line that follows a real leave — and a `leave` rule with no `player` of its own matches by that
`id` instead. `leave` needs one of `player` or `id`, never neither; a seed that never declares
`id` sees no behavior change; the mechanism is generic to any future game with the same split.

**`/players`** is the fleet-wide counterpart to a server's own player list: every online player,
grouped by node and then cluster/standalone exactly like `/allocations` — the same bulk-load,
build-lookup-maps, nest-and-sort shape, live via an unscoped `data-live="players-list"` region.
A server's own Overview and Console tabs, and this page's own per-server groups, all render
through the same `playerCard`/`playerRow` template partials, so there is one row markup rather
than three hand-copied ones.

**The same page also carries a manual lookup** (ADR-120): a search box accepting a SteamID64, a
`steamcommunity.com` profile or custom-URL link, or a bare custom URL name, independent of whether
that person has ever been captured by a `join` rule at all. `internal/control/steam.ParseSteamIdentifier`
decides which shape input is, `ResolveVanityURL` turns a custom name into a SteamID64, and the
result is cross-referenced against the same fleet-wide online list the page already built, naming
every server it finds a match on rather than picking one. Both Steam calls are cache-backed — the
resolution through its own `steamVanityCache`, the profile fetch through the same `steamPlayerCache`
ADR-119 already built — which is what makes it safe for the search to sit in the URL through an
ordinary live-triggered re-render: nothing here differs from a server's own player card re-rendering
on every fleet event, except that a search result's own "who's online now" answer only updates when
the operator submits it again, the same one-shot-until-resubmitted contract `/installs`' state
filter already uses. A call that would actually reach Steam (a cache miss) spends one token of a
per-account budget — ten, refilled at ten a minute — since every account can reach this page and
every call spends the operator's one shared API key's quota (ADR-179).

**A game that prints each player's own account id gets a persistent record of everybody it
has seen** (ADR-267). ARK Survival Ascended identifies a player only by a 32-character EOS id,
never a Steam ID, so a seed's join rule can capture `account` (a stable identifier, distinct
from the per-connection `id` and from `steamid`), which is shown beside the name wherever the
player list is and written to `known_players`, keyed by game, with the servers the player has
been on and when (`known_player_servers`, cascading with the server). `/players/known` lists
them, scoped to servers the viewer can see. The Steam ID is the one column a person writes:
`players.manage` attaches one by SteamID64, profile link or custom name, and it then supplies the
avatar and profile link a captured `steamid` would, without ever being copied onto the online
row. No wire change: the group rides `ServerEvent.fields`, which already carries every named
group, and a seed using it needs yggd 0.134.0.

**`/jobs`** is the fleet-wide list every long-running operation lacked until now (ADR-140's own
finding, from the top-down review): install, install update, backup, restore, server move and
agent update are all one `Job` (ADR-021), but each type's status used to be visible only on the
page of whatever it targeted — an install's own row on `/installs`, a backup's own line on a
server's Backups tab, an agent update's own row on `/updates` or `/nodes`. A server move never got
a status display anywhere at all. `ListJobs` already returned every job fleet-wide, newest first,
with nothing new needed in the store; the page is a flat table (deliberately not grouped by node
the way `/allocations`/`/players` are, since an operator scanning "what's running or what just
failed" cares about the target more than the node) with two independent server-side filters — type
and state, `/installs`' own select-and-submit shape rather than `/seeds`' client-side chips, since
stacking two chip rows for two independent dimensions is worse than two plain `<select>`s in one
form. Capped to the most recent 200 past the filter, since jobs accumulate over the fleet's
lifetime rather than with its size the way every other list page's row count does — a job's full
history still lives on its own target's page via `ListJobsByTarget`. Live via the same unscoped
`data-live="jobs-list"` region every other fleet list page uses (ADR-058), needing no new event
kind since `EventJob` already existed with nothing rendering it fleet-wide. What a job acted on is
resolved fresh per render rather than stored, tolerating a deleted target by falling back to its
raw id rather than erroring the whole page — an agent-update job is the one special case, since its
own `TargetType`/`TargetID` name the binary being installed rather than the node being updated,
which travels as `NodeID` instead and is what an operator actually wants to see.

**Logs** (ADR-082) — a live view of `yggd`'s and `ygg-agent`'s own runtime output, not any
game's. Server output already has a live-viewing mechanism above; the control plane and the
agent's own process logs had none until this, so an operator debugging a node or the control
plane had only whatever they happened to be tailing at the shell. Both binaries tee their
existing `slog` handler into a bounded, line-count-capped `logging.Ring` (2000 records, capped
by count rather than bytes — the unit here is a whole structured record, and a byte cap would
let one attribute-heavy record, a stack trace, evict most of the backlog). Nothing about
existing stdout output changes: the ring is a second destination, not a replacement.

A node's ring reaches the browser the same way console output does — `stream_id`-correlated
`LogWatch`/`LogUnwatch`/`LogBatch`/`LogClosed` messages on the persistent connection, a session
per node in a new `LogHub` structurally mirroring `ConsoleHub`, ending the same way a stale
console session does when the node's stream tears down (ADR-072). It differs from console in
two ways that follow directly from the content being structured rather than raw bytes: lines
are batched on a short coalescing window rather than sent one message per line, and the control
plane's own logs never cross the wire at all — `LogHub` serves them directly from a local
session fed straight off `yggd`'s own ring, sharing the same viewer/backlog/fan-out machinery
rather than a second hub type. Neither leg persists anything: a restart loses the ring's
history, the same way console's own scrollback is lost on restart (ADR-012).

`/logs` shows the control plane's own log stream; a node's page carries the same view in a
Logs card, kept outside that page's live region for the reason `stats-panel`/`graphs-panel`
already are (ADR-058) — a region swap on every unrelated node change would tear down and
reconnect an open websocket for no reason. Both render through `static/logs.js`, a plain
scrolling list rather than xterm.js: these are structured records with a level and a
timestamp, not ANSI terminal bytes, so a terminal emulator is the wrong tool. Server console
output is unaffected by any of this — `internal/agent/console`, `ConsoleHub`, and `console.js`
are untouched.

**Files** (phase 3) — each server gets a sandboxed directory on its node, rooted under the
agent's `servers_dir` and created on first use. `internal/agent/files.Root` resolves every
path relative to that root and rejects anything that would escape it — a lexical `..` is
neutralised before touching the filesystem, and a symlink is caught by resolving through
`filepath.EvalSymlinks` and re-checking containment against the real path (ADR-033). List,
read, write, delete, mkdir, and rename are request/reply, correlated by command_id via the
hub's `Call` rather than multiplexed by stream_id — a directory listing is a single bounded
answer, not an ongoing session. The web UI is plain server-rendered forms: a listing with
breadcrumbs, a Monaco editor for files under 1 MiB (vendored the same no-build-step way as the
console's xterm.js, ADR-117), and an upload form, no JS framework needed (ADR-006). The
`<textarea>` Monaco replaces is still what the surrounding form submits — Monaco is a view over
it, not a different field — so the page works, just without highlighting, if the vendored script
fails to load.

A seed may put paths out of reach with `server.file_denylist`, for the files it regenerates
itself — see conventions.md's "Files and sandboxing" for what it does and does not guard (it is
not the security boundary; the sandbox is) and why a denied entry is omitted rather than refused
(ADR-033, ADR-092).

A seed may also mark a config file `importable`, which lets an operator read it back off the node
and adopt the values the seed recognises onto that server's stored settings — the migration path
for a server somebody configured by hand, or a file edited before the seed had a setting for that
key. Only values that differ are adopted, and a file that could not be read whole contributes
nothing, which is the same judgement patching makes in the other direction.

**An upload can be extracted instead of written literally** (ADR-146). The upload form's "Extract
as archive (.zip)" checkbox sends `FileWrite.extract` (protocol 12); `internal/agent/files.Root
.ExtractZip` unpacks the bytes into the target directory using the same `internal/archive.ExtractZip`
and zip-slip guard `internal/agent/install` already trusts for a downloaded archive, denylist-enforced
the same way an ordinary upload is — never the `managed` exemption above, which is for a seed's own
declared rewrite, not an operator's. A decompressed-size cap (`maxExtractedBytes`, 512 MiB) is checked
against the archive's declared entry sizes before anything is written, since nothing upstream bounds
the *unpacked* size of an upload, only the compressed bytes crossing the wire. This exists for a mod
or resource pack that is genuinely many files in nested folders — a real distribution shape this
project had no seed exercising until FiveM's own resource ecosystem needed it.

**A cluster's shared volume gets the same six file operations**, at `/clusters/{id}/files` — the
existing wire messages widened with an alternate `cluster_id` field, mutually exclusive with
`server_id`, rather than a second set of them, since a cluster volume sits outside any server's
own sandbox root (ADR-033) — the same reason `DeleteClusterVolume` needed its own command
(ADR-066, ADR-105). See conventions.md for the dispatch mechanism and why no `file_denylist`
applies there.

**Bulk data** is always proxied through the control plane; direct browser-to-agent transfer
was considered and rejected (ADR-011). Uploads and downloads go through the same JSON-free
HTTP handlers as the rest of the UI, bounded to 64 MiB per upload.

## Operator UI shape

The UI is a fixed left nav rail — grouped Fleet / Library / Infrastructure / System, so the
destination count can keep growing — beside an inset content pane with a slim context bar
(ADR-054). It replaced a horizontal tab bar that nine destinations had already outgrown. The
System group's seven destinations (Security, Users, Roles, Logs, Audit log, Updates, Settings) are each
individually conditional on the specific permission their route needs (ADR-161) — a viewer
without `security.manage` simply never sees the Security link, rather than seeing it and then
hitting a 403. **Library's and Infrastructure's four destinations (Seeds, Installs, Nodes,
Allocations) are conditional the same way** (ADR-168): each needs its own new `*.view`
permission, which the built-in Admin and Operator roles both hold (unchanged from what either
could already do) and the built-in global Viewer role does not (it already held zero
permissions, and still does) — so a plain Viewer's rail is scoped to Fleet alone. Fleet's own
four destinations (Servers, Clusters, Players, Jobs) stay unconditional, since a Viewer must
still see them and nobody asked to restrict anything further.

**The never-a-button-that-403s rule holds on every page, not only the detail pages** (ADR-187).
/clusters, /installs, /nodes, /nodes/{id}, /seeds and /allocations used to render every mutating
control to whoever could open them, so a custom role holding only `installs.view` met a Delete
that refused it. Each page now gates its controls on one permissions view built per request —
`navView.Can` for the fleet-wide capabilities, `clusterTabPerms` per cluster row from the same
bulk-loaded assignments the list already filters by — and a view-only role sees no form on any of
them but sign-out. **A refused server action re-renders the page it came from** — Overview,
Backups, Settings, /installs or the fleet card that posted it, chosen by the form's own `origin`
field — where it used to drop the operator onto the fleet page under the server's URL.

**Controls and data displays come from a standard library** (ADR-232). `templates/ui.html` holds
the partials (text, number with stepper, slider, two-thumb range, tags, calendar, toggle, checkbox, radios and segmented control,
select, filtering combobox, date and time, file drop zone, data table, code, relative time, progress, spinner,
skeleton), each a native element wired to its label, hint and error; `static/ui.js` holds their
behaviour as components with a lifecycle (`ygg.ui.define`), started on load and on every swap, so
a component works the same in a page, a live region and a drawer. A data table sorts, filters,
pages, hides columns and exports CSV in the browser over rows the server rendered. A page grouped by node, cluster and server (Allocations, Players) filters across its groups instead: the words typed must be found in a row's text or the headings it sits under, groups left empty hide, and the filter is applied again after each live update. Toasts, a side
drawer (a native `<dialog>` whose content is fetched from an ordinary page) and deferred sections
(a skeleton replaced by its region, fetched through `X-Ygg-Regions`) complete it. `/ui` renders
every component with sample data. The set was chosen from what nine design systems agree on,
leaning on native elements where they are good enough.

**Pages load in place** (ADR-232). A same-origin link, a GET form and a POST form outside every
live region are fetched and the page's `<main>`, title and rail state swapped in, with history,
so the rail, the live-events socket and the scroll of everything outside `<main>` survive a
click; components are torn down and started around the swap and `ygg:page` tells the shared
scripts. A page whose scripts differ from the current one's (an editor, a newer build) loads
normally, as does any failure, so nothing depends on it. Pages join by
moving their scripts onto the component lifecycle and marking them `data-nav-safe`, as the
server page's stats and graphs panels have.

**A section that appears on more than one page is one partial** (ADR-187): the file browser and
editor (server and cluster alike, so a cluster's upload gained ADR-146's extract option the copy
had missed), the access-grants card, the cluster create form and delete dialog, the backup
schedule form, the facts and resource-history cards, the node groups on the fleet, players and
allocations pages, and the "how do you want to start" chooser New server and New role share.

**Every page is composed from one component library** (ADR-184). `templates/components.html`
holds the shared pieces — the page shell (`pageStart`/`pageEnd`, which give every page a skip link
and a `<main>` landmark), the breadcrumb (`crumbBar`), the page head, feedback banners
(`alert`/`flash`), status strips (`banner`), stat tiles, card heads, empty states, one-button POST
forms (`postButton`, which emits a confirmation's data attribute and its hashed fallback
together), overflow menus, dialog heads, entity links, the seed glyph and a named icon set — and
`components_test.go` fails when a page writes one of those by hand again. One button vocabulary,
one alert shape and a type/spacing token scale replace the per-page variants that had drifted
apart, and a server sub-page's breadcrumb and tab strip render from one `serverChromeView` built
in Go, labels translated. No template or script writes an inline style any more — a seed's accent
is a generated `.game-h<deg>` class and its artwork an `<img>` — so the CSP's `style-src` refuses
inline styles everywhere except the three pages that load Monaco, which it needs; a rendered
page's one other allowance is a per-response style nonce, which the console puts on the two
`<style>` elements xterm.js creates (ADR-233), and which is why the console loads in place. The hand-written scripts share `static/ygg.js` for their websocket backoff,
fragment polling, focus-preserving swaps, theme detection and storage access; a live-region swap
gives keyboard focus back to the element it replaced, and skips a region whose fetched markup has
not changed.

**Every server has a page** at `/servers/{id}`: a breadcrumb, a tab strip shared by Overview,
Console, Files, Backups and Settings, and lifecycle controls that stay visible across all five. Before
this, those were three unrelated top-level pages reached from a table row, with nothing on
screen tying them to the server they belonged to. Each of those five tabs is itself individually
permission-gated (ADR-162), not only the buttons reached from them: Overview and Console share
`servers.view`, and Files/Backups/Settings each need their own `manage_*` permission — a role
holding only `servers.manage_backups` sees just Overview, Console and Backups, never a Files or
Settings tab that would 403 the moment it was clicked. A seed declaring a container UI (ADR-147)
adds a sixth, conditional tab for that addon's own web interface, served from a separate addon
origin (ADR-182) and proxied rather than linked to
directly. An Access tab is conditional the same way, shown only to a server's Owner or a global
Admin — the tier that can see and manage who else holds an assignment on it (ADR-159, generalized
by ADR-161).
The lifecycle buttons and overflow-menu entries on this page and on each fleet card are
themselves individually conditional on the specific permission each one needs (ADR-161) — a
viewer who cannot delete a server never sees a Delete button to click, rather than seeing one
that 403s.
Overview shows the pod's containers (every
server is a pod, ADR-017), its allocations joined to the seed declaration that produced them
so an offset-derived port reads as derived rather than as an unexplained number (ADR-048),
what the server is built from, and its backup position — reusing the console page's existing
`stats.js`/`graphs.js` panels and endpoints rather than a second implementation.

**Settings** edits a server's display name, its seed's editable variables, and its
independently-allocated ports (ADR-062). Applying any of them destroys and re-provisions the
pod, because a changed `PodSpec` is otherwise silently ignored — `Provision` returns early on
`ErrPodExists` and `Start` never reads the spec for what the containers should be. World data
survives, since `Destroy` removes containers and the pod network but never a host directory,
and every writable path is a bind mount from the server's own directory. A port field left
blank takes the next free port in the node's range; a derived port is shown but not editable.
Only one rebuild of a server runs at a time: a second — a double-clicked Rebuild, or a settings save
landing while one is in flight — is refused before it writes or stops anything (ADR-179).
A rebuild of a running server writes its config files only once the node reports the old game
stopped (ADR-259): Stop and Destroy are queued while a file write is answered at once, and a game
that saves its config as it exits (Palworld) used to write its old values back over the new file.

**The page says what saving will do before it does it** (ADR-186). The sticky save bar states
the consequence worked out from the server's state — a running server is stopped and started
again, a stopped one stays stopped, a pending seed update (and, when its install block changed,
a fresh download) comes along — and Save confirms in the same words, as the Overview's Rebuild
always did. With the node offline Save is disabled with the reason beside it. Two saves do not
rebuild at all: the display name is its own small form (a name reaches nothing in the pod), and
a save whose variables, settings, add-ons and ports all match what is stored only says so. A
rejected save re-renders what the operator submitted, every control refused marked by its label,
with a banner saying nothing was saved — rather than rebuilding the form from stored state and
discarding a long form's edits. The same holds on a cluster's settings page, whose override
page has no override toggles at all (the cluster's values apply by default), and on the
creation form, which keeps its name, node and cluster, can be built against a chosen cluster so
its controls show what the new member inherits, and lands on the new server's own page. All of
these forms share one section order and one set of partials (conventions.md's Settings-forms row).

**A seed's controls are tabbed once there are enough of them, and the page is searchable**
(ADR-085) — a vertical tab rail beside one panel per group once a seed declares four or more
(Vintage Story's 136 controls across 18 groups is the case that motivated it: 3.2 screens of
headings as a stack versus 1.3 screens as tabs), with a single filter spanning variables and
settings, since an operator recognizes a control's name rather than which block declared it.
Every panel stays in the form regardless of which tab is showing, so a hidden control still
submits — conventions.md's Grouped-controls and Filtering-controls rows cover the tab threshold,
the `show_if`/validation interaction, and why a hidden panel must never be dropped.

**Moving a server to another node** is its own action on that page, and a Job rather than an
edit (ADR-063). The source node archives the server's writable state and uploads it; the
control plane stages it; the target downloads, restores, and the server is repointed,
reallocated, provisioned and — if it was running — started again. The **install does not
travel**: it is reproducible from the seed (the same reason ADR-023 excludes it from backups),
so the target resolves its own and the source's refcount drops.

**A move installs the game on the target before it stops anything** (ADR-261). It starts in a
*preparing* phase: the target's install is resolved (or created and its job dispatched, copied
from the target's library where it can be, ADR-192) and held by the move in a `server_moves`
row, while the server keeps running. When that install is ready (`ReconcileInstall` →
`continueMovesWaitingOn`) the move moves to *transferring*, stops the server and exports; the
finalize takes the held install as the server's own. So the server is down for its world's
transfer, not the game's download. An install failing calls the move off with the server
untouched (`InstallFailed`, discovered by the hub like the staging handlers), and an operator can
cancel while it prepares; the claim on the phase is atomic, so a cancel and a transfer starting
at the same moment cannot both win. Every way a move ends without the repoint gives the install
back exactly once, and never under a running install job: such a reference waits on the row for
the job to end. **Ports keep their numbers** on the target where it has them free and inside its
range, and take the next free ones otherwise (`allocateContainerPortsPreferring`); the move's log
says which changed. The archive travels over two RPCs of its own rather than the persistent
stream, exactly as an agent binary does (ADR-041).

**A move carries the server's backups too** (ADR-262). While the target prepares, the source
uploads the archives of every backup of the server it holds (part `backups` of the same two
RPCs, listed in `move_backups`) and the target downloads them into its own backups directory;
the transfer waits for both the install and the backups. Finalize moves each backup's row to
the target with its path cleared (the agent resolves a moved archive from its id) and reclaims
the source's copy; any other ending removes only the target's copies, since until then the
source's are the backups. A backup or restore of a server being moved is refused. A node below
protocol 27 carries nothing, and the backups stay on the source as they always did.

**A cluster moves as a whole** (ADR-263), since its members share a volume on one node
(ADR-020) and so a member never moves alone. It is the same job, carrying a `server_moves` row
per member, from the cluster's Settings tab (`clusters.move`). While the cluster keeps running,
the target installs the game for every member and the members' and the cluster's backups are
copied over; the rows move from preparing to transferring together, in one statement
(`AdvanceMovePhase`), so a cancel, a failed install and the transfer starting claim the whole
move or none of it. Then every member is stopped, the services last, and the source sends every
member's world and the whole shared volume (mods included) in one upload, so the hub still sees
one export and one import. Finalize rebinds the cluster, repoints each member as a single move
does, removes the source's pods, directories and volume, and starts the services first and the
rest from the move's plan. While a cluster moves nothing joins or leaves it, it is not backed up,
and no scheduled task runs on it or on a server being moved. Both nodes need protocol 28.

**A node can be drained: everything on it moved off, one move at a time** (ADR-264). Its page's
Maintenance card leads to a plan (`/nodes/{id}/drain`, `nodes.manage`) listing every standalone
server and every cluster on it (a member moves with its cluster), each with the nodes it could go
to and a suggestion: the most free disk, shared out so everything does not land on one node. The
operator can leave anything where it is. Starting writes the plan (`node_drain_items`) and
**cordons** the node (`nodes.cordoned`): no server or cluster is created on it and nothing is
moved to it, until an operator allows new servers again, so a drained node stays empty for its
maintenance. The moves are the ordinary ones (ADR-261 to ADR-263), started one after another;
a move that fails or cannot start is recorded and the drain goes on to the next. A drain hears
that a move ended where moves end (`releaseMove` for every ending without finalize, the hub's
`MoveSuccessObserver` after a success), and the scheduler's minute tick advances it too, which
covers anything those miss and a control-plane restart. Stopping a drain skips what has not
started; the move under way carries on.

**Every node has a page** at `/nodes/{id}` (ADR-065), for the same reason every server does:
a node was a table row, so the capacity its agent reports at every handshake — cores, memory,
disk — was collected, persisted, and shown nowhere. It carries the host's facts, its agent and
protocol versions, its storage paths, what it holds (servers, clusters, installs), and the two
settings that belong to a host rather than to a server: its port range and its address. The
Nodes list keeps the port-range form as a shortcut, so that form now renders errors back to
whichever page submitted it.

**The servers list is grouped by node**, one collapsible group per host. "What is where" is the
question that page is most often opened to answer, and a flat list answered it only by
reading a Node column on every row — so that column is gone, since the group heading now
says it once, alongside that host's running count, anything needing attention, whether the
agent is connected, and the capacity its agent reports at every handshake. Only nodes with
servers become groups. Creating a server is one **New server** button that opens a chooser — from a seed,
or from a container image — and lands on the page for whichever was picked (`/servers/new-from-seed`
or `/servers/new-from-image`); the image form used to sit permanently expanded at the bottom
of the list, which put a form nobody was filling in below every server they were looking at.
The button and both chooser destinations are gated on `servers.create` (ADR-162) — a role
lacking it sees neither the button nor its dialog, and a direct visit to either destination
route is refused rather than rendering a form that could only ever 403 on submit. `/clusters`'
own **New cluster** button and `/clusters/new` are gated on `clusters.create` the same way.
See ADR-054's amendment.

**Each group is a grid of art cards** (ADR-080): a seed's own banner, its state as a chip on the
artwork, its facts and its player count. How many fill a row is the grid's decision rather than a
constant — one column at 420px, three at 1440, seven at 2560 — because the count depends on the
viewport and the control plane cannot know it (conventions.md's Art-cards row has the
auto-fill/max-height mechanics). The band is height-capped so a wide card does not become mostly
artwork. This is what finally consumes the artwork ADR-077 and ADR-079 built the whole path for;
before it, a banner appeared on exactly one page as a 120px inline image. Most seeds ship none, so
the card falls back to a striped placeholder carrying the seed's own glyph, and that is the path
built first.

**A card carries its own start/restart/stop, not only a link to the server's page** (ADR-084's
amendment — conventions.md's Art-cards row explains why the stretched-anchor layering was
needed). Restart is Stop immediately followed by Start with desired state held at running
throughout — the same back-to-back sequencing a reprovision already uses for Stop immediately
followed by Destroy — and a button disables itself when its node is disconnected rather than
dispatching a command guaranteed to come back undelivered. A server's own detail page carries the
identical three buttons and, until ADR-138, was the one place that lacked the guard — fixed there
by copying the card's own condition and rationale verbatim, leaving Kill and Delete ungated on
both surfaces.

**A cluster is one card, not one per member.** Its members are reached through it, at
`/clusters/{id}` — the page ADR-066 built rename, remove-member and delete without, putting all
three in a table cell because there was nowhere else. Its card carries a stacked-sheet edge, a
segmented run bar with one segment per member, and aggregate counts.

Run state is carried by colour as well as text — a badge plus a stripe on the row's leading edge,
both chosen by one Go method so nothing can disagree about what state a server is in
(conventions.md's State and Colour rows carry the mechanics). `degraded` is coloured apart from
`crashed`, since ADR-019 makes them operationally distinct; idle is muted, so a healthy fleet
reads calm and only trouble draws the eye — the wall-mounted case the stylesheet is written for.
Colour stays the only swappable axis (Frost / Grove / Ember), and semantic colour sits outside the
palettes entirely.

**A server stuck the wrong way round from what it was asked for now reads as needing attention,
not as deliberately stopped** (ADR-143). `NeedsAttention()` used to check only `crashed` and
`degraded`; `Desired` played no part in it, so a server a failed job left stopped was
indistinguishable on the fleet page from one an operator stopped on purpose — ADR-130 named this
gap directly and left it for its own change. `Stuck()` is deliberately narrower than the
`Drifting()` predicate a server's own detail page already showed: `Installing`, `Starting` and
`Stopping` all mean a job or a command already owns the next transition — a rebuild's own install
leaves `Desired` at `running` throughout (ADR-062), so the raw `Drifting()` predicate would have
flagged every ordinary rebuild as a problem for its whole duration. What is left after excluding
those is exactly the two states nothing else owns fixing: `Desired=running`/`Observed=offline`
(a failed job's own aftermath) and its mirror, a Stop that silently failed to take effect. A fleet
card carries a small `should be {{.Desired}}` badge under the name for exactly this case, and it
rolls into every existing "N needs attention" count — the page tile, a node group's summary, and a
cluster's own worst-member colouring — with no other change, since all three already loop over
`NeedsAttention()`.

**A seed contributes one more colour, and only a hue.** `internal/control/branding.Accent` takes
the dominant hue of a seed's own artwork and clamps lightness and chroma to fixed constants, so a
game's colour can touch the chrome — conventions.md's Game-accent row names exactly where (an
edge, a run bar, an active tab underline) — without ever competing with the product accent or
with semantic state colour. It is **derived, never stored**: the bytes already answer it, and a
persisted copy would be a second writer able to drift from the image beside it (ADR-071).
Memoised per seed, forgotten on reload, and empty for a seed with no artwork or no usable hue —
which the stylesheet's own `--game: var(--accent)` default covers with no branch in any template.
`branding.accent`, the field a seed *declares*, stays reserved and applied by nothing (ADR-077 §14).

**A server's and a cluster's page open with an art band**: the same banner, blurred on a layer
of its own behind a fixed scrim, with the tab strip at the top and the identity block, endpoints
and lifecycle controls on it.

**Headline numbers are stat tiles** rather than a line of body text: the fleet's counts, and the
live CPU/memory/network readings on a server and in the console's rail — the same markup reads
as a row on one page and a stack on the other (conventions.md's Stat-tiles row has the grid/swap
mechanics).

**Those badges, stripes, cards and counts move on their own.** State changes are pushed to every open
tab and the page re-reads itself (ADR-058, "Live state" above) — which is what makes the
wall-mounted case actually work, rather than showing whatever was true when someone last
pressed reload. The art band is deliberately outside every live region, for the same reason the
stats and graphs panels are: a swap on every event would restart the image load each time.

## Seeds

A seed is YAML, not code, and describes install strategy, pod composition, game
configuration, and cluster support. **The format is specified in
[seed-spec.md](seed-spec.md)** (schema 3, ADR-077); `internal/seed/schema.json` is the
generated machine-readable version and [seed-fields.md](seed-fields.md) the generated field
list. `internal/seed.Validate` is normative — the cross-field rules that matter most (exactly
one primary container, a derived port naming a non-derived sibling, a template that must
dry-render) cannot be expressed in a schema, so both artifacts are generated from the Go types
with a test that fails when the committed copies drift.

Sketch:

```yaml
id: ark-survival-ascended
schema: 3
version: "4.0.0"

install:
  shared: true              # one install, many servers
  mount: { path: /game, mode: ro }
  image: { base: steamcmd } # required only because a steamcmd step needs a container
  steps:
    - op: steamcmd
      app_id: 2430930

server:
  writable_paths:           # bind-mounted over the read-only install
    - { from: saved,  to: /game/ShooterGame/Saved }
    - { from: config, to: /game/ShooterGame/Saved/Config }

cluster:
  supported: true
  mount: /cluster
  args: ["-clusterid={{.ClusterID}}", "-ClusterDirOverride=/cluster"]

containers:
  - role: game
    primary: true
    image: { base: steamcmd-proton }   # or a verbatim `ref:` for a third-party image
    command: "...?Map={{.Vars.map}}?..."
    ports:
      - { name: game,  protocol: udp, default: 7777,  kind: game }
      - { name: query, protocol: udp, default: 27015, kind: query }
      - { name: rcon,  protocol: tcp, default: 27020, kind: rcon }

variables:                  # shape how the server is built; changing one rebuilds the pod
  - { name: map, default: TheIsland, editable: true }

settings:                   # the game's own configuration, each declaring where it lands
  - name: max_players
    type: number
    min: 1
    max: 200
    step: 1
    default: "70"
    to: { file: GameUserSettings.ini, key: "/Script/Engine.GameSession/MaxPlayers" }

ready:                      # a declared mode, not a bare substring
  mode: log
  pattern: "has successfully started!"
  timeout: 900s

logs:
  values:                   # extracted and shown (ADR-067)
    - { name: join_code, label: "Join code", fleet: true, pattern: "join code ([0-9]+)" }
  events:                   # named groups, fixed vocabulary; maintains a player list
    - { event: join,  pattern: '(?P<player>\S+) joined the game' }
    - { event: leave, pattern: '(?P<player>\S+) left the game' }

stop:
  command: "DoExit"
  timeout: 120s
  then: SIGTERM

backup:
  include: [saved, config]
```

**An install is an ordered list of typed operations**, not a method enum. Schema 2 had
`method: download|steamcmd` plus five conditionally-required siblings, which could express
exactly two installs — a game needing fetch-then-extract-then-chmod had none. Arbitrary shell
was rejected (it would make a seed code, and no form can generate it), so the ops are a fixed
vocabulary: `download`, `extract`, `steamcmd`, `mkdir`, `copy`, `move`, `chmod`, `write`,
`patch`, `load_image`, plus three reserved lifecycle ops for a game that must boot once to
write its own config. `install.image` is required exactly when a step needs a container and
forbidden otherwise, and a shared install may not reference per-server data at all — it is
mounted read-only by every server referencing it. A `download` step may pin the `sha256` of what
it fetches, which the agent checks before the bytes reach the step's destination, and an `https`
download redirected to plain `http` is refused (ADR-183); `ygg-seed lint` warns about an unpinned
download.

**`load_image` imports a container image from a tar archive already in the install directory
into the node's local image store, never a registry** (ADR-155). It exists for a game whose
distribution bundles its own container images rather than publishing them anywhere reachable —
Dune Awakening's is the case that found it: every core service's image lives under
`registry.funcom.com/...`, and that registry does not resolve in public DNS at all, confirmed
live by pulling the game's own SteamCMD depot and finding real `docker save` tarballs inside
it. `install.image` is *not* required for it (`NeedsImage()` is false, unlike `steamcmd`):
loading a tar into the runtime's own image store is a direct call against the node's container
daemon (`Runtime.LoadImage`), not something that runs inside a helper container. A container
declares it consumes such an image with `image: {ref: "...", loaded: true}` — `loaded` is
mutually exclusive with `base`, since a loaded image is never this project's own published
library. The agent never attempts to pull a loaded image, under any circumstance: `ensureImage`
gains a dedicated branch that checks local presence only and fails loudly, naming the install,
rather than routing through the ordinary refresh-then-fallback-to-cache path built for a
registry that is normally reachable and occasionally isn't (ADR-071) — reusing that path here
would mean paying a real DNS-failure cost on every provision against a hostname that will never
answer, and worse, hanging unbounded on a genuinely missing image, since the ordinary path's
*first* pull (nothing cached yet) has no fallback and no bound of its own. Reaching the agent
needed a real wire field, `ContainerSpec.image_loaded_only` (protocol 13) — the op itself needed
none, since `op` and `from` were already generic fields an agent on any protocol since 2 already
carries; an agent that predates the op simply refuses it loudly rather than misinterpreting
anything.

**A loaded image's tag follows the install, not the seed** (ADR-243). The archive names what it
loads, and Dune retags every image with each build, so a seed pinning a tag kept a battlegroup on
the previous build's images after an update. The agent reports each `load_image` step's resulting
reference on the install job's terminal message (`InstallProgress.loaded_images`, protocol 24),
the hub stores them on the build's row (`installs.loaded_images`), and `followLoadedImages`
rewrites every loaded-only container in a server's pod spec to the reference its install loaded
under the same repository, at both places a pod spec is built. A staged build records its own, so
a swap moves servers onto the new tags and a rollback back onto the old ones. An install that
recorded nothing keeps the seed's `ref`.

The list travels to the agent on `InstallStart` and `internal/agent/install` executes it. Two
things deliberately do **not** travel, for the same reason: a step's `if` is evaluated by the
control plane and a false step is simply not sent, and a symbolic base image is resolved by the
control plane — so the agent still needs no access to a seed's variables or to the release
channel (ADR-012). The old `method`/`url`/`archive`/`filename`/`app_id` fields are still written
alongside the steps, so a protocol 1 agent installs exactly as it did; that work
took the negotiated protocol to 2 (ADR-014's N-1 window, which until then had no real history to
mean anything against), and later additive bumps have since taken it further — the log viewer
(ADR-082), `ReclaimData` (ADR-088), managed config writes (ADR-092), cluster file operations
(ADR-105), the destroy confirmation (ADR-107), a per-step SteamCMD depot-bitness override
(ADR-121), a per-step SteamCMD depot-platform-OS override (ADR-123), a node's own free-disk
figure on every heartbeat (ADR-134), the install force-clean escape hatch (ADR-142), the
Files page's zip-extract option (ADR-146), a container's image being sourced from an
install step rather than a registry (ADR-155), a one-shot container (ADR-156), the install
update check (ADR-171), and an agent-binary signature bound to its version and architecture plus
a download step's sha256 pin (ADR-183), and since then the SteamCMD diagnostics (ADR-189), install
clones (ADR-190), the RCON stop (ADR-211), the container tunnel (ADR-216), the install a pod
mounts on every state change (ADR-226), a cluster's shared network (ADR-228), its members'
turn-taking start (ADR-240), the images an install loaded (ADR-243), a tool's command in a
container (ADR-246), a cluster's servers started on demand (ADR-247), a moved server's
backups (ADR-262) and a whole cluster's move (ADR-263), taking it to 28.
`op: load_image` itself, unlike every one of
those, needed no bump at all — it reuses wire fields already generic since protocol 2.
`internal/configfile` is the shared key-patching implementation behind both
the `patch` step and a config file managed `patch`, so a key path means the same thing at
install time and at provision time.

**Variables and settings are separate blocks**, both embedding one `Control` type so the UI can
render either kind with no new component (`varfields.html`): a variable shapes how the server is
*built* — reaching a command, an env value, an install step, or a mount — so changing one rebuilds
the pod, while a setting is written into the game's own configuration and declares its destination
(a config file key or an env var). Settings also carry a tri-state absent/empty/set, letting a
game whose own image rewrites its config be told to leave a key alone — something schema 2 could
not express. `seed.ResolveDestinations` separately resolves each setting's destination once per
rebuild, so the pod builder and the config writer read from one result and can never disagree
about whether a setting is present. See conventions.md's "Variables and settings" section for the
exact value semantics, including how `servers.settings` stores only the operator's own overrides,
never the seed's defaults.

**A config file declares how it is managed**: `always` rewrites it wholesale (the default, and
schema 2's only behaviour), `once` writes it only if absent, and `patch` sets just the keys the
seed and its settings name, through `internal/configfile`. Patching is the only thing on the
provisioning path that reads from a node, and a read that fails or truncates degrades to writing
the declared keys alone rather than failing the rebuild — conventions.md adds the corollary that
such a read is never merged into, since writing it back would delete whatever it didn't reach.

**Readiness is a declared mode** — `immediate` (the default, unchanged from what every seed did
before, so a seed asking for nothing else gets no `ReadySpec` at all), `log`, `port`, or
`healthcheck` — replacing schema 2's `logs.ready` substring, which four bundled seeds declared and
nothing ever matched: making readiness depend on a match risked stranding a healthy server in
`starting` forever (ADR-067). `mode: port` needs no game-specific knowledge, which makes it the
right first choice for a game added blind. conventions.md's Readiness section covers the
mode-by-mode mechanics in full, including which restarts re-establish it and why `logscan` stays
the one line assembler for both readiness and log-value extraction.

**Container images may be named symbolically.** `image: {base: steamcmd-proton}` resolves
through the control plane to the right registry, owner and channel at provision time; a
verbatim `ref:` still works for any third-party image. This exists because ADR-073 recorded a
real base-image fix that could not reach a node: a seed pinning `release-latest` is stuck on a
tag built only from `main`.

Each base carries a descriptor at `images/<name>/base.yaml`, embedded by `images/library.go`,
recording what it provides, which architectures it is published for, how it runs, and which
environment variables it honours. The registry name comes from that descriptor rather than from
assembling `"base-" + name`, so a base whose directory and seed-facing name diverge still
resolves to something that exists. Only the descriptors are embedded — a Dockerfile stays data a
human or CI builds, the same line ADR-049 draws for a seed's own `image/` directory. An unknown
base is a warning at load and an error at provision, never a load failure, since adding an image
would otherwise make an older binary reject a newer seed.

**A seed can carry its own branding**, served from `GET /seeds/{id}/assets/{kind}` where kind is
`icon`, `logo` or `banner`. The request names a *kind* and the seed says which file that is, so
no request-supplied path reaches the filesystem at all — a stronger guarantee than sandboxing
one, and a real difference, since a bundle can also hold an install script or a Dockerfile.
Bytes come from whichever layer the effective copy of the seed came from, highest first, matching
`seed.Merge`. Responses carry a restrictive CSP and `nosniff`: an SVG is a document that can
carry script and this one is served from the control plane's own origin. A server's page leads
with the banner (or the logo, when it declares no banner); `branding.accent` is reserved and
applied by nothing, because the accent tokens travel as a set and a seed supplying one of the
three can make its own page unreadable.

**An addon is an optional container** — `containers[].optional`, a map renderer or an admin UI —
shipped with the seed and provisioned only if the operator enables it; conventions.md's
Ports-and-allocations and Addons entries cover how `enabledContainers` keeps a disabled addon
invisible to allocation and to the pod spec. Ports are released on the next rebuild rather than at
the moment of the save, so the invariant holds for a server whose earlier save failed halfway.
Validation carries the rest: an addon cannot be primary, nothing required may depend on one, and
no template may reference one's port.

**A container's own web UI can get its own tab, served from a separate addon origin**
(`containers[].ui`, ADR-147, ADR-182) — the case a database admin tool beside a bundled database
exists for. Any number of containers may declare one (ADR-154) — a Director control panel and a
database manager beside it, say — each identified by its own container `Role`, which is already
guaranteed unique within a seed; the only constraint left is that two tabs may not share a `ui.tab`
label, so the strip never shows two indistinguishable entries. Each tab appears only while its
container is currently enabled. `GET /servers/{id}/addon/{role}` is the ordinary tab chrome around
an iframe for one addon; the addon itself is never served from the UI's own origin.

**It is served from a second listener with an origin of its own** (ADR-182), configured in
`yggd.yaml` by `addon_http_addr` and `addon_public_url` — behind the Cloudflare tunnel, a second
public hostname. ADR-147 originally reverse-proxied an addon under the UI's own origin at
`/servers/{id}/addon/{role}/proxy/...`, which is what made every script an addon served run as the
operator viewing it, passing every same-origin check; that route is gone (404). With no addon
origin configured, a tab explains that the feature is off rather than serving anything: there is no
same-origin fallback. The tab's iframe points at `<addon origin>/a/{id}/{role}/enter` with a
60-second, single-use, HMAC-signed ticket (key in `<data_dir>/addon-ticket.key`) binding the user,
server, role and the UI page's own origin. The addon listener redeems it, re-checks
`servers.manage_addons` and that the addon is still enabled, and redirects into an addon session
whose 256-bit token is in the path, `/a/{id}/{role}/s/{token}/` (ADR-209) -- not a cookie, which a
browser would send to every addon on this one origin, letting one addon's script drive another's
session. The session is bound to the yggd session that minted it and re-validated at least every
minute (an upgraded websocket is closed when a re-check fails); an addon's own cookies are scoped
to its session's path, and its pages send no full URL to another origin. That listener serves
nothing of the UI: an entry, a wrapper page, the proxied addon under `/a/{id}/{role}/s/{token}/app/`,
and one script.
It never treats yggd's session cookie as authentication and strips every `ygg_*` cookie before
proxying — on a same-host, different-port deployment the browser sends yggd's session cookie there
too, since host cookies ignore the port.

**A wildcard `addon_public_url` gives every session a host of its own** (ADR-218):
`https://*.<domain>` serves each addon session from `<label>.<domain>`, a fresh 26-character
random label per tab load named in the session's ticket, with the addon at that host's root and
nothing rewritten. That is what an addon requesting absolute paths needs (FiveM's txAdmin calls
`/api/...` and `/login`); a seed marks such a tab `ui.root: true`, and a single-host addon origin
shows that tab as needing a wildcard instead of framing a broken page. The label is public, so
the session is a key in a host-only `HttpOnly` `SameSite=Lax` cookie set on that host at entry
and stripped before proxying. Every session being its own origin, add-ons are isolated from each
other by the browser itself, cookies included. Only a session-shaped label is ever served, so a
first-level wildcard covering the UI's own host name is accepted.

**An add-on's port is private, and the proxy reaches it through the agent** (ADR-216). A
container's `ui.port`, and every port of `kind: web`, is published on the node's loopback alone,
never on its network, so nothing but the node itself and Yggdrasil can reach a database admin tool
or a game's web panel. The proxy asks the node's agent for a tunnel (protocol 20): `TunnelOpen`
down the persistent stream names the server, the container and the port inside it; the agent dials
that container at its address on the pod network, or through its loopback binding where the host
cannot route to pod networks (rootless Podman), and carries the connection over its own `Tunnel`
call, off the persistent stream. The control plane names a port, never a host: the agent dials only
what its runtime reports for that pod's container (`Runtime.Endpoints`). The tunnel is accepted only
from the node it was asked of, and its control-plane end is an ordinary `net.Conn`
(`hub.DialTunnel`). The proxy still waits until the addon container is reported running from a
start no earlier than its UI port's allocation (S47), so a port pinned in Settings whose rebuild has
not happened yet reads as "rebuild first". A node whose agent is below protocol 20 shows the tab
with "update the agent". Proxying rather than linking is still deliberate: a direct link breaks in
an iframe the moment the operator reaches the UI through the tunnel (mixed content), and there is
no reachable address to link to any more. The proxy strips an addon's own `X-Frame-Options` and any
CSP `frame-ancestors` directive from its response (ADR-151) — Adminer's own `X-Frame-Options: deny`
would otherwise defeat the one thing this exists for — and adds its own
`frame-ancestors 'self' <UI origin>`, nosniff, and a referrer policy; the UI's own CSP `frame-src`
names the addon origin. An image that cannot be told what to bind to at all declares
`container_port` (ADR-150), which is then the port the tunnel asks for — Adminer's own standalone
server always listens on a fixed 8080. The allocations and server pages show a private port as
"private" rather than as a connect address.

**A seed's own database gets a built-in tool** (ADR-217). A container declaring `database:`
(engine mariadb, mysql or postgres, its port inside the container, and templated `user`, `password`
and `name`) gives the server a Database tab for whoever holds `servers.manage_database`. The control
plane signs in itself, over `hub.DialTunnel`, with the MySQL and pgx drivers given the tunnel as
their dial function, so the database's port is never published at all and its credentials never
reach a page. The tab lists databases and tables, describes a table, pages through its rows, and
runs one statement at a time (up to 500 rows shown, 30 seconds each, a second statement after a
semicolon refused on MariaDB/MySQL); every identifier the tool puts in SQL is one the database just
listed. Each console statement is audited by its verb, size and digest, never its text.
`internal/control/dbtool` does the work and knows nothing of HTTP. This replaces the Adminer and
CloudBeaver add-ons the database seeds used to ship. Since ADR-232 the tab is an explorer: the
databases and a filterable table list in a sidebar, the chosen table's rows and (folded) its
structure beside them, rows and results as data tables that sort, filter, hide columns and export
CSV, and a console where Ctrl+Enter runs and the statements run in this browser tab are offered
again (session storage only).

**A seed can declare the game's admin tools** (ADR-231). `tools:` lists things inside the game
(characters, players online) and actions on one of them or on the whole tool, each run as a SQL
statement through the database tool's tunnel, an RCON command (the top-level `rcon:` block names
the port and password; the client is `internal/shared/rcon`, run by the control plane over
`hub.DialTunnel`, so no agent protocol change), a console line (written through a short-lived
console subscription, whose next two seconds of output are the reply) or, since ADR-246, a command
run inside one of the pod's containers (`exec`: the agent runs the argv through `Runtime.Exec`,
asked by protocol 25's `ContainerExec` request/reply, `hub.ContainerExec`; its output is the reply
and a non-zero exit a failure; template functions `dict`, `json`, `b64`, `int` and the like build
a structured message without splicing a typed value into it). Inputs are seed controls,
rendered by the same `varGroupBody` partial as a server's settings. A value an operator types or a
row carries reaches SQL only as a bound parameter (`seed.BindSQL`), and a row action posts only the
row's key: the list is run again and the action acts on the row with that key, so no row value
comes from the browser. An input can be a picker over a tool's list
(`options_from`): the form reads the list into a combobox, and the run reads it again and refuses a
value that is no longer one of its rows, the same rule. A command or confirmation reads the rest of
the chosen row from that second read as `.Picked.<input>.<column>` (ADR-248), so a teleport sends a
player to where the picked one stands without either position coming from the browser. A tool appears on the **Tools** tab of every server that runs its
container (the database for SQL, the primary for RCON and the console, the named container for
exec), and on the cluster's Tools
tab when that container is one of the cluster's `services`, run on the member that runs them
(and only while that member runs it: an optional service's tool is left out until it is enabled).
`servers.use_tools` and `clusters.use_tools` gate them; every action is audited
(`server.tool.run`) by tool, action and row key, never its inputs. An action with inputs is a form,
then a confirmation page that shows the seed's question with the values filled in, then the run;
one without inputs is a one-button POST with its confirmation. Since ADR-232 each list is its own region: a page load renders skeletons that each fetch
their list, so a slow game holds up only its own card; lists are data tables (sort, filter,
page, columns, CSV); an action with inputs opens in the side drawer, where its confirmation and
any refusal stay, and its result replaces the page in place. `internal/control/tools` does the
work and knows nothing of HTTP; `toolCard`, `toolRowMenu`, `toolButton`, `toolOutcome`,
`toolsBody` and `toolActionBody` in `components.html` render both tabs. A list marked
`overview: true` is also a card on the Overview, the cluster's or the server's (ADR-244), for a
viewer holding the same permission: `overviewToolCard` loads the list from the Tools tab into the
card itself and again every minute while the tab is visible (the `defer` component's
`data-regions` and `data-refresh`). The card is deliberately not a region of the Overview, which
renders no tools, so a live re-read of the Overview never redraws it.

**A tool or a script can call the game's own HTTP API** (ADR-258; seed-spec §17, §19). A seed's
top-level `api:` names a tcp port of one of its containers, a base path, whether it speaks TLS and
the credential (Basic, a bearer token or a header, templated). An `http:` run names a method, a
path and a JSON body; scripts get an `api` module (`get`, `post`, `put`, `patch`, `delete`) behind
`uses: api: read|write`, a read grant, a panel's data functions and a preview calling GET alone.
The call goes over `hub.DialTunnel` like the add-on proxy's (`apiBackend`, `tools_api.go`), so the
control plane names a port, never a host, and a `kind: web` port stays on the node's loopback; no
agent protocol change. A path value from an input or a row is percent-escaped segment by segment,
a body is encoded by the control plane field by field, and a call is bounded (10 seconds, 64 KiB
out, 1 MiB in, no redirects, no proxy). A list's rows are the objects of the array its `rows` path
names in the JSON reply (`internal/shared/jsonpath`, the walker a version check uses). Palworld,
whose RCON is deprecated, is the case it was built for. A list may POST, and a dotted body field nests
(ADR-260), for an API that takes every call at one endpoint (Satisfactory's `/api/v1`).

**A seed can lay out pages of its own and its Overviews** (ADR-249, phase 1; seed-spec §18).
`panels:` are trees of text, stat tiles, data tables, cards and grids filled from tool lists,
each a tab (`/servers/{id}/panels/{panel}`, `/clusters/{id}/panels/{panel}`) where a server or a
cluster's services run every tool it reads. `views:` arrange a server's or cluster's Overview on
a 12-column grid of cells stacking named blocks (Yggdrasil's own, `tool:<id>`, `panel:<id>`);
everything above the Overview stays Yggdrasil's, and a seed with no view gets
`seed.DefaultServerView`/`DefaultClusterView`, which are today's layout. Every block is one
partial in `views.html`, and the server's side column is one live region per block, so a block
moves without losing its live updates. `panelBuild` (`panels.go`) reads each list once per
request; each data component is a region of the panel's page, deferred there, and on an
Overview the panel's components load from that page in one request and again every minute.
Panels and tool blocks show only to holders of `servers.use_tools`/`clusters.use_tools`, and a
viewer without it gets the rest of the view. Nothing a seed writes reaches the browser as markup,
so the CSP is unchanged.

**A panel can run the seed's own Starlark scripts** (ADR-250, phase 2; seed-spec §19). A stat or
table reads `script: <id>.<function>` and an `actions` component, or a script table's row actions,
run one. `internal/control/scripting` is the runner and the capability broker: a fresh thread per
call with a step, time, call and output budget, and the modules `db`, `rcon`, `console` and `exec`
as the only way out, each refusing access the seed's `uses:` does not declare or an operator has
not allowed. Its backends are the tools' own (`scriptBackends` over `toolBackends`), so a script
reaches exactly the containers a tool would. A run's database statements are one transaction
(`dbtool.Tx`), read-only unless the seed may write, committed only when the run succeeds. Grants
are `seed_grants` rows set on `/seeds/{id}/access` (step-up) and read for every run; a later seed
version asking for more than a grant covers is not allowed until allowed again. A script panel is
offered where every container its scripts could reach runs (`panelContainers`, from the modules
each file names). Actions audit as `server.panel.action`, by digest.

**The seed editor designs them** (ADR-251, phase 3). An *Interface* tab edits panels and views
and a *Scripts* tab `uses:` and the scripts. Panels and views travel in the form as one JSON
document each (`panels_json`, `views_json`, decoded as YAML by `seedform`), which
the panel and Overview designers edit (ADR-255, ADR-256, below); without the script the document
is the editor. `POST /seeds/design/preview` renders
the unsaved panel through the panel partials, each component marked with its place so a click
selects it, on sample data (`sampleSource`) or live against one of the seed's servers whose tools
the author may use, after a recent step-up, under the stored grants with the database read-only;
actions never run in a preview.

**Panels are designed full screen, from a component library** (ADR-255). The Interface tab lists
panels as cards; opening one shows the designer over the editor in three numbered zones: the
library (`designerLibrary`, exactly the components the format holds) with a tree of the panel,
the panel as it renders at desktop, tablet or phone width, and the selection's settings in
Content, Data, Behaviour and Access tabs. Components are dragged or clicked onto the panel, into
cards, columns, tabs or the empty boxes the preview draws (`designEmpty`); `static/panel-designer.js`
edits the same `panels_json` document and Save panel submits the editor's own save.

**Overviews and the fleet card are laid out on a picture of the page** (ADR-256). A view block is
its name or a mapping with `show_when`, `empty`, `refresh` and `access`, decided on the control
plane (`blockAllows`, `buildSeedView`), so a hidden block is never sent and never widens a role.
`views.services` lays out a services server's Overview, falling back to the server layout, and
`views.card` puts up to three stat facts on each fleet card: the fleet page renders a deferred
region per card (`/servers/{id}/card-facts`), read through the panel stat code and kept a minute
per server (`cardFactsCache`), so the page's live re-renders read nothing. The Interface tab shows
a card per page and `static/overview-designer.js` opens it full screen: 1 Blocks (Yggdrasil's
blocks by plain name, `overviewBlocks`, then the seed's panels and lists), 2 the page (Yggdrasil's
top part drawn locked above rows of columns that blocks are dragged into and whose edges resize
them), 3 Set it up. It edits `views_json`; a page left alone stays on Yggdrasil's layout and is
not written.

**The Interface tab is a home of cards** (ADR-257): panel cards say whether each panel is shown
(a tab, or placed by a layout) and what it holds; a new panel starts from a starter (empty, a list
with buttons, a settings form, a dashboard) filled from the seed's lists (`starterTools`) or script
functions; layout cards draw their rows and columns; and panels are borrowed by picking them from
the installed seeds that offer any (`borrowableSeeds`, `static/borrow-panels.js`), which fills the
same imports rowset the form submits.

**Scripts reach files, the web, their own store and the server, and run from triggers**
(ADR-252, phase 4; seed-spec §20). The broker gains `files` (paths the seed declares under the
server's directory, through the agent's file sandbox), `http` (declared hosts over https, through
`netguard`, every redirect held to them too), `kv` (JSON values in `seed_kv`, scoped to the cluster
when the run is on the member running its services and to the server otherwise) and `server`
(state and players; start, stop, restart through `runLifecycle`). Store writes, file writes and
server actions wait for the run to end well and its transaction to commit; a panel's data
functions and a preview may read them and change none, and a button's server action also needs the
user's `servers.lifecycle`. `ctx.now` is the run's start. `triggers:` run a function every N
minutes from the scheduler's minute tick (`web.RunSeedTriggers`, no new poller) or on a join or
leave from `hub.PlayerObserver`, as the seed under its grants (`trigger` is a kind of its own), on
every running server whose pod runs what the script reaches; at most eight at once and never two of
one trigger in one scope. Each one's last run per scope is in `seed_trigger_runs`, shown on the
Access page, and a deleted server or cluster takes its scope's store and records with it.

**Scripts reach outside hosts over SSH, and seeds share panels** (ADR-253, phase 5; seed-spec
§21). A seed names hosts by labels (`uses.ssh`), never addresses: an administrator adds hosts on
the Security page (`ssh_hosts`, the host key pinned when added) and binds each label of each seed
on its Access page (`seed_ssh_hosts`). `internal/control/sshhost` signs in with the control
plane's own key (`pki/ssh.key`, its public half shown there), refuses any host whose key changed,
any node's address and every special-purpose range, and quotes argv word by word. `imports:` copies
another seed's script panels, their scripts and their translations into a seed once every seed is
loaded (`seed.ResolveImports`); the borrowed scripts run under the borrower's `uses:` and grants,
and the editor writes only the seed's own (`Seed.Own`). A locale's `panels.<id>` translates a
panel (ADR-235's tools rule extended), its components' words keyed by the authored text.

**A panel is built from a component library, with conditions and access** (ADR-254; seed-spec
§22). Beyond text, stats, tables, cards, grids and buttons a panel has headings, dividers, alerts,
tabs, facts, charts (a server-drawn SVG in the series colours), lists, single values shown as a
badge, a progress bar, code or a time, and forms (fields filled from a `load` function, saved by
one action). A table's columns can be formatted the same ways. `show_when` on a component and
`enabled_when` on an action are single comparisons (the server's state, or a value from a source),
decided by `panelBuild` and decided again by `runPanelAction` when an action is posted, so a
hidden or disabled button cannot be posted; a `show_when` reading a source is a region of its own.
A panel's `access: view` opens it to every viewer (`mayOpenPanel`, `openPanels`), a component's
`access` narrows to `tools` or `lifecycle` (`panelAllows`), and every action needs at least the
tools. `refresh` sets how often a component is read again.

**A container's `ui` may also declare `login`, to auto-submit its own login form** (ADR-152,
ADR-182) — values yggd already knows (a generated database password, a fixed username) rendered
through the same templating every other seed string uses. They are rendered only into the addon
origin's wrapper page, only after its ticket is redeemed, and only on the first wrapper load of an
addon session — never into a page on the UI's own origin. The wrapper frames the proxied addon on
that same addon origin, so `static/addonlogin.js` (served there as `/_ygg/addonlogin.js`) can poll
the iframe's `contentDocument` for a password input, fill each named field, and submit the form the
addon itself rendered once one appears; it removes the credential from the DOM before polling and
forgets it on every exit. A later internal navigation inside the addon finds no password field and
does nothing, so this never re-submits credentials into a page the operator is already signed into.
Adminer's own login form takes a per-session CSRF token from the page it just served, which is
exactly why this runs client-side rather than as a second server-side POST built without ever
having loaded that page.

**A port declares what it is for** (`kind: game|query|rcon|web|voice|other`), and a seed may
declare a **connect** block — a URI a client understands, an address to copy, or both. It is
rendered per request rather than stored, because it templates over the node's address, which can
change and can legitimately be unknown (ADR-065); with no address known it renders nothing at
all, since a bare port reads as incomplete and a URI with an empty host does not. The URI becomes
a Join button only for an allowlisted scheme (`steam`, `minecraft`, `ts3server`, `mumble`,
`fivem`, `http`, `https`, `seed.ConnectSchemeAllowed`): a seed is third-party data, and the
denylist this replaced still let an OS protocol handler such as `ms-msdt://` through (ADR-179).

**A command can reach the node's address directly, with no port joined to it** (ADR-128).
`TemplateData.NodeAddress` is the same address the connect block and every allocation's endpoint
already resolve at render time (ADR-065) — `Endpoint` joins a port onto it, `NodeAddress` is the
bare host, for a flag that needs one on its own rather than "host:port". ARK Survival Ascended is
the first consumer: `-PublicIPForEpic={{.NodeAddress}}`, which tells Epic Online Services what
address to hand a connecting client, wrapped in `{{if .NodeAddress}}...{{end}}` so it renders to
nothing rather than an empty flag while the node's address is not known yet — degrading exactly
as a connect block already does, not a second rule for the same ambiguity. Every render site that
already builds `Endpoint` from a real node address builds `NodeAddress` from the same call, so the
two can never name different hosts.

**A seed can carry its own migrations.** Stored values are keyed by name, so a bare rename
silently discards what every operator chose — ADR-074 declined to rename Valheim's
`crossplay_flag` for exactly that reason, since losing the stored value would have turned
crossplay back on wherever it had been turned off. `renamed_from` and a `migrations:` block
(`rename`/`drop`/`rewrite`/`promote`) carry values forward instead; conventions.md covers the
idempotence rule that lets nothing be recorded per server.

**A schema 2 document still loads.** It is up-converted before validation, so a catalog bundle an
operator already installed keeps working and there is exactly one shape in memory. The converter
deliberately drops `logs.ready`/`logs.crash` rather than translating them: nothing consumed them,
so dropping changes no behaviour, while translating would make readiness depend on a substring
nobody verified.

ARK's three ports are all independently allocated — each scanned from the node's port range,
which since ADR-061 is the whole candidate pool: a `default:` documents the game's conventional
port and the authoring form's preview value, and is never offered as an allocation preference.
Some games hardcode a relationship
between two ports instead: Valheim's Steam query port is always `game_port + 1` inside the
binary, with no flag to set it separately. `offset_from`/`offset` express that (ADR-048) —
mutually exclusive with `default`, since a derived port has no preferred value of its own:

```yaml
ports:
  - { name: game,  protocol: udp, default: 2456 }
  - { name: query, protocol: udp, offset_from: game, offset: 1 }
```

A multi-container seed adds dependencies and healthchecks:

```yaml
containers:
  - role: postgres
    image: postgres:16
    healthcheck: { command: "pg_isready -U game", interval: 5s, retries: 20 }
    volumes: [{ from: pgdata, to: /var/lib/postgresql/data }]
    backup: { pre: "pg_dump -U game -Fc game > /backup/game.dump" }

  - role: game
    primary: true
    image: ...
    depends_on: [{ role: postgres, condition: healthy }]
```

### The v1 test targets

**Minecraft Java and Bedrock** exercise the seed schema on single-container servers:

| | Java (Paper) | Bedrock (BDS) |
|---|---|---|
| Primary port | TCP 25565 | **UDP 19132** |
| Licence gate | `eula.txt` written before first boot | none |
| Memory | `-Xmx` **and** the container limit | container limit only |
| Architectures | `amd64`, `arm64` | **`amd64` only** |

**ARK** exercises shared installs and clusters. **Dune Awakening** is what motivated
multi-container pods, and is named here as the case the axis was designed for rather than as a
target: it has no public dedicated-server image, so the pod mechanism is proven against a
synthetic game+database+broker seed instead (see phase 6 below). Between them the three axes are
covered.

**Architecture.** Nodes report their architecture and seeds declare what they support;
invalid placement is rejected with a clear error rather than an opaque exec-format crash-loop.
Placement scheduling is deferred until a mixed fleet exists (ADR-016).

### What the seed catalog covers

The seeds themselves live in `arasoi/yggdrasil-seeds` (ADR-081, ADR-087), which is where they are
authored, versioned and published, and where what each one covers is documented next to it. This
document describes the *format* and the machinery; the catalog describes the games.

That repository publishes a growing set of seeds across three channels — including ARK Survival
Ascended, ARK Survival Evolved, Minecraft Java (Paper), Minecraft Bedrock, Valheim, Vintage Story,
Palworld and Empyrion at various stages of promotion — exercising both ends of ADR-018's install
model between them: a shared SteamCMD install mounted read-only with per-server writable overlays
and cluster support at one end, and an image that installs the game itself with no install block
at all at the other. Phase 5's exit criterion is stated against one of them and is tracked in the
phase table below, not here.

**The exact roster and per-channel counts are deliberately not stated here**, since this
paragraph has already gone stale twice trying to keep one current — the catalog is a separate
repository on its own release cadence (ADR-081) that no test in this one can see. Check `/seeds`
on a running control plane, or the seeds repository's own channel releases, for what is actually
published right now.

**What this repository keeps is a fixture corpus**, `internal/seed/seedtest`, six bundles written
for coverage rather than for play. It exists because the embedded set was never only a shipping
mechanism: eighteen test files swept it, and `seedform`'s round-trip sweep in particular is the
mechanical guard against the drop-on-save bug this codebase has recorded four times. Deleting the
seeds without replacing the corpus would have deleted that guard.

The corpus is deliberately not a copy of what shipped — a vendored copy nobody updates is the
same second-writer drift ADR-087 removed — so each fixture names the corner it owns:

| Fixture | Owns |
|---|---|
| `shared-install-cluster` | a shared refcounted install, read-only mount with writable overlays, cluster args, a steamcmd step, ini settings behind `manage: patch` and `importable` |
| `derived-port-logs` | an offset-derived port, `logs.values` and `logs.events`, `ready: {mode: log}`, `renamed_from` and a rename migration |
| `env-settings` | settings with `env` destinations, the absent/empty/set tri-state, `promote` migrations, and no install block |
| `file-settings` | config files managed `once` and `always`, `source_path` templates, `show_if`, and the RCON-needs-a-password template guard |
| `many-groups` | enough groups to cross `varSection`'s tab threshold, every control type, and a JSON config where numbers and booleans must render unquoted |
| `addons-branding` | an optional addon container, branding files with real image bytes, a `connect` block, a multi-container pod with health gates, volumes, backup hooks, a `once: true`/`completed` dependency, two `ui:` tabs — one bare, one with `login.fields` — and a script panel with `uses:` and a server view |

A test that needs something none of these declares should add a fixture rather than reach for a
published seed: a fixture states the property it is there for, where a shipped game states only
what that game happens to need.

### Seed bundles, authoring UI, and Steam integration

ADR-049's directory-per-seed layout is built. A seed is a directory — `<data_dir>/seeds/<id>/`
(catalog) or `<seeds-dir>/<id>/` (operator) — each holding a `seed.yaml` manifest plus,
optionally, real config-file templates under `configs/`, referenced from the manifest by
`ConfigFile.SourcePath` rather than `ConfigFile.Template`. `internal/seed.LoadDir`/`LoadFS`
resolve `SourcePath` against the bundle directory into `Template` before validation runs, so
`validateTemplates`'s load-time dry-render needed no changes — exactly the seam ADR-049 planned.
The schema bumped to 2 accordingly; a schema-1 seed (single flat YAML file, inline templates
only) is no longer accepted.

The seed authoring UI covers the **whole** of schema 3 (ADR-079). `/seeds` lists every seed
(catalog and operator, badged by source), `/seeds/new` and `/seeds/{id}/edit` write
straight into the operator's `--seeds-dir` as a real bundle directory, and saving triggers an
in-process reload (`internal/control/web`'s `reloadSeeds`, guarded by a mutex around `s.seeds`) —
a seed created or edited through the UI shows up in "New server from seed" immediately, no
restart. Editing a *catalog* seed materialises an operator copy with the same id on first save,
resolving the open question ADR-050 originally left unanswered — and taking that seed out of the
catalog's reach, since an update replaces a bundle wholesale and the operator layer sits above it.

The form has real fields for every block: identity and branding, the install's ordered steps (all
nine executable ops), writable paths and the file denylist, cluster support, containers with their
ports, env, volumes, dependencies, healthcheck and backup hooks, variables and settings sharing
one control renderer, groups, config files, readiness, crash detection, stop, log values and
events, connect, backup, and migrations. **Rows repeat** — `static/seedform.js` clones a
`<template>` prototype and renumbers a placeholder token — which is what retired the fixed row
counts the old form padded to, along with the three `guidedEditable` checks whose only job was to
refuse a seed that exceeded one. Three of the four recorded drop-on-save bugs were that pattern
failing.

`internal/control/web/seedform` owns the form's shape: `Decode` turns `url.Values` into a
`seed.Seed`, and `Encode` is its inverse, existing so that every seed in the fixture corpus
round-trips unchanged and does so idempotently — the mechanical answer to a failure this codebase
has recorded four times: a seventh variable, a `Required` flag, an offset relationship, and a
`logs.values` block, each found only after it shipped, by someone noticing a value had vanished.
Two further tests join the halves: the rendered page must emit every field name the decoder reads,
and each row prototype's path shapes must match a rendered row's, so a row added in the browser
submits the same field set as one from the server.

Decoding is index-driven, not count-driven, with indices collected from what was actually
submitted, so a row deleted in the browser leaves a gap and nothing downstream cares (the same
discipline conventions.md states for this exact code, ADR-079). Each discriminated block (an
install step's `op`, a setting's destination, a control's `type`) reads only the fields its
selected case accepts, because the form renders them all and hides the rest, and `Validate`
rejects a field that does not belong.

**Branding images are uploaded, fetched from a URL, or taken from Steam**, and land in the seed's
own bundle directory (`internal/control/branding`) — so publishing the seed carries the artwork to
everyone who installs it, which is what makes this worth storing rather than hotlinking. A fetched
URL goes through the same `netguard` client as a version check (ADR-179): `seeds.manage` can be a
narrow custom role, so artwork on a LAN host is uploaded rather than fetched. Steam is
not a third mechanism: it resolves an app id to an image and then takes the URL path. The app id is
its own field rather than the install step's, because they are often different — Valheim's
dedicated-server tool has no store page while its base game does, and the same holds for ARK
(2430930 versus 2399830).

**Which image is the operator's choice, not the app id's.** Each slot offers a gallery of every
piece of artwork Steam actually has, from two sources that are each incomplete alone: the Store
API's own fields (header, the capsules, the page background) and the well-known per-app CDN paths
it does not return — the portrait capsule, the wide hero, and the transparent `logo.png`, which are
the three that fit a seed's own icon/logo/banner slots at all. Taking the header for every slot,
which is what this did before, put a 460×215 banner in the icon and the logo.

Those CDN paths are a convention rather than a contract, which ADR-051 treated as disqualifying
when it rejected SteamDB. What makes them acceptable here is that **nothing depends on one
existing**: every candidate is probed with a HEAD before it is offered, so a Valve change shows
fewer choices rather than breaking the picker or the save — and an app with no store page, which
is the ordinary case for a dedicated-server tool app, correctly yields an empty gallery that says
why. The gallery is ordered by which slot an image suits and never filtered, since the shape is a
suggestion and an operator who wants the hero art as an icon knows something the heuristic does
not. With nothing picked the header is still taken, so a save that never opened the gallery — or
one made with JavaScript disabled — behaves exactly as it did before.

The bytes decide the filename: a raster is decoded with the standard library and stored as
`<kind>.<detected ext>`, never as what the upload was called (conventions.md's Seed branding rule,
ADR-079) — so a file named `icon.png` whose contents aren't actually a PNG is refused rather than
served as one from this origin. SVG stays refused on this path even so, because a published
bundle's images are served from *other* operators' origins, where a hand-placed SVG in your own
bundle is a purely local decision about your own control plane. Nothing is written until every
fetch has succeeded, so a save can never leave a manifest naming an image that was never
retrieved.

`guidedEditable`'s allowlist stays at full coverage, so it keeps guarding not today's gaps but the
*next* field added to `seed.Seed`: one nobody has taught the form about is unrepresentable by
default and falls back to the raw-YAML pane — the same discipline conventions.md describes for
`guidedSeedFields`/`unrepresentableSeedFields`. That pane is now a co-equal path rather than a
fallback, and both routes converge on the same `internal/seed.Parse` and `Validate` every seed
loads through.

**The editor is organised into tabs beside
a validation rail** (six since ADR-185, seven since ADR-234, eight since ADR-237, ten since ADR-251 — see below), a visual pass over the same form above rather than a new one (ADR-079's
amendment). Every tab's fields stay in the one `<form>` regardless of which is showing —
`static/seedtabs.js` toggles `hidden` client-side, so a hidden tab's inputs still submit and the
page is every field, unfiltered, with the script absent. The rail runs the same `Validate` a save
already gates on (at most one error, since `Validate` fails fast at its first problem) plus every
`seed.Lint` warning, and a tab's own count badge is the same two checks re-grouped by which tab
each one's field name points at — approximate, since `Validate`'s error text is a sentence with a
topic prefix and not a structured path, but a hint costs nothing a save does not already need.
The rail carries a **resolved command preview**: the primary container's command rendered against
every declared variable, setting and port default (`seed.MergeStored` plus the same
preview-before-allocation rendering server creation already does), so an author sees what a fresh
server would run without creating one. The Install tab's own footer is deliberately **Validated**,
never *Ran* — nothing here executes a step against a node, only the schema and template checks
`Validate` already runs.

Repeated rows — containers, ports, variables, settings, install steps — render as `.entry` cards
with a header (name, type, required/secret chips) over a collapsible body, and an install step
additionally carries a numbered spine. Markup only: every row's `name=` attributes are byte-for-byte
what they were, which is what lets `seed_form_template_test.go`'s round-trip checks stay the proof
that a save cannot silently drop a field, unchanged by any of this. Branding moved into a dialog —
still the same three bundle-relative slots (icon, logo, banner) schema 3 actually has, named by
where each appears rather than by pixel size — reached from the Art tab, with each control
associated to the outer form via `form="seedform"` rather than nested inside it (conventions.md's
two-forms-cannot-nest rule, ADR-079): nesting would mean the dialog's own `<form method="dialog">`
close button falls back to submitting the outer form instead of dismissing the dialog.

**ADR-185 reorganised the editor's layout and flow without changing a field name.** The tabs are Identity, Art, Containers (containers, readiness, crash, stop, log rules), Configuration (variables, groups, settings, config files, migrations), Install and Storage and network (writable paths, backup, cluster, connect) — the old Runtime tab held eleven sections and Networking two. Each checks-rail item links to the field it is about rather than only its tab, and presentation suggestions are kept apart from warnings. Every repeatable row can be moved up or down (renumbering its fields, since the decoder orders by index), removed, and — for variables, settings, containers, steps, config files and migrations — folded, with a filter and Expand/Collapse all on a long list; a card's title follows what is typed. Save is sticky, the page warns before unsaved changes are lost, and a save lands back on the seed's own editor, on the same tab, with a notice. The raw YAML pane became an explicit Form | YAML switch that converts on the server and writes nothing, so the two can no longer hold different edits; a pasted seed that fails to save stays visible beside its error. The artwork dialog sits outside the form, so closing it can no longer submit the seed. The install step's app id has a *Look up on Steam* button again (the cached `/seeds/steam-lookup` the chooser uses, reporting the app's name and whether it has a Linux build) and a SteamDB link, and the chooser's Steam start stores the app id for artwork and picks `steamcmd-proton` for a Windows-only app. Below 1100px the rail moves above the form, and nothing on the page is wider than a 375px viewport.

**A seventh tab, Tools, edits `rcon` and `tools`** (ADR-234), which a seed declaring them used to open in its YAML view for. A tool is a card of its list (backend, key, command or pattern, columns) and its actions (row and dangerous toggles, a confirmation, backend and command, and inputs), an input being the same control card variables use with the options a tool input may not carry left out and, for a select or combo, the `options_from` fields. The statement or command is one textarea beside a backend select, so only the chosen backend's field exists in the document. Tools nest four deep, so the editor's row placeholders gained two tokens, `__K__` for inputs and `__L__` for an input's options.

**`/seeds/new` is a chooser before it is a form**: from a Steam app id (looks up the same
`internal/control/steam` lookup `/seeds/steam-lookup` serves, and
seeds an `install.steps` steamcmd op from it), duplicating an existing seed (install, containers,
variables and settings carry over; branding does not, since the bytes live under the source seed's
own id and copying only the filenames would point at images that do not exist for the new one), a
base-image template, pasting YAML or JSON directly, or starting blank. Every path still lands on
the one guided form and the one save handler — the chooser only decides what `seed.Seed` that form
starts from.

**What this deliberately does not build**: a persisted draft record and an explicit Publish action
separate from Save. The original design sketch offered a reduced version precisely for this case —
keep saving straight through, one action, no autosave — and that is what shipped: `Save` still
writes the operator bundle immediately, exactly as it already did. Building a draft table, an
autosave endpoint, and a reconciliation story between an unpublished draft and the seed a server was
actually built from is real, separable scope, and the honest reduction was taken deliberately rather
than half-built. Live, as-you-type validation is the same call: the rail reflects the seed as it was
last loaded or last submitted, not a live re-check on every keystroke, which is consistent with every
other server-rendered form in this codebase and adds no new failure mode to reason about.

### Seeds can be published, not only downloaded

The catalog was one-way until ADR-079: `yggd` read `seeds.json` from a floating channel tag and
nothing could push one, so a seed authored on one control plane reached another only by copying
files. `internal/control/publish` is the outbound half, reusing `internal/seedpack` unchanged — so
a seed published from the UI and one packed by CI are byte-identical artifacts, and the version
rule that makes a catalog orderable is enforced by the same code in both. **Only the operator
layer is published**, never the merged set: republishing the catalog seeds an operator never
wrote, under their own channel, would mean a later catalog update silently changing what they
were shipping.

**The catalog has a repository of its own** (`catalog.DefaultRepo`, `arasoi/yggdrasil-seeds`),
separate from the one publishing binaries and container images. Publishing replaces a release
wholesale — the tag floats, so the existing release is deleted and recreated — so a repository
that is also a publish target must hold nothing else worth losing. That separation is what makes
a catalog publishable from a running control plane at all rather than only by CI (ADR-081), and
everything below follows from it.

`publish.ResolveTarget` refuses `arasoi/yggdrasil-releases` as a checked error,
case-insensitively, even when set deliberately, for the narrower reason that a wholesale release
replacement there would take out the distribution itself — not because it is the repository this
control plane reads its catalog from, which stays the ordinary, safe case for whoever maintains
one (conventions.md's Configuration section states the general refusal rule; ADR-081). For an
operator who is not the maintainer, GitHub's own permissions are the boundary, and the token's
Test action asks exactly that before they press anything.

**This path is for an operator with no CI**, or one publishing a catalog for their own fleet from
a seeds directory that is not a git clone at all; the project's own catalog instead leaves
`seeds.publish_repo` **unset**, since CI in the seeds repository is its one writer and an unset
target renders the Publish button inert ("Set a publishing repository in Settings first") rather
than risking a second writer.

Only one publish runs at a time per control plane; a second is refused rather than allowed to
delete the release the first is still uploading into (ADR-179).

Packing runs first and completely, before anything on the remote is touched. `seedpack` loads
every bundle through the strict loader and rejects a version `version.Compare` cannot order, so a
seed that would produce an uninstallable catalog fails while the existing release is still intact
— deleting it and *then* discovering the bundles are unpublishable would leave the channel empty,
which is worse than not having published.

`seeds.publish_repo` has **no default**, so publishing is off until an operator names a target, and
`seeds.publish_token` is a `KindSecret` (ADR-078) whose value cannot reach page data by
construction. The token carries a Test action that asks GitHub both questions worth asking — is
this token accepted, and can it write to that repository — because a valid token for the wrong
account authenticates fine and is exactly the misconfiguration that otherwise surfaces as a failed
publish much later. This is the first credential `yggd` holds that lets it write somewhere outside
itself; every other one is inbound-facing or read-only.

ADR-051's Steam integration is built: `/seeds/steam-lookup` (`internal/control/steam`, called
from `internal/control/web/steam_lookup.go`; called by the `/seeds/new` chooser's Steam card and,
since ADR-185, by a "Look up on Steam" button beside a steamcmd install step's app id, which
replaced the button whose orphaned script ADR-184 deleted) queries two
real sources — Steam's public, unauthenticated Store API for a name, description, and header
image (no longer made the seed's icon: the Art tab's picker offers an image shaped for each
slot, ADR-185), and a local
`steamcmd +app_info_print` for whether a Linux depot exists at all, the same authoritative check
ADR-047's own development used by hand for Valheim's app id. Results are cached in memory per app
id for an hour and the lookup is entirely on-demand — clicking the button, never a background
poller. At most two uncached lookups (this one and the artwork picker's) run at once; a third
answers "busy" rather than starting another steamcmd process (ADR-179). SteamDB is a plain search-page deep link next to the button, exactly as ADR-051 decided:
nothing in `yggd` parses or scrapes it. The two sources degrade independently: an app id with no
ordinary store page (confirmed live against Valheim's real dedicated-server app id, 896660, which
genuinely has none) still gets its Linux-depot answer, and a control plane host with no SteamCMD
installed still gets the Store API's polish, with the UI saying plainly which half it couldn't
check rather than guessing.

Not yet built: the optional icon image, seed-specific Dockerfile, and bundled sidecar "addons"
a bundle directory can *structurally* hold (ADR-049/ADR-050) have no consumer yet — nothing reads
or renders them, and the authoring UI's icon field is a plain text input (now prefillable from
Steam's header image, but still no file upload). Exporting a locally-authored seed as a shareable
archive (ADR-049) is unbuilt too, though the half it was missing — packing a directory — now
exists as `internal/archive.CreateTarGz`. None of this changes seeds' filesystem-only,
load-once-at-startup model (ADR-007) — a save is still a plain file write, reloaded the same way
startup already loads every seed.

### Seeds are downloadable, and versioned independently of `yggd`

A seed is data, but until ADR-060 the only way a fix to an embedded one reached an operator was a
new `yggd` release — so either `VERSION` climbed because a YAML file changed, or the shipped
seeds drifted behind the repository. Seeds now have their own release channel.

A catalog lives on release tags of its own — `seeds-develop-latest`, `seeds-qa-latest`,
`seeds-release-latest` — floating per channel the way ADR-038's binary channels do, in a
repository of its own (`arasoi/yggdrasil-seeds`, ADR-081), which carries the same three branches
and publishes each one's channel on push. Separate tags *and* a separate repository are both the
point rather than tidiness: sharing release.yml's tags would re-couple exactly what this
separates, and sharing its repository would mean a catalog publish replacing a release that
carries binaries. Each seed carries its own `version:`, and the packer refuses one
`version.Compare` cannot order, since publishing that produces a seed nobody could ever be told
to update.

**A release tag has exactly one writer**, since two producers feeding one floating tag would
clobber each other on every push. For the project's own catalog that writer is CI **in the seeds
repository** (`arasoi/yggdrasil-seeds`), where the branch *is* the channel: pushing to `develop`
publishes edge, and merging into `qa` or `main` promotes it. That mapping is the reason it lives
there rather than behind a control plane's Publish button — `internal/control/publish` takes its
channel from the `seed_channel` setting, which has nothing to do with what is checked out, so
branch and channel could disagree silently and promotion by merge would mean nothing. Publishing
to its own releases also needs only `GITHUB_TOKEN`, so no personal access token exists to manage.

*This* repository runs no seed workflow at all. It had one — `.github/workflows/seeds.yml`, which
linted and packed `seeds/library` and uploaded nothing — and ADR-087 deleted it along with the
embedded set it was checking: with no seeds here, the seeds repository's own CI is the only
checker, which is this section's one-writer rule applied to checking as well as publishing.
`make seeds-check` and `make seed-catalog` survive as author tools and now require `SEEDS=` naming
a checkout. `release.yml` still publishes
`ygg-seed-linux-<arch>`, because the seeds repository holds seeds rather than Go source and has to
download the packer — checksum-verified against `SHA256SUMS`, since building it there would need a
read credential for a private repository inside a public one's CI (ADR-081's amendment).

**`cmd/ygg-seed` is the tool the format exists for.** It scaffolds a bundle that already
validates, loads one exactly as `yggd` does, lints it, migrates a schema 2 manifest to schema 3
in place (on a `yaml.Node` tree, so comments and key order survive), packs a catalog, and imports
a Pelican or Pterodactyl egg best-effort — reporting everything it could not carry rather than
dropping it, since an egg's install is a bash script and a seed's is a fixed vocabulary of typed
operations. Nothing in it reimplements the format: a seed it accepts is a seed `yggd` accepts,
which is the property that makes it worth having at all. `ygg-seedpack` was a thin alias for its
`pack` subcommand and is gone — see ADR-060's 2026-08-12 amendment.

Seeds therefore load in **two layers** (`seed.Merge`, in order):

| Layer | Where | Why it is at this level |
|-------|-------|-------------------------|
| catalog | `<data_dir>/seeds/<id>/` | downloaded, updated on its own schedule |
| operator | `--seeds-dir/<id>/` | hand-authored, so a catalog update can never overwrite it |

There was a third beneath these — the set embedded in the binary — until ADR-087 removed it.
The catalog repository (ADR-081) is where seeds are authored and published, so an embedded copy
of the same content was a second producer of it that could only drift, and CLAUDE.md carried a
standing rule to keep the two in step by hand. **A seed now reaches a control plane through the
catalog or through `--seeds-dir`, and through nothing else.**

The property that cost is ADR-060's own reason for embedding: a fresh install no longer has seeds
with no network at all. `seed_channel` therefore defaults to `main` rather than to empty, so the
catalog is *listed* without being configured first — installing any of it is still one click per
seed, and setting the channel to empty still means no outbound call. An air-gapped control plane
installs bundles by hand into either directory, which is what the operator layer has always been
for. Both the startup log and the Seeds page say when there are no seeds and why, rather than
showing an unexplained empty list.

Downloaded bundles deliberately do **not** live in `--seeds-dir`: an update replaces a bundle
wholesale, and that operation must be structurally incapable of reaching hand-written content.
Each carries a `.ygg-source.json` recording channel, version, and digest — inside the bundle
rather than in a database, so a seed and its provenance cannot be separated and nothing can fall
out of sync with the filesystem. A bundle with no marker is one an operator placed by hand, and
the catalog neither claims nor deletes it.

`/seeds` lists what the catalog publishes beside what is installed, ordered by `version.Compare`
so a channel that has fallen behind reads "older" rather than offering a downgrade. Install and
update are the same action, and both end in the same in-process `reloadSeeds` a save through the
authoring UI already runs — a downloaded seed is usable without restarting `yggd`. An install is
staged, validated through the ordinary loader, and only then swapped into place, so a malformed
entry fails at download with the working copy untouched.

Trust is HTTPS plus the published `SHA256SUMS` (ADR-044's level, reused rather than
reimplemented), not ADR-040's signing key: a seed is parsed and validated before it can replace
anything, unlike an agent binary that executes with Docker-socket access on every node.
`seed_channel` defaults to `main` (ADR-087, since the catalog is the only way seeds arrive at
all); setting it to empty is still respected and means no outbound call, with the page offering
a channel picker instead that persists the choice to `yggd.yaml`.

**Where it is read from is a setting**, `seeds.catalog_repo`, defaulting to the project's own
catalog. That is the operator-added catalog path ADR-060 deferred, arriving as a repository name
rather than a free-form URL — so the trust level is unchanged (same tag layout, same published
`SHA256SUMS`, same parse-and-validate before anything is replaced) while a fork, a mirror, or a
catalog an operator publishes for their own fleet becomes a value rather than a build. It is
total: a stored value that somehow arrived empty falls back to the default rather than failing
the page an operator would use to correct it. The in-memory index cache is keyed by repository
*and* channel, since a channel-only key would answer with the previous repository's listing for
up to an hour after a switch.

**The checksum proves the bundle arrived intact, not that its author is benign** (ADR-179, S66).
A seed's install steps run on every node a server from it lands on, and its containers, commands
and backup hooks run there too, so a non-default `seeds.catalog_repo` is trusting that
repository's author with the whole fleet — the trust an operator already extends to a seed they
wrote themselves. `/seeds` says so, naming the repository, whenever it is not the project's own.
What the agent does bound is one specific reach: a seed `download` step's connections pass
`internal/shared/netguard`'s dial-time check under its private-allowing policy
(`BlockedExceptPrivate`), so a seed cannot make a node fetch its own loopback, link-local (the
cloud metadata endpoint included), CGNAT or other special-purpose addresses, while a mirror on
the node's own RFC 1918 or unique-local network stays reachable. The control plane's own outbound
fetches keep the stricter policy that refuses private addresses as well. No wire change: the check
is the agent's own, so an older agent simply fetches anything, as it always did.

**A bundle on disk that will not load is skipped, not fatal.** The catalog and operator layers
hold files the running binary never shipped, so a later validation tightening can invalidate a
bundle that was fine when it was installed, and refusing to start over it would crash-loop the
control plane with no UI left through which to remove it (the same `seed.LoadDirTolerant` rule
conventions.md states). Startup and the in-process reload both use it, logging each skipped
bundle at error level and falling through to the layer beneath. `LoadFS` stays strict, and is what
the base image library and the seed fixture corpus load through: those are compiled in or checked
in, so a failure there is a build defect rather than a file an operator installed.

## Container image library

A published seed's container image is typically either official (Paper's `eclipse-temurin`) or a
well-known community one (Bedrock's `itzg/minecraft-bedrock-server`) — nothing a seed author
writing an image from scratch could start from. `images/` (ADR-047) is a small, deliberately
generic base image library filling that gap:

- **`images/base-linux`** — Debian `trixie-slim` (moved from `bookworm-slim`, ADR-047's third
  amendment — GE-Proton needs a newer glibc than bookworm ships) with `tini` as `ENTRYPOINT`
  (correct signal forwarding: StopSpec's `SIGTERM` escalation only reaches the game if the
  container's PID 1 actually forwards it, which a bare shell does not), `ca-certificates`,
  `tzdata`, and a properly generated `en_US.UTF-8` locale.
- **`images/base-steamcmd`** — `FROM` `base-linux` (a `BASE_IMAGE` build arg, so a local build
  never needs a registry round trip), adding the `i386` architecture and 32-bit libraries
  SteamCMD needs, plus SteamCMD itself, pre-warmed at build time. Also installs
  `libcurl3t64-gnutls`: some Steam-distributed dedicated servers' own binaries link against
  curl's legacy GnuTLS-flavoured SONAME rather than the OpenSSL-flavoured build Debian installs
  by default, found live when Team Fortress 2's `replay_srv.so` refused to load without it
  (ADR-047's 2026-08-27 amendment) — the two builds share a SONAME but are ABI-incompatible, so
  only installing the real package fixes it. It installs LLVM's `libc++1`/`libc++abi1` too, with
  `libc++.so` linked to the runtime library, for an Unreal server built against libc++ (Pavlov
  VR, ADR-047's 2026-11-24 amendment). Its `entrypoint.sh` also stages SteamCMD's own
  native `steamclient.so` into `$HOME/.steam/sdk<32|64>` unconditionally on every container
  start, before the privilege-drop decision below — replacing a fix three seeds (Garry's Mod,
  Team Fortress 2, Palworld) used to duplicate by hand in their own launch command (ADR-125; see
  conventions.md's container-preparation rule).
  It also carries Xvfb, started by the same entrypoint only when a seed sets `YGG_XVFB=1`, for a
  native Linux server that refuses to start without an X display it never draws to — Core Keeper's
  Unity server (ADR-204). Xvfb's hard dependency on `libgl1` brings Mesa and LLVM with it, about
  220 MB on an image every SteamCMD install pulls.
- **`images/base-steamcmd-proton`** — `FROM` `base-steamcmd`, adding a pinned GE-Proton runtime
  and `umu-launcher` (ADR-047's amendment), for a Steam-distributed game whose dedicated server
  has no native Linux build at all and ships only a Windows binary. ARK Survival Ascended is the
  first consumer.
- **`images/base-java`** — `FROM` `base-linux`, adding a pinned Eclipse Temurin JRE (ADR-047's
  second amendment) — the same distribution Paper's own `eclipse-temurin` image is built from,
  for the next JVM-based seed that isn't Paper and so has no runtime image of its own to start
  from.
- **`images/base-dotnet`** — `FROM` `base-linux`, adding a pinned .NET runtime (ADR-047's second
  amendment), for a dedicated server that ships as a .NET application.

`base-steamcmd` has two consumers, and since ADR-057 the first is the more important. It is what
`internal/agent/install`'s `steamcmd` method runs to populate a shared install's read-only mount
— in a container, via `Runtime.RunOnce`, rather than on the node host as it did originally
(ADR-018's mechanism is unchanged; only where SteamCMD executes moved). It is also available to
a seed's runtime **container** wanting SteamCMD for itself — the pattern several community Steam
dedicated-server images use to validate or self-update at container start — which is what
`base-steamcmd-proton` inherits it for.
`base-steamcmd-proton` closes the gap `base-steamcmd`'s own entry used to name here: what a
genuine ARK image needs (phase 5's status below) now has both the SteamCMD half and the Proton
half built and verified against a real Podman host — the ARK image itself is still unbuilt.

**Every third-party input an image build fetches is verified before it is used** (ADR-183):
GE-Proton, umu and gosu against the checksums their publishers release, the SteamCMD bootstrap
tarball and Microsoft's `packages-microsoft-prod.deb` against a sha256 pinned in the Dockerfile
(neither publisher releases one), and Adoptium's apt key against a pinned fingerprint. Each pin's
comment says how to re-pin it, and a mismatch fails the build with a message naming the `ARG` to
check — a pin breaking on a deliberate upstream change is the intended cost.

None of the five bundle a game. The library's own design rule (ADR-047's amendment) is
environment only — runtime, its OS-level dependencies, and whatever launches it — with the game
installed into that environment afterward, the same read-only-install-plus-writable-overlay
split ADR-018 already uses for every other seed. Two independent axes, not one taxonomy: how a
game is *distributed*, and what language runtime (if any) it needs.

| Axis | Image | Covers |
|------|-------|--------|
| Distribution | `base-linux` | Anything with its own native Linux binary (a `download`-method install, or a game whose image contains everything, like Bedrock's) |
| Distribution | `base-steamcmd` | Any Steam-distributed game with a native Linux build |
| Distribution | `base-steamcmd-proton` | Any Steam-distributed game with **no** native Linux build |
| Runtime | `base-java` | A JVM-based server with no runtime image of its own |
| Runtime | `base-dotnet` | A .NET-based server |

Paper still pulls `eclipse-temurin` directly rather than `base-java` — that was already working
and proven, and switching it over for consistency alone would be change for its own sake with no
seed-visible benefit. `base-java`/`base-dotnet` exist for the *next* JVM- or .NET-based seed,
which is the concrete case that prompted building them (ADR-047's own bar for adding to this
library: build it when something needs it, not speculatively).

`.kajiya/workflows/images.yml` publishes all five to GHCR
(`ghcr.io/<owner>/base-linux`, `.../base-steamcmd`, `.../base-steamcmd-proton`, `.../base-java`,
`.../base-dotnet`) under the same floating per-branch channel tags
(`develop-latest`/`qa-latest`/`release-latest`) the binary release workflow uses (ADR-038), plus
an immutable `:<short-sha>` tag for anyone who wants to pin rather than track a channel. A push
to `develop`/`qa`/`main` rebuilds only the images it actually touched, plus everything downstream
of them (ADR-093's amendment); a child pins its parent's same-run sha tag when the parent rebuilt
in that run, and the parent's channel tag otherwise — with `cancel-in-progress` closing the
window a floating tag could move in between. `base-linux`, `base-java` and `base-dotnet` are
published as multi-arch (amd64 + arm64) manifest lists, the arm64 half emulated on
the amd64 build machine (ADR-268); `base-steamcmd` and `base-steamcmd-proton` are amd64-only and always will be —
SteamCMD is a 32-bit x86 binary with no arm build, and GE-Proton is x86 Wine (ADR-094).

## Backups

Backups cover per-server writable state, cluster volumes, and sidecar data — never installs.
Phase 8 built manual backup and restore, triggered from the UI, and resource graphs
("Resource graphs" below).

### Scheduled backups

A server or cluster may have at most one recurring backup schedule (ADR-045): an interval
preset (hourly, every 6h, every 12h, daily, or weekly — not cron syntax, which homelab scale
doesn't need) set from the same backups page a manual "Back up now" lives on.
`internal/control/scheduler` checks once a minute for schedules whose `next_run_at` has passed
and fires them through `internal/control/web.Server`'s `TriggerServerBackup`/
`TriggerClusterBackup` — the exact job-creation and dispatch path a manual click already uses,
not a second implementation of it.
A fired schedule's `next_run_at` always advances from the moment it fires, never from the missed
time, so a schedule blocked by an offline node or an in-flight job retries on the next tick
rather than hammering every tick forever, and downtime never produces a backlog of catch-up
backups.

### Scheduled tasks

Beyond backups, a server or cluster can run any of its everyday actions on a cron schedule
(ADR-238): restart, stop, start, rebuild, update the game's files, back up, or send a command
over RCON or the console. A cluster task updates the game's files once per install its members run
on, not once per member (ADR-241). A task names one target, an action, a five-field cron expression and
an IANA time zone, and is managed from the **Schedule** tab on the server or cluster, with a
fleet-wide list at `/schedule`. `internal/shared/cron` finds the next matching minute in the
task's zone, passing over the hour a daylight-saving change skips and firing a repeated one once.

`internal/control/scheduler` fires due tasks from the same minute tick that already runs backups
and the retention prunes (no extra poller). The next run is stored before a run starts and is
always worked out from now, each run is its own bounded goroutine, and a task still running is
skipped rather than overlapped. What runs is what the buttons run, reached through
`web.RunScheduledTask`: the lifecycle handler's own body (`runLifecycle`), `rebuildServer`, the
backup triggers, the staged install update (so only a restart is downtime), and the seed tools'
RCON and console backends. A cluster task visits its members one at a time. A run that could not
start because the target was not ready (node offline, server stopped, a backup already running)
is recorded as skipped with the reason, not failed.

A restart or stop may **warn players first** (ADR-239): a console or RCON line sent 1 to 15
minutes before the action, where the schedule's time is when the action lands and the run starts a
lead earlier (`ScheduledTask.NextFire`). A cluster is warned all at once and acted on member by
member; a server nobody can be warned on costs no wait; a warning that cannot be sent is noted on
the run and the action goes ahead. Run now never warns or waits.

Creating or changing a task needs `servers.manage_schedule` (or the cluster's) **and** the
permission of the action it runs, so the schedule never grants more than the action alone would.

Tarring a live database directory produces a corrupt database directory, so containers may
declare `pre` and `post` backup hooks (`pg_dump` and cleanup) that run inside the container
before the archive is taken, via `Runtime.Exec` (ADR-042, amending ADR-010). A hook whose
container is not running is skipped rather than failing the backup; one that runs and exits
non-zero aborts it. Cluster volumes are backed up once per cluster, never once per member
(ADR-023) — a cluster backup is its own action from the cluster's own UI control, not something
folded into any member's.

The archive itself is a single `.tar.gz` per backup, written to the agent's `backups_dir`
(node-local — restores read it back on the same node, no transfer involved in this phase) with
top-level members `writable/<from>/...` (the seed's `server.writable_paths` opted into
`backup.include`), `volumes/<role>/<from>/...` (sidecar volumes), and `cluster/...` (a cluster's
shared volume, present only in a cluster backup). The writable root (`from: ""`, a seed's
`backup.include_root`) archives as `writable/...` with nothing between, and leaves out the other
included paths and the sidecar volumes nested inside it, since each is archived under its own
name. Restore extracts the matching members back;
if the server was running, it is stopped first and restarted afterward, reusing install-update's
stop-before/restart-after bookkeeping (ADR-042) scoped to one server instead of a fleet.

## Resource graphs

The console page's live stats panel (`internal/control/web.handleServerStats`, polled every 5s
by `stats.js`) shows one reading at a time; it never showed history. `internal/control/telemetry`
closes that gap without adding a time-series database or a JS charting library (ADR-046).

A `Collector`, shaped exactly like `internal/control/scheduler`'s ticker, samples every server
whose observed state is `running` or `degraded` once a minute through the same `hub.Hub.Stats`
method the live panel already calls, and writes one row per container role into the
`stats_samples` table — a bounded ring table (ADR-005's amendment on high-frequency telemetry)
pruned back to the `stats.retention_days` setting (default 7 days, ADR-078) on every tick, so
lowering it frees space within a minute. A server with nothing live to report is
skipped rather than logged as a failure, the same judgment `stats.js`'s poller already makes
for one missed live sample.

The console page's graphs panel (`graphs-panel`, alongside `stats-panel`) fetches a rendered
fragment from `/servers/{id}/stats/history` every 60s via `graphs.js`, mirroring `stats.js`'s
own fetch-and-swap shape. `internal/control/web/graph.go`'s `renderGraph` turns
`[]store.StatsSample` into a small inline `<svg>` polyline per metric — CPU, memory, and
network rx/tx — scaled to whichever series peaks highest in the window, with no client-side
computation and no vendored library (ADR-006). A fixed set of window presets (1h, 6h, 24h, 7d)
is offered as plain buttons rather than a free-form range picker, the same homelab-scale call
ADR-045 made for backup intervals.

Network rx/tx are **charted as a per-second rate** (ADR-075), not as the cumulative counters
Docker and Podman actually report — a raw counter only ever rises, so its slope carried all the
meaning and the graph answered little beyond "has there been traffic". Differencing needs the
two cases ADR-046 deferred it for, and both are handled: a counter that goes backwards means the
container restarted, so the line breaks rather than plotting a negative dip, and a gap wider
than a few sample intervals breaks it too rather than interpolating across an agent outage.

The x axis starts at the **first real sample** rather than at the requested window's start, with
both ends labelled in clock time — five minutes of history inside a 7d window previously drew in
the rightmost 0.05% of the width. Windows longer than the plot is wide are downsampled to a peak
envelope (each bucket keeps its maximum, never its mean, so a spike survives), and the four
series carry palette-independent colours of their own for the same reason semantic state colour
does: "in" and "out" have to stay tellable apart whichever accent is active.

## The UI is translatable

Every operator-facing string goes through `internal/i18n`, keyed by its own English source text
rather than an invented identifier, with a generated-and-checked catalogue guarded against silent
drift — see conventions.md's "Translation" section for the full rule and its guarantees (ADR-086).

Templates are parsed **once per shipped language**, because a `FuncMap` is fixed at parse time
and `T` must close over the language it renders in; `render()` then selects a pre-parsed set and
does no per-request template work. Language resolves as the operator's stored preference
(`ui.language`, a runtime setting), then the browser's `Accept-Language`, then English — read per
request, so a change takes effect on the next page load with nothing to invalidate. `<html lang>`
declares whichever language actually rendered.

Formatting follows the locale too — German writes `64,0 MiB` — while unit symbols and
seed-schema literals stay English by design (see conventions.md).

**English is the only catalogue that ships.** The machinery is complete and exercised — a test
injects a second catalogue and drives a real request through `render()`, asserting it renders in
that language, declares it, and falls back to English for a key it lacks — but what is absent is
translated content, which nobody here can verify: a machine translation of ~1,040 strings would
put unreviewable text on destructive actions.

One limit is carried forward rather than read as done. The ~150 template fragments that were
sentences split by inline markup — each half a sentence that could not be translated alone — are
done: `TH` carries a message with its markup, extraction is at zero untranslated fragments, and the
coverage report that counted them down is a gate rather than a report.

**Seed content is done too, not merely specified as this section once said.** A seed's own labels
and descriptions are the majority of what an operator reads on a settings page, and ADR-086's
design is built: `internal/seed/translate.go`'s `Locale` carries a seed's own name, description,
group headings, control labels/descriptions/option text, container names and the connect label,
one file per language at `<seed-id>/locales/<lang>.yaml`, keyed by the declared control or
container name rather than by source text — a seed author may not write in English, so keying by
source text would privilege the authored language the way the app's own catalogue does not need
to. `LoadFS`/`LoadDir` attach it after `finalize`, so a locale keyed by a control the manifest does
not declare is a lint warning (`lintLocales`) rather than a load failure, and a translation missing
an entry falls back to the seed's own authored text — the identical "partial is usable, never
blank" rule the app's own catalogue follows. `Seed.Localized` is applied wherever an operator
actually reads a seed's prose — server settings, cluster settings, the seed-creation flow — rather
than inside seed loading itself, so a caller that only needs the structure pays nothing.

**A seed's admin tools translate the same way** (ADR-235): `Locale.Tools`, keyed by tool id, carries
a tool's name and description, the labels of the columns its list declares (by column name), and
each action's name, description, confirmation and inputs (a label, a description and option text,
as a variable's translate). Identifiers, the run itself and a row action's templates are never
touched. A translated confirmation is a template, so lint dry-renders it as it does the authored one.
The two Tools tab hosts apply `Localized` to the seed, so the tab, an action's form and its
confirmation read in the request's language. Panels translate the same way since ADR-253 (`Locale.Panels`):
a panel's name and description, its components' words keyed by the seed's own text, and its
actions by id.

**Authoring has a tool now** (ADR-236): `ygg-seed locale sync <bundle> <lang>` writes
`locales/<lang>.yaml` with every piece of the seed's prose as an empty entry under a comment carrying
the seed's own text, and adds only what is new on a later run, leaving a translator's work alone;
`ygg-seed locale status` reports how much each language covers. Both sit on `seed.Translatable`,
`seed.WriteLocale` and `seed.Coverage`, which the seed editor shares: an eighth tab, **Translations**
(ADR-237), lists the languages a seed carries and how far each gets, starts another (the same
scaffold `locale sync` writes), and links to a page of its own per language,
`/seeds/{id}/locales/{lang}/edit`, with every piece of the seed's text as the label of a field for
its translation. It saves through `WriteLocale`, so comments and keys the tools do not know survive,
and only for an operator-owned seed: a catalog bundle is replaced by an update, so a catalog seed is
saved once in the editor to fork it first.

## Operator settings

Configuration splits on one question — is it needed before there is a database to read?
`yggd.yaml` keeps what is (listen addresses, `data_dir`, the database path, `seeds_dir`),
immutable after startup; everything else is a runtime setting in the `settings` table, adjustable
from `/settings` while yggd runs. See conventions.md's "Configuration versus settings" for the
resolution order, secret-handling, and most-repeated-bug rules (ADR-078).

**The same page edits `yggd.yaml` too, for the next start** (ADR-220). A Configuration file
section shows the listen addresses, the UI's TLS, the trusted proxies, client-address header and
allowed host names, the add-on origin and its TLS, and the seeds directory, with each value's
source (file, environment, flag or default). A group is saved by rewriting just its keys in the
file, after the whole would-be file is validated as the next start would validate it; a key an
environment variable or a flag sets is shown and not editable. A saved change waits for a restart,
which the page offers when yggd runs under systemd. `data_dir`, the database path and the release
channels are not on it.

The page itself is a tab rail beside one panel per group with a single search box over every
setting, reusing `static/varform.js` unchanged from the seed-variables form (ADR-085); Sign-in's
settings additionally sub-divide into per-provider boxes (Shared, Microsoft, Google, Apple, Discord)
decided in the web layer from each key's own prefix (ADR-116). A setting an operator has actually
set gets a small dot and a heavier label, so the page can be scanned for what is configured rather
than read row by row. Release channels and a node's own settings (address, port range) are
surfaced on `/settings` with a link but stay owned by their own pages, since switching one is an
action rather than a stored value (ADR-056).

The table is key/value; what a key *means* lives in `internal/control/settings` as a registry of
typed `Definition`s. Twenty-nine ship, each with a live consumer — the twelve provider Sign-in
settings (ADR-115, ADR-227, read fresh by `loadProviderSettings` on every login),
`auth.password_sign_in` (read by `passwordSignIn` wherever a password is offered or checked,
ADR-227), the two session limits
`auth.session_idle_hours` and `auth.session_max_days` (read by the authenticator on every
request through the function `web.New` installs, ADR-181), and these: `log.level` (the
process's own `slog.LevelVar`, so debug can be switched on and off without a restart),
`stats.retention_days` (read by `telemetry.Collector` on every prune), `backups.retention_days`
(read by the scheduler's archive prune the same way, ADR-088), `audit.retention_days` (read by
the same scheduler tick to prune the audit trail, default 365 with a floor of 30, ADR-178), `jobs.retention_days` (the same tick again, pruning finished jobs past it while always keeping each target's newest, default 90 with a floor of 7),
`nodes.disk_low_percent` (read through `Capacity.DiskLow`,
ADR-134), `ui.language` (ADR-086), `steam.api_key`, `steam.update_check_interval_hours` (read by
`gameupdate.SteamChecker` on every tick, the same shape as the retention settings above, ADR-171),
`installs.version_check_interval_hours` (read by `gameupdate.VersionChecker` the same way, its own
independent poller and its own longer default since an arbitrary third-party API has no
established rate-limit headroom, ADR-172),
`installs.keep_previous_builds` (read by `web.PruneInstallLibrary` on every prune, ADR-192),
`seeds.catalog_repo` (ADR-081), and the pair
that lets this control plane publish its own seeds, `seeds.publish_repo` and
`seeds.publish_token` (ADR-079) — the first credential here that writes outside this deployment,
which is why its target has no default and the one repository it must never name is refused
outright.

`store.Open` narrows the database file to `0600`, since it holds password hashes, session
tokens, bootstrap tokens and now credentials. Defence in depth rather than the boundary: the
containing directory is already `0750`, which is why a `chmod` failure is non-fatal. The
credentials themselves — every `KindSecret` setting — are stored encrypted (AES-256-GCM, bound to
the setting's key) under `<data_dir>/pki/settings.key`, so a copy of the database alone carries
none of them; anyone who can read the whole data directory still can (ADR-181).

## Security model

Scope is a homelab: a small set of trusted people, not untrusted tenants.

- **Human auth** — a local admin account (argon2id, session cookies) plus optional federated
  sign-in through Microsoft, Google, Apple, or Discord (ADR-115, ADR-227). Federated login is
  additive by default. Password sign-in can be turned off (`auth.password_sign_in`, ADR-227),
  leaving only the providers on `/login` and `/reauth`. That is honoured only while a provider
  is configured, can be saved only by an account with one linked, and `force_password_sign_in`
  in `yggd.yaml` turns passwords back on for a provider that is configured but broken, so a
  misconfigured provider still cannot lock every operator out for good. A new account is never created just because someone can
  authenticate to one of those providers — an admin must first create a one-time join code at
  `/users`, naming a role but not a person; whoever redeems that link, through whichever
  provider they choose, is who the account belongs to (ADR-115's amendment). An admin can also
  create a local account directly from the same page — username, a password the admin types in,
  and a role, no join code and no OIDC round trip — for a login that will never touch a
  federated provider at all; the account is forced to set its own password before reaching
  anything else (`User.MustChangePassword`, ADR-167 — see "Self-service profile" just below).
  `api_tokens` remains dead schema, unused since the first migration. The sign-in flow and join
  cookies are sealed with an HMAC under a per-process key, so a value another site planted is
  refused; provider calls go through a client with a timeout and a 1 MiB response bound, never
  `http.DefaultClient`; a failed provider round trip shows an unauthenticated visitor only that
  it failed, with the upstream detail in the log and the audit trail; and a Microsoft identity is
  keyed on `tid:oid`, a pre-upgrade bare-oid link being found and rewritten at its next sign-in
  (all ADR-181).
- **Self-service profile** — every account manages its own display name, email (a plain
  contact field; this project has no outbound email capability, so nothing here is verified
  or ever emailed), and local password from `/profile`, gated by `requireAuth` alone since it
  never reaches anyone else's account (ADR-160). An OIDC-only account can set a real password
  here too — the per-account analogue of federated login staying strictly additive above: one
  unreachable provider should not strand the person who signed in through it, any more than a
  misconfigured provider should strand everyone else. `/profile` is also where a second
  provider is linked to an already-existing account (ADR-115's amendment named this as
  explicitly not built; ADR-160 built it) — a single-use, server-verified link token rides a
  cookie across the provider redirect, since the account requesting the link cannot safely
  travel as a plain, browser-editable cookie value the way a join code's chosen username can
  (the code itself, not the account id, is what a join cookie trusts). Removing an account's
  own last way to sign in is refused, mirroring the last-admin guard's transactional
  check-then-act shape. A changed password signs out every other session for that account
  (`Store.DeleteUserSessions`, another piece of infrastructure that predates this feature with
  nobody calling it) and immediately reissues one for the browser that made the change, so a
  password changed because a session might be compromised actually cuts that session off
  without also logging out whoever just typed their own new password correctly. An account an
  admin created directly (`MustChangePassword`) is confined to `/profile` by `requireAuth`
  itself — every other route redirects there, including this same account's own display-name and
  identity-linking actions — until it replaces the admin-typed password with one of its own,
  which `UpdateUserPassword` clears unconditionally the moment it happens (ADR-167). No special
  casing was needed in the change-password handler itself: it already asks for the current
  password whenever `HasPassword` is true, so confirming the admin-typed password before
  replacing it falls out for free.
- **Who's signed in** — `/users` also lists every account holding at least one still-valid
  session, newest sign-in first, with when each was last used (`Store.ListSignedInUsers`,
  ADR-167, ADR-181). "Still valid" is the session policy below, so an account that signed in and
  walked away drops off this list once its session goes idle.
- **Sessions** (ADR-181) — a session ends after `auth.session_idle_hours` unused (default 12)
  and `auth.session_max_days` after sign-in regardless (default 30), both runtime settings read
  on every request; last-seen is written at most once a minute per session. Each session records
  where it was signed in from (`edge.ClientIP`) and a short browser summary, which `/profile`
  lists with "sign out" per row and "sign out everywhere else"; `/users` can sign another
  account out everywhere and set a fresh temporary password. Signing in on a browser that
  already held a session deletes the old one rather than leaving it valid. Over HTTPS the cookie
  is `__Host-ygg_session` (Secure, Path=/, no Domain), which a sibling subdomain cannot plant;
  the old name is honoured over HTTPS only for a session that existed before the rename (marked
  by migration 00039) and upgraded in place, so nobody is signed out by it, while the sign-in
  flow, join, link and re-authentication cookies are read only under `__Host-` there.
- **Step-up re-authentication** (ADR-181) — each session records when its holder last proved
  who they are. Changing who can do what (users, invites, roles, resource grants, linked
  sign-in methods, a first password on a federation-only account), touching a credential
  (changing or clearing a secret setting, CA or signing-key rotation, enrollment tokens),
  replacing what runs (self-update, agent binaries, and since ADR-215 seeds: saving one,
  installing or updating from the catalog, publishing, and the catalog and publish repository
  settings) and deleting a server, cluster or node all
  need that to be within ten minutes, or go to `/reauth` first: the password, through the same
  lockout and hashing gate as sign-in, or a fresh round trip through a provider already linked
  to the account. A POST cannot be replayed across the redirect, so the browser returns to the
  page the form was on with an "identity confirmed, submit again" notice. `web.stepUp` is applied
  at route registration and a test enumerates the set. The seed editor, whose unsaved edits a
  redirect would lose, asks `GET /reauth/status` before saving and, when the window has run out,
  holds the save and offers the confirmation in a new tab instead (`static/stepup.js`).
- **Brute force** (ADR-181) — lockout is keyed on (username, client address), so a guesser locks
  out only themselves; failures on one name from many addresses slow every attempt on it
  (doubling to five seconds) instead of locking it, and past that point only one such attempt on
  the name runs at a time, so the delay is a rate rather than a latency. An IPv6 client is counted
  by its /64, so rotating addresses within one subscriber's block does not dodge the lockout. Each client may hold one of the four argon2id
  slots at a time. Neither stops a spray from four or more addresses holding every slot and so
  shedding the holder's own attempt, so a browser that has signed in to an account with its
  password carries a long-lived device cookie (HMAC-sealed under `pki/device.key`, naming that
  account): an attempt presenting one for the account it is signing in as uses a reserved slot,
  skips the spray delay and the lockout, and has its own failures counted — ten, and the cookie
  is not trusted for five minutes. The profile page's current-password check goes through the
  same limiter. One
  password policy (12 characters to 1024 bytes) applies wherever a password is set or typed; one
  username rule (ASCII letters, digits, `. _ - @`, at most 64) applies to every new account, and a
  name equal to an existing one ignoring case is refused. An admin-chosen temporary password
  stops working after 72 hours.
- **First-run setup** (ADR-181) — `/setup` needs a one-time token yggd prints to stdout and its
  log at every start while no account exists, compared in constant time and throttled per client;
  it dies with the first account.
- **RBAC** — a unified roles-and-permissions model (ADR-161, superseding the two separate fixed
  tier systems ADR-115 and ADR-159 originally built): a role is a named set of fine-grained
  permissions from a fixed catalog (`internal/control/rbac`), not a rank on a ladder. A role's
  `kind` decides how it is used — `global` (one per user, fleet-wide, enforced by
  `requirePermission` alongside the existing `requireAuth`) or `resource` (per server or
  cluster). Six built-in roles are seeded: **Admin**, **Operator**, **Viewer** at global scope,
  and **Owner**, **Manager**, **Viewer** at resource scope — the same six tiers this project
  always had, now expressed as permission sets rather than hardcoded enums. Admin holds every
  permission; Operator holds everything except user/role/settings/security/updates/node
  administration and the two access-management permissions; a plain global Viewer holds nothing
  at all without a resource-scoped assignment. Four of the five other built-ins (Operator,
  Viewer at both scopes, Manager, Owner) can be renamed and have their permissions changed from
  `/roles` exactly like a custom one — the last-`users.manage`-holder invariant below is what
  actually protects the property a blanket lock originally existed for (ADR-163) — but **Admin
  stays view-only** (ADR-165): it is the one role every account-bootstrap and federated-join
  path assumes exists holding its full, unmodified permission set, and keeping exactly one role
  permanently fixed is a stronger guarantee than relying on the invariant alone. No built-in role
  can ever be *deleted*, since its `Slug` (not its name) is what account bootstrap, invite
  redemption, and this migration's own backfill look it up by. Any number of **custom roles** can be created
  from `/roles` (gated on `roles.manage`), each a checkbox-selected subset of the same catalog,
  fully editable and deletable (refused while still assigned to anyone). Each role has its own
  read-only view page, `/roles/{id}` — what a row's own click leads to, editing reached from an
  Edit button there rather than the row leading straight to the form (ADR-164, the same
  view-then-edit shape a server or cluster's own page already uses) — naming what it actually
  grants and, unlike the list page's bare count, exactly who or what holds it: the accounts for a
  global role, or the servers and clusters for a resource-scoped one, each linked back to its own
  page. See "Per-resource access grants" just below for the resource-scoped half of this in full
  — it is additive underneath a user's global role, not a replacement for it.
- **Audit trail** — every security-relevant action is recorded in the `audit_events` table
  (ADR-178): sign-in success, failure and lockout, sign-out, setup, federated sign-in and invite
  redemption, password and identity changes, account, role and per-resource grant changes,
  settings changes (the key, never the value), node enrollment, token creation and removal, CA
  and signing-key rotation, server and cluster create/delete/move, seed and catalog changes,
  agent-binary registration and agent/control-plane updates — plus every 403 from a permission
  check and every same-origin rejection. Each row carries the acting account (a snapshot of its
  username, so a deleted account's history still reads), the target, the outcome, the client
  address (the tunnel's forwarded claim, with the TCP peer kept beside it when they differ) and a
  few non-secret details, and is mirrored as one structured `msg=audit` log line. What an
  anonymous or misbehaving client can repeat — denials, failed sign-ins — is throttled to one row
  per key per minute and 120 a minute overall, with suppressed counts carried forward and the
  overall budget's refusals reported as one `audit.throttle_suppressed` row when it reopens; a
  throttled event still gets its Warn log line, and a lockout is never subject to the budget. Rows
  survive restarts, unlike the `/logs` ring (ADR-082), and are pruned by the scheduler past
  `audit.retention_days` (default 365, never below 30). `/audit`, in the rail's System group,
  shows them newest first with actor/action/outcome/target filters, gated on `audit.view` — held
  by the built-in Admin role only.
- **Perimeter** — the UI is reachable only over the LAN or through the Cloudflare tunnel,
  which provides external authentication. `yggd` never binds to a public interface.
- **HTTP surface** (ADR-180) — the UI listener can serve HTTPS itself (`http_tls_cert`/
  `http_tls_key`, TLS 1.2 floor, re-read on renewal), so LAN access need not be cleartext. An
  edge layer (`internal/control/edge`) runs before routing: it believes `X-Forwarded-Proto`/
  `X-Forwarded-Host` only from `http_trusted_proxies` (loopback by default, where cloudflared
  usually runs) and strips them from anyone else, believes a client address only from the one
  header `http_client_ip_header` names, and with `http_allowed_hosts` set it refuses
  a request for an unlisted host name with 421 — DNS-rebinding defence, since an origin check
  derived from the request's own Host passes a rebound name. `edge.IsTLS`/`edge.Host` are the
  one answer to "was this HTTPS" and "which host did the browser use", read by the POST and
  websocket origin checks, HSTS and the CSP alike. Every UI response carries a site-wide
  Content-Security-Policy with no inline script (the one inline handler, the confirmation
  fallback, is allowed by hash), `X-Frame-Options: SAMEORIGIN` with `frame-ancestors 'self'`,
  nosniff, a same-origin referrer/opener/resource policy, a Permissions-Policy denying
  hardware and payment APIs, `Cache-Control: no-store` outside `/static`, and HSTS over HTTPS.
  No UI path is exempt: addon web UIs are served from a separate addon origin (ADR-182), whose
  own listener runs its own edge, answers only to its own host name, and carries its own headers
  (`frame-ancestors` naming the UI origin); the UI's `frame-src` names that origin. Request bodies have a read deadline per route family on top of their size cap, without a
  server-wide timeout that would cut websockets. `/static` lists no directories, and
  unauthenticated `/healthz` reports health without the build; it is mounted beside the UI
  rather than inside it, and wrapped in the same headers (`Server.WithSecurityHeaders`) so
  nothing the UI origin serves goes without them.
- **Read keys** (ADR-270) let a program read one row of a seed tool's SQL list, such as one player's
  character, at `GET /api/v1/read`. A key is made on a server's or cluster's Access page, stored as a
  hash, opens nothing else, and reaches no further than the account that made it, checked on every
  use. Every statement runs in a read-only transaction.
- **Agent auth** — mTLS with certificates from the control plane's internal CA, separate from
  human auth.
- **Agent binaries** are signed and verified before replacement — the self-update path fetches
  and executes code, so it gets real cryptographic verification, not a checksum alone.
- **File and backup-hook operations** are path-sandboxed with symlink escape checks (ADR-033).
  Backup hooks execute seed-supplied commands inside containers, which is acceptable at the
  homelab trust level and would not be for untrusted tenants.
- **Docker socket access** makes the agent effectively root on its host. Inherent to the
  design and the main thing needing revisiting for untrusted tenants.

### Per-resource access grants

ADR-115 reserved a seam for scoping access narrower than the whole fleet without building it;
ADR-159 filled that seam with a fixed Owner/Manager/Viewer tier; ADR-161 replaced the tier with
the same unified role model the global side uses — a `resource_role_assignments` table assigning
one user a **role of kind `resource`** on one specific server or cluster, layered *underneath* a
user's global role rather than replacing it. Global Admin and Operator are unaffected by any
assignment — one only matters for a user whose global role would not otherwise reach that
resource at all. The built-in resource roles keep ADR-159's exact three-tier shape: Owner is
Manager plus deleting or moving the resource plus managing its access; Manager is full
operational control (lifecycle, console send-input, files, backups, settings); Viewer is
read-only — overview/status and console *output*, nothing else. A custom resource-kind role can
express anything narrower — "can manage backups and nothing else" has no equivalent in the old
fixed enum.

**A cluster's assignment cascades to every member, present and future** — a role on the cluster
grants that same permission set on each of its servers automatically, and a member's own direct
assignment can only add beyond that, never subtract from it. Resolving the cascade is a set
union of the two permission sets, not a rank comparison: arbitrary custom roles have no total
order to compare the way the old fixed tiers did, and union preserves the "cascade only adds"
property automatically. **Visibility is scoped along with access**: a user with no assignment on
a resource, and a global role with no fleet-wide view permission, sees it nowhere at all — not
the fleet list, not the cluster list, not the live-update socket (`hub.EventHub.Subscribe` takes
an optional per-subscriber filter for exactly this, so a hidden server's bare id never crosses
the wire to a browser that cannot see it).

Enforcement is two separate questions, not one: `visible(user, resource)` — does the global role
hold `servers.view`/`clusters.view`, or does any assignment reach this at all — decides 404
versus everything else, and whether the user holds the *specific* permission the route needs
decides 403 versus allow once visibility is established. Folding these together would give a
plain Operator with no personal assignment a lying 404 on the Access-management routes below,
instead of the 403 that correctly says "you can see this everywhere else, you just can't do
this." Access management itself needs `servers.manage_access`/`clusters.manage_access` — a
permission only built-in Owner and Admin's global role hold by default, deliberately tighter than
ordinary Owner-tier actions like delete and move, which stay reachable by a plain Operator with
no personal assignment. A holder of it may only grant a role whose permissions they hold themselves
on that resource (ADR-176), and may only remove or overwrite an assignment whose permissions they
hold (ADR-179) — so a delegate given access management cannot strip or demote the Owner who
delegated it. Admin is exempt from both.

`serverFromPath`/`clusterFromPath` carry the check: both take a single permission string and
resolve access before returning the row, so a route that forgets to declare one is a compile
error rather than a silently-unguarded endpoint. A server's own page gets a sixth, conditional
Access tab (`serverTabs`, gated on being able to use it); a cluster's Access tab joins its
Settings and Files tabs (`clusterTabs`, ADR-187), each conditional on the specific permission it
needs (ADR-161's UI audit) rather than always rendering.

Creating a server or cluster assigns the creator the built-in Owner role on it immediately,
regardless of their global role — creation itself stays gated on `servers.create`/
`clusters.create` fleet-wide, since there is no resource yet for a Viewer's own assignment to
attach to. Zero owners is allowed; Admin is always the fallback, so there is no "last owner"
guard the way there is for the last account able to manage users. An assignment only ever
targets an existing account — granting access to someone not yet invited means inviting them at
`/users` first.

`/allocations` and `/installs` are **not** scoped by any of this — neither can be narrowed to
specific nodes or installs the way a server or cluster can be, a stated limitation rather than a
silent gap — and each needs its own fleet-wide `*.view` permission to open at all (ADR-168,
"Operator UI shape" above). The one exception is the names of the servers on each build, which
`/installs` lists since ADR-193: only the servers the viewer may see are named, the rest counted.
Nodes, seeds, and installs carry no per-resource role model at all.
`/players` and `/jobs` stay open to any authenticated user, but **their rows are scoped** (ADR-179):
`/players` shows only players on servers the user can see, and `/jobs` shows a server or cluster job
only when its target is visible to the user, an install job only with `installs.view` and an agent
update only with `nodes.view`, with the node column a link only for a `nodes.view` holder. Both use
the bulk-load-then-filter shape above, and are a no-op for a fleet-wide `servers.view` holder.

## External dependencies

| Dependency | Purpose | Required? |
|-----------|---------|-----------|
| Docker Engine | Container runtime — the only execution path | Yes, per node |
| SQLite | Control plane persistence (pure-Go driver, no cgo) | Yes |
| systemd | Agent supervision and restart-on-update | Yes, per node |
| SteamCMD | Installing Steam-distributed games (ARK, Valheim) | No — runs in a container on the node, not on the host (ADR-057) |
| SteamCMD (control plane host) | Seed authoring UI's Linux-depot check (ADR-051) | Optional |
| Cloudflare Tunnel | External UI access | Optional |

SteamCMD runs in a **container** on the node, not on the node host (ADR-057): the agent calls
`Runtime.RunOnce` with `images/base-steamcmd` and the install directory bind-mounted in, so a
node needs only the container runtime it already needs for every game server. It used to shell
out to a `steamcmd` binary on the host, which made SteamCMD a per-node prerequisite an operator
had to satisfy by hand and failed, where they had not, as a puzzling install-job error rather
than a missing dependency.

The container runs as the agent's own uid:gid, so the depot it writes stays owned by the process
that has to refcount, mount, and eventually delete it. **That makes "runnable as an arbitrary
uid" part of `base-steamcmd`'s contract, not an incidental property** — SteamCMD writes at the
`/opt/steamcmd` root (`steamapps/`, `userdata/`) and self-updates into `linux32/`, so the image
chmods that tree writable at build time. Removing that line does not fail loudly: installs die
with `Missing configuration`, an error naming neither the uid nor the unwritable path, which is
exactly how it went unnoticed once before (ADR-057's amendment). `RunOnceSpec.User` is pinned by
the `Runtime` conformance suite so the uid dimension is exercised rather than assumed.

The image is overridable via the agent's `steamcmd_image`, for an air-gapped node mirroring it
locally, an operator pinning a sha tag instead of tracking a floating channel, or taking a fix
from a channel ahead of the default — the default is `release-latest`, built only from `main`,
so without the override a fix on `develop` cannot reach a node until it is promoted. What a node
does need either way is to be able to *pull* that image: the source repository is private, so the
GHCR package must be readable, or mirrored locally and the override pointed at the mirror.

`images/base-steamcmd` ("Container image library" above) now serves both of its uses: this one,
and a *seed's runtime container* for a game that wants SteamCMD available to validate or
self-update itself at container start. These were separate layers that never met until ADR-057;
the install path is now the image's primary consumer.

See `docs/steamcmd.md` for the full SteamCMD reference: general command-level mechanics, the
exact invocation pipeline, the error taxonomy, and an index into the ADRs above.

No message broker, no external cache, no separate reverse proxy. The control plane is one
binary and one database file.

## Delivery history

This project began as an eight-phase delivery plan (0 through 8, below) that took it from
nothing to a working fleet manager. That plan is finished, and phase-based tracking ends with
it: everything built since — federated sign-in, i18n, the settings registry, cluster
inheritance, the players page, disk monitoring, force-clean install, desired-state
reconciliation, the fleet-wide jobs page, and every other capability this document describes
above — is ongoing fleet-operations feature work with no phase to attach to, and belongs to no
row in a table like this one. `docs/decisions.md` is the actual current record of it, entry by
entry, in the order it happened; `grep -n '^### ADR' docs/decisions.md` finds anything by title.
What follows is kept as history, not as a status board — the one exception being phase 5, whose
original scope is still genuinely unfinished.

| # | What it built |
|---|---|
| 0 | Repo, docs, proto contract, config, DB schema, both binaries build and start |
| 1 | Enrollment, mTLS, persistent stream, protocol version negotiation, node registry with architecture, node list UI |
| 2 | `Runtime` interface + Docker impl, `PodSpec` (single-container), labelling, adoption, supervisor state machine, start/stop/kill |
| 3 | Console streaming (xterm.js) with stdin and multi-viewer fan-out; file browser, editor, and upload, sandboxed per server (ADR-033) |
| 4 | Seed schema, Job entity, install pipeline with progress, config templating, allocations UI |
| 5 | Shared installs, refcounting, read-only mounts with writable overlays, clusters, orchestrated install updates — **the one row below still open** |
| 6 | Multi-container pods: per-pod networks, dependency ordering, health gates, reverse-order shutdown, `degraded`, sidecar log/stat views |
| 7 | Signed agent binary distribution, UI-triggered update, N-1 compatibility testing |
| 8 | Manual and scheduled backup and restore with per-container hooks, cluster volume backups, and resource graphs |

Phases 0, 1, 3 and 4 each closed on the first pass and need no further account. The rest are
worth a paragraph each, either for a design decision that still shapes the codebase or because
the phase's own scope was never fully closed out.

**Phase 2 modeled a server as a pod from the start**, even though every pod had exactly one
container until phase 6. A server that owns a *set* of containers with one primary cost almost
nothing to build there and would have been an invasive refactor to retrofit later, since console
attach, stats, adoption, and the state machine all change shape. Its own exit criterion —
`kill -9` the agent while a server runs, and confirm the restarted agent adopts it with correct
state — was deliberately brutal, because agent statelessness is the property the entire
zero-downtime-update story rests on: unproven under load this early, it would not have held once
phase 7 needed it.

**Phase 5's mechanism is built and verified, but not yet against ARK by name — this is the one
piece of the original eight-phase scope still open.** Shared installs,
refcounting, read-only mounts with writable overlays, cluster creation and joining, and the
orchestrated install-update job are all implemented and proven — against a real control plane, a
real `ygg-agent`, and real Podman — using a synthetic seed shaped like `ark-survival-ascended.yaml`
(one shared install, five map servers, one cluster), since ARK Survival Ascended has no official
Linux server and needs a SteamCMD-plus-Proton wrapper. That testing found and fixed a real bug:
`Provision` was not publishing a state change for a freshly provisioned but not-yet-started server,
so such a server never reported its containers upstream and stayed stuck on "installing" forever.

`images/base-steamcmd-proton` (see "Container image library" above) is built and proven to run
Wine/Proton for real, and **a real ARK Survival Ascended server now boots** through it: the primary
container's `ygg-proton` wrapper invokes GE-Proton directly rather than through `umu-launcher` — the
`umu-launcher` path stalls indefinitely inside Sentry/Crashpad's own startup sequence, and its only
known workaround (renaming the game's own crash-handler binary out of the way) requires mutating the
read-only-mounted install, which ADR-018's model forbids. Getting a real depot running via raw Proton
needed several further fixes, fully recorded in ADR-047's amendments: GE-Proton needs a newer glibc
than Debian `bookworm` ships, which is why `base-linux` and everything built on it moved to `trixie`;
a per-server writable directory must be owned/writable by the container's user or Unreal silently
redirects its log to Wine's stubbed Windows event log and dies with nothing to read; `/etc/machine-id`
must exist; and the actual indefinite hang on this path was ARK's own bundled `steamclient64.dll`
winning over the system one on application-directory precedence and blocking forever waiting for a
Steam client that was never there. With those fixed, a real depot boots to "has successfully
started!" in about 18 seconds with the game port bound and RCON listening, install mounted read-only
with per-server writable overlays exactly as ADR-018 specifies.

The exit criterion nonetheless **stays open**: the Steam subsystem reports `FAILED` (expected
harmless, since ASA lists through Epic Online Services, but unconfirmed by a real client connecting);
this proves one server booting, not phase 5's five-maps-one-install-with-character-transfer workflow;
and it was driven with Podman directly, not yet through `yggd` and `ygg-agent` end to end.

**Phase 6 is done.** Its exit criterion no longer names Dune Awakening specifically, since that
game has no public dedicated-server image and naming it would make the criterion hostage to a
third party's release decision rather than to anything in this repository. It instead describes
what a multi-container pod must do — dependency-ordered start, health gates, reverse-order
shutdown with the primary first, sidecar crash-loop restart into `degraded`, and per-container
console/stats — proven by a full-stack test (real control plane, real `ygg-agent`, real Podman, no
fakes) and a live browser session against a genuinely running multi-container pod, both run
against a synthetic game+database+broker seed, which is the *right* target rather than a stand-in:
what is being proven is the pod mechanism, and a synthetic seed exercises its corners more
deliberately than any one real game would. A real Dune Awakening seed remains wanted and is
tracked as catalog work in `arasoi/yggdrasil-seeds` (ADR-087), not as a phase gate here. The
honest limit, carried forward rather than read as covered: no seed in the published catalog
declares more than one container, so the multi-container path has never run against a game an
operator actually plays.

**Phase 7's mechanism is built and verified end-to-end, including live in the browser**: sign
and register a binary, click Update on a connected node, and watch a real agent process
download, verify, install, drain, exit, and — restarted the way systemd would — reconnect
running the new version with the job resolving automatically. See "Agent updates are pushed
from the UI" above for the full sequence and ADR-040/ADR-041 for the design.

**The N-1 half is closed too, and the criterion is met in full.** It could not have been when it
was written: `Protocol == MinProtocol == 1`, so there was no older peer in existence to build,
and the negotiation could only be exercised against constructed ranges. As of this writing the
protocol is `16` (`internal/shared/version.Protocol`) with the floor still at `1`, so fifteen older
peers genuinely exist — a count that only grows as the protocol does, which is exactly why
`hack/n1-check.sh` reads `version.go` itself rather than a number written here: it walks the
file's own history and builds a peer from every protocol between the floor and the current one,
so the *script* cannot go stale as the protocol moves. This sentence can, and already has four
times — read "the protocol is `16`" as accurate as of this edit, `version.go` as the actual source
of truth, and `hack/n1-check.sh`'s own output as what to trust over either. The verified run below
was made at protocol 5, when four older peers existed (0.11.0 at
protocol 1, 0.39.0 at 2, 0.40.1 at 3, 0.44.0 at 4), and ran the whole criterion against them —
end to end on a real control plane with real Podman:

- all four negotiate their own protocol against a protocol 5 control plane, not the newest, and
  all four are flagged as behind in the UI (ADR-014's own promise, which had never been checked
  against a binary that was really behind);
- a real container runs on the **protocol 1** node, four protocol versions and 37 releases
  behind the control plane driving it;
- that agent updates itself from the UI — downloads over `DownloadAgentBinary`, verifies the
  digest and the signature against the key it pinned at enrollment, installs, keeps the old
  binary at `.previous`, drains and exits zero;
- **the container keeps running through the window when no agent exists at all**, which is the
  half of "while servers stay up" that a same-version update never really tests;
- the restarted agent comes back as 0.48.1 at protocol 5, on the *same node id* — identity
  survived, no re-enrollment (ADR-052's blocker never fires) — and adopts the running server
  from its container labels;
- the `agent_update` job resolves itself on that reconnect, which is the only completion signal
  this job type ever produces (ADR-021's amendment);
- and it is the same container with the same start time, so it was never restarted.

The one thing not proven is a *cross-architecture* update, since both binaries here are built
for the host. That is the same limit every live verification in this document has, and the
architecture is checked before an update is offered rather than at install time.

**Phase 8 is done.** Its own criterion originally named Dune Awakening too, for the same reason
phase 6's did, and was corrected on the same reasoning: naming a game with no public
dedicated-server image made a backup phase's completion hostage to an unrelated dependency. What
it actually demonstrated is a real control plane, a real `ygg-agent`, and real Podman backing up a
multi-container pod (primary plus a database sidecar with a volume), running a pre-hook standing
in for `pg_dump` via `Runtime.Exec`, destroying the sidecar's live data, restoring it, and bringing
the whole pod back up running — against the same synthetic game+database+broker seed phase 6 uses.
A real Dune Awakening seed remains catalog work, not a gate on either phase.

Nothing is outstanding from the original scope. What the table's row bundled in but ADR-042
deferred as its own follow-on work rather than shoehorning into that round — a cron-like
backup scheduler, and resource-usage graphs — are both built: the scheduler as an
interval-based one reusing the manual backup path (ADR-045, "Scheduled backups" above), and
the graphs as a bounded-ring-table collector and server-rendered SVG (ADR-046, "Resource
graphs" above).

One limit is worth carrying forward rather than reading "Done" as covering it. Backups are
node-local: an archive never leaves the node it was taken on and a restore reads it back there,
so there is no browser download and no off-node retention (ADR-042). (The other limit this
paragraph used to carry — the network series being a cumulative byte counter — was closed by
ADR-075, which differences it into a per-second rate; see "Resource graphs" above.)
