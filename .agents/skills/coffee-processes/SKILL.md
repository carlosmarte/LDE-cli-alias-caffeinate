---
name: coffee-processes
description: List running macOS caffeinate processes with full detail (user, PID, start time, flags). Use to check whether the Mac is being kept awake, and by which caffeinate command, before or during a long-running session.
---

# coffee-processes

Equivalent of the `coffee_processes` alias in `coffee.sh`.

Shell aliases are not loaded in the non-interactive shells agents run commands in, so run the
underlying command directly:

```sh
ps aux | grep caffeinate | grep -v grep
```

## Reading the result

- Each output line is one running `caffeinate` process. The last column shows its flags, for
  example `caffeinate -u -t 7200` (a timed alias such as `coffee_two_hours`) or
  `caffeinate -disu` (`coffee_iv_drip`).
- No output and exit status `1` means no `caffeinate` process is running. That is a normal
  result, not an error.

## Related skills

- `coffee-pgrep` when only the PIDs are needed.
- `coffee-crash` to stop caffeinate once the entire long-running session is complete.

macOS only. `caffeinate` does not exist on Linux; say so and stop if the host is not macOS.
