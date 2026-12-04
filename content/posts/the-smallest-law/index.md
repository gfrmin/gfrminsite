---
title: "The Smallest Law"
subtitle: "An agent's instructions are rules of conduct, and a system that has only rules of conduct cannot say which rules are in force, cannot change them lawfully, and cannot settle a breach. A legal philosopher named the three rules that cure this in 1961. In jack they are 450 lines."
description: "What is the least law that can govern an agent? H. L. A. Hart's three secondary rules (recognition, change, adjudication), Coke's maxim from Dr Bonham's Case and Fuller's eight ways to fail to make law, each as a mechanism in jack's kernel and judge: a fixed order of checks, keys with powers, an amendment that waits, and a judge that reads the proposal as data. And what that law still lacks. An essay from A Court for Agents."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, decision-theory]
series: [a-court-for-agents]
series_order: 3
linkTitle: "Part 3: The Smallest Law"
---

In 1610 the College of Physicians fined Thomas Bonham for practising medicine in London without its licence, and stood to keep half the fine. Chief Justice Coke held the College's judgment void. The censors could not be judges, ministers and parties at once, he said, and no one may be a judge in his own cause. Lawyers have argued for four centuries about how far that decision reaches. Nobody argues with the maxim.

Now look at how a coding agent is governed. Its rules are a file of instructions, and it reads them itself. It decides whether what it is about to do falls under them. When it writes "all checks pass", that is its own verdict on its own work. Often it may edit the file. The agent is the College: judge, officer and party.

