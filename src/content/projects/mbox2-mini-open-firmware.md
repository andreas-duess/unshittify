---
id: 169
title: "Mbox 2 Mini open firmware"
seoTitle: "Mbox 2 Mini open firmware: the Digidesign/Avid interface as a standard USB audio device on Windows 11, macOS and Linux"
device: "Digidesign/Avid Mbox 2 Mini USB audio interface (TI TUSB3200A); installers for Windows 11 and Linux x86_64"
category: audio
ai: "none documented"
evidence: public
aiRole: "No AI use documented in the README, the commits or the repo files."
caveats: "Mbox 2 Mini only: the full-size Mbox 2 and the Mbox 2 Pro are different hardware. The USB installer replaces Avid's firmware and cannot back it up; a backup, and any way back to Avid's firmware, needs the wired install (opening the case and soldering two wires to a 0.65 mm pitch chip, with a Raspberry Pi or an I2C adapter). Losing power during the 20-second write also means the wired install. Recording is 16-bit (playback 24-bit), and input and output share one sample rate. The installers are not code-signed. The Linux installer was tested against a simulated Mbox, not a real one. macOS works from a user report, with no installer for it. Not affiliated with Avid."
evidenceNote: "Public code, GPL-3.0, 26 commits from 17 October to 31 December 2026, releases v1.0.0 to v1.1.0, 5 stars. Six closed issues, including other owners flashing it from a Linux laptop and running it on macOS 15. Firmware written from TI's documentation, with its own USB ID from pid.codes. Submitted by a user, not the builder."
repo: "ItsMeATaco/mbox2-mini-open-firmware"
links:
  - { label: "repo", url: "https://github.com/ItsMeATaco/mbox2-mini-open-firmware" }
  - { label: "release v1.1.0", url: "https://github.com/ItsMeATaco/mbox2-mini-open-firmware/releases/tag/v1.1.0" }
  - { label: "macOS report", url: "https://github.com/ItsMeATaco/mbox2-mini-open-firmware/issues/5" }
reviewed: 2027-01-01
submittedBy: unshittify
---

Avid's last Mbox 2 driver is from 2010. On Windows 11 it loads only with Memory Integrity turned off, and the builder reports blue screens and sound that drops out. ItsMeATaco wrote new firmware for the interface's TI USB audio chip that makes the Mbox 2 Mini a standard USB audio device. Windows 11, Linux and macOS then use their own drivers, with nothing added to the kernel.

The first install runs over the Mbox's own USB cable in about a minute. A tray app for Windows and Linux shows meters, loudness and dropouts and installs firmware updates. A user-mode ASIO driver serves Windows DAWs such as Ableton Live and Reaper, with a measured round trip of 13.5 ms.
