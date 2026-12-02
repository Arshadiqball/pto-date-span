# pto-date-span

People requesting time off they put on a calendar.

The return date is after the start date, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pto-date-span
```

Manual:

```bash
cp -r skills/pto-date-span ~/.claude/skills/pto-date-span
```

## Command

```bash
python skills/pto-date-span/scripts/check.py check skills/pto-date-span/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