The usual response is to write better rules. This essay is about a different one, which is to ask what the smallest thing is that deserves to be called law, and to build that. I had to answer the question for [jack](https://github.com/renavondata/jack), the court I am building for an agent that will be allowed to change its own code. The answer was written in 1961, and in jack it comes to 450 lines of Python.

## Three defects, three rules

H. L. A. Hart asked in *The Concept of Law* what separates a legal system from a set of customs. Imagine a society that has only rules of conduct: do this, never do that. Hart said such a society suffers from three defects. It is uncertain, because when people disagree about what the rules are there is nothing to consult. It is static, because there is no way to make or unmake a rule on purpose. And it is inefficient, because there is nobody whose word settles whether a rule was broken.

The cure for each is a rule about rules. A rule of recognition says what counts as a rule of the system. Rules of change say who may alter the rules and how. Rules of adjudication say who decides a breach. Hart called these secondary rules, and held that with them a regime of custom becomes "indisputably a legal system".

A prompt is a regime of rules of conduct, and it has all three defects. Nobody can say which version of the instructions governed a given action. The file changes by an edit, with nothing recording who made it or from when it applies. And the party that settles a breach is the party accused.

jack's law at its founding is the three secondary rules and nothing else. It contains no rule about what a proposer may or may not do. That absence is deliberate, and I will come to its cost.

## Recognition: one function, in a fixed order

The court's record is a file of signed lines, each chained by hash to the one before. Recognition is the function that reads the file from the first line and returns either a count of valid entries or the first refusal. Each line faces the same checks in the same order. It must parse as canonical JSON and have exactly the seven members of an entry. Its timestamp must not run backwards. Its sequence number must be its position and its parent must be the hash of the line before. Its body must have the shape its type requires. Its signature must verify under a declared key, the key's holder must be the named proposer, and the key must hold the power to sign that type of entry.

There are fourteen reasons for refusal and the set is closed. The order of the checks is part of the law, because it decides which of two defects a line is refused for, and two independent checkers have to agree on the answer. The second checker is written in Go by a model from a different family, from the specification alone and without sight of the first. A proposal on which the two disagree is refused.

Two properties fall out of the order of the lines and need no rule of their own. The keys used to verify an entry are the keys as they stood before that entry took effect. So a key declared at line 200 cannot sign line 200, and a key revoked at line 217 remains good for everything it signed before. The law looks forward only, and it does so by construction. There is no site in the code that a change could touch to make later law reach back.

What recognition leaves out matters as much. It reads no clock, opens no file but the log, makes no network call and runs no model. It judges no merit. All the kernel knows about the world is that forecasts exist and are resolved once, by someone other than the forecaster.

## Change: keys, and a law that waits

Two things change in a system like this, namely who may act and what the law says.

Who may act is a key with a list of powers. The log began on 14 October with one key, mine, holding four powers. Other parties entered by declaration: a builder, a reviewer, counsel, and a herald whose key holds the power to merge and nothing else. At the commit I read for this essay there have been nineteen key entries, and three of them are revocations, made by declaring a key again with no powers. Everything a revoked key signed earlier stays valid, because each line was judged by the law before it.

This is the difference between law and instruction at its plainest. A party that does not hold the power to merge cannot merge. No sentence anywhere tells it that it must not. The checker does not consult the party's intentions or its understanding of its role. It looks at the signature.

The kernel refuses one kind of change outright. An entry that would leave no key holding the power to declare keys is rejected, because, as the specification puts it, "the power to declare keys, once lost, can be regained by no entry". Every other mistake can be repaired by a later entry, and that one cannot.

What the law says changes by amendment, and an amendment is two acts and a wait. First I sign a decision that names the amendment. Then I sign the amendment itself, which carries the hash of the charter with the new text appended, and a position in the log, later than its own, from which it takes force. Between the amendment and that position no change to the trusted code is lawful. The charter says it in six words: "the law changes, then the code."

Five amendments have gone through that path in the log's seven weeks. Three of them record their own price in their text, and two carry a forecast of whether the new clause will ever bite. That is Fuller's principle of constancy in the only form I know how to enforce. The law may change, but each change is an entry, and the rate is on the record.

The code that does the judging changes the same way. The kernel, the second checker, the judge and the workflows that run them are digested together. A push entry signed by my key names the digest it authorises, and a main branch whose digest matches no such entry fails its own check.

## Adjudication: the judge reads, and never runs

The checker decides validity. Some facts the law needs are not in the log, such as which files a proposal touched and whether the charter in the repository is the one the log promulgated. Those belong to the judge, which runs in continuous integration on every proposal.

The judge enforces Coke's maxim in three ways. It runs from the trunk, in a workflow that the proposal cannot alter. It extracts the trunk's checker from the trunk's commit and runs that, never a checked-out copy that a proposal might have changed. And it never executes the proposal's code. The proposal is data.

Its grounds for refusal are a short numbered list, fifteen at this commit, and the charter sets a standard for admitting any new one. A ground must be "decidable from git and the log alone", be "stated over powers and paths and never over a party's name", and refusing must cost the proposer "nothing but resubmission". That sentence keeps the judge from turning into a reviewer. A ground that assessed the quality of code would fail the first test, and one that favoured a particular model would fail the second.

One of the grounds deserves a mention, because it is how review ends. Each party may touch only certain paths. A builder may not alter the tests that judge its work. A reviewer may add tests and may not alter the code. Counsel may touch documents only. So a reviewer's finding cannot arrive as an opinion in a comment thread. It arrives as a test that the code fails, or it does not arrive. The charter's phrase is that review "ends by construction".

## Fuller's eight

Lon Fuller's *The Morality of Law* tells the story of a king, Rex, who fails to make law in eight different ways. His rules are not general, or are kept secret, or apply backwards. They cannot be understood, or they contradict one another, or they demand the impossible. They change every day. And, last, what his officials do bears no relation to what the rules say.

Read as a checklist for an agent's instructions, the eight are uncomfortable. Instructions are amended in the middle of a task and applied to work already done. They contradict one another across files. They ask for things that cannot be had together. The eighth failure is the worst, and Fuller called its opposite congruence: the rule as declared and the rule as applied should be the same rule. A prompt cannot have congruence, because the model that reads the rule is the party it binds.

jack keeps a file for that eighth principle. It lists each principle the court claims to hold, and beside each it names what enforces it, in one of two words, code or hand. At this commit there are nine rows. Seven read code. The two that read hand are the rule that no party acts except through signed entries, which sessions are trusted to keep, and the election of proposers, which has no test yet. The file is the court's own answer to the question of how much of its law is law.

## What the smallest law lacks

Here is the inventory.

There is no primary rule. Nothing in the kernel says what a proposer should or should not do. The charter's plan is that such rules enter as precedent, each from a real case, and each with two witnesses: an entry that breaks the rule, to prove the rule can fail, and one that keeps it, to prove it can be obeyed. The court's own index of rulings says of primary rules that "none has entered". Three of my rulings are indexed as cases, and each lists what enforces it. For several of their holdings the answer is the single word "nothing".

So the thesis that three secondary rules are enough to start with is still on trial, and for now the trial is going my way only in the weak sense that the court has not needed more. Much of the conduct that matters is governed where it always was, in briefs written in English.

One clause of the charter is law in waiting. It says that someone other than the owner checks the record: the head of the log is published on every push, and a monitor that I do not operate verifies that each head extends the last. That monitor is not built. The court's own list of gaps says so.

And the law says nothing yet about a promise that goes unkept. Every forecast on the log carries a deadline, and none of these three rules notices when one passes. Each refuses a bad entry when it arrives. None can say that a good entry failed to arrive. That takes a different kind of mechanism, which is the subject of the next essay in this series.

What I claim for the smallest law is narrow. What exists is the three rules, held by a kernel a person can read in an afternoon. The record shows who used them: of 10,492 entries on the log, my key signed 83. The rest were signed by parties who cannot change the checker that admitted them. What the law lacks is written down as lacking, in the court's own files.

---

*This is chapter 4 of* A Court for Agents *retold for reading on its own. The chapter, with the table of checks line by line and every push resolved to its commit, is in [the book](https://gfrm.in/book/ch-04-the-smallest-law.html), whose source is [gfrmin/agent-court](https://github.com/gfrmin/agent-court). Counts are from [renavondata/jack](https://github.com/renavondata/jack) at commit `64ef271`, recomputed for this essay; quotations are from `CHARTER.md`, `SPEC.md` and `transcripts/CASES.md` at that commit.*
