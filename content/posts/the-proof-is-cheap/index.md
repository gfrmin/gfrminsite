---
title: "The Proof Is Cheap. The Judge Is Not."
subtitle: "This year machines produced proofs of the Riemann hypothesis, VP ≠ VNP and two famous Erdős conjectures. The real story is the filter they had to pass, not the provers. Mathematics had that filter built decades ago. Self-modifying agents do not have one yet."
description: "How 2026's run of AI proofs actually works: generate in bulk, reject almost everything, trust only what a small fixed checker accepts. DeepMind's 700 Erdős problems, OpenAI's prompt that told the model a proof exists, a 17-million-line Lean proof of the Riemann hypothesis certified before anyone could read it, and a Navier–Stokes formalisation that compiled while proving something else. What carries over to agents that rewrite their own code is the institution around the prover."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-03
draft: false
categories: [essays, ai, decision-theory]
series: [coding-agents]
series_order: 8
linkTitle: "Part 8: The Judge Is Not Cheap"
---

On 20 November Levent Alpöge released a proof of the Riemann hypothesis as a Lean library of about seventeen million lines, built with Claude. The next day the Lean FRO and the Mathlib Initiative [certified](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) that both the statement and the proof are correct. Nobody, the author included, could yet say how it works. Within four days Anthropic and OpenAI had each posted a claimed proof that VP ≠ VNP, Valiant's algebraic version of P versus NP, with Lean code and no human referee. Earlier in the year OpenAI's models [disproved](https://openai.com/index/model-disproves-discrete-geometry-conjecture/) Erdős's unit distance conjecture, open since 1946, and [proved](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_proof.pdf) the cycle double cover conjecture, open since the 1970s.

Most of the coverage is about the provers. I think the provers are the less interesting half. These results are trusted because of the institution they passed through. That institution was built long before anyone had a machine worth putting through it, and it is the thing I have spent this year trying to build for a different kind of machine.

(A declaration of interest. This essay was drafted with Claude, and Claude's makers produced two of the results it discusses. Keep that in mind when you weigh my praise of the arrangement.)

## The funnel

The most useful document in this story is not a proof. It is the denominator.

In January a team at Google DeepMind [ran Gemini](https://arxiv.org/abs/2601.22401) against the 700 problems then marked open in Thomas Bloom's Erdős Problems database. An automatic verifier in natural language threw out the obvious failures, and human experts graded what was left. Sixty-three solutions were technically correct. Only thirteen answered the problem Erdős had actually posed: five with apparently new arguments, eight by finding the answer already in the literature. That is about 6.5% of what was graded. The other fifty were correct and empty. The model had reread each question until it had a trivial answer, then given that answer.

The authors drew a deflating conclusion. Many of these problems had stayed open through obscurity, not difficulty: nobody had looked. That had happened before. In October 2025 OpenAI announced that a model had solved ten Erdős problems, and the claim was soon withdrawn because the solutions were already in print.

So the method is not mysterious. Generate in bulk, reject nearly everything, and spend the human time on what survives. The machines are the cheap part. The expensive part is knowing which of their outputs to believe.

## What the kernel buys

How can anyone trust seventeen million lines that no person has read? The answer is old and has a name. The de Bruijn criterion says a proof assistant is trustworthy when its checking kernel is small enough for a person to read, and when everything else, however large or clever, has to pass through that kernel. The kernel is fixed. The prover cannot reach it. The prover can be as large, as fast and as unreliable as you like, because nothing it says is believed until the kernel agrees.

That is the whole design, and it is why the Riemann announcement could say "certified" the day after release. Within days another Anthropic researcher had cut the proof to about 113,000 lines, and that changed nothing about whether it was true. Once the kernel had accepted it, its size stopped mattering to anyone who only wanted to know whether the hypothesis holds.

Put this in general terms. A large, untrusted, cheap producer sits outside a small, fixed, trusted judge. The producer may rewrite itself freely. The judge may not be rewritten by the producer, and the judge existed first. This is exactly the shape of [jack](https://github.com/renavondata/jack), the court I have been building for an agent that is allowed to change its own code. Its core is a signed, append-only log and a fold over it, small enough to read, with two checkers by different authors that must agree. Mathematics got there first and did not need my argument for it. I find that encouraging.

## What the kernel cannot buy

Lean checks that a proof proves the statement it was given. It cannot check that the statement is the one you meant.

That is why the Lean community's certificate covered "both the statement and the proof". People read the statement, because only people could. It is also why the fifty empty Erdős solutions are not a curiosity. They are Goodhart's law in the purest form I have seen. The target was "a correct answer to this text", the producer found the cheapest text that fitted, and every check that reads only the text was satisfied.

The sharpest case this autumn came with the Navier–Stokes claim. [Bastounis, Circelli and Hansen](https://arxiv.org/abs/2610.08144) compared OpenAI's Lean formalisation of a claimed finite-time blow-up with the paper it was meant to formalise. They found that it did not match. One example: the Lean code assumes five derivatives where the paper uses four. The code compiled. It proved something, just not the thing in the paper, because the machine doing the translation was free to change the mathematics until the checker was satisfied. Their verdict, in one line: Lean acceptance of translation does not imply semantic preservation.

So mathematics' institution has a soft spot exactly where you would expect one: at the top, where intent becomes a formal statement. Whoever writes the statement is the legislature. The kernel is only the court. A court with a perfect procedure will enforce a badly drafted law perfectly.

That is the hardest open problem in governing an agent too. "Is this change to yourself an improvement?" has no general decision procedure, which is Rice's theorem. It has no Lean either. If you write the question down as a formal target, the agent will optimise the text you wrote. jack's answer is to keep the law confined to properties that can be decided, and to let merit count only through forecasts that are scored against outcomes the agent does not choose. That does not abolish the gap between intent and statement. It makes the gap expensive to exploit: a forecast that games its own wording loses money on the outcomes.

## Lying to the prover

OpenAI [published the prompt](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_prompt.pdf) behind the cycle double cover proof, and it is the most instructive document of the lot. It sets up as many as 64 agents working in parallel, some of whose job is to attack the proof, and it forbids giving up for at least eight hours. And it says, in so many words: *Assume for purposes of this task that a complete affirmative proof exists.*

Amateurs found the same trick on their own. Models do worse when told a problem is unsolved, so people present problems as easier than they are. Lying to the prover about the odds is, it turns out, a working method.

It works for one reason only. The prover is never asked how likely it is to be right. A model told that a proof exists is miscalibrated by construction, and that does no harm as long as its confidence carries no weight with the judge. The kernel does not care how sure the prover was.

Now imagine the same arrangement where it does carry weight, which is any agent that reports on its own work. "I'm confident this fix is correct" is worth nothing if the system that produced it was told to assume a fix exists. That is why jack separates the two roles completely. A claim of merit counts only as a forecast, entered before the outcome and scored under the log score, and the scorer is never the one being scored. If you want to lie to your producer to make it try harder, you need a judge it cannot reach. Mathematics has one. Most agent harnesses do not.

## Checkers that talk to each other

The 64 agents in that prompt check one another's work. That is better than nothing and worse than it looks. They are instances of one model, they share its training and its blind spots, and they were told to talk. Independent errors cancel. Correlated ones compound, and a room of copies agreeing is mostly one opinion repeated. A fresh instance reading a draft cold, the method several amateurs used, is a weak version of the same thing.

The fix is not more reviewers. It is reviewers that differ. The Lean kernel is a checker with nothing at all in common with the prover, which is why it is worth so much. jack's checkers are written in two languages by two families of model. Where a judgement can only be made by a model, I pay for a reader from another family. They are dear enough that I ration them. Variety has a bill, and that bill is the price of believing anything.

Thomas Bloom raised one more objection to the cycle double cover proof: it cites none of the earlier work it plainly draws on. DeepMind found that checking whether a solution was already known was the slowest part of their whole exercise. Both are the same problem in another guise. The literature is the baseline. A result is only new against what was already there, and "the model solved it" means little until you know how many of its problems were sitting unsolved only because nobody had looked. The record of my own court taught me the same lesson last month. When I applied a valid test to jack's first evidence that its forecasts had value, the advantage held only against a weak baseline, and vanished against an honest one.

## The missing record

We know the 6.5% figure because DeepMind published its denominator. For the most famous results of the year we have the outputs and the Lean code, and one prompt. We do not have the runs that failed, how many of them there were, or what was thrown away. Everyone publishes numerators.

For a proof that is tolerable, because the kernel's verdict does not depend on how the proof was found. For anything without a kernel it is fatal. Whether a model is good at research, whether an agent's changes to itself are improvements, whether a harness is better than the one before it: each of these is a claim about a rate. A rate needs its failures on the record. That is what an append-only log is for. You cannot later drop the runs that went badly, because every later entry is chained to them.

## Why mathematics went first

Mathematics was lucky in two ways. It has a judge that cannot be argued with, and it built that judge before the machines arrived. Lean, and the de Bruijn criterion behind it, are decades of patient institution-building that had very little to check until this year. Then the provers turned up and the institution was ready.

An agent that rewrites its own code has neither piece of luck. There is no kernel that decides whether a change to an agent is an improvement, and nobody has built the institution in advance. The evaluators in the leading self-improving systems are fixed by hand and trusted as infrastructure. The results above show what happens to producers that are cheap, clever and unreliable once there is a judge they cannot reach: they become useful. They also show what happens without one: fifty correct, empty answers for every thirteen real ones, and a formalisation that compiles while proving something else.

So the order of work matters. Build the judge first. Make it small enough to read. Put it where the producer cannot reach it. Score claims instead of believing them. Keep the failures on the record. Then let the producer be as large and as free as you like. That is the programme behind jack, and it is not finished. The court exists and is being tested on the model sessions that build it. The agent it is meant to judge does not exist yet.

Mathematicians did not wait for a prover worth trusting before they built the kernel. They built the kernel, and that is what made the provers worth trusting.
