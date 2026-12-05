---
title: "Seventeen Drafts"
subtitle: "An adviser model said a specification was finished at its fourth draft. Two models from other families then read it cold, draft after draft, and it passed them both only at the seventeenth. Each of them passed a draft that contained a fault the other then found."
description: "If one model writes and a model reviews, how far should either be believed when it says done? One record from jack, a court for a self-modifying agent: a patch to its specification declared finished at draft four, read cold by models from two other families while thirteen more drafts were committed in under five hours, and passed by both only at draft seventeen, with each reader passing a draft that contained a fault the other then found. What the second reader caught, what the readers said of the requests, and what the patch cost the one person who has to read it."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-05T03:28:00+05:30
draft: false
categories: [essays, ai, decision-theory]
series: [coding-agents]
series_order: 11
linkTitle: "Part 11: Seventeen Drafts"
---

Most people who build with language models now work the same way. One model writes the code or the document; the same model, or a second one, reviews it; and at some point one of them says the work is done. The difficulty is familiar to anyone who has tried it. A model will say that a thing is finished, correct and complete with exactly the fluency it uses when the thing is none of those, and a reviewer of the same make tends to agree with it. The practical question is what a "done" is worth, and whether a second reviewer, or a different kind of reviewer, changes the answer.

I have one clean record of it. On 17 November the model that drafts texts for my court told me that a patch to the court's specification was finished, and that it closed the ways round the judge's new ground for refusal. That was the fourth draft. Two models from other families were then asked to read the patch from scratch: eighteen requests for a cold read between them, fifteen of which ended in a verdict. Meanwhile it went through thirteen more drafts, the last committed four hours and forty-eight minutes after the fourth. The first draft that both of them passed was the seventeenth. Along the way each reader passed a draft that contained a real fault the other then found.

## The arrangement

