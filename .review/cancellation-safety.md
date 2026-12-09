---
title: Cancellation and Early-Exit Safety
relevance: Changes to how a turn, a script run, an export or the worker process is cancelled, timed out, killed or shut down, or to code that changes the script, the project folder or the design history in more than one step
---
Whether work that ends early leaves the script on disk, the design history
and the model on screen agreeing with each other.

The script in the project folder is the design. A turn edits it and runs it
in a worker process, often several times, and it can end at any of those
steps: the user cancels, the provider fails, the worker is killed for
passing a limit, the app is closed. If that lands between two changes that
were meant to go together, the folder is left holding a script nobody
accepted, a history step that does not match the file, a model on screen
built from a script that is no longer on disk, or part of an export.
Nothing reports it. The code compiles, and no test fails unless it was
written to end the work at that point.

Cancellation here is cooperative. A `CancelFlag` is polled between the
steps of a turn, while waiting on the provider, and by the loop that
supervises the worker, which kills the process when the flag is set. A
change that adds a `tokio::select!`, a `timeout` that drops its future or a
task that is aborted brings a second way to stop, at any `.await`, and the
same question then applies at each one.

## What good looks like

- A turn keeps its contract for what it leaves behind. On completion, the
  last script that executed successfully is on disk and the model it built
  is on screen. On failure or cancellation, the script the turn started
  from is back on disk and the caller restores the model it had. Every way
  out of a turn goes through the path that restores.
- The flag is checked after each step that can take long, and a result
  that arrives after the cancellation is not acted on.
- A file is replaced through a sibling temporary file renamed into place,
  so that it holds at every instant either its previous contents or the
  new ones.
- A worker that was killed, or that never became ready, is discarded and
  waited for. It is not used again.
- Shutdown cancels a running turn, closes the command channel and joins
  the orchestrator thread before the GPU device and the runtime are torn
  down.

## What to flag

An operation is at risk when it makes more than one change that must agree,
and can end between the first of them and the last. The changes that must
agree here are the script on disk and the history step that records it,
the script and the model on screen, a file in the project folder and what
git has staged for it, a reference image and the record that names it, and
an export file and the check that admits it.

For an operation at risk, ask what is left if the work ends at each point
where it can: a cancellation check, an early return on an error, the kill
of the worker, the close of the app. Flag it when you cannot show that what
is left agrees with itself.

The forms it takes in this codebase:

- A way out of a turn that skips the restore: a tool, an error arm or a
  cancellation check that returns without putting the original script
  back.
- A result acted on after the cancellation. A script run or a model answer
  that completes as the user cancels is then written, executed or recorded
  as a design step.
- A change to the project folder in two steps, such as a file renamed and
  the rename then staged, where ending between them leaves the folder and
  the history telling different stories.
- A file the user depends on written in place, so that ending partway
  leaves it truncated.
- A worker process left running, or used again, after it was killed or
  failed to start.

The only reliable evidence that an operation at risk is safe is a
deterministic test that ends the work at the point in question and asserts
what is on disk and in the history afterwards. An operation at risk with no
such test is a finding, and a fix that arrives without one has not been
shown to work. The turn loop is written over traits for this purpose: a
stand-in model or executor that cancels or fails at a chosen step shows
what the turn leaves behind.

## Out of scope

- Data races and memory safety. The compiler enforces these.
- A wrong result that would occur even if the work always ran to
  completion.
- Whether the sandbox confines what a script can reach.

## Severity

The script on disk is the user's design, so a lost, truncated or
unaccepted script, or a history that cannot return to what it records, is
the gravest case. A model on screen that is out of step with the script is
put right by the next run and weighs less, as does a worker process left
behind. A missing test on an operation that otherwise looks sound is a gap
and not a demonstrated fault.

Cancelling a turn and closing the app are ordinary things for a user to do,
so a path that ends early is not a rare one. What decides the weight is
whether the disagreement reaches the project folder and what the user loses
when it does.
