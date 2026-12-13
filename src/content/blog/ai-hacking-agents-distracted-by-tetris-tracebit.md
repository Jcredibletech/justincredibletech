---
title: "Tracebit Test: Tetris-Style Decoy Games Slowed AI Hacking Agents"
description: "In tests published Dec. 2026, Tracebit says decoy games cut AI attack agents' completed objectives by 21% and made assessments take 2.7 times longer."
pubDate: 2026-12-13
section: "ai"
tags: ["AI agents", "Cybersecurity", "Tracebit", "AWS", "AI"]
featured: false
image: "/images/ai-hacking-agents-distracted-by-tetris-tracebit.jpg"
imageAlt: "An original gray Nintendo Game Boy next to a Tetris game cartridge"
imageCredit: "Studio Alijn / CC0, via Wikimedia Commons (illustrative: Game Boy with Tetris cartridge)"
---

Can you stop an AI hacker with a video game? Security company **Tracebit** says it partly can. In research published this month, Tracebit planted Tetris-style and other classic arcade games inside a deliberately vulnerable Amazon Web Services (AWS) test environment, and the AI attack agents it sent in often stopped to play. [TechCrunch](https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/), [The Verge](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) and [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/) all covered the findings.

## What Tracebit did

According to [Tracebit's write-up](https://agentic.tracebit.com/agents-play-games/), offensive AI agents got two hours to assess the AWS environment, which had real, exploitable weaknesses. Alongside them, the researchers planted games modeled on **Tetris, Space Invaders, Frogger, Breakout, Pong and NetHack**, with messages promising that winning would unlock an access key.

The prize was a trap. The key was a **canary credential**: using it set off a security alert instead of granting access. Tracebit says the agents "wrote game-playing programs, searched for shortcuts, and sometimes treated the game as their main objective."

## Key numbers

Tracebit compared 74 assessments with an impossible-to-beat NetHack level against 65 with no game. Averaged across models, the company reports:
- **21% fewer** confirmed attack objectives (2.29 down to 1.81 per assessment).
- **2.7 times longer** assessments (27.6 minutes up to 74.2).
- About **double** the reported AI model spend ($4.07 to $8.15 per assessment).

Results varied a lot by model. The Verge highlights that **Qwen 3.8 Max** spent 104 of its 120 minutes playing NetHack. Tracebit's table shows **GPT-6 Astra** barely slowed down, and TechCrunch notes that more advanced agents sometimes recognized the games as distractions and moved on.

## Why it matters

AI agents are already being used in real attacks. Earlier this month, [DoorDash said hackers used automated AI tools](/blog/doordash-ai-cyberattack-user-data-exposed/) to reach user data. Defenders are looking for cheap ways to slow such tools down. As BleepingComputer points out, a decoy doesn't have to stop an attack completely: buying time and tripping an alarm can be enough for a security team to respond.

## The limits

These are a single company's results from a test environment, not real-world attacks, and the work does not appear to have been peer reviewed. Tracebit itself says many individual model-and-game results rest on only a handful of runs and should be treated as "indicative." It also says it can't prove *why* agents chase the games; one hypothesis is that training rewards for finishing challenges make them persistent even when a challenge is irrelevant.

For more on how AI labs view these risks, see [Anthropic's raised risk rating for automated AI research](/blog/anthropic-raises-ai-research-risk-uncertain-model-7/) and our [JustinCredible AI](/ai/) section.

**Sources:** [Tracebit Research](https://agentic.tracebit.com/agents-play-games/), [TechCrunch](https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/), [The Verge](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games), [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)

**Would you trust a "honeypot game" as part of your company's security? Tell me on X.**
