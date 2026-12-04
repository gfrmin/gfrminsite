---
title: "Only the Irreversible Gets a Gate"
subtitle: "An agent that asks permission for everything trains its owner to stop reading. A result from 1974 says where the permissions belong. My court kept to it through five amendments of its own law, and wrote down in the sixth that it had not."
description: "Where human approval belongs in a system of agents: Arrow and Fisher's quasi-option value and its converse, that a gate before a reversible act buys only delay. What that made of the owner's reserved acts in jack, how the court amends its own charter by two entries and a wait, what forced each of six amendments, and the sixth, which was tried once as a mechanical rule and stopped, then entered in four minutes as an act of the owner's discretion, with its departures from principle listed in its own text."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, decision-theory]
series: [a-court-for-agents]
series_order: 7
linkTitle: "Part 7: Only the Irreversible Gets a Gate"
---

Most tools that run an agent ask for a person's permission in one of two ways. The person approves every command, or the person approves none. The first wears out in an afternoon. By the fortieth request the hand moves before the eyes have read, and an approval given by reflex protects nothing. The second is quicker, and it ends with a deleted directory.

The system I ran before [jack](https://github.com/renavondata/jack) managed both failures at once. Jack's charter records it as finding F5: "Force-push and deletion of every branch but master, and all tags, were ungated until 13 October, while STATUS bookkeeping blocked merges". Any session with access could have overwritten or deleted every tag and every branch but the trunk. In the same week a change to working code went through three rounds of review over how a status file cited a test run. Over four days I made 88 decisions and 121 repairs, and got 24 merges for them.

So the first question for the next court was where a gate belongs. There is a result about that, and it is half a century old.

## The result

Arrow and Fisher (1974) considered a piece of wild land that could be developed. Developing it cannot be undone, and preserving it can. More will be known next year about what each is worth. They showed that the usual calculation of expected value, made today, overstates the case for developing. It leaves out what is lost when next year's knowledge arrives and can no longer be acted on. They called the difference quasi-option value. Claude Henry proved the same effect independently in the same year.

The court leans on the converse, which is an inference from the result and not the authors' own. An act that can be undone at no cost loses nothing by going first. No knowledge is worth waiting for, since the act can be reversed when the knowledge comes. A gate in front of such an act buys delay and nothing else.

The charter makes this its fourth maxim: "Decide by expected value; forbid only the irreversible". It goes on: "Reversible acts are priced and scored, never blocked. Hard gates stand only before effects that cannot be undone".

One caution. Arrow and Fisher priced irreversibility. They did not forbid it. The hard gate is my policy, placed where I could not put a bound on the price.

## What it made of my job

Five kinds of entry need my key. They are the genesis of the log, the declaration or revocation of a key, an amendment to the charter, a push of trusted code, and a decision, which covers promotions, vetoes and grants. Between them they settle who may act, what the judge is and what the law says.

Everything else goes without me. The log holds 1,076 proposals and 1,069 merges. A proposal that the judge refuses is escalated to nobody. In the charter's words, refusing "costs the proposer nothing but resubmission". The merges are signed by a key that holds one power.

Of 10,492 entries, my key signed 83.

The court's own table of what enforces what has a row for this. Its principle reads "keys, pushes, settings gated by the sovereign", and its enforcer is code: the keys, and the platform's rulesets.

## Changing the law

The act most in need of a gate is a change to the rules themselves. In jack it takes two entries and a wait. First a decision of kind `transmute` names the amendment. The word is Peter Suber's, from his study of rules that amend themselves: an entrenched rule is first made changeable, as a separate act. Then the `amend` entry carries a hash of the whole charter with the new text appended, and a height in the log above its own position. The amendment is in force from that height and never reaches back over earlier entries. No push of trusted code is lawful between the two.

A constitution that has never been amended has not been tested. This one was amended five times in its first seventeen days. Each time something specific forced it.

1. The first build carried a language for writing rules, and no case yet needed a rule. The language was cut.
2. My own acts became entries on the log, and the amendment path itself was set down.
3. The build was reordered, so that the part which chases deadlines would be built against a real deadline.
4. The charter's statistics were wrong. As written, the promotion test started afresh at each new window, "which is *k* draws at one bound".
5. A window meant as a maximum had been written as a fixed term. The amendment went in on 30 October. I promoted that window the next day, and the one after it the day after that.

Three of the five take something away. Two of them carry a bet on whether they will ever matter. Counsel, the court's adviser, put 0.5 on the fourth refusing or forcing something by 26 January 2027, and 0.65 on the fifth being cited or refusing an act by 29 December. Both bets are open.

## The sixth, twice

The sixth amendment was attempted on 5 November and abandoned the same evening. A different clause under the same number went in seventeen days later.

On 5 November the window then running had a criterion it could no longer meet. The criterion counted repairs made off the log, and the count was past recovery. A builder's draft of the status tool printed it plainly: "criterion 7 cannot hold". The window would nevertheless run to the 17th. A session outside the court proposed the obvious amendment, which was that a window ends once a pre-stated criterion can no longer hold.

I ruled for it at 16:33 and supplied seven principles as its reasons. Two matter here. The third says "a lawful pause with zero option value is a defect by maxim 4, and its days are counted". The fifth says "The sovereign's reserved acts are the irreversible and the change entry", and that executing a mechanical fact by veto is not one of them. A failed window should be ended by the record. It should not need me.

Three cold reads by other models failed the drafts in turn, and two of their findings changed the arithmetic. The test for the new clause would not fit in the fifteen lines of code left under that window's cap. And a fix entered at the boundary would be classed as a permanent repair by the code of the window that followed. Counsel put the chance of the next window opening before 12 November at about 0.2 and recommended stopping. At 20:28 I wrote: "Stop. C2a ends on the 17th." I also asked for the cost to be recorded, in reads and hours. From the forwarded proposal to the stop was four hours and twenty minutes.

By 18 November the next window could no longer be promoted either, and I vetoed it. The veto settled that the window had failed, and it ended nothing, because the fifth amendment names two ends for a window: its stated end, and a promotion. So until 30 November the window held every bar its brief set, "no second push inside the window" among them. And there was a push that I had already ruled should happen, the one that moves the arithmetic of promotion [under the judge's protection](/posts/keys-not-instructions/). In the amendment's words it had "no lawful place". That was twelve days of the pause my third principle calls a defect.

The mechanical clause of 5 November was still unbuilt. So the sixth amendment, as entered, is another clause: "A vetoed window ends." It needed no code. Its text says "Nothing must be built for it to bind".

It is also contrary to my fifth principle, and it says that too, in a paragraph headed with what it departs from: "Here his veto ends a window, and the end is his act, not the record's." Three more departures follow. The court's working rule was that nothing enters the charter until it has lived in a brief and refused or decided an act. Counsel had undertaken to build a procedure for amendments before any sixth amendment, and the text says that undertaking "is not met". And the court's runbook puts an amendment's mechanism on the trunk before the amendment.

Two models of other families read the fourth draft cold, and both passed it. My grant on the log says that I read the text at its hash and "approved it unchanged", and that "I depart, for this one clause" from each of those things. On 22 November the transmutation was entered at 11:40, the amendment at 11:42 and a second veto at 11:44. The push followed at 18:16. Counsel had put 0.7 on its landing before the 30th, and that bet resolved yes.

By my own principles the first clause was the right one. The record ends the window and nobody's judgement is spent. It was stopped because it needed code, and the code needed room and readers that the day did not have. The second clause is the wrong one by the same principles, since it makes my discretion the mechanism. It took four minutes on the log, because discretion needs no code.

I think that is the general hazard. The owner's judgement is always the cheapest patch, and every such patch is an approval of the kind the court was built to stop needing. What this one has in its favour is the way it was entered. It is an exception with its departures listed and a forecast staked on it, and the mechanical clause is still owed under another number.

## Law that cannot leave

Half of this design does not exist yet. The charter has a rule for shedding law. "Law should not outlive its necessity", it says, and it cites Jefferson's letter to Madison of 6 September 1789, the one which holds that "the earth belongs in usufruct to the living". A rule whose every violation the rest of the law already rejects is to lapse unless somebody defends it, and "since the test and the defence are both entries, lapse costs Guy nothing". The rule has never run. It applies to rules that enter from cases, and [none has entered](/posts/the-smallest-law/).

Amendments, meanwhile, only append. The charter was about 4,100 words before its first amendment and is about 7,600 now. My seventh principle of 5 November said that the maxims should govern the charter's procedural clauses, "and today they do not, because every amendment overrides earlier text". That ranking has not been written. So the law can grow and can override itself, and it cannot yet shrink.

## For anyone placing approvals

I would carry three things to any arrangement of agents. Sort the acts by whether they can be undone, and not by how alarming they look. Put a person in front of the ones that cannot, and make everything else cheap to refuse and cheap to try again. Then count what the person does. If most of the count is repairs, the gates are in the wrong places.

The sixth amendment adds a fourth. When the person's judgement is the quickest fix, record it as a fix, and say which rule it stands in for.

---

*This is chapter 9 of* A Court for Agents *retold for reading on its own. The chapter is in [the book](https://gfrm.in/book/ch-09-the-law-changes-under-itself.html), whose source is [gfrmin/agent-court](https://github.com/gfrmin/agent-court). The sixth amendment is later than the chapter. Its text, the papers of 5 November and the entries cited are from [renavondata/jack](https://github.com/renavondata/jack) at commit `64ef271`.*
