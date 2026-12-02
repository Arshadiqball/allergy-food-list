---
name: allergy-food-list
description: "Checks a school allergy note against the parent's own list. Use when writing an allergy list for a school, a camp, or a caregiver."
license: MIT
---

# Allergy list

Every food in the note is on the parent's list.

This is for Parents sending a school the foods they already listed. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "peanuts",
    "milk",
    "eggs",
    "sesame"
  ],
  "picked": [
    "peanuts",
    "milk",
    "eggs"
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
