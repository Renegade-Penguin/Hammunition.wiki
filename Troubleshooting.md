<!--
SPDX-FileCopyrightText: Copyright (C) 2026 Renegade Penguin LLC
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Troubleshooting

Organised by **symptom**, because that is how trouble presents — you do not
know which component is at fault yet, that is the whole problem. Find what you
are seeing; the fix names the component.

Every entry under *Installing* and *Running* was observed on a real machine
(the VM verification campaigns or field use), not imagined. The *Audio*
entries point into the audio-routing guide, which says for each one whether
it was measured on the bench or is documented behaviour not yet reproduced
here. Where a fix is distribution-specific it says so.

## Installing

- **[An install stops because the disk is full, or the plan quotes more than
  you have](Getting-Started-Disk-Space)** — what each profile, the
  build cache and each data layer cost, and what you can delete to get space
  back (`~/.cache/hammunition/build`, `sudo apt clean`).
- **[The dry run seems to hang, or an install sits silent](Troubleshooting-Install-Failures#slow-plan)** —
  the plan is checking publishers over the network; on a terminal it says
  what it is waiting on, and `HAMMUNITION_PROGRESS=1` makes it say so when
  stderr is not one.
- **[An install stops at a sudo password prompt for hours](Guides-Offline-Navigation#the-install-waits-at-a-sudo-password-prompt)** —
  the ticket expired during a long conversion; the engine now keeps it alive.
- **[A source build fails to fetch — HTTP 404](Troubleshooting-Install-Failures#dead-url)** —
  a pinned upstream URL moved. Report it; run the URL sweep.
- **[A git build stops in a text editor](Troubleshooting-Install-Failures#git-editor)** — your
  own `tag.gpgsign` setting; fixed in the engine from v0.20.0.
- **[apt refuses with "held broken packages" on Parrot](Troubleshooting-Install-Failures#parrot-backports)** —
  the backports-vs-base development-library skew. Install the -dev packages
  from backports.
- **[`python3 -m venv` fails with ensurepip](Troubleshooting-Install-Failures#venv)** — a
  Debian netinst without `python3-venv`.
- **[A vendor .deb is refused for a file collision](Troubleshooting-Install-Failures#deb-conflict)** —
  `wsjtx-improved` versus the distribution's `wsjtx-data`, by design.
- **[A package is "refused by name" for a backend/repo](Troubleshooting-Install-Failures#refused)** —
  not a failure; the engine will not shim an unsupported combination.
- **[`--offline` or `mirror enrol` says "no Bunker enrolled"](Troubleshooting-Install-Failures#not-enrolled)** —
  `station set --mirror` alone does not enrol trust; run `mirror enrol URL`.
- **[a Bunker catalogue is an "unsupported version"](Troubleshooting-Install-Failures#unsupported-version)** —
  the engine does not read that version yet; update it.
- **["no enrolled signature verified"](Troubleshooting-Install-Failures#bad-signature)** —
  every enrolled key failed to verify the exact catalogue bytes; re-enrol
  with the Bunker's current fingerprint.
- **["station mirror differs from enrolled mirror"](Troubleshooting-Install-Failures#url-changed)** —
  the mirror URL changed since you enrolled; enrol the new one.
- **["mirror serial cannot be lowered"](Troubleshooting-Install-Failures#rollback)** —
  rollback is refused by default; `mirror accept-older` only after a
  deliberate restore.
- **[a catalogue is older than 30 days](Troubleshooting-Install-Failures#stale)** —
  not a refusal, a warning that the Bunker has not synced recently.
- **[an entry is missing from a group Bunker](Troubleshooting-Install-Failures#sharing-filter)** —
  the sharing filter, not access control; ask the Bunker's operator about
  its `share` tag.
- **["RSA … is weak"](Troubleshooting-Install-Failures#weak-rsa)** —
  the key still verifies; replace it with Ed25519, ECDSA or RSA 3072+ when
  convenient.
- **["no enrolled hardware key signed this catalogue"](Troubleshooting-Install-Failures#hardware-only)** —
  the hardware-only policy is on and no enrolled signer qualifies.
- **[`doctor` says a token is denied or unreachable](Troubleshooting-Install-Failures#token-access-denied)** —
  run `doctor` as yourself, without `sudo`, first.
- **[apt, pip or npm refuses under `--offline`](Troubleshooting-Install-Failures#offline-apt-pip-npm)** —
  phase 1 covers data and pinned payloads only; apt and pip offline support
  is phase 2.
- **[a mirrored git build refuses over a moved tag or submodule pin](Troubleshooting-Install-Failures#moved-tag)** —
  the Bunker's bundle is correct; the manifest's pin or the upstream tag
  needs attention.

## Running

- **[Where is the log of what just happened?](Troubleshooting-Running#run-logs)** —
  every install, hardware or maps run leaves one; `hammunition logs --last`.

- **[A GUI comes up blank or without decorations](Troubleshooting-Running#wayland)** —
  Wayland; switch the session to X11. The classic is WSJT-X on a Pi.
- **[Permission denied on a serial device](Troubleshooting-Running#dialout)** — you were
  added to `dialout` at install, but group membership needs a fresh login.
- **[A venv-installed program is "not found"](Troubleshooting-Running#local-bin)** —
  `~/.local/bin` reaches PATH on next login; open a new shell.
- **[`rnstatus` says "Could not get RNS status"](Troubleshooting-Running#reticulum-no-instance)** —
  it could not read the shared instance it attached to; look at who owns the
  `@rns/` socket and at `~/.reticulum/logfile`.
- **[Another Reticulum program owns the shared instance](Troubleshooting-Running#reticulum-another-instance)** —
  `hammunition-rnsd` attached to it instead of starting its own; stop one of
  the two.
- **[Two laptops running Reticulum do not see each other](Troubleshooting-Running#reticulum-autointerface)** —
  no peers on the AutoInterface: the service, link-local IPv6, UDP 29716 and
  42671, or a network that isolates its devices.
- **[`rnodeconf` cannot open the RNode's port](Troubleshooting-Running#rnodeconf-port)** —
  `dialout`, a parked device, or another program holding it.
- **["Address family not supported by protocol" from a packet program](Troubleshooting-Running#ax25)** —
  Linux 7.1 removed kernel AX.25; the userspace path still works.
- **[A CH340 serial device vanishes the moment it is plugged in](Troubleshooting-Running#brltty)** —
  `brltty` claimed it as a braille display. Ubuntu 24.04 and Mint, behind one
  kind of hub; measured per target.
- **[The FT8 waterfall is silent](Getting-Started-First-Contact#when-the-waterfall-is-silent)** —
  audio routing, covered in first contact.
- **[FT8 decodes nothing on a busy band](Troubleshooting-Running#clock)** —
  the clock is more than a second out. `timedatectl`; with no network, a GPS
  keeps it, by a route that depends on the time daemon.
- **[GPS dead after the laptop slept](Troubleshooting-Running#gps-after-suspend)** —
  the receiver is not re-enumerated on resume and gpsd keeps a quiet tty.
  `hammunition hardware apply` installs the resume step; park and wake by hand
  if it is still dead.
- **[A tray switch does nothing, or a group says "update hammunition-tray"](Guides-Tray-Controls#when-it-does-not-work)** —
  no polkit agent in the session, or an older helper than the panel.
- **[No position in QMapShack or the browser map](Guides-Offline-Navigation#11-your-position-in-qmapshack-the-gps-tether)** —
  the GPS tether is not running (it starts at your next login after install),
  or gpsd has no fix.
- **[The browser map has no Route control](Guides-Offline-Navigation#the-map-has-no-route-control-or-says-the-router-stopped)** —
  GraphHopper's graph is not installed, or the router stopped.
- **[A program cannot reach the radio, or the radio behaves erratically](Guides-Rig-Control#when-it-does-not-work)** —
  two programs have the serial port open. One owns it; the rest ask it.
- **[Everyone is heard, nobody hears you](Guides-Audio-Routing#transmit-the-alc-trap)** —
  transmit audio level. No ALC action.
- **[`rtl_test` says the dongle is busy](Guides-Sdr#if-rtl_test-says-the-device-is-busy)** —
  the kernel's TV driver claimed it first.
- **[Direwolf or ardopcf: device busy](Guides-Packet-Winlink#1-direwolf-the-modem)** —
  PipeWire has the sound card; set its profile to Off.

## Audio and digital modes

Symptom first; each links to the entry in
[Radio audio](Guides-Audio-Routing#8-when-it-goes-wrong) or the
[digital-modes guide](Guides-Digital-Modes).

- **[The waterfall is flat or black](Guides-Audio-Routing#no-waterfall)** —
  the program is recording from the wrong source. `wpctl status` shows which.
- **[The waterfall is solid colour and decodes nothing](Guides-Audio-Routing#clipping)** —
  the input is clipping; lower the radio's USB output level.
- **[Tune keys the radio but shows no power](Guides-Audio-Routing#no-power)** —
  wrong output device, or the radio's data-mode audio source is the mic jack.
- **[The radio's sound card is not in the program's list](Guides-Audio-Routing#radio-missing)** —
  `cat /proc/asound/cards` says whether the kernel sees it at all.
- **[Desktop sounds go out over the air, or the radio keys by itself](Guides-Audio-Routing#notifications-on-air)** —
  the radio became the default output.
- **[SSTV pictures slant](Guides-Audio-Routing#sstv-slant)** — sound
  card clock error; calibrate once per card.
- **[It worked until I opened a second program](Guides-Audio-Routing#two-programs)** —
  one ham program per radio per session.
- **[All sound stopped after installing something](Guides-Audio-Routing#pulseaudio-removed)** —
  a package pulled in `pulseaudio`, which removes `pipewire-alsa`. The
  planned removal was measured on the bench, where Hammunition refused it
  (issue #61).
- **[WSJT-X's Test CAT fails](Guides-Digital-Modes#test-with-rigctl-before-you-blame-a-program)** —
  test the radio with `rigctl` first; then look for a second program holding
  the serial port.

## When nothing here fits

Each program's own known problems and real support channel are on its page
under [`docs/packages/`](Packages) — the `known_problems` and
`upstream_support` fields, straight from the manifest. That is where a problem
specific to one program, rather than to installing or launching it, belongs.
