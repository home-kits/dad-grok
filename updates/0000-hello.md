# Update: hello test

- **Date:** (fill in when pushed)
- **From:** helper
- **Risk:** low
- **Touches personal data?** no

## What it is for
A harmless test to make sure the bot can read this repo, ask for approval, and write a report.

## What the bot should do
1. Create a folder `Desktop-Demo` on the bot's cloud computer if it is not there.
2. Create a file `update-test.txt` in it containing the words: "Update test worked."
3. Write the report.

## Files or settings it creates / changes / deletes
- creates: `Desktop-Demo/update-test.txt`
- changes: none
- deletes: none

## Scripts it runs
None.

## How the person can tell it worked
The new file shows in the Computer tab in the Grok Bots app.

## How to undo
Delete `update-test.txt`.

## Test checklist (helper only)
- [ ] Bot asked for approval and waited
- [ ] Saying "Deny" made it skip and report `denied`
- [ ] Bot wrote a report in `reports/`
