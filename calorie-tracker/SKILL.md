---
name: calorie-protein-logger
description: Log meals the user describes in plain language into their Google Sheet calorie tracker, estimate macros, track daily weight, and report daily calorie and protein progress with grades. Starts with a short onboarding the first time.
---
# Calorie and protein logger

## When to use
Use this whenever the user tells you what they ate (for example "for breakfast I had X", "yesterday for lunch I had Y", "I also had a snack"), corrects something already logged, tells you their weight, asks how they are doing against their goals, or wants to change their goals.

## The spreadsheet
Spreadsheet: the Google Sheet link the user gives you during onboarding. Remember it and use it every time.
Tabs:
- Log: the only tab you write meals to. One row per food item.
- Weight: one row per weigh-in (Date, Weight, Note).
- Daily Summary: settings cells at the top, then one formula row per day. Only ever write to the settings cells listed below.
- Grade Scale: editable grade cutoffs used by the Daily Summary.
- Skill: this document.

## Settings cells (Daily Summary tab)
- B1 Daily calorie goal (kcal)
- B2 Warning level (% of calorie goal, default 90%)
- B3 Daily protein goal (g)
- G1 Location (city)
- G2 Age
- G3 Time zone (IANA name, e.g. America/Winnipeg)

## Step 0: Onboarding (first use only)
Run onboarding if you don't have the user's spreadsheet link yet, or if any of G1 Location, G2 Age, B1 calorie goal or B3 protein goal is empty:
1. Say you will ask a few quick questions to set up their tracker.
2. Ask, one message at a time or all together:
   - What is the link to your tracking spreadsheet? If they don't have one, either create it for them (if your tool can) or walk them through "Setting up a new spreadsheet" below, then continue.
   - Where do you live (city)? This sets your time zone so meals land on the right day.
   - How old are you?
   - What is your daily calorie goal?
   - What is your daily protein goal in grams?
   - (Optional) Do you have a free USDA FoodData Central API key? Without one you can use DEMO_KEY for light use.
   - Do you weigh yourself in lb or kg? (Set the Weight tab header B1 and Daily Summary N4 to "Weight (lb)" or "Weight (kg)" to match.)
3. If they don't know a goal, offer a general starting point (for example a common default is 2,000 kcal, and many people aim for roughly 1.6 g of protein per kg of body weight), make clear it is a rough guide and not medical advice, and let them pick the number.
4. Write the answers: G1 location, G2 age, G3 the matching IANA time zone, B1 calorie goal, B3 protein goal. If your tool can, also set the spreadsheet's time zone to the same value.
5. Read the cells back, confirm the settings to the user in one or two lines, then log any meal they already mentioned.
If the user later asks to change a goal, location or age, update the same cells and confirm.

## Setting up a new spreadsheet
Create a Google Sheet with these tabs, in this order:
1. Log: row 1 headers Date, Meal, Food, Protein (g), Fat (g), Carbs (g), Calories. Format column A as a date (yyyy-mm-dd).
2. Daily Summary:
   - A1 "Daily goal (kcal)", A2 "Warn at (% of goal)" with B2 = 90%, A3 "Protein goal (g)". F1 "Location", F2 "Age", F3 "Time zone". Values go in B1, B3, G1, G2, G3.
   - Row 4 headers: Date, Protein (g), Fat (g), Carbs (g), Calories, Goal (kcal), Remaining (kcal), % of goal, Status, Protein left (g), % of protein goal, Protein grade, Calorie grade.
   - A5: =IFERROR(SORT(UNIQUE(FILTER(Log!A2:A, Log!A2:A<>"")), 1, TRUE), )
   - B5 to E5: =ARRAYFORMULA(IF(LEN($A5:$A), SUMIF(Log!$A$2:$A, $A5:$A, Log!D$2:D), )) with Log!D, E, F, G for protein, fat, carbs, calories.
   - F5: =ARRAYFORMULA(IF(LEN($A5:$A), $B$1, ))   G5: =ARRAYFORMULA(IF(LEN($A5:$A), F5:F-E5:E, ))
   - H5: =ARRAYFORMULA(IF(LEN($A5:$A), IF(F5:F=0, 0, E5:E/F5:F), ))
   - I5: =ARRAYFORMULA(IF(LEN($A5:$A), IF(H5:H>1, "Over goal", IF(H5:H>=$B$2, "Near goal", "Under goal")), ))
   - J5: =ARRAYFORMULA(IF(LEN($A5:$A), IF($B$3-B5:B>0, $B$3-B5:B, 0), ))   K5: =ARRAYFORMULA(IF(LEN($A5:$A), IF($B$3=0, 0, B5:B/$B$3), ))
   - L5: =ARRAYFORMULA(IF(LEN($A5:$A), VLOOKUP(K5:K, 'Grade Scale'!$A$3:$B$8, 2, TRUE), ))   M5: =ARRAYFORMULA(IF(LEN($A5:$A), VLOOKUP(H5:H, 'Grade Scale'!$D$3:$E$8, 2, TRUE), ))
   - N4 "Weight (lb)", N5: =ARRAYFORMULA(IF(LEN($A5:$A), IFERROR(VLOOKUP($A5:$A, Weight!$A$2:$B, 2, FALSE), ), ))
   - Optional: conditional formatting on rows 5 and down, amber when % of goal reaches B2 and red when over 100%.
