---
id: 172
title: "Kindle library with folders and Wi-Fi sync"
seoTitle: "An agent-managed Kindle library: book folders from a Mac, synced to a jailbroken Kindle over Wi-Fi without Amazon"
device: "Jailbroken Kindle running KOReader, with an SSH client on the device; a Mac serving an iCloud Drive Books folder with Python 3 and SSH"
category: computer
ai: "coding agent"
evidence: experimental
aiRole: "An agent checks each EPUB, fixes its cover, files it on a shelf and can start a sync over SSH; the write-up gives step-by-step instructions for that agent. The gist does not say who wrote the two scripts."
caveats: "Needs a Kindle that runs shell scripts from its library, which stock Kindle software cannot do: in practice a jailbroken Kindle with KOReader. One-way mirror with automatic deletion: if a shelf is missing or not yet downloaded on the Mac, the next sync deletes those books on the Kindle, including books added only on the Kindle. Back up books and reading data first and start with an empty folder. Moving a book can lose its reading progress: the script removes a different sidecar name from the one KOReader uses by default. The Kindle accepts an unknown host key and unpacks whatever the Mac sends, so use it only on a trusted network. Reading progress and highlights are not backed up. A day old at review, one person's setup, with paths and names replaced by examples."
evidenceNote: "Public gist by Josh Palmer: a detailed write-up and two short scripts (shell on the Kindle, Python on the Mac), posted 1 January 2027 with two revisions. No licence stated and no report from anyone else."
links:
  - { label: "gist", url: "https://gist.github.com/joshp123/c83015a9bfbe3a55a8a149b93cec0810" }
  - { label: "KOReader", url: "https://koreader.rocks/" }
reviewed: 2027-01-01
submittedBy: unshittify
---

The stock Kindle library is one flat list, and Amazon's delivery service decides how books arrive. Josh Palmer keeps his books in ordinary folders in iCloud Drive instead: fiction, classics, philosophy and a few more shelves, with series in numbered subfolders. An agent checks each EPUB, picks the best edition, fixes a cover that would look tiny as a thumbnail and files the book on a shelf.

A Mac mini keeps the folder downloaded. Tapping **Sync Books** in the Kindle library sends the Kindle's list of files to the Mac over SSH, and the Mac returns only the new or changed books, with the same folders, for KOReader's file browser. An agent can start the same sync remotely while the Kindle is awake. For other Kindle projects, see [Kindshare](/p/kindshare/) and [Kindle + Claude Code](/p/kindle-claude-code/).
