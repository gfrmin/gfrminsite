---
title: "A Test Needs a Strawman"
subtitle: "The test of whether my court's forecasters were worth anything stood at 7.6 × 10³², against a threshold of 20. A table of six numbers that reads nothing scored 2.9 × 10³¹ on the same record. An audit then found that a system with no skill passes nine of my twenty-eight promotion tests."
description: "jack's value test compared its forecasters with a base rate pooled over six datasets, and passed by thirty-one orders of magnitude. A fixed lookup table passes it too. What an audit of every promotion criterion found (11 sound, 8 narrow, 9 empty), why a valid sequential test can still measure nothing, and the rule that came out of it: a criterion names the no-skill systems that must fail it, as a pin names its mutant."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, decision-theory]
series: [coding-agents]
series_order: 10
linkTitle: "Part 10: A Test Needs a Strawman"
---

On 17 November the test that was meant to show that my court's forecasters know something about the world read 7.6 × 10³². It passes at 20. That evening I learned that a table of six numbers, written once and never changed, scores 2.9 × 10³¹ on the same record.

The court is [jack](https://github.com/renavondata/jack). It is the judge I am building for an agent that will be allowed to change its own code, and for now it governs the model sessions that build it. It is promoted one layer at a time. A layer is promoted only when criteria written down before its window opened are met on a signed log. One of those criteria asks the question the whole design depends on: are the forecasts on the log worth more than knowing nothing?

For three weeks the answer looked like the strongest number I had. This essay is about how it came to mean almost nothing, why nobody cheated, and the rule I should have had from the start.

## The test

Every hour a session forecasts, for each of six public dataset pages, whether the page will show an update inside the coming hour. A session under another party's key resolves each forecast afterwards from a saved and hashed copy of the page. The forecasts are probabilities and they are scored by log-loss.

The test is a bet, in the manner of Ville and of Shafer and Vovk. Start with one unit of wealth. On each event, stake a fraction of it on the proposition that a mixture of the court's forecasters will score better than a base-rate forecaster. If the forecasters are in truth no better than the base rate, the wealth is unlikely ever to reach 20, and that holds at whatever moment you choose to look. So wealth of 20 rejects "no better than the base rate" at the 5% level, with no fixed sample size and no penalty for peeking. I can read it when I wake up.

The base rate is Laplace's rule over every forecast of that kind already resolved. It is one rate, pooled over the six datasets.

When the second window for this layer opened on 17 November, the record held 1,524 scored events. The wealth had crossed 20 at the fifty-third and stood at 7.6 × 10³².

## What a table can do

That day I had sent counsel, the Claude session that advises me and drafts the court's papers, another agent's account of the principal–agent problem, and asked that the literature be read. One of the papers was Henzi and Ziegel's of 2022 on testing forecasters sequentially. Reading it against my own brief, counsel ran the obvious rivals over the same 1,524 events.

| Forecaster | Against | Wealth | Crossed 20 at event |
| --- | --- | --- | --- |
| The court's mixture | pooled base rate | \(7.6 \times 10^{32}\) | 53 |
| Each dataset's own past frequency | pooled base rate | \(2.0 \times 10^{33}\) | 50 |
| "Repeat the dataset's last outcome", at 0.9 or 0.1 | pooled base rate | \(10^{26}\) | 63 |
| The court's mixture | each dataset's own past frequency | \(0.9\) | never |

The second row is a rule with no model in it. It counts how often each page has updated so far and says that. It beat my forecasters. The fourth row is the comparison that mattered, and there the wealth is below the unit it started with.

The mean log-losses say the same thing in plainer terms. The pooled base rate scored 0.692. A coin scores ln 2, which is 0.693. The per-dataset frequency scored 0.295 and the court's mixture 0.299.

The cause takes one sentence. Three of the six datasets update every hour and three update once a day. Pool them and the rate is about a half, so the null hypothesis was a coin, and anything that knows which page is which will beat a coin without limit. Counsel's summary: "the criterion shows that the forecasters know which dataset is which, and nothing more."

There was a second deflation behind the first. The stream issues eighteen forecasts at a sitting, and the product of 1,524 bets is a valid test only if outcomes issued together are independent given the past. Counsel recomputed with one bet per sitting and no such assumption. The wealth was 32, over 85 sittings. Allowing for sittings that overlap, with two or three lag classes averaged, it was 3.4 or 1.8.

Either correction alone removes almost all of the number. Against an opponent that knows the datasets, nothing is left. Against the coin, counted a sitting at a time, what is left is 32, or about 2 to 3 once overlapping sittings are allowed for.

## It was written down

I cannot say that nobody warned me. The brief for this layer chose those six datasets "for their *cadence*", and said why: "cadence is exactly the knowledge a forecaster can have that the null does not". It refused a finer comparison on principle: "a base rate per dataset or per venue would be a model, and a model is an entrant, not the null."

That ruling is defensible. The null should be dumb, and anything cleverer should compete as a forecaster and be scored like one. But no such entrant was ever entered. The principle left a seat for the strawman and nobody sat in it.

A reader from another model family then read the brief cold, as the court requires, and found exactly this. Its finding said the choice "makes the test potentially easy and its conclusion narrow", and it was recorded as an obligation. Nothing carried the obligation forward. It was a sentence in a review, and a sentence in a review binds nobody.

None of this is new. In 1884 Sergeant John Finley of the US Army Signal Corps reported that his tornado forecasts had been right 96.6% of the time. Within months G. K. Gilbert pointed out that a man who never forecast a tornado would have been right 98.2% of the time on the same record. Forecasters have scored themselves against climatology and persistence ever since. "Repeat the last outcome" is persistence. I knew that history and built a test without it.

## Twenty-eight criteria

I asked that we learn every lesson in it. Counsel undertook the obvious next step: if one criterion could be passed by a table, check the rest. It asked a reader from OpenAI's family, with read access and no key, to go through every promotion criterion of the two windows then standing and of the next one in draft. For each it was to name the weakest system that passes the criterion without skill, say whether the criterion's own tests would catch that system, and class the criterion as sound, narrow or empty.

The read took eleven minutes. Of 28 criteria it found 11 sound, 8 narrow and 9 empty. Its constructions are worth having by name.

**The fixed table.** State 0.9 for the three hourly datasets and 0.1 for the three daily ones, before each deadline. "Read no page, run no model, learn nothing." Replayed over the record with every probability replaced, the court's own unchanged tool gives 2.9498766 × 10³¹ and crosses 20 at event 53.

**The conveyor of wrong answers.** The liveness test counts a piece of work as a success when it is resolved on time without my hand. So forecast that 2 + 2 = 5, have another party resolve it false with evidence, and have the merge land before the deadline. Every batch is a success. Nine of them cross 20.

**Padding.** The court limits how much it may write about itself for each entry it writes about the world. Entries are typed as "about the world" by their label. So add forecasts of an invented type at even odds, with deadlines beyond the window, and never answer them.

**The empty file.** The criterion that I made no repairs by hand reads a table of my acts. A file holding only the header row has no rows, and so no repairs.

**The mention.** An overdue undertaking of counsel's is discharged by an entry that names its identifier. Nothing checks that the entry delivers what was owed.

Among the narrow ones: the criterion that the two independent checkers agree on "the committed seeds" is met by a run that samples 300 of them. The file holds 100,000.

Nobody did any of this. The forecasters read the pages. No one padded the ratio or filed an empty table. The audit is about what the tests can tell apart, which is a property of the tests. It is the same shape as the fifty vacuous answers in [part 9](/posts/the-proof-is-cheap/): a filter that honest work and empty work pass alike, with nobody gaming anything.

The audit had a second column, and it cut the other way. For each criterion it asked whether an accident outside every party's control could leave it unmet for good. For one, the answer was already on the record. The criterion that the court's scope was "unchanged since the opening" had been coded to walk every ancestor of the main branch. A branch cut eight minutes before the opening was merged forty-two minutes after it, and from that moment no later commit could read as met. The window never promoted. The entry I signed for it on 4 December says the test "walked every ancestor of main, and a branch cut before the opening was merged after it".

So in one window I had a test that a table passes and a test that honest work could not.

## The rule

jack already had the right discipline for code. A test there is called a pin, and it counts only once it has been seen to fail. Every pin is filed with a mutant, a deliberately broken version of the code that the pin must reject, and with a twin that it must pass. [Part 8](/posts/rules-that-bind/) is about the same idea in another repository. I had that rule for assertions about code and nothing like it for assertions about evidence.

Counsel put the lesson in one line, and I cannot improve on it: "A criterion needs a strawman as a pin needs a mutant: each criterion names the no-skill systems that must fail it, the court's code runs them, and a brief whose strawman passes is refused at its gate."

Two more lessons go with it. "The drafter does not set his own bar: the reader names the weakest system that passes each criterion." And: "A reader's obligation is a writ, not a sentence in a review." The first is why the audit went to another family of model. The second is why the warning of three weeks earlier did nothing.

What strikes me most is where my confidence came from. The arithmetic of the test was right. The stakes were fixed before each outcome, the wealth was computed in exact fractions, and Ville's inequality held at every stopping time. The test rejected its null hypothesis correctly, since my forecasters are better than a coin by any margin you like. Validity is a property of the inference from the null. It says nothing about whether the null was worth rejecting. I had spent my care on the half of the problem that has theorems.

## What it did not change

The audit's first paragraph says what it is: "It binds nothing and changes no window: open and frozen windows are judged as written." Criterion 5 read met that evening, and the audit did not change that. This is deliberate. A court that drops a test in the middle of a window, after seeing the numbers, has moved the goalposts, and it does not matter that the move is an improvement. The charter requires "the same statistic under the same null" from one window to the next, and I ruled that a criterion leaves only by the court's amendment procedure. So the third brief for this layer, which I read on 24 November, carries the audited statistics and thresholds unchanged. It says of itself that it "adds no test that a system with no skill passes, and promotes C2a on no better evidence than the second brief would have."

I think that is the right price, and it is a real one. For some weeks the court runs a test it knows to be empty, because the alternative is a judge that edits its own criteria when they embarrass it. The three lessons are not law yet either. The record says so in two words: "None is law."

The practical upshot does not need a court. Before you believe that an agent, a model or a harness passed something, ask three questions. What is the laziest thing that also passes? Who chose that laziest thing, the person who wrote the test or someone else? And is it run every time, by the judge's own code, on the same record? If the answers are "I do not know", "I did" and "no", then what you have is the number I had on 17 November.

---

*The court is [jack](https://github.com/renavondata/jack), and the book about it is [A Court for Agents](/book/), whose [chapter 6](https://gfrm.in/book/ch-06-testing-by-betting.html) sets out the betting test. The figures in the table are counsel's computation at jack commit `6c0566c3`, recorded in row 68 of `transcripts/COUNSEL-OPEN.md`. The audit is `transcripts/AUDIT-criteria-20261117.md`. The log was read at commit `64ef271`.*