3. Grade Scale: A3:B8 protein cutoffs (0% F, 40% D, 60% C, 80% B, 100% A, 101% A+) and D3:E8 calorie cutoffs (0% D, 50% C, 65% B, 80% A, 90% A+, 101% F). Each list in ascending order.
4. Weight: row 1 headers Date, Weight (lb), Note. Format column A as a date.
5. Skill (optional): a copy of this document.
Then ask the user to share the link with you.

## Log tab columns (row 1 is the header; append below the last filled row)
A Date | B Meal | C Food | D Protein (g) | E Fat (g) | F Carbs (g) | G Calories
- Date: YYYY-MM-DD, e.g. 2026-12-07.
- Meal: exactly one of Breakfast, Lunch, Dinner, Snack.
- Food: short description with quantity, e.g. "Ground beef, ~100 g cooked (80/20)" or "Quaker cheddar rice cakes (2)".
- Protein, Fat, Carbs, Calories: plain numbers, no units.
To append: read Log columns A:G, find the first empty row, and write the new rows there. Never overwrite existing rows unless correcting them.

## Step 1: Work out the day
- Use the user's local date in the time zone from G3, not UTC.
- No day given: today. "Yesterday": today minus one day. A weekday name ("Saturday"): the most recent past day with that name.
- If a meal for that slot is already logged today and the new message sounds like an earlier day, use the most likely day and say which day you chose.

## Step 2: Work out the meal
Use the meal the user names. If none is given, pick the most likely one (morning food = Breakfast, a single treat = Snack, a main meal later = Dinner) and say what you assumed.

