---
id: 174
title: "Onkyo TX-NR545 equalizer unlock"
seoTitle: "Onkyo TX-NR545: unlock the hidden 15-band graphic equalizer with a one-bit patch to the official firmware"
device: "Onkyo TX-NR545 AV receiver (2015), destination code xx, official firmware v111; the Integra DTR-20.7 has the same hidden menu (untested)"
category: audio
ai: "claude code"
evidence: report
aiRole: "From the README and the submission: the firmware analysis and the Python tooling were worked out with Claude Code; the builder, who calls themselves an enthusiast rather than a reverse engineer, supplied the receiver, ran the steps and confirmed the result. All four commits carry a Co-Authored-By trailer for Claude."
caveats: "Confirmed on one receiver, destination code xx only: the DC and DF codes use a different byte and the tool needs adjusting for them. Flashing modified firmware voids the warranty and can brick the receiver; the documented recovery is re-flashing the official firmware, which the network module can do because it erases the main processor first, but power loss during an update remains a risk. You supply Onkyo's official v111 file yourself; the tool checks its hash and produces a build with a known hash. The equalizer is not calibrated for this model. Other model-gated features such as THX and DTS:X cannot usefully be unlocked. Not affiliated with Onkyo."
evidenceNote: "Public code, Unlicense, 4 commits on 2 January 2027, 0 stars. Python tool with no dependencies, a simulator of the menu logic, a research write-up, SHA-256 checksums for input and output, and a photo of the unlocked menu. No firmware redistributed. Submitted by the builder."
repo: "mercato-zz9/onkyo-txnr545-eq-unlock"
links:
  - { label: "repo", url: "https://github.com/mercato-zz9/onkyo-txnr545-eq-unlock" }
  - { label: "research notes", url: "https://github.com/mercato-zz9/onkyo-txnr545-eq-unlock/blob/main/RESEARCH.md" }
reviewed: 2027-01-02
submittedBy: unshittify
---

The Onkyo TX-NR545 has a manual graphic equalizer in its firmware, but the menu is hidden on this model. The pricier TX-NR646 and TX-NR747, on the same firmware base, show it. The difference is a single bit in a per-model feature table in the main processor's firmware.

mercato-zz9's tool clears that bit in a copy of Onkyo's official firmware, recalculates the checksums and raises the version number so the receiver accepts it from a USB stick. After the update, Setup, Speaker, Equalizer appears: 15 bands from 25 Hz to 16 kHz for each speaker, with three presets.
