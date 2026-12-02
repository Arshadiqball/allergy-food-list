# allergy-food-list

Parents sending a school the foods they already listed.

Every food in the note is on the parent's list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/allergy-food-list
```

Manual:

```bash
cp -r skills/allergy-food-list ~/.claude/skills/allergy-food-list
```

## Command

```bash
python skills/allergy-food-list/scripts/check.py check skills/allergy-food-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
