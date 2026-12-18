---
id: 164
title: "Limits"
seoTitle: "Limits: a $27 CrowPanel e-paper board made into a desk gauge for Claude and Codex usage"
device: "Elecrow CrowPanel ESP32 4.2\" E-Paper HMI (400x300, ESP32-S3), V1.2 tested, driven from a Mac over Bluetooth LE"
category: tv
ai: "coding agents"
evidence: experimental
aiRole: "Built with Gas City, an agent orchestration tool: the repo tracks its build gates and review scripts in .gc/, the tasks as beads, and the agents' implementation summaries, review reports and repair reviews under plans/. AGENTS.md sets out how the \"mayor\" agent merges each reviewed item. The builder approved the dial designs. Which models ran the agents is not stated."
caveats: "Early development, no release: you build the Mac app from source with Xcode 16, ad-hoc signed, macOS 14 or later. The CrowPanel needs OpenDisplay firmware with presets that live in the builder's fork, not upstream; flashing is a terminal job for now (back up the factory firmware first; the USB chip drops data above 115200 baud). Only the V1.2 board (UC8276C panel) is tested; the V1.0 preset has never been on a panel, and the Seeed 4.26\" kit is untested. Run it from a charger or a battery, not the Mac's USB port, which restarts it into setup mode. Battery life is unmeasured. Arm's-length legibility, sleep and wake, and pairing without a terminal are still to check. No support for OpenDisplay's encrypted or claimed mode. Claude numbers come from Claude Code's status line, which Limits replaces with its own hook (passing yours through); two off-by-default options either spend a little Claude quota or read Claude Code's sign-in token from the Keychain."
evidenceNote: "Public code, Apache-2.0, with unit and golden-vector tests. Created 9 December 2026 by Dan Grigsby, 4 stars, no release. Ports its usage collection from touchbar-layers by Genesius001 (MIT). OpenDisplay firmware is GPL-3.0."
repo: "dcgrigsby/limits"
links:
  - { label: "repo", url: "https://github.com/dcgrigsby/limits" }
  - { label: "CrowPanel flashing and setup", url: "https://github.com/dcgrigsby/limits/blob/master/docs/devices.md" }
  - { label: "OpenDisplay fork with the CrowPanel presets", url: "https://github.com/dcgrigsby/Firmware_Unified/tree/feat/crowpanel-42-presets" }
  - { label: "touchbar-layers (where the usage code comes from)", url: "https://github.com/Genesius001/touchbar-layers" }
reviewed: 2026-12-18
submittedBy: unshittify
---

Elecrow sells the CrowPanel 4.2-inch e-paper board for about $27. Dan Grigsby flashes it with OpenDisplay, open firmware for e-paper displays, adding the board and panel presets it lacked, and turns it into a desk gauge for AI subscription limits. A menu-bar app on the Mac reads how much of each Claude and Codex usage window is left, from Claude Code's status line and the Codex app-server, draws the screen and pushes the picture over Bluetooth. Each window gets a fuel-gauge dial with the percent left and the time to its reset; a dial turns into a "stale" pill when the Mac sleeps or a check fails. Nothing goes to a server, and the e-paper keeps the last screen with the power off.
