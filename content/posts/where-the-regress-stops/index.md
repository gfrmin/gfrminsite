---
title: "Where the Regress Stops"
subtitle: "A reviewer checks the agent. Something has to check the reviewer, and something has to check that. The chain usually ends at a model, a vendor or a number somebody picked. Here are the seven places it ends in my court, and what is left unsecured at each."
description: "Every system of trust faces Agrippa's trilemma: the justification runs on for ever, circles, or stops at an authority. jack's rule is that no chain may stop at an authority, with one exception that is admitted. The seven stops (size and diversity, a theorem or an election, a score, the owner, the world, a named assumption, a book that can go bankrupt), the residue of trust at each, and three places where the rule is not yet kept. An essay from A Court for Agents."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, bayesian, decision-theory]
series: [a-court-for-agents]
series_order: 6
linkTitle: "Part 6: Where the Regress Stops"
---

Ask why a claim is true and the answer is another claim. Ask again, and one of three things happens. The chain goes on for ever, or it circles back on itself, or it stops at something that is accepted on no authority but its own. The ancient sceptics attributed the problem to Agrippa. It has no solution. All anyone can do is choose where to stand.

Anyone who runs agents meets it within a week. The agent writes the code, so a second model reviews it. Something should check the reviewer, so there is a test suite. The agent wrote the tests. There is a human in the loop, and the human approves forty changes a day without reading them. Follow any chain of trust in an agent harness and after a step or two it ends at an authority: a model that is trusted because it is the better model, a vendor trusted because it is the vendor, a threshold that somebody typed.

