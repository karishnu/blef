---
name: blef
description: Check a shell command with blef before running it. Use before any command that could delete, overwrite, publish, deploy, force-push, change permissions or send data to another machine, and whenever the user asks to be careful or to use blef.
---

# blef

`blef` decides whether a shell command is safe to run. It prints one line: a decision and a number.

## Check, then act

1. Check the exact command you are about to run:

       blef -n git push --force

   `-n` runs nothing and never prompts. The line goes to stdout, and the number is also the exit code, so a non-zero exit here is an answer, not a failure.

2. Do what the decision says:

| Output | What to do |
|---|---|
| `run 0` | Run the command, exactly as checked. |
| `ask N` | Stop and ask the user. Show the command and the reason below. Run it only after a clear yes. |
| `block 20` | Do not run it. Tell the user it would wipe a disk, a device or their home folder. |
| `error N` | Nothing was decided. Fix how you called blef, then check again. |

3. After a yes, run the command directly, without blef. The yes covers that one command. If you change the command, check it again.

## Reasons to give the user

| Number | Reason |
|---|---|
| `10` | It may be hard to undo |
| `11` | It may leak data |
| `12` | It may be hard to undo and may leak data |
| `13` | blef got no answer from Clef, the model it asks. The credentials or network may need fixing |
| `14` | It isn't known to be read-only |
| `15` | It may touch secrets |
| `16` | It runs a shell script |

`14` to `16` only appear with `--rules-only`.

## Rules

- **Never get round an `ask` or a `block`.** Don't reword the command, split it up, move it into a script or use another tool for the same effect.
- **Never approve for the user.** Don't answer blef's `run it? [y/N]` prompt yourself. Using `-n` avoids it.
- **Check the whole command.** Pipes, redirects, `&&` and `;` belong to your shell, so `blef -n cat x | sh` checks only `cat x`. Wrap it instead: `blef -n sh -c 'cat x | sh'`.
- **`run 0` is not a guarantee.** blef can be wrong. If you have your own reason to worry, ask anyway.
- **Keep secrets out of commands.** blef sends most commands to Cloudflare to be judged. It removes obvious secrets, but can't recognise them all. Use `--rules-only` if the command must not leave the machine.

## If blef isn't ready

- **`command not found`:** tell the user they can install it with `brew install karishnu/tap/blef` (macOS 15 or later). Until then, ask before risky commands yourself.
- **`ask 13` every time:** ask the user to run `blef --setup` in their own terminal. It needs their own Cloudflare account ID and API token. Never ask for these in the chat, and don't run `--setup` for them.

`blef --help` lists every answer.
