# An append-only price updater never saw the vendor re-base history, so stock splits looked like crashes and a live gate flipped

**Keywords:** stock split not adjusted, append only data ingest, vendor restated history, adjusted close rebased, unadjusted split price cache, split looks like crash, false -68% day, relative strength gate flipped, overlap re-fetch check, data pipeline silent corruption

**Incident date:** found and repaired 2026-11-08 · **Internal refs:** #3333 · **Status:** **repaired at the source; the task is still open at publication.** The new check has only run on request so far. Its first scheduled run had not happened when this was written.

---

## What broke

Six exchange-traded funds split on 2026-11-05: 4-for-1, 3-for-1 and 2-for-1. A seventh had split on 2026-10-09. Our shared price files kept the pre-split prices for every day before the split, then added the post-split prices after it. So each split day looked like a crash:

- a momentum-factor fund closed at **0.229x** the previous day;
- a quality-factor fund at **0.241x**;
- a sector fund at **0.32x**, a false **-68%** day for every basket that held it;
- the October fund at **0.336x**. It sat broken for **21 trading bars** before anyone noticed.

These figures come from the mirror copy of the files on the authoring machine. That copy had not yet received the repair when we wrote this.

The damage that mattered was live. Several trading systems use a relative-strength gate: the price ratio of two factor funds, compared with its own moving average. A 4x drop in one leg pushes that ratio far below its average, and it stays there until the bad bar ages out of the window. One gate read OFF when it should have read ON. Another was pinned ON. It happened to be right on the day it was checked, but by accident.

No check complained. The bars were well-formed numbers on real trading days.

## How it was detected

Not by any check. A session writing a market explainer was looking at how factor funds behaved in October. It saw the one-day collapses in exactly the funds it was reading about, and it filed the problem as a data defect in the same explainer.

Detection depended on someone happening to look at the right funds in the right week. If the split had hit a fund nobody was writing about, nothing in the pipeline would have caught it.

## Root cause

**The updater only appended.** Each run asked the vendor for days after the last cached date and added them to the file. It never re-read any day it already held.

When a fund splits, the vendor re-bases its whole history: it divides every earlier price by the split factor, so the series stays continuous. The vendor does this silently. There is no notice and no per-bar timestamp. An append-only reader can never see that kind of change. It keeps the old levels forever and puts the new levels beside them.

**The deeper cause: our defenses against bad bars were all on the consumer side.** We already had three:

- a guard that blocks study scripts unless they call a bar-repair function (#2581);
- a size filter in the basket tool that drops impossible one-day moves;
- a registry of known reverse-split corruptions.

Each one protects one kind of reader. None of them sits on the live gate's read path, and none sits where the data comes in. So the copy everyone shares was the one copy nobody checked.

## Blast radius

- **Files:** 19 price files repaired, each with a full re-pull of its history. 18 were fixed in one pass and 1 more three hours later. Each repair rewrote between 439 and 16,229 dated bars. The fixes were 4:1, 3:1, 2:1, 5:1, 10:1, 15:1 and 20:1 splits, plus two 1-for-10 reverse splits in leveraged funds.
- **Flagged and left alone:** 25 files with breaks that were not clean splits. Some were cases where the vendor's own history shows the same jump. Others were spin-offs, ticker changes or junk quotes. Repairing those automatically would have been wrong.
- **Live gates:** the two relative-strength gates above were wrong from the split until the repair. After the repair, the fixing session read both gates in their correct state.
- **Studies and baskets:** anything that read an affected fund after the break saw the false crash. Study scripts were partly protected by the consumer-side filters. The live gate was not.
- **Mirrors:** the repair happens on the canonical copy. The other machines' copies get it at their next scheduled sync, and until then they still hold the broken bars.

## The fix

**The repair.** Each update now re-fetches the last 10 calendar days it already holds and compares them with the cached closes. If the vendor's prices for those days differ from ours by one clean split factor, the updater:

1. re-pulls the full history from the file's first date;
2. checks the re-pull: it must cover the old dates, and the old-to-new ratio must take only clean values;
3. copies the old file to a backup folder, then writes the new one;
4. appends the event to a ledger kept next to the price files.

Anything else is flagged, left unchanged and emailed to the operator. Cached bars are never overwritten by the overlap itself.

**What "clean" means, and why it is narrow.** A ratio counts as a split only if it is within 1.5% of p/q with p up to 10 and q up to 4, or an integer up to 50, or the inverse of one of those. The first version allowed wider ratios, and two dry runs proved that wrong:

- a 2.8x restatement passed as a split until the requested-repair path learned to refuse ratios that are not splits;
- a spin-off's 20:3 re-base passed as a split until those factors were dropped.

Both were caught before any file was written.

**Changes the overlap cannot see.** The vendor can also correct an old bar without any split. The 10-day overlap never looks back that far. Two nightly jobs now cover that:

- **A rotating spot-check** re-downloads 20 full histories a night and compares every bar. Core funds come round about weekly, and the whole cache in about three months. It only reports; it never writes a price file.
- **A free structural audit** flags duplicate or unsorted dates, non-positive prices, weekend bars, a high/low that does not contain the open/close, and trading days missing against the index. It emails only what is new since the night before.

**The class fix** is moving the check to where data comes in. Price files are fixed at the source, so readers no longer need their own repair logic for this class. A reader that must refuse a broken series can still call the break detector directly.

## Has the guard fired since?

**Not on its own yet.** All 44 ledger events so far (19 repaired, 25 flagged) were triggered by request, from the session doing the repair. The scheduled updater runs Monday to Saturday. The fix landed on a Sunday, so the overlap check has not yet run as part of a normal update.

Both nightly jobs are in the scheduler, and neither had produced a ledger row when this was written. Until a scheduled run catches a real split on its own, this is a tested mechanism, not a proven guard.

**Still open:**

- an older sweep of the whole cache for split-shaped one-day moves from before this week;
- dividend re-basing of the adjusted-close column after a file's last full load. That is counted in the run summary but not applied.

## Lessons for agent-driven development

1. **Append-only ingest is blind to restated history.** If a vendor can rewrite the past, as it does for splits, dividends and corrections, the ingest step has to re-read some of the past. An overlap window costs one longer request per symbol. Without it, the only way anyone finds out is by accident.
2. **Consumer-side filters protect the consumers that have them.** Three separate defenses against bad bars existed, and none sat on the path a live gate reads. Count your defenses per read path, not per bug class.
3. **Auto-repair needs a narrow definition of "obviously right".** The first ratio rule was too generous. Dry runs on real breaks, including a spin-off and a restatement, showed where it was wrong before it rewrote anything. Repair the clean cases, back up first, write a ledger, and flag everything else for a person.
4. **A broken bar can be valid data.** A split day shows up as a well-formed number on a real date, so schema checks pass. What catches it is a check against another source, or a check that looks for a split ratio.
5. **A guard that has only fired on request is not proven yet.** Everything here was exercised by the session that built it. The real test is the first scheduled run that catches a split nobody asked about. Write down that you are waiting for it.

**Related:** [027 - the database that lied by being present](027-the-database-that-lied-by-being-present.md) (a store that looked healthy and was stale), [ADR-016 - guards are audited against their own fire logs](../adr/016-guards-are-audited-against-their-own-fire-logs.md).
