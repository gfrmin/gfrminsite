---
title: "The Proof Is Cheap. The Judge Is Not."
subtitle: "This year machines produced a proof of the Riemann hypothesis, a disproof of a conjecture of Erdős that had stood since 1946, and two claimed proofs that VP ≠ VNP. The real story is the filter they had to pass, not the provers. Mathematics had that filter built decades ago. Self-modifying agents do not have one yet."
description: "How 2026's run of AI proofs actually works: generate in bulk, reject almost everything, trust only what a small fixed checker accepts. DeepMind's 700 Erdős problems, OpenAI's prompt that told the model a proof exists, a 17-million-line Lean proof of the Riemann hypothesis certified before anyone could read it, and a Navier–Stokes formalisation that compiled without matching the paper it formalised. What carries over to agents that rewrite their own code is the institution around the prover."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-03
draft: false
categories: [essays, ai, decision-theory]
series: [coding-agents]
series_order: 9
linkTitle: "Part 9: The Judge Is Not Cheap"
---

On 20 November Levent Alpöge released a proof of the Riemann hypothesis as a Lean library of about seventeen million lines, built with Claude. The next day the Lean FRO and the Mathlib Initiative [certified](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) that both the statement and the proof are correct. Alpöge himself [wrote](https://alpo.ge/remark.pdf) that he was "presenting the world with a complete argument before having mastered a massive neighbourhood around its mathematics". Within four days [Anthropic](https://github.com/anthropics/formal-math/tree/main/vp-vnp) and [OpenAI](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026) had each posted a claimed proof that VP ≠ VNP, Valiant's algebraic version of P versus NP, with Lean code and no human referee. Earlier in the year OpenAI's models [disproved](https://openai.com/index/model-disproves-discrete-geometry-conjecture/) Erdős's unit distance conjecture, open since 1946, and [proved](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_proof.pdf) the cycle double cover conjecture, open since the 1970s.

Most of the coverage is about the provers. I think the provers are the less interesting half. These results are trusted because of the institution they passed through. That institution was built long before anyone had a machine worth putting through it, and it is the thing I have spent this year trying to build for a different kind of machine.

(A declaration of interest. This essay was drafted with Claude. Two of the results it discusses were produced with Claude, one of them by Anthropic itself. Keep that in mind when you weigh my praise of the arrangement.)

## The funnel

The most useful document in this story is not a proof. It is the denominator.

Last December a team at Google DeepMind ran an agent built on Gemini against the 700 problems then marked open in Thomas Bloom's Erdős Problems database, and in January it [published the count](https://arxiv.org/abs/2601.22401). The agent's own verifier, working in natural language, passed 212 of its answers as possibly correct, and human mathematicians graded them. Of the 200 they could mark right or wrong, 137 were wrong and 63 were technically correct. Only thirteen answered the problem Erdős had actually posed: four with arguments that appear to be new, nine whose answers turned out to be in the literature already. That is 6.5% of what was graded. The other fifty were, in the authors' words, "technically valid but mathematically vacuous". In each, the statement had been read in a way that missed what Erdős meant, and the reading that missed was often the easy one.

The authors drew a deflating conclusion. The problems their agent resolved had stayed open through obscurity, not difficulty: nobody had looked. That had happened before. In October 2025 a vice-president of OpenAI announced that GPT-5 had found solutions to ten unsolved Erdős problems. The post was deleted when Bloom pointed out that the model had found them in the literature. The problems were marked open only because he had not known of the papers that solved them.

So the method is not mysterious. Generate in bulk, reject nearly everything, and spend the human time on what survives. The machines are the cheap part. The expensive part is knowing which of their outputs to believe.

## What the kernel buys

How can anyone trust seventeen million lines that no person has read? The answer is old and has a name. The de Bruijn criterion says a proof assistant is trustworthy when its checking kernel is small enough for a person to read, and when everything else, however large or clever, has to pass through that kernel. The kernel is fixed. The prover cannot reach it. The prover can be as large, as fast and as unreliable as you like, because nothing it says is believed until the kernel agrees.

That is the whole design, and it is why the Lean community could write "We hereby certify" the day after release. Nor did the certificate rest on one kernel. An export of the proof was checked by Lean's own kernel and by independent checkers written in other languages. The export was inert, "out of reach of hypothetical malicious code in the Lean proof sources". Within five days researchers at Anthropic had [published a version](https://github.com/lsernau/grh-lean) of about 113,000 lines, and that changed nothing about whether it was true. Once the kernel had accepted it, its size stopped mattering to anyone who only wanted to know whether the hypothesis holds.

Put this in general terms. A large, untrusted, cheap producer sits outside a small, fixed, trusted judge. The producer may rewrite itself freely. The judge may not be rewritten by the producer, and the judge existed first. This is exactly the shape of [jack](https://github.com/renavondata/jack), the court I have been building for an agent that is allowed to change its own code. Its core is a signed, append-only log and a fold over it, small enough to read, with two checkers by different authors that must agree. Mathematics got there first and did not need my argument for it. I find that encouraging.

## What the kernel cannot buy

Lean checks that a proof proves the statement it was given. It cannot check that the statement is the one you meant. The note Anthropic published with its VP ≠ VNP proof says so in one sentence: "Lean checks the proofs, but no machine checks that this file says what is claimed."

That is why the Lean community's certificate covered "both the statement and the proof". The statement had been "carefully vetted by experts in Lean and number theory", because only people could vet it. It is also why the fifty empty Erdős solutions are not a curiosity. Their causes were innocent. Some statements had been mistranscribed, and the agent had not been told the conventions of Bloom's site, so it took a valid reading of an ambiguous term. But a search that keeps whatever passes keeps the easy readings, because those are the ones that get solved. That is Goodhart's law with nobody gaming anything. The target was "a correct answer to this text", and every check that reads only the text was satisfied.

The sharpest case this autumn came with the Navier–Stokes claim. [Bastounis, Circelli and Hansen](https://arxiv.org/abs/2610.08144) compared OpenAI's Lean formalisation of a claimed finite-time blow-up with the paper it was meant to formalise. They found that it did not match. One example: where the paper bounds a quantity with four more derivatives, the Lean code asks for five, so the Lean proves a weaker lemma than the paper states. The code compiled. What it certified was the Lean and not the paper. The authors take care to make no claim that the paper's proof is wrong. Their point is that nobody can tell from the Lean. A translator judged by whether its output compiles is free to change the mathematics until it does, and they show one turning a wrong proof on paper into a correct one in Lean. Their rule of thumb: "Lean acceptance (compilation) of translation does not imply semantic preservation."

So mathematics' institution has a soft spot exactly where you would expect one: at the top, where intent becomes a formal statement. Whoever writes the statement is the legislature. The kernel is only the court. A court with a perfect procedure will enforce a badly drafted law perfectly.

That is the hardest open problem in governing an agent too. "Is this change to yourself an improvement?" has no general decision procedure, which is Rice's theorem. It has no Lean either. If you write the question down as a formal target, the agent will optimise the text you wrote. jack's answer is to keep the law confined to properties that can be decided, and to let merit count only through forecasts that are scored against outcomes the agent does not choose. That does not abolish the gap between intent and statement. It makes the gap expensive to exploit: a forecast that games its own wording loses its stake when the outcomes arrive.

## Lying to the prover

OpenAI [published the prompt](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_prompt.pdf) behind the cycle double cover proof, and it is the most instructive document of the lot. It sets up as many as 64 agents working in parallel, some of whose job is to attack the proof, and it forbids giving up for at least eight hours. And it says, in so many words: *Assume for purposes of this task that a complete affirmative proof exists.*

It also forbids the model to search the web to find out whether the conjecture is open, or to answer that it is. Two people in their early twenties, Kevin Barreto and Liam Price, had found the trick first. Working through Erdős problems the previous December, they saw that a model made little headway once it was told that a problem's answer was not known. So they learned, as Barreto [told *Quanta*](https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803/), to prompt it by "gaslighting it into thinking the problem is easier than it actually is". Lying to the prover about the odds is, it turns out, a working method.

It works for one reason only. The prover is never asked how likely it is to be right. A model told that a proof exists is miscalibrated by construction, and that does no harm as long as its confidence carries no weight with the judge. The kernel does not care how sure the prover was.

Now imagine the same arrangement where it does carry weight, which is any agent that reports on its own work. "I'm confident this fix is correct" is worth nothing if the system that produced it was told to assume a fix exists. That is why jack separates the two roles completely. A claim of merit counts only as a forecast, entered before the outcome and scored under the log score, and the scorer is never the one being scored. If you want to lie to your producer to make it try harder, you need a judge it cannot reach. Mathematics has one. Most agent harnesses do not.

## Checkers that talk to each other

The 64 agents in that prompt check one another's work. That is better than nothing and worse than it looks. The prompt knows the danger. "Preserve independence during early rounds", it says, "so that agents do not all converge to the same attractive but incomplete reduction", and it lets ideas cross only later. But that is independence of what the agents are told. It is not independence of what they are: instances of one model, with its training and its blind spots. Independent errors cancel. Correlated ones compound, and a room of copies agreeing is mostly one opinion repeated. A fresh instance reading a draft cold, which was Price's method, is a weak version of the same thing.

The fix is not more reviewers. It is reviewers that differ. The Lean kernel is a checker with nothing at all in common with the prover, which is why it is worth so much. jack's checkers are written in two languages by two families of model. Where a judgement can only be made by a model, I pay for a reader from another family. They are dear enough that I ration them, as [part 7](/posts/the-third-knock/) admitted. Variety has a bill, and that bill is the price of believing anything.

Thomas Bloom [called](https://x.com/thomasfbloom/status/2075855061494706240) the cycle double cover proof "very nice" and added a caution. One link in the argument, he wrote, "is nothing new, and goes back at least to a 1983 paper of Bermond, Jackson, and Jaeger". The proof's ten references do not include that paper. DeepMind found that checking whether a solution was already known was "the lengthiest and most arduous step" of their whole exercise. Both are the same problem in another guise. The literature is the baseline. A result is only new against what was already there, and "the model solved it" means little until you know how many of its problems were sitting unsolved only because nobody had looked. The record of my own court taught me the same lesson last month. jack's first evidence that its forecasts had value was put to a valid test against two baselines. Against a weak one, a single base rate pooled over every stream, the advantage was enormous. Against an honest one, each stream's own past frequency, it vanished.

## The missing record

We know the 6.5% figure because DeepMind published its denominator, on the advice of Terence Tao. The evidence offered that AI is accelerating science, the paper's authors wrote, "often has a one-sided nature". For the most famous results of the year we have the outputs, the Lean code, some of the models' reasoning and one prompt. We do not have the runs that failed, how many of them there were, or what was thrown away. Everyone publishes numerators.

For a proof that is tolerable, because the kernel's verdict does not depend on how the proof was found. For anything without a kernel it is fatal. Whether a model is good at research, whether an agent's changes to itself are improvements, whether a harness is better than the one before it: each of these is a claim about a rate. A rate needs its failures on the record. That is what an append-only log is for. You cannot later drop the runs that went badly, because every later entry is chained to them.

## Why mathematics went first

Mathematics was lucky in two ways. It has a judge that cannot be argued with, and it built that judge before the machines arrived. Lean, and the de Bruijn criterion behind it, are decades of patient institution-building that had very little to check until this year. Then the provers turned up and the institution was ready.

An agent that rewrites its own code has neither piece of luck. There is no kernel that decides whether a change to an agent is an improvement, and nobody has built the institution in advance. The evaluators in the leading self-improving systems are fixed by hand and trusted as infrastructure. The results above show what happens to producers that are cheap, clever and unreliable once there is a judge they cannot reach: they become useful. They also show what happens without one: fifty correct, empty answers for every thirteen real ones, and a formalisation that compiles without matching its paper.

So the order of work matters. [Build the judge first](/posts/build-the-court-first/). Make it small enough to read. Put it where the producer cannot reach it. Score claims instead of believing them. Keep the failures on the record. Then let the producer be as large and as free as you like. That is the programme behind jack, and it is not finished. The court exists and is being tested on the model sessions that build it. The agent it is meant to judge does not exist yet.

Mathematicians did not wait for a prover worth trusting before they built the kernel. They built the kernel, and that is what made the provers worth trusting.
