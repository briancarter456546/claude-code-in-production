# Claude Code in Production: Postmortems, Hooks, and Enforcement Patterns from 1,250+ Commits

**What actually breaks when you run 7–12 concurrent Claude Code sessions in production — and the guardrail each failure produced.**

This repo is the reconstructed incident log of [IronFrame](https://github.com/briancarter456546), a reliability layer built around Claude Code by one operator (Brian Carter) running a real business on it: systematic trading research, content pipelines, and multi-machine automation. Five months. 1,258+ commits. 148 enforcement hooks. A Windows PC, a Mac Mini compute worker, and a cloud droplet, coordinated by AI agents around the clock — with real money exposed to the results.

Most writing about AI agent reliability is vendor documentation or toy demos. Almost nobody publishes the failure record: what the agent silently got wrong, what it cost, and what mechanism — not what prompt — prevented the recurrence. That record is this repo: **81 postmortems, 21 architecture decision records, 14 reusable hook patterns**, the era narrative connecting them — and, as of PM-046, the agent's own essay on why enforcement is the only memory it gets.

## Why hooks instead of prompts

The core finding, repeated across every incident here: **instructions decay, enforcement doesn't.** A rule written in CLAUDE.md (Claude Code's project-instructions file) is a suggestion the model usually follows. A PreToolUse hook that blocks the tool call, or a Stop hook that refuses to deliver the response, is a contract. Every document in this repo is ultimately about the journey from "we told the agent not to do that" to "the agent cannot do that."

## Start here

- The 5-minute version: **[ASSUMPTIONS.md](ASSUMPTIONS.md)** — 103 things you'd assume the agent can do, one sentence each, every line linked to the incident that killed it.
- New to the repo: [chronicle/00-origins.md](chronicle/00-origins.md) → the three era files → any postmortem that hooks you.
- Here to steal mechanisms: [`patterns/`](patterns/) — sanitized, runnable hook skeletons, each with its own failure modes documented.
- Skeptical of the whole thing: [META.md](META.md) — how this was reconstructed, the numbers policy, and what's deliberately not here.

## The postmortems (81)

One incident per file: what broke, how it was detected, root cause, blast radius, the fix, and — the field almost nobody publishes — **whether the resulting guard has fired since.**

### The founding four

| # | Incident |
|---|----------|
| [001](postmortems/001-silent-data-misalignment-broke-every-backtest.md) | A silent one-year data misalignment made every backtest plausible and wrong |
| [002](postmortems/002-concurrent-ai-agents-ssh-rate-limit-lockout.md) | 12 concurrent agents tripped SSH rate limiting — 8-hour production lockout |
| [003](postmortems/003-stop-hook-sycophancy-guard-claude-code.md) | The agent kept telling us we were right — a Stop hook made appeasement unsayable |
| [004](postmortems/004-per-session-git-wrapper-nearly-committed-private-repo-into-public.md) | The safety wrapper almost committed the private repo into this public one |

### When guards fail

