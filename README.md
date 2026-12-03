# experiment-note

People recording what a test actually showed.

The result line is copied from the experiment log.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/experiment-note
```

Manual:

```bash
cp -r skills/experiment-note ~/.claude/skills/experiment-note
```

## Command

```bash
python skills/experiment-note/scripts/check.py check skills/experiment-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
