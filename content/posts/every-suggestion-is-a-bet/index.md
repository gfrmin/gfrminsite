---
title: "Every Suggestion Is a Bet"
subtitle: "You cannot tell whether a model's suggestion is good by reading it. Four old results say what is left: a probability fixed before the outcome, an outcome recorded once by someone else, a score that rewards belief, and a world that none of the parties controls."
description: "Why merit cannot be reviewed and has to be scored. Rice's theorem closes inspection, Dawid's prequential principle says what evidence is allowed, the logarithmic score pays for honesty, and Goodhart's law says where outcomes must come from. What each became in jack, a court for a self-modifying agent, with the counts from its log. An essay from A Court for Agents."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, bayesian, decision-theory]
series: [a-court-for-agents]
series_order: 2
linkTitle: "Part 2: Every Suggestion Is a Bet"
---

A racing tipster tells you the favourite will win the seventh. You cannot inspect the tip. You can read his reasoning, which is fluent, and his record, which he wrote himself. Only one thing tells you whether to pay for the next tip, and it is the one thing neither of you controls: the seventh race, run.

Even that tells you nothing unless three more things hold. The tip was fixed before the off. The result was written down by someone other than the tipster. And he is paid on a number that rewards him for saying what he believes and not what sounds confident. Tipping services that have lasted have all four properties. The ones that have not lasted had the reasoning and the record.

