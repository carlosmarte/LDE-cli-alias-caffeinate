# LDE-cli-alias-caffeinate

Shell aliases around macOS `caffeinate` so your Mac stays awake while a long build, download, or
remote session runs. All aliases are prefixed `coffee_` and live in a single file, [`coffee.sh`](coffee.sh).

## Aliases

| Alias | Runs | What it does |
|---|---|---|
| `coffee_one_hour` | `caffeinate -u -t 3600 &` | Keeps the system awake for 1 hour, in the background. |
| `coffee_two_hours` | `caffeinate -u -t 7200 &` | Keeps the system awake for 2 hours, in the background. |
| `coffee_five_hours` | `caffeinate -u -t 18000 &` | Keeps the system awake for 5 hours, in the background. |
| `coffee_ten_hours` | `caffeinate -u -t 36000 &` | Keeps the system awake for 10 hours, in the background. |
| `coffee_fifteen_hours` | `caffeinate -u -t 54000 &` | Keeps the system awake for 15 hours, in the background. |
| `coffee_one_day` | `caffeinate -u -t 86400 &` | Keeps the system awake for 1 day, in the background. |
| `coffee_two_days` | `caffeinate -u -t 172800 &` | Keeps the system awake for 2 days, in the background. |
| `coffee_three_days` | `caffeinate -u -t 259200 &` | Keeps the system awake for 3 days, in the background. |
| `coffee_no_idle_sleep` | `caffeinate -i` | Prevents idle sleep until you press `Ctrl-C`. |
| `coffee_no_sleep` | `caffeinate -d` | Prevents the display from sleeping until you press `Ctrl-C`. |
| `coffee_awake` | `caffeinate` | Prevents idle sleep (default assertion) until you press `Ctrl-C`. |
| `coffee_iv_drip` | `caffeinate -disu &` | Display, idle, system and user-activity assertions, in the background, until killed. |
| `coffee_processes` | `ps aux \| grep caffeinate` | Lists running `caffeinate` processes via `ps`. |
| `coffee_pgrep` | `pgrep caffeinate` | Lists running `caffeinate` PIDs via `pgrep`. |
| `coffee_crash` | `pkill caffeinate` | Terminates every running `caffeinate` process. |
| `coffee_type` | `pmset -g assertions` | Shows the current power-management assertions. |

Aliases ending in `&` return immediately and keep running in the background. Stop them with
`coffee_crash`.

## Install

The aliases are sourced from `~/.zshrc`. The recommended location for the file is
`/Users/Shared/LDE/cli-aliases/coffee.sh` so it is shared across users on the machine.
The loader below reads only that folder; to keep the file elsewhere, source it directly.

```sh
mkdir -p /Users/Shared/LDE/cli-aliases
curl -fsSL https://raw.githubusercontent.com/carlosmarte/LDE-cli-alias-caffeinate/main/coffee.sh \
  -o /Users/Shared/LDE/cli-aliases/coffee.sh

# add the shared loader to ~/.zshrc, unless it is already there
grep -qF '>>> LDE cli-aliases loader >>>' ~/.zshrc || cat >> ~/.zshrc <<'ZSH'

# >>> LDE cli-aliases loader >>>
# Sources every LDE-cli-alias-* file; (N) = no error when the folder is empty or missing
for _lde_alias_file in /Users/Shared/LDE/cli-aliases/*.sh(N); do
  source "$_lde_alias_file"
done
unset _lde_alias_file
# <<< LDE cli-aliases loader <<<
ZSH

source ~/.zshrc
```

Or, if you have this repo cloned, source it straight from the checkout:

```sh
echo 'source /path/to/LDE-cli-alias-caffeinate/coffee.sh' >> ~/.zshrc
```

### The `~/.zshrc` loader

One loader block in `~/.zshrc` serves every `LDE-cli-alias-*` repo. It sources each `*.sh` file in
`/Users/Shared/LDE/cli-aliases/`, so adding another alias file needs no further `~/.zshrc` edit:

```zsh
# >>> LDE cli-aliases loader >>>
# Sources every LDE-cli-alias-* file; (N) = no error when the folder is empty or missing
for _lde_alias_file in /Users/Shared/LDE/cli-aliases/*.sh(N); do
  source "$_lde_alias_file"
done
unset _lde_alias_file
# <<< LDE cli-aliases loader <<<
```

> [!WARNING]
> - **Add it once.** The block is shared by all `LDE-cli-alias-*` repos. Do not add one per repo.
> - **Remove older single-file lines.** If `~/.zshrc` still has a line such as
>   `[ -f /Users/Shared/LDE/cli-aliases/coffee.sh ] && source ...`, delete it, or the file loads twice.
> - **Every `*.sh` file in the folder runs in every new terminal.** Keep only files you trust there,
>   and do not make the folder writable by other users. Other file types are ignored.
> - **Name clashes: the last file wins.** Files load in alphabetical order, so if two define the
>   same name, the later filename takes effect.
> - **Keep the files fast.** A command that runs while a file loads, such as `$(brew --prefix)` or
>   `eval "$(tool init)"`, slows down every new terminal. Put it inside a function instead.
> - **zsh only.** `(N)` is a syntax error in bash. In `~/.bashrc`, use the version below.

```bash
for _lde_alias_file in /Users/Shared/LDE/cli-aliases/*.sh; do
  if [ -f "$_lde_alias_file" ]; then source "$_lde_alias_file"; fi
done
unset _lde_alias_file
```

### Installing with an AI agent

[`AGENTS.md`](AGENTS.md) contains step-by-step instructions for a coding agent (Claude Code,
Codex, Cursor, etc.) to install `coffee.sh` into your `~/.zshrc`. The agent defaults to the
shared path above and asks for confirmation before downloading or editing anything.

## Update

Re-run the `curl` command above to overwrite the file with the latest version, then
`source ~/.zshrc` or open a new shell.

## Uninstall

Delete the file. Leave the loader in `~/.zshrc`, because other `LDE-cli-alias-*` files use it:

```sh
rm /Users/Shared/LDE/cli-aliases/coffee.sh
```

## Verify

```sh
alias | grep coffee_
coffee_one_hour
coffee_processes   # should show one caffeinate process
coffee_crash
```

## License

[MIT](LICENSE)
