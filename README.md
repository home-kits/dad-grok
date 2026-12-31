# Grok Bot Helper Kit

A private repo where the **helper** (the son, using Claude Code) leaves updates, and the **person's Grok Bot** reads them, shows what it would change, and only acts after the person taps Approve on their phone.

One kit, one copy per person. Each copy is its own private repo, its own Grok account, its own bot. Copies never share files or memory.

## Who does what
| Who | Does |
|---|---|
| Helper (Claude Code) | Writes an update file in `updates/`, pushes it |
| Person (phone) | Says "check for updates", reads the summary, taps Approve or Deny |
| Grok Bot | Pulls, summarizes, waits for approval, applies, writes a report in `reports/` |

## Folders
- `BOT-INSTRUCTIONS.md`: the bot's standing rules (paste into the bot once)
- `PHONE-PROMPTS.md`: short things the person types or says
- `updates/`: helper to bot. One file per update, named `YYYY-MM-DD-NN-short-name.md`
- `reports/`: bot to helper. One file per update, same name
- `templates/`: blank update and report formats
- `scripts/`: small, read-only helper scripts (each one explained in its update)

## The flow
1. Helper writes `updates/<name>.md` from `templates/update-template.md`, pushes.
2. Person: "Check for updates."
3. Bot pulls, finds new updates with no matching report.
4. Bot says in plain words what it wants to change, which files, and whether anything is deleted.
5. Person approves or denies on the phone. No answer = nothing happens.
6. Bot applies only what was approved, writes `reports/<name>.md`, pushes it.
7. Helper reads the report and goes on.

## Never in this repo
Passwords, codes, tokens, API keys, bank or tax info, addresses, ID numbers, photos of documents, the person's real files, or anything copied from their accounts. Reports say what was done, never what was inside a file.

## Setup, helper (after the Creator says go)
1. Make a **private** repo for this person only.
2. Copy this kit into it, push.
3. Give the person's GitHub account access, or make the repo under an account they own. Never handle their password or login codes.
4. Test with `updates/0000-hello.md` (creates one harmless text file).

## Setup, person
1. Open the Grok Bots app, open the helper bot.
2. Paste `BOT-INSTRUCTIONS.md` as its standing instructions (the helper shows how, on the phone).
3. Say "Check for updates." Approve the hello test.

## Limits to test first
- Whether the bot can run git, or only read GitHub through a connected app. The test above answers it.
- Whether the bot truly waits for approval, or only says it does. The test must show it stops and asks.
