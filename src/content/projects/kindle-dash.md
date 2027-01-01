---
id: 173
title: "kindle-dash"
seoTitle: "kindle-dash: a jailbroken Kindle Scribe as an e-ink home dashboard with Home Assistant lights, calendar, weather and a morning paper"
device: "Kindle Scribe, jailbroken; a Mac mini running the Python server, with Home Assistant and optionally LM Studio"
category: home
ai: "hermes agent (runtime)"
evidence: experimental
aiRole: "No AI use documented for writing the code. At run time a Hermes agent writes the stories for the three-page morning paper, and a local model in LM Studio picks and summarises tweets for the Feed screen; prices, layout and checks are ordinary code."
caveats: "Needs a jailbroken Kindle Scribe: the install writes to the read-only system partition and registers a web app in the Kindle's app database (a backup of it is kept). Built for one household in London: Tube status, Europe/London time and a portfolio read from the builder's own ledger tool. The Feed and the paper read X through a logged-in browser on the Mac, which may break when X changes its site. The SSH tunnel key, its authorized_keys entry and the Mac's SSH config are set up by hand. The device passcode has to be off, or timed wake-ups stop at the lock screen. Only the weather screen is shown in the repo."
evidenceNote: "Public code, GPL-3.0, 14 commits from 23 November 2026 to 1 January 2027, 2 stars, no releases. Lint, type checks and tests in the repo; an install script fills in placeholders. One screenshot."
repo: "nelsongallardo/kindle-dash"
links:
  - { label: "repo", url: "https://github.com/nelsongallardo/kindle-dash" }
  - { label: "morning paper agent", url: "https://github.com/nelsongallardo/kindle-dash/blob/main/hermes/morning-paper.md" }
reviewed: 2027-01-01
submittedBy: unshittify
---

nelsongallardo turned a jailbroken Kindle Scribe into a wall dashboard served from a Mac mini. A web app opens full screen at boot and rotates through Today (weather, rain warning, Tube disruptions and the day's events), a calendar from Google Calendar iCal links, a 5-day forecast and a feed of tweets. A Home screen has one tile per Home Assistant light, plus All on, All off and Good night.

Before 10:00 a three-page morning paper leads the rotation, with news, markets and Tube lines. To save battery the Kindle sleeps at midnight, wakes at 7:00, and suspends while Home Assistant says nobody is home. Secrets stay on the Mac; the Kindle only loads pages. [Tesserae](/p/tesserae/) covers e-ink dashboards on other panels.
