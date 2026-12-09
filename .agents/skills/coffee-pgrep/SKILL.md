---
name: coffee-pgrep
description: Print the PIDs of running macOS caffeinate processes. Use for a quick, script-friendly check of whether caffeinate is running, for example to confirm it started or to confirm it is gone after coffee-crash.
---

# coffee-pgrep

Equivalent of the `coffee_pgrep` alias in `coffee.sh`.

Shell aliases are not loaded in the non-interactive shells agents run commands in, so run the
underlying command directly:

```sh
pgrep caffeinate
```

## Reading the result

- One PID per line, exit status `0`: that many `caffeinate` processes are running.
- No output, exit status `1`: none are running. That is a normal result, not an error.

## Related skills

- `coffee-processes` when the flags, owner, or start time of each process are needed.
- `coffee-crash` to stop caffeinate once the entire long-running session is complete.

macOS only. `caffeinate` does not exist on Linux; say so and stop if the host is not macOS.
