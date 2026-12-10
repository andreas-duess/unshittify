---
id: 162
title: "OnAir ESP32"
seoTitle: "OnAir ESP32: a desk cube made into a busy/available light that shows the whole office"
device: "RockBase NM-TV-154, a 1.54\" ESP32 desk cube (ESP32-WROOM-32E, ST7789 240x240, capacitive top pad)"
category: tv
ai: "claude code + antigravity"
evidence: public
aiRole: "From the README: \"Claude Code acted as lead: it wrote the specs and architecture decision records, split each milestone into scoped tasks for implementation agents (Antigravity CLI) working in separate git worktrees, then reviewed and merged their changes.\" The builder set the architecture direction, ran every test on the physical boards and reported the bugs that drove the fixes. The repo ships CLAUDE.md, AGENTS.md and GEMINI.md with the roles and the review rules."
caveats: "Version 1.0.0, released 10 December 2026, tested on two boards only. Behaviour with many devices, a crowded 2.4 GHz band or several access points is untested, and the heap soak ran 30 minutes. No authentication or encryption: anyone on the subnet or in Bluetooth range can fake a device's status, the web panel has no login, and the WiFi password sits in flash unencrypted. Discovery stays on one subnet. No OTA updates; flashing is over USB, and installing the image wipes saved settings. The public repos are release snapshots; development happens in a private repo."
evidenceNote: "Public code and prebuilt firmware image, MIT, 54 host unit tests. Mirrored to GitHub and GitLab, both created 10 December 2026, 0 stars. Hardware results documented in the README."
repo: "sc00b-E/OnAir-ESP32"
links:
  - { label: "repo (GitLab)", url: "https://gitlab.com/sc00b_e/onair-esp32" }
  - { label: "repo (GitHub mirror)", url: "https://github.com/sc00b-E/OnAir-ESP32" }
  - { label: "design and protocol (PRD)", url: "https://gitlab.com/sc00b_e/onair-esp32/-/blob/main/docs/PRD.md" }
reviewed: 2026-12-10
submittedBy: unshittify
---

sc00b_e wanted people sharing an office or a home to see at a glance who is free. OnAir ESP32 replaces the firmware on the NM-TV-154, a small ESP32 cube with a 1.54-inch screen, and turns it into a busy/available light. A tap on the top pad switches your own bar between red and green, and the rest of the screen lists every other cube nearby in its live colour. The cubes find each other over WiFi broadcast and Bluetooth LE, so one without WiFi still sees its neighbours. There is no cloud, account or server: a phone sets each cube up through a hotspot, and a prebuilt image installs from Espressif's web flasher in Chrome or Edge.
