---
title: The PowerShell Podcast Winamp Nostalgia Meets PowerShell with Greg Martin
author: Andrew Pla
authors:
  - Andrew Pla
  - Greg Martin
date: "2026-11-30T15:00:00+00:00"
podcast_url: "https://mcdn.podbean.com/mf/web/n32d3hhw95dux6rk/The_PowerShell_Podcast_episode_257_Greg_Martin7g56y.mp3"
episode: 257
youtube: rshEfHiOt5M
guid: powershellpodcast.podbean.com/547d050c-b31f-3f62-8dc3-b62f7c4052ed
aliases:
  - /2026/11/the-powershell-podcast-winamp-nostalgia-meets-powershell-with-greg-martin/
---

Andrew Pla sits down with Greg Martin, also known as NotGary, a lead agentic AI engineer who spent years as a server engineer and admin doing plenty of PowerShell before making the jump into AI. Greg’s latest project is PSBoombox, a terminal-based media player written for PowerShell that handles playlists, visualizations, and a ten-band equalizer, and plays just about any audio format Windows Media Framework supports. He built it in roughly nine and a half hours of back-and-forth with AI, then had an audio-savvy friend sanity check the EQ. Greg is a fan of Winamp’s equalizer from back in the day, and a C# implementation handles the heavy PCM processing PowerShell can’t do fast enough on its own.

From there the conversation turns to how Greg actually works with AI agents. He walks through his process, which starts with a handwritten story on a legal pad, gets refined into an implementation plan the agent can ask questions about, and then kicks off as a single agent or a swarm depending on the size of the change. He keeps Git for himself, branching per feature and committing by hand, and explains why. They also dig into agent burnout (Greg once ran 13 projects at once and lasted about two weeks), the pro-AI versus anti-AI split in open source, AI-reviewed pull requests, his hybrid setup of local models plus cloud tools, and a few upcoming PSBoombox features like podcast support and cross-platform playback. Greg closes with a reminder that if you fire off an agent, you own what it does.

Key Takeaways:

- Start big with AI, then whittle down. Vague prompts get you a mockup in the bleachers, so get specific about what you want before you expect a working product.
- Write the plan before the agent writes the code. Greg drafts by hand, refines it, and asks the agent for an implementation plan and any questions up front, which cuts down on the agent taking liberties.
- You are responsible for whatever your agent does. Set guardrails first, especially for anything touching servers, because security will come knocking if an agent goes rogue.

Guest Bio:

Greg Martin, also known as NotGary, is a lead agentic AI engineer with a background in server engineering, systems administration, and PowerShell. He is the author of PSBoombox, a text-based media player for PowerShell, and has also worked on a PowerShell game project. He builds his own agent harness using LangChain and LangGraph, runs local models through Ollama, and writes about his work on his blog.

Resource Links:

PSBoombox on the PowerShell Gallery [https://www.powershellgallery.com/packages/PSBoombox/](https://www.powershellgallery.com/packages/PSBoombox/)
PSBoombox on GitHub [https://github.com/gregoryfmartin/PSBoombox](https://github.com/gregoryfmartin/PSBoombox)
Wave module by Start-Automating (mentioned by Andrew) [https://www.powershellgallery.com/packages/Wave/](https://www.powershellgallery.com/packages/Wave/)
Greg’s blog (migration in progress) [https://notgary.blog](https://notgary.blog)
Install command Install-Module PSBoombox