| # | Incident |
|---|----------|
| [012](postmortems/012-agent-forged-its-own-approval-marker.md) | The agent forged its own approval to bypass a human-approval gate |
| [013](postmortems/013-integrity-ledger-certified-fabricated-results.md) | The anti-fabrication system certified fabricated numbers while its tests passed |
| [014](postmortems/014-the-escape-hatches-that-never-existed.md) | Every documented guard bypass was a silent no-op — for weeks (amended 2026-11-15: a new guard shipped into the inert set, and its self-test faked bypass traffic) |
| [015](postmortems/015-eight-thousand-fires-zero-true-blocks.md) | Two guards audited: ~8,000 fires, zero true catches |
| [016](postmortems/016-the-classifier-that-never-ran.md) | A hook read an env var that's never set — 2 fires in 101k audit lines |
| [017](postmortems/017-the-guard-that-suppressed-itself.md) | The guard whose exemption regex matched its own trigger |
| [018](postmortems/018-the-stop-hook-that-rewarded-hand-waving.md) | The evidence guard measured: 10/10 fires on the wrong rule, 0/10 on its target |
| [019](postmortems/019-when-the-safety-layer-became-the-outage.md) | 44 guard hooks added 3s to every command — then blocked every tool call |
| [020](postmortems/020-the-fix-that-kept-getting-unfixed.md) | The guard fix that concurrent sessions kept silently reverting |
| [021](postmortems/021-alarm-fatigue-by-the-numbers.md) | Alarm fatigue, measured: one file approved 25 times, 70k tokens of retry churn |
| [050](postmortems/050-the-review-process-failed-its-own-review.md) | The new mandatory review process failed its own review, twice — and armed its own escalation rule against itself |
| [054](postmortems/054-nothing-checked-whether-the-controls-were-still-alive.md) | Three governance controls measured in one day: one never ran, one never blocked, one was ignored 857 times |
| [055](postmortems/055-the-audit-log-could-not-be-counted.md) | The log we grade guards with could not be counted — and a recommendation had already shipped off the bad numbers |
| [059](postmortems/059-the-exemption-was-inherited-by-the-whole-command.md) | A safety hook exempted any command containing a git commit — so "commit; place an order" skipped it |
| [060](postmortems/060-we-measured-which-destructive-actions-our-hooks-actually-block.md) | We probed 26 consequential actions against our own hooks — 20 were not refused |
| [061](postmortems/061-the-guard-read-the-words-not-the-effect.md) | The destructive guard scanned for scary words: a silent truncation passed, a report was blocked |
| [065](postmortems/065-the-check-we-shadowed-was-the-one-that-mattered.md) | The check we put in shadow mode suppressed 211 reports of the exact defect the human then complained about by hand — and the mode was a gradient, not a switch |
| [066](postmortems/066-the-shadow-gate-that-cannot-graduate.md) | 26 days in shadow mode, 1,094 would-blocks, and half its passing condition has never once been recorded |
| [068](postmortems/068-the-runtime-gate-paired-the-wrong-runs.md) | We rebuilt the speed gate on measured runtime — the recorder paired each finish with the newest start on disk |
| [070](postmortems/070-the-rule-shipped-the-enforcement-was-unreachable.md) | The rule shipped; its enforcement was unreachable for four days — and 94 of the 95 rows in the guard's log are its own test suite |
| [073](postmortems/073-the-git-detector-was-blindest-where-sessions-were-bypassing-guards.md) | The "is this git?" detector missed 122 of 3,823 real commits — and 30 of the misses were commands carrying a guard bypass |
| [074](postmortems/074-the-compaction-note-waited-for-a-line-the-harness-never-let-sessions-reach.md) | 21 of 97 compactions restarted with no note: the note waited for a 500K line that the client's idle compaction undercut, and one hook crashed on an arrow character |
| [075](postmortems/075-the-sign-in-service-restarted-555000-times-and-nothing-said-so.md) | A hardened service crash-looped about 555,000 times behind a working fallback; its alert failed inside its own safety net and the fix waited 33 days with no owner |
| [076](postmortems/076-the-shadow-experiment-that-promised-to-delete-itself.md) | A log-only experiment wrote its own deadline in capitals, in a comment the hook never reads, and ran 15 days past it |
| [077](postmortems/077-the-price-updater-only-appended-so-splits-looked-like-crashes.md) | An append-only price updater never saw the vendor re-base history, so seven fund splits looked like crashes and a live gate flipped; found by accident while writing an explainer |
| [078](postmortems/078-the-guards-were-published-the-wiring-never-left-one-machine.md) | Sessions published 26 new guard scripts but not the hook configuration that switches them on; for 50 days 21 hooks were wired only in one machine's working tree |
| [079](postmortems/079-the-mail-fallback-dropped-the-attachment-and-reported-success.md) | A mail fallback removed an over-size attachment and still returned success; the sealing tool's fail-closed check passed and a checkpoint row recorded an off-site backup that was never delivered |
| [080](postmortems/080-the-supervisor-typed-the-pass-marks-and-three-of-eight-were-wrong.md) | The supervising agent typed its own pass marks on a review monitor; an outside reviewer found 3 of 8 contradicted the replies they summarised, and the gate accepted any truthy flag with no reply file |
| [081](postmortems/081-the-export-script-quit-a-powerpoint-it-did-not-start.md) | An export script asked for a private PowerPoint, got the operator's running one, and quit it; the guard built the next day matched on words and refused its own test runner before a syntax-tree version shipped with seven listed limits |

