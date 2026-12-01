---
title: "Rules That Bind"
subtitle: "An alarm of mine reported a missing backup because a hostname would not resolve. The rule it broke was already written down, in English, more than once. So the rules were moved to where a machine can refuse them, and each was made to prove it can fail. What a passing test is then worth is a ratio, and most of the day went on finding out how often mine was close to one."
description: "A rule written in a coding agent's instructions is findable, not checked. An account of one day spent turning an operations repository's incident-earned rules into checks: what a green test is evidence of (the probability of green if the rule holds over the probability of green if it is broken), why the mutant measures the bottom of that ratio and the passing twin the top, why 'could not ask' needs to be a third verdict, and the numbers, including the tests that were rotten when a machine first ran them, the mutant that survived review, and the nine rules of twenty still enforced by hand."
author: "Guy Freeman"
drafted_with: claude
date: 2026-12-01
draft: true
categories: [essays, ai, bayesian]
series: [coding-agents]
series_order: 8
linkTitle: "Part 8: Rules That Bind"
---

On 13 November a script of mine reported that the offsite backup held no archive of my removable drive: "no yo-stream archive found at all". The drive is called yo, and the archive was there. What had failed was DNS. The backup host's name did not resolve, the listing command returned nothing, and the script read nothing as none.

The rule that script broke was already written down. The instructions file of the repository it lives in, the `CLAUDE.md` that every coding session there reads, says of the watchdog that "no information is not bad news". It says of the site audit that "Unknown is never a pass". It says of the backup freshness check that an unreadable repository exits with status 75 and pings nobody. My own notes, which every session also reads, say that "an enumeration that returns zero is evidence about your command before it is evidence about the keyring". That is one rule four times, each time about some other program.

The repository had also said what would happen. A design spec from 2 September, parked at my review ever since, says this about a different rule: "Writing it into `CLAUDE.md` would make it *findable*; it would not make it *checked*."

The fix went in on 30 November, with a regression test of five cases, four of them red against the old script. Then I asked what ran that test, and the answer was nothing. The repository had about twenty test suites and CI ran two. On 1 December I ruled that the parked spec's verifier should be built, cut down to what one day could finish. This essay reports that day.

I should say who did the work. Claude did: sessions I directed, one holding the plan, others implementing each task, others reviewing each implementation without having written it. Claude wrote the code, the tests, the reviews and this draft. I set the direction, approved the plan, and own the decisions listed near the end that are still open. The repository is private, so I quote it here and cannot link it.

## Why the sentence did not bind

[Part 6](/posts/build-the-court-first/) argued that an agent's real program is prose, read the way a person reads a rule. Fuller (1964) lists eight ways to fail to make law, and the last is the one prompt files commit daily: no congruence between the rule as announced and the rule as applied. For a sentence to bind, four things have to exist besides the sentence. It needs a reading that does not depend on who is reading. It needs a reader other than the party it governs. It needs a test that terminates with an answer. And it needs a refusal, something that does not happen when the answer is no.

"No information is not bad news" had none of the four where the garmin script was concerned. Nor was the missing ingredient a programming language. The script was a program, and it enforced nothing, because in bash a listing that failed and a listing that came back empty are the same value unless you ask for the exit status. The sentence had no truth condition in that file until the test gave it one: stub the listing to fail, and require status 75.

What was built is small in outline. A file declares every test suite, and a suite passes only on evidence. A second file, the map, has a row for each rule: one sentence, the phrase in `CLAUDE.md` it comes from (which must still occur there, or the run fails), the dated incident that earned it, and its enforcer, which is code or `hand`. Each coded rule carries a pin. Readers of [part 5](/posts/assize-at-the-seal/) have met pins: a planted defect, the mutant, which the check must catch, beside an unedited twin it must pass. The map with its `code` and `hand` rows, and the runner's verdicts, are taken from [jack](https://github.com/renavondata/jack), the court this series has been describing since October. The coded rules read only text, unit files and compose files and scripts, because Rice (1953) leaves nothing else decidable: what a program does cannot be read off it in general, and the linter does not pretend otherwise.

