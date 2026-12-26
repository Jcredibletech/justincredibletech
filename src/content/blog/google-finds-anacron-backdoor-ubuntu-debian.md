---
title: "Google Finds Year-Old Backdoor in Linux Tool Anacron on Ubuntu 26.10 and Debian"
description: "Google found a backdoor hidden in Anacron since December 2025 that could give local attackers root access on Ubuntu 26.10 and Debian testing; fixes are out."
pubDate: 2026-12-26
section: "tech"
tags: ["Google", "Linux", "Ubuntu", "Debian", "Cybersecurity", "Security"]
featured: false
image: "/images/google-finds-anacron-backdoor-ubuntu-debian.jpg"
imageAlt: "The default Ubuntu 26.10 desktop with a purple wallpaper, a left-side dock of app icons and a top bar"
imageCredit: "Canonical Limited / GPL, via Wikimedia Commons (illustrative: the default Ubuntu 26.10 desktop)"
---

Google security researchers have found a backdoor that was quietly added about a year ago to Anacron, a Linux utility that runs scheduled tasks. The hidden code could let someone who already has limited access to a computer gain full root control. It reached Ubuntu 26.10 and Debian's testing and unstable branches, and fixed packages are now available.

## What happened

Google researcher Charlie Schaezlein described the backdoor, tracked as CVE-2026-159651, in a report posted to the OpenWall mailing list on Thursday, Dec. 24, 2026, [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/) reported. Google found it during an audit of Debian packages.

The malicious code arrived in Anacron version 2.3-46 on Dec. 18, 2025, in a change that claimed to add hash checks for Anacron files. According to BleepingComputer, the change was tied to a bug report filed by the same person who wrote it. The backdoor was spread across several parts of Anacron's source code.

## How the backdoor works

The hidden code looks for a file in the /tmp folder with a specific name pattern and a size of exactly 4 KB. It then reads a hash hidden inside an error message and compares it with the file's own hash. If they match, it runs the file's contents as root through Anacron's email notification feature, [gHacks](https://www.ghacks.net/2026/12/26/anacron-backdoor-ubuntu-debian-google/) reported.

Google has not recovered the original payload but suspects it was a stager, a small program that loads more code. Because an attacker needs local access to plant the file, and the matching payload may be known only to the backdoor's author, the risk to ordinary users is limited. Ubuntu still rates the flaw high priority, with a CVSS score of 7.0, gHacks reported.

## Who is affected

The backdoor is in Anacron versions 2.3-46 through 2.3-53. Those versions reached Ubuntu 26.10, Kali Linux, and Debian's testing, unstable and experimental branches, BleepingComputer reported. Debian 13 "Trixie," the current stable release, ships an older version and is not affected. Ubuntu 26.04 LTS and older long-term releases are also not affected, according to Ubuntu's CVE page cited by gHacks.

Google told the Debian security team on Dec. 23, and Debian removed the backdoor the next day in version 2.3-53.1. Ubuntu released a fix on Dec. 25 in anacron 2.3-50ubuntu1.1, and Kali imported the patched package the same day.

## What users can do

Users of affected systems can run `apt policy anacron` to see the installed version, then `sudo apt update` and `sudo apt upgrade` to install the fix, gHacks advised. It is still unclear whether anyone used the backdoor in real attacks.

Supply-chain attacks on open-source software are a recurring concern. We recently covered [nearly 5,000 fake AI agent skills on skills.sh spreading Windows malware](/blog/skills-sh-malicious-skills-windows-infostealer/) and a [fake Claude Code extension tied to a Cursor breach](/blog/cursor-breach-fireworks-key-fake-claude-code-extension/). More tech coverage is on our [tech page](/tech/).

Do you check which packages on your computer come from outside contributors, or do you rely on your distribution's security team to catch problems like this?