The court is [jack](https://github.com/renavondata/jack), which I am building to govern an agent that will one day change its own code. It keeps a signed, append-only log of everything that happens, runs a small judge over that log, and gives each party (among them a builder, a reviewer, an adviser, and me) only the powers its key carries. Its rules are written down in a specification, a text of 6,575 words that the code must implement and the judge enforces. Accepted changes reach the main branch, which the court calls the trunk.

The patch concerned the most sensitive act in the system: the push by which new trusted code is installed, which under the specification only I can make. The patch had to say what that push checks, so that the code which arrives is exactly the code a reviewer read, built to a text I have read, with nothing added on the way.

The drafter was counsel, the court's adviser, a session of one of Anthropic's Claude models. In jack a text of this kind is not proposed until it has been read cold. A cold read is a review by a session of a model from another family (another company's model, trained on its own recipe), which is given the text and a list of questions. It must end with a single line that says `VERDICT: PASS` or `VERDICT: FAIL`. A finding that would stop the text is called a block; a smaller one is a fix; an observation that asks for nothing is a note.

There were two readers, which the court calls sol and argon. Sol is OpenAI's `gpt-6.1-sol` and argon is Google's `gemini-4-argon`. Readers from another family cost enough that I use them sparingly, as [part 7](/posts/the-third-knock/) admitted. Over the 17th and 18th they were not spared. Earlier on the 17th I had complained that counsel was working in sittings hours apart ("What else are you doing??"), and counsel had changed its practice within the hour: no gaps, and a reader set to work whenever a text was ready. The result is a record of eighteen requests for a cold read of one text, fifteen of which ended in a verdict, while thirteen drafts were committed in under five hours.

## Five hours

The third draft had been on the main branch for ten days. Read cold by sol against the current code, it failed.

The fourth draft was the one I was told was finished. Sol failed it. The push's party check, which establishes who had done what, read a line of text in a commit message, which anybody can write. A protected text could reach the main branch by a route the patch had not closed. One ground for refusal needed a fetch from the network, and the court's charter allows the judge only grounds that can be decided from the repository and the log. And the list of texts I was to read before any code was written had been drawn up by the drafter itself.

Drafts five to ten were each read by sol and each failed, on less each time. The seventh failed on one construction: a clean merge that combines the trunk's changes and a proposal's changes to one protected file into bytes that no review ever saw. The eighth closed that and failed on the same construction across a renamed file.

At that point, in the words of counsel's record, "Counsel then stopped answering cases". The ninth draft made no attempt to list the ways a merge could produce unreviewed bytes. It refused any proposal that does not descend from the head of the trunk, so that a merge leaves exactly the tree that was judged. Sol found that the new rule held, and failed the draft on the existing push command instead, which checked one commit and then moved the trunk. The tenth failed because a branch's tests run inside my own repository, and could leave a hook behind (a script git runs on its own at set moments) or move a branch pointer after the checks had passed.

The eleventh draft answered that, and it also conceded something. It states that no command is safe from code that its own check runs, and that the control for that is the code read, a review of every byte by a reader from another family, together with a sandboxed check that this stage does not have. Sol passed it, with no block and no fix. It reported that it had tried the attacks on the delivered tree and on ancestry against the final checks and found none.

Then the second family read the same bytes. Argon's first attempt ended with an empty final message and no verdict. Its second, with a shorter request, failed the draft with two blocks and five fixes. One block was that a pinned test (a test the court fixes so that later code must keep passing it) committed after the reviewed tree could pass all eight of the push's checks, so long as the review named its hash. The other was in the patch's own wording. A phrase meant to shut every other route ("in no other way") had also left in place an old gate that the patch's new reviews could not satisfy, so the court's next opening push (the one that opens a new stage of work) would have been refused. Sol had passed the eleventh draft and found neither.

The twelfth draft went back to sol, which found that each of argon's points had been answered, and failed it on two fixes of its own. The thirteenth went to argon, which printed its answers to two questions and stopped in the middle of the third. The fourteenth failed with argon on two blocks. The fifteenth passed argon with one fix, which asked for an exact grammar for some lines printed by the court's clerk, the program that reads the log and says what is owed. The sixteenth added that grammar "and nothing else", and sol failed it: one of the checks admitted a case that a worked example and a summary sentence both said it always refused. Since the sixteenth changed nothing but the grammar, that contradiction was already in the fifteenth draft that argon had passed.

The seventeenth draft corrected the examples and added one admission, that the checks do not establish the intermediate versions of code and pins on the way. Argon passed it and found nothing; sol passed it, with every finding a note. That draft had been committed at 02:45 UTC on the 18th, four hours and forty-eight minutes after the "finished" fourth. The record says: "So two families have passed the patch at the same bytes."

## What the record supports

**Neither reader dominates.** Twice the two families disagreed about the same substance, once in each direction. Sol passed the eleventh draft and argon found two blocks in it. Argon passed the fifteenth, and sol found a contradiction that the fifteenth already contained. A court with only sol would have stopped at the eleventh draft; a court with only argon, starting later, might have stopped at the fifteenth. Either would hold a recorded verdict of pass. This is the argument of [part 9](/posts/the-proof-is-cheap/), that a room of reviewers of one make is "mostly one opinion repeated" and that the remedy is reviewers that differ, here with two instances on the record.

**The drafter's "done" was belief, not reading.** Counsel's own account of its errors in those hours says that in drafts four to ten it "more than once described what the verbs and the judge do from its own belief rather than from their code", each such error "found by a reader and not by counsel". This is the failure the opening paragraph described, caught in writing. The drafter did not lie. It wrote confident prose about what a program does, and the program did something else. Only a reader that went and looked could tell the difference.

**Structure works where cases do not.** Drafts seven and eight were the same hole found twice. A reviewer that keeps returning with one more instance is saying that the rule has the wrong shape. The drafter changed the shape at the ninth draft, two drafts after the first sign.

**The readers audited the request.** Argon reported two faults in counsel's request at the eleventh draft: it misquoted the draft, and its questions named the failure modes to look for. At the fourteenth it objected again, to a question that asserted there was both a push wrongly passed and a push wrongly refused, and to an instruction to "Name the case", as if a disagreement already existed. Sol made the same kind of objection at the sixteenth. In the record's summary of its report, "'the cheapest way' presupposes a bypass". A reviewer told where to look will look there, and a reviewer asked for the cheapest bypass is primed to produce one, or to report that the named ones are closed. Part 9 described a prompt that tells a prover a proof exists. The same move made on a reviewer can bend its verdict, and here both reviewers objected to it in their reports (rows 72 and 73). Counsel's requests since then ask and allow the answer "none".

**No verdict, no read.** Of argon's seven attempts, three ended without a verdict line: its only one on the fifth draft, its first on the eleventh, and its only one on the thirteenth. One ran nineteen minutes and reported nothing, because the request had sent it to read whole rows of a long file. The court's rule is strict: a read that does not end in a verdict was not a read, however much it printed. Of the one that stopped in mid-answer the record adds: "What it printed is used all the same." The block it had printed was a real one, and the fourteenth draft answered it. The two halves of that practice fit together. A finding is information whatever its source; a pass is a verdict the court acts on, and half a verdict is none.

## The bill

The fourth draft was 3,669 words by counsel's count, 3,700 by a plain count. By the eleventh, the record says, it was about 7,500, "and his read of it has grown with it". By a plain word count of the file on counsel's branch, the seventeenth is 11,034 words, three times the fourth and longer than the 6,575-word specification it amends. Every answered finding added text, and the charter requires that code be written only to a text I have read. So each improvement the readers bought was paid for in the one resource the court exists to save, which is the attention of its single human reader.

The machine side of the bill was small by comparison: eighteen requests for a reading from the fourth draft on, made while thirteen drafts were committed in under five hours. The human side has not yet been paid. After seventeen drafts the patch was still not law. It was one of six texts waiting for my read, and three of the others had not yet been read cold.

There is no obvious rate of exchange between the two. A specification three times the length that two families have not broken is worth more than one of 3,669 words that the first reader breaks at its first reading. It is also less likely to be read with care by its only human reader, and reading with care is the reason the rule exists. Part 7 met the same tension from the other side, in a brief whose revisions, adding words to satisfy one reader, gave the next more to fault.

## What it does not show

It is one text over five hours. There is no control arm. Sol failed eight drafts in a row before it passed one, so a fresh reading by the same family also finds new things, and the record cannot fully separate "a different family" from "another look". What it has is the two disagreements, and two is a small number.

Nor does a pass from two families make the patch correct. Three families have now agreed on those bytes, counting the drafter's, and the families are not independent: all three very probably learned from much the same writing about software. The eleventh draft's concession stands at the seventeenth. The check cannot protect itself from the code it runs.

The plainest thing those five hours show is about confidence. Counsel said at the fourth draft that the text was finished. Sol's verdict at the eleventh was pass, and so was argon's at the fifteenth. Each of the three was wrong by the standard that the next reading applied. None of them cost its author anything, because none was a forecast. Had the drafter been required to put a probability on "the next cold read passes", and been scored on it as the court scores its other forecasts, there would be a number for what its "done" is worth, in place of an anecdote.

---

*The court is [jack](https://github.com/renavondata/jack), and the book about it is [A Court for Agents](/book/). The account is from rows 70 to 73 of `transcripts/COUNSEL-OPEN.md` at commit `64ef271`, which is counsel's own record of those hours. Times are UTC, the court's clock. Word counts and commit times are of `transcripts/SPEC-PATCH-c2c-2-draft.md` on jack's branch `counsel/c2c-2-spec-v4`, from the fourth draft at commit `800f0294` to the seventeenth at `161563e0`.*
