# Update: storage check

- **Date:** 2026-12-31
- **From:** helper
- **Risk:** low
- **Touches personal data?** no

## What it is for
A first useful job: find out how full the bot's own cloud computer is, as a start for cleaning it up. It only looks at totals. It does not open or list any files.

## What the bot should do
1. Run one read-only command: `df -h /` (shows total, used and free space).
2. Tell the person the result in plain words, like "Your cloud computer is about 30% full."
3. Write the report in this chat.

## Files or settings it creates / changes / deletes
- creates: none
- changes: none
- deletes: none

## Scripts it runs
- `df -h /` only. It prints disk totals and changes nothing.

## How the person can tell it worked
The bot says how full the cloud computer is, in plain words.

## How to undo
Nothing to undo.
