---
title: "Whatever Is Held Must Be Produced"
subtitle: "Every rule that refuses a bad action is silent when a good one fails to arrive. Agents stall, and a reminder is the wrong tool for it. What works is three hundred years old: a deadline on every obligation, derived from the state of things and not from anyone's complaint."
description: "Safety and liveness are different kinds of property, and an agent's guardrails are all of the first kind. Habeas corpus, Alpern and Schneider's theorem and the reconciliation loop of cluster managers each say how the second kind is held. What that became in jack: a clerk of 88 lines that keeps no state, three classes of writ, no grace period, and a ladder of escalation that for a while was only a sentence. With the log's count of promises kept late. An essay from A Court for Agents."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, decision-theory]
series: [a-court-for-agents]
series_order: 4
linkTitle: "Part 4: Whatever Is Held Must Be Produced"
---

Habeas corpus is a demand addressed to whoever holds a prisoner: produce the body, and say by what authority you hold it. The idea is medieval. The Habeas Corpus Act of 1679 made it an institution by putting a deadline of days on the answer and a fine on the gaoler who let the deadline pass. The writ ran from a state of affairs, that someone was held, and it needed nobody's complaint to reach the right desk.

Anyone who has run coding agents for long knows the failure this answers, though not by that name. The agent does nothing wrong. It simply stops. A job waits on a label that nothing applies. A review is requested and nobody is told. A queue drops a run. You find out when you look, and you look because you have grown used to looking. The charter of [jack](https://github.com/renavondata/jack), the court I am building for an agent that will change its own code, records how the court before it found its stalls: "by a human watching a phone".

Guardrails do not help with this, and the reason is exact. A guardrail refuses a bad action when it arrives. It has nothing to say when a good action fails to arrive.

## Two kinds of property

Leslie Lamport drew the distinction in 1977, and Bowen Alpern and Fred Schneider made it a theorem in 1985. A safety property says that nothing bad ever happens. If it is violated, the violation is visible at a finite point: there is a moment at which the bad thing has happened and nothing afterwards can undo it. A liveness property says that something good eventually happens. No finite stretch of history can refute it, because the good thing might always happen next. Every property of a system's behaviour is the intersection of one of each.

The law in [the previous essay](/posts/the-smallest-law/) is all safety. "Nothing invalid was ever admitted" is refuted by a single entry and can be checked exactly by replaying the record. "Obligations do not rot" is liveness. No replay can check it, and no rule that refuses entries can enforce it, since the trouble is an entry that is missing.

Two things follow from the theorem. The only honest liveness claim has a deadline in it: by then, or escalated. An obligation without a deadline cannot be tested even in principle, because "eventually" is never over. And the only honest test of liveness is statistical. You count how many deadlines were met.

jack's charter puts the division in one line: "recognition and adjudication carry safety, writs carry liveness". Its third maxim is habeas corpus turned into a rule of design: "Every obligation is derived from present state and the clock, carries a deadline, and escalates when the deadline passes. No component waits for an event; each reconciles state."

## State, not messages

The last sentence of that maxim was learned the hard way, by people who run very large clusters of machines.

There are two ways to build something that reacts. One listens for events: a job finished, a label was applied, a message came in. The other looks at the state of things at intervals, compares it with the state that ought to hold, and acts on the difference. The engineers who built Google's cluster managers settled on the second, and Kubernetes is made of such loops. Their reason is that events get lost. A component that was restarting when the event fired never learns of it, and under the first design the obligation is lost with the message. Under the second a missed tick costs nothing, because the next tick reads the same state and reaches the same conclusion.

The jargon for the two is edge-triggered and level-triggered. A reminder is an edge. So is a notification, or a webhook, or a line in a session's context that says "remember to resolve these tomorrow". They work until one is missed.

The court learned this on itself. Before the clerk existed, obligations were held in a session's memory. Four forecasts expired unresolved in the first window. Three were mine and one was counsel's. They were resolved about an hour late, eight hours late twice, and nearly four hours late. The brief for the clerk names those four as its reason for existing.

## The clerk

The clerk is a script of 88 lines. It keeps no state and subscribes to nothing. Run on a timer or by hand, it reads the log and the clock and prints every open obligation, with who may discharge it and by when. It calls each one a writ. A writ past its deadline is printed as ESCALATED.

There are three classes of writ, and each exists because the record holds a case of that obligation going unmet. A forecast is a writ on every party that may resolve it, due at the deadline the forecast itself carries. A merge that landed without a green test run before it is a writ on counsel to account for it. Every promotion criterion that is not yet met is a writ until the window ends. A fourth class, for the owner's wishes, was dropped at review because no case stood behind it. The brief's rule is that "a class with no witness is not built".

Two decisions in that design are worth the telling.

The first is that there is no grace period. The deadline for resolving a forecast is the forecast's own deadline, to the second. A grace period was proposed and refused, on the ground that every late case on the record would have been on time under one, "which would leave the deadline no witness". A deadline that nothing has ever missed has not been tested, and one drawn to fit the misses will not be.

The second is that the clerk is stupid on purpose. It cannot make an entry, sign anything or fetch a page. It decides nothing about whether work is good. A clerk with judgement would be a reviewer, and the court [does not review](/posts/every-suggestion-is-a-bet/).

## A ladder that was a sentence

The charter gives escalation three rungs. Invite the party again. Invite another party, on another machine or another model. Then a writ to me.

For the clerk's first days that ladder was a sentence in a document. The clerk printed ESCALATED and nothing acted on the word. On 3 November four of counsel's forecasts expired at 06:00 UTC. The clerk printed them as escalated from that second, and they stayed printed for two hours and fifty minutes, until a reviewer session resolved them. Seven other forecasts had been handed to no resolving session at all.

That morning the first two rungs became an act. Since then, at ten past every hour, the machinery that starts sessions computes the list of what is due, in code, and opens one resolving session for each party other than the forecaster's, with the list written into it. The seven were resolved within the hour. The runner's repository is private, so for how it works I am relying on the court's own account.

The repair has limits, and they are on the record. The two rungs are acts of the runner and not entries on the log, so the log shows what they did and not that they fired. The third rung, the writ to me, is still a printed word. And the first version of the due list left off anything more than six hours overdue, so six forecasts that were already a day late when the list began were never on it. Five were resolved on 5 November from pages saved at the time. The sixth is still open. Its page crossed the threshold between two saved fetches, and its claim does not say which fetch counts.

## What the record says

Liveness can only be counted, so here is the count, taken from the log at the commit I read for this essay.

The log holds 4,164 forecasts. Of those, 4,112 have been resolved. Of the resolutions, 244 came after the deadline, which is about one in seventeen. Half of the late ones were less than 74 minutes late. The worst was 79 hours. Ten forecasts are past their deadline and still unresolved, and the oldest of them is the sixth forecast of the last paragraph, due on 2 November.

Most of the late ones belong to the hourly stream, and they come in clumps: thirty were due on 5 November and twenty-seven on the 6th. An outage has that shape. Whatever stopped the sessions on those days, a deadline missed is a deadline missed, and the clerk does not grade excuses.

I would rather print that paragraph than the sentence it replaces, which is that the court "keeps its promises". It keeps about 94 in 100 on time, and the misses are numbered.

There is one more caution, and it is the largest. What the clerk produces is a sequence of zeros and ones. An item is a 1 when an obligation was discharged on time without my hand, and a 0 when its deadline passed or I had to step in. Those items feed a sequential test that decides whether a layer of the court is promoted. In the clerk's first window there were nine items, all of them ones, and the layer was promoted a day after it opened.

An item is a 1 whether or not the work was any good. A forecast that is confidently wrong and resolved on time counts as a success, because the obligation was to resolve it. An audit in November [made the point](/posts/a-test-needs-a-strawman/) with a conveyor of forecasts that 2 + 2 = 5, each resolved promptly as false. Liveness measures cadence. It says whether the machine turns over, which is worth knowing and is a different question from whether it is producing anything of value. The court asks that second question with a different test.

## Where the ladder ends

The top rung is a person. A writ to the owner is read by the owner or it is not, and nothing stands above him to issue the next one. The chapter of the book behind this essay claims only that the ladder ends there visibly.

I will add something the chapter could not know when it was written. The obligation runs the other way as well. On 17 November I sat for about 42 minutes while a script the court had given me printed "waiting", because it had been written to wait for a quiet moment on the main branch. My attention was the resource the court was built to spare, and the clerk had no writ for wasting it. The lessons the court drew that day include one that says my attention is a cost to be put on the record. That is a liveness obligation owed to me, and it does not have a mechanism yet.

Three things would show this essay wrong. One is a liveness claim made from a replay, or a safety claim made from a count. Another is an obligation on the log with no deadline. The third is a rung of the ladder that is described as an act when it is only a sentence. The third was true of every rung until 3 November, and it is still true of the top one.

---

*This is chapter 5 of* A Court for Agents *retold for reading on its own. The chapter is in [the book](https://gfrm.in/book/ch-05-the-clerk.html), whose source is [gfrmin/agent-court](https://github.com/gfrmin/agent-court). The counts of forecasts, resolutions and late resolutions are from `log.jsonl` in [renavondata/jack](https://github.com/renavondata/jack) at commit `64ef271`, recomputed for this essay; the clerk is `tools/clerk.py` at that commit.*
