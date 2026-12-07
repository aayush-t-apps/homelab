# Design: ad blocking for your devices, homelab's first module

**Status:** proposed. Your merge accepts it, with the choices marked "recommended". The build
then follows in its own PR, which passes `test/run`.

## What you get

- **Ads and trackers are blocked on your home network:** phones, laptops, TVs and anything else
  that gets DNS from your router. No app on each device, and no Tailscale for DNS.
- **One admin page** to see what was blocked and to allow a site that breaks. It lives on homepi
  only (`127.0.0.1:8082`), and if Tailscale is on there too, homelab serves it to you at
  `https://homepi.<tailnet>.ts.net:8444` for remote access.
- **Install and the daily update manage it,** as they manage the camera. A version change is a
  PR, and your merge is the approval.
- **`install` gets modules.** Ad blocking is the first. A later service plugs in the same way,
  with no change to the camera or to `install`'s steps.

## How it works

```
 phone or laptop on home Wi-Fi ──► router DHCP ──► homepi:53 ──► AdGuard Home ──► DNS over HTTPS
   an app asks for                gives homepi      blocked: no      on homepi       to Cloudflare
   ads.example.com                as its DNS        answer           192.168.x.y     and Quad9

 workpi or your box ──► Tailscale ──► Tailscale Serve ──► admin page on 127.0.0.1:8082
   remote access only               (optional)        https :8444
```

1. In your router's LAN or DHCP settings, set the DNS server it gives to clients to homepi's
   home-network address.
2. Devices on your home network then send their lookups to homepi.
3. AdGuard Home on homepi answers. It blocks the names on its lists (AdGuard DNS filter, by
   default), and asks Cloudflare and Quad9 for the rest, encrypted (DNS over HTTPS).
4. The admin page is not part of that DNS path. It stays on homepi only, and Tailscale is only
   for remote access to it, not for ad blocking itself.

This is the normal home-network shape for a DNS ad blocker. It needs one router change, and then
it works for devices on that network by itself.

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
| While homepi is off | devices that use it for DNS can't look up names until you change DNS back | same | not affected |
| Memory on homepi | about 50 MB | about 50 MB | none |

- **AdGuard Home fits homelab's rules:** one pinned program, no new packages, a config file that
  install writes, and encrypted lookups with no second program. It is the same pattern as the
  camera program.
- **Pi-hole** does the same job, but its installer owns the setup and its updates, and encrypted
  lookups need a second service. That is more to run and less in homelab's control.
- **NextDNS** is the simplest, and it doesn't depend on homepi. But it is one more account and
  one more company that sees every lookup. Its free plan can stop blocking late in a busy month
  (a home network can make far more than a phone alone). It isn't "homelab's" either: nothing of
  it is in this repo. It stays a good fallback if homepi ever proves unreliable.

## While homepi is off

- **Devices that use homepi as DNS can't load sites.** They can still reach the router and the
  internet, but with no DNS answer they can't find names, so the internet seems down.
- **To get the internet back,** set the router's DNS back to its old value. Or, for one device,
  set a manual DNS server on it for a while (for example, the router, `1.1.1.1` or `9.9.9.9`).
  When homepi is back, put it back.
- **The other way (not recommended):** add a public second nameserver on the router. Clients do
  not treat that as a clean "use this only if the first fails" backup. Many use any DNS server
  they get, or race them. Then many lookups bypass your block list, your allowlist and your log.
  That would undo most of the point of running it on homepi.
- **While homepi is on, but AdGuard Home stops:** systemd restarts it within seconds. If it stops
  5 times in 10 minutes, systemd gives up, and you get a loud alarm: "Ad blocking stopped: home
  devices can't look up names", with what to do.
- **homepi itself never uses AdGuard Home.** Its own lookups, its alarms, its daily update and
  the Shipify box on it don't depend on the ad blocker. That alarm can always go out.

## When a site breaks, and looking after it

- **Few breaks to start with:** one block list, the AdGuard DNS filter. It is made for ads and
  trackers, with few broken sites. Install adds no stricter lists. You can add more on the admin
  page, at your choice.
