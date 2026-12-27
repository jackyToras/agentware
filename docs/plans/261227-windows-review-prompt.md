# Windows: the reviewers start on a medium-sized change

- **Plan:** `261227-windows-review-prompt`
- **Date:** 2026-12-27
- **Type:** change to the package itself (self-extension)
- **This pull request delivers:** the whole plan

## Goal

On Windows the review step of the loop could not start its reviewers when the review text
(instructions, plan and diff) had between about 32,000 and 65,536 characters. Every reviewer
failed before it started, the step ended with "COULD NOT RUN" and the run was blocked. Seen
with a diff of 22 KB.

**Who is affected.** The loop runs this step only when a run changes the package itself, so this
stopped people who develop the engine on Windows. Runs in other projects skip the step.

**Cause.** The text went on the command line, and to standard input only above 65,536 bytes.
That is right for macOS and Linux. Windows allows 32,767 characters for the whole command
line.

**A second fault with the same cause.** Python reports a command that is too long on Windows
as `FileNotFoundError`, so the message said "agent not found" although the agent was there.

Done means:

- [x] On Windows a review text of any size reaches the reviewer. This holds for a normal
      program such as `claude.exe`; for a `.cmd` file see "Left open on purpose".
- [x] A command that is too long is never reported as a missing program, and a missing program
      still is.
- [x] On macOS and Linux the limit and the command are the same as before.
- [x] No existing test was changed, skipped or made weaker.
- [x] The tests for the fault fail on the old code and pass on the new code.

Not part of this plan: `kb-git commit` with more than about 250 changed notes, which meets the
same Windows limit in another place.

## Design

All of it is in `scripts/agentware_lib/features/reviewagent.py`.

- **Limit:** on Windows a text above 15,000 bytes goes through standard input. Windows quotes
  arguments, and quoting can double a text. 2 x 15,000 plus the rest of the command stays below
  32,767. The limit of 65,536 for the other systems stays.
- **Time limit:** on Windows the text is handed over as a temporary file, not through a pipe.
  With a pipe, Python writes the whole text before it looks at the clock, so an agent that never
  reads would block the review for as long as it lives. macOS and Linux keep the pipe, where the
  time limit covers the writing.
- **Message:** Windows error 206 is named as a command that is too long. If the temporary file
  cannot be made, the message says that.
- The checkup and the repair step start their agents with the same function, so they get the
  fix too.

## Tasks

- [x] **1. Start the reviewers whatever the size of the change, and name the right cause.**
      Tests first: texts around the limit, the longest text with only quotation marks, characters
      outside ASCII, the limits of the other systems, both error messages, and a real process that
      receives every byte of 41,000 characters.
      *Check:* `tests/unit/ops/test_review_injection.py` and the other review tests, the manifest,
      the list of constants, the size limits and `scaffold check`.
- [x] **2. End-to-end test on a Windows PC with the real agent,** once with the old limit and
      once with the new one. The text ends with a code word that the agent has to repeat.
      *Check:* the old limit gives no answer, the new one gives the code word. `steering lint`
      and `gate release` pass.
- [x] **3. Knowledge base.** The note about the defect says what was fixed and what was not.
      *Check:* `index validate` and `worklog scan` pass.

## Decisions

| Decision | Why |
|---|---|
| A lower limit on Windows, and not standard input for every text | Short texts keep the command that the existing tests and stand-ins expect |
| 15,000, and not a value close to 32,767 | It must also hold when every character is quoted. With 17,000 a text of quotation marks gave a command of 34,347 characters |
| A temporary file on Windows only | The pipe works on macOS and Linux, and nothing changes there |
| `eval --record --gate` is a known issue, `gate release` is the check | The first stops before it measures anything, because the knowledge base used here has no gold set. It did so before this change |

## Audit findings

Five reviewers checked the change: correctness, security, use in a new context, unusual
input, and the quality of the tests.

| Finding | Answer |
|---|---|
| Medium, confirmed by three reviewers: texts of 15,001 to about 32,000 characters used to have a working time limit. In the first version they went through a pipe, where an agent that never reads could block the review without end | Fixed with the temporary file. Larger texts had this fault before; it is gone there too |
| Medium, confirmed: no test on macOS or Linux noticed when the Windows limit was switched off, and GitHub tests on macOS only | Fixed: a test goes through the default for both systems on any computer |
| Low and info, confirmed: with a `.cmd` file as the agent the text can still be cut off | Not part of this plan and not new. See "Left open on purpose" |
| Low, uncertain: when an agent is stopped at the time limit and a process that it started keeps the output open, the review waits for that process | Not part of this plan and not new. See "Left open on purpose" |

**The repaired version was not reviewed again.** The loop stops after one round. It was also
stopped while the repair was being checked, because the computer was low on memory. Its last
checks were run by hand.

## Test proof

| What, on Windows 11 | Old code | New code |
|---|---|---|
| Real agent, about 41,000 characters | does not start | answers with the code word, 12 to 17 seconds |
| Message for a command that is too long | "agent not found" | names the length limit |
| Agent that never reads, time limit 3 seconds, 41,000 characters | does not start | stopped after 3 seconds |
| The same with 100,000 characters | 12 seconds, until the agent ended by itself | stopped after 3 seconds |
| All four test tiers | 42 failures | the same 42 failures |

- The 42 failures are the ones listed in pull request 14 and in
  [the plan for the two Windows fixes](261226-windows-jq-and-schedule.md).
- Wrong versions were tried: the old limit, a limit of 17,000, the platform check switched off,
  and the pipe instead of the file. Each one failed a test.
- **Not run on macOS or Linux before this pull request.** The tests check the way those systems
  take on Windows, by passing the name of the system. The GitHub job runs them on macOS.

## What turned out differently

- The plan only changed the limit. The review showed that this alone would break the time limit
  for medium-sized texts, so the temporary file was added.
- The plan named one test file. The tests for the time limit are in a second one,
  `tests/unit/ops/test_review_containment.py`.

Left open on purpose, both were so before this change:

- **`AGENTWARE_CLI` set to a `.cmd` file.** Windows runs such a file through `cmd.exe`, which
  allows 8,191 characters and drops everything after the first line break of an argument. So for
  a text of up to 15,000 bytes the reviewer may not see the diff. Use the path of the `.exe`.
- **A process that outlives its agent.** When an agent is stopped at the time limit and a
  process that it started keeps the output open, the review waits for that process.

## How to undo it

Revert the commit `fix(windows): start the reviewers on a medium-sized change`. Nothing was
migrated and no saved file has a new format, so nothing else has to be put back.
