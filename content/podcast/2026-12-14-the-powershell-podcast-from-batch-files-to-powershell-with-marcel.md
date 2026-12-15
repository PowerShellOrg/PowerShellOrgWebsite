---
title: The PowerShell Podcast From Batch Files to PowerShell with Marcel
author: Andrew Pla
authors:
  - Andrew Pla
date: "2026-12-14T15:00:00+00:00"
podcast_url: "https://mcdn.podbean.com/mf/web/55esmbh5qxup5afs/The_PowerShell_Podcast_episode_259_Marcel8e3rl.mp3"
episode: 259
youtube: 9R3g_8wY9Ts
guid: powershellpodcast.podbean.com/bb731389-8cf0-3485-bc2e-86c7f8e7d32b
aliases:
  - /2026/12/the-powershell-podcast-from-batch-files-to-powershell-with-marcel/
---

Andrew sits down with Marcel, a longtime friend of the show and a fixture in the PDQ Discord, for a conversation about what AI has done for people who dabble in PowerShell. Marcel is a sysadmin supporting small and mid-sized businesses, and he came to PowerShell through the PowerShell Scanner in PDQ Inventory after years of batch files and an earlier life writing PHP, HTML, CSS, and JavaScript. Today he uses Claude to turn a couple of prompts into scripts that would have taken him hours, including one that hooks into the logged-in user session from a process running as SYSTEM.

Along the way, Marcel and Andrew dig into why knowing programming fundamentals still matters when AI is writing the code, how to read generated scripts line by line before you trust them, and the very real danger of leaving tokens and API keys in public GitHub repos. They also cover the recent change to how Windows validates signed PowerShell scripts (save as UTF-8 with BOM, folks), a handy trick for lowering the CPU priority of powershell.exe so heavy scanners don’t slow down your users, and the surprisingly practical side of vibe coding Python for PDFs, from cleaning watermarks off motherboard schematics to stripping a toner-hogging banner off an ISP invoice.

Key Takeaways:

- AI is a fantastic starting point, but you still need the fundamentals (variables, loops, functions) so you can read the code, understand what it does, and spot anything that deletes data before you run it.
- Be careful with tokens and API keys. They count as passwords, and scraped GitHub repos are a common source of stolen credentials, so keep sensitive scripts in a local repo.
- If you sign your scripts, save them as UTF-8 with BOM. Microsoft’s recent hardening change can cause signature validation to fail on scripts with encoding problems.

Guest Bio:

Marcel, known around the community as Selfman, is a sysadmin who takes care of computers and support for small and mid-sized business clients. He started in PowerShell with the PDQ Inventory PowerShell Scanner, and has a background in PHP, HTML, CSS, and JavaScript. He is a regular in the PDQ Discord, where he jumps in to build PowerShell scanners and scripts for anyone who needs one and shares them with the whole community.

Resource Links:

The PowerShell Podcast hub: [https://pdq.com/the-powershell-podcast](https://pdq.com/the-powershell-podcast)
BurntToast PowerShell module: [https://github.com/Windos/BurntToast](https://github.com/Windos/BurntToast)
Microsoft guidance on encoding for signed PowerShell scripts (includes the Repair-SignedPowerShellUtf8.ps1 sample script): [https://support.microsoft.com/help/5135999](https://support.microsoft.com/help/5135999)
The PowerShell Scanner has arrived in PDQ Connect: [https://www.pdq.com/blog/the-powershell-scanner-has-arrived-in-pdq-connect/](https://www.pdq.com/blog/the-powershell-scanner-has-arrived-in-pdq-connect/)
PDQ Connect PowerShell Scanner docs: [https://connect.pdq.com/hc/en-us/articles/49040216754203](https://connect.pdq.com/hc/en-us/articles/49040216754203)
Community PowerShell Scanners repo for PDQ Inventory: [https://github.com/pdqcom/PowerShell-Scanners](https://github.com/pdqcom/PowerShell-Scanners)
PowerShell Conference Europe: [https://psconf.eu](https://psconf.eu)
