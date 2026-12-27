# Windows: plain line ends from `jq`, and no schedule that never runs

- **Plan:** `261226-windows-jq-and-schedule`
- **Date:** 2026-12-26
- **Type:** change to the package itself (self-extension)
- **This pull request delivers:** the whole plan

## Goal

Two defects on Windows, both reproduced on `main` at `c8ca279` before any code changed:

1. **Schedules.** `dream --install-schedule` and `tick --install-schedule` treated every
   system that is not macOS as having cron. Without a `crontab` command they wrote a file
   that nothing reads, said "installed" and exited 0. Nothing ever ran.
2. **Logs.** `jq.exe` ends every line with CR LF, so carriage returns reached files that
   must be plain JSON lines, such as `metrics.jsonl` and `live.jsonl`.

Done means:

- [x] No file that the hooks or the loop write through `jq` on Windows holds a carriage
      return from `jq`.
- [x] Without `jq`, the loop still stops with its message and the hooks still use Python.
- [x] Without `crontab`, both install commands exit 2, write nothing and never say
      "installed".
- [x] With `crontab`, and on macOS, both commands behave as before.
- [x] Every new test fails on the old code and passes on the new code.

Not part of this plan: scheduling on Windows. That needs Task Scheduler and is separate
work.

## Design

- **`jq`:** `scripts/hooks/python.sh`, which the hooks and the loop both source, defines a
  function `jq` that calls `command jq -b "$@"`. It does so only on Windows, and only when
  `command jq -b -n 1` works. That one probe covers both cases where the function must not
  exist: no `jq` at all, where `command -v jq` would find the function and hide the missing
  program, and jq 1.6 or older, which has no `-b`. No call site changes.
- **Schedules:** one shared check in `features/dreamsched.py`, also used by
  `ops/tickcmd.py`. It runs after the refusals that were already there and before anything
  is written. It prints one line that says nothing was scheduled and why.

## Tasks

- [x] **1. Every `jq` call writes plain line ends on Windows.** Tests first, with a stand-in
      `jq` that writes CR LF unless it gets `-b`: one hook, one loop writer, a Linux shell, no
      `jq`, and a `jq` that rejects `-b`.
      *Check:* `tests/integration/test_windows_jq_line_ends.py`, and the existing tests for
      the Python lookup, the loop events and the logs.
- [x] **2. No schedule is installed without `crontab`.** Tests first: exit code 2, a message
      on stderr, no "installed", no file, and an install with `crontab` that still works, as
      text and as JSON. The guide, the onboarding skill and the changelog say the same.
      *Check:* `tests/unit/ops/test_tick_schedule.py`,
      `tests/unit/features/test_dream_scheduler.py`, the manifest check, `scaffold check`, the
      size limits and the link check.
- [x] **3. End-to-end test on a Windows PC** with the real `jq`, on the old and the new code,
      in a throwaway home and knowledge folder.
      *Check:* no carriage return in the logs, both commands exit 2 and leave no file,
      `steering lint` and `gate release` pass.
- [x] **4. Knowledge base.** The notes about both defects say what was fixed and what was not.
      *Check:* `index validate` and `worklog scan` pass.

## Decisions

| Decision | Why |
|---|---|
| The `jq` function stands at the end of `python.sh`, below the block that runs when the file is executed | The CLI executes this file for every command on Windows and never calls `jq`. It would pay about 50 ms each time |
| Windows is refused even when a `crontab` is found | The lookup there also accepts a `crontab.js` or `crontab.cmd` in the current folder, and a real one could not run a line that holds a Windows path |
| jq 1.6 or older stays as it was, carriage returns included | It rejects `-b`, so every call would fail |
| `eval --record --gate` is a known issue, `gate release` is the check | The first stops before it measures anything, because the knowledge base used here has no gold set. It did so before this change |

## Audit findings

Five reviewers checked the change: correctness, security, use in a new context, unusual
input, and the quality of the tests.

| Finding | Answer |
|---|---|
| Medium, confirmed: a script named `crontab` in the current folder brings the false "installed" back on Windows | Fixed: Windows is always refused. Tried with the real commands and both kinds of file |
| Low: on a Linux without `crontab`, onboarding turned dream on and then could not schedule it | Fixed: onboarding looks for `crontab` before it offers the step |
| Info: the new test file was not in the reviewed diff | It was untracked at that time. It is part of this pull request |

**The review step did not finish.** All five reviewers reported, then a usage limit ended the
step while their findings were being checked. They have not seen the final version.

## Test proof

| What | Old code | New code |
|---|---|---|
| Carriage returns in the logs of a complete loop run with a stand-in agent, real jq 1.8.2 | 4 | 0 |
| Carriage returns in the output of the session start hook | 6 | 0 |
| `dream` and `tick --install-schedule` on Windows, both jobs turned on | exit 0, "installed (cron)", two files that nothing reads | exit 2, nothing on stdout, no file |
| All four test tiers on Windows, 7,559 tests | 42 failures | the same 42 failures |

- 32 of the 42 failures are listed in pull request 14. The other 10 are loop tests that are
  skipped unless `jq` is installed. After that run only the wording of the refusal changed,
  and the affected groups were run again.
- Ten wrong versions of the fixes were tried, such as no check for macOS, no probe for `-b` or
  a dropped `"$@"`. Each one failed a test.
- macOS: the required GitHub job passed on `320a016`.
- **Not tested on a real Linux.** Linux, with and without `crontab`, was tested with stand-ins
  only.

## What turned out differently

- The plan put the `jq` function next to the Windows check. It moved to the end of the file.
- The plan refused only when no `crontab` is found. Since the review, Windows is always
  refused.
- The message on Windows names the missing support, not the missing `crontab`.
- Onboarding checks first and then offers the step. The plan only named Windows there.

Left open on purpose:

- When `crontab` exists but rejects the table, both commands still say "installed".
- Without `jq`, the Python fallback of the hooks still writes carriage returns for values with
  several lines.

## How to undo it

Revert `320a016` (`jq`) and then `c58810b` (schedules). Tried: apart from this document, the
result is the same as `main` before the change.

- Only `jq`: revert `320a016`. It reverts cleanly.
- Only the schedules: revert `c58810b`. `CHANGELOG.md` conflicts, because the two entries stand
  next to each other. Keep the entry about `jq`.

Nothing was migrated and no saved file has a new format, so nothing else has to be put back.
