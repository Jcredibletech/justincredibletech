---
title: "Microsoft Tests Rust-Rewritten Xbox PC App With Up to 70% Less RAM"
description: "Microsoft rolled out a Rust-based Xbox PC app preview to Insiders in December 2026, claiming sub-two-second startup times and sharply lower memory use."
pubDate: 2026-12-20
section: "tech"
tags: ["Microsoft", "Xbox", "Rust", "PC Gaming", "Windows"]
featured: false
image: "/images/microsoft-tests-rust-xbox-pc-app-faster-less-memory.jpg"
imageAlt: "An Xbox console and controller shown as an illustration of Microsoft's gaming ecosystem"
imageCredit: "Evan-Amos / Public domain, via Wikimedia Commons (illustrative)"
---

Microsoft is testing a rebuilt version of its Xbox PC app written in the Rust programming language, promising dramatically faster startup times and far lower memory usage on Windows desktops and handheld gaming PCs.

Available now to eligible Xbox Insiders through [Xbox Labs](https://labs.xbox.com/xbox-pc-app/) — a testing group set up by Xbox CEO Asha Sharma — the new preview follows an earlier November redesign that already aimed to trim down the app. According to [The Verge](https://www.theverge.com/games/1056093/xbox-is-testing-a-new-pc-app-that-boots-in-under-two-seconds), a small internal team rewrote the client in Rust, cutting initial load times by up to 60 percent so the app boots in under two seconds and reducing memory consumption by up to 70 percent compared with the November build.

Independent testing suggests the real-world gains may be even larger on handheld Windows hardware. In a hands-on test on an Asus ROG Xbox Ally, [Ars Technica](https://arstechnica.com/gadgets/2026/12/hands-on-with-microsofts-faster-lighter-rust-based-xbox-pc-app/) measured startup times dropping by nearly 80 percent compared with the older baseline client, alongside a sharp reduction in idle RAM usage.

### Why it matters

For years, PC gamers have complained that game launchers and store apps — including Microsoft's own Xbox app — feel sluggish and consume hundreds of megabytes of RAM in the background. That overhead is especially noticeable on portable Windows gaming devices, where every gigabyte of memory and every second of responsiveness counts when switching between games.

Rewriting a major consumer Windows app in Rust is also a notable engineering shift for Microsoft. Rust is designed to deliver C++-level performance without common memory-safety bugs, and a leaner native client avoids the heavy footprint associated with web-based desktop wrappers. If the preview holds up well in Insider testing, it could set a higher bar for how responsive Windows gaming utilities — and other desktop apps — should feel.

Microsoft has not yet announced a date for rolling the Rust-based Xbox PC app out to all Windows users. For now, players enrolled in the Xbox Insider program can opt in through Xbox Labs to try the lighter build early.

Would a faster, lighter Xbox PC app make you more likely to use it alongside Steam or on a Windows gaming handheld?
