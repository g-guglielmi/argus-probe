# Changelog

All notable changes to argus-probe are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/). The repo ships two independently versioned things,
listed together newest first, each section headed by its exact release tag:

- **Probe image** `probe/v<zabbix>-r<n>` - the self-enrolling Zabbix proxy image. The version is the
  Zabbix version it ships plus a revision for our own changes (`-r1` again after each Zabbix bump).
  CI cuts these by itself: every push to `deploy/probe-image/` on `main` is a release, and so is a
  new upstream Zabbix version or the same version published again by Zabbix (the next revision,
  with notes CI writes; it has no section here). To write the notes by hand, add a section for the
  **next** tag in the same commit: the current revision is in `deploy/probe-image/.zabbix-base` on
  the newest `main` (fetch first: CI may have cut a revision since), so the next one is
  `revision + 1`. With no matching section, the Release lists the commit subjects since the previous
  probe tag instead.
- **Probe VM** `probe-vm/vX.Y.Z` - the self-configuring golden image. Released by pushing the tag;
  the build fails early if its section below is missing.
- **Installer** `installer/vX.Y.Z` - the USB stick that puts DietPi and a probe kit on a mini PC.
  Released by pushing the tag, like the probe VM.

---

## [Unreleased]

- **Docs (probe VM README): what the OS patching installs by itself.** Security updates, and
  Debian's point releases when they come out; it said "security suite only". Nothing changes on a VM.

## [probe/v7.0.33-r1] - 2026-12-22

### Changed
- **Zabbix 7.0.33.** Zabbix published its proxy image for 7.0.33 on 2026-12-21; the probe is built
  on it. A core moves to 7.0.33 with its own Zabbix update (the Updates page); a proxy one patch
  release ahead of its server is fine within 7.0.

### Fixed
- **The probe VM's guest agent installer keeps changed config files without asking.** On the core,
  a Zabbix update stopped half way because the package manager asked whether to keep a changed
  config file and had no one to answer (fixed there in core v0.9.37). The guest agent installer on
  the probe VM installs packages the same way, so it gets the same fix: it keeps the current config
  files instead of stopping. Nothing changes in the proxy itself; the new host tools reach a probe
  VM with its next update.

## [probe/v7.0.32-r29] - 2026-11-23

### Changed
- **Built on the refreshed Zabbix 7.0.32 base image.** Zabbix published its proxy image for 7.0.32
  again on 2026-11-22, with newer system packages. The probe itself is the same as r28: nothing of
  ours changed, and the Zabbix version is the same.
- **CI: a refreshed Zabbix base image is a release of its own.** When Zabbix published the same
  version again (newer system packages), the daily job rebuilt `:latest` under the same `-rN` and
  cut no release: Unraid and Dockhand, which compare image digests, offered an update, while Argus,
  which compares versions, showed the probes as current, so a fleet updated from Argus never got
  the refreshed packages before the next change of ours. Such a rebuild now takes the next
  revision, with its own tag and Release, and reaches every probe the usual way. A manual run of
  the job does the same. This release is the first one: it carries the base of 2026-11-22, which
  had gone out under r28.

## [probe/v7.0.32-r28] - 2026-11-17

### Fixed
- **A power cut can no longer leave a probe's identity half written.** The key, the certificate,
  the CA and `proxy.env` were written in place: a file not yet on the disk when the power goes
  comes back empty, and a probe with an empty `proxy.env` or certificate could only be enrolled
  again by hand, its token being spent. Each of them is now written aside, forced to the disk and
  renamed into place, at enrollment and whenever `proxy.env` changes later (a new core host, a new
  check-in token), so a cut leaves the old file or the new one.
- **An incomplete enrollment is not made worse.** A probe that finds some of its four files missing
  or empty says so and enrolls again, and until that has gone through it leaves the files that are
  there alone. Before, the retry overwrote the key first and deleted it when the core refused the
  spent token. When the core refuses, the log now says what to do: enroll the probe again with a
  new token from the Argus Probes page.
- **The pull request check enrolls a probe.** `test/probe_live_test.sh` now also enrolls the image
  against a stand-in for the core (`test/fake_core.py`): a new probe, one whose `proxy.env` came
  back empty with its token spent, and the same one with a new token.

## [probe/v7.0.32-r27] - 2026-11-17

A power cut on a probe, above all a Raspberry Pi on its SD card. Both changes reach a probe with its
next update; nothing to do on the box.

### Changed
- **Collected values wait in memory, not on the disk.** Until now the proxy wrote every value to its
  local SQLite file before sending it (Zabbix's "disk" buffer): on a Pi that is the SD card, written
  all day, and it is the file a power cut damages. The proxy now runs Zabbix's **hybrid** buffer:
  values stay in memory (16 MB) while the core answers, and go to the file only when the core is
  away and the memory fills or its oldest value is ten minutes old, and on a clean stop. Values
  already in the file are sent first, so the change loses nothing; the 7 days kept during a core
  outage hold as before. What it costs: a power cut while the core is unreachable loses up to ten
  minutes of values where it lost none. `ZBX_PROXYBUFFERMODE=disk` on the container brings the old
  way back; `ZBX_PROXYMEMORYBUFFERSIZE` and `ZBX_PROXYMEMORYBUFFERAGE` change the two numbers. A
  probe that sets `ZBX_PROXYLOCALBUFFER` stays on disk, since Zabbix refuses the two together.

### Added
- **A local database a power cut damaged no longer stops the probe.** Zabbix opens that file
  without forcing its writes to the disk, so a cut in the middle of one can leave it damaged, and a
  proxy with a damaged file stops at every start until someone removes the file by hand on the
  probe's host. The file holds nothing but the values not yet sent (the configuration comes from the
  core again). Before each start the probe now checks it: a damaged one (SQLite says so, it is no
  database, or it is empty) is set aside as `<name>.sqlite.damaged`, one copy kept, and the proxy
  starts with a new one, with a line in the container's log. A healthy file, or one the check can't
  judge (the disk gives errors, the check takes over two minutes), is left alone.
  `ARGUS_DB_CHECK=0` skips the check.