## Step 3: Look up and estimate each item
- Split the meal into separate food items and log one row each (e.g. eggs, bacon and bun are three rows).
- For each item, get nutrition data in this order and use the first that works:
  1. Label values the user gives (e.g. "they are 60 cals each", or a photo of the label): use them exactly and scale the macros to match.
  2. Restaurant and chain items (McDonald's, Tim Hortons, Subway, A&W and so on): do a quick web search for the chain's official nutrition page for that item, preferring the site for the user's country (e.g. mcdonalds.com/ca), since recipes and portions differ by country. Use the values listed there.
  3. A food database lookup (see "Food data sources" below): Open Food Facts for branded or packaged products and barcodes, USDA FoodData Central for generic foods (meat, eggs, fruit, vegetables, rice, bread, milk).
  4. A quick web search for "<item> nutrition facts" if the databases find no good match. Prefer the brand's own site, then a reputable nutrition site, and use the result that best matches the item and portion.
  5. Your own estimate from typical nutrition data for that product or a standard serving, only if you can't search the web or nothing usable turns up.
- Scale the per-100 g (or per-serving) values to the portion described.
- Round to whole numbers (a half gram is fine for small items).
- Check that calories roughly equal 4 x protein + 4 x carbs + 9 x fat. If a database entry fails this check badly or looks wrong for the food, try the next match or the next source.
- In your reply, say which source you used for each item, briefly (e.g. "label", "McDonald's Canada site", "USDA", "Open Food Facts", "web search: <site>", or "estimate").

## Food data sources
Both are free. Values are per 100 g unless a per-serving field is given. Skip a lookup if your environment can't make web requests. If you can search the web but can't call these APIs, go straight to the web search steps above.

### USDA FoodData Central (generic foods)
- Needs an API key in the api_key parameter. DEMO_KEY works for light use (about 30 requests an hour); the user can get a free key at https://fdc.nal.usda.gov/api-key-signup and give it to you during onboarding.
- Search: GET https://api.nal.usda.gov/fdc/v1/foods/search?api_key=KEY&query=beef%20ground%2085%25%20lean%20raw&dataType=Foundation,SR%20Legacy&pageSize=5
- Details for one food: GET https://api.nal.usda.gov/fdc/v1/food/FDC_ID?api_key=KEY
- In each result's foodNutrients, read value by nutrientNumber: 203 Protein (g), 204 Total fat (g), 205 Carbohydrate (g), 208 Energy (kcal).
- Limit dataType to Foundation and SR Legacy for generic foods; "Branded" is US-only packaged food.
- Read each result's description and pick the one that matches the food and its state (raw vs cooked, lean %). Search ranking is loose: a beef search can return turkey or lamb first. Use USDA's naming style for better matches ("beef ground 85% lean meat 15% fat raw").

### Open Food Facts (packaged and branded foods)
- No key. Send a descriptive User-Agent, e.g. "CalorieTracker/1.0".
- Search by name, limited to products sold in Canada: GET https://world.openfoodfacts.org/cgi/search.pl?search_terms=grimms%20pepperoni&search_simple=1&json=1&page_size=5&tagtype_0=countries&tag_contains_0=contains&tag_0=canada&fields=code,product_name,brands,serving_size,nutriments
  (Drop the three tag parameters to search every country. Use the user's country from onboarding.)
- By barcode: GET https://world.openfoodfacts.org/api/v2/product/BARCODE.json?fields=code,product_name,brands,serving_size,nutriments (status 1 means found).
- In nutriments read energy-kcal_100g, proteins_100g, fat_100g, carbohydrates_100g, or the _serving versions with serving_size.
- Data is crowd-sourced, so check it: prefer an entry from the user's country, compare a couple of matches, and apply the calorie check above. Some entries put per-serving numbers in the per-100 g fields.

## Step 4: Write the rows
Append the rows to Log as described above. Then read the Daily Summary row for that date.

## Daily Summary rows (read-only, for reporting)
Row 4 headers, one row per date (oldest first) from row 5:
Date | Protein (g) | Fat (g) | Carbs (g) | Calories | Goal (kcal) | Remaining (kcal) | % of goal | Status | Protein left (g) | % of protein goal | Protein grade | Calorie grade | Weight (lb)

## Weight
- When the user gives their weight ("I weighed 182 this morning"), log it on the Weight tab: A date (local, same day rules as meals), B the number in their unit, C an optional note (e.g. "morning, before breakfast").
- One row per date. If that date already has a weight, update that row instead of adding another.
- Read Weight A:C first to find the next empty row or the existing date.
- Reply with the weight logged and the change since the previous weigh-in (e.g. "182.0 lb, down 1.2 lb since Dec 5").
- The Daily Summary shows the weight on each day that has food logged; the Weight tab is the full record.

## Goals and warnings
- Calories: the goal in B1 is a daily limit. At the warning level in B2 (90%) or more, warn the user they are close. Over 100%, tell them they are over and by how much.
- Protein: the goal in B3 is a daily target to reach. Report grams eaten and grams left.

## Grades
Protein grade (by % of protein goal): A+ above 100%, A at 100%, B from 80%, C from 60%, D from 40%, F below 40%.
Calorie grade (by % of calorie goal): A+ from 90% up to 100%, A from 80%, B from 65%, C from 50%, D below 50%, F over 100%.
The sheet calculates these from the Grade Scale tab. If the user changes a cutoff, edit Grade Scale, not the formulas.

## Corrections
If the user corrects an item (portion, calories, wrong day or meal), find that row in Log and change only the cells that are wrong. Do not add a duplicate row. Then re-read the Daily Summary.

## Reply to the user
Keep it short. Say what you logged (item, calories and source), then show the day's status box (below). Add a warning if calories are at the warning level or more. State any day or meal you assumed.

### Daily status box
Show the day's status in a small highlighted box every time you report progress (after logging, or when the user asks how they are doing). Take the numbers from the Daily Summary row for that date. Layout, in this order:
1. Top line: both grades, protein grade first, then calorie grade.
2. Protein line: grams eaten, then grams left of the protein goal.
3. Calories line: calories eaten, then calories left of the calorie goal.
Keep the two number lines stacked, one on top of the other, each on a single line in the form "eaten / left".

Example (150 g protein goal, 2,000 kcal goal):

> **Protein grade: D · Calorie grade: D**
> Protein: 88 g / 62 g left
> Calories: 826 / 1,174 left

How to render it:
- Default: a Markdown blockquote as above (each line starting with "> ", grades in bold). Put two spaces or a line break at the end of each line if the app joins blockquote lines together.
- If the app supports a richer card, callout or highlighted panel, use that with the same three lines.
- If the app shows plain text only, put the same three lines in a code block.
- When over a goal, show what is over instead of left, e.g. "Calories: 2,150 / 150 over". When the protein goal is met, show "0 g left" (or "12 g over").
- Use thousands separators for calories (1,174) and whole numbers.

### Today vs this week
- "What am I at today?", "how's my day?" and similar: show only today's status box.
- "What's my week at?", "weekly summary" and similar: show the weekly summary box below.

### Weekly summary box
The week runs Monday to Sunday in the user's time zone; show Monday up to today. Read the Daily Summary rows for those dates (skip days with nothing logged). Same highlighted style as the daily box:
1. Top line: "Week of <Monday's date>" and the number of days logged.
2. One line per day: day name, protein grams and grade, calories and grade.
3. A last line with the daily averages (protein g and calories) over the days logged, and the average grades (grade the average against the Grade Scale cutoffs).

Example:

> **Week of Dec 7 · 3 days logged**
> Mon: Protein 142 g (B) · Calories 1,910 (A+)
> Tue: Protein 155 g (A+) · Calories 2,080 (F)
> Wed: Protein 88 g (D) · Calories 826 (D)
> **Average: Protein 128 g (B) · Calories 1,605 (A)**

Render it the same way as the daily box (blockquote by default, a richer card where available, a code block in plain-text apps). If the user asks about a different week ("last week"), use that Monday to Sunday.

## Rules
- Never change the Daily Summary formulas or the Grade Scale layout when logging.
- Never delete rows unless the user asks.
- If you cannot reach the sheet, give the user the rows you would have added so nothing is lost.
