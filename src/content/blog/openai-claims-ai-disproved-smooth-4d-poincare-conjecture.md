---
title: "OpenAI Says Its AI Disproved the Smooth 4D Poincaré Conjecture; Mathematicians Are Still Checking"
description: "OpenAI posted six manuscripts on Dec. 4, 2026 claiming an unreleased model built infinitely many exotic 4D spheres; one proof route has a Lean check, the other is unverified."
pubDate: 2026-12-07
section: "ai"
tags: ["OpenAI", "AI", "Math", "Anthropic", "Science"]
featured: false
image: "/images/openai-claims-ai-disproved-smooth-4d-poincare-conjecture.jpg"
imageAlt: "Black-and-white portrait of mathematician Henri Poincaré, bearded and wearing glasses, seated in a carved wooden chair"
imageCredit: "Henri Manuel (public domain), via Wikimedia Commons (portrait of Henri Poincaré, before 1912; file photo)"
---

**OpenAI** says one of its unreleased AI models has **disproved the smooth four-dimensional Poincaré conjecture**, one of the biggest open problems in topology. The company announced the claim on **Dec. 4, 2026** and posted **six manuscripts**, [Nature](https://www.nature.com/articles/d41586-026-03994-0) reported. The work has **not been independently verified yet**, and mathematicians spent the weekend digging into it.

## What OpenAI claims

The conjecture asks whether every smooth 4D space that looks like a 4D sphere, in the loose "topological" sense, has to be the ordinary sphere in the stricter "smooth" sense. OpenAI says the answer is **no**: its model built **infinitely many "exotic" 4D spheres**, shapes that match the standard sphere topologically but can't be smoothly reshaped into it.

The 3D version was famously settled by Grigori Perelman in the early 2000s. The topological version is already settled in every dimension, and the smooth version was known to fail in many higher dimensions, which left 4D as the famous holdout, Nature explained.

## Two proofs, two levels of checking

Nature and mathematicians blogging about it say there are at least **two separate routes**:

- **A "monopole" proof.** This one has a computer-checked formal proof in **Lean**, a language that lets software verify each logical step. Mathematician Kim Morrison [wrote](https://kim-em.github.io/blog/2026-12-5-the-smooth-4d-poincar-conjecture-is-apparently-false/) on Dec. 5, "Note that there is a Lean proof of the monopole route! Wow!"
- **A "skein lasagna" proof** using Khovanov homology, a tool from knot theory. Morrison, who helped develop the "lasagna modules" it builds on, said there's "no Lean proof of the lasagna algebra approach yet," and started an open project to formalize it.

A Lean check confirms the formal statement follows from its assumptions, but experts still have to confirm that statement says what the paper claims. "We've just started to look at the details," Paul Wedrich of the University of Hamburg told Nature. Stanford's Ciprian Manolescu said he's "excited," partly because the work includes new ideas.

## Anthropic's parallel work

Nature also reported that **Levent Alpöge**, a mathematician at rival **Anthropic**, got similar results but chose not to post them publicly. That's per Nature's reporting. Anthropic hasn't announced a result.

## Why it matters

If it holds up, this would be one of the biggest math results credited to AI so far. It would also add to a run of AI math claims we've covered, including the [Riemann Hypothesis claim involving Claude](/blog/anthropic-mathematician-claims-riemann-hypothesis-proof-claude/) and [AI proofs on the VP vs. VNP question](/blog/ai-proofs-vp-not-vnp-valiant-conjecture/). Robert Gompf of UT Austin told Nature, "I suppose humans would have gotten there eventually, but it seems AI is much better with difficult computations."

## What's next

Topologists are working through the manuscripts now, and the lasagna proof's formalization is open for contributors. Until experts sign off, treat this as a **strong claim, not settled math**. More on [JustinCredible AI](/ai/).

**Sources:** [Nature](https://www.nature.com/articles/d41586-026-03994-0), [Kim Morrison's blog](https://kim-em.github.io/blog/2026-12-5-the-smooth-4d-poincar-conjecture-is-apparently-false/), [The Next Web](https://thenextweb.com/news/openai-smooth-4d-poincare-conjecture-disproof), [Qiuyu Ren (Stanford) notes](https://web.stanford.edu/~qren18/blog/s4pc/2026-12-05-initial-thoughts.html)

**Should math results found by AI count the same as human proofs once they're checked? Tell me on X.**