## What a green is evidence of

Dijkstra (1970) wrote that "program testing can be used to show the presence of bugs, but never to show their absence". Most practitioners can quote it and then treat a green suite as showing absence anyway, because nobody told them what a green shows instead. It shows this much:

$$\frac{P(\text{green} \mid \text{rule holds})}{P(\text{green} \mid \text{rule broken})}$$

Good (1950) called the logarithm of such a ratio the weight of evidence. A green run moves my belief in the rule by that factor and no further. Mayo (1996) reaches the same place from the other school of statistics: a hypothesis has passed a severe test only if the test would very probably have failed had the hypothesis been false. Either way the question to put to a green line is how it would have come out in the world where the rule was broken.

The mutant measures the denominator. It builds the world where the rule is broken and looks at the colour. The twin measures the numerator: the unbroken tree must pass, or a red means nothing either. Coverage measures neither. It records that a line ran, not that any assertion would have noticed a different line. Writing the test first and watching it fail is one sample of the denominator, taken on the one day the broken world existed for free. That is the whole epistemic content of test-first. [Part 3](/posts/signed-before-the-code-existed/) and [part 4](/posts/fifteen-ways-past-my-own-gate/) made the argument for planting violations. What the day added was a count of how many of my greens had a ratio near one.

- The proof that a pytest suite had passed began as the pattern `[1-9][0-9]* passed`. That matches "1 failed, 122 passed". Exit status happened to catch it; the proof did not. An implementer tightened it unasked.
- One suite printed "all passed" whenever its failure counter was zero, so a run of no checks at all printed it.
- One suite printed `SKIP` for a missing tool and exited 0.
- The verifier's first version, asked to run zero suites, exited 0.
- The plan for the garmin pin was to expect the words "repo unreadable" in the failing output. The passing run prints "ok - repo unreadable" too. A match could not have told the check failing from it passing, and the runner now has a verdict, WEAK, for exactly that.
- An implementer reported of its own new tests that some "already passed before the fix". They pin behaviour. They are not evidence for the fix.

The numerator failed as well. The backup suite reported 95 passed and 20 failed on GitHub's clean runner, having passed on my laptop: it redirected the drive's paths to scratch and left another list pointing at my real home directory. Three suites bound a mock server to a random port inside the range the kernel hands out, and failed one run in five.

## The third verdict

The 13 November bug is a two-valued check in a three-valued world. The script could say found or missing, and DNS failure is neither. Once I had the shape I saw it everywhere in the work.

A suite that skipped has not passed. The verifier counts skips and fails a suite that reports more than it declared. A lint rule that examined nothing has not passed either; it fails as `VACUOUS`. A unit whose base file lives in another repository is printed as `NOT JUDGED` on every run, never counted as clean. There are thirteen such lines today. And the triage agent that merges its own fixes was deciding from the exit status of `gh pr checks`, which cannot tell failed checks from no checks reported yet. Seconds after a push, no checks is the normal state. It now merges only when the list is non-empty and every entry passed, and the prompt says "No information is not a pass."

The third verdict is also what ended the day's longest loop. A review found that a unit run from a directory outside the repository was being counted as read when its script had not been. The fix handled the named case. An independent re-check found another spelling of the same thing, then another: `sh bin/x`, a `flock` wrapper, `python3 -m`, `env -S`. Each round fixed what the last had found. In rounds two to five the linter's counts on the real tree did not move by one, because every round was about inputs that do not exist yet. An allow-list of launchers can only be incomplete. The fifth round, the cap, closed it by refusing to judge that shape at all. One real unit has it, and that unit does run a script the linter never read.

Refusing to judge was the cheap answer and the sound one, and it took five rounds to reach because each round was trying to be clever instead.

A false alarm has the same arithmetic on the other side. A red is worth P(red | broken) over P(red | fine), and the 13 November message raised the bottom of that for every later message from the same script.

## The numbers, and what was rotten

