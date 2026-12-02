---
name: shot-record-list
description: "Checks a vaccine list against the card you typed in. Use when a school or camp asks which vaccines are on the card."
license: MIT
---

# Vaccine names

Every name is on the card you pasted. This does not recommend a vaccine.

This is for People copying vaccine names off a card. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "MMR",
    "Tdap",
    "flu",
    "varicella"
  ],
  "picked": [
    "MMR",
    "Tdap",
    "flu"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the kept items. Anything not on the source list stays off.

Ask: Ship it, or change it?
