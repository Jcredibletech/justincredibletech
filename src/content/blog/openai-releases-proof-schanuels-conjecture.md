---
title: "OpenAI Releases Proof of Schanuel's Conjecture; Independent Lean Checks Pass So Far"
description: "OpenAI published a proof of Schanuel's conjecture, a number theory problem open since the 1960s; an MIT mathematician's computer checks of its Lean code pass so far."
pubDate: 2026-12-14
section: "ai"
tags: ["OpenAI", "Mathematics", "AI math", "Lean", "Anthropic"]
featured: false
image: "/images/openai-releases-proof-schanuels-conjecture.jpg"
imageAlt: "Euler's identity, e to the i pi plus 1 equals 0, spray-painted in blue on a concrete wall"
imageCredit: "Quinn Dombrowski / CC BY-SA 2.0, via Wikimedia Commons (illustrative)"
---

OpenAI has published a proof of **Schanuel's conjecture**, a famous open problem about the numbers *e* and π that mathematicians widely considered far out of reach. The proof is part of a batch of number theory results OpenAI released on GitHub (the Schanuel paper is dated Dec. 11, 2026), and [New Scientist](https://www.newscientist.com/article/2604305-openai-reveals-mathematical-proof-that-was-thought-to-be-decades-away/) reported on Dec. 14 that mathematicians are stunned.

## What the conjecture says

Schanuel's conjecture, posed in the 1960s, is about **transcendental numbers**: numbers like π that are not the solution of any polynomial equation with whole-number coefficients. Roughly, it says that if you take some complex numbers that are independent of each other over the rationals, then those numbers and their exponentials together contain at least that many "independent" transcendental values.

It sounds abstract, but it settles questions people have wondered about for centuries. OpenAI's [paper summary](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/README.md) notes that it implies *e*, π, log π, *e*<sup>π</sup> and π<sup>*e*</sup> are algebraically independent. That would mean, for example, that nobody can write a polynomial equation linking *e* and π, so even *e* + π must be transcendental, something that has never been proven.

## How it was checked

OpenAI released a written paper plus a **formal proof in Lean**, a programming language that lets a computer check every logical step. MIT mathematician **Andrew Sutherland** is running independent checks and posting results on a [public status page](https://math.mit.edu/~drew/schanuel/). As of his Dec. 12 update, the Schanuel challenge and eight related ones "pass every check," across about 1.41 million lines of Lean on top of the standard Mathlib library; one whole-library recheck was still running.

Sutherland's page adds an important caveat: the checks confirm the Lean statements OpenAI wrote, but "whether they say what the papers claim is a separate question." Mathematicians are still reading the human-language paper.

## Why it matters

The reaction from experts quoted by New Scientist was unusually strong. "This is clearly superhuman capabilities at this point," said Tom Gur of the University of Cambridge. "It's starting to look as though AI might be able to prove all of our conjectures," said Chris Daw of the University of Reading.

It is also a credit fight. New Scientist reports that a few days earlier, Anthropic mathematician Levent Alpöge claimed solutions to eight number theory problems without releasing details, while OpenAI published its full work, covering 12 problems. A group of academics called AGMAI has urged AI companies to release results in papers humans can understand.

This year's AI math race has moved fast: see [OpenAI's claimed disproof of the smooth 4D Poincaré conjecture](/blog/openai-claims-ai-disproved-smooth-4d-poincare-conjecture/) and [the Lean community's certification of an AI-assisted Riemann Hypothesis proof](/blog/update-lean-community-certifies-riemann-hypothesis-proof/). More on [JustinCredible AI](/ai/).

**Sources:** [New Scientist](https://www.newscientist.com/article/2604305-openai-reveals-mathematical-proof-that-was-thought-to-be-decades-away/), [OpenAI on GitHub](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/README.md), [Andrew Sutherland, MIT](https://math.mit.edu/~drew/schanuel/)

**If AI can now settle problems like this, what should mathematicians spend their time on? Tell me on X.**