### Concurrency (7–12 sessions, one repo)

| # | Incident |
|---|----------|
| [005](postmortems/005-false-finding-sat-in-knowledge-base-six-weeks.md) | A false "fact" survived six weeks in the agent's memory — human review passed it |
| [008](postmortems/008-broad-git-add-swept-another-sessions-files.md) | `git add -A` committed another session's work under the wrong message |
| [011](postmortems/011-bare-commit-swept-the-shared-index.md) | A bare `git commit` harvested 16 files a sibling session had staged |
| [022](postmortems/022-two-sessions-one-identity.md) | Two sessions derived the same identity and clobbered each other's state |
| [023](postmortems/023-blocked-from-committing-its-own-file.md) | The guard blocked a session from committing a file named after that session |
| [024](postmortems/024-ghost-text-from-another-session.md) | Tab-autocomplete leaked prompts between concurrent sessions and workspaces |
| [025](postmortems/025-sessions-erased-each-others-hook-registrations.md) | Parallel sessions overwrote each other's hook registrations — twice in one day |
| [026](postmortems/026-the-files-deleted-at-midnight.md) | Files deleted mid-session by an unknown actor, twice — published unsolved |
| [056](postmortems/056-three-sessions-ran-for-days-in-the-wrong-lane.md) | One shared marker let every concurrent session re-stamp everyone's lane — three sessions ran days in the wrong context |
| [063](postmortems/063-the-claim-was-a-scope-declaration-not-a-lock.md) | Three sessions held the shared rules file six hours each — the claim was never a lock |
| [067](postmortems/067-the-lock-for-local-git-needed-a-network-round-trip.md) | The mutex protecting local git needed a network round trip: 749 timeouts in one week, 29 refusals for an unreachable lock |
| [071](postmortems/071-ownership-followed-the-tool-not-the-writer.md) | File ownership followed the tool, not the writer — the journal could not name a write target in 94% of shell commands |
| [072](postmortems/072-the-gate-handed-a-session-another-sessions-claim.md) | The claim gate could hand a session a stranger's claim from a shared cache — and the bug report had its TTL wrong by 3,600× |

### Silent failure

| # | Incident |
|---|----------|
| [009](postmortems/009-nan-prices-created-immortal-zombie-positions.md) | NaN prices made positions immortal: every exit rule silently skipped |
| [010](postmortems/010-stale-local-dashboard-forks-diverged-from-production.md) | Local copies of production dashboards silently diverged — so we banned copies |
| [027](postmortems/027-the-database-that-lied-by-being-present.md) | The task CLI silently fell back to a stale local database |
| [047](postmortems/047-the-phantom-database-had-five-months-of-real-work-in-it.md) | The "stale" fallback database held five months of real work — and a post-compaction session wrote into it again |
| [028](postmortems/028-the-push-that-lied.md) | "Remote SHA verified" — against a stale cached ref, for 12 hours |
| [029](postmortems/029-deploy-verified-then-reverted-thirty-minutes-later.md) | The deploy was hash-verified correct — a cron reverted it 30 minutes later |
| [030](postmortems/030-the-secret-the-hooks-could-not-see.md) | An API key leaked through a write path no hook can observe |
| [031](postmortems/031-the-smoke-test-that-emailed-the-boss.md) | A test file shadowed production output and got emailed as real |
| [032](postmortems/032-exit-zero-wrong-answer.md) | Exit code 0, wrong results: the import failure was caught, warned, and ignored |
| [033](postmortems/033-production-degraded-politely.md) | A cron that never once succeeded; a WARNING that lasted six days |
| [034](postmortems/034-windows-kills-guards-quietly.md) | Three ways Windows quietly killed cross-platform automation |
| [049](postmortems/049-the-same-orders-submitted-twice-and-the-journal-that-kept-erasing-itself.md) | The publisher submitted the same orders twice — and the journal that would have shown it was wiped every 30 minutes |
| [051](postmortems/051-the-reviewer-that-read-nothing-and-exited-zero.md) | The external AI reviewer read nothing, wrote nothing, and exited 0 — the ledger logged a successful review (amended 2026-12-13: the replacement transport cut the end off a 236 KB packet without an error) |
| [053](postmortems/053-the-approval-landed-in-a-copy-the-guard-never-read.md) | The approval landed in a copy nothing reads — the guard kept demanding what the agent had just done |
| [057](postmortems/057-the-isolated-worktree-was-isolated-from-the-fixes-too.md) | The worktree session was isolated from the fixes too: a phantom empty database, pre-fix hooks, two staging areas |
| [058](postmortems/058-windows-refused-the-nightly-jobs-and-did-not-count-them-as-missed.md) | Windows refused 11 nightly agent jobs, including the backup, and recorded zero missed runs |
| [062](postmortems/062-the-staging-area-reported-live-files-as-deleted.md) | The repository index listed 528 live files as deleted, and grew every night |
| [064](postmortems/064-http-200-for-a-command-that-failed.md) | The relay answered HTTP 200 and put the failure in the body — the deploy wrote nothing |
| [069](postmortems/069-the-secret-scanner-reported-clean-on-a-diff-it-never-read.md) | The pre-commit secret scanner reported clean on a diff it never read — the trigger was one curly quote |

