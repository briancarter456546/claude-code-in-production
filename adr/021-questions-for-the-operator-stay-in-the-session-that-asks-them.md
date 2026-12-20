# ADR-021: Questions for the operator stay in the session that asks them; the central decision queue was removed after two weeks

**Status:** Active · **Date:** 2026-11-30 · **Internal refs:** #3446, #3645, #3703, #2966

## Context

The operator runs 15 to 20 agent sessions at once. Each one sometimes needs a decision only he can make: spend money, send something, delete something, pick between two real options. Those questions sat at the bottom of each session's final message, and he had to visit every session to find them.

On 2026-11-16 he asked for one page listing everything that was waiting on him. Within three days it had become a queue with its own tooling:

- **A decisions page.** One card per question, numbered, with answer buttons and a note box. An hourly job rebuilt and published it. Answers were relayed back to the session that asked.
- **A card writer** (2026-11-18). The operator's reason was that fifteen sessions writing cards freehand would be inconsistent. A session filled in a short spec and the writer refused anything that broke a rule. When it stopped twelve days later it had **27** numbered rules. Its own header says each rule is a mistake the operator had already caught, and most cite the card.
- **A Stop hook** (2026-11-19). A session's final message could not list a decision for the operator unless the item cited an open card on the page. It was built the day he found questions in session messages that were missing from the page.

We counted what the queue did from its own files on 2026-12-20. All counts are from the card store, the writer's log, the answered-card archive and the audit log.

**Volume.** 560 cards were numbered in the 14 days from 2026-11-17 to 2026-11-30, about 40 a day. The busiest day with timestamps had 82. At least 40 distinct session names appear as authors.

**The writer refused 38% of attempts.** Its log holds 681 attempts to add a card: 421 passed, 215 were refused on a format rule, and 45 were refused because the question was one the session should have decided itself. That is 260 refusals of 681. The most common refusals were length and shape rules: the plain-words summary ran long (63), the step list was wrong (49), the recommendation did not start with one of the choices (38), the answer choices were malformed (37). Each refusal is a session rewriting a question instead of working.

**The hook refused 273 final messages.** Over 11 days it logged 894 messages that passed and 273 that were refused for an uncarded question. A refusal sends the session back to write a card, which goes through the writer above. The first version of the hook did not log passes, so the 894 is slightly low.

**A quarter of closed cards were closed by asking again.** Of 490 closed cards, 287 have a closing line that starts with an answer. 129 were closed because the question was re-issued as a new card. We did not split those 129 by cause. Some are the operator asking something back in the note box, and some are cards rewritten after a new rule.

**Answers were usually fast, with a long tail.** For the 367 archived cards that carry both an added time and an archived time, the median wait was 4.3 hours. 67 waited more than a day and 15 more than three days. The other 124 archived cards, mostly from before the writer existed, have no added time. We have no matching figure for how long a question waited when it was asked in a session's own message, so this is a description of the queue and no comparison.

**70 cards were still open when it stopped.** For the 65 of them with a timestamp, the median age was 5.0 days and the oldest was 11.1.

On 2026-11-30 the operator ended it. His words: remove all the movement toward decision cards and the page, "we found out it is impeding work getting done. Session decisions should remain in each session."

That judgment is his. Nobody measured throughput before and after. The counts above are consistent with it and do not prove it.

## Decision

**A session asks the operator in its own final message, in full, and the answer comes back in that session.** There is no central queue between a question and its answer.

The mechanism:

- **The card writer's add command refuses**, prints the reason and exits non-zero. Its check mode still runs. The pre-removal file is kept as a named backup, and the refusal message says how to restore it.
- **The Stop hook is unwired.** Its last audit row is 100 seconds after the last card.
- **The instruction file carries the rule with the operator's words and the date.** It names the one role, a single coordinating session, that is allowed to look across sessions for unanswered questions, and that session lists them in its own chat.
- **The existing report format does the remaining work.** Every final message already needs a named section for the operator's decisions, where each item stands alone with its options and a recommendation. A separate Stop hook enforces the section.
- **Before asking, a session sorts the question.** Obvious ones are decided, done and reported with how to undo them. Only real ones are asked. This rule was written the same day the page was requested, and it survived the page. The writer's 45 "obvious" refusals were this rule applied by code.

