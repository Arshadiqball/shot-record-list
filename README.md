# shot-record-list

People copying vaccine names off a card.

Every name is on the card you pasted. This does not recommend a vaccine.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/shot-record-list
```

Manual:

```bash
cp -r skills/shot-record-list ~/.claude/skills/shot-record-list
```

## Command

```bash
python skills/shot-record-list/scripts/check.py check skills/shot-record-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
