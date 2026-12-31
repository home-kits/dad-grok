# Update: sample invoice (demo only)

- **Date:** 2026-12-31
- **From:** helper
- **Risk:** low
- **Touches personal data?** no

## What it is for
A show-and-tell. It makes a clearly fake invoice so Dad can see how a job goes from the helper, to the bot, to his phone for approval, to a finished file. Every name and number in it is made up.

## What the bot should do
1. Create a folder `Desktop-Demo` on the bot's cloud computer if it is not there.
2. Create a file `sample-invoice.txt` in it with exactly the text in the box below.
3. Tell the person it is done and where to find it. Report in this chat.

```
*** SAMPLE ONLY - NOT A REAL INVOICE ***

INVOICE #0001
Date: January 1

From:  Sample Company
To:    Example Customer

Item                         Qty    Price     Total
Demo service                  2     $50.00    $100.00
Demo materials                1     $25.00     $25.00

Subtotal                                      $125.00
Tax (example 5%)                                $6.25
TOTAL DUE                                     $131.25

All names and numbers are made up for a demo.
```

## Files or settings it creates / changes / deletes
- creates: `Desktop-Demo/sample-invoice.txt`
- changes: none
- deletes: none

## Scripts it runs
None.

## How the person can tell it worked
The file shows in the Computer tab in the Grok Bots app, with the sample invoice inside.

## How to undo
Delete `sample-invoice.txt`.
