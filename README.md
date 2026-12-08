# calorie-tracking-

A Claude skill for logging meals and weight into a Google Sheet calorie tracker.

## What it does

- Logs meals you describe in plain language ("for breakfast I had two eggs and toast") and estimates protein, fat, carbs and calories for each item.
- Tracks daily calorie and protein progress against your goals, with a warning as you near the calorie goal and grades for each day.
- Logs your daily weight and reports the change since your last weigh-in.
- Runs a short onboarding the first time (spreadsheet link, location/time zone, age, goals, lb or kg), and can walk you through building the spreadsheet from scratch.

## Contents

- [`calorie-tracker/SKILL.md`](calorie-tracker/SKILL.md): the skill itself, including the spreadsheet layout and formulas.

## Using it

Add the `calorie-tracker` folder as a skill in Claude, connect Google Sheets, then tell Claude what you ate.
