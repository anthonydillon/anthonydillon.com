---
date: 2026-12-03
tags:
  - engineering
  - post
title: AI engineering and the art of intellectual iteration
layout: article.html
image: /img/ai-engineering-iteration.png
---

I have seen a fundamental issue with the use of specifications and AI, particularly in how we use them in software engineering.

In design, practices like the "Crazy Eights" grid forced creators to sketch eight variations of a concept before deciding on a direction to ensure alternative paths were thoroughly explored rather than settling on the first idea.

I feel there is not enough iteration on ideas. A lot of the time, people produce a specification or design for a piece of work that outlines only one approach, which then gets deemed the "golden path." One thing I have done, and will aggressively continue to do, is ensure I am asking for proof of the options that failed along the way to designing a solution.

A specification should be a clear, distinct abstract of the problem you are trying to solve and the approach you will take. It should include thoughts, concerns, and unanswered unknowns. However, if that is all a spec captures, there is no evidence, and perhaps not even any thought, regarding what early or alternative options might have been. I have been involved in many projects where we iterated on ideas and changed direction, but these updates either failed to make it into the spec or resulted in the spec being rewritten with no record of why or how we arrived at the final solution.

Applying AI on top of this creates a very distinct issue: people may jump to the conclusion that the AI is right. This is evidenced by mathematical proofs produced by some of the largest frontier models from major tech companies. They produce answers, but even top mathematicians do not truly understand the step-by-step solution, they just know the answer. This mindset could easily leak into our engineering practices, and I do not believe it will be solved simply by having a knowledge base or a knowledge vector graph.

What I propose instead is that people become comfortable having exploratory conversations with AI: recording options, iterating through alternatives, and maintaining multiple discussion threads for different paths. Ultimately, each path should be summarized with either its success or a detailed explanation of why it fell short and was not chosen. If all of this is captured within a spec, we get far better knowledge sharing. It proves that engineers have not simply AI-ed their way to the first golden path, and it ensures that people hold dear the passion and intellect they apply to a solution rather than accepting the first output provided by artificial intelligence.

I am not saying every task needs to be taken to this level; this applies primarily to large projects and greenfield explorations. If you want to spin off a small function or feature where there is already sufficient context around the solution, the first answer is generally good enough without needing multiple iterations.

Ultimately, I believe it is vital that we integrate this iterative mindset into our architecture, design, and engineering practices.

![AI engineering and the art of intellectual iteration illustration](/img/ai-engineering-iteration.png)
