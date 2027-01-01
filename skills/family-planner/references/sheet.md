# The sheet

Layout version 1. One Google Sheet named "Family planner" with eight tabs. Headings are in row 1, and each row holds one thing. There are no formulas.

| Tab | One row is | Headings, in order |
| :- | :- | :- |
| Settings | one setting | Setting, Person, Value, Note |
| Chores | one chore in the weekly list | Day, Chore, Person, Note |
| Dishes | one dish | Dish, Prep minutes, Cook minutes, Cost per portion, Cost checked on, Calories, Protein, Carbs, Fat, Steps, Allergens, Storage, Source, Rating, Last cooked, Note |
| Ingredients | one ingredient of one dish | Dish, Ingredient, Amount per portion, Unit, Category |
| Dinners | one dinner | Date, Dish, Portions, Portions for, Status, Note |
| Shopping | one item for one dinner, or one extra item | Item, Amount, Unit, Category, Dish, Dinner date, Status, Changed on, Note |
| Bills | one repeating cost | Bill, Amount, Months, Status, Note |
| Limits | one spending category | Category, Maximum per month, Note |

## Settings rows

| Setting | Person | Value |
| :- | :- | :- |
| City | empty | used for cost estimates |
| Country | empty | used for shop prices |
| Currency | empty | such as EUR |
| Week starts on | empty | such as Monday |
| Calendar | empty | the name of the shared calendar |
| Price source | empty | the address of a public price page, if the family uses one |
| Layout version | empty | 1 |
| Daily calories | the person's name | such as 2000, one row for each person |
| Dinner share | the person's name | the part of the day's calories for dinner, 35% unless changed |
| Does not eat | the person's name | allergies, diets and dislikes, if any |

## Allowed words

- Day: Monday to Sunday, or "Any day"
- Unit: g, ml, piece, tbsp, tsp
- Category in Ingredients and Shopping: Vegetables and fruit; Bread and bakery; Meat and fish; Dairy and eggs; Frozen; Dry goods; Cans and jars; Oils, spices and sauces; Breakfast and spreads; Baking; Snacks and sweets; Drinks; Household; Personal care; Other
- Status in Dinners: Suggested, Agreed, Cancelled
- Status in Shopping: To buy, At home, Bought, Cancelled
- Status in Bills: Active, Ended

## Values

- Dates are real dates. Amounts are numbers, without a unit or a currency sign.
- Calories, Protein, Carbs, Fat and Cost per portion are for one portion. Protein, Carbs and Fat are in grams.
- Months in Bills is how many months one payment covers: 1 for monthly, 3 for quarterly, 12 for yearly.
- "Portions for" says how the portions split, such as "Alex 1.2, Kim 1.5, extra 1". Portions is their sum.
- Steps holds all steps in one cell, one on each line.
- A dish name is the same in every tab.

## Changing the layout

A new detail is a new column on the right. A new area is a new tab. Never rename or move an existing heading.