Before: CI ran 2 of about 20 suites, no rule was code, there were no pins. After: 35 invocations in 11 suites on every pull request, in about five and a half minutes; 78 test-shaped files, none uncovered, and a new test file that no suite runs fails the build by name; 20 mapped rules, of which 10 are lint rules, 1 is decided by a test suite and 9 are by hand; 13 pins, all killed. The verifier's own suite has 1,234 tests. The three pull requests that built it added about 9,400 lines.

The first complete run found two suites red. One test in a business job had been failing since about 3 November: its fixtures were dated 27 October and it compared them with the real clock through a seven-day window. Nobody had run it for four weeks. The backup suite's twenty failures I have described; the runner's log showed only the last forty lines of it, all passes, so the first red run displayed no failure. The other nine suites passed on first contact, 1,610 checks between them.

The prose was rotten too. Surveying the tree to write the rules turned up two false sentences in the instructions and one broken file. "All services use `restart: unless-stopped`" was contradicted by 18 services. A workflow tool was "pinned to" a machine it had left on 17 November. A compose file edited on 19 November held duplicate keys, which a lenient parser resolves silently by taking the last; 69 lines came out. And one rule could not be coded at all as written: "No schedule and no check anywhere depends on a wall clock or a timezone" is contradicted, read literally, by thirteen timers. Its row says the sentence needs narrowing first. That is a finding about my English that only an attempt to compile it could make.

Here is the result that cuts against the method. The seven rules about unit files, on their first run and before any exemption, produced seven findings. Five were timer jobs that guard themselves inside their scripts, and one was a new unit whose own comment explains its deviation; those six are exempt, each with a reason and a pattern naming the one finding it excuses. One was real: a unit that waited for the network, failed on timeout, and had no `Restart=`. So on the units, the prose had worked. Some nine thousand lines, and on the units they found one missing directive. The value claimed for the linter is forward, on the next unit a session writes at speed, and nothing in this essay has measured that.

## Incidents as mutants, and the one that survived

[Part 7](/posts/the-third-knock/) conceded that my mutants are bugs I imagined, while the Claude Code team grades its reviewers on incidents, which nobody imagined. The pins here answer that as far as they can. Where an incident exists, the pin is its reverted fix. The garmin pin puts `|| true` back inside the listing, so a failed list reads as an empty one. The script then prints the 13 November message and the test fails on its "repo unreadable" case, status 1 where 75 is wanted. The incident is replayed on every pull request. Another pin deletes `BindsTo=` from a unit and restores the state of 8 September, when a service started seven seconds before the drive mounted and sat failed for three and a half hours.

That second pin earned its place before it merged. The obvious way to write the rule is to check every unit that has `BindsTo=` on the drive. That rule passes the whole tree, and its own incident's mutant survives it, because the incident was a unit with no `BindsTo=` at all. A rule scoped to the units that already comply is green forever.

Then the review found a survivor that no pin had tried. Deleting the guard from a drop-in whose base unit and timer live in another repository went unnoticed: the linter assumed such a unit was long-running. Worse, the long-running rule would then have advised adding `BindsTo=` to it, and binding a timer-fired job to the mount is the incident of 27 September, when two timers went dead at login. My rule would have recommended a past outage. The fix was a third shape, unknown, reported once and naming both acceptable forms.

DeMillo, Lipton and Sayward (1978) rested mutation testing on a hope they called the coupling effect: tests that catch simple planted errors will catch the complex ones too. It is a hypothesis, and that review is a case against leaning on it. The repository's own README states the limit: "A killed pin proves the rule can still see that one edit on today's tree; it does not prove the rule sees every way to break it".

And one defect was found by no test of any kind. Two units allowed six starts in forty-five minutes before giving up and letting the dead-man check page. With the restart delay growing as configured, only five starts fit in forty-five minutes. The limit could never trip. A reviewer found it by doing the sum. It is a rule now, with a pin that puts the six back, and three units clear it with margins of 60, 224 and 309 seconds. It holds only if each failure is the network wait, and whether a later timer start resets systemd's counter was not verified. The README says both.

## Who writes the test

