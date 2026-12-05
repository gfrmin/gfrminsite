---
title: "Where the Regress Stops"
subtitle: "Every oversight protocol ends at something it trusts: a weaker model, a human judge, an answer key. The question of who checks the checker has to stop somewhere. Here are the seven places it stops in one working court for an agent, and what is left unsecured at each."
description: "AI control trusts a weaker model, debate trusts a human judge, an evaluation trusts its answer key. Agrippa's trilemma says every chain of justification must stop somewhere. The principle the book holds jack to is that none may stop at an authority, with one admitted exception, the owner. The seven stops, the residue of trust at each, a recomputed score for the court's own adviser that no longer beats its base rate, and three stops that do not yet hold as stated. An essay from A Court for Agents."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-05T03:25:00+05:30
draft: false
categories: [essays, ai, bayesian, decision-theory]
series: [a-court-for-agents]
series_order: 6
linkTitle: "Part 6: Where the Regress Stops"
---

Every oversight scheme ends at a component that is trusted rather than checked. In the AI control setting of Greenblatt, Shlegeris, Sachan and Roger (2023), a powerful untrusted model writes code, a weaker trusted model rates how suspicious it looks, and a small budget of what the authors call trusted high-quality labour audits the worst of it (played in their experiments, for cheapness, by GPT-4). The weaker model is trusted because it is weaker: it is taken to be incapable of the subversion the protocol guards against. In debate, as Irving, Christiano and Amodei proposed it in 2018, two agents argue and a human judge decides which gave the most true and useful information. In an evaluation the stop is the answer key and whoever wrote it. Those papers name their trusted component; deployed systems often do not, and the question that every proposal for scalable oversight is an attempt to answer (who checks the checker, and who checks that) is still open.

The question is older than the field. Ask why a claim is true and the answer is another claim. Ask again, and the chain goes on for ever, circles back on itself, or stops at something accepted on no authority but its own. The ancient sceptics attributed the problem to Agrippa, and it has no solution. In an agent harness the chain usually ends, after a step or two, at an authority: a model trusted because it is the better model, a vendor trusted because it is the vendor, a threshold that somebody typed.