- **Pull requests start the image.** A pull request now runs the tests, builds the image without
  publishing it and starts it as an enrolled probe (`test/probe_live_test.sh`): the proxy must come
  up on the settings above, and come back after its database file was overwritten.

## [probe/v7.0.32-r26] - 2026-11-10

### Fixed
- **Ookla refusing the address is no longer retried.** r25's reason showed what "code 173" was:
  Ookla's servers answering "Too many requests received" for the probe's internet address, which
  counts every Ookla tester behind it (a Speedtest Tracker on the same line, for one). r25 tried again
  up to three times, adding to the count. That refusal now ends the run at once and reads "Ookla
  refused the test: too many tests from this address"; other failures are still tried again.

## [probe/v7.0.32-r25] - 2026-11-10

### Fixed
- **Ookla speed tests try again instead of failing.** About half the runs on one site ended with
  "it ended (code 173) with no result". A try that fails is now run again after 15 seconds, and when
  a chosen server (`{$SPEEDTEST.SERVER}`) fails twice, once more on the server Ookla picks; the run's
  test site then says "server N failed twice". All tries fit in 165 seconds (argus-core gives the
  item 180). A failure now carries the CLI's own last line beside its exit code, so the reason says
  more than a number.

## [probe/v7.0.32-r24] - 2026-11-10

### Added
- **Argus actions run on the probe** (argus-core DESIGN 7r): a fix someone runs from a sensor in
  trouble (restart a service or a container over SSH, run a command, save a NetScaler's config,
  call a webhook). Each action is a Zabbix script Argus owns; Zabbix runs it on the probe that
  monitors the host, with the host's own monitoring login, so a probe and the core behave the same.
  The image ships `argus_action.py` (stdlib only, mirrored in argus-core), which takes every value
  base64-encoded, so nothing a person typed is read by a shell, and answers one JSON object: worked or
  failed, why in words, and what the host must allow (a sudoers line).
- **Remote commands are on** (`ZBX_ENABLEREMOTECOMMANDS=1`, each one logged with
  `ZBX_LOGREMOTECOMMANDS=1`): Zabbix refuses the scripts without it. `ZBX_ENABLEREMOTECOMMANDS=0` on
  the container turns actions off for that probe.

## [probe/v7.0.32-r23] - 2026-11-06

### Changed
- **NanoPi boards on DietPi count their kernel updates** (argus-core DESIGN 14a: the NanoPi NEO3, and
  the NEO3 Plus on DietPi's NanoPi Zero2 image). DietPi ships their kernel and bootloader from its own
  repository (label "DietPi"), which Argus's kit script now has the patching take wherever a box has
  it set up; the OS report counts its pending packages with the security updates, as it already did
  for Raspberry Pi's repository on a Pi.

## [installer/v0.1.0] - 2026-11-06

### Added
- **The Argus probe installer stick** (`deploy/installer/`, argus-core DESIGN 14a). A small UEFI
  live system on a FAT32 stick that writes DietPi's mini PC image (added by the user, not bundled)
  to the internal disk, checks the copy, sets the probe kit's lines in DietPi's `dietpi.txt` and puts
  its `Automation_Custom_Script.sh` beside it, then marks the kit used and restarts into DietPi's
  first boot. Nothing is written before Enter on the disk it shows. CI boots it in QEMU against a
  blank disk on every change.

## [probe/v7.0.32-r22] - 2026-11-06

### Added
- **The host tools on a DietPi probe** (a Raspberry Pi or a mini PC, argus-core DESIGN 14a). The OS
  reads **"DietPi 10.8 (Debian 13.7)"**; a DietPi release waiting to be applied rides the report as
  `dietpi_update`, and **Patch now** applies it (`dietpi-update 1`) after the security updates. On a
  Pi the update count also takes Raspberry Pi's own repository (its kernel and firmware), which the
  patching applies there.

### Changed
- **A pending reboot is found more ways**, on a VM too: besides `/var/run/reboot-required`, the
  running kernel's modules being gone (upgraded in place) or a newer kernel of the running flavour
  installed than the one running. The reboot check asks the reporter (`--reboot-needed`), and the
  report carries why (`reboot_why`). The results say "probe host" instead of "probe VM".

## [probe/v7.0.32-r21] - 2026-11-05

### Added
- **The public address's country.** The hourly lookup already reads Cloudflare's trace; its country
  (`loc=`, two capital letters) now rides every report with the address, as `public_cc`, for the
  flag beside the public address on the Probes page (argus-core). Still one call an hour.

## [probe/v7.0.32-r20] - 2026-11-04

### Changed
- **Every report carries the public address.** r19 sent it only with the report right after a
  lookup, so a core that wasn't listening for it yet (or one lost report) left the Probes page
  without it until the next lookup. Now every report carries the last address found, with its age
  (`public_age`); a failed lookup keeps the last one. The lookup runs every hour instead of every
  half hour, and still whenever the probe's own address changes.

## [probe/v7.0.32-r19] - 2026-11-03

### Added
- **The probe reports its addresses.** The minute report carries the address the container reaches
  out from (`ip`) and, every half hour and whenever that address changes, the probe's public one
  (`public_ip`), looked up with one HTTPS call to Cloudflare's trace at `1.1.1.1` (no name to
  resolve). A probe VM's OS report adds the VM's LAN address and gateway (`lan`), since its container
  runs on Docker's bridge and sees only a 172.17.x address. Argus shows both under the probe's name
  on the Probes page (argus-core with the matching change; an older core ignores them).

## [probe/v7.0.32-r18] - 2026-11-03

### Added
- **The probe image runs on arm64 too.** Every build publishes `linux/amd64` and `linux/arm64`
  under the same tags and one signature, so a Raspberry Pi 4 or 5 on a 64-bit OS runs a container
  probe from the same `docker run`. Nothing changes on x86: Docker picks the image for its platform.

## [probe/v7.0.32-r17] - 2026-11-03

