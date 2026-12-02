# onboarding-three

People writing a welcome sequence.

Three emails. Day numbers increase. At most one question each. No number that is not in the facts.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/onboarding-three
```

Manual:

```bash
cp -r skills/onboarding-three ~/.claude/skills/onboarding-three
```

## Command

```bash
python skills/onboarding-three/scripts/check.py check skills/onboarding-three/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
