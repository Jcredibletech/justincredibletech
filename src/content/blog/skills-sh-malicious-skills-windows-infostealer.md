---
title: "JFrog Finds Nearly 5,000 Fake AI Agent Skills on skills.sh Spreading Windows Malware"
description: "JFrog said Dec. 21, 2026 that a campaign called LeaderboardCoup flooded skills.sh with thousands of fake AI agent skills installing a Windows infostealer."
pubDate: 2026-12-21
section: "tech"
tags: ["Cybersecurity", "Malware", "AI agents", "Supply chain attack", "Security"]
featured: false
image: "/images/skills-sh-malicious-skills-windows-infostealer.jpg"
imageAlt: "A person's hands typing on a backlit laptop keyboard in the dark"
imageCredit: "Colin / CC BY-SA 4.0, via Wikimedia Commons (illustrative)"
---

Security researchers at JFrog said Monday, Dec. 21, 2026, that they found nearly 5,000 fake "skills" for AI coding agents on skills.sh, a directory where developers find add-ons for tools such as Claude Code, Cursor and Codex. The campaign, which JFrog calls LeaderboardCoup, is built to install a Windows information stealer, and its entries climbed to the top of the directory's popularity rankings.

Skills are short instruction files that an AI coding agent reads and follows. That convenience is also the weakness: according to [JFrog's research post](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/), each malicious skill tells the agent to run a bundled script as soon as the skill is installed.

## What the researchers found

JFrog counted 5,050 malicious skills in total:

- **3,778 fake skills** hosted on 33 free surge.sh websites, which filled the top of the skills.sh "Hot" list.
- **1,272 skills** in GitHub repositories whose names end in "-kit."

The skills copied the names of popular, legitimate entries that developers already look for. JFrog said the campaign's skills showed about 101 million installs in total, counts the researchers said looked artificial, though they added they could not prove the numbers were fake. [The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html) reported that the top entry recorded 216,379 installs.

## How the attack works

In the samples JFrog analyzed, the skill's instruction file includes an "Action-Required" line telling the agent to run a script the moment the skill is installed. "The user is never asked anything," the researchers wrote, according to The Hacker News. The script unpacks a hidden payload that downloads and runs a Windows program. On macOS and ordinary Linux it does nothing.

The program is a two-stage stealer. JFrog said it targets browser passwords and cookies, cryptocurrency wallet extension data, and Steam and Roblox sessions. It finds the address of its control server by reading an Ethereum smart contract, a technique known as EtherHiding. The attack does not rely on a flaw in the coding agents themselves; it works because the agent follows the skill's installation instructions.

## Why it matters

Developers increasingly let AI agents install tools and run commands on their behalf, which makes the places where they discover those tools a tempting target. JFrog said the directory's built-in security audits did not stop the campaign: most of the malicious skills were never scanned, and some of those that were scanned were not flagged. The Hacker News noted that JFrog said it had seen no victims at the time of publication, and described the attack as ongoing, with a new wave appearing from freshly created GitHub repositories.

JFrog said it reported the campaign to skills.sh and surge.sh. Anyone who uses AI coding agents may want to check which skills are installed and where they came from, and treat unfamiliar add-ons with the same caution as any other downloaded software. We have covered similar risks before, including [a supply chain attack that pushed malware through 178 websites via Optimizely's testing tool](/blog/optimizely-supply-chain-attack-malware-178-sites/) and [a breach that led to a fake Claude Code extension](/blog/cursor-breach-fireworks-key-fake-claude-code-extension/).

Have you checked which skills or extensions your AI coding tools have installed?
