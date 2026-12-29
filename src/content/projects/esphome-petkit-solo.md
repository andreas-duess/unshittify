---
id: 168
title: "ESPHome firmware for PETKIT Fresh Element Solo"
seoTitle: "ESPHome firmware for the PETKIT Fresh Element Solo: a local pet feeder with no PETKIT app or cloud"
device: "PETKIT Fresh Element Solo pet feeder, main board D4.2_1_MAIN_PCBA_V1.0 (ESP32, 4 or 8 MB flash); firmware 0.4.1 on ESPHome 2026.12.3"
category: home
ai: "claude"
evidence: experimental
aiRole: "From the submission: Claude wrote most of the firmware, the simulator tests and the docs, and ran builds and over-the-air installs. The builder did the hardware work, food tests and decisions; GitHub Copilot reviewed the version sent to ESPHome. 25 of the 26 commits carry a Co-Authored-By trailer for Claude."
caveats: "The first install needs the feeder opened, a 3.3 V USB-serial adapter and soldered or held wires; opening it may void the warranty, and a full backup of the original flash is the only way back. Tested on one board revision, on the builder's two feeders. Not tested on real hardware: clearing a real jam (simulated only), battery power, a meal waiting for a covered outlet, and days of use without Home Assistant. It drives a motor that feeds an animal, so a fault can mean no food or too much: supervise it first. The feeder sees its outlet, not the bowl, so it cannot tell if the animal ate, and grams are an estimate until you weigh some portions. Phone alerts need Home Assistant. The web page is plain HTTP for your own network, and network updates have no password unless you add one. Without network time, meals do not run until the clock is set."
evidenceNote: "Public code, MIT, 26 commits from 8 November to 29 December 2026, releases v0.1.0 to v0.4.1, 0 stars. Test table, simulator tests and a flashing guide with photos in the repo. Builds on credited community reverse engineering. Submitted by the builder."
repo: "Oinq/esphome-petkit-solo"
links:
  - { label: "repo", url: "https://github.com/Oinq/esphome-petkit-solo" }
  - { label: "release v0.4.1", url: "https://github.com/Oinq/esphome-petkit-solo/releases/tag/v0.4.1" }
  - { label: "flashing guide", url: "https://github.com/Oinq/esphome-petkit-solo/blob/main/docs/flashing-guide.md" }
reviewed: 2026-12-29
submittedBy: unshittify
---

The PETKIT Fresh Element Solo feeder works through the PETKIT app, an account and the company's cloud. Oinq wanted their two feeders to run locally, so they replaced the stock firmware with ESPHome firmware that runs on the ESP32 already in the feeder, with no extra board. For PETKIT litter boxes, fountains and other feeders, [PetKit Local](/p/petkit-local/) replaces the cloud instead of the firmware.

Four meals are stored on the feeder and keep running when Home Assistant is down. A web page on the feeder feeds, changes meals and sets the time zone; Home Assistant and a Bluetooth proxy are optional. The motor stops on the rotation sensor, a timeout or high current, and backs up to try to clear a jam. Every feed reports a result such as ok, no food detected or outlet blocked. It also reports supply voltage and motor current, which is how the builder traced restarts to a weak power adapter.