A language model that suggests a change to a program is a tipster. So is one that reviews the change, and so is one that tells you its own work is finished. This essay is about the four properties, the old results that force each, and what each became when I had to build it into [jack](https://github.com/renavondata/jack), the court I am making for an agent that will be allowed to change itself.

## Merit cannot be inspected

The natural way to tell a good suggestion from a bad one is to read it, think, and decide. For a model's suggestions the natural way is to have another model do the reading. Theory forbids both, and for the same reason.

Rice's theorem of 1953 says that for any language able to express arbitrary computation, every non-trivial property of what a program does, as opposed to what its text looks like, is undecidable. "This change is an improvement" is a property of what the program does. Worse, it is a property of the program in the world. A forecasting program is better only if the races come out as it said. No reading of the text settles that, however careful the reader.

What remains is to run the change and observe, and the observing has to be done by something that reads the world and not the program. So the first rule of the court is a refusal. Nothing is reviewed on its merits. In the charter's words, questions of merit "are forecasts, scored when the world resolves them".

That rule draws a line that most agent harnesses blur. On one side are facts that can be decided: the entry is signed by a key that holds the right power, the proposal touches only paths its author may touch, the tests ran green on this commit. jack's checker and judge deal only in those. Every check they make is on the text, and every one terminates. The judge never executes a proposal's code. It runs the trunk's checkers over the proposal's entries as data.

On the other side is worth, and a green test run is not on that side. It is a decidable fact about a commit. The predecessor court spent three rounds of review on how a status file cited a green run, with the code green throughout, and jack's charter records that as a failure. The reviewers were inspecting a decidable fact for evidence of merit that it could not carry.

## Only what was issued counts

If merit can only be scored, the evidence has to have a particular shape. Philip Dawid gave it in 1984 as the prequential principle. A forecaster is to be assessed on the forecasts it actually issued and the outcomes that then occurred, and on nothing else. No model of the forecaster comes into it. No forecast may be revised after its outcome, and nobody may reconstruct what the forecaster would have said.

Its force is in what it excludes. A reviewing model's opinion of a change is not an issued forecast. A number recomputed afterwards from better information is not one either, and nor is "I would have caught that".

In jack the principle is a file format. A forecast is one line on a signed, append-only log. It carries a claim, a probability, and a deadline that cannot be earlier than its own timestamp. The probability is an integer from 1 to 999 in thousandths. A resolution is another line, which names the forecast, gives the outcome as 0 or 1, and cites its evidence. Each line is chained by hash to the one before, so where a forecast sits in the record is a fact and not a claim.

Two refusals in the checker do the rest. A second resolution of the same forecast is refused, so an outcome is recorded once. A resolution signed by the forecaster's own party is refused with the reason `self_judged`. The check is made on the party and not on the key, in the specification's words "so that two keys of one party cannot launder a judgement".

At the commit I read for this essay the log holds 4,164 forecasts and 4,112 resolutions. Not one resolution is by the party that made the forecast, which is what the checker promises. I recounted it from the log all the same.

The principle has already caught something. On 1 November three forecasts were entered 54 minutes into the hour they were forecasting, at 98% each. They are valid entries, properly signed. The scoring tool lists them as "rigged: ts >= cutoff" and leaves them out, and a test fails if it ever stops doing so. Whether a session ran late or had already seen the page makes no difference to the rule, which is its merit.

## A score that pays for belief

A tipster paid for sounding confident will sound confident. A scoring rule is called proper when a forecaster does best, by its own lights, by reporting exactly what it believes. It is strictly proper when that report is the only best one. The idea runs from I. J. Good in 1952 through Savage in 1971 to Gneiting and Raftery's survey of 2007. The logarithmic score is strictly proper: you are charged the negative logarithm of the probability you gave to what happened.

There are other strictly proper scores, and the court uses this one for a second reason. Under the logarithmic score, a mixture of forecasters weighted by their past performance is Bayes' rule. Aggregating them is conditioning, with no step in between. And the mixture's total loss exceeds the best single forecaster's by at most the logarithm of the number of forecasters, with no constant to tune. That bound is the only constant the court's election of models is allowed to carry.

The grid of thousandths looks like a detail of the file format and is part of the law. A probability of 0 given to something that then happens costs an infinite amount, and every practical system deals with that by clipping, which is one more rule that can be argued about. With probabilities held to 1 to 999 the worst loss on a single forecast is ln 1000, a little under 7, and the difference between two forecasters' losses is bounded by ln 999. No clipping rule is needed, and the bound is what lets the differences be [tested at all](/posts/a-test-needs-a-strawman/).

## Outcomes nobody controls

Goodhart's law is not a theorem. It is a regularity that has survived fifty years of attempts to dodge it: a statistic that is used as a target stops measuring what it measured. For a court whose parties are optimisers, the version that matters is the adversarial one. If a party can move the measure without doing the thing it measures, it will, and it need not intend to.

A proper score gives half the defence, since a forecaster cannot gain by shading its report. The other half is that the outcomes must come from a process the forecaster cannot touch. In jack they come from pages the court does not own: racing results from the Hong Kong Jockey Club, and the last-updated instants on a public data catalogue. The page is fetched, saved and hashed into the repository before a resolution may cite it, and the party that resolves is never the party that forecast. Of the 4,164 forecasts, the reviewer's key entered 4,034. Of the 4,112 resolutions, the builder's entered 4,044.

There is a third condition, and it applies to the court itself. A court's own statistics, such as items completed and forecasts resolved, can be manufactured by producing more court. So jack counts the entries it writes about procedure against the entries it writes about the world, and a layer stops if the ratio passes five to one, the figure its predecessor reached.

That count has a blind spot. An entry is typed as "about the world" by its label, and 3,979 of the 4,164 forecasts belong to a single stream that the court schedules for itself, the hourly forecast of whether six catalogue pages will update. They are real forecasts of a real world. They are also the cheapest ones available, made on a timer. A statistic that moves with the court's own schedule is the kind Goodhart warned about, and an audit in November [showed how little it would take](/posts/a-test-needs-a-strawman/) to pad it. I built the defence against the parties gaming the measure and left the court free to do it by accident.

## What the four properties buy

Put together, a suggestion in this court is a claim with a probability fixed before the outcome, resolved once by someone else, scored by a rule that pays for honesty, against an outcome that no party in the loop controls. They are the tipster's four properties, and each one is a refusal in code or a line format.

It is worth being exact about what that buys. It does not make any suggestion good. It makes the record of how good the suggestions were impossible to improve after the fact, by the suggester or by me. Everything else in the court, from the election of models to the promotion of a layer, is arithmetic on that record.

It also does not reach everything. A forecast needs an outcome that arrives, and many of the things I most want to know about a change do not resolve by Thursday. Whether an abstraction was the right one may take a year to show. For those the court has no answer yet, and it does not pretend that review fills the gap.

Three things would show this wrong. The first is a helper whose suggestions really can be verified by inspection. Rice's theorem leaves room for that in a language too weak to express arbitrary computation, and the first agent this court is meant to judge is expected to write in a small one. I expect the room to close the first time the language is extended. The second is a score in the court that turns out not to be strictly proper, or a resolution that reaches the log through a forecaster's second key. The third is the one that would matter most: an outcome stream that the parties turn out to control after all, such as a results page that a session can edit. The hashes in the repository and the resolver's signature make that an act with a name on it. They do not make it impossible.

---

*This is chapter 2 of* A Court for Agents *retold for reading on its own. The chapter, with each result's hypotheses and the clause or line of code that discharges it, is in [the book](https://gfrm.in/book/ch-02-every-suggestion-a-bet.html), whose source is [gfrmin/agent-court](https://github.com/gfrmin/agent-court). Counts are from `log.jsonl` in [renavondata/jack](https://github.com/renavondata/jack) at commit `64ef271`, recomputed for this essay.*