The model that wrote the code wrote the test, or its sibling did. They share training, so they share misconceptions, and for that class of error the denominator is high by construction: the test is green in the broken world because its author cannot see that the world is broken. [Part 7](/posts/the-third-knock/) made the point about reviewers. The day supplied instances.

The first parser of unit files let a comment ending in a backslash swallow the next line. Eighteen tests had been written from the brief and none covered it, because the brief had not listed the case, and the brief was written by the session directing the work. A reviewer's probe found it. The shell lexer took three rounds of fixes; the re-review of each of the first two found that the fix had opened a new way to miss a container start, the last time by running 272 commands through the old lexer and the new and comparing. The whole-tree result was identical in every round.

What separation can an ordinary repository afford? Not jack's second model family. It can afford a reviewer in a fresh context that did not write the code and is told to probe shapes, not to confirm. It can afford recording red before green. And it can take its mutants from incidents, which were written by the world. The catches in the new code came from the first of those. None came from the tests its author wrote for it.

## What stays by hand

Alpern and Schneider (1985) proved that every property is the intersection of a safety property, which a finite record can refute, and a liveness property, which none can. A lint rule is safety at the pull request: here is the file, here is the line. That the backup happened is liveness, and no pull request refutes it. It is tested in production by a dead-man check, a test the world runs, judged by the same ratio.

Nine of the twenty rows are by hand. Two describe state outside the tree, on the monitoring service and on each machine. One needs its sentence narrowed. One is a judgement about what a script does. One is simply not coded yet. And one is the general form of the rule this essay opened with, "A check that cannot see what it measures reports unknown, never a pass", by hand because it is "a property of each check's own logic; only the tested instances are code". The garmin script is one tested instance. The next script is not.

Three more things are not done. The new CI job is not a required check: making it one is my decision, and the plan puts it to me after a week of green runs that include a pull request from the triage agent. A quarantined test has no expiry; the first quarantine of the day went stale within hours, when another session fixed the tests it had set aside, and a reviewer caught that, not the tool. And the triage agent is forbidden to get a check green by weakening it, by deleting a pin or demoting a row to `hand` or moving a test out of a suite. That prohibition is a paragraph in its prompt. It is findable.

## How this could be wrong

Three bets, to be scored on 1 June 2027.

**The next incident comes through a hand row.** If the next outage in that repository that breaks a written rule breaks one of the ten lint rows while its pin was reading killed, then a killed pin was worth less than I have claimed here, and the ratio I measured was for the wrong mutant.

**A killed pin will turn out to have been blind again.** The first review found one surviving mutant in nine rules. I expect at least one more of today's thirteen pins to be shown, by a review or an incident, to sit on a rule that misses a real violation. If none is, I will not be able to tell soundness from nobody probing, and I should say that in June and not claim the win.

**The map grows and the incidents do not fall.** Part 4 named the failure: a metric that rises when you write things measures the writing. If by June the map has more than twenty rows, nine or more are still by hand, and the linter has not once turned a pull request red for a real violation in a unit somebody was adding, then the day bought a tidy audit of a tree that was already clean. I have not counted the baseline of incidents for the six months before, and I owe that count before the bet can be scored honestly.

The durable things from the day are the rule in English and the cases that give it a meaning. The code between them was written by a model in hours and could be written again. A test is where a sentence acquires a truth condition, and its result is evidence only as far as it would have come out differently had the sentence been false.

---

*Figures are from my operations repository at commit `65988e6`, which is private. Sources: Dijkstra, "Notes on Structured Programming" (EWD 249, 1970); Good,* Probability and the Weighing of Evidence *(1950); Mayo,* Error and the Growth of Experimental Knowledge *(1996); DeMillo, Lipton and Sayward, "Hints on Test Data Selection: Help for the Practicing Programmer",* Computer *(1978); Fuller,* The Morality of Law *(1964); Rice, "Classes of Recursively Enumerable Sets and Their Decision Problems",* Transactions of the American Mathematical Society *(1953); Alpern and Schneider, "Defining Liveness",* Information Processing Letters *(1985).*
