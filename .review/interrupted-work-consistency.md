---
title: Interrupted-Work Consistency
relevance: Changes to how a turn, a script run, an export or the app ends work early (a cancellation, a failure, a dead worker, a shutdown), or to code that changes the script, the project folder, the design history, or what the viewport and code panel show, in more than one step
---
Whether work that ends early leaves the script on disk, the design history
and what the viewport and code panel show agreeing with each other.

The script in the project folder is the design. A turn edits it and runs
it, often several times, and the turn can end between any two of those
steps: the user cancels, the provider fails, the worker process dies or
never becomes ready, the app is closed, an error cuts it short. Exports,
reference images and part renames are shorter operations with the same
exposure. If work ends between two changes that were meant to go together,
the folder is left holding a script nobody accepted, a history step that
does not match the file, a viewport or code panel showing a script that is
no longer on disk, or part of an export. Nothing reports it. The code
compiles, and no test fails unless it was written to end the work at that
point.

A script that passes its time or memory limit does not end the turn. The
worker is killed, but the failure goes back to the AI as a script fault it
can fix and re-run, and the turn carries on. The only question a limit hit
raises here is whether the killed worker is discarded.

Work stops cooperatively. A cancel flag is checked between the steps of a
turn and while waiting on the provider, and the loop that supervises the
worker kills it when the flag is set. Where work is stopped instead by
dropping a future (a `tokio::select!`, a timeout that drops what it was
waiting on, an aborted task), every `.await` that future covers is a point
where the work can end, and the same question applies at each.

## What good looks like

- A turn keeps its contract for what it leaves behind. On completion, the
  last script that executed successfully is on disk, its model is in the
  viewport, and the caller records it as a design step. On failure or
  cancellation, the script the turn started from is back on disk, the
  caller restores the viewport and code panel to match it, and no design
  step is recorded. Every way out of a turn other than completion goes
  through the path that restores.
- The flag is checked after each step that can take long, and a result
  that arrives after the cancellation, a script run or a model's reply, is
  not acted on.
- A file the user depends on, such as the script or an export, is replaced
  through a sibling temporary file renamed into place, so that at every
  instant it holds either its previous contents or the new ones.
- A worker that was killed, or that never became ready, is discarded and
  waited for. It is not used again.
- Shutdown cancels a running turn, closes the command channel and joins the
  orchestrator thread before the GPU device and the runtime are torn down.

## What to flag

An operation is at risk when it makes more than one change that must
agree, and can end between the first of them and the last. The changes
that must agree here are the script on disk and the design step that
records it; the script on disk and what the viewport and code panel show;
a file in the project folder and what the history holds for it; a
reference image and the index entry that names it; and an export file and
the read-back that admits it.

For an operation at risk, ask what is left if the work ends at each point
where it can: a cancellation check, an early return on an error, the death
of the worker, the close of the app. Flag it when you cannot show that
what is left agrees with itself.

The forms it takes in this codebase:

- A way out of a turn that skips the restore: a tool, an error arm, a
  failed write or a cancellation check that returns without putting the
  original script back.
- A result acted on after the cancellation. A script run or a model reply
  that completes as the user cancels is then written, executed or recorded
  as a design step.
- A completed result lost on its way to the caller, so that the script on
  disk has changed and the step that records it never runs.
- A change to the project folder in two steps, such as a file renamed and
  the rename then recorded, where ending between them leaves the folder and
  the history telling different stories.
- A file the user depends on written in place, so that ending partway
  leaves it truncated.
- A worker process left running, or used again, after it was killed or
  failed to start.

## Evidence

The reliable evidence that an operation at risk is safe is a deterministic
test that ends the work at the point in question and asserts on the state
that path owns. The turn loop owns the script on disk and the outcome it
reports, and is written over traits for this: a stand-in model or executor
that cancels or fails at a chosen step shows what the turn leaves behind.
The design step is recorded by the turn's caller from that outcome, so a
claim about history is proven there, and a claim about the worker is
proven against the real worker. A test asserts on disk and history
together only when its claim is that the two agree. An operation at risk
with no such test is a finding, and a fix that arrives without one has not
been shown to work.

## Out of scope

- Data races and memory safety. The compiler enforces these.
- A wrong result that would occur even if the work always ran to
  completion.
- When work may be ended: whether a turn has a ceiling, or where a script's
  limits are set. The concern is what ending leaves behind.
- Whether the sandbox confines what a script can reach.

## Severity

The script on disk is the user's design, so a lost, truncated or
unaccepted script, or a history step that does not match it, is the
gravest case. Next comes a viewport or code panel showing something other
than the script on disk: the user takes it for their design and may build
on it, though the next run puts it right. A worker process left behind
weighs least. A missing test on an operation that otherwise looks sound is
a gap and not a demonstrated fault.

Rate a fault by what it takes to reach it and what it costs the user. One
that an ordinary cancellation, failure or close produces at any moment
weighs more than one that needs the work to end inside a narrow window,
such as a cancellation that lands just as the final reply arrives. One the
user must notice and repair by hand weighs more than one the next action
puts right.
