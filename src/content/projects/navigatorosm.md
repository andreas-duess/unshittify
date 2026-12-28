---
id: 167
title: "NavigatorOSM"
seoTitle: "NavigatorOSM: old iPads on iOS 9.3.5 made into in-car navigators with OpenStreetMap"
device: "iPad Mini 1 and iPad 2, 3 and 4 on iOS 9.3.5 (32-bit armv7), jailbroken; optional Android phone for GPS on Wi-Fi-only iPads"
category: computer
ai: "coding agents (agent files)"
evidence: experimental
aiRole: "Not described in the README or the commits. The repo holds an .opencode folder with agent and CI files for the OpenCode coding agent."
caveats: "Needs a jailbroken iPad (kok3shi9 or Phoenix on iOS 9.3.5): install is through the builder's Cydia repo, or over USB with AppSync Unified. Wi-Fi-only iPads have no GPS and need a phone sharing its position over a hotspot, through the companion Android app. Maps and routes come from online services (OpenStreetMap tiles, Esri, Apple satellite imagery, OSRM and Valhalla), so it needs a data connection while driving. Fuel prices are Italian (MIMIT); the interface is English and Italian. Speed limits are estimated from road type, not read from signs. No commits since 11 October 2026."
evidenceNote: "Public code, MIT, 56 commits from 15 September to 11 October 2026, release v1.3.18, 11 stars. Screenshots from an iPad Mini 1 in the README. Submitted by the builder."
repo: "vibe-maribit/NavigatorOSM"
links:
  - { label: "repo", url: "https://github.com/vibe-maribit/NavigatorOSM" }
  - { label: "releases", url: "https://github.com/vibe-maribit/NavigatorOSM/releases" }
  - { label: "install and jailbreak guide", url: "https://github.com/vibe-maribit/NavigatorOSM/blob/main/docs/02_INSTALLATION_AND_JAILBREAK_GUIDE.md" }
  - { label: "in-car manual", url: "https://github.com/vibe-maribit/NavigatorOSM/blob/main/docs/03_IN_CAR_USER_MANUAL.md" }
reviewed: 2026-12-28
submittedBy: unshittify
---

The first iPad Mini and the iPad 2, 3 and 4 stop at iOS 9.3.5, and Google Maps, Waze and Apple Maps no longer run on it. NavigatorOSM is a native Objective-C app that turns one into a navigator for the car, in under 25 MB of memory. It draws OpenStreetMap by day, a dark map at night and satellite photos on request, with a 3D cockpit view and 3D buildings.

Routes come from OSRM, with alternatives side by side, options to avoid tolls and motorways, and a new route when you leave the planned one. Voice guidance speaks each turn once at set distances. A shelf finds fuel, parking and food nearby, and a trip cost adds up fuel and tolls. For iPads without GPS, a companion Android app sends the phone's position over its hotspot.
