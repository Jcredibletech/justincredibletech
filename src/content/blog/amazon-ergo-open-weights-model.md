---
title: "Amazon Releases Ergo, Its First Open-Weights AI Model, Aimed at Coding Agents"
description: "Amazon released Ergo on Dec. 1, a 1.1-trillion-parameter open-weights model for coding and AI agents, priced at $1 per million input tokens on Bedrock."
pubDate: 2026-12-02
section: "ai"
tags: ["Amazon", "AWS", "Open-Weights", "AI Agents", "AI"]
featured: false
image: "/images/amazon-ergo-open-weights-model.jpg"
imageAlt: "The glass-domed Amazon Spheres buildings at Amazon's headquarters campus in downtown Seattle"
imageCredit: "SounderBruce / CC BY-SA 4.0, via Wikimedia Commons (Amazon Spheres, Seattle, 2020; illustrative)"
---

**Amazon** has released **Ergo**, the first AI model it built in-house whose "weights," the trained numbers that make up the model, anyone can download. Amazon announced it on **Tuesday, Dec. 1**, during its AWS re:Invent conference. Ergo is designed for software engineering and AI agents, meaning models that carry out multi-step tasks rather than just answer questions. It quickly became one of the most-discussed stories on Hacker News.

## What happened

According to [Amazon's announcement](https://www.aboutamazon.com/amazon-ergo) and the model's [Hugging Face page](https://huggingface.co/Amazon-FMR/Ergo), Ergo is a "mixture-of-experts" model. It has **1.1 trillion parameters** in total, but only about **55 billion** are used for each word-piece it processes. That design keeps it fast and cheaper to run. It can read up to **1 million tokens** at once (roughly several long books) and write up to 128,000 tokens in one reply.

Key details:

- **Price on Amazon Bedrock:** $1 per million input tokens and $3 per million output tokens
- **Speed:** more than 400 output tokens per second on Amazon's Trainium3 chips, with a faster "Turbo mode" in limited preview
- **Open weights:** downloadable under the "Amazon Ergo Open-Weights License," and runnable on your own hardware with the popular vLLM and SGLang tools
- **Works with** coding tools including Claude Code, Codex, OpenCode and Amazon's Kiro
- **Privacy on Bedrock:** AWS says it doesn't store prompts or outputs or use them for training ([AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/))

Amazon says Ergo ranks first among U.S. open-weights models on the seven coding benchmarks it reports. That is Amazon's own claim; independent testers haven't finished their comparisons yet.

## Why it matters

Many of the strongest open-weights models of the past two years have come from Chinese labs, while the biggest U.S. AI companies have mostly kept their best models closed. [TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/) reports that Amazon is pitching Ergo as a U.S.-made option for businesses that want to keep their prompts and data, which TechCrunch calls "context exhaust," inside their own systems. TechCrunch also notes that Ergo was optimized for Amazon's own chips, so it's not yet clear how easy it will be to run elsewhere.

For everyday users, cheaper and faster coding models tend to show up in the apps and tools you already use, often within weeks. For developers, it's one more strong model they can host themselves instead of renting one. It also arrives during a busy stretch for AI agents, after [Google said AI agents will need MCP to reach Gmail and Workspace](/blog/google-workspace-ai-agents-mcp-requirement/) and [Anthropic said an unreleased Claude model found a theoretical attack on post-quantum encryption](/blog/anthropic-claude-lattice-cryptography-papers/).

## What's next

Amazon says Turbo mode pricing will be announced later. Expect outside benchmark groups and open-source developers to test Ergo over the next few days, which will show whether it holds up to Amazon's claims.

**Sources:** [Amazon](https://www.aboutamazon.com/amazon-ergo), [Hugging Face model card](https://huggingface.co/Amazon-FMR/Ergo), [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/), [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/), [TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)

**Would you run an AI model on your own hardware, or is a cloud service good enough? Tell me on X.**
