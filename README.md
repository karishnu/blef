# blef

Checks a shell command before running it. Written in [Blood](https://blood-lang.org), with [Clef](https://developers.cloudflare.com/workers-ai/models/clef-flash/) judging anything the fixed rules don't cover.

    blef cat notes.txt            # reads only: runs straight away
    blef git push --force         # asks Clef, then asks you if it looks risky
    blef -n git push --force      # says what would happen, runs nothing

## What happens to a command

1. **Fixed rules** (`rules.blood`). Known read-only programs run at once. A few disasters, such as deleting your home folder, are always blocked.
2. **Clef** (`clef.blood`) gets everything else, with two questions: is it hard to undo, and could it leak data? If both answers are under 20%, it runs.
3. **You** are asked about the rest, including whenever Clef is slow, down or unclear. With no terminal to ask on, the answer is no.

## What it prints

One line: the decision and a number.

| Output | Meaning |
|---|---|
| `run 0` | Allowed |
| `ask 10` | May be hard to undo |
| `ask 11` | May leak data |
| `ask 12` | May be hard to undo and may leak data |
| `ask 13` | No answer from Clef (check credentials and network) |
| `ask 14` | Not known to be read-only (`--rules-only`) |
| `ask 15` | May touch secrets (`--rules-only`) |
| `ask 16` | Runs a shell script (`--rules-only`) |
| `block 20` | Would wipe a disk, a device or your home folder |
| `error 2` | blef was called incorrectly |
| `error 3` | An argument is not valid UTF-8 |
| `error 126` | The command could not be started |
| `error 127` | The command was not found |

`blef --help` prints the same list. A number never changes meaning.

- **With `-n`**, the line goes to stdout and the number is also the exit code. It never prompts.
- **Without `-n`**, the line goes to stderr before the command starts, so stdout stays the command's own. If the command runs, the exit code is the command's. If not, it is blef's number.
- After `ask`, blef prompts if there is a terminal, and prints `run 0` if you say yes. `run 0` followed by `error 126` or `error 127` means the command never started.
- **`--rules-only`** skips Clef, so the same command and `HOME` always give the same line. Otherwise the scores come from a model, so an outage or a model update can change the decision.

Agents and harnesses should call `blef -n COMMAND`, ask a person on any `ask`, then run the command directly once it is approved.

## Teach your agent to use it

[`skills/blef/SKILL.md`](skills/blef/SKILL.md) tells a coding agent when to check a command and what to do with each answer. For Claude Code:

    mkdir -p ~/.claude/skills/blef
    curl -fsSL https://raw.githubusercontent.com/karishnu/blef/main/skills/blef/SKILL.md -o ~/.claude/skills/blef/SKILL.md

A skill is guidance, not enforcement: the agent can still forget to check.

## Install

On a Mac (macOS 15 or later, Apple silicon or Intel):

    brew install karishnu/tap/blef
    blef --setup

`blef --setup` asks for **your own** Cloudflare account ID and API token, and keeps them in your macOS Keychain. blef comes with neither. Get both from the [Workers AI page](https://dash.cloudflare.com/?to=/:account/ai/workers-ai) under **Use REST API**. Requests to Clef count towards your own Cloudflare account.

`CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` override the Keychain if set. Without either, blef still works, but asks about every command that isn't on the read-only list (`ask 13`).

To remove the saved values:

    security delete-generic-password -s blef -a account-id
    security delete-generic-password -s blef -a api-token

### From source

With [Blood](https://blood-lang.org) 0.0.26:

    blood build --release -o bin/blef

## Limits

- **It is a seatbelt, not a sandbox.** Clef can be confidently wrong, and the rules are easy to get around on purpose.
- **Commands are sent to Cloudflare** when Clef is asked. Obvious secrets are removed first, but not every secret can be recognised.
- **The 20% limit is a guess.** Tune `ask_at` in `policy.blood` on your own commands.
- Pipes and redirects belong to your shell: in `blef cat x | sh`, only `cat x` is checked. Use `blef sh -c '...'` to check all of it.
- When input is piped in, blef can't ask you, so it refuses anything it would have asked about.

## Tests

    blood test

`policy_tests.blood` model-checks the same functions `main.blood` uses. In every reachable state, a command only runs if a rule, Clef or a person approved it. That covers the decision flow, not whether the rules or Clef judge a command correctly.

## Licence

[MIT](LICENSE)
