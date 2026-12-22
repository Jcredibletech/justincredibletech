---
title: "Update: Anthropic Says Its 14-Day AI 'Speed Limit' Cut Restricted Research to 0.3%"
description: "Anthropic said Dec. 21, 2026, that capabilities research was 0.3% of its new Model 8's compute use during a 14-day waiting period, versus 12% for Model 7."
pubDate: 2026-12-22
section: "ai"
tags: ["Anthropic", "AI Safety", "AI Policy", "Claude", "Recursive Self-Improvement"]
featured: false
image: "/images/update-anthropic-speed-limit-model-8.jpg"
imageAlt: "Anthropic CEO Dario Amodei speaking on stage at TechCrunch Disrupt 2023"
imageCredit: "TechCrunch / CC BY 2.0, via Wikimedia Commons (file photo, 2023)"
---

*This is an update to our November 30 story, [Anthropic Delays Its Next Model's Training to January as Amodei Calls for an AI 'Speed Limit'](/blog/anthropic-delays-next-model-amodei-speed-limit/).*

Anthropic says its first trial of a 14-day "speed limit" on AI self-improvement largely worked. In a report published Monday, Dec. 21, 2026, the company estimated that 0.3% of its newest model's usage, measured by computing power, went to the capabilities research it set out to pause, compared with about 12% for its previous frontier model in the first 14 days of its use.

## What the pilot did

In [its report](https://www.anthropic.com/news/piloting-a-speed-limit), Anthropic said it finished training a new internal model, which it calls Model 8, on Dec. 3. During the waiting period, the model could be used for safety work but not for capabilities research, meaning work aimed at making future models better at harder problems or faster and easier to train.

Anthropic said it was not sure at first whether Model 8 counted as advancing the frontier: in most early evaluations it was no more capable overall than Model 7. But it was slightly better at machine learning research and substantially better at writing kernels, the code that runs models on AI chips, so the company "erred on the side of restraint."

The paused work included searching for efficiency improvements, writing kernels to train models faster, and building some reinforcement learning environments. Math and science research, product building, security fixes and evaluation of Model 8 were allowed, according to [AI.info](https://ai.info/news/anthropic-14-day-ai-self-improvement-pilot).

## How it was enforced

Anthropic said it relied mainly on staff following the policy, with AI agents and automated monitoring as a second check. Employees had to attest they would not use the new model for paused work, and a small team answered more than 95% of policy questions within 24 hours.

The violations it found were "generally minor and unintentional," the company said. It also acknowledged the approach "wasn't designed to stop someone determined to get around the rules," and that the delay disrupted normal operations, leaving many researchers two weeks without a model that could have sped up their work.

There was one tracking limit. Anthropic initially tried to keep results of allowed math and science work out of training data, but found that hard to enforce because AI agents can read and build on one another's results, AI.info reported.

## Why it matters

The idea is to keep humans in the loop as AI takes on more of its own development, a feedback loop called recursive self-improvement. Anthropic said it hopes its experience helps other developers considering similar waiting periods "and policymakers considering writing them into law." [TokenPost](https://www.tokenpost.com/news/technology/80041) noted the company has called for legislation requiring 60- to 90-day waiting periods for frontier AI developers.

More coverage is on our [AI page](/ai/), including [Anthropic's decision to block some LLM pretraining research](/blog/anthropic-blocks-llm-pretraining-research-next-claude-opus/).

Should waiting periods on AI self-improvement be voluntary experiments or written into law?
