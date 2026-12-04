---
title: "Seventeen Drafts"
subtitle: "My court's adviser told me a specification was finished. It was the fourth draft. Two models from other families read the patch cold nineteen times before the next morning, and it passed them both at the seventeenth draft. Each of them passed a draft that the other failed."
description: "A record of one night's review in jack: a patch to the court's specification, drafted by one model family and read cold by two others until both passed the same bytes. What the second reader found that the first had passed, why the drafter stopped answering cases and changed the structure, how the readers objected to leading questions in their own instructions, and what the reads cost the one person who has to read the result."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-04
draft: true
categories: [essays, ai, decision-theory]
series: [coding-agents]
series_order: 11
linkTitle: "Part 11: Seventeen Drafts"
---

On 17 November the adviser to my court told me that a patch to its specification was finished, and that it closed the ways round the judge. That was the fourth draft. By the next morning there had been seventeen, and nineteen readings by two models that had not written it. The seventeenth was the first that both of them passed.

I have argued in this series that [checkers which share a model](/posts/the-proof-is-cheap/) are mostly one opinion repeated, and that the remedy is reviewers that differ. That was an argument from principle. This essay is the record of one night on which the principle was tested, in [jack](https://github.com/renavondata/jack), the court I am building for an agent that will change its own code. The record is kinder to the principle than to the drafter.

## The arrangement

The text was a patch to the court's specification. It governs the most sensitive act in the system, which is the push by which I install new trusted code. The patch had to say what that push checks, so that the code which arrives is exactly the code a reviewer read, built to a text I have read, with nothing added on the way.

The drafter was counsel, a Claude session. In jack a text of this kind is not proposed until it has been read cold. A cold reader is a session of another model family, with read access and no signing key, which is given the text and a request and nothing of the drafter's reasoning. It must end with a line that says pass or fail. A finding that would stop the text is called a block. A smaller one is a fix.

There were two readers, which the court calls sol and argon. One is a model of OpenAI's and the other of Google's. I ration them, for the reason [part 7](/posts/the-third-knock/) gave: they are dear.

## The night

The third draft had been on the main branch for ten days. Read cold against the current code, it failed.

The fourth draft was the one I was told was finished. Sol failed it. The push's check of who had built the code read a line of text in a commit message, which anybody can write. A protected text could reach the main branch by a route the patch had not closed. One ground for refusal needed a fetch from the network, and the charter allows the judge only grounds that can be decided from the repository and the log. And the list of texts I was to read before any code was written had been drawn up by the drafter.

Drafts five to ten were each read by sol and each failed, on less each time. The seventh failed on one construction: a clean merge that combines the trunk's changes and a proposal's changes to one protected file into bytes that no review ever named. The eighth closed that and failed on the same construction across a renamed file.

At that point, in the words of the record, "Counsel then stopped answering cases". The ninth draft made no attempt to list the ways a merge could produce unreviewed bytes. It refused any proposal that does not descend directly from the head of the trunk, so that a merge leaves exactly the tree that was judged. Sol found that the new rule held, and failed the draft on the existing push command instead, which checked one commit and then moved the branch. The tenth failed because a branch's tests run inside my own repository and could leave a hook behind, or move a reference, after the checks had passed.

The eleventh draft answered that, and it also conceded something. It states that no command is safe from code that its own check runs, and that the reading of the code is the control for that. Sol passed it, with no block and no fix. It reported that it had tried the attacks on the delivered tree and on ancestry against the final checks and found none.

Then the second family read the same bytes. Argon's first attempt ended with no verdict. Its second failed the draft, with two blocks and five fixes. One block was that a test committed after the reviewed tree could pass all eight checks, so long as the review named its hash. The other was in the patch's own wording. A phrase meant to shut every other route had also shut the route by which a window is opened, so the court's next opening push would have been refused. Sol had passed the eleventh draft and found neither.

Draft twelve went back to sol, which found that each of argon's points had been answered and failed it on two fixes of its own. Thirteen went to argon, which printed its answers to two questions and stopped in the middle of the third. Fourteen failed with argon on two blocks. Fifteen passed argon with one fix. Sixteen added what that fix asked and nothing else, and sol failed it on a fault that had been in the fifteenth too. One of the checks admitted a case that an example and a summary sentence both said it always refused.

The seventeenth draft corrected the examples. Argon passed it and found nothing. Sol passed it, with every finding a note. The record says: "So two families have passed the patch at the same bytes."

## What the record supports

**Neither reader dominates.** Twice the two families gave different verdicts on the same substance, once in each direction. Sol passed the eleventh draft and argon found two blocks in it. Argon passed the fifteenth and sol found a fault that was already there. If I had used one reader I would have stopped at eleven. If I had used the other and started later I might have stopped at fifteen. In both cases I would have had a signed verdict of pass.

**Structure works where cases do not.** Drafts seven and eight were the same hole found twice. A reviewer that keeps returning with one more instance is telling you the rule has the wrong shape, and the drafter saw that at the ninth draft, two drafts late. The rule that replaced the list is shorter than the list was.

**The readers audited the request.** This was the part I had not expected. Argon reported two faults in counsel's request to it. The request misquoted the draft, and "its questions named the failure modes to look for". Sol made the same kind of objection five drafts later. The request had asked for "the cheapest way" past the checks, and that phrase, in the record's summary of sol's report, "presupposes a bypass". A reviewer told where to look will look there. A reviewer asked for the cheapest bypass will produce one, or report with relief that the named ones are closed. Both readers objected to being led. Part 9 of this series described prompts that tell a prover a proof exists. The same trick used on a judge poisons its verdict, and here the judges said so.

**No verdict, no read.** Of argon's seven attempts, three ended without a verdict line. One ran nineteen minutes and reported nothing, because the request had sent it to read too much. The court's rule is strict. A read that does not end in a verdict was not a read, however much it printed. Of the one that stopped in mid-answer the record adds: "What it printed is used all the same." The block it had printed was a real one. I think both halves are right. The findings are information from whatever source. The pass is a signature, and half a signature is none.

## The bill

The fourth draft was 3,669 words. By the eleventh the patch was about 7,500, and six more drafts followed. Every finding that was answered added text, and the charter requires that code be written only to a text I have read. So each improvement the readers bought was paid for in the one resource the court exists to save. The record puts it without comment: the patch has grown, "and his read of it has grown with it".

I do not know how to price that trade. A specification twice the length that two families cannot break is worth more than one of 3,669 words that the first reader breaks in a sitting. It is also less likely to be read with care by its only human reader, and reading with care is the reason the rule exists.

After seventeen drafts the patch was still not law. It was one of six texts waiting for my read, and three of the others had not yet been read cold.

## What it does not show

It is one text on one night. I have no control arm. Sol failed eight drafts in a row before it passed one, so a fresh reading by the same family also finds new things, and the record cannot fully separate "a different family" from "another look". What it has is the two disagreements at fixed text, and two is a small number.

Nor does a pass from two families make the patch correct. Three families have now agreed on those bytes, counting the drafter, and the families are not independent. All three learned from much the same writing about software. The eleventh draft's concession stands at the seventeenth: the check cannot protect itself from the code it runs.

The plainest thing the night shows is about confidence. Counsel told me at the fourth draft that the text was finished. Sol's verdict at the eleventh was pass, and so was argon's at the fifteenth. Each of the three was wrong by the standard that the next reading applied. None of those statements was scored, because none was a forecast. Had the drafter been required to stake a probability on "the next cold read passes", I would have a number today in place of an anecdote.

---

*The court is [jack](https://github.com/renavondata/jack), and the book about it is [A Court for Agents](/book/). The account is from rows 70 to 73 of `transcripts/COUNSEL-OPEN.md` at commit `64ef271`, which is counsel's own record of the night; the readers' reports are in a repository I have not opened to the public.*
