---
id: 170
title: "DenshaDeGo Controller"
seoTitle: "DenshaDeGo: a Windows library for Taito's PS2 Densha de GO! Shinkansen USB train controller"
device: "Taito Densha de GO! Shinkansen controller for the PlayStation 2 (USB, 0AE4:0005); Windows with a libusb-compatible driver"
category: computer
ai: "none documented"
evidence: public
aiRole: "The builder says no AI was used."
caveats: "A library for developers: you build it from source, or run the example console app from the release. Windows only, and the controller first needs a libusb or WinUSB driver set up, for example with Zadig. It does not yet appear as a game controller (XInput) to games, which the builder lists as a plan. One commit from February 2024 and a release in November 2024; no activity since."
evidenceNote: "Public code, LGPL, one commit and release 1.0.0, 0 stars. Based on Tralsys's dgoCtrlUSB mod and an older Japanese driver that is no longer available; both credited. Submitted by the builder."
repo: "Adorkable/DenshaDeGo"
links:
  - { label: "repo", url: "https://github.com/Adorkable/DenshaDeGo" }
  - { label: "release 1.0.0", url: "https://github.com/Adorkable/DenshaDeGo/releases" }
  - { label: "Tralsys dgoCtrlUSB", url: "https://github.com/Tralsys/TR.BIDSsvMOD.dgoCtrlUSB" }
reviewed: 2027-01-01
submittedBy: unshittify
---

Taito made the Densha de GO! Shinkansen controller for the PlayStation 2, and it connects over USB rather than the PS2 controller port. No computer driver was ever made for it, and a fan-made Japanese driver has disappeared. Ian G's C# library, built on LibUsbDotNet, lets a Windows program use it for train simulators, as a music controller or anything else.

It reads the brake and power handles, the foot pedal, the direction switch and the buttons, and writes to the controller's rumble, speed display, ATC display and segment bars. An example console app shows the calls, and the definitions can be carried to other languages.
