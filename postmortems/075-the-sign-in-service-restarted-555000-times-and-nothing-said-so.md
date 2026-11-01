# A systemd service crash-looped about 555,000 times over a month and nothing reported it

**Keywords:** systemd crash loop unnoticed, 203/EXEC ProtectHome, StartLimitIntervalSec=0, Restart=on-failure no alert, security hardening broke service, alert swallowed by except Exception, import time env file permission denied, self-test suppresses alert, unit stuck reloading, monitoring the monitor

**Incident date:** found 2026-10-25, cleanup through 2026-10-29 · **Internal refs:** #2744, #3234 · **Status:** fixed; nightly check live. The repaired alert reaches the mail provider, and **delivery to the operator's mailbox is still unconfirmed**. The check has not caught a real failure yet.

---

## What broke

We built an OAuth sign-in service to replace the password on our private dashboards. It passed 33 offline checks. Four outside reviewers rejected the first plan, and the second plan fixed their findings. In September it was installed on the droplet, but it was never switched on.

It never started. The unit file carried a hardening line, `ProtectHome=yes`, which hides `/root` from the service. Its program and its code both live under `/root`. So systemd could not launch the binary, reported status `203/EXEC`, waited five seconds and tried again.

That ran for about a month. A session read **542,705 restarts** on 2026-10-25, and the repair commit records about 555,000 by the time the fix landed. At one attempt every five seconds, 542,705 restarts is 31.4 days, which matches a start around 2026-09-23.

No user was affected, because the password was still the live gate. That is also why nobody saw it. The service was failing behind a gate that did not depend on it.

Two more quiet failures turned up during the same cleanup:

- **The alert for sign-in list changes had never worked.** When the list of people allowed to sign in changes, the service is meant to email the operator. Every attempt failed, and the failure went only to a log.
- **The reverse proxy's systemd unit was stuck in `reloading`.** We observed that state directly on 2026-10-28. The unit last entered the active state on 2026-04-01, and the repair's code comment dates the stuck state from then. The proxy kept serving traffic the whole time, so again nothing looked wrong. This matters because the sign-in rollback script relied on `systemctl reload`.

## How it was detected

Not by anything we built. A session picked up the stalled task on 2026-10-25 to find out why the sign-in work had not gone live, and read the unit status. The monitoring in place did not cover this service at all.

## Root cause

Three separate safety decisions each removed a signal, and each was reasonable alone.

**1. Hardening with no test in the real environment.** The offline checks exercised the application. They never ran it under the unit's sandbox, so the setting that hid the binary could not fail them.

**2. A reviewer finding removed the natural stop.** By default systemd gives up after a burst of failures and marks the unit failed. A reviewer pointed out that this could leave the whole site locked until a human noticed, and that was correct for a service in the login path. We set `StartLimitIntervalSec=0`, so the service retries forever. That choice is only safe with something watching the restart count, and nothing was. The unit also stayed in a retrying state rather than a settled failed one.

**3. The alert's safety net hid the alert's failure.** The call sits in a `try` block with `except Exception`, under the comment "alerting must never gate auth". That rule is right: a mail outage must not stop people signing in. But the shared mail module read an env file at import time. The service runs as a limited user, the file is root-only, and so the import itself raised `Permission denied`. The handler caught it and logged one line.

The self-test could not catch this either. An earlier run had found that the alert fired during tests, so the alert was suppressed in the self-test. That was a sensible fix for a noisy test, and it meant no test ever went through the real path.

**The deepest cause is that the fix had no owner.** A session diagnosed the crash loop around 2026-09-22 and wrote the correct one-line repair. A guard requires a person's own shell for changes to services on that host, so the repair waited in a script for the operator to run. It never ran, and the task's notes through 09-23 do not mention the failure. A correct diagnosis sat unapplied for about 33 days because it lived in a session and a script, not in anything that kept asking.

## Blast radius

- **Users:** none locked out. The password stayed live until the cutover.
- **Schedule:** a finished feature sat for about a month. Once the fix ran, cutover took one day.
- **Security:** the alert could not have told the operator about a list change. We recorded four failed attempts, on 10-25, 10-26 and twice on 10-29. Those were legitimate changes, so nothing was missed, but only because nothing bad happened.
- **Resources:** about 555,000 failed launches on a small host. We did not measure the cost. The journal available today starts on 2026-10-14, and the restart counter reset when the service was fixed, so the two restart figures above are readings recorded at the time and cannot be re-read now.

## The fix

**The repairs:**

- `ProtectHome=read-only` keeps the protection that matters and lets the service see its own program.
- The mail module now treats an unreadable env file like a missing one. The service gets its settings from the environment anyway. A before-and-after test covered this exact case.
- The rollback script calls the proxy's own reload command, the same one its unit runs, so the safety net no longer depends on systemd's job state.

**The class fix:** the nightly site audit now checks the sign-in service directly: whether it is running, whether signed-out requests get the expected 401 and 302 answers, and whether it is restarting in a loop. If anything is wrong it emails the operator every night until it is fixed. We tested this against the live service and a simulated failure state.

## Has the guard fired since?

The nightly check has not caught a real failure. It reported the healthy service as healthy and flagged a simulated `activating` state, so it is proven against simulation only.

The alert path has run once on a real change since the repair. The journal shows two "sent" lines for one change, which also exposes a smaller defect: each of the two workers sends its own copy. **The provider accepted the mail, but two searches of the operator's connected mailbox did not find it.** It may have gone to a different address, or it may not have been delivered. We are publishing that as open. A log line saying "sent" is exactly the kind of evidence this postmortem warns about.

We have not established how the proxy unit left `reloading`. It reads `running` today.

## Lessons for agent-driven development

1. **Retry-forever needs a watcher in the same change.** Disabling a restart limit converts a loud stop into a quiet loop. Treat the two as one design decision.
2. **Keep the alert out of the failure domain it reports on, then test the path end to end.** "Alerting must never gate the main path" is right. The second half of the rule is that a swallowed alert failure must surface somewhere a person looks.
3. **When you suppress something in a test, you have stopped testing it.** Replace it with a fake that records the call, so the real path still runs.
4. **Run hardened services under their real sandbox before calling them installed.** Offline checks prove the application and say nothing about the unit file.
5. **A diagnosis waiting on a human needs an owner that keeps asking.** Sessions end and scripts wait quietly. If a fix needs a person, it belongs in a queue that person sees.
6. **Things hidden behind a working fallback rot unseen.** A standby path has no users to complain, so it needs its own health check.

See also [PM-054](054-nothing-checked-whether-the-controls-were-still-alive.md) on controls nobody checked, and [PM-064](064-http-200-for-a-command-that-failed.md) on a success signal that was not one.
