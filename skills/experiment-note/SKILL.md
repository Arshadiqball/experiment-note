---
name: experiment-note
description: "Copies the result from the experiment log. Use when writing an experiment note, an A/B result, or a test readout."
license: MIT
---

# Experiment note

The result line is copied from the experiment log.

This is for People recording what a test actually showed. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the log. Copy the result it states.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "log": "The new headline was opened by 42 of 200 visitors.",
  "lines": [
    "The new headline was opened by 42 of 200 visitors"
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

Show the result.

Ask: Ship it, or change it?