[jack](https://github.com/renavondata/jack) is a court built to govern a self-modifying agent: a signed, append-only log, a small checker every entry must pass, keyed parties with limited powers, and forecasts scored against outcomes from the world. The court before it, assize, ended its chains at authorities: a judge, a vendor, a constant, an adviser. jack's charter counts what that cost: 121 repairs by the owner in four days, and twenty of assize's twenty-four merges spent on the court's own procedure rather than the work.

The book holds jack to one principle for the regress, and this essay tests it: no chain of justification ends in an authority. Each ends in one of seven other things, and at each there is a stated residue, the part of the trust that the stop does not secure. For a researcher the residue is the useful part, because it is the list of places an attack would go. Three of the seven stops do not yet hold as stated, and they are marked below. A fourth, the owner, ends at a name by design.

jack is built in layers. Each layer has a window of time fixed in advance, and it is promoted, frozen so that the next can begin, when criteria stated before the window hold. The main criteria are sequential betting tests (test martingales): a notional wealth starts at one, is staked on each outcome against the hypothesis that the layer is not working, and must reach 20.

## What checks the checker: size and diversity

Every entry on the log passes through a checker, and two things check the checker.

One is its size. The checker's kernel is 450 lines, and the charter made it a condition of the first layer that I read the kernel and then sign the log's first entry. This is the de Bruijn criterion that proof assistants live by, and [an earlier essay](/posts/the-proof-is-cheap/) describes it in mathematics. What everything depends on is small enough to read, and the cleverness is kept outside it, where it can be wrong without the record being wrong.

The other is a second author. A second checker exists, in Go, written by a model from another family that was shown the specification and the test vectors and not the first checker's code. The two were compared on every prefix of 100,000 generated logs in the run of record (636,392 prefixes, no disagreement), and they are compared again on every proposal. Two tools of separate descent that agree are some evidence that both follow the specification. The arrangement inverts the trusted monitor: the second checker is trusted not for being weaker but for being differently made.

What is left unsecured is that the second author's independence is a matter of record (which model, which files it was shown) and cannot be proved. Both authors read the same specification. A misleading sentence there would mislead both, and comparing them would never show it.

## Who chose the numbers: a theorem or an election

A number in the law is a small authority: someone picked it, and everything defers to it. The book's test is that a number may be in the law on one of two conditions: it follows from a proof, or it is a budget fixed before the period it limits and enters no score. Anything else that looks like a constant has to compete as an entrant and can lose.

Some numbers pass: the allowance the court gives its mixture of forecasters against the best single one is a theorem. Two numbers do not, and this is the first place where the principle is not kept.

A layer is promoted when its betting test's wealth reaches 20. The theorem behind the test, Ville's inequality, holds for every threshold and chooses none. Twenty is one over 0.05, and 0.05 is the customary number. It carries no proof, and every promotion passes through it. The court's adviser has a standing rule: "a convention dressed as a rule" is to be "named as a convention". It is a convention, then, and the authority behind it is mine, in the text I signed.

The other is the stake. The test bets a fraction of its wealth on each outcome, and any stake fixed before the outcome gives a valid test. The one the charter uses bets more the better the record so far, and no theorem picks it over its rivals. In the clerk's window (C1b), whose null rate was 6/11, the stake after nine successes in nine was such that a further success would multiply the wealth by five thirds and a miss by one fifth, so one miss would have undone about three successes. The same process ran on into the next layer. On 3 November, 42 items in, four forecasts of counsel's fell due unresolved at 06:00 UTC, and together they cut the wealth by a factor of 4.2, from 2.33 to 0.556. How deep a miss cuts is set by that choice of stake, written into the charter. The definition of an item of work is in the same position without being a number: every such score passes through it, and no theorem or election fixed it.

## Who scores the adviser: a score

The court was designed with the help of a model called counsel, which drafts its papers and advises its owner. In the court before this one, counsel acted through the owner's own access token. Its influence was unattributed and unscored. That was an authority of the commonest kind: it had the pen.

In jack counsel holds a signing key, and its forecasts and proposals go on the log under that key. Where a brief (the written specification a layer is built and judged against) requires a forecast of it, the forecast goes on the same ledger as everyone's and is resolved by another party.

Whether the adviser's forecasts are any good therefore has an answer, recomputed from the log for this essay. Counsel has entered 101 forecasts, and 81 are resolved. Its mean log-loss is 0.729. The comparison is a base rate that knows only how often claims of the same type had come true: for each resolved forecast, Laplace's rule (successes plus one, over trials plus two) over the earlier resolutions of that type, taken in the order they were resolved. It scores 0.722 on the same events, and a coin scores 0.693. These are not the figures in the book. Its chapter, written with 40 resolved, gives 0.593 against 0.685 and says that the point is not that counsel forecasts well but that the answer "is a number that can fall". It has fallen. The split by type shows where. On the eighteen racing forecasts counsel still beats the base rate, 0.700 against 0.736, exactly as the book had it. On its 58 resolved forecasts about the court's own programme it now loses, 0.741 against 0.719.

That is not a verdict on counsel's advice. Most of those forecasts are guesses about what the owner or the court would do by some date, and on 3 November I ruled that counsel should enter only the forecasts a brief requires of it. But to quote the book's figure when the log gives a different one would be the very stop at an authority that this essay is about. The unsecured part at this stop is large. Much of counsel's influence is advice in conversation, which is not a forecast and is not scored.

## What holds the owner: nothing, visibly

Here the principle is broken on purpose. The chain of "who judges the owner's wishes" ends at the owner, because the machine exists to get the owner what he wants. A wish is a preference and not a prediction, and there is nothing to score it against. Oversight research calls the same stop the principal.

Three things are done about it. The owner's acts are priced. Each act on the log is an entry typed in advance as a decision or a repair. His acts on the hosting platform are not entries; a classifier counts them from his login, and a window fails if it finds a repair. The owner's key holds a handful of verbs that no other key holds, and they concern things that are hard to undo. And where the owner forecasts, the owner is scored. My three resolved forecasts stand at a mean log-loss of 0.655, entered by me and resolved by another party, like anyone's.

What is left is large. I could revoke every key and stop the court; nothing in the law prevents it, and its only claim is that the log would show where and how. The residue most easily left out is a rewrite of the log itself. The charter says that someone other than the owner checks that the record's history was never rewritten. That check has not been built. What stands against a rewrite today is a branch rule on the hosting platform, which the owner set and can lift, and anyone who kept an earlier copy and thinks to compare.

## What settles value: the world, for one forecast in a hundred

The forecasts the value test scores are resolved by outcomes that no party produced. In jack those are a racecourse's results page and the last-updated time on a public data catalogue, saved and hashed before a resolution may cite them. The checker refuses a resolution signed by the party that made the forecast.

This is the second place where the stop does not hold as stated. Of the 4,164 forecasts on the log, 45 resolve on racing results and 3,979 on the catalogue, and the catalogue is published by the owner's own marketplace. The pages read nothing from the court, so the letter of the condition is met, but they update when the owner's pipeline runs: the holder of the master key operates the source of the outcomes.

Philosophers call this epistemic circularity. The practical test: does any outcome on the stream have a cause outside the control of the court and its owner, read by a process outside the court? For the racing results the answer is yes. For the catalogue it is no. So the court's large figure for the value of its forecasts is, on this stream, a gauge checked against itself. Evaluation researchers will know the shape: a benchmark whose answers the evaluated party can influence. A [separate audit](/posts/a-test-needs-a-strawman/) found the same figure empty for a different reason.

## Where no theorem reaches: an assumption with a name

The court's election of models, designed but not yet run live, will need a random draw that the entrants cannot predict and anyone can replay. It is to use the hash of a signature. The key's holder could sign repeatedly until the hash suited him, and every signature would verify. The brief says the draw is fair "only under named assumptions about the key's custodian", and names three: that the custodian signs once, that the hash of a fresh signature is as good as uniform, and that the round's rewards are fixed before the draw. A critic can see where to push.

## What checks the court: a book that can go bankrupt

A proof that the court is sound is not available. Gödel and Löb forbid a system that vouches for itself, and [the essay on the lock](/posts/keys-not-instructions/) says why the same wall stands in front of the agent.

What the court keeps instead is a book. The wealth of each promotion bet is never reset: a window that fails is followed by one that continues the same product. A court fooling itself would show it in arithmetic anyone can redo on a log two checkers agree on: wealth near one, forecasts about itself losing to the base rate, the owner back in the loop. By that test one sign is already showing: counsel's forecasts about the court's programme lose to the base rate. On 3 November the liveness wealth stood at 0.556, and the first window of C2a failed on repair rows read off the owner's login. None is yet a verdict, and each is on the record.

The third admission belongs here. A book is only as good as its bets. In November an audit by a reader from another model family found that the court's two main bets, on the rate of work completed without the owner's repair and on the value of its forecasts, could both be won by a system with no skill. Winning them is therefore no evidence of skill, and a book kept on such bets says less than its balance suggests. The stop is right in kind, and it is not yet secured.

## Why here

One level above these stops would be a proof of correctness. The theorems forbid the court from proving itself sound, and a proof from outside would need a checker of its own, starting the question again a floor up.

One level below is where the earlier court stopped, at a judge trusted because it was the judge and an adviser trusted because it had the pen. Those failed, though no party was dishonest. A source of influence that is not scored has unknown value, and a system with unknown values in it cannot work out which of its owner's interventions it caused.

Between the two are the seven stops. Each is meant to be the weakest thing that the result behind it allows, and each has a remainder that can be stated. The test this suggests for any oversight protocol, a control setup or a debate or an evaluation suite, is to pick one chain, follow it down, and see whether it ends at a name, and whether the name is written where a critic can find it. Applied to jack, the test finds the 0.05 and the stake, the catalogue, and the bets the book is kept on still short of what they claim, and the owner at a name that is at least written down.

---

*This is chapter 12 of* A Court for Agents *retold for reading on its own. The chapter is in [the book](https://gfrm.in/book/ch-12-the-ground.html), whose source is [gfrmin/agent-court](https://github.com/gfrmin/agent-court). The forecast counts and mean log-losses are a recomputation for this essay from `log.jsonl` in [renavondata/jack](https://github.com/renavondata/jack) at commit `64ef271` (counsel's figures are unchanged at `e8165ab`), with the base rate taken as Laplace's rule by type in order of resolution; they are not the output of the court's own scoring tool, and they differ from the figures printed in the book. The AI control setup is Greenblatt, Shlegeris, Sachan and Roger, "AI Control: Improving Safety Despite Intentional Subversion" (arXiv:2312.06942); debate is Irving, Christiano and Amodei, "AI safety via debate" (arXiv:1805.00899).*
