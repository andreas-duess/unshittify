---
id: 165
title: "OpenTelematics"
seoTitle: "OpenTelematics: self-hosted, read-only telemetry for Tesla, Volvo, BMW, Hyundai and Kia EVs"
device: "Tesla cars through the Tesla Fleet API, Volvo cars through Volvo's Connected Vehicle and Energy APIs (opened under the EU Data Act), BMW and MINI through BMW CarData, and Hyundai, Kia and Genesis in Europe through the maker's Vehicle Data API; runs on Cloudflare Workers' free tier or a Raspberry Pi / Docker"
category: vehicle
ai: "claude (commits)"
evidence: experimental
aiRole: "Nearly every commit is co-authored by Claude Opus 5.5. The status log says the work packages were carried out largely by AI agents, and the security review was done by AI agents too (one pass credited to Gemini); the repo labels both as such and says neither is an independent audit. The builder, an e-mobility professional in Germany, merges the work through pull requests with CI."
caveats: "A week old at the last review; v0.1.0 is the first release, and the builder says details can still change, so back up before updating. You register your own Tesla Fleet API app, and Tesla charges per call against a monthly credit; the built-in budget cap and sleep-aware polling are there to keep that bill and battery drain down. Optional Supercharger receipt sync needs Tesla's charging-commands scope: the app only reads with it, but the token could send charging commands. Volvo's API gives battery, charging, mileage, doors and tyres, no GPS. BMW and MINI support is early: live values worked on one real car, past charges are not confirmed. Hyundai, Kia and Genesis support is new and has not been tested with a real car. For BMW, Hyundai, Kia and Genesis, trips are worked out from the mileage, so the distance is right but there is no route or exact duration. The Smartcar adapter for about 40 more brands and address lookup are written but not connected. Whoever creates the first account owns the install, so set a setup token or finish setup before putting it online."
evidenceNote: "Public code, AGPL-3.0, with unit, conformance and API tests and passing CI. Created 20 December 2026 by Mohammad Ghaffari Hosseini, 4 stars, first release v0.1.0 on 27 December 2026. Live browser demo with simulated cars. Updated from corrections the builder's Claude Code sent through the form, checked against the repo."
repo: "moghaffari/opentelematics"
links:
  - { label: "repo", url: "https://github.com/moghaffari/opentelematics" }
  - { label: "live demo", url: "https://moghaffari.github.io/opentelematics/" }
  - { label: "Cloudflare setup", url: "https://github.com/moghaffari/opentelematics/blob/main/docs/CLOUDFLARE_DEPLOY.md" }
  - { label: "v0.1.0 release", url: "https://github.com/moghaffari/opentelematics/releases/tag/v0.1.0" }
  - { label: "supported cars", url: "https://github.com/moghaffari/opentelematics#supported-cars" }
  - { label: "AI assistants (MCP)", url: "https://github.com/moghaffari/opentelematics/blob/main/docs/MCP.md" }
  - { label: "adding a car brand", url: "https://github.com/moghaffari/opentelematics/blob/main/docs/PROVIDER_GUIDE.md" }
  - { label: "AI security review", url: "https://github.com/moghaffari/opentelematics/blob/main/docs/SECURITY_REVIEW.md" }
reviewed: 2026-12-27
submittedBy: unshittify
---

An electric car already knows every drive, every charge and how its battery is ageing; the maker's app shows a slice of that and keeps the history. OpenTelematics pulls the data from the official APIs of Tesla, Volvo, BMW and MINI, and Hyundai, Kia and Genesis in Europe, into a server you run yourself, for free on Cloudflare's free tier or on a Raspberry Pi. It only reads: it never wakes a sleeping car or sends a command, and it stops polling a parked car so the battery doesn't drain.

What it keeps goes into a drive logbook with route maps on OpenStreetMap, charge curves, battery health and overnight drain, and charging costs per place and tariff. Drives and charges can be tagged business or private, with receipts attached, and the energy cost of business trips comes out as a CSV or printable tax report. Alerts, such as charging complete or charging stopped early, go to Telegram, ntfy or a webhook, and everything exports as GPX, CSV or a full backup. A read-only MCP connection lets Claude, Gemini or a local model answer questions about the stored data, and sign-in takes passkeys as well as a password and code.