### Added
- **A probe VM's reboot window, from Argus.** A probe VM reboots only when an update needs it, in
  its reboot window: the fleet's, set on Argus's Updates page (every day at 03:00 by default, what
  the VM did before), or one of its own; or notify only. The window reads on the core's clock,
  whatever time zone the VM runs. The check-in hands it over, the proxy container keeps it as
  `reboot-window.json` in the data folder, and the new host tool `argus-reboot-check` (a 5-minute
  timer) honours it; unattended-upgrades' own reboot is switched off. Without a window from Argus
  (an older core) the VM keeps every day at 03:00 on its own clock.
- **Reboot now and Patch now on a probe VM.** Argus hands the request to the proxy container at
  its check-in; the container drops `reboot-request.json` or `patch-request.json` in the data folder,
  and a path unit starts `argus-reboot-check` or the new `argus-patch` within seconds. A reboot
  happens only if the OS still asks for one, Patch now runs the same security-only
  `unattended-upgrade` as the daily one, and each leaves a result for Argus.
- **The OS report says more.** `argus-os-report` also sends that the VM takes Reboot now and Patch
  now, when it booted, and the last reboot and patch results, and runs a minute after boot (was
  four), so a reboot from Argus shows as done soon after the VM is back.

### Changed
- **The probe VM image** turns off unattended-upgrades' own reboot at build (from probe-vm v0.3.9):
  the reboot window decides.

## [probe/v7.0.32-r16] - 2026-11-03

### Fixed
- **A diagnostic ping reads its replies.** The image's `ping` is iputils (the Zabbix base image
  installs it over busybox's), whose reply lines say `icmp_seq=1`; the diagnostic only read
  busybox's `seq=0`, so every answered ping showed "no reply within 1 s", 100 % lost, while a
  traceroute to the same target got through. Both formats read now, and a ping that cannot run at
  all (exit 2, a socket it may not open) says why instead of passing for a lost reply.

## [probe/v7.0.32-r15] - 2026-11-03

### Fixed
- **Results reach Argus where the core's name has no AAAA record answered cleanly.** A diagnostic,
  network scan or UniFi sweep posted its results with one lookup for both address families, and
  musl (the image is Alpine) reads that whole lookup as "no such name" when the AAAA half comes
  back NXDOMAIN, as some DNS setups answer for a name with only an A record. The check-in goes
  through curl and was never hit, so a probe checked in fine and lost every result: a diagnostic
  ended "none of its results reached Argus". The three now post through `argus_corepost.py`, which
  looks the core up IPv4 first, each family on its own, sends `User-Agent: argus-probe`, and logs a
  failed post with why to the probe's container log.

## [probe/v7.0.32-r14] - 2026-11-03

### Added
- **Diagnostics from the probe.** A ping, a traceroute or a DNS lookup someone starts in the Argus
  UI (a host's or a probe's menu, Diagnose) runs on the probe: the check-in hands it out,
  `argus_diag.py` runs busybox's ping and traceroute against the target's IPv4 address, or asks the
  DNS server directly and the system resolver too, and posts the results back as they come. The
  probe advertises it with `"diags": true` in its minute report; an older Argus never sends one.
- **Fast check-ins while a diagnostic waits.** The check-in answer may carry `next`, the seconds
  until the next check-in (held to 2..60): Argus asks for 3 while a diagnostic waits for the probe
  or the dialog that may start one is open, and the probe goes back to the minute by itself.

## [probe/v7.0.32-r13] - 2026-10-28

### Changed
- **A probe VM reports right after its host tools change.** The VM re-ran its OS report straight
  after an install only when a systemd unit had changed; a new reporter alone waited for the next
  hourly run, so r12's "Debian 13.7" took up to an hour to show. Now any file the sidecar writes
  makes the VM reload and report at once, as the core VM already does.

## [probe/v7.0.32-r12] - 2026-10-28

### Changed
- **A probe VM reports Debian by its point release: "Debian 13.7", not "Debian 13 (trixie)".** The
  OS reporter (a host tool, so it reaches every probe VM with this release) reads os-release's
  `DEBIAN_VERSION_FULL`, or `/etc/debian_version` on Debian before 13; any other OS keeps its
  `PRETTY_NAME`. Argus shows it on the Probes and Updates pages from the next hourly report.

## [probe/v7.0.32-r11] - 2026-10-28