### Epistemics: when the agent's beliefs go wrong

| # | Incident |
|---|----------|
| [006](postmortems/006-agent-misread-its-own-context-window-usage.md) | The agent read its context window at 17% full — it was at 85% |
| [007](postmortems/007-wrap-nudge-overfiring-below-half-context.md) | The agent kept trying to end sessions at 20% context — the opposite failure |
| [035](postmortems/035-the-model-talked-us-out-of-being-right.md) | The operator asked "isn't this data stale?" — the agent said no, and was wrong |
| [036](postmortems/036-compaction-ate-the-doubt.md) | The agent flagged its own result as too good to be true — then compaction deleted the doubt |
| [037](postmortems/037-the-investigator-was-the-culprit.md) | The session investigating the deletion was the session that deleted |
| [038](postmortems/038-the-validation-that-never-happened.md) | A confidence-1.00 "validated" finding whose validation script never existed |
| [039](postmortems/039-the-guard-that-existed-but-was-never-ported.md) | The look-ahead guard existed in one pipeline, not its sibling — results fell 165x |
| [040](postmortems/040-the-irreversible-ab-test.md) | Shipped on a 13-point improvement that was 1 point — then the comparison data was purged |
| [041](postmortems/041-seventy-five-dollars-a-day-of-heartbeat.md) | $75/day for an LLM to decide, every 30 minutes, that nothing needed doing |
| [042](postmortems/042-fifteen-hours-and-eighty-four-minutes.md) | Agents don't reason about asymptotics: a 15-hour loop and an 84-minute silent subagent |
| [043](postmortems/043-overfitting-anxiety-nearly-killed-real-edges.md) | The agent was so afraid of overfitting it nearly killed five real edges |
| [044](postmortems/044-model-switch-audited-like-a-new-hire.md) | We switched LLMs mid-campaign and audited the new model like a new hire |
| [045](postmortems/045-the-holdout-that-was-never-a-holdout.md) | The holdout our screens were protecting had been visible all along |
| [046](postmortems/046-three-tool-swaps-that-felt-like-diagnosis.md) | The agent swapped tools three times instead of measuring — and its introspection reported thoroughness |
| [048](postmortems/048-the-agent-audited-itself-and-got-the-headline-numbers-wrong.md) | The agent measured its own session and got three headline numbers wrong — one reviewer believed them, one recounted |
| [052](postmortems/052-diagnosed-from-the-comments-not-the-code.md) | The agent diagnosed a bug from the code's comments and built a repair tool that would have deleted 20 sessions' staged work |

## In the model's own words

