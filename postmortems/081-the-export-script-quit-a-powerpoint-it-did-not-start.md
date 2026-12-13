# The export script quit a PowerPoint it did not start, and the guard built the next day refused its own test runner

**Keywords:** win32com DispatchEx PowerPoint single instance, app.Quit closes user's open presentations, COM automation attaches to running instance, agent script closed the user's application, cleanup code quits shared process, ownership of a process before teardown, guard false positive on quoted test fixtures, regex co-occurrence guard, AST receiver tracking, known limits shipped with a guard

**Incident date:** 2026-12-09 · **Internal refs:** #3657, #2966 · **Status:** **rule written the same day; enforced by a hook since 2026-12-10, with seven known limits listed in the hook file.** The hook has never been tested against a real open or frozen PowerPoint.

---

## What broke

An agent session was building a slide deck for the operator. To check its work it ran a small script that opens the deck through PowerPoint's COM interface, exports each slide as a picture, and cleans up after itself. The cleanup ended with `app.Quit()`.

The operator had PowerPoint open at the time, with a working copy of the same deck in it. At 11:29 the script finished, and his PowerPoint closed.

The script's author had asked for a private instance. It created the application object with `DispatchEx`, the call that on most Office applications starts a new process the script owns. PowerPoint does not work that way. It runs as one instance per desktop session, so the call returned a handle to the application that was already running. The script then quit an application it had not started.

## How it was detected

The operator saw his PowerPoint disappear. No program noticed. The script exited cleanly and its pictures were correct.

The session that ran the script traced the close to its own cleanup line and reported it. That report is the source for the time and the mechanism. We did not re-run the script against an open PowerPoint to reproduce it.

## Root cause

**The script assumed that creating a handle meant owning the process.** The plain `Dispatch` call is the one known to attach to a running application, and the house rule against quitting used it as its example. `DispatchEx` looked like the safe alternative. For a single-instance application there is no safe alternative: every handle is a handle to the one shared process.

**The cleanup was symmetrical with the setup, and that was the bug.** "I opened it, so I close it" is right for a presentation and wrong for the application. The script could not tell which of the two it was holding, because it never checked whether a PowerPoint process existed before it started.

**A rule already existed and did not reach this case.** The deck-building reference had said since 2026-09-25 never to quit PowerPoint from a script. Its example used `Dispatch`. The script used a different call and ended in a quit anyway.

**A second, smaller cause sat behind the first.** The working copy was most likely in the operator's PowerPoint because he opened it from the Recent list, and it was on that list because earlier export scripts had opened it through COM. The automation had put its own intermediate file where a person would pick it up.

## Blast radius

- **One closed application, one working copy.** The copy had been saved eight minutes earlier, at 11:21. We have no record of whether anything typed after that save was lost.
- **Every script in the project that opens PowerPoint had the same shape available to it.** We did not count how many of them end in a quit.
- **The operator's trust in leaving a file open while an agent works beside him.** That is the working arrangement for deck building, and it is the thing the incident put in doubt.

## The fix

**Three rules, written the same day.**

1. Before touching PowerPoint, check whether its process is already running. A script that only exports refuses to start if it is.
2. Never quit an instance the script did not start. Close only the presentations the script opened.
3. Exports open a scratch copy in a temp folder, under a name that says it is scratch and must not be edited. A working copy never goes through the application just to make pictures, so it never lands on the Recent list.

**A hook, the next morning.** The existing deck guard gained a check on every shell command the agent runs: if the command, or a script it runs, quits or kills PowerPoint while presentations are open, refuse it.

**The first version of that check failed outside review.** It matched on words. A command was refused when its text, or its script's text, contained the PowerPoint application name and a quit call anywhere. The reviewer's first finding, and the only one marked critical, was that the check refused the test runner supplied with it. The test file quoted quit lines as fixtures, so running the tests while a deck was open was itself a refused command. The same matching refused a script that attached to PowerPoint and quit only Word, and a command that merely printed the two strings. The verdict was REJECT, with seven findings.

Round one also showed the other direction. A quit reached through `getattr`, a helper module that did the quitting, and a process kill written as a loop all passed, because none of them looked like the pattern.

**The second version reads Python as a syntax tree** and ties each quit to the object it is called on. The same reviewer passed it with modifications. All 43 second-round test cases passed and so did the 58 cases of the guard's full self-test. The reviewer then listed seven more findings, every one reproduced only with constructed input, and every one left unfixed and written into the hook file as a known limit:

- Names are not scoped per function, so a PowerPoint `app` in one function makes a Word `app.Quit()` in another count. False refusal.
- Shell quotes and comments are not parsed, so echoing a quit line is refused. False refusal.
- A probe of PowerPoint that fails inside and still prints an empty list reads as "nothing open". False allow.
- Inline Python quoted in adjacent fragments is not reassembled. False allow.
- With two directory changes in one command, the script may be read from the wrong folder.
- Several quit and kill forms are not seen at all: a quit with no variable, a kill program called by full path, a process id found in one statement and killed in another.
- One matcher slows on very large input: 0.71 seconds at 240 KB, roughly four times slower for each doubling.

The hook's own header calls it a net and says the three rules still apply by hand.

## Has the guard fired since?

Not in a way we can attribute. The audit log holds two open-deck refusals from this guard since the change, both in the same second, 21 seconds before the commit that shipped it. The log row records which guard refused and does not record which of its checks did, so we cannot say whether those two were the new quit check or the older check on writing to an open file. Their timing fits a test run. There is no row after them in the three days to 2026-12-13.

The same window shows two rows where the guard could not reach PowerPoint at all. That is the state behind the third known limit.

## Lessons for agent-driven development

1. **Find out whether you started a process before you stop it.** A handle is not ownership. For a shared desktop application the only safe test is whether the process existed before the script began.
2. **Cleanup code is where an agent's script touches things it did not make.** Setup is scoped by what the script asks for. Teardown is scoped by what the handle can reach.
3. **A rule that shows one API call does not cover the next one by itself.** The standing rule gave one way of attaching as its example, and a script that attached another way still ended in a quit. State the property, here "single instance", and the calls follow from it.
4. **A text-matching guard should be run against its own test file first.** Tests for a guard against dangerous strings are full of dangerous strings. If the guard cannot tell a fixture from an action, the first thing it blocks is its own verification.
5. **Shipping a guard with its limits written beside the code is a legitimate outcome.** The alternative on offer was a third round to close gaps nobody had hit. The limits are listed where the next editor will read them, each one marked as a false refusal or a false allow.
6. **Keep the automation's intermediate files out of the places a person picks files from.** The Recent list is a shared surface. A scratch name that says what the file is costs nothing.

Related: [PM-061](061-the-guard-read-the-words-not-the-effect.md) (a guard that matched words and missed the effect), [PM-060](060-we-measured-which-destructive-actions-our-hooks-actually-block.md) (measuring which destructive actions the hooks stop), [PM-059](059-the-exemption-was-inherited-by-the-whole-command.md) (a hook that judged a whole command by one phrase in it).
