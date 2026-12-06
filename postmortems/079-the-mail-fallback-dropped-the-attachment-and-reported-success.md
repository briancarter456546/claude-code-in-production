# The mail fallback dropped the attachment and reported success, so the ledger recorded a backup that was never delivered

**Keywords:** email fallback drops attachment silently, send function returns True without attachment, graceful degradation hides data loss, boolean return value too coarse, off-site backup never delivered, checkpoint recorded archive hash for unsent file, relay payload size limit, fail closed on partial delivery, caller trusted success flag, degraded success must be a distinct result

**Incident date:** 2026-11-30 · **Internal refs:** #3572, #3348, #3610, #2966 · **Status:** **mitigated at the one caller that was hit; the mail module is unchanged at publication.** The next version of the sealing tool turns the fallback off for the owner-copy send.

---

## What broke

A long supervised build keeps a sealed record of its plans, tickets and review replies. At each checkpoint, the sealing tool does two things. It emails a short notice, and it emails an "owner copy": one zip archive of every sealed record, sent to a mailbox outside the machines the build runs on. The owner copy is the only copy that the agents cannot rewrite.

Checkpoint 2 ran on 2026-11-30. The sealing tool built the archive, sent it, and appended a row to the checkpoint list. The row says the owner copy went, that the archive held 321 files, and what its SHA-256 was.

The email arrived with no attachment. The row describes an off-site copy that did not exist.

Nothing failed. Every function returned what it was written to return.

## How it was detected

The operator opened the email. His message to the session was that the 10:14 AM checkpoint email had no attachment.

No program noticed. The sealing tool had a check for exactly this case, and the check passed.

## Root cause

**The mail module had a fallback, and the fallback had a size limit.** The mail provider accepts sends only from authorised network addresses. The authoring machine's address changes, so three weeks earlier (2026-11-09 by the module's own change note) the module gained a fallback: when the provider refuses the address, hand the prepared message to the server, whose address is authorised. The message travels on one command line, so the fallback caps the encoded payload at 200,000 characters.

**Over the cap, the fallback removed the attachment and carried on.** The code path is short. If the payload is too big and has an attachment, drop the attachment, append one line to the body naming the files left off, and re-encode. If the smaller payload fits, send it. If the server reports the send went, return `True`.

**The caller's check was correct and could not see it.** The sealing tool treated a false return as fatal: if the owner copy could not be sent, raise, and record no checkpoint. That is the right rule. The mail function returns one boolean, and that boolean meant "a message was sent". It carried no signal for "the message was sent without the part you sent it for".

**The fallback was a kindness for the common case.** Most messages from this module are notices to the operator. For a notice, arriving without a large attachment beats not arriving. The note appended to the body was the designed signal, and it is a signal to a human reader. A program that calls the function never reads the body of its own email.

**The fallback's tests had no attachment case.** The test file for the fallback exercises the route and the off switch. It has no test in which an attachment is over the cap.

The confirming measurement was a direct send from the authoring machine with the fallback switched off. The provider refused it with an unauthorised-address error, which is the condition that triggers the fallback.

## Blast radius

- **One checkpoint row claimed an off-site copy that was not delivered.** The row is in an append-only list. The archive fingerprint in it is the fingerprint of a real file that was built and then never left the machine.
- **The gap was caught the same day, because a person looked.** Had the operator not opened the email, the next reader of the checkpoint list would have had no reason to doubt it.
- **The fallback had been live for three weeks.** Three other scheduled scripts pass attachments through the same function. We have not checked whether any of their sends were over the cap and went through the fallback. A send that runs on the server never takes the fallback, by design.
- **Trust cost.** The owner copy exists so that the record does not depend on the agents' word. Its first real use depended on the agents' word.

## The fix

**The repair.** A resend script builds the archive, unpacks it and compares every file with the seal lists, and sends with the fallback switched off. With the fallback off, the send carries the zip or fails and says so. Run from the server, the provider accepted the send with the archive attached. The record we read does not confirm that the operator has seen the attachment arrive.

**The caller fix, shipped in the next version of the sealing tool.**

- The owner-copy send sets the fallback switch to off for that send only, and restores it afterwards, also on an error.
- A checkpoint row is written only after a send that carried the archive.
- When the direct send fails, the tool writes a pending candidate file, writes no list row, exits non-zero and prints the command to run on the server. The row is appended only when that server-side send goes through.
- The build ticket specifies a self-test with a fake mailer that fails when the fallback is off, and requires that no row is written.

**The class fix, not built.** The mail module still drops an over-cap attachment and returns `True`. Every other caller that needs an attachment has to know to set the switch. The module-level repair is for the function to report what it delivered: either refuse when a caller-supplied attachment cannot go, or return a result that distinguishes "sent whole" from "sent without attachments". A task carries it.

## Has the guard fired since?

The pending-candidate route exists in the sealing tool. We did not run its self-test for this write-up, and we did not count how many live checkpoints have gone through it. The mail module has no guard, so there is nothing to fire.

## Lessons for agent-driven development

1. **A fallback that sheds part of the work must not return the same value as the full path.** The moment a function can succeed partially, a boolean is too small a return type. Callers written before the fallback existed will read the old meaning into the new value.
2. **A warning inside the artifact is not a signal to the program that made it.** The dropped-attachment note went into the email body. The only reader who could act on it was the human at the far end.
3. **"Fail closed" at the caller is only as good as the callee's definition of failure.** The sealing tool refused to record a checkpoint on a failed send. It could not refuse on a send that was redefined as a success one layer down.
4. **Record what was verified at the destination, not what was handed to the transport.** The row stored the fingerprint of the file that was built. Nothing compared it with what left the machine.
5. **When adding a degraded path, test the degraded case with the payload that matters most.** The fallback was tested for reaching the server. It was never tested with an attachment over its own cap.

Related: [PM-033](033-production-degraded-politely.md) (a degraded path that looked healthy), [PM-064](064-http-200-for-a-command-that-failed.md) (a success code for a failed command), [PM-028](028-the-push-that-lied.md) (a transport's success message that did not mean delivery).
