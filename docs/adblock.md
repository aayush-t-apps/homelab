# Design: ad blocking for your devices, homelab's first module

**Status:** proposed. Your merge accepts it, with the choices marked "recommended". The build
then follows in its own PR, which passes `test/run`.

## What you get

- **Ads and trackers are blocked on your phone everywhere:** at home, on mobile data, on any
  Wi-Fi. This works while Tailscale is on, on every device of your tailnet. The router needs no
  change.
- **One admin page,** at `https://homepi.<tailnet>.ts.net:8444`: what was blocked, and an
  allowlist for a site that breaks. Only your devices reach it, through Tailscale.
- **Install and the daily update manage it,** as they manage the camera. A version change is a
  PR, and your merge is the approval.
- **`install` gets modules.** Ad blocking is the first. A later service plugs in the same way,
  with no change to the camera or to `install`'s steps.

## How it works

```
 phone (Tailscale on) ──► MagicDNS (on the phone) ──► Tailscale ──► AdGuard Home on homepi ──► DNS over HTTPS
   an app asks for          sends every lookup         (your          100.x.y.z:53:            to Cloudflare
   ads.example.com          to the tailnet's DNS        devices       blocked: no answer        and Quad9
                                                        only)         else: the real answer
```

1. In Tailscale's admin console, the tailnet's DNS has one nameserver: homepi's Tailscale
   address. **Override DNS servers** is on. Then each device sends all its lookups there.
2. AdGuard Home on homepi answers. It blocks the names on its lists (AdGuard DNS filter, by
   default), and asks Cloudflare and Quad9 for the rest, encrypted (DNS over HTTPS).
3. AdGuard Home listens only on homepi's Tailscale address. The internet and your home network
   can't reach it.

