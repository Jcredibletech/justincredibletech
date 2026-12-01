---
title: "Anthropic Says an Unreleased Claude Model Found a Theoretical Attack on Post-Quantum Encryption"
description: "Anthropic published four lattice cryptography papers on Nov. 30, 2026. Experts say the main quantum attack is far too slow to threaten today's encryption."
pubDate: 2026-12-01
section: "ai"
tags: ["Anthropic", "Claude", "Cryptography", "Post-Quantum", "AI Research"]
featured: false
image: "/images/anthropic-claude-lattice-cryptography-papers.jpg"
imageAlt: "A gold padlock in front of a gray, crystal-like lattice pattern"
imageCredit: "M. B., Jr. / CC BY-SA 4.0, via Wikimedia Commons (adapted with a blurred background; illustrative)"
---

**Anthropic** says one of its unreleased Claude models helped find a new, purely theoretical way to attack the math behind the encryption the world is moving to for protection against future quantum computers. The company published four research papers on **Nov. 30, 2026**, and said it tested whether the result could become a practical threat to widely used security systems. "It could not," Anthropic said, as quoted by the [BBC](https://www.bbc.com/news/articles/c6y80vl349zko).

## What Anthropic found

The work targets **ML-KEM** and **ML-DSA**, the U.S. government's new post-quantum standards for encryption and digital signatures. Both rest on hard math problems involving "structured lattices."

The main paper describes a **quantum** algorithm that, on paper, solves some of those lattice problems faster than expected as they grow very large. At real key sizes, Anthropic told the BBC, it would be "dramatically slower than the methods that already exist." The company still said the results "lower our long-term confidence in structured lattices" and are a "limited signal" that weaknesses could be found later. It shared the findings with the U.S. government before publishing.

## What independent experts say

- The **Cryptography Incident Review Group**, a group of cryptographers, several of whom Anthropic briefed on Nov. 16, [called the attack's cost "galactic"](https://cirg.org/statements/1/) and said it "falls far short of compromising the current NIST standards." The group noted Anthropic found **no** improvement in attacks using ordinary (non-quantum) computers. It said the transition to post-quantum cryptography should continue.
- **Cloudflare** wrote that [post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/). It said the attack would need a quantum computer with "at least billions" of logical qubits, while today's machines are in the thousands. That means quantum computers would likely break today's older RSA and elliptic-curve encryption long before lattices.
- University of Michigan professor **Chris Peikert** told the BBC: "I think in the near term, no concern. The question longer term is what direction does this go?"

## Why it matters

For everyday users, nothing changes today. Your bank login and messaging apps are not suddenly exposed. Cloudflare says 73% of human traffic to its network already uses post-quantum encryption.

The bigger story is AI as a research tool. This follows other recent claims of AI-assisted math, like [OpenAI's claim about a major computer science hypothesis](/blog/openai-ai-eth-proof-claims/) and [AI work on the VP vs. VNP question](/blog/ai-proofs-vp-not-vnp-valiant-conjecture/). Experts are now urging standards bodies to add backup algorithms built on different math, and to use the highest security levels available, in case attacks improve. It also lands days after Anthropic [delayed training of its next model to January](/blog/anthropic-delays-next-model-amodei-speed-limit/).

**Sources:** [BBC](https://www.bbc.com/news/articles/c6y80vl349zko), [Cryptography Incident Review Group](https://cirg.org/statements/1/), [Cloudflare](https://blog.cloudflare.com/pq-is-still-safe/), [Anthropic paper (GitHub)](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf)

**Should AI labs keep pointing their models at encryption if it helps find weak spots early? Tell me on X.**
