---
date: 2026-12-17
tags:
  - engineering
  - post
title: What a solid agentic engineer looks like today
layout: article.html
image: /img/agentic-engineer.png
---

A lot of teams are having a "10x engineer" conversation right now, and most of it is guessing. Someone ships a lot of pull requests and gets the label. Someone else name-drops the newest model in standup and gets it too. Almost none of that guessing is based on actually watching how people work. As we are all different and work in micro solos.

I ran a set of structured interview sessions with a broad group of practicing software engineers within my department. I asked them all the same questions, covering what they understand about how these models actually work, how they use AI day to day, how they catch it when AI is wrong, and what they've done with any of it beyond their own desk. Not a survey. Not self-reported scores. Actual conversations, with people asked to produce real examples, not philosophy.

A clear shape fell out of it. And it wasn't what you would expect.

## The myth

It's not usage volume. Several of the most capable people in the group described themselves as cautious, deliberately slow to delegate, still typing plenty of code by hand. It's not model choice either. The same handful of tools showed up everywhere, frontier and cheap alike, and nobody's answers got better because of which logo they used. The people who talked the most about how well their AI setup worked were, almost without exception, the ones who couldn't then produce a specific moment where it had gone wrong and they'd caught it.

What actually separated the standouts wasn't a tool or a habit of using AI more. It was a small set of thinking patterns, repeated across completely unrelated projects and completely unrelated people. It's like a muscle which you have to exercise to realise new potential.

## They know exactly why AI fails not just that it does

Nearly everyone in the group could describe an AI mistake. The gap was in what came next. The weaker answer stopped at a label: "it hallucinated," "it got confused." The stronger answer explained the mechanism.

One detail, in particular, is worth stealing: ask a frontier model for a random number between 1 and 10, and it will reliably say 7. Ask it enough times and the pattern holds. That's not a fluke, it's the training distribution leaking through. Humans asked the same question also cluster around 7, the statistical mean of a normal distribution, and the model learned the same bias. The engineer who brought this up wasn't showing off a party trick. He was making a real point: models default toward the _most conventional_ answer, even when the conventional answer is wrong for your specific codebase, your specific constraints, your specific team's past decisions. Fluent, plausible, and quietly average is the model's resting state unless you actively steer it elsewhere.

Once you actually believe that, your whole posture toward AI output changes. You stop treating a clean, working-looking answer as evidence of correctness, because clean and working is exactly what a "drifting toward the mean" system produces by default.

## Their skepticism is a gradient, not a switch

The weakest pattern in the whole group was treating every AI suggestion identically. With either blanket trust or blanket paranoia. The strongest pattern was explicit, spoken-out-loud risk-tiering: a CSS tweak gets a glance; a change to live infrastructure, an authentication path, or anything touching real user data gets watched every single time, no exceptions, regardless of how many times it's gone fine before.

One engineer put it almost as a line from a risk-management textbook: decide the blast radius before you decide how much verification the task gets. Not after something breaks. Before you even start.

## They demand evidence over confidence

The sharpest version of this showed up when an AI agent analysed roughly a hundred past deployment failures and confidently attributed most of them to one specific cause, recommending a significant rebuild of the whole workflow to fix it. The engineer in question had one rule baked into their setup: every claim the AI makes has to come with evidence attached. When he went and checked that evidence against the actual system state, the AI's theory fell apart and only a single piece of the puzzle was actually behaving the way the model assumed, and the real fix was far smaller and far less risky than "rebuild the workflow."

That's the tell of someone operating at a high level: they don't ask AI to be right. They ask it to show its work, and then they go check the work against something that can't be talked into agreeing with anyone.

The best insight on this exact point: re-asking the same model to double-check its own output doesn't reliably catch the mistake it just made. If you want a real second opinion, you need an actual second opinion. That is a different model, a different person, a primary source, a reproduction. Asking the thing that was wrong whether it's sure is not a verification step. It's theater.

## They catch the solution that works today but not next week

This is where the gap between "it runs" and "it's right" becomes obvious, and it's where the strongest engineers in the group spent most of their energy.

One pattern, told three completely different ways by three completely different people: a pull request that was expected to be a few hundred lines ballooned to several thousand, because the AI kept defaulting to patching around an existing flaw instead of questioning whether the flaw itself was the actual problem. In one version, the fix was to scrap the branch entirely and rebuild it in under half the size. In another, the giveaway was a self-imposed trigger which once a review tool's open-comment count crossed a certain threshold, that was the signal to stop iterating and start over, because iterating on a flawed foundation was never going to converge.

The same instinct showed up at a smaller scale, often: an engineer asking AI to fix a race condition and getting back an elaborate retry-with-backoff mechanism, when the actual fix was a five-line verification check. An engineer told that the clean path forward required abandoning a well-maintained shared component in favor of a one-off custom replacement and recognizing that the "clean" architecture was actually a much worse long-term bet than the slightly messier path that kept the shared component alive.

None of these are bugs in the traditional sense. The code ran. The tests probably passed. The only thing that caught them was someone who understood the system well enough to ask "yes, but is this the shape we actually want," and who was willing to throw away working code to get a better shape.

## They turn corrections into infrastructure

The least efficient version of this skill set is a person who catches the same AI mistake, by hand, forever. The most efficient version turns every correction into something the AI won't repeat and can't un-learn.

This showed up everywhere, in different ways: a shared rules file that every session loads first, so a style mistake corrected once never needs correcting again. A project-level config that captures "here's what's actually implemented so far, don't assume things that don't exist yet" after watching an agent repeatedly flag non-issues. A habit of writing exact database fields, exact versions, exact documentation links into every prompt, after getting burned by vague ones often enough that it became automatic instead of effortful.

The common thread: these people stopped thinking of a prompt as a message and started thinking of it as a piece of infrastructure. Write it once, and stop redoing the same work twice.

## People use their stuff when they're not in the room

Here's the finding that should actually change how you think about this. Across every single person interviewed, the difference between someone clearly strong and someone who was operating a level above wasn't a difference in skill. It was two much smaller, much more learnable things.

1. **Maintain real example over philosophy**: An accurate description of a general approach to risk or validation or prompting, immediately followed by "I can't think of a specific time," when asked for one. A philosophy is table stakes. Anyone can describe good judgment. What's actually rare is being able to point to the Tuesday it mattered. Even more valuable is the moment of learning when something went wrong.

2. **Leave something behind**: Mentioning a useful trick in a chat message is not the same as leaving a file that someone else now opens without you. The single clearest signal of a solid agentic engineer in the entire round wasn't the most technically impressive project in the batch but it was a recurring, team-adopted ritual, with a visible feedback loop between what the team learned and what the shared tooling then did differently, that a manager flagged _unprompted_ as something worth scaling to the rest of the org. Not "I told people about this." People now do this because of that one engineer, and that engineer doesn't have to be in the room for it to keep happening.

That's the actual definition worth adopting. A solid agentic engineer isn't the person who gets the most out of AI. It's the person who makes everyone around them better at getting more out of it too.

![What a solid agentic engineer looks like today illustration](/img/agentic-engineer.png)
