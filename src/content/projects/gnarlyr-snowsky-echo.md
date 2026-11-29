---
id: 161
title: "Gnarlyr"
seoTitle: "Gnarlyr: open replacement firmware for the full-size Snowsky Echo"
device: "Snowsky (FiiO) Echo, full size (F4402E, 4 GB and 8 GB); FiiO firmware 2.0.0 is the documented stock image"
category: audio
ai: "claude code + codex + gemini"
evidence: experimental
aiRole: "From the submission: \"Claude Code, OpenAI Codex, and Google Gemini 4 Neon assisted with research, coding, and testing.\" The firmware credits end with \"Built with Claude Code by Anthropic.\" The repo has an AGENTS.md that tells agents never to write to the player without the owner's approval for that action, and some commits carry a Co-Authored-By trailer for Claude Opus 5.5."
caveats: "A public beta (firmware v1.0.0-beta.4, 28 November 2026). Full-size Echo only; the Echo Mini and Echo Nano are not supported. From the known issues file: \"It comes with no warranty: use it at your own risk.\" Battery runtime, the time-left estimate and much of the newer speed and power work have software and emulator coverage but have not been checked on a player. Installing needs a computer and a USB data cable; back up internal storage and charge the player first. A broken image or a power cut during an install can leave the player unable to start, and the only way back then is the chip's maskrom mode, which needs a patched tool. The install guide covers going back to FiiO's firmware. The desktop Companion's source is private. Not made or supported by FiiO."
evidenceNote: "Public code, firmware GPL-3.0-or-later, about 2,200 commits since 11 November 2026, 10 releases (all pre-releases), 9 stars. Submitted by the builder."
repo: "0xdoublesharp/gnarlyr"
links:
  - { label: "repo", url: "https://github.com/0xdoublesharp/gnarlyr" }
  - { label: "gnarlyr.com", url: "https://gnarlyr.com" }
  - { label: "install and recovery guide", url: "https://gnarlyr.com/install.html" }
  - { label: "known issues", url: "https://github.com/0xdoublesharp/gnarlyr/blob/main/firmware/docs/known-issues.md" }
reviewed: 2026-11-28
submittedBy: unshittify
---

doublesharp liked the full-size Snowsky Echo and wanted to see how good it could get on the hardware it already had. Gnarlyr replaces FiiO's firmware with an open one that adds Cover Flow, one searchable library across internal storage and the microSD card, gapless playback, an editable Up Next queue, two-sided cassette mixtapes, and headphone profiles with a parametric EQ. The builder went through the whole firmware for speed and battery, from audio decoding and screen updates to library scans and power use. Gnarlyr builds on Podium, which ported [EchoPod](/p/echopod-snowsky-echo-mini/) from the Echo Mini to the full-size player, with hardware knowledge from ReChord. A desktop Companion installs the firmware and copies music.
