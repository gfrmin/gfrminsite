---
title: "Who Checks a Machine That Rewrites Itself?"
subtitle: "No person can read every change a self-improving system makes to itself. An old answer to an old version of the problem is a court: a ledger nobody can alter unnoticed, seals with limited powers, claims settled as bets by someone else, and one owner who keeps the decisions that cannot be undone. What one small working example has shown, and what it has not."
description: "A plain account, for readers with no programming, of how a machine allowed to change itself might be held to account without a human watching every change: jack, a research court with a ledger in ink, sealed powers, bets scored against what happens and a clerk who lists broken promises, with the numbers from its public record and the ways it could still be wrong."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-05T03:43:00+05:30
draft: false
categories: [essays, ai]
---

Anyone who reads about artificial intelligence will have met the claim that these systems will soon improve themselves. A program will propose changes to its own workings, test them and keep the ones that help, faster than any team of engineers. Whether that is near or far, the question it raises is older. If a machine is allowed to rewrite itself, who checks the rewriting? Nobody can read every change.

Human institutions met this problem long ago, with parties who could not be trusted to judge their own cause and could not be watched every minute. Their answer was not a better supervisor but a court: a record that cannot be quietly altered, officers whose powers are written down and limited, disputes settled by evidence, and a few grave decisions reserved to someone who answers for them. I set up [jack](https://github.com/renavondata/jack) to see whether that answer can be made to work for software. It has been running since 14 October 2026, and its record is public.

## A ledger in ink

Everything jack does is an entry in one file, and the file is a ledger in the old sense: entries are added at the bottom and never rubbed out. Each entry carries a short code computed from the exact text of the one before, a fingerprint that changes if a single character changes. Altering an old entry would break the fingerprint stored in the next, and so on down the page. A forger would have to rewrite everything after the forgery, and any earlier copy would expose it. By 4 December the ledger held 10,555 entries.

Each entry is also signed. Every party to the court holds a seal, a digital signature that only its holder can make and anyone can check, registered in the ledger with a list of the things it may be used for. This is the notary's principle: a seal that authenticates a document does not authorise its holder to do anything at all. The party that adds finished work to the system holds a seal good for that and little else. The builder and the reviewer, which are language models run in sessions, may propose changes, make forecasts and settle them. They cannot change the rules of the court, alter the program that decides whether an entry is valid, or grant powers to anyone. An entry signed with a seal that lacks the power it needs is refused by a checker of 450 lines, short enough for one person to read entire, and a second checker written separately in another programming language must agree with it.

## Every claim is a bet

Signatures establish who did what, not whether it was any good. A change to a program may look sound and be harmful, or look odd and be excellent, and a well-known result in the theory of computing says, in effect, that no general method can settle such questions by inspection. jack does not try. It treats every claim about the future as a bet, written down with a stated probability before the outcome is known and settled later against what happened.

The scoring is a bookmaker's, but stricter. A forecaster who says 95 per cent and is right gains a little; one who says 95 per cent and is wrong loses far more than one who had said 60 per cent. The instructions given to one of jack's forecasting sessions put it in a sentence: "one confident wrong call costs more than ten right ones earn." The score rewards saying what one actually believes.

The oldest rule of all applies: no one judges their own cause. A bet may not be settled by the party that made it, and the checker refuses any entry that tries. For bets about the world outside, the court's rules also require the settling party to file a saved copy of the page it read, with that copy's fingerprint. By 4 December the ledger held 4,194 bets, of which 4,130 had been settled, and not one by the party that made it.

Most are humble. Of the settled bets, 3,988 concern whether one of six datasets on a website publishing Hong Kong data was updated within a given hour. The page that answers them belongs to a data website the owner himself runs, and the book about jack records this as a weakness: the world that settles nearly all the bets is not one the parties are strangers to. The bets of the court's AI adviser (a separate model, called counsel, that drafts its rules) are mostly about the court's own progress and are settled from the court's own documents.

## A clerk who lists

Missed deadlines are the business of the clerk, a deliberately dull program that decides nothing. It reads the ledger and the clock, works out what is owed by whom and by when, and prints every open obligation with its deadline. The founding text gives a ladder for anything overdue: ask again, ask a different worker, then put it before the owner. Less is built than that suggests. Since 3 November the first two rungs have been run by a separate scheduler whose acts are not entries in the ledger, and the third is a word the clerk prints, ESCALATED, next to the owner's name.

An overdue promise is listed, and the list can be recomputed by anyone, but listing is not chasing. Of the 4,130 settled bets, 250 were settled after their deadline, about six in every hundred. Six bets due on 2 November were still open three days later; five were settled on 5 November and one is still open.

## The owner keeps what cannot be undone

What should such a system never decide for itself? jack's founding text borrows a principle from economics: price and score every act that can be reversed, and put a hard gate only before acts that cannot. A change to the rules of the court, to the checker, or to who holds which seal cannot be recalled in the same way, because everything after it is judged under it.

Those decisions are kept by one owner under one seal. Of the 10,555 entries, 84 bear it, among them 36 recorded decisions, 11 changes to the checker and the other protected programs and 5 amendments to its founding text. The other parties made the remaining 10,471. The builder proposed 638 changes, and the party that adds finished work added 1,067 pieces, each only after the court's automatic checks had passed.

## What it has not shown

jack is a research system, run by one person for seven weeks, mostly on one kind of question. The machine it is meant to judge does not exist yet. jack is built in stages, each with tests fixed before it opens, and the self-improving agent arrives only in the last. What is rewritten today is the court's own code, by models that cannot alter its rules or judge: a rehearsal of the real problem, not the problem itself.

The first three stages have passed. The next asks whether the bets are good, measured against a forecaster that knows only how often each kind of thing has happened before. On the hourly bets the answer was yes by a wide margin. On the score described above, where lower is better, the reviewer's 3,971 settled hourly bets average 0.300 against 0.692 for that running average (a forecaster who said 50 per cent every time would score 0.693), and the trial's own test of value was met by early November. The trial failed anyway, on a rule that forbade any repair under the owner's name off the record. A count of actions under his account on the site where the code is kept found nine. One was certainly his own; most of the rest were the court's own machinery acting through his account, which the count could not tell apart from him. But, as the book says, the comparison was so easy that a simple count kept separately for each dataset also wins it, so the result shows only that the forecasters learned the website's rhythm. A second trial was vetoed by the owner, and on 4 December the opening of a third was refused by the court's own automatic check. Counsel's 81 settled bets, meanwhile, score 0.729 against the running average's 0.722: no better than knowing how often such things had happened, and slightly worse.

The book names weaker joints too. On the hourly bets, the session that makes them and the session that settles them are the same model working under two seals, so the rule against settling one's own bet is kept to the letter and may be weaker in substance. No deliberately hostile party has been let loose inside the court. And the ledger sees nothing done on the machines the court runs on or anywhere else; the nine were found only by a separate count of actions under the owner's account on the site where the code is kept.

Two of the tests that would show the approach wrong were written down at the start. If the court wrote more than five entries about itself for every one about the world, it would be repeating the failure of the project before it. If the checker outgrew what one person can read, the claim that a human understands what judges the machine would fail. A third was added on 10 November, after the trial just described: if the court's statistics showed a stage improving while the owner's repairs rose over the same weeks, the measurement would be rewarding the wrong thing.

Nobody can watch every change a self-improving machine makes. What can be arranged is that every change is written where it cannot be altered unnoticed, made under a seal that limits it, judged by a checker it cannot edit, scored against what then happens, and listed when it falls overdue, while the few decisions that cannot be undone stay with someone who has to sign them. Whether that is enough is an empirical question, which jack tries to answer in public.

The construction is set out piece by piece in the book, [*A Court for Agents*](/book/). Why every claim must be a bet is argued in [Every Suggestion Is a Bet](/posts/every-suggestion-is-a-bet/), and the few rules a court of this kind cannot do without in [The Smallest Law](/posts/the-smallest-law/).

*Every figure here was counted from jack's public record as it stood on 4 December 2026 (version `e8165ab`).*
