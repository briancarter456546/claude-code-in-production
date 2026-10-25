# The post-compaction note waited for a context line that Claude Code's idle compaction never let sessions reach

**Keywords:** Claude Code idle compaction, compaction note not written, context threshold hook never fires, idleCompaction false, CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS, SessionStart compact hook, Windows cp1252 UnicodeEncodeError hook, fail-open hook drops output, harness update changes hook assumptions, rulings lost after compaction

**Incident date:** measured 2026-10-16 to 2026-10-18 · **Internal refs:** #3142, #3143, #3167 · **Status:** fixed in three layers ; **re-measured for this write-up: 0 automatic compactions in the week after the setting change, against 56 in the week before**

---

## What broke

Long sessions here carry a **post-compaction note**. A Stop hook watches how full the context is. When a turn ends past the model's line (50% of the window, which is 500,000 tokens on a 1M model), the session is asked to write a note of what it must not forget. After a compaction, a `SessionStart` hook re-injects that note into the fresh context. The design is in [ADR-012](../adr/012-context-percentage-wrap-pressure-not-turn-counts.md). The reason it exists is [PM-036](036-compaction-ate-the-doubt.md): compaction summaries keep conclusions and drop reservations.

An inventory of every compaction over two weeks (2026-10-02 to 10-16) found that the note often never arrived:

- **22 sessions compacted 97 times** (56 manual, 41 automatic).
- **76** compactions re-injected a note. By the inventory's upper-bound count, at least 24 of those notes had gained no new section since an earlier compaction. They were stale.
- **15** compactions re-injected nothing, because **no note had ever been requested**. They came from 5 sessions, and every one of those compactions was automatic.
- **6** compactions re-injected nothing because **the hook crashed**. These came from 3 sessions, and each of them had a note on disk.

So **21 of 97 compactions came back with nothing**, and about a third of the rest came back with an old note.

None of this was visible from inside a session. A session that never got a note request had nothing to notice. A crashed hook fails open, which means it prints nothing and the session starts as normal.

## How it was detected

It surfaced through a downstream symptom. The daily cross-session review traced a ruling from the operator that had softened across three compactions in one session. The ruling said to build a page "in the same turn as the build". After the compactions it read as "after the v1.2 changes", and a hand-back shipped without the page. That session's state directory held **no compaction note at all**, even though it had compacted three times.