- **A site or an app breaks** (a link that doesn't open, a login that fails): on the admin page,
  open **Query log**, find the name that was blocked at that time, and tap **Unblock**. It works
  at once (the device can keep the old answer for a minute).
- **Just now, without looking:** on the admin page, **Disable protection** for 1 minute, 10
  minutes or 1 hour. Blocking comes back by itself. Or, on one device, set a manual DNS server
  for a moment.
- **Nothing to look after day to day:** the block list updates itself every day. The program
  updates by a PR you merge. The log keeps 7 days. Your unblocked names and other changes stay
  through every update.
- **One place for it all:** the admin page. Nothing of it is on the router beyond the one DNS
  setting, nothing is on your phones, and there is no other account.
- **Turning it off:** `MODULES=` on homepi, or change the router's DNS back. The first removes all
  of it, your unblocked names too.

## Security

- **DNS stays on your home network.** AdGuard Home listens on homepi's home-network address for
  port 53. It is not the tailnet DNS server, and it does not listen on Tailscale for DNS.
- **Nothing is open to the internet.** The router gives home devices the DNS server, but it does
  not publish it outward. Homelab's firewall also keeps the DNS port tied to the home-network
  interface: it should not answer on Tailscale or any other interface.
- **The admin page** listens on `127.0.0.1:8082`. Devices on your home network cannot open that
  port directly. If Tailscale is on homepi, Tailscale Serve exposes it on port 8444 for remote
  access from your own box or workpi. Ports 8082 and 8444 go into homelab's firewall rule
  (`lib/firewall`): other users on homepi, such as a Shipify box's agent runs, can't open them.
- **No login on the admin page** (recommended), as for the camera's page: the page is on homepi
  only, and Tailscale or local machine access is the boundary. If your tailnet has users beyond
  your own devices, a password is the safer choice. Since version 0.107.15, AdGuard Home refuses
  a request to change a setting that isn't JSON, so another website open in your browser can't
  change it. The build checks this on the pinned version.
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
| `LAN_PORTS` | the ports it serves on the home network (`53` for ad blocking) |
| `TAILNET_PORTS` | the ports it serves through Tailscale only (`8444` for remote admin access) |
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
- **The firewall rule:** homelab's ports (8080, 8081, 8443) and each module's `PORTS`, closed to
  other users on the machine; each module's `LAN_PORTS`, open only on the home-network interface;
  and each module's `TAILNET_PORTS`, open only through Tailscale. Install writes those lists to
  `/opt/homelab/ports`, and `lib/firewall` reads them.
- **A module's alarm when its service gives up:** one small shared unit,
  `homelab-failed@.service`, which a module's service names in `OnFailure=`. Any later module gets
  that alarm the same way.

## The ad blocking module

- **`module_up`:**
  1. Downloads AdGuard Home at the pinned version (`ADGUARD_VERSION`, with a SHA-256 for each
     machine type: arm64 for homepi, amd64), only when the pin changed. It checks the checksum
     before it installs to `/opt/homelab/adblock/`.
  2. Writes its first settings, only if there are none: DNS on homepi's home-network address, the
     admin page on `127.0.0.1:8082`, no login, lookups by DNS over HTTPS to Cloudflare and Quad9,
     the AdGuard DNS filter, 7 days of log. After that, the admin page owns the settings: an
     update keeps your allowlist and changes.
  3. Install keeps two lines true at every run: the admin page's address, and the home-network
     address DNS listens on (it changes only if homepi's LAN address changes).
  4. Starts `homelab-adblock` (restarts it only when the program or its unit changed).
  5. If Tailscale is on, serves the admin page on port 8444. If not, it warns and keeps going:
     DNS still works, with the admin page local on homepi only.
  6. The first time only, sends one alarm with the one step left (below).
- **`module_check`:** the service runs; DNS answers on homepi's home-network address; a name on
  the block list gets no answer; the admin page answers; other users on homepi can't open it. It
  also confirms the protection at every install and daily update, and fails loudly if one is
  missing: DNS does not answer on homepi's Tailscale address or any other wrong address; the admin
  page listens only on `127.0.0.1`; if Tailscale is on, `tailscale serve status` shows port 8444
  for the tailnet only, with no Funnel; the firewall rule holds ports 53, 8082 and 8444 with the
  right LAN and Tailscale limits.
- **`module_down`:** stops and removes the service, the admin page on 8444, the program and its
  settings.

## Native, not a container

Ad blocking runs native: one pinned program, and systemd's sandbox around it (its own user, only
its own folder, only the right to listen on port 53). That is most of what a container adds,
without podman as a new dependency on homepi.

A container can't hold homelab itself: it is the installer, and it writes systemd units and
firewall rules on the machine. Tailscale, the firewall, systemd and the camera also stay native:
they manage the machine. An app such as AdGuard Home fits a container well, and the module
contract doesn't care which way a module runs: a later module may be a podman container (a systemd
quadlet), and ad blocking may move into one, with no change to `install`'s steps. That general
setup — podman on each machine, images pinned and updated by a merge — is its own piece of work,
past this repo.

## The one step that stays yours

Your router's DNS settings are on the router, so install can't change them. When the module is
first installed, you get an alarm, and install prints the same:

> In your router's LAN or DHCP settings, set the DNS server it gives to clients to homepi's
> address on your home network (`192.168.x.y` or similar). If the router can't do that, set the
> DNS server on each device you want to use it.

To stop ad blocking on all devices at once, change the router's DNS back.

If you want remote access to the admin page, keep Tailscale on homepi. That is only for the page,
not for DNS.

## What changes in this repo (the build PR)

| File | Change |
|---|---|
| `install` | runs the modules (above); writes the ports list |
| `lib/firewall` | reads the ports list; keeps LAN ports on the home-network interface only, and tailnet ports through Tailscale only |
| `modules/adblock/` | new: the module, its service and its first settings |
| `systemd/homelab-failed@.service` | new: the alarm when a module's service gives up |
| `defaults.conf` | `MODULES=adblock` |
| `test/run` | the module contract for each module, the ports list, the first settings and the two lines install keeps, a module taken out, the boot order with the new unit, and ad blocking still working with no Tailscale |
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
   and the alarm with the router step.
3. You do the router step. Ads are then blocked on devices on your home network.

This doc's own merge installs nothing on homepi: the daily update now skips changes to `docs/`,
as it skips `README.md`.

## Open questions

Each has a recommended answer, which your merge accepts. Say otherwise in the task before you
merge.

1. **While homepi is off:** lookups fail on devices that use it for DNS (recommended), or a public
   second nameserver that may answer first and bypass blocking?
2. **The admin page:** no login, on homepi only and through Tailscale if you keep it (recommended),
   or a password?
3. **The camera:** stays in homelab's base (recommended), or moves into `modules/camera/` too? A
   move touches every camera file and test, for no change you see. It is worth it only when a
   machine needs ad blocking without the camera.