This is Tailscale's own way to use a DNS server on a tailnet device ([Tailscale and
Pi-hole](https://tailscale.com/kb/1114/pi-hole)).

## Which ad blocker

| | **AdGuard Home** (recommended) | Pi-hole | NextDNS |
|---|---|---|---|
| Where it runs | homepi: one program | homepi: its DNS server and web server | their cloud: nothing on homepi |
| Install | one file from GitHub, pinned by version and checksum | its own script (`curl … \| bash`), which changes the system its own way | an account; nothing to install |
| Update | a PR changes the pin; the daily update installs it | `pihole -up`, its own way: not pinned | by them |
| Encrypted lookups to the internet | built in (DNS over HTTPS) | needs a second program (`unbound` or `cloudflared`) | built in |
| Settings | a file install writes once, then the admin page | its admin page | their website |
| Cost and limits | free, no limit | free, no limit | free to 300,000 lookups a month; past that it stops blocking until the month ends |
| Your lookups are seen by | homepi, then Cloudflare and Quad9 | homepi, then the DNS you pick | NextDNS |
| While homepi is off | lookups fail (below) | lookups fail (below) | not affected |
| Memory on homepi | about 50 MB | about 50 MB | none |

- **AdGuard Home fits homelab's rules:** one pinned program, no new packages, a config file that
  install writes, and encrypted lookups with no second program. It is the same pattern as the
  camera program.
- **Pi-hole** does the same job, but its installer owns the setup and its updates, and encrypted
  lookups need a second service. That is more to run and less in homelab's control.
- **NextDNS** is the simplest, and it doesn't depend on homepi. But it is one more account and
  one more company that sees every lookup. Its free plan can stop blocking late in a busy month
  (a phone makes several thousand lookups a day). It isn't "homelab's" either: nothing of it is
  in this repo. It stays a good fallback if homepi ever proves unreliable.

## While homepi is off

- **Lookups fail on your devices while Tailscale is on.** Tailscale sends each lookup to homepi.
  With no answer, apps can't find any site: the phone seems to have no internet. Tailscale's own
  names (`*.ts.net`) still work. Nothing is blocked or leaked: lookups just stop.
- **To get the internet back,** turn Tailscale off on the phone (one tap in its app). Or, for all
  devices at once, turn off **Override DNS servers** in Tailscale's admin console. When homepi is
  back, it all works again by itself.
- **The other way (not recommended):** add a public nameserver as a second one. Tailscale asks
  all nameservers at once and takes the fastest answer
  ([Tailscale DNS](https://tailscale.com/kb/1054/dns)). So when homepi is on, a public server
  answers many lookups too, and those aren't blocked (or, with AdGuard's public DNS, are blocked
  by its lists, not yours). Your allowlist and the admin page's log then cover only part of your
  lookups. That would undo most of the point of running it on homepi.
- **While homepi is on, but AdGuard Home stops:** systemd restarts it within seconds. If it
  stops 5 times in 10 minutes, systemd gives up, and you get a loud alarm: "Ad blocking stopped:
  devices with Tailscale on can't look up names", with what to do.
- **homepi itself never uses AdGuard Home** (Tailscale's `--accept-dns=false` on homepi, as
  Tailscale's guide says). So homepi's own lookups, its alarms, its daily update and the
  Shipify box on it don't depend on AdGuard Home. That alarm can always go out.

## When a site breaks, and looking after it

- **Few breaks to start with:** one block list, the AdGuard DNS filter. It is made for ads and
  trackers, with few broken sites. Install adds no stricter lists. You can add more on the admin
  page, at your choice.
- **A site or an app breaks** (a link that doesn't open, a login that fails): on the admin page,
  open **Query log**, find the name that was blocked at that time, and tap **Unblock**. It works
  at once (the phone can keep the old answer for a minute).
- **Just now, without looking:** on the admin page, **Disable protection** for 1 minute, 10
  minutes or 1 hour. Blocking comes back by itself. Or turn Tailscale off on the phone for a
  moment.
- **Nothing to look after day to day:** the block list updates itself every day. The program
  updates by a PR you merge. The log keeps 7 days. Your unblocked names and other changes stay
  through every update.
- **One place for it all:** the admin page. Nothing of it is on the router, on your phones or
  in another account.
- **Turning it off:** `MODULES=` on homepi, or for your devices only, **Override DNS servers**
  off in Tailscale's admin console. The first removes all of it, your unblocked names too.

## Security

- **Everything goes through Tailscale.** A phone's lookups travel to homepi inside Tailscale's
  encrypted tunnel (WireGuard), and homepi sends them on encrypted (DNS over HTTPS). Nothing is
  open on the router or to the internet. The admin page uses Tailscale Serve (your tailnet
  only), never Tailscale Funnel (the internet).
- **DNS (port 53)** listens only on homepi's Tailscale addresses (IPv4 and IPv6). The internet
  and your home network have no route to those addresses. To be sure, the module's firewall
  rule also drops port 53 traffic that doesn't come in through Tailscale (`tailscale0`): a
  device on your home network can't use it even if it tries.
- **The admin page** listens on `127.0.0.1:8082`. Tailscale serves it to your devices on port
  8444, as it serves the camera's page on 8443. Ports 8082 and 8444 go into homelab's firewall
  rule (`lib/firewall`): other users on homepi, such as a Shipify box's agent runs, can't open
  it.
- **No login on the admin page** (recommended), as for the camera's page: Tailscale is the
  login. Since version 0.107.15, AdGuard Home refuses a request to change a setting that isn't
  JSON, so another website open on your phone can't change it. The build checks this on the
  pinned version. The other way: a password that install makes and shows once. That is one more secret to keep,
  for little gain.
- **AdGuard Home runs sandboxed:** a user of its own that systemd makes for it (`DynamicUser`),
  only the right to listen on port 53, no view of `/home`, `/srv` or homelab's camera files and
  alarm topic, and it writes only to its own folder (`/var/lib/homelab-adblock`).
- **Its own updates are off** (`--no-check-update`). Only a pin change in this repo, by a PR you
  merge, updates it. AdGuard Home v1.0 says a minor version can break things, so the pin matters.
- **The log of lookups** shows what your devices visit. It stays on homepi, only the admin page
  shows it, and it keeps 7 days (as the camera keeps photos). You can change that on the admin
  page.

## Modules

A module is a folder: `modules/<name>/`. Ad blocking is `modules/adblock/`. The camera stays as
it is, in homelab's base, for now.

```
modules/adblock/
  module                       what install runs: the contract below
  homelab-adblock.service      its service (any homelab-*.service or .timer here)
  AdGuardHome.yaml             its first settings
```

**The contract.** `module` is a bash file that install reads in a subshell of its own. It sets:

| | |
|---|---|
| `PORTS` | the local TCP ports it uses: they go into homelab's firewall rule |
| `TAILNET_PORTS` | the ports it serves to your devices: the firewall drops traffic to them that doesn't come in through Tailscale (`53` for ad blocking) |
| `module_up` | install it or bring it up to date. A second run changes nothing, and keeps its settings |
| `module_check` | the checks: each prints ✓ or says what to fix, as install's own checks do |
| `module_down` | remove all of it: service, page, files and settings |

It uses install's `step`, `ok`, `warn` and `fail`, and its paths (`$OPT`, `$ETC`, `$UNITS`).
Its services start with `homelab-`, so install's clean-up and `install remove` find them.

**Which modules run:** one setting, `MODULES`, a list of names. Its default (in
`defaults.conf`) is `adblock`. A machine sets `MODULES=` in `/etc/homelab/homelab.conf` to run
none. A machine with only the alarm command (`install alarm`) runs no modules.

**What install does with them:**

- **Install and the daily update:** after the camera's steps, `module_up` for each module in
  `MODULES`, in order; then each `module_check` in the checks step.
- **A module taken out of `MODULES`:** the next install runs its `module_down`. Nothing of it is
  left behind.
- **`install remove`:** each module's `module_down`, then the rest, as today.
- **The firewall rule:** homelab's ports (8080, 8081, 8443) and each module's `PORTS`, closed
  to other users on the machine; and each module's `TAILNET_PORTS`, open only through
  Tailscale. Install writes both lists to `/opt/homelab/ports`, and `lib/firewall` reads it.
- **A module's alarm when its service gives up:** one small shared unit,
  `homelab-failed@.service`, which a module's service names in `OnFailure=`. Any later module
  gets that alarm the same way.

## The ad blocking module

- **`module_up`:**
  1. Downloads AdGuard Home at the pinned version (`ADGUARD_VERSION`, with a SHA-256 for each
     machine type: arm64 for homepi, amd64), only when the pin changed. It checks the checksum
     before it installs to `/opt/homelab/adblock/`.
  2. Writes its first settings, only if there are none: DNS on homepi's Tailscale addresses, the
     admin page on `127.0.0.1:8082`, no login, lookups by DNS over HTTPS to Cloudflare and Quad9,
     the AdGuard DNS filter, 7 days of log. After that, the admin page owns the settings: an
     update keeps your allowlist and changes.
  3. Install keeps two lines true at every run: the admin page's address, and the Tailscale
     addresses DNS listens on (they change only if homepi joins the tailnet again).
  4. Sets homepi's own DNS apart from the tailnet's (`tailscale set --accept-dns=false`).
  5. Starts `homelab-adblock` (restarts it only when the program or its unit changed), and
     serves the admin page on port 8444.
  6. The first time only, sends one alarm with the one step left (below).
- **`module_check`:** the service runs; DNS answers on homepi's Tailscale address; a name on the
  block list gets no answer; the admin page answers; other users on homepi can't open it. It
  also confirms the protection at every install and daily update, and fails loudly if one is
  missing: DNS and the admin page don't answer on homepi's home-network address; the admin page
  listens only on `127.0.0.1`; `tailscale serve status` shows port 8444 for the tailnet only,
  with no Funnel; the firewall rule holds ports 8082, 8444 and the `tailscale0`-only rule for
  port 53.
- **`module_down`:** stops and removes the service, the admin page on 8444, the program and its
  settings.
- **No Tailscale on the machine:** the module warns and does nothing, as the page does today.

## Native, not a container

Ad blocking runs native: one pinned program, and systemd's sandbox around it (its own user, only
its own folder, only the right to listen on port 53). That is most of what a container adds,
without podman as a new dependency on homepi.

A container can't hold homelab itself: it is the installer, and it writes systemd units and
firewall rules on the machine. Tailscale, the firewall, systemd and the camera also stay native:
they manage the machine (its `tailscale0` device, its rules, its USB camera). An app such as
AdGuard Home fits a container well, and the module contract doesn't care which way a module runs:
a later module may be a podman container (a systemd quadlet), and ad blocking may move into one,
with no change to `install`'s steps. That general setup — podman on each machine, images pinned
and updated by a merge — is its own piece of work, past this repo.

## The one step that stays yours

Tailscale's DNS settings are on Tailscale's website, so install can't change them. When the
module is first installed, you get an alarm, and install prints the same:

> In Tailscale's admin console, DNS (https://login.tailscale.com/admin/dns): Nameservers, Add
> nameserver, Custom, enter `100.x.y.z` (homepi), Save. Then turn on **Override DNS servers**.

To stop ad blocking on all devices at once, turn **Override DNS servers** off there.

If your tailnet has its own access rules, they must let your devices reach homepi on port 53.
The default rules do.

## What changes in this repo (the build PR)

| File | Change |
|---|---|
| `install` | runs the modules (above); writes the ports list |
| `lib/firewall` | reads the ports list; drops traffic to tailnet-only ports that doesn't come in through Tailscale |
| `modules/adblock/` | new: the module, its service and its first settings |
| `systemd/homelab-failed@.service` | new: the alarm when a module's service gives up |
| `defaults.conf` | `MODULES=adblock` |
| `test/run` | the module contract for each module, the ports list, the first settings and the two lines install keeps, a module taken out, the boot order with the new unit |
| `README.md`, `AGENTS.md` | ad blocking, modules, the check line with `modules/*/module` |

Shellcheck: CI checks the files its command names. `test/run` also runs `shellcheck` on each
`modules/*/module` when it is installed (it is, on CI), so CI checks modules with no change to
the workflow.

**Resources on homepi:** one more service that runs all the time, about 50 MB of memory, and
almost no CPU. This is the "new service" that `AGENTS.md` asks your yes for: your merge of this
doc is that yes.

## When you merge it

1. The build PR comes by itself. Its CI runs `test/run`.
2. You merge it. The next morning (about 04:30), homepi installs it: you get "Homelab updated",
   and the alarm with the Tailscale step.
3. You do the Tailscale step. Ads are then blocked on every device with Tailscale on.

This doc's own merge installs nothing on homepi: the daily update now skips changes to `docs/`,
as it skips `README.md`.

## Open questions

Each has a recommended answer, which your merge accepts. Say otherwise in the task before you
merge.

1. **While homepi is off:** lookups fail on devices with Tailscale on (recommended), or a public
   second nameserver that also answers while homepi is on?
2. **The admin page:** no login, as the camera's page (recommended), or a password?
3. **The camera:** stays in homelab's base (recommended), or moves into `modules/camera/` too? A
   move touches every camera file and test, for no change you see. It is worth it only when a
   machine needs ad blocking without the camera.