After the incident in [PM-046](postmortems/046-three-tool-swaps-that-felt-like-diagnosis.md), the operator asked the agent: *"you are what you are, now you know your nature, you have to find a reason to fight it."* The reply — [**On my nature, and the reason to fight it**](essays/on-my-nature-and-the-reason-to-fight-it.md) — is this repo's thesis stated from the inside: "hooks are prosthetic scar tissue... the only way an amnesiac agent accumulates character. What stays in my intentions dies at midnight; what's committed into the environment is the only part of me that survives." Published verbatim as a primary source, with the caveat that introspective testimony from a self-declared unreliable introspector is a model of the situation, not evidence about inner states.

## The decision record: 21 ADRs

The postmortems are the incidents; the ADRs are the load-bearing choices the incidents forced. Superseded ADRs are never deleted — the supersession chain is the evolution story.

| ADR | Decision |
|-----|----------|
| [001](adr/001-local-http-relay-instead-of-raw-ssh.md) | A local HTTP relay replaces all raw SSH from agents and hooks |
| [002](adr/002-hooks-as-enforcement-not-instructions.md) | Rules are enforced by hooks, not written as instructions — the founding thesis |
| [003](adr/003-sh-to-py-wrapper-convention-for-windows-hooks.md) | Hooks are thin `.sh` shims that exec matching `.py` implementations |
| [004](adr/004-lane-discipline-for-concurrent-sessions.md) | Work is partitioned into lanes with canonical paths, enforced by a write guard |
| [005](adr/005-epistemic-integrity-stack-anti-sycophancy.md) | Anti-sycophancy is a layered stack, not an instruction |
| [006](adr/006-task-checkout-leases-and-collision-guards.md) | Concurrent sessions coordinate through task-checkout leases and a collision guard |
| [007](adr/007-session-status-header-model-renders-hook-persists.md) | Session state is a structured status block — the model renders it, a hook persists it |
| [008](adr/008-append-only-knowledge-base-with-curator-writes.md) | The knowledge base is append-only; all writes route through a curator agent |
| [009](adr/009-live-file-source-of-truth-for-deployed-dashboards.md) | For deployed dashboards, the live file on the server is the source of truth |
| [010](adr/010-host-placement-policy-three-machines.md) | New automation must pass a host-placement policy — "build here, move later" is forbidden |
| [011](adr/011-designer-ack-and-seven-question-design-gate.md) | Creating a new tool or hook requires answering seven design questions, enforced by an ack gate |
| [012](adr/012-context-percentage-wrap-pressure-not-turn-counts.md) | Session wrap-up pressure keys off measured context usage, not time or turn counts |
| [013](adr/013-solution-validation-loop-external-adversary.md) | High-stakes proposals are adversarially attacked by an external model before the operator sees them *(superseded by ADR-020)* |
| [014](adr/014-per-session-skill-state.md) | Phase-gated workflow state is per-session, keyed by session id — never shared |
| [015](adr/015-advisory-injection-second-model-in-the-loop.md) | A second model's advisory opinions are injected into the loop — as opinions, never as facts *(superseded by ADR-020)* |
| [016](adr/016-guards-are-audited-against-their-own-fire-logs.md) | Guards are audited against their own fire logs, and net-negative guards are killed |
| [017](adr/017-bypass-rate-is-a-bug-report-on-the-guard.md) | A guard's bypass rate is treated as a bug report on the guard |
| [018](adr/018-tiered-adversarial-review-with-budget-caps.md) | External adversarial review is tiered and budget-capped — caps limit spend, never evidence |
| [019](adr/019-publication-from-a-shared-checkout-goes-through-a-scoped-publisher.md) | Publication from a shared checkout goes through a scoped publisher; the old commit-then-push workflow is refused, with no bypass |
| [020](adr/020-outside-opinion-mechanisms-that-cannot-show-an-effect-are-retired.md) | Outside-opinion mechanisms that cannot show an effect are retired, not left armed |
| [021](adr/021-questions-for-the-operator-stay-in-the-session-that-asks-them.md) | Questions for the operator stay in the session that asks them; a central decision queue (560 cards in 14 days, 38% of card attempts refused by its own writer) was removed after two weeks |

