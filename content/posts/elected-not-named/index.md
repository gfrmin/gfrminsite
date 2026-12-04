---
title: "Elected, Not Named"
subtitle: "The model that does the work is usually a line in a configuration file. My court has a design in which the choice is a statistic of the record, with a stated bound, and can itself be beaten. The design is a month old and has not drawn once."
description: "How a system of agents might choose which model gets the next task without naming one: Hedge when every forecaster's score is visible, EXP3 when only the invited one is seen, four interleaved instances for late feedback, a draw made from a signature and the three assumptions it rests on, and a roster of key and model pairs. Then what jack's record shows: no election round has been drawn, every scored forecast on the main stream names the same model, and an election can only be as good as the score it is run on."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, decision-theory]
series: [a-court-for-agents]
series_order: 8
linkTitle: "Part 8: Elected, Not Named"
---

The model that does my work is named in a file. I think that is true of most people who use these systems. Somebody reads a leaderboard or a price list, or trusts a feeling left over from last week, and types a name into a configuration. It stays there until somebody complains.

In [jack](https://github.com/renavondata/jack), the court I am building for an agent that will change its own code, the models are named in a brief that I approve. The court's own principles forbid that, along with every other obvious way of choosing. A model named in the law becomes an authority that is no longer tested. If I choose, my attention is back in the loop, making a judgement that nobody scores. If the models choose, they are judging themselves.

What is left is to make the choice a statistic. It should be a function of the record, fixed in advance, with a known bound on how badly it can do. The charter then asks one thing more, which is that the function itself be a competitor that can lose.

This essay describes that design. Then it says how much of it has run.

## When every score is visible

Take the easy case first. Several forecasters all forecast the same events, and every outcome comes in. Freund and Schapire's algorithm of 1997, called Hedge, keeps a weight for each forecaster. After each outcome it multiplies every weight by a factor that shrinks with that forecaster's loss, and it predicts with the weighted average. With the logarithmic score and a rate of one, this is the Bayesian mixture under a uniform prior. Its total loss is within \(\ln K\) of the best single forecaster's, for \(K\) forecasters, whatever the outcomes are.

Jack's brief for this is strict about having no dials: "No learning rate: η = 1 is the telescoping identity, the uniform prior the minimax choice for the ln *K* bound". A rate set by hand would be a small authority of its own. The weights are taken in the order in which events resolve, and from the resolved events only, so that "nothing about the event itself enters either". A forecaster that said nothing about an event is scored as if it had said the base rate. Two keys of one party count as one entrant.

This part is built. It is the mixture whose bet against the base rate I described in [A Test Needs a Strawman](/posts/a-test-needs-a-strawman/).

It weighs, and it does not choose. Everybody forecasts and everybody is scored, and the mixture is a way of reading the scores.

## When only the chosen one is seen

An invitation is different. If one model is given the next session, the court learns what that model did. What the others would have done does not exist.

This is the bandit problem, and the algorithm for it is EXP3, from Auer, Cesa-Bianchi, Freund and Schapire in 2002. It keeps exponential weights as before. But it divides each observed gain by the probability with which that arm was chosen, and it mixes in some uniform exploration so that no arm's probability falls to nothing. Its expected regret against the best fixed arm grows as \(\sqrt{TK \ln K}\) over \(T\) rounds.

The brief for jack's election turns this into a mechanism with some care. A round is one hourly window of six forecasts about my company's public data catalogue. The invited entrant's gain is its mean log score over the six, mapped onto the interval from nought to one. A missing forecast counts at the worst score, because, as the brief says, "a bad round is never discarded". The probability with which the entrant was drawn is saved in the invitation as an exact fraction, and the correction uses the saved number.

The feedback is late. A round's outcomes arrive about three hours after its draw, by which time three more draws have come due. Joulani, György and Szepesvári showed in 2013 that the remedy is to run independent copies of the algorithm, one more than the delay. So the brief has four instances, with round \(t\) going to instance \(t \bmod 4\). If an instance's previous round has still not resolved when its next draw is due, the round is skipped, "because an invite drawn on stale weights is outside the theorem".

Then there is the bound. The brief computes it as 43.62 units of gain for each instance and at most 174.5 across the four, over at most 336 rounds, where one round's gain is at most one. A guarantee of coming within 174.5 of the best, on a total that cannot pass 336, promises little. The brief does not pretend otherwise. The bound is "loose, as every EXP3 bound at this horizon is", and of the election it says that "its record, not its bound, is what the report shows".

## The draw

The theorem needs a random draw that the entrants cannot predict and that anybody can replay afterwards. The brief's device is to sign the round's name with a key, hash the signature, read the hash as a number, and see whose interval the number falls in. The signature is saved in the invitation. Anyone holding the public key can verify it and replay the choice.

The third draft stopped calling this a verifiable random function, after a cold read of the second. Signatures of this kind are deterministic when they are made honestly, but a verifier cannot tell whether the prescribed method was used. The holder of the key could sign the same string many times, by other methods, until the hash picked the entrant he wanted. In the brief's words, "every such σ verifies".

So the brief describes the draw as "a deterministic signature the record can verify and replay, unpredictable to anyone without the key, and a fair draw only under named assumptions about the key's custodian". There are three assumptions. The custodian signs once. The hash of a fresh signature is as good as uniform. And the rewards are fixed before the draw, because the outcomes come from "a process that reads no entry of the record".

The custodian is my machine. So the fairness of the election, as designed, rests on my not rigging it. That is the kind of trust the court exists to remove, and here it has been [written down in place of being removed](/posts/where-the-regress-stops/).

## Who can stand

The entrants are pairs of a key and a model. The brief names three: the reviewer's key with `openai/gpt-5.4-mini`, the builder's key with the same model, and the reviewer's key with `openai/gpt-6-astra-fast`. Pairing them lets the record separate a model from the key it runs under. The roster is fixed for the window, and "a new pair enters at the next window's brief".

So the election chooses among nominees, and I approve the nominations. A model that nobody thought to nominate cannot win.

The rule itself is a candidate too. The charter says "Which proposer is invited is an election by Hedge or Fixed Share on proper scores", and ends the sentence with "an entrant, not law". Fixed Share is Herbster and Warmuth's algorithm of 1998, which keeps a little weight moving between forecasters so that it can follow a change in which of them is best. It would enter against Hedge and be scored like anything else. The brief for the mixture says the same of a slower learning rate. It is "a second aggregate that may enter later as an entrant of its own; not here".

## What has run

None of the election has run. The brief's sixth draft is dated 2 November and is about 14,800 words long. Its precondition is that the layer before it be promoted. That layer's first window failed and its second was vetoed, and it has not been promoted. Counsel, the court's adviser, had put 0.55 on all of the election's criteria holding by 1 December. The bet resolved no, and its evidence line reads "zero election.invite forecasts". The key that would sign the invitations still holds the power to merge and no other.

Meanwhile the scores that an election would consume arrive every hour. I recomputed them from the log.

| Stream | Key | Resolved | Mean log-loss | Base rate on the same events |
| --- | --- | --- | --- | --- |
| Catalogue | reviewer | 3,953 | 0.299 | 0.692 |
| Catalogue | builder | 17 | 0.696 | 0.462 |
| Racing | reviewer | 27 | 0.660 | 0.727 |
| Racing | counsel | 18 | 0.700 | 0.736 |

That looks like a record an election could act on. There are two reasons it is not.

The first is that there is one model in it. Since 1 November every forecast names the model that made it. Of the resolved catalogue forecasts, 3,952 name a model, and all 3,952 name `openai/gpt-5.4-mini`. The second model on the roster has not forecast that stream once. The record cannot compare two models, because it has only watched one. The single comparison it supports is between two keys running the same model, on 3,941 forecasts against 11, and eleven events settle nothing.

The second is the score. The audit in the strawman essay found that the edge on the catalogue stream comes from knowing which pages update hourly and which daily. A rule with no model in it, which counts how often each page has updated, scores 0.295. An election run on that score would elect whichever entrant had learned the timetable, and it would do so faithfully. An election amplifies its score. If the score rewards something trivial, the election will elect on it.

## What I would keep

Four things seem worth carrying to a team that has no court.

Where it can be afforded, let every candidate model do the same work and score all of them with a proper score. That is the full-information case. It has a guarantee with no dials, and it needs nobody's judgement.

Where only one model can run, record the probability with which it was chosen. Without that number the later correction cannot be made, and the comparison is lost for good.

Write the rule for choosing before the data arrives, and let a second rule compete with it.

And say who made the nominations.

Until the election's window opens, the models in my court are named in a brief, and I approve the brief. The scores arrive every hour, and no rule acts on them.

---

*This is chapter 7 of* A Court for Agents *retold for reading on its own. The chapter is in [the book](https://gfrm.in/book/ch-07-the-election.html), whose source is [gfrmin/agent-court](https://github.com/gfrmin/agent-court). The quotations are from `transcripts/BRIEF-C2a-draft.md`, `transcripts/BRIEF-C2b-draft.md` and `CHARTER.md` in [renavondata/jack](https://github.com/renavondata/jack) at commit `64ef271`. The scores in the table are my own recomputation from `log.jsonl` at that commit, with the base rate taken as Laplace's rule by stream in order of resolution; they are not the court's tool's output.*
