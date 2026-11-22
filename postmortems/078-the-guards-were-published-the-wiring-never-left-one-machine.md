# The guards were published, but the file that switches them on never left one machine

**Keywords:** hook configuration not committed, settings.json drift from repository, guard script published but not registered, hook wiring only in working tree, enforcement lives on one machine, fresh clone missing hooks, configuration drift detection, single copy of enforcement config, hot shared file never published, Claude Code project settings

**Incident date:** measured 2026-11-22 · **Internal refs:** #3131, #1321, #2966 · **Status:** **open at publication.** The working-tree wiring is intact and the hooks run on the authoring machine. Nothing yet publishes the wiring or detects the drift.

---

## What broke

A Claude Code hook takes two things to run: the script, and an entry in the project's hook configuration that names the script and the event that triggers it. This system publishes from a shared checkout through a scoped publisher ([ADR-019](../adr/019-publication-from-a-shared-checkout-goes-through-a-scoped-publisher.md)). The publisher ships the paths a session names.

For seven weeks, sessions published the scripts and not the configuration.

- **Both hook configuration files were last published on 2026-10-03**, in the same commit. That was 50 days before this measurement.
- **Since then, 89 published commits touched the hooks directory**, and 26 new hook scripts were added to the published repository.
- **The authoring machine's working tree wires 92 hook scripts. The published configuration wires 73.**
- **21 hooks run only on the authoring machine.** Twenty are wired in the shared configuration file. Their scripts were all published, the first on 2026-10-15 and the last on 2026-11-21. The twenty-first is wired in the local settings file, and its script was never published at all. The rules describe that one as single-machine, so it is a documented choice. The other twenty are not.
- **Two published entries point at hooks that the working tree no longer wires directly.** Both now run through the guard dispatcher, so that half of the drift does not drop a check.

The twenty include twelve end-of-turn guards, six pre-tool gates, one session-start hook and one prompt hook. Five of them are named in the standing instructions as the enforcement behind a rule. Examples: the gate that refuses a long background job that does not checkpoint, and the end-of-turn guard that refuses a findings list where an item has no outcome. Its rule was written on 2026-11-17, and its script was published the same day.

None of this was visible from the authoring machine. The hooks fire there, and the audit log shows them firing. Four of them logged their first rows this week.

## How it was detected

By accident. The weekly writer job behind this repository looks for guards that fire for the first time, and four new guards turned up. It then checked whether the first one was committed. It was not committed on the local branch, but the local branch is a stale ref under the publisher regime, so the job checked the published branch. The script was there, but no published configuration named it.

The comparison that settled it is one short script. It parses both configuration files in the working tree and in the published branch, extracts every hook path from every event, and diffs the two sets. Nothing in the system runs that comparison on a schedule.

## Root cause

**A hook has two halves, and only one half is ever in scope.** A session that builds a guard writes the script, tests it, and names it in its publish manifest. The configuration entry is a one-line edit to a file that is not the session's work product, so it stays out of the manifest.

**The configuration file is deliberately hard to publish.** It is on the hot-path list. Several sessions edit it at once, and that has already erased registrations ([PM-025](025-sessions-erased-each-others-hook-registrations.md)). An open proposal (#3131) would have it published only in its own commit, by a session that holds a live claim on it. Each of those rules is reasonable. Together they mean that no single session's task ever includes publishing the file. "Somebody should publish the wiring" has no owner.

**The local settings file has a written reason to stay unpublished.** The standing instructions say not to publish it while it carries a single-machine value. That reason is real. It also makes "the config is unpublished" look normal for both files. The shared file has no such reason on record.

**Nothing compares the two.** The hook system reads the working tree. Every check a session can run locally, from self-tests to replays to audit rows, passes, because locally the wiring is there. The defect exists only in the gap between the working tree and the published branch, and nothing looks at that gap.

## Blast radius

Mostly latent so far. That is why it lasted.

- **Any checkout that takes its configuration from the published repository runs 73 hooks, not 92.** That includes a fresh clone, a second machine that fast-forwards from the published branch, or a rebuild after a disk failure. Five of the missing hooks back rules the instructions call enforced.
- **The working tree is the only copy of 21 registrations.** Under the shared-checkout rules, a restore or checkout of that one file is a prohibited recovery workflow. It would still remove all 21 without an error, and the scripts would sit on disk unwired.
- **The published repository misdescribes the system.** Anyone reading it sees guard scripts that nothing invokes.
- **No wrong outcome is known yet.** We found no session that ran from published configuration and slipped past one of the missing guards. We did not search every machine's transcripts, so we can only say that none turned up.

## The fix

**Not applied yet.** The configuration file is shared and hot, and several sessions hold edits to it. Publishing it is not this job's call, so a task carries the repair, and this write-up changes nothing.

**The repair:** publish the shared configuration file on its own, by a session that claims it. Diff it against the published copy entry by entry first, so that no other session's half-finished edit ships by accident.

**The class fix we are proposing, not built:** a scheduled drift check that runs the same comparison as the detection script. It reports every hook path wired in the working tree but not in the published branch, and every published path whose script no longer exists. It names the date each path was added, so a guard cannot age quietly. A second check belongs in the publisher. A manifest that adds a new hook script, while that script is not wired in the published configuration, gets a warning that names the missing entry.

## Has the guard fired since?

There is no guard yet. The comparison has run once, for this write-up.

## Lessons for agent-driven development

1. **A guard is a script plus its registration. Ship both or neither.** A script with no entry is dead code. An entry with no published copy is enforcement with a single point of loss.
2. **The local view cannot see this failure.** Self-tests, replays and audit rows all run against the working tree, where everything is wired. Only a comparison against the published state shows the gap.
3. **Each rule that makes a file harder to publish adds to an unowned job.** Hot-path locks, publish-alone rules and claim requirements each make sense alone. Together, they leave that file out of every session's scope. When adding friction to publishing a file, name who publishes it and when.
4. **A real reason not to publish one file makes it look normal for its neighbour.** Write the reason next to the file it covers, so an unexplained gap stays visible.
5. **"The rule is enforced" is a claim about a specific machine.** When instructions name a hook as enforcement, the claim holds only where that hook is wired.
