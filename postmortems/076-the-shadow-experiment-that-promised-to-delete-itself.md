# The shadow experiment that wrote down its own deadline, then ran past it

**Keywords:** shadow mode expiry not enforced, log only guard overrun, experiment stopping rule ignored, feature flag past end date, would-block never reviewed, deadline in a comment, guard experiment no owner, blind rating never run, stale rules documentation, hook shadow flag

**Incident date:** measured 2026-11-01 · **Internal refs:** #3042, #2965 · **Status:** **open at publication.** The flag is still active and removing it is the operator's call; the overrun is reported to the operator with this write-up.

---

## What broke

In early October an internal audit asked whether our end-of-turn report guard earned its cost. Four of its checks are about the shape of the report rather than whether the work was correct, and they accounted for 739 of the guard's 908 blocks (81%). So we ran a bounded experiment: put those four checks in log-only mode and see whether their decisions predicted anything a human cared about.

The experiment was designed by people who had just published a pattern on exactly how this goes wrong ([shadow-mode gates](../patterns/shadow-mode-gates.md)). The flag file carried a stopping rule in capitals:

> END DATE: 2026-10-17 (14 days) OR 300 turn-ends, whichever comes FIRST. On that date this flag is DELETED regardless of outcome. A shadow that outlives its own window is the defect this audit named [in another gate]. Do not let this one become the same thing.

It became the same thing. On 2026-11-01 the flag is still there and the four checks are still logging instead of blocking.

- **The 300 turn-end limit passed on 2026-10-09**, about 23 days ago. (Counted as allowed, blocked and would-block rows. Re-fired stops can inflate this, so the true date may be somewhat later.)
- **The written end date passed 15 days ago.**
- **Since the flag went in:** 2,268 turn-ends, 507 would-blocks.
- **Since the end date:** 316 would-blocks, 217 real blocks from the checks that stayed on, 798 allowed.

The 507 break down as 198 not cumulative, 184 missing report, 64 incomplete and 61 hollow decisions.

## How it was detected

Partly by accident, twice. A daily review on 2026-10-08 noticed the flag was live and that the project's rules file still said every check blocked. That review was about the stale claim, and the flag was inside its window then. The overrun itself was found on 2026-11-01 by the weekly writer job behind this repository, which read the file while counting something else.

Nothing was built to notice. The weekly audit digest prints would-block counts, and [PM-066](066-the-shadow-gate-that-cannot-graduate.md) already showed that counts going past a reader do not end experiments.

## Root cause

**The deadline was a comment.** The flag file is read for its four reason names. The hook has no date logic: it does not know an end date exists. The rule "this flag is DELETED" had no actor. The sentence is in the passive voice, and that is the whole defect.

**The pattern we had published already said so.** Six days before this experiment, our pattern file said to ship shadow mode "with an expiry the gate itself enforces" and included sample code. We wrote a more careful stopping rule than ever before, and still put it in prose. Knowing the failure did not prevent it, because the knowledge sat in a document and the check would have had to sit in the hook.

**The task had no closing step.** The work item held a whole cycle of the audit, with no per-experiment owner and no scheduled reading. It has no notes.

**The primary measure needed a person and a date.** The design deliberately refused to judge the guard by would-block counts. A guard graded by its own criterion always wins, so the decisive measure was a blind rating of shuffled reports by the operator. That is the right design. It also meant the experiment could not finish by itself, and we found no rating file in the audit package. We checked that package and the task, not every location, so we can only say no record turned up.

## Blast radius

Low so far, which is part of why it survived.

- **The rollback line was not crossed.** Missing-report would-blocks are 184 of 2,268 turn-ends, or 8.1%, against a 25% line.
- **The harder checks stayed on.** Goal checks, required sections and repetition never left enforcement.
- **The experiment produced no answer.** About a month of data exists, and the question it was opened to answer is still unanswered.
- **The documentation is wrong.** The rules file still says every check blocks, so any session reading it holds a false picture of its own guard.
- **A sibling is next.** Another shadowed gate from the same audit has a collection deadline of 2026-11-03, two days after this write-up, with 446 more would-blocks in the same period. Its recommended changes were explicitly not implemented.

## The fix

**Not applied yet.** Ending the experiment is a decision about a guard, and it belongs to the operator. The options are to delete the flag and restore blocking, or to run the blind rating first and then decide. This write-up does not change either.

**The class fix we are proposing, not yet built:** the hook should read an expiry field from the flag and enforce it. Past the date, the shadow stops suppressing, and a `shadow_expired` row is logged. That is the sample in the pattern file. An experiment that fails safe back to enforcement needs nobody to remember it.

## Has the guard fired since?

There is no guard yet. This is the fourth shadow run we have documented, and the second on these same four checks.

**Update 2026-11-08:** still open. The flag file is unchanged since it was written on 2026-10-03, and the four checks are still logging instead of blocking, now 22 days past the written end date. The task to enforce the expiry in code is open and unbuilt.

## Lessons for agent-driven development

1. **A deadline nothing executes is a wish.** Before trusting a stopping rule, name the process that will act on it. If the honest answer is "whoever remembers", it has no stopping rule.
2. **Writing the rule more emphatically does not help.** Capital letters, a warning about this exact failure and a citation of the prior case changed nothing. Enforcement is a property of code paths, not prose.
3. **Experiments should fail back to their safe state by default.** Staying in the experimental state should take action, and leaving it should take none.
4. **Evaluation by a person needs a booked slot.** A good measure with no owner and no date yields no measurement.
5. **Published lessons do not bind future sessions.** A postmortem changes behaviour only where it changes a check. This one's own recommendation is unbuilt at publication, which is the same risk, stated plainly.
