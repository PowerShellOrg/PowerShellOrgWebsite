---
title: The PowerShell Podcast Life After Microsoft with Sean Wheeler
author: Andrew Pla
authors:
  - Andrew Pla
  - Sean Wheeler
date: "2026-12-28T15:00:00+00:00"
podcast_url: "https://mcdn.podbean.com/mf/web/argugu9hiai6npss/The_PowerShell_Podcast_episode_261_Sean_Wheelerbnvng.mp3"
episode: 261
youtube: PXg7DpMl-Ts
guid: powershellpodcast.podbean.com/2381fdbc-54cf-3bb6-b9e9-635a26628fb3
aliases:
  - /2026/12/the-powershell-podcast-life-after-microsoft-with-sean-wheeler/
---

Sean Wheeler is back on the PowerShell Podcast, and this time he’s sharing some big news. After almost ten years as the lead documentarian for PowerShell at Microsoft, Sean was part of the layoffs and has landed at his alma mater, the University of North Texas, where he now manages the IT service desk for the university libraries. He’s nine days in, loving it, and already putting PowerShell to work, including a quick Microsoft Graph report that answered a library room booking question in two days instead of two months.

Sean also plans to stay very active in the PowerShell community. He’s working toward becoming a community maintainer of the PowerShell docs repository, continuing to blog and speak, and teaming up with Jason Helmick on guidance and tooling to help people move off Windows PowerShell 5.1.

From there the conversation digs into PowerShell 7 and what’s coming. PowerShell 7 is headed into Windows, delivered as an MSIX package, and that has people talking. Sean explains why LTS and STS releases matter here, why PowerShell 7.7 (STS) is where the engine changes need to happen while 7.6 (LTS) stays rock solid, and how to start finding and testing your scripts now. They also cover where Windows PowerShell is headed, how people are discovering PowerShell through AI, and what Sean took away from Spice World, including a keynote from Dr. Kate Darling and the State of IT session. Sean closes with some advice for staying sane in a nonstop AI news cycle.

Key Takeaways:

- PowerShell 7 is coming to Windows as an MSIX package, so now is the time to inventory your scripts, find the ones buried in scheduled tasks and startup scripts, and test them. The Invoke-WebRequest and Invoke-RestMethod cmdlets are the biggest behavior changes to watch for.
- If you want stability, stick with PowerShell 7.6 (LTS). PowerShell 7.7 (STS) is where the breaking engine changes, like relocating PSHome for MSIX, can happen, so treat it as the experimental one. The ZIP package is still there if you need to script your own install or repackage it as an MSI.
- Whether you learn from forums or from AI, don’t just copy and paste. Think like a developer, break the problem into small steps, and understand the code you run. AI works best as an assistant, not a replacement.

Guest Bio:

Sean Wheeler spent almost ten years as the lead documentarian for PowerShell at Microsoft, writing and maintaining the official PowerShell documentation and championing community contributions to the docs. He is now managing the IT service desk for the University of North Texas Libraries, his alma mater, where he supports staff desktops and student lab computers across multiple library locations. Sean is a longtime PowerShell educator, blogger, community leader, and conference speaker.

Resource Links:

Sean’s blog [https://sdwheeler.github.io/seanonit](https://sdwheeler.github.io/seanonit)
Sean on GitHub [https://github.com/sdwheeler](https://github.com/sdwheeler)
The official PowerShell docs repository [https://github.com/MicrosoftDocs/PowerShell-Docs](https://github.com/MicrosoftDocs/PowerShell-Docs)
Get started contributing to PowerShell documentation [https://learn.microsoft.com/powershell/scripting/community/contributing/get-started-writing](https://learn.microsoft.com/powershell/scripting/community/contributing/get-started-writing)
Differences between Windows PowerShell 5.1 and PowerShell 7.x [https://learn.microsoft.com/en-us/powershell/scripting/whats-new/breaking-changes-ps6](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/breaking-changes-ps6)
Migrating from Windows PowerShell 5.1 to PowerShell 7
ttps://learn.microsoft.com/powershell/scripting/install/migrating-from-windows-powershell-51-to-powershell-7
PowerShell support lifecycle (LTS and STS) [https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle)
Announcing PowerShell 7.6 (LTS) [https://devblogs.microsoft.com/powershell/announcing-powershell-7-6/](https://devblogs.microsoft.com/powershell/announcing-powershell-7-6/)
Announcing PowerShell 7.7 GA [https://devblogs.microsoft.com/powershell/announcing-powershell-7-7/](https://devblogs.microsoft.com/powershell/announcing-powershell-7-7/)
PowerShell 7 is coming to Windows [https://devblogs.microsoft.com/powershell/powershell-7-coming-to-windows/](https://devblogs.microsoft.com/powershell/powershell-7-coming-to-windows/)
PowerShell MSI deprecation and the move to MSIX [https://devblogs.microsoft.com/powershell/powershell-msi-deprecation/](https://devblogs.microsoft.com/powershell/powershell-msi-deprecation/)
Installing PowerShell on Windows (MSI, MSIX, ZIP, and winget options) [https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows)
PSScriptAnalyzer [https://github.com/PowerShell/PSScriptAnalyzer](https://github.com/PowerShell/PSScriptAnalyzer)
PowerShell Universal [https://devolutions.net/landing/powershell-universal/](https://devolutions.net/landing/powershell-universal/)
SpiceWorld [https://www.spiceworks.com/spiceworld/](https://www.spiceworks.com/spiceworld/)
The New Breed by Dr. Kate Darling [https://katedarling.org/](https://katedarling.org/)
