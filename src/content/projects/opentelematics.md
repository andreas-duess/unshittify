---
id: 165
title: "OpenTelematics"
seoTitle: "OpenTelematics: self-hosted, read-only telemetry for Tesla and Volvo EVs"
device: "Tesla cars through the Tesla Fleet API, Volvo cars through Volvo's Connected Vehicle and Energy APIs (opened under the EU Data Act); runs on Cloudflare Workers' free tier or a Raspberry Pi / Docker"
category: vehicle
ai: "claude (commits)"
evidence: experimental
aiRole: "Nearly every commit is co-authored by Claude Opus 5.5. The status log says the work packages were carried out largely by AI agents, and the security review was done by AI agents too (one pass credited to Gemini); the repo labels both as such and says neither is an independent audit. The builder, an e-mobility professional in Germany, merges the work through pull requests with CI."
caveats: "Two days old at review, no release. You register your own Tesla Fleet API app, and Tesla charges per call against a monthly credit; the built-in budget cap and sleep-aware polling are there to keep that bill and battery drain down. Optional Supercharger receipt sync needs Tesla's charging-commands scope: the app only reads with it, but the token could send charging commands. Volvo's API gives battery, charging, doors and tyres, no GPS. The Smartcar adapter for about 40 more brands and address lookup are written but not connected. Whoever creates the first account owns the install, so set a setup token or finish setup before putting it online."
evidenceNote: "Public code, AGPL-3.0, with unit, conformance and API tests and passing CI. Created 20 December 2026 by Mohammad Ghaffari Hosseini, 1 star, no release. Live browser demo with simulated cars."
repo: "moghaffari/opentelematics"
links:
  - { label: "repo", url: "https://github.com/moghaffari/opentelematics" }
  - { label: "live demo", url: "https://moghaffari.github.io/opentelematics/" }
  - { label: "Cloudflare setup", url: "https://github.com/moghaffari/opentelematics/blob/main/docs/CLOUDFLARE_DEPLOY.md" }
  - { label: "adding a car brand", url: "https://github.com/moghaffari/opentelematics/blob/main/docs/PROVIDER_GUIDE.md" }
  - { label: "AI security review", url: "https://github.com/moghaffari/opentelematics/blob/main/docs/SECURITY_REVIEW.md" }
reviewed: 2026-12-21
submittedBy: unshittify
---

An electric car already knows every drive, every charge and how its battery is ageing; the maker's app shows a slice of that and keeps the history. OpenTelematics pulls the data from the official Tesla and Volvo APIs into a server you run yourself, for free on Cloudflare's free tier or on a Raspberry Pi. It only reads: it never wakes a sleeping car or sends a command, and it stops polling a parked car so the battery doesn't drain.

What it keeps goes into a drive logbook with route maps on OpenStreetMap, charge curves, battery health and overnight drain, and charging costs per place and tariff. Drives and charges can be tagged business or private, with receipts attached, and the energy cost of business trips comes out as a CSV or printable tax report. Alerts go to a webhook or ntfy, and everything exports as GPX, CSV or a full backup. Work on a read-only endpoint that lets an AI assistant answer questions about the stored data started on 21 December.
