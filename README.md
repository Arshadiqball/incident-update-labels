# incident-update-labels

People writing an incident update with the required labels.

The draft contains every required label.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/incident-update-labels
```

Manual:

```bash
cp -r skills/incident-update-labels ~/.claude/skills/incident-update-labels
```

## Command

```bash
python skills/incident-update-labels/scripts/check.py check skills/incident-update-labels/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