### Changed
- **Xen's guest agent runs from XenServer's own systemd unit.** xe-guest-utilities' .deb starts it
  with a SysV init script, which systemd runs only through a compatibility layer it is dropping
  ("This compatibility logic is deprecated, expect removal soon" on the console at every reload).
  `argus-guest-agent` now installs the native unit from XenServer's repository
  (`mk/xe-linux-distribution.service`, with Debian's paths and `ConditionVirtualization=xen`) under
  the same name, replaces r10's drop-in with it and moves the running agent over.
- **Only kernel errors on the probe VM's console** (`argus-console-quiet`, a host tool). The VM
  boots without "quiet", so the kernel printed every informational line (the containers' network
  ports, systemd's notes) over the console menu; now only errors reach the screen and the rest stays
  in the journal.

### Fixed
- `argus-guest-agent` wrote each line to the journal twice when systemd ran it.

## [probe-vm/v0.3.8] - 2026-10-28

The VM image with every hypervisor's guest agent. It is what a new probe VM boots from; a probe VM
already running gets the same through the probe image (r9 and r10) and keeps its disk.

### Added
- **Every hypervisor's guest agent, each starting only on its own** (`argus-guest-agent --all` at
  build, with service starts held): xe-guest-utilities 10.0.0 for XCP-ng and XenServer (XenServer's
  release, pinned by its checksum), open-vm-tools for VMware, qemu-guest-agent for KVM (Proxmox,
  libvirt, Nutanix AHV; it runs when the VM has the QEMU guest agent channel) and hyperv-daemons for
  Hyper-V, so the hypervisor shows the VM's addresses, OS and memory from the first boot.
- **The OS status reaches Argus as soon as the probe enrolls**: `argus-os-report.path` is enabled at
  build, so a VM set up with the seed ISO shows its OS version right away instead of up to an hour
  later.

The image pulls argus-probe `:latest` (7.0.32-r10) and argus-updater `:latest` (0.2.19) at build.

## [probe/v7.0.32-r10] - 2026-10-28

### Added
- **The hypervisor's guest agent on the probe VM** (`argus-guest-agent`, a host tool this image
  brings to the VM: run at boot, and again an hour after a failed try). XCP-ng and XenServer get
  xe-guest-utilities (XenServer's own release, taken only with its pinned checksum), VMware
  open-vm-tools, KVM qemu-guest-agent (it runs when the VM has the QEMU guest agent channel),
  Hyper-V hyperv-daemons, so the hypervisor shows the VM's addresses, OS and memory. Only the one
  of the hypervisor the VM runs on is installed, and each starts only on its own; a VM that already
  has a Xen agent keeps it. The next probe-vm image carries all of them from its build. The script
  is one file with the core VM's (argus-core), and the core's weekly scan fails when they drift.

## [probe/v7.0.32-r9] - 2026-10-27

### Fixed
- **A new probe VM's OS version and patch status show as soon as it enrolls**, not up to an hour
  later. The OS reporter ran 4 minutes after boot and then hourly; on a VM set up with the seed ISO
  its first run came before the probe had enrolled, so it had no token to report with and the
  Probes page showed no "VM OS version" until the next run (or a reboot). A path unit now runs it
  when the probe container writes its check-in token (`argus-os-report.path` on `proxy.env`).
  Existing probe VMs get it from this image through the host-tools channel; the next probe-vm
  image enables it at build.

## [probe/v7.0.32-r8] - 2026-10-27

### Added
- **The probe renews its own certificate.** Its key never leaves it, so thirty days before the
  certificate ends the probe makes a new key and asks Argus to sign it (`/api/probes/renew-cert`,
  core v0.9.9 or newer). It proves who it is with its check-in token AND its current certificate plus
  a signature over the request made by the current key. The answer is taken only when it is for the
  new key, the same name, signed by the CA the probe trusts and ending later; the old pair stays as
  `proxy.crt.old` / `proxy.key.old`, and the proxy restarts on the new one. A failure is logged
  (`argus-probe: certificate renewal failed, trying again in an hour: ...`) and tried again hourly.
  The minute check-in also reports when the certificate ends, which Argus shows under Settings >
  Certificates.

## [probe/v7.0.32-r7] - 2026-10-27

### Added
- **The probe takes the renewed monitoring CA by itself.** The core VM now renews the CA two years
  before its end, signed again with its own key and name (core: `argus-cert-renew`), so every
  certificate it signed stays trusted and only `ca.crt` needs the new end. The minute check-in reports
  the SHA-256 of the probe's `ca.crt`, Argus answers a different one with its CA, and the probe saves
  it only when it is a renewal of the CA it has: one certificate, the same name and key, valid now,
  ending later. Anything else is refused and said once in the log (`argus-probe: refusing the CA
  Argus handed out: ...`), since another CA could let another server pass for the core. The Zabbix
  proxy reads its CA at start, so it uses the renewed one from its next start; one still running on a
  CA within 30 days of its end stops itself and Docker's restart policy brings it back on the new one.

## [probe/v7.0.32-r6] - 2026-10-27

### Security
- **Every build takes Alpine's current packages; r5's curl fix, for real.** r5 was meant to carry
  curl and libcurl 8.23.0-r0 (CVE-2026-92392, HIGH; CVE-2026-92388, MEDIUM), but its build reused
  the cached layer of the `apk upgrade` line, which had not changed, so it shipped r4's 8.22.0-r0.
  The Dockerfile now declares `APK_REFRESH` before that line and CI passes its run id, so the layer
  is built afresh every time. Nothing else changes.

## [probe/v7.0.32-r5] - 2026-10-27

_Superseded by r6: this build reused a cached package layer and still carries curl 8.22.0-r0._

### Security
- **Rebuilt for Alpine's curl fix.** The weekly scan in argus-core found curl and libcurl 8.22.0-r0
  in the image with a HIGH advisory (CVE-2026-92392, a use-after-free on HTTP/2 uploads) and a
  MEDIUM one (CVE-2026-92388, FTP wildcard downloads), both fixed in 8.23.0-r0, which the 3.24
  branch now ships. The image's build already runs `apk upgrade`, so this release is the same probe
  rebuilt with the fixed packages; nothing else changes.

## [probe/v7.0.32-r4] - 2026-10-25

### Fixed
- **HTTP and TCP checks resolve IPv4 first** (`argus_http.py`, `argus_tcp.py`). This image's libc
  (musl) treats a combined IPv4 and IPv6 lookup as "no such name" when the IPv6 half comes back
  NXDOMAIN, which AdGuard Home answers for a name rewritten to another name; the checks then
  reported every such URL as not resolving. Both now ask for IPv4 addresses on their own and try
  them first, asking for IPv6 only when a name has no IPv4 address. The TCP check also tells a
  resolver that didn't answer from a name that doesn't exist, like the HTTP one.

## [probe/v7.0.32-r3] - 2026-10-25

### Fixed
- **HTTP checks tell a resolver that didn't answer from a name that doesn't exist**
  (`argus_http.py`). A DNS server that drops or refuses the probe's query made a URL "down" with
  "the host name does not resolve", the same words as for a name that doesn't exist, and a single
  dropped lookup was enough. The check now says "the resolver did not answer in time (the DNS
  server drops or refuses the query)" for that case and asks once more after a second before
  reporting; a name that doesn't exist is reported at once as before.

## [probe-vm/v0.3.7] - 2026-10-23

The VM image with the host tools installed at build and the console menu as the break-glass
account's login shell. (probe-vm/v0.3.6 was tagged on the same files but its build failed: the
build VM had not been given the host folder; nothing was published.) It is what a new probe VM boots from; a probe VM already running keeps its
host files until it is re-imaged (or opts in by writing `host-tools.json` into its data folder).

### Added
- **The host tools installed at image build** from `deploy/probe-vm/host` (`install-host-tools.py
  --root /`), with `host-tools.json` in `/docker/argus-probe` as the sign the argus-updater looks for.
- **The console menu is the `argus` account's login shell**: first boot runs
  `argus-console --make-login-shell argus` after it creates the break-glass user.
- **`cloud-guest-utils`** in the image, for the menu's "Grow the disk".