The task filed from that finding (#3143) asked why the note trigger never fired. Its first hypothesis was wrong, and the wrong hypothesis came close to producing a harmful fix.

## Root cause

There were three independent causes. Each one alone loses the note.

**1. The note waited for a line that idle compaction undercut.** Claude Code compacts a conversation of 200,000 tokens or more that has been **left idle for about 54 minutes**. It does this before the one-hour prompt cache expires, so the next message does not reprocess everything. The installed client documents the behaviour in its embedded changelog, together with an env var for the 200K minimum (`CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`) and a settings switch to turn it off (`"idleCompaction": false`). We re-confirmed the changelog text in the client binary for this write-up.

The note trigger runs only at the end of a turn and only past 500K. An idle session has no turn ending. It went quiet somewhere between 200K and 500K, then got compacted with nobody asking for a note. The transcripts carry the signature. From 2026-10-02 to 10-17, **35 of 48** automatic compactions on the 1M model came after a 45-65 minute gap since the last message (median 51.6 minutes). Only **3 of 60** manual compactions did. Those automatic compactions happened at a median of about 249,000 tokens, which puts the context gauge near 27% when the 50% line was the trigger.

**2. The first diagnosis blamed the window size, and it was wrong.** The obvious reading was that the gauge assumed a 1M window and the model's real window was smaller, so sessions hit auto-compaction before ever reaching 50%. The fix that reading suggests is to hard-code a smaller window. The next day's check showed the 1M window was right. One session was observed at **614,673 tokens of occupancy**, and another compacted manually at 615,227. A smaller hard-coded window would have made the 60% hard stop refuse tool calls in sessions with most of their context still free. **What looked like a capacity problem was a timing problem**, and only the gap measurement separated the two.

**3. The re-inject hook crashed on two characters.** On Windows, Python encodes a piped stdout in the locale code page (cp1252). That code page has no `→` (U+2192) and no `−` (U+2212). A note containing either one made `print()` raise before writing a single byte. The hook failed open, so **the whole note was dropped, not just the one character**. That accounts for 6 of the 97 compactions.

There was also a design flaw that made all three worse. **The hook's only payload was the note.** Rulings from the operator were written verbatim in the session's own notes file the whole time. But when no note existed, the v1.0 hook returned before printing anything, so the rulings reached the fresh context only as the compaction summary's paraphrase.

## Blast radius

- **21 of 97 compactions** in the inventory window restarted with no note. **At least 24 more** restarted with a stale one.
- **One traced shipped error:** a hand-back delivered without the page a ruling required, after the ruling's wording drifted through three compaction summaries.
- **38 idle-signature compactions** in the evidence window. 36 of them happened below 500K, covering 9,884,991 tokens of context summarized away while their sessions sat idle.
- **13 of the 48** automatic compactions on the 1M model do not carry the idle signature. They remain **unexplained**.

## The fix

The fix has three layers. Each layer works without the others.

1. **Rulings no longer depend on the note (re-inject hook v1.1, #3142).** After every compaction the hook now injects, verbatim, each notes section whose heading names a ruling, plus the full section index of the notes file. It does this whether or not a note exists. The index is included because a heading is a weak marker: only 25 of 2,227 headings across 758 notes files contain the word "ruling". **Before/after on the same input:** v1.0 printed 0 bytes, v1.1 printed 5,515 bytes with the softened clause intact. Eleven tests pass. Restoring the v1.0 early return on a scratch copy fails three of them.
2. **The hook writes UTF-8 (v1.2, #3142).** `main()` reconfigures stdin, stdout and stderr to UTF-8 with `errors="replace"`. Re-run against a real note that had been lost three times, it produced 10,280 bytes with the minus sign intact and nothing on stderr. Two subprocess tests were added. With the fix switched off, the same subprocess reproduces the charmap crash.
3. **Idle compaction is off (#3167).** On the operator's order, `"idleCompaction": false` went into the **user-level** Claude Code settings on 2026-10-18. That covers every project on the machine. Sessions now auto-compact only near the model's real ceiling, so the existing note line can be reached again.

The cost of layer 3 is real and was accepted on purpose. A session you come back to after an hour now re-reads its full context uncached. We did not verify the per-token price of that.

## Has the guard fired since?

**We re-measured this from transcripts for this write-up.** We counted compactions in the week before the setting change and in the week after it:

- **2026-10-12 to 10-18:** 83 compactions. 56 were automatic, and **all 56** came after a 45-65 minute idle gap (median 249,687 tokens before compaction).
- **2026-10-19 to 10-25:** 22 compactions, **all manual**. There were **0 automatic** compactions.

What this does not show: we did not count, for this write-up, whether the note trigger has fired since then. Layers 1 and 2 have tests that check their effect on the injected bytes, but we have no live count of real compactions they have rescued yet.

## Lessons for agent-driven development

1. **A threshold hook assumes nothing else acts first.** Our note was keyed to "context passes X at a turn's end". The harness added a mechanism that acts on idle sessions below X, with no turn ending at all. Any hook that triggers on a level should also be checked against the paths that skip the level.
2. **When a capacity hypothesis and a timing hypothesis both fit, measure the gap before changing a constant.** Both "the window is smaller than we think" and "something compacts idle sessions" predicted early compactions. Only the idle-time distribution, with manual compactions as a control (35 of 48 against 3 of 60), told them apart. The capacity fix would have broken the hard stop.
3. **A fail-open hook can lose its whole output to one character.** On Windows, every hook that prints user-authored text needs explicit UTF-8 on its streams. Fail-open is the right default for availability, but it also means the failure is silent unless something counts deliveries.
4. **Don't put everything that must survive behind one artifact.** The note was a single point of failure for rulings that already existed on disk. Injecting the source material directly removed the dependency.
5. **Harness updates change the ground under your hooks.** Idle compaction is a reasonable client feature. It simply did not exist when the note line was designed. Re-check threshold-based controls against the client's changelog when it updates, rather than waiting for a symptom three compactions downstream.
