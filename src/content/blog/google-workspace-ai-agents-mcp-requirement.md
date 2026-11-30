---
title: "Google Will Require AI Agents to Use MCP to Access Gmail and Workspace Starting Feb. 1"
description: "Google says AI agents must use Workspace MCP servers or its CLI instead of REST APIs from Feb. 1, 2027; developers pushed back this weekend."
pubDate: 2026-11-29
section: "ai"
tags: ["Google", "Google Workspace", "AI Agents", "MCP", "Gmail"]
featured: false
image: "/images/google-workspace-ai-agents-mcp-requirement.jpg"
imageAlt: "A white Google sign with the multicolor Google logo on Charleston Road in Mountain View, California, in front of tall redwood trees"
imageCredit: "Dietmar Rabich / CC BY-SA 4.0, via Wikimedia Commons (illustrative)"
---

**Google** is changing the rules for AI agents that read your Gmail, Calendar, Drive and Docs. Starting **Feb. 1, 2027**, AI agents and similar tools must connect through Google's **Workspace MCP servers** or the **Workspace command-line tool** instead of calling Workspace's regular REST APIs directly, Google said in a [Workspace Updates post](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html) published two days before Thanksgiving. This weekend, [The Information](https://www.techmeme.com/261128/p9) reported the change has drawn a backlash from developers and business customers.

## What happened

MCP, the **Model Context Protocol**, is an open standard that lets AI assistants plug into apps and data through a common interface. Google's new [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/), dated Nov. 24, says any tool "driven by an AI Agent, an AI Harness or an AI model" must use a Google MCP server and may not hide what it is to avoid that rule.

Google's [developer timeline](https://developers.google.com/workspace/guides/quota-usage-tiers) lays out the dates:

- **Nov. 24, 2026:** New "Standard" and "Scaled" usage tiers launch. Standard allows up to **5,000 MCP requests per day, per project, per product** with no billing account.
- **Feb. 1, 2027:** The MCP requirement is enforced. Agents that keep calling REST APIs directly are held to Standard Tier limits.
- **April 1, 2027:** Scaled Tier billing starts. Gmail, Calendar and Drive MCP usage on the Scaled Tier is billed from the first request.

Developers also have to flag the Google Cloud login (OAuth) clients their agents use as AI agents, and keep regular, non-AI features on a separate client.

## What the new rules ban

The addendum bars agents from using Workspace data or Google technical information for **model training, fine-tuning or distillation**, from scraping beyond what a user asked for, and from keeping data after a user disconnects. Google can cut off access if it believes a tool broke those rules.

## Why developers are upset

According to The Information, developers say the switch complicates agents that already work through the standard APIs and gives Google more control over how outside AI tools reach business data. Supporters see it the other way: one channel built for agents is easier for companies to monitor and lock down. Google pitches it as "keeping organizations in control." Either way, MCP is now the expected path. We've seen agent safety become a legal fight too, as in [California's lawsuit over OpenAI's test agents](/blog/california-sues-openai-hugging-face-ai-agent-attack/), and new agent features like [ChatGPT Wallet](/blog/chatgpt-wallet-ai-agents-buy-for-you/).

## What it means for you

If you use an AI assistant that reads your Gmail or Google Calendar, nothing changes today. The work falls on the companies building those tools, which have about two months to switch. Some may start charging more if they need the paid tier.

**Sources:** [Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html), [Google developer docs on usage tiers](https://developers.google.com/workspace/guides/quota-usage-tiers), [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/), [The Information, via Techmeme](https://www.techmeme.com/261128/p9)

**Do you let any AI tools into your email right now, and would rules like this make you more or less comfortable? Tell me on X.**
