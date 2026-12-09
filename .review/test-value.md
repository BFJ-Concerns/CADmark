---
title: Test Value and Level
relevance: Changes that add or alter automated tests
---
Whether each test is worth keeping and sits at the right level.

A test earns its place when it would catch a real regression in behaviour
someone can observe, and is the cheapest honest way to catch it. A test
that does neither still costs something: it slows the suite, it breaks on
harmless refactors, and it reads as coverage while protecting nothing.

## What good looks like

- The test asserts on what a user would observe: the script on disk, the
  geometry the kernel built, the file an export wrote, what the renderer
  drew or picked, the events a turn reported. It does not assert on
  internal representation.
- A regression in the thing under test makes the assertion fail, and a
  harmless refactor does not.
- The test sits at the cheapest level that can show the behaviour. The turn
  loop is written over traits and proven against scripted stand-ins for the
  model, the executor and the render source, which is the right level for
  what the loop itself decides. A claim about geometry is proven by running
  the real kernel, and a claim about a picture or a pick by the real render
  pipeline.

## What to flag

- A stand-in doing the work under test. The assertion can only confirm what
  the stand-in was scripted to return, and none of the code under test
  decides whether it passes. A scripted stand-in is the house pattern for
  the turn loop and is not a finding where the assertion is about what the
  loop did with its answers.
- A claim about the real kernel, the real renderer or a real export file
  proven only against a stand-in for it.
- A test that cannot meaningfully fail: a tautological assertion, "it did
  not panic" where a returned value should have been checked, or an
  assertion on a constant the test itself defined.
- A deletion-only test. Its whole purpose is to assert that something no
  longer exists: a removed field, variant or code path. The compiler and
  the behavioural tests that remain already enforce this.
- Fragmented tests that should be one. Several near-identical tests each
  rebuild the same scaffolding to assert one slice of a single flow, where
  one test through the real path would be more honest and break less
  often. Name the suite that is its natural home.
- A redundant test. It covers exactly what another test already covers and
  would catch no failure the other would miss.

## Out of scope

- Whether the code under test is correct.
- Whether code that has no test should have one.
- How tests are named, formatted or placed in files.
- Flakiness, timing and gaps in the test infrastructure.

## Severity

A test that reads as proof and verifies nothing is the serious case,
because it misleads a reader about what is protected: one that only
exercises its stand-in, or one that cannot fail. A deletion-only or
redundant test costs upkeep and suite time and nothing more: it sits at the
bottom of the scale unless it hides a real gap in coverage.
