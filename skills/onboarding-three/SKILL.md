---
name: onboarding-three
description: "Exactly three emails, days increase, and each email has at most one question. Numbers must be in the product facts. Use when writing an onboarding sequence or a welcome series."
license: MIT
---

# Three onboarding emails

Three emails. Day numbers increase. At most one question each. No number that is not in the facts.

This is for People writing a welcome sequence. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the product facts. Write three emails.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "facts": "The trial lasts 14 days.",
  "emails": [
    {
      "day": 0,
      "body": "Welcome. Your trial lasts 14 days."
    },
    {
      "day": 3,
      "body": "Here is the invoice check."
    },
    {
      "day": 7,
      "body": "Want a walkthrough of the same check?"
    }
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

Show the three emails and their days.

Ask: Ship it, or change it?
