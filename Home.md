> **This wiki is generated.** It mirrors `docs/` in the repository and is rebuilt on every push to `main`, so it cannot drift from the site. The canonical documentation is <https://renegade-penguin.github.io/Hammunition/>. Do not edit a page here: the next push replaces it. Corrections go to `docs/` by pull request at <https://github.com/Renegade-Penguin/Hammunition>.

<!--
SPDX-FileCopyrightText: Copyright (C) 2026 Renegade Penguin LLC
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Hacker's Ham Shack

<p align="center">
  <img src="images/logo.png" alt="Hammunition" width="320">
</p>

**Hammunition** turns a Debian-family computer you already have into an
amateur radio, software-defined radio and RF workstation. Parrot OS is the
primary target; Debian 13, Ubuntu, Kali and Raspberry Pi OS are supported
too. It is not a distribution and does not replace your system: it adds to
it, using your distribution's own packages wherever they exist.

These pages are the manual. The standard they are written to: a licensed
ham with moderate Linux experience gets from a fresh install to a working
digital-modes station **without asking anyone a question or reading a forum
thread**. A step that needs knowledge these pages do not give is a bug in
them, and worth [an issue](https://github.com/Renegade-Penguin/Hammunition/issues).

## Start here, in this order

New to Hammunition? Read these four, in order. Each is written so you can
finish it without asking anyone a question.

1. **[Installation](Getting-Started-Installation).** A numbered walkthrough
   from a fresh machine: the engine, the health check, your callsign and grid,
   the dry run and how to read it, the real install, and how to undo it. Every
   command is written out with the output it prints.
2. **[Profiles](Profiles).** All nineteen bundles of software, what
   each installs and leaves out, and a "which profile do I want" table by goal.
3. **[Guides](Guides).** One task each, start to finish: rig control,
   radio audio, FT8, Winlink, APRS, SDR, satellites, offline maps.
4. **[Troubleshooting](Troubleshooting).** By symptom, when something
   does not do what a page said it would.

Also: **[The Hammunition suite](Suite)** (the engine, Tray, Hill, Bunker,
Console and GPS Tether, and how they fit), **[Applications by
activity](Applications)**, **[EMCOMM preparation and field
use](Guides-Emcomm-Field)** and **[what to download before a
deployment](Getting-Started-Before-Deployment)**, and **[load every area
ahead, activate where you
are](Guides-Area-Of-Operations)**.

## Five minutes to a plan

The short form of step 1, for someone who has done this before:

```sh
git clone https://github.com/Renegade-Penguin/Hammunition.git
cd Hammunition
./bootstrap.sh
hammunition install station --dry-run
```

The last line changes nothing. It prints every package, every file and
every system change the install *would* make. Read it, then run it again
without `--dry-run`. [Installation](Getting-Started-Installation) walks the
whole path, and [How much disk you need](Getting-Started-Disk-Space) says
what to have free first: about 5 GB for one or two profiles, about 55 GB for
the whole catalog.

## What do you want to do?

Find your situation, then follow the link. Each guide says what to install,
what to run and what you should see.

| I want to… | Start here | Profile |
|---|---|---|
| Make FT8, JS8 or PSK contacts | [FT8 and the digital modes](Guides-Digital-Modes) | [`digital-modes`](Profiles-Digital-Modes) |
| Let every program control my radio | [Rig control (CAT)](Guides-Rig-Control) | [`station`](Profiles-Station) |
| Get audio between radio and computer right | [Radio audio](Guides-Audio-Routing) | — |
| Send email by radio when the internet is down | [Packet and Winlink](Guides-Packet-Winlink) | [`packet`](Profiles-Packet) |
| Report my position, see who is around | [APRS](Guides-Aprs) | [`packet`](Profiles-Packet) |
| Listen with a cheap SDR dongle | [SDR first steps](Guides-Sdr) | [`sdr`](Profiles-Sdr), [`listening`](Profiles-Listening) |
| Track and hear satellites | [Satellites](Guides-Satellite) | [`satellite`](Profiles-Satellite) |
| Know when a band is open | [Propagation](Guides-Propagation) | [`propagation`](Profiles-Propagation) |
| Navigate with no network at all | [Offline navigation](Guides-Offline-Navigation) | [`navigation`](Profiles-Navigation) |
| Keep the clock right with no network | [Time and position](Guides-Time-And-Gps) | [`station`](Profiles-Station) |
| Switch the GPS, a modem or a service off to save power | [The tray's Controls panel](Guides-Tray-Controls) | [`station`](Profiles-Station) |
| See repeaters, airfields and hospitals on an offline map | [Offline navigation](Guides-Offline-Navigation) | [`navigation`](Profiles-Navigation) |
| Read Wikipedia and the ICS forms with no network | [Offline reference](Guides-Offline-Reference) | [`reference`](Profiles-Reference) |
| Study wireless security | [RF security](Rf-Security) | [`rf-security`](Profiles-Rf-Security) |
| Use an SDR dongle I already own | [SDR first steps](Guides-Sdr), then the device's page, for example [RTL-SDR](Hardware-Rtl-Sdr) | [`sdr`](Profiles-Sdr) |
| Find my radio or adapter and see what Linux needs for it | [Hardware](Hardware) | — |
| Know how big a disk to buy | [How much disk you need](Getting-Started-Disk-Space) | — |
| Run this on Ubuntu, Kali, Mint, a Pi or a desktop other than Plasma | [What works on which desktop](Desktops), then [Getting started](Getting-Started) | — |
| Understand what an install will do to my machine | [Your first profile](Getting-Started-First-Profile): read the plan, then run it | — |
| Fix something that broke | [Troubleshooting](Troubleshooting), by symptom | — |
| Add a program or a device's identifiers to the catalog | [Contributing](Contributing-Manifests) | — |

Every guide says which parts were measured on real hardware and which were
not. Where it has not been measured, it says *unmeasured* rather than
guessing.

## How it treats your machine

- **It shows you first.** `--dry-run` prints the complete plan: packages,
  builds, files, groups, udev rules, repositories. It is not an
  approximation.
- **It installs other people's software, verified.** Distribution packages
  through apt. Anything else is pinned to a version and checked against a
  checksum before it runs; nothing unverified is installed, and nothing is
  ever piped into a shell.
- **It records what it did.** `hammunition status` shows every transaction,
  and `hammunition uninstall` reverses them.
- **It never guesses your callsign.** Files that need your callsign or grid
  are written from values you set once, and skipped, by name, until you do.
- **Transmit-capable security tooling needs your consent,** typed, and
  `--yes` cannot give it for you.

## The software is theirs

Hammunition writes none of the radio software it installs. [The projects we
install](Projects) links every one of them to its home, and
[Credits](Credits) names the projects whose years of curation this
catalog stands on. When a program misbehaves, its page in the [package
reference](Packages) says where to get real help with it.

## Where things are

- **[Installation](Getting-Started-Installation)** — the whole path from a
  fresh machine, with every command and what it prints.
- **[Profiles](Profiles)** — the bundles, what each installs and
  what it leaves for you to set up, and which one you want.
- **[Guides](Guides)** — one task each, start to finish.
- **[Troubleshooting](Troubleshooting)** — by symptom.
- **[Getting started](Getting-Started)** — the short pages: size
  your disk, the first profile, the first decode.
- **[Packages](Packages)** — every program, what it does, what it
  needs, its known problems.
- **[Hardware](Hardware)** — radios, SDRs, GPS and the rest: what
  Linux needs to talk to each.
- **[What works on which desktop](Desktops)** — the tray and the menus on
  Plasma, Xfce, LXQt, GNOME and the rest.
- **[Reference](Reference-Cli)** — the command line and the measurements
  everything here rests on.
- **[Contributing](Contributing-Manifests)** — add a program, send a
  device's identifiers.