**One exception, added two weeks later.** On 2026-12-14 the operator asked for a read-only index of open decisions as a dashboard rebuilt daily. One session keeps it. No other session writes to it, it has no answer buttons, and every decision on it is still asked in full in the session that owns it. It is a list of where the questions are. The removed page was the place the questions had to live.

## Alternatives considered

- **Keep the queue and loosen the writer.** Rejected by the operator's ruling. The rules were not arbitrary, since each one answered a card he had found unusable. Loosening them would have brought those cards back.
- **Keep the page, drop the hook.** This was the state on the first two days, and it is what produced the hook. Without enforcement the page was incomplete, and an incomplete list of what is waiting is worse than none, because he stops checking the sessions.
- **Run the hook in log-only mode.** The hook had a shadow switch. It would have removed the 273 refusals and kept the writer's 260. It also would have left the page incomplete again.
- **Batch questions into a daily digest.** Not tried. It has the same shape as the queue: the question leaves the context that produced it, and the answer has to find its way back.

## Consequences

- **The operator is back to visiting sessions.** The original problem is unsolved for anything the coordinating session and its index miss.
- **A question keeps its context.** In a session's own message the question sits under the work that raised it. On a card it needed 27 rules to be readable alone, and a quarter of the time it still drew a question back.
- **An answer in chat is easier to lose than an answer on a card.** Ten days after the removal a separate count found that of 128 blanket approvals the operator had typed over three months, 23 were followed by something approved and never done (18%, Wilson 95% about 12% to 26%, one reader per case, "done" being the session's own claim). The response was another in-session rule: every approval is written to the session's persistent to-do list in the turn it is given. That count covers September to December and says nothing about cards versus chat.
- **The retirement was incomplete, and we found it while writing this record.** The hourly rebuild job was never turned off. From 2026-12-01 to noon on 2026-12-20 it ran 449 times: 416 found nothing changed, 17 published the page again, and 16 failed to fetch or publish. Its latest check still reports 70 open cards. A second job still polls for answers and logs that there is nothing new. Neither job is in the scheduled-job registry, so nothing that watches the registry could raise them. Turning them off and marking the 70 cards retired is #3703, open.
- **Two weeks of build went into the queue.** We did not total the review rounds or tokens spent on the writer, the page and the hook.

## What we'd do differently

- **Count refusals per day from the first day.** The writer logged every refusal with its rule. Nobody read the log as a cost until after the removal. A daily line saying "92 cards passed, 45 refused" would have put the 38% in front of the operator in the first week.
- **Treat a growing rule list as a signal about the design.** Twenty-seven rules in twelve days, each one traced to a real complaint, meant the cards were being made to carry context they did not have. Each rule was right. The sum was a form that took several tries to fill in.
- **Retire the jobs with the feature.** The removal changed the writer, the hook and the instruction file in one pass and left the scheduler alone. [ADR-020](020-outside-opinion-mechanisms-that-cannot-show-an-effect-are-retired.md) says bringing a mechanism back means re-adding its rule and its wiring together. Taking one out needs the same list read in the other direction: rule, hook, writer, scheduled jobs, published page.
- **Register every scheduled job.** The leftover jobs ran unseen because the registry did not know them. [PM-054](../postmortems/054-nothing-checked-whether-the-controls-were-still-alive.md) is about controls that died without anyone noticing. This is the mirror case, a job that should have died and kept running.

Related: [ADR-020](020-outside-opinion-mechanisms-that-cannot-show-an-effect-are-retired.md) (retiring mechanisms that cannot show an effect), [ADR-017](017-bypass-rate-is-a-bug-report-on-the-guard.md) (a guard's refusal log read as a report on the guard), [PM-021](../postmortems/021-alarm-fatigue-by-the-numbers.md) (the cost of a check that fires too often).
