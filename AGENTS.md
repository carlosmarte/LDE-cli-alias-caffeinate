# AGENTS.md

Instructions for AI coding agents working in or with this repository.

## What this repo is

A single shell file, `coffee.sh`, that defines `coffee_*` aliases around macOS `caffeinate`.
There is no build, no tests, and no dependencies. See `README.md` for what each alias does.

## Task: install `coffee.sh` into the user's `~/.zshrc`

When a user asks you to install, set up, or enable the caffeinate / coffee aliases, follow this
procedure. **Do not download, write, or edit anything until the user has confirmed the plan in
step 2.**

### 1. Decide the install path

- **Default:** `/Users/Shared/LDE/cli-aliases/coffee.sh`
- Use the default unless the user names a different location.
- The default directory may not exist yet. Plan to create it with `mkdir -p`.

### 2. Ask and confirm before doing anything

Present the plan to the user in one short message and wait for an explicit yes. The plan must
state:

1. The source: `https://raw.githubusercontent.com/carlosmarte/LDE-cli-alias-caffeinate/main/coffee.sh`
   (or the local checkout path if the repo is already cloned on this machine).
2. The destination file (the default path above, or the user's override).
3. That the shared loader block (step 4) will be appended to `~/.zshrc`, unless it is already
   there. It sources every `*.sh` file in the directory, not only `coffee.sh`, so list any other
   `*.sh` files already present.
4. Whether the destination file already exists and will be overwritten.
5. Whether `~/.zshrc` already contains the loader (if so, you will not add a duplicate), or an
   older line that sources only `coffee.sh` (if so, ask whether to remove it).

Offer the user the chance to change the destination path. If the user declines or does not
answer, stop. Do not proceed on an assumed yes.

### 3. Pull the file

Only after confirmation:

```sh
mkdir -p "$(dirname "$DEST")"
curl -fsSL https://raw.githubusercontent.com/carlosmarte/LDE-cli-alias-caffeinate/main/coffee.sh -o "$DEST"
```

If the repo is already cloned locally, copying `coffee.sh` from the checkout is acceptable
instead of `curl`. If `curl` fails, report the error and stop. Do not fall back to writing the
aliases from memory.

Sanity-check the download before installing it: the file should be plain text containing only
`alias coffee_...` lines and comments. If it contains anything else, stop and show it to the
user.

### 4. Wire it into `~/.zshrc`

All `LDE-cli-alias-*` repos share one loader block, which sources every `*.sh` file in
`/Users/Shared/LDE/cli-aliases/`. First check what is already there:

```sh
grep -nE 'coffee\.sh|cli-aliases' ~/.zshrc
```

- **The loader, or another loop over that directory, is present:** do not add it again.
- **A line sources only `coffee.sh`:** with the loader, the file would load twice. Ask the user
  whether to remove that line, and remove nothing else.
- **No loader:** append it:

```sh
grep -qF '>>> LDE cli-aliases loader >>>' ~/.zshrc || cat >> ~/.zshrc <<'ZSH'

# >>> LDE cli-aliases loader >>>
# Sources every LDE-cli-alias-* file; (N) = no error when the folder is empty or missing
for _lde_alias_file in /Users/Shared/LDE/cli-aliases/*.sh(N); do
  source "$_lde_alias_file"
done
unset _lde_alias_file
# <<< LDE cli-aliases loader <<<
ZSH
```

**Warnings. Tell the user about any that apply:**

- **Add it once.** Never add a second loader or a per-repo `source` line for this directory.
- **Every `*.sh` file in the directory runs in every new terminal.** Name any file there that you
  did not install, and do not make the directory writable by other users.
- **Name clashes: the last file wins.** Files load in alphabetical order.
- **Keep the files fast.** Commands that run while a file loads slow down every new terminal.
- **zsh only.** `(N)` is a syntax error in bash. For `~/.bashrc`, use the bash version in
  `README.md`.

If the user chose a destination outside that directory, the loader will not find it. Append a
guarded line for that file instead: `[ -f "/their/path/coffee.sh" ] && source "/their/path/coffee.sh"`.

Append only, apart from an older line the user agreed to remove. Do not rewrite or reorder other
content in `~/.zshrc`, and do not touch `~/.zprofile`, `~/.bashrc`, or any other shell file unless
the user asks.

### 5. Verify

Run in a fresh zsh so the user's current shell is not affected:

```sh
zsh -ic 'alias | grep -c coffee_'
```

Expect `16`. Then tell the user to run `source ~/.zshrc` or open a new terminal, and show them
`coffee_one_hour` and `coffee_crash` as the two aliases to try first.

### Summary of guard rails

- Default destination: `/Users/Shared/LDE/cli-aliases/coffee.sh`.
- Always ask and confirm before pulling the file and before editing `~/.zshrc`.
- Never overwrite an existing destination file or `~/.zshrc` line without saying so first.
- Append to `~/.zshrc`; never rewrite it. Add the shared loader at most once.
- Never remove the shared loader when uninstalling a single alias file.
- macOS only. `caffeinate` does not exist on Linux; say so and stop if the host is not macOS.

## Task: update an existing install

Re-run step 3 to the same destination (confirm first, since it overwrites). `~/.zshrc` does not
need to change.

## Task: uninstall

Confirm first, then delete the destination file. Leave the loader in `~/.zshrc`, because other
`LDE-cli-alias-*` files use it. Remove only a line that sources `coffee.sh` by name, if there is one.

## Editing `coffee.sh`

- Keep every alias prefixed `coffee_` and on one line with a trailing `#` comment.
- Keep the README alias table in sync with the file.
- Do not add dependencies beyond what ships with macOS.