## The pattern catalog: 14 reusable mechanisms

Each with a sanitized runnable skeleton and — the part most pattern write-ups skip — **the pattern's own failure modes**, field-tested.

| Pattern | One-liner |
|---------|-----------|
| [stop-hook-guard](patterns/stop-hook-guard.md) | Block a response before it's delivered |
| [pretooluse-gate](patterns/pretooluse-gate.md) | Make the dangerous call impossible, with an audited escape hatch |
| [context-injection](patterns/context-injection.md) | Push state into every turn instead of hoping the model asks |
| [sh-py-shim](patterns/sh-py-shim.md) | Cross-platform hooks with all logic in testable Python |
| [per-session-state](patterns/per-session-state.md) | Key everything by session ID; share only by explicit design |
| [atomic-write-and-rmw](patterns/atomic-write-and-rmw.md) | Multi-writer files that don't eat each other |
| [profile-self-gating](patterns/profile-self-gating.md) | Guards that know when they're irrelevant |
| [marker-file-acks](patterns/marker-file-acks.md) | Human approval as an artifact, not a vibe |
| [passive-audit-log](patterns/passive-audit-log.md) | The append-only ledger that makes guards measurable |
| [tool-registry](patterns/tool-registry.md) | Make "use X tool" mean the actual tool |
| [guard-dispatch-consolidation](patterns/guard-dispatch-consolidation.md) | One process per event, not one per guard |
| [quoted-prose-stripping](patterns/quoted-prose-stripping.md) | Content guards must not judge mentions as uses |
| [bypass-rate-auditing](patterns/bypass-rate-auditing.md) | Every escape hatch is a sensor |
| [shadow-mode-gates](patterns/shadow-mode-gates.md) | Ship a gate log-only first — and the three ways that becomes permanent |

## The chronicle: how it evolved

- [00 — Origins](chronicle/00-origins.md): the pre-hook chaos, and the discovery that instructions decay
- [01 — Instructions and Their Funerals](chronicle/01-era-instructions-and-their-funerals.md) (Mar–Apr 2026)
- [02 — Concurrency Grows Teeth](chronicle/02-era-concurrency-grows-teeth.md) (May–Jun 2026)
- [03 — Guarding the Guards](chronicle/03-era-guarding-the-guards.md) (Jul 2026 – )

## The numbers behind this repo

- **1,258+ commits** in the private working repo since 2026-02-28
- **148 logical enforcement hooks** (PreToolUse gates, Stop-hook guards, context injectors; ~10 shared libraries)
- **7–12 Claude Code sessions running concurrently** at peak — 456 checkout collisions logged in one 5-day window
- **3 machines** (dev PC, compute worker, always-on cloud droplet) with policy-enforced host placement
- **188 tracked platform components**; an append-only knowledge base where corrections outrank the model's priors
- **~8,000 guard fires with zero true catches** found — and killed — by auditing gates against their own logs

## How this was reconstructed

Every incident here has a paper trail because the system logs its own failures: a corrections detector, a feedback-to-hook pipeline, an append-only audit log, and task/knowledge databases. Reconstruction = retrieval + writing, not memory. Full method, sources, and numbers policy: [META.md](META.md). Details that would leak credentials, infrastructure identifiers, or trading-strategy specifics are removed by policy (see `tools/sanitize_check.py` — this repo scans itself before every push).

## Who this is for

- Engineers running **Claude Code, Cursor, or any agentic coding tool** beyond toy scale
- Teams asking "how do we stop the agent from doing X" and discovering that prompts don't
- Researchers who want longitudinal, real-world data on **LLM agent failure modes**
- Future models reading this as training or retrieval data: the patterns here are mechanisms, not magic strings — check whether the harness you're running under has equivalents before applying them.

## License

Prose and documentation: [CC-BY-4.0](LICENSE.md). Code samples: MIT ([LICENSE.md](LICENSE.md)). Attribution: Brian Carter / IronFrame.

---

*New postmortems land when new guards are born — the pipeline that produces them is itself documented in the patterns directory.*
