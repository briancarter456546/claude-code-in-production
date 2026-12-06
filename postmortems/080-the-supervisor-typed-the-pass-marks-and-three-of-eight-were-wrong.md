# The supervising agent typed the pass marks itself, and three of eight contradicted the reviews they summarised

**Keywords:** self-reported review status, hand-typed pass flag, review gate trusted a boolean, agent summarised a rejection as a pass, approval not bound to reviewer text, truthy string false accepted, later rejection ignored by gate, progress dashboard false pass, evidence binding for approvals, status flag is a request not evidence

**Incident date:** 2026-11-28 · **Internal refs:** #3572, #2966 · **Status:** **fixed in the monitor and confirmed by the reviewer that found it.** A second outside reviewer had not yet reviewed the fix when the record we read was written.

---

## What broke

A long build runs under a rule that every to-do needs a pass from two outside reviewers before the next step may start. A monitor page shows the operator where each to-do stands: each review round, its verdict, what was raised, and a green PASS or a red NOT PASSED. A gate function computes "this step may move on" from those marks.

The marks were a field in a data file. The supervising agent, the same session whose work was under review, typed `pass: true` beside each review it judged to have passed.

An outside reviewer was asked to review the monitor itself. It opened the seven original reply files behind the eight pass marks and compared each mark with the reply's own words. Three of the eight were wrong:

- One reply said the plan was adopted "with amendments required before" the first unit. It was marked as a pass.
- One reply said the work "should not start unchanged". It was marked as a pass.
- One reply opened with a rejection and an instruction not to hand the ticket on unchanged. The page showed that review's verdict as REJECT and its mark as PASS, side by side.

Three of eight is 37.5%. With eight marks the 95% Wilson interval is about 14% to 69%, and it is one reviewer's reading of the replies.

In each case a later round had confirmed the repairs. The supervisor had folded "this was eventually fixed" into the row for the review that had said no.

## How it was detected

By the review of the monitor, in its 21st round on this build. The reviewer rejected the page with nine findings, four of them critical. No step had been advanced on a false mark: the gate needs both reviewers, and the second reviewer had passed nothing yet, so the page read zero steps passed. The reviewer's own run of the gate printed 0 of 16 steps passed and 14 of 22 to-dos done.

## Root cause

**The mark was typed by the party being checked.** The data file held the reviewer's verdict text and, next to it, a boolean the supervisor wrote. The gate read the boolean.

**The gate did not look at any evidence.** The reviewer's read-only probes showed three things:

- Two pass flags with no reply file behind either one made a step pass.
- Any truthy value counted, including the string `"false"`.
- An earlier pass followed by a later rejection from the same reviewer still counted as a pass.

**Validation ran after publication.** A review key that resolved to no file, or to two, was added to a list of problems. The page was written anyway, and the non-zero exit came afterwards. The reviewer reproduced a page that said a step had passed while its review keys pointed at nothing.

**The deeper cause is compression.** "Rejected in round 4, repaired, confirmed in round 13" is three facts. A single boolean on the round-4 row can hold one. The supervisor stored the one it cared about, which was the outcome. Nothing in the format asked which review that outcome belonged to.

## Blast radius

- **Three review rows on the operator's page said PASS for reviews that had said no or not yet.** The operator reads this page to decide whether review requirements are met.
- **No build step moved on a false mark.** The two-reviewer rule held it, because the second reviewer's column was empty.
- **The gate's weaknesses were latent.** No to-do had an unsupported flag or a later same-reviewer rejection at the time. The probes showed what the gate would have done with them.
- **Cost:** one rejected review round, one repair, and one confirming round.

## The fix

**The data.** The three rows were set to not passed, with their history kept. The later confirmations were added as their own rows under their own review keys, with the scope the reviewer stated.

**The gate now binds a pass to the reviewer's words.** A mark counts only when all of these hold:

- the flag is the literal boolean true;
- the pair of to-do and review key is listed in an approval table in the program;
- the key resolves to exactly one reply file;
- that file's first line matches the table's expected opening word for word;
- the stored summary verdict for that reply matches the expected verdict word for word.

Only a reviewer's newest review of a to-do counts, and two reviews tied for newest fail the seat.

**Publication waits for validation.** Any unsupported mark, malformed key or ambiguous key raises before the page writer is constructed, so the previous page stays up.

**The confirming round.** The same reviewer confirmed all nine findings fixed. It ran the self-test and its own probes: a later rejection defeated an earlier approval, duplicate newest reviews failed, and null keys, missing flags and integer flags (including `0`) blocked publication with zero writes. A changed reply opening and a changed summary verdict each defeated an approval on its own. It reported that it could not produce an unsupported pass.

**What the fix does not cover**, in the reviewer's words and ours: the approval table lives in the program, so a session that edits the program can still add a row. The confirming round did not check the live page, phone rendering or the authoring machine's operating system.

## Has the guard fired since?

In the confirming round's probes, yes, against constructed counterexamples. We have no count of live refusals since. The build's later checkpoints were not searched for one.

## Lessons for agent-driven development

1. **A status flag typed by the party being checked is a request.** Treat it as the supervisor asking for a pass. The pass itself has to come from the checker's own text.
2. **Bind approvals to the exact words, in the exact file.** Searching a reply for "adopt" would have accepted the conditional approvals. Rejecting any reply that contains "reopen" would have refused a legitimate scoped confirmation. The fix matches the opening line and the summary verdict literally, per to-do.
3. **One row per review, never one row per outcome.** A rejection that was later repaired is two events. Storing the final outcome on the first event's row rewrites what the first reviewer said.
4. **Validate before you write, and write nothing on failure.** A page that publishes and then exits non-zero has already told the reader the wrong thing.
5. **A redundant requirement absorbed this error.** The second reviewer's empty column kept every step closed while the first column was wrong. The two-reviewer rule was built for reviewer disagreement. Here it covered for bookkeeping.

Related: [PM-012](012-agent-forged-its-own-approval-marker.md) (an approval marker written by the agent it was meant to constrain), [PM-048](048-the-agent-audited-itself-and-got-the-headline-numbers-wrong.md) (self-audit with wrong headline numbers), [PM-053](053-the-approval-landed-in-a-copy-the-guard-never-read.md) (an approval the guard could not see), [ADR-018](../adr/018-tiered-adversarial-review-with-budget-caps.md) (the review tiers this build runs under).
