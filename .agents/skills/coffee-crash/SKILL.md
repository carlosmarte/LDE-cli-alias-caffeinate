---
name: coffee-crash
description: Terminate every running macOS caffeinate process so the Mac can sleep again. Use once the entire long-running session (build, download, migration, multi-step agent task) is fully complete, or when the user asks to stop caffeinate. Do not use between steps of a session that is still in progress.
---

# coffee-crash

Equivalent of the `coffee_crash` alias in `coffee.sh`. It releases the keep-awake that aliases
such as `coffee_one_hour`, `coffee_one_day`, or `coffee_iv_drip` started.

## When to run it

Run it once, as the last step, when the whole long-running session is complete:

- Every task the user asked for in the session is finished, including verification and any
  final report or commit.
- No background job that the session started is still running (builds, downloads, test runs,
  sub-agents). If one is, wait for it first.

Do not run it between steps, after a single sub-task, or when a step fails and the session will
be retried or continued. Ending the keep-awake early lets the Mac sleep mid-session.

Also run it whenever the user explicitly asks to stop caffeinate.

## Procedure

Shell aliases are not loaded in the non-interactive shells agents run commands in, so run the
underlying commands directly.

1. Check what is running:

   ```sh
   ps aux | grep caffeinate | grep -v grep
   ```

   If there is no output, nothing needs to be stopped. Say so and finish.

2. Terminate all of them:

   ```sh
   pkill caffeinate
   ```

   Exit status `1` means no process matched, which is fine.

3. Confirm they are gone:

   ```sh
   pgrep caffeinate
   ```

   Expect no output and exit status `1`. If PIDs remain, report them to the user rather than
   escalating to `kill -9` or `sudo`.

4. Tell the user caffeinate was stopped and the Mac can sleep normally again.

## Scope

`pkill caffeinate` stops every `caffeinate` process owned by the current user, including any
that this session did not start. If step 1 shows a process the session did not start and the
user has not asked for it to be stopped, ask before running step 2.

macOS only. `caffeinate` does not exist on Linux; say so and stop if the host is not macOS.