There is no shame in ending somewhere, since every chain must. What matters is where it ends, and whether that is written down. The court I ran before [jack](https://github.com/renavondata/jack) ended its chains at authorities: a judge, a vendor, a constant, an adviser. Its record measures how well that held. In four days I performed 121 repairs by hand, and twenty of its twenty-four merges changed the court's own procedure and not the work.

jack has one rule for this, and this essay tests it: no chain of justification ends in an authority. Each ends in one of seven other things. I will go through them and say what is left unsecured at each. Three do not hold as stated, and I will mark those.

## What checks the checker: size and diversity

Every entry on the court's log passes through a checker. Two things check it.

One is its size. The checker is 450 lines, and I read all of it before I signed the entry that made it law. This is the de Bruijn criterion that proof assistants live by, and [an earlier essay](/posts/the-proof-is-cheap/) describes it in mathematics. The part that everything depends on is small enough for one person to read, and the cleverness is kept outside it, where it can be wrong without the record being wrong.

The other is a second author. A second checker exists, in another language, written by a model from another family that saw the specification and not the first checker's code. The two were compared on every prefix of 100,000 generated logs in the run of record, and they are compared again on every proposal. Ken Thompson's old point was that you cannot trust a tool on the evidence of the tool itself. Two tools of separate descent that agree are some evidence that both follow the specification.

What is left unsecured is that I cannot prove the second author was independent. Its independence is a matter of record: which model, which files it was shown. And both authors read the same specification. A misleading sentence there would mislead both, and comparing them would never show it.

## Who chose the numbers: a theorem or an election

A number in the law is a small authority. Someone picked it, and from then on everything defers to it. jack's rule is that a number may be in the law on one of two conditions. It follows from a proof, or it is a budget fixed before the period it limits and enters no score. Anything else that looks like a constant has to compete as an entrant and can lose.

Some numbers pass. The allowance the court gives its mixture of forecasters against the best single one is the logarithm of how many there are, and that is a theorem. The largest loss a forecast can incur is fixed by the grid of probabilities.

Two numbers do not pass, and this is the first place where the rule is not kept.

A layer is promoted when a betting test's wealth reaches 20. The theorem behind the test, Ville's inequality, holds for every threshold and chooses none. Twenty is one over 0.05, and 0.05 is the customary number. It carries no proof, and every promotion passes through it. The court's adviser has a standing rule for cases like this: "a convention dressed as a rule" is to be "named as a convention". It is a convention, then, and the authority behind it is me, in the text I signed.

The other is the stake. The test bets a fraction of its wealth on each outcome, and any stake fixed before the outcome gives a valid test. The one the charter uses bets more the better the record so far, and no theorem picks it over its rivals. It has a price that can be worked out. At the null rate of the court's first live window, and after nine successes in nine, a success multiplies the wealth by five thirds and a miss by one fifth. One miss undoes about three successes. On 3 November four obligations expired together and the wealth fell from 2.33 to 0.556 in two seconds. Nothing in the theory required a fall that steep. It followed from a choice of mine.

## Who scores the adviser: a score

The court was designed with the help of a model I call counsel, which drafts its papers and advises me. In the court before this one, counsel acted through my own access token. Its influence was large, unattributed and unscored. That was an authority of the commonest kind. It had the pen.

In jack counsel holds a signing key and can act only through entries that carry it. Where a brief requires a forecast of it, the forecast goes on the same ledger as everyone's and is resolved by someone else.

So the question of whether the adviser's forecasts are any good has an answer, and I recomputed it for this essay. Counsel has entered 101 forecasts, and 81 are resolved. Its mean log-loss is 0.729. A base rate that knows only how often claims of the same kind came true scores 0.722 on the same events, and a coin scores 0.693. When the book's chapter was written, with 40 resolved, the figures were 0.593 against 0.685. The chapter said that the point was not that counsel forecasts well, but that the answer "is a number that can fall". It has fallen.

I do not take that as a verdict on counsel's advice. Most of those forecasts are guesses about what I or the court would do by some date, and I ruled in November that counsel should stop making them unless a brief asks. But it would be dishonest to quote the flattering number from the book when the log now gives a different one. The unsecured part at this stop is the largest in the court. Almost all of counsel's influence is advice in conversation, and advice is not a forecast. Only the part that was turned into forecasts is scored.

## What holds the owner: nothing, visibly

Here the rule is broken on purpose. The chain of "who judges the owner's wishes" ends at the owner, because the purpose of the whole machine is to get what I want. A wish is a preference and not a prediction. There is nothing to score it against.

Three things are done about that. My acts are priced. Each one is an entry, typed in advance as a decision or a repair, and repairs are the quantity the court exists to drive to zero. The verbs that only my key holds are a handful, and all of them concern things that are hard to undo. And where I forecast I am scored. My three resolved forecasts stand at a mean log-loss of 0.655, entered and resolved like anyone's.

What is left is large. I could revoke every key and stop the court, and nothing in the law prevents it. The law's only claim is that the log would show where and how. Whether I could rewrite the log itself is the part I would rather not leave out. The charter says that someone other than me checks that the record's history was never rewritten. That check has not been built. What stands against a rewrite today is the hosting platform's branch protection, and anyone who kept an earlier copy and thinks to compare.

## What settles value: the world, for one forecast in a hundred

Forecasts are resolved by outcomes that no party produced. In jack those are a racecourse's results page and the last-updated time on a public data catalogue, saved and hashed before a resolution may cite them.

This is the second place where the stop does not hold as stated. Of the 4,164 forecasts on the log, 45 resolve on racing results and 3,979 on the catalogue, and the catalogue belongs to my own company. Most of the rest are forecasts about the court itself. Its pages read nothing from the court, so the letter of the condition is met. But the pages update when my pipeline runs, and the party that holds the master key also operates the source of the outcomes. That is not a party with no stake.

Philosophers call the general problem epistemic circularity. An instrument that is certified only by its own readings has certified nothing. The test is practical. Does any outcome on the stream have a cause outside the control of the court and its owner, read by a process outside the court? For the racing results the answer is yes. For the catalogue it is no. So the court's large figure for the value of its forecasts is, on this stream, a gauge checked against itself. A [separate audit](/posts/a-test-needs-a-strawman/) found the same figure empty for a different reason.

## Where no theorem reaches: an assumption with a name

Some things have to be assumed. The court's election of models needs a random draw that the entrants cannot predict and anyone can replay. It uses the hash of a signature. The holder of the signing key could in principle sign repeatedly until the hash came out as he liked, and each of those signatures would verify. The brief does not hide this. It says the draw is fair "only under named assumptions about the key's custodian", and names three. A critic can see where to push.

## What checks the court: a book that can go bankrupt

The last chain is the court's own. A proof that the court is sound is not available. Gödel and Löb forbid a system that vouches for itself, and [the essay on the lock](/posts/keys-not-instructions/) says why the same wall stands in front of the agent.

What the court keeps instead is a book. Each layer's promotion is a bet against the proposition that the layer is not working, and the wealth of that bet is never reset. A window that fails is followed by one that continues the same product. If the court were fooling itself its wealth would sit near one, its forecasts about itself would lose to the base rate, and the table of my acts would show me back in the loop. All of that is arithmetic on a log that two checkers agree on.

The third admission belongs here. A book is only as good as its bets. In November the court's two main bets were shown to be winnable by a system with no skill. The book could not go bankrupt on those, and a book in that state is not evidence of anything. The stop is right in kind, and it is not yet secured.

## Why here

One level above these stops would be a proof of correctness. The theorems forbid one, and if someone produced it, it would need a checker, and the question would start again a floor up.

One level below is where my earlier systems stopped, at a judge trusted because it was the judge and an adviser trusted because it had the pen. Those failed, and not because any party was dishonest. A source of influence that is not scored has unknown value, and a system with unknown values in it cannot work out which of its owner's interventions it caused.

Between the two are the seven stops. Each is meant to be the weakest thing that the result behind it allows, and each has a remainder I can state. My test for any agent system, mine included, is to pick one chain, follow it down, and see whether it ends at a name. In mine three still do: the 0.05, the catalogue, and me.

---

*This is chapter 12 of* A Court for Agents *retold for reading on its own. The chapter is in [the book](https://gfrm.in/book/ch-12-the-ground.html), whose source is [gfrmin/agent-court](https://github.com/gfrmin/agent-court). The forecast counts and mean log-losses are my own recomputation from `log.jsonl` in [renavondata/jack](https://github.com/renavondata/jack) at commit `64ef271`, with the base rate taken as Laplace's rule by type in order of resolution; they are not the court's tool's output.*
