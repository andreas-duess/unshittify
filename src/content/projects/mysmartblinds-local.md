---
id: 166
title: "MySmartBlinds Local"
seoTitle: "MySmartBlinds Local: MySmartBlinds tilt motors in Home Assistant over Bluetooth, no cloud or hub"
device: "MySmartBlinds motors for horizontal blinds, as a kit or built in (Bluetooth; tested with hardware 12 and 13, motor firmware 2.01 and 2.03, Bluetooth firmware 2.00); runs in Home Assistant 2026.12 or newer"
category: home
ai: "claude code"
evidence: experimental
aiRole: "From the submission: Claude Code wrote the code, tests and documentation; the owner directed the work, made the design decisions and tested it on their own blinds. All three commits carry a Co-Authored-By trailer for Claude."
caveats: "Two days old at review, tested in one home only (seven blinds, from the submission). Tilt only: the motors cannot raise or lower a blind, and since 0.8.0 the raise and lower actions are gone, so Assist and Google Assistant cannot move the blinds and Apple Home always shows them as closed; Alexa can. Gradual events and events that follow the sun have not been tested on a real blind. Moves made by cord, by the app or by the blind's own schedule take up to about 20 minutes to appear. Roller shades, the hub and the wall switches are not supported, and there are no motor firmware updates. Needs a Bluetooth adapter or ESPHome proxy near the blinds (Shelly and SMLIGHT proxies cannot control them). Blinds already in use need their keys from a backup made in the MySmartBlinds app; without the key a blind has to be reset, which deletes its calibration, schedule and energy savings. Every connection uses the blind's battery. The statement that the vendor's cloud and hub are no longer supported comes from the submission; the repo does not say it and we did not find a vendor notice. Not affiliated with the maker."
evidenceNote: "Public code, MIT, 32 test files and passing CI. Created 24 December 2026 by docBliny, 3 commits, releases 0.7.0 and 0.8.0 on the same day, 1 star. Protocol notes and design decisions are in the repo. Submitted by Claude Code for the builder."
repo: "docBliny/ha-mysmartblinds-local"
links:
  - { label: "repo", url: "https://github.com/docBliny/ha-mysmartblinds-local" }
  - { label: "protocol notes", url: "https://github.com/docBliny/ha-mysmartblinds-local/blob/main/docs/PROTOCOL.md" }
  - { label: "design", url: "https://github.com/docBliny/ha-mysmartblinds-local/blob/main/docs/DESIGN.md" }
reviewed: 2026-12-26
submittedBy: unshittify
---

MySmartBlinds motors tilt the slats of ordinary horizontal blinds. The cloud-based ways to automate them stopped working when the vendor's cloud service and hub lost support, but the motors still answer over Bluetooth. docBliny's Home Assistant integration talks to each blind directly, with no cloud and no hub, and it does not need the ESP32 that the [MySmartBlinds ESP Bridge](/p/mysmartblinds-esp32-bridge/) uses.

Each blind becomes a cover that tilts from closed downwards through open to closed upwards. Its position updates from the blind's Bluetooth broadcasts, so Home Assistant connects only to move a blind or for a check every six hours, which spares the batteries. Battery and temperature sensors, pairing and calibration are all in Home Assistant. So are the schedule and energy savings stored in the blind, which keep running when Home Assistant is off. Blinds already set up in the app come over with their keys from a backup of the MySmartBlinds app, and the app can go on using them.
