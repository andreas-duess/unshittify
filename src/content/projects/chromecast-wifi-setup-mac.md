---
id: 171
title: "Chromecast Wi-Fi setup for Mac"
seoTitle: "Set up a first-generation Chromecast (H2G2-42) on Wi-Fi from a Mac, without the Google Home app"
device: "First-generation Chromecast (2013, model H2G2-42); a Mac with its built-in tools (tested on an Apple silicon MacBook Air)"
category: tv
ai: "claude"
evidence: experimental
aiRole: "From the README and the builder's guide: the macOS scripts were written with Claude for Fernando Jardim, from a method other developers had published. Separate AI agents reviewed the first version of each script for security, and the problems they found were fixed."
caveats: "Connecting was tested on one real Chromecast from one Mac, on 30 December 2026; renaming only against a simulated Chromecast. Other Macs and Chromecast models are untested. It uses a setup interface Google never documented, so it could stop working. The Chromecast must be factory reset and needs a 2.4 GHz network. The scripts cannot prove the setup network is really your Chromecast: a fake ChromecastXXXX network could capture your Wi-Fi password, so join only the name shown on your TV. The scripts are not signed, so macOS asks you to allow them. Google no longer sends this model software or security updates. Not affiliated with Google."
evidenceNote: "Public code, MIT, 3 commits on 30 December 2026, 2 stars. An illustrated guide in English and Portuguese on the builder's site. Earlier scripts for Linux, Windows and Python are credited. Added at the maintainer's request."
repo: "fernandonjardim/chromecast-wifi-setup-mac"
links:
  - { label: "repo", url: "https://github.com/fernandonjardim/chromecast-wifi-setup-mac" }
  - { label: "guide", url: "https://fernandojardim.com/projects/chromecast-wifi-setup-mac" }
  - { label: "Linux and Windows scripts", url: "https://github.com/rbrisita/Chromecast_H2G2-42" }
reviewed: 2027-01-01
submittedBy: unshittify
---

A first-generation Chromecast has to be set up again after a factory reset or a new Wi-Fi password. In December 2026 the builder's Google Home app did not list the 2013 model, even after Google said in September that it had fixed setup for some older devices. Fernando Jardim's two scripts do the setup from a Mac with only the tools macOS includes.

One script reads the Chromecast's name and key over its setup network, lists nearby Wi-Fi networks, and sends the chosen network with its password encrypted by the Chromecast's key. It then finds the Chromecast again on the home network. The second script renames it when Google Home will not.
