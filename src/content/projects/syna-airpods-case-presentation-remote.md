---
id: 163
title: "Sýna"
seoTitle: "Sýna: a closed AirPods case made into a presentation remote and air mouse for the Mac"
device: "AirPods Pro 3 and AirPods 4 with ANC in their closed charging case, on an Apple Silicon Mac"
category: audio
ai: "none documented"
evidence: experimental
aiRole: "No AI use documented in the README or the commit history."
caveats: "Tested by one person on one Mac, with one pair of AirPods Pro 3, one pair of AirPods 4 with ANC and one pair of AirPods Pro 1; AirPods Pro 2 and plain AirPods 4 are recognised but untested. macOS only, no download: you build it with Xcode, and the app is not notarised. Sessions end about 30 minutes after the lid closes (the authors trace it to a timer in the earbud firmware); open and close the lid to continue. It reads motion over an undocumented AirPods channel and sets the cursor size with a private macOS call, so any macOS or AirPods firmware update can break it. On Pro 2 and Pro 3, ending a session uses up the diagnostic data stored on the case, and some connection settings stay changed. Audio and the microphone are moved off the AirPods during a session. Force quit, sleep, lost Bluetooth and calls mid-session are untested."
evidenceNote: "Public code, MIT (the icon, images and sounds are excluded), with offline self-tests and a tap replay check. Created 14 December 2026 by Thomas Larsen of Heyra, 7 stars, no release. Built on AirPointer by Andy Gao (MIT, about 470 stars)."
repo: "Heyra-Global/Syna"
links:
  - { label: "repo", url: "https://github.com/Heyra-Global/Syna" }
  - { label: "AirPointer (the project it builds on)", url: "https://github.com/musubipapi/airpointer" }
reviewed: 2026-12-14
submittedBy: unshittify
---

The motion sensors in AirPods keep working with the earbuds shut in their case, and Apple offers no way to use them there. Sýna, by Thomas Larsen at Heyra, reads that motion on a Mac and makes the closed case a presentation remote: aim it to move the cursor or a red laser dot, tap the front for the next slide and the back for the previous one, and twist it to scroll. In Keynote and PowerPoint, taps change slides; elsewhere they click, and three taps pick up a window to drag. A clicker mode lets you set what each tap and twist does, including black or white screen and start or end slideshow. It builds on Andy Gao's AirPointer, which first turned the closed case into a pointer, and adds the slide controls, the laser dot and training for back taps.