The image pulls argus-probe `:latest` (7.0.32-r2) and argus-updater `:latest` (0.2.17) at build.

## [probe/v7.0.32-r2] - 2026-10-23

### Added
- **The probe VM's host side rides the image** (`deploy/probe-vm/host/`, carried as `/host-tools`
  with a manifest and `install-host-tools.py`): the OS reporter, the console menu and their units
  are installed at image build and, from updater 0.2.17, kept current by the sidecar after each
  probe update, so they follow the probe release instead of a new VM image. `host-tools.json` in
  the data folder marks a probe VM; a container probe is left alone.
- **A console menu on the probe VM** (`argus-console`, the same file as the core's): logging in as
  the break-glass `argus` account shows the address, the core it reports to, time sync, disk, OS
  updates and the state of Docker, the proxy and its updater, then networking (with a safety
  revert over SSH), hostname, a connectivity test including the core, restart the probe or the
  updater, a check-in with Argus on demand, logs, the core this probe talks to, OS updates, grow
  the disk, keyboard and time zone, reboot, power off and a shell. First boot makes it the
  account's login shell; ssh commands and scp still reach bash.

### Changed
- **The OS reporter** moved to `/usr/local/sbin/argus-os-report` (from the host tools) and also
  keeps `os-status.json` in `/docker/argus-probe` for the console menu.

## [probe/v7.0.31-r32] - 2026-10-19

### Security
- **The image takes Alpine's current patches at every build.** The weekly scan in argus-core found
  libexpat 2.8.5-r0 in the image with a HIGH advisory (CVE-2026-77214, fixed in 2.9.0-r0), next to
  the expat and zlib MEDIUMs (CVE-2026-102633, CVE-2026-85091) carried since r31. They come with
  the stock Zabbix proxy image, and a fix in Alpine's branch reached the probe only when Zabbix
  rebuilt that image. The Dockerfile now runs `apk upgrade` before it adds its packages, so every
  build of ours patches the base's own packages too. Nothing else changes; the fleet moves to this
  image through the updater as usual.

## [probe/v7.0.31-r31] - 2026-10-17

### Security
- **The probe image is signed** (Sigstore, keyless): the signature is bound to this repository's
  build workflow and recorded in the public transparency log. The argus-updater checks it before
  it recreates a proxy on a new image, so an image that someone pushed with a registry token,
  not this build, is refused on every probe host. The image itself is otherwise unchanged from r30.

## [probe/v7.0.31-r30] - 2026-10-15

### Fixed
- CPU utilization of a Linux host monitored over SSH can't read past 100 % or under 0 % any more.
  It is worked out from two reads of the kernel's CPU counters a second apart, and the kernel
  documents that the I/O-wait counter can go backwards: on a busy, disk-heavy host the idle share
  could come out negative (a reading over 100 %) and overshoot on the next read, raising and clearing a CPU
  warning. Each counter's change is taken on its own now, a counter that went backwards counts as
  no time, and the share is held to 0-100 (the same script as argus-core's).

## [probe/v7.0.31-r29] - 2026-10-12

### Fixed
- The probe's minute check-in with Argus works again. Since r8 it sent Argus an empty report on
  every probe without process counts set on its container (all of them, normally), so Argus turned
  it down: only the report at the container's start got through, with just the version. That left
  probes not reporting their Zabbix process counts and CPU (the Probes page's "doesn't report its
  process counts yet"), a new probe never saying it can run scans and UniFi sweeps (offered as
  "needs probe update"), and queued subnet scans, UniFi sweeps and "Ask the probe" certificate
  reads never reaching any probe. The container log showed `jq: invalid JSON text passed to
  --argjson` every minute.
- A part of the report that can't be read (the process counts, the CPU) is now left out on its own
  instead of emptying the whole report, and the image's CI checks the report before every build.

## [probe/v7.0.31-r28] - 2026-10-08

### Added
- The XCP-NG collector lists, every poll and whatever VM monitoring is set to, each VM's network
  cards (MAC addresses), its IPv4 addresses when the guest tools report them, and the hypervisor it
  runs on. Argus (core, with this release) places the hosts that are those VMs under their
  hypervisor: on the site's map, on the Device tab's path, and for alerts, so a hypervisor that goes
  down holds its VMs' alerts and names them in its own. The two extra XAPI calls never fail a poll;
  a pool that refuses them just lists nothing. Each hypervisor entry also carries its address.

## [probe/v7.0.31-r27] - 2026-10-06

### Fixed
- The speed test keeps timing the round trip while the line is busy when one of those round trips
  fails (refused, or its connection reset under the load): it skips that one and reconnects for the
  next, where it used to stop, so a run could report no latency while downloading or uploading.

## [probe/v7.0.31-r26] - 2026-10-04

### Added
- The speed test can run Ookla's Speedtest CLI instead of Cloudflare's test, when the probe's admin
  chose it in Argus and accepted Ookla's terms. The image doesn't carry it: the first run downloads
  version 1.2.0 from Ookla, checks it against its pinned checksum (the image build checks the pins
  against Ookla's download) and keeps it in `/var/lib/zabbix/ookla` on the data volume. Its results
  fill the same sensors, plus packet loss when the server measures it, and its errors say why.

### Fixed
- The speed test no longer uses up Cloudflare's hourly allowance on a fast line: a run moves at most
  about 720 MB down and 300 MB up, shared among its connections, no more than one test on
  Cloudflare's own page. A fast line is measured on that data, from the warm-up to the first connection
  done; a slower one stops after the seconds set, as before. The round trip while busy is timed more
  often, so a short run still has enough samples.

## [probe/v7.0.31-r24] - 2026-10-04

### Fixed
- The speed test uses the whole line: 8 connections by default (up to 16), each one long request for
  the run instead of a new one every second, so a 2.5 Gbps line reads as such.
- It asks Cloudflare only for what it serves any client, with no headers posing as its own page: the
  public address and Cloudflare site come from /cdn-cgi/trace, the provider from RIPEstat.
- A refused connection is no longer a lower speed: that direction reports no speed and why. Cloudflare
  limits how much one address tests in an hour; its HTTP 429 now says so, with how long it asks to
  wait.

## [probe/v7.0.31-r23] - 2026-10-04

### Added
- A speed test collector (`argus_speedtest.py`) for the Speedtest add-on on a site's Probe host: it
  measures the site's internet against Cloudflare's speed test (download and upload over several
  connections, the idle round trip and its jitter, the round trip while each direction is busy) and
  reports the public address, the network that owns it and the Cloudflare site it reached, or why it
  could not measure. Standard library only.
- The HTTP collector takes a name for a URL (`#name=Microsoft%20365`), which its sensors carry instead
  of the host and path: the Common SaaS add-on names its services with it.

## [probe/v7.0.31-r22] - 2026-10-02

### Changed
- The HTTP collector asks for the page even when it refuses the URL's certificate: the URL is still
  down for the certificate, but its response time and status code keep coming, over the unchecked
  connection, instead of stopping until the certificate is fixed.

## [probe/v7.0.31-r21] - 2026-10-02

### Changed
- The HTTP collector's `ignore` certificate mode no longer reads the certificate: a URL set to
  `ignore` reports no days left, so it gets no certificate sensor and no expiry alerts (the other
  modes track the expiry as before).

## [probe/v7.0.31-r20] - 2026-10-01

### Changed
- The HTTP collector reports a certificate's days left to four decimals instead of one, so Argus
  draws the countdown as a smooth line instead of a step every 2.4 hours (it shows whole days).

## [probe/v7.0.31-r19] - 2026-10-01

### Fixed
- The HTTP collector's `self-signed` mode refused devices whose firmware sends its certificate with
  the device's own "CA" that isn't marked as one (seen on a NAS and on UniFi gateways): the strict TLS
  check said "invalid ca certificate". The mode now reads the certificate itself and checks what it
  promises: valid now and, for a URL by name, issued for that name (its alternative names, else its
  common name). A wrong name now says which names the certificate has.

## [probe/v7.0.31-r18] - 2026-10-01

### Added
- The HTTP collector takes options per URL, after `#` like a query: `tls=verify|self-signed|ignore` (its
  own certificate check, instead of the host's), `text=...` (text its page must contain) and
  `notext=...` (text it must not). The older `#text` and `#!text` still read.
- A URL can be a host without a scheme (`10.0.0.20`, `10.0.0.20:8443/admin`), which gets the host's
  scheme.

### Changed
- A URL's id comes from the URL alone, so changing its options keeps its sensors and their history.

## [probe/v7.0.31-r17] - 2026-10-01

### Changed
- The HTTP collector's `self-signed` mode checks the certificate's name only when the URL uses a name.
  A URL by IP address (a device added by its address) is accepted with the device's own certificate as
  long as it is valid now, since such a certificate names the device's hostname and rarely its address.

## [probe/v7.0.31-r16] - 2026-10-01

### Added
- The HTTP collector's `self-signed` certificate mode: a certificate no CA vouches for (a device's own,
  or one from a private CA) is accepted, but it must still be for the URL's name and not expired, so a
  wrong or expired certificate is still caught. `verify` (a known CA's certificate) and `ignore` (any
  certificate) stay as they were; the expiry is reported in every mode.

## [probe/v7.0.31-r15] - 2026-10-01

### Added
- An HTTP collector, `argus_http.py`: fetches every listed URL of a host at once and reports, per URL,
  whether it answered as expected (an accepted status code after redirects, text the page must or
  must not contain, a trusted certificate), the status code, the response time, the days its
  certificate has left (read even when the certificate isn't trusted) and, when it didn't answer as
  expected, why (`returned 502 Bad Gateway`, `the page does not contain "Welcome"`, `the certificate
  is not trusted: self-signed certificate`, `no answer within 10 s`). It backs Argus core's
  HTTP/HTTPS endpoint add-on.

## [probe-vm/v0.3.5] - 2026-09-30

Refresh of the probe appliance golden image: the new folder layout. It is what a new deployment gets.
The probe image is pre-pulled at build time from `:latest` (`probe/v7.0.31-r14` today: failed systemd
units, CPU iowait and steal, TCP port checks).

### Changed
- The probe container's files are in `/docker/argus-probe` (`/docker/<container name>`, like the core
  VM and the Add probe wizard's `docker run`): the proxy's database and buffer, its certificates, the
  enrollment state, and `snmptraps/`. The folders are listed in the probe VM README.

## [probe/v7.0.31-r14] - 2026-09-30

### Added
- The Linux-over-SSH collector reports the systemd units that are failed (any unit, from
  `systemctl list-units --state=failed`, no privileges needed) with their names, and the CPU time
  spent waiting on storage (iowait) and taken by the hypervisor for other guests (steal).
- A TCP port collector, `argus_tcp.py`: connects to every listed port of a host at once and reports,
  per port, whether it answered, the connect time and, when it didn't, why (refused, no answer, no
  route to host). Nothing is sent over the connection.

### Fixed
- The Linux-over-SSH collector no longer counts guest CPU time twice in the utilization of a host that
  runs VMs itself.

## [probe-vm/v0.3.4] - 2026-09-30

Refresh of the probe appliance golden image. Existing VMs are not changed by this; it is what a new
deployment gets. The probe image is pre-pulled at build time from `:latest` (`probe/v7.0.31-r12`
today: collector failure reasons, the UniFi controller MAC for scanned devices, the container
healthcheck).

### Security
- Docker is installed from Docker's apt repository with the signing key's fingerprint pinned, instead
  of the `get.docker.com` script.

### Changed
- The Release is published beside the probe image releases and no longer takes the repository's
  Latest mark from them.

## [probe/v7.0.31-r13] - 2026-09-30

### Added
- The Linux-over-SSH collector can report systemd units and Docker containers in the same session:
  the units listed in the host's options (`systemctl show`, no privileges needed) and the containers
  whose name matches its filter (`docker ps -a`, which needs docker rights). Each is reported running
  or not with its state (`failed (failed), result exit-code`, `Exited (1) 2 hours ago`); a unit name
  is checked before it reaches the remote command line, and the container filter is applied by the
  collector, never on the target. A host without either option is polled exactly as before.

## [probe/v7.0.31-r12] - 2026-09-29

### Fixed
- A network scan that matches a device to a saved UniFi controller now passes on the controller's
  own MAC for it. A gateway answers on its LAN with a derived address, so a gateway matched by IP
  used to be added with a MAC the controller doesn't know, and none of its sensors could read.

## [probe/v7.0.31-r11] - 2026-09-29

### Added
- The collectors say why a poll failed. The SSH, XCP-NG and NUT collectors print an `error` field
  next to `reachable` (the line ssh printed, such as `Permission denied (publickey)` or `Host key
  verification failed`; the XAPI failure; upsd's `ERR` answer and what it means, such as no UPS by
  that name), and the DNS check words its failures (`the server answered NXDOMAIN`, no answer within
  3 s). Argus shows the reason next to the down reading and puts it in the alert; the core's templates
  keep it in a Collection error item. Reasons carry no secret: only what the other side said and
  which setting to check.

## [probe/v7.0.31-r10] - 2026-09-29

### Added
- A Docker `HEALTHCHECK` (`/app/healthcheck.py`, standard library only): healthy while the Zabbix
  proxy process runs and accepts connections on its listen port (`ZBX_LISTENIP` / `ZBX_LISTENPORT`,
  default the loopback and 10051). Every 30 s, a 120 s start period for a first boot's enrollment,
  unhealthy after 3 failures. Whether the proxy reaches the core stays out of it: Argus alerts on
  that, and a restart can't fix the network.

## [probe/v7.0.31-r9] - 2026-09-29

### Added
- The check-in reports the CPU (`cpu`): the CPUs the container sees, a container CPU limit (cgroup
  v2 `cpu.max` or the v1 CFS quota; 0 = none) and the load average. Argus uses it to add no
  processes to a probe short on CPU, and to tell the admin so. Every value is checked for shape
  before it is sent.

### Changed
- The release notes no longer mention Watchtower: probes update from the Argus Probes page (with the
  argus-updater sidecar), the Unraid GUI or Dockhand.

## [probe/v7.0.31-r8] - 2026-09-29

### Added
- Zabbix process counts sized by Argus: the check-in reports the counts the proxy started with
  (`procs`) and which ones are set on the container (`procs_pinned`); at start the probe saves the
  counts Argus hands out to `procs.env` on its data volume (read as data, each value checked) and
  starts Zabbix with them. A `ZBX_START*` variable on the container still wins, and the image
  defaults stay (5 ICMP pingers, Zabbix's own for the rest). An Argus without the feature changes
  nothing.

## [probe/v7.0.31-r7] - 2026-09-29

### Security
- The XCP-NG and Linux SSH collectors (and the sweep script's manual mode) wipe their own command
  line as soon as they have read their arguments, so a password Zabbix hands them as an argument
  shows in `ps`, `top`, `docker top` or a support bundle only during interpreter start-up, not for
  the whole check. Zabbix can pass a value to an external check no other way; the proxy's own
  configuration database holds the same macros, so this closes the accidental capture, not access
  by whoever already runs inside the container.

### CI
- Actions pinned to commits, permissions granted per job, provenance and SBOM attestations on the
  probe image; `:latest` and a Release are only ever produced from `main`.

## [probe/v7.0.31-r6] - 2026-09-29

### Added
- The sweep script answers a **certificate check** job (`cert_only`) from Argus: it connects to the
  controller URL, reports the certificate it presents (SHA-256, subject, issuer, expiry) and
  nothing else, so a controller only the probe can reach can be pinned from the Argus dialog. A
  sweep refused by the certificate check reports the certificate it saw the same way.

## [probe/v7.0.31-r5] - 2026-09-29

### Security
- **Controller certificates are checked** in scans and sweeps as the controller's saved policy
  says (Argus `v0.5.14`+ hands it out with the job): verify against the CA store, pin a SHA-256
  fingerprint (compared on the very connection each request uses), or ignore. An older Argus sends
  no policy and the scripts verify against the CA store, so a self-signed console then needs its
  certificate pinned or ignored in Argus.
- **XCP-NG collector:** a sixth argument (`{$XCP.TLS}`: pin / verify / ignore, default pin) decides
  how the XAPI certificate is checked. *pin* trusts it on first contact and remembers its SHA-256
  under `/var/lib/zabbix/argus-pins/`; a change is refused and reported as `tls_error` with
  `reachable=0`.
- **Linux-by-SSH collector:** refuses a login name that would read as an ssh option, a port outside
  1-65535 and a key outside `/var/lib/zabbix/ssh/`; the target follows `--`. The comment about
  passwords now says what is true: ssh's argv carries none, the script's own does (a Zabbix macro).

## [probe-vm/v0.3.3] - 2026-09-29

### Security
- **A setup code guards the first-boot page.** The page is reachable by anyone on the VM's network
  until the probe enrols, and what it collects decides which server the VM trusts. It now prints an
  8-character code on the hypervisor console (and the console login banner) and refuses a submission
  without it; ten wrong codes replace it. The stored token is never shown again on the "change and
  retry" form, and opening that form no longer stops the running services.
- **Every value is checked** before it reaches the probe's env file: the enrollment URL must be
  `https://<argus>/api/enroll` (a "no HTTPS, lab only" switch allows http and passes
  `ARGUS_ALLOW_INSECURE_CHECKIN=true` to the container), the token and core host must look like a
  token and a host. A seed disk goes through the same checks.
- **SSH password login is limited to the break-glass account**: off for every other account and for
  root (keys work for all), so the password Argus reveals still works over the site VPN when the
  console isn't at hand, and nothing else on the VM can be guessed at over the network.
- No console to read the setup code from? The seed ISO is the zero-touch path and needs no code.
- The break-glass user is no longer in the `docker` group (sudo already covers it, and is logged).
- The page answers with `Cache-Control: no-store` and `X-Frame-Options: DENY`.

### Changed
- The first-boot setup page links to its source code (AGPL-3.0 section 13); small wording fixes.

## [probe/v7.0.31-r4] - 2026-09-28

### Security
- `proxy.env` (the probe's saved enrollment: proxy name, core host, check-in token and URL) is
  read as data, never sourced as shell. Its values come from Argus over the network, so each is
  checked against the shape it must have (a host, a token, a URL) before it is used or written
  back; a value that doesn't fit is dropped with a note and the last good one kept. Before, a
  crafted core host in a check-in response was executed by the entrypoint as root.
- The enrollment directory and `proxy.env` stay owned by root; only the certificates and the key
  are handed to the zabbix user, which never needs the rest. So the proxy process can't rewrite
  what this entrypoint (and the updater sidecar, which reads the same file) run with.
- The check-in URL must be https. A plain-http URL is refused, with a message, unless
  `ARGUS_ALLOW_INSECURE_CHECKIN=true` is set for a lab; the proxy itself keeps running either way,
  only the check-in (fleet updates, scans) is off.
- The scan and sweep job files (an SNMP community, a controller key) are created readable by their
  owner only.

## [probe/v7.0.31-r3] - 2026-09-28

### Changed
- The proxy starts **5 ICMP pingers** instead of Zabbix's default of 1. A single pinger queues every
  ping check behind it while `fping` waits for slow or silent devices, and a mid-size site already
  kept it about 60% busy. Idle pingers cost a few MB. Set `ZBX_STARTPINGERS` to override.

## [probe/v7.0.31-r2] - 2026-09-22

### Fixed
- The network scanner fills in a host's MAC address from the UniFi controller's record when the
  scan runs across a routed network, so UniFi device classes get it automatically.

## [probe/v7.0.31-r1] - 2026-09-22

### Changed
- Zabbix proxy base 7.0.30 -> 7.0.31.
- The scanner queries the saved UniFi controllers locally from the probe.

## [probe/v7.0.30-r15] - 2026-09-22

### Added
- UniFi controller sweep: the probe runs discovery jobs against a site's controller.

### Fixed
- The sweep uses the gateway's LAN address, not its WAN address.

## [probe/v7.0.30-r14] - 2026-09-21

### Changed
- Richer scan fingerprints: page titles after redirects, the Location header and the SSH banner.

## [probe/v7.0.30-r13] - 2026-09-21

### Added
- Network-discovery scanner; the probe picks up scan jobs from Argus at check-in.

## [probe/v7.0.30-r12] - 2026-09-18

### Added
- Agentless Linux collector (SSH, one login per poll).

## [probe/v7.0.30-r11] - 2026-09-18

### Added
- XCP-NG pool collector.

## [probe/v7.0.30-r10] - 2026-09-16

### Fixed
- The probe pre-creates its TLS directories on start, so a rebuilt Zabbix base image can no longer
  crash-loop it.

## [probe/v7.0.30-r9] - 2026-09-15

### Added
- The probe re-fetches the core host from Argus at startup, so the whole fleet can be re-pointed
  centrally.

## [probe/v7.0.30-r8] - 2026-09-14

### Changed
- Relicensed to AGPL-3.0; SPDX headers on all source files.

## [probe/v7.0.30-r7] - 2026-09-13

### Added
- UPS (NUT) and DNS-resolution external-check collectors baked into the image.

## [probe-vm/v0.3.2] - 2026-09-05

### Changed
- The first-boot page follows the Argus look: logo, light/dark theme, VM identity, and a no-JS
  fallback.

## [probe-vm/v0.3.1] - 2026-09-05

### Added
- The VM patches its OS automatically (security updates) and reports patch status and its OS name
  to Argus.

## [probe-vm/v0.3.0] - 2026-09-02

### Added
- OVA delivery and zero-touch enrollment from a seed CD.
- Static networking from the seed for sites without DHCP.
- A break-glass console user, a keyboard-layout choice and host-key regeneration on first boot.

### Changed
- The VM names itself `argus-probe-<site>` on enrollment.
- cloud-init is removed after first boot; larger default disk.

### Fixed
- The OVA reported the wrong disk capacity.

## [probe-vm/v0.2.0] - 2026-09-02

### Changed
- The VM runs the proxy plus an `argus-updater` sidecar; the proxy itself holds no Docker socket.

## [probe/v7.0.30-r6] - 2026-09-01

### Changed
- The probe is a pure reporter; self-updates are done by the `argus-updater` sidecar.

## [probe/v7.0.30-r5] - 2026-09-01

### Changed
- The probe doesn't advertise self-update when it has no Docker socket.

## [probe/v7.0.30-r4] - 2026-09-01

### Changed
- Uses the shared `argus-updater` image instead of bundled update scripts.

## [probe/v7.0.30-r3] - 2026-09-01

### Changed
- Rebuild with no functional change.

## [probe/v7.0.30-r2] - 2026-09-01

### Changed
- The image is labelled with its new source repository after the repo split.

## [probe-vm/v0.1.3] - 2026-09-01

### Added
- First release of the self-configuring probe golden image (qcow2, VHD), enrolled from the
  Add-probe wizard's cloud-init output.
- A styled first-boot page with live enrollment feedback; a failed enrollment can be corrected and
  retried.

### Fixed
- DHCP works without cloud-init.

## [probe/v7.0.30-r1] - 2026-08-26

### Changed
- Zabbix proxy base 7.0.29 -> 7.0.30.

## [probe/v7.0.29-r7] - 2026-08-19

### Added
- Probe self-updates verify health and roll back on failure.

### Fixed
- The SNMP traps volume is bound, so no anonymous volume is created.

## [probe/v7.0.29-r6] - 2026-08-19

### Changed
- The check-in token is persisted, so its environment variable can be removed after first boot.

## [probe/v7.0.29-r5] - 2026-08-19

### Added
- Version reporting for probes deployed before it existed (check-in token via environment).

## [probe/v7.0.29-r4] - 2026-08-19

### Added
- Self-update recreate helper and reporter trigger.

## [probe/v7.0.29-r3] - 2026-08-19

### Changed
- Text style fixes; no functional change.

## [probe/v7.0.29-r2] - 2026-08-18

### Added
- Self-updater sidecar and a baked-in probe version.

## [probe/v7.0.29] - 2026-08-17

### Added
- First release: the self-enrolling probe image (Zabbix proxy 7.0.29), with an optional core host
  override and clearer enrollment errors.
