---
title: "NASA, Energy Dept. and Patent Office Hit by AI-Driven Hacks, Reuters Reports"
description: "Hackers using AI tools exploited Microsoft's NemesIIS web server flaw to reach about 80 U.S. government agencies, including NASA, Reuters reported Dec. 14, 2026."
pubDate: 2026-12-14
section: "tech"
tags: ["Microsoft", "Cybersecurity", "NASA", "Ransomware", "Data breach"]
featured: false
image: "/images/ai-hacking-wave-nasa-energy-patent-office-iis-flaw.jpg"
imageAlt: "Rows of black server racks in a brightly lit data center with a white raised floor"
imageCredit: "Carl Lender / CC BY 2.0, via Wikimedia Commons (illustrative; not a government facility)"
---

A wave of hacks powered by AI tools has hit **NASA, the Department of Energy and the U.S. Patent and Trademark Office**, along with nearly 80 other federal, state and local government bodies, [Reuters reported](https://www.yahoo.com/news/us/articles/exclusive-us-space-energy-patent-110625895.html) on Monday, Dec. 14, 2026. The attackers got in through **NemesIIS**, a critical flaw in Microsoft's widely used web server software that Microsoft patched on Dec. 8.

## What happened

NemesIIS (CVE-2026-142748) lets an attacker run their own code on a server running ASP.NET on Microsoft's IIS web server, with no password needed. [Microsoft says](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) it fixed the bug in its Dec. 8 updates, patched a second, separate IIS flaw on Dec. 10, and has seen attackers using **ARTEX**, an "agentic offensive framework" that chains scanning, break-ins and follow-up steps into fast automated workflows.

British security firm [Infrawatch](https://infrawatch.com/blog/artex-us-government-servers-nemesiis) says one Chinese-speaking actor used ARTEX to plant web-shell backdoors on **81 U.S. government servers in under 13 hours** on Dec. 9-10, getting full system control on 31 of them. The hackers left their own records exposed online, which is how researchers, and then Reuters, could see the victim list.

According to the data Reuters reviewed, victims also included the **National Park Service, Oak Ridge National Laboratory, the Nevada National Security Site**, federal courts, Mississippi's health department and New Mexico's environment department. Reuters said it could not immediately tell how serious the intrusions were. Its key findings:

- The **Patent Office** said it detected a "deliberate intrusion" on Thursday, with "very limited" impact and no evidence that sensitive data was compromised.
- The **Energy Department** said its teams were "actively assessing the reported activity" and had secured its systems.
- **NASA** said it generally doesn't comment on such reports; the hackers' data indicated they took credentials and mailbox files there.

## Why it matters

The flaw is being used far beyond government. Security firm Huntress counted at least **3,395 compromised servers at about 3,066 organizations** as of Dec. 12, though new compromises were down about 98% from the peak, [Help Net Security reported](https://www.helpnetsecurity.com/2026/12/14/nemesiis-attacks-escalate-to-ransomware/). [Sophos](https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware) has tied it to at least two different ransomware operations, and notes that Windows Server 2012 R2, which is past end of life, gets no fix.

"AI is enabling attackers to operate up to 100 times faster than before," SOCRadar CEO Huzeyfe Onal told Reuters. Hudson Rock co-founder Alon Gal asked, "How many other attackers were doing exactly the same thing without leaving their infrastructure exposed?"

## What admins should do

Microsoft's guidance: install both updates, **reboot** (restarting IIS isn't enough), check internet-facing servers for web shells, and replace ASP.NET machine keys if a compromise is suspected, because patching alone does not remove access an attacker already has.

Last week we covered [a test showing decoy games can slow AI hacking agents](/blog/ai-hacking-agents-distracted-by-tetris-tracebit/) and [Sunday's Azure storage outage](/blog/azure-outage-37-regions-storage-failure/). More on [JustinCredible Tech](/tech/).

**Sources:** [Reuters via Yahoo News](https://www.yahoo.com/news/us/articles/exclusive-us-space-energy-patent-110625895.html), [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/), [Infrawatch](https://infrawatch.com/blog/artex-us-government-servers-nemesiis), [Help Net Security](https://www.helpnetsecurity.com/2026/12/14/nemesiis-attacks-escalate-to-ransomware/), [Sophos](https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware)

**If AI tools let hackers move this fast, can patching ever keep up? Tell me on X.**
