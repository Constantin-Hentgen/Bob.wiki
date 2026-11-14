Meals and Nutrition
===================

[Since v3.0.0]

Running Coach suggests meals, keeps your shopping list and kitchen stock, logs what you eat and computes its nutrients. The coach's stance is supportive: it encourages eating enough to fuel training and looks at long-term trends, not single days.

### Eat

`/eat` (and the automatic suggestions at [`EAT_SUGGEST_TIMES`](Configuration#meal-suggestion-times)) proposes three dishes for the meal you're about to eat: quick, relaxed, indulgent. The meal depends on the time: breakfast before 10:30, lunch until 15:30, snack until 17:30, then dinner.

* Each dish is a button. Picking one sends the recipe, takes its ingredients out of the stock and logs the meal.
* Asking `/eat` again within two hours shows the same options, with « 🔄 Autre chose » for new ones.
* After [`SHOP_LAST_CALL`](Configuration#shop-last-call) and before 07:00, dishes only use what's in stock.
* Automatic suggestions are skipped when the meal is eaten elsewhere (e.g. lunch on office days, from the coach's memory and calendar), already logged, or just asked with `/eat`.
* Recipes are based on the French Wikibooks cookbook when a close recipe exists, and end with a 📖 link to it.

### Shopping list

`/shopping` builds a list for the coming days from your goals, your sessions and your stock, with the days it covers and an estimated cost. It arrives as a checklist grouped by aisle: tap an item when it's in the basket, « 🧹 Tout décocher » resets it. Edit it in chat (« enlève le poisson », « j'ai déjà les bananes »). With [`RADICALE_SHOPPING_URL`](Configuration#shopping-calendar-url), the list is also one event in your shopping calendar, kept in sync. `/recipes` gives meal-prep recipes for it, planned around your [`MEAL_BOXES`](Configuration#meal-prep-boxes).

### Stock

Ticked items enter the stock; tell the coach what you buy, finish or cook and he updates it. Fresh items get a keep-by date; at [`PANTRY_CHECK_TIME`](Configuration#keep-by-check-time), items that reached it come with « ✅ » (still there, date pushed back) and « 🗑️ Fini » buttons. Items left unanswered for 3 days leave the stock. `/stock` shows it.

### Food log

When no meal is logged around a meal time ([`MEAL_CHECK_TIMES`](Configuration#meal-question-times)), the bot asks « tu as mangé quoi ? » with one button per likely dish (ready meal boxes first, then dishes it suggested in the last 36 h) and « 🙅 Sauté ». Or answer in text or voice. Picking a dish from `/eat` counts as eating it, and a meal question due within the hour after picking waits until that hour has passed.

### Nutrition

Meals are stored with each food and its estimated weight, matched to the [ANSES Ciqual 2020](Integrations#ciqual) table bundled in [`running_coach/data`](https://github.com/Constantin-Hentgen/Running-Coach/tree/main/running_coach/data). The model only estimates portions; [`nutrition.py`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/running_coach/nutrition.py) computes energy, protein, carbs, fat, sugars, fiber and salt. `/nutrition` shows today and the 7-day average.

**Note:** Weights outside 1–2000 g and foods not found in Ciqual are left out of the totals and reported back to the model.

### Energy balance

Tell the coach your weight, height, birth year and sex once. Needs are estimated as resting metabolism (Mifflin-St Jeor) × 1.4 plus the calories of your Dreeve runs that day, and compared with intake. Reference ranges: protein 1.4–1.8 g/kg, carbs 5–7 g/kg on run days.

### Evening check

At [`NUTRITION_CHECK_TIME`](Configuration#nutrition-check-time), the code checks the day: a main meal skipped or without any trace, a main meal under 250 kcal, intake under 75 % or over 140 % of needs, protein under 1.2 g/kg, or carbs under 4 g/kg on a run day. If something is off, the coach sends one short, kind message with an idea for tomorrow. Nothing is sent when the day is fine or nothing was logged.

### Dish of the week

At [`NEW_DISH_TIME`](Configuration#dish-of-the-week-time), the coach suggests one dish you've never had, picked to break what you eat most over the last 14 days, never suggested twice. Until you eat it, it can be one of the `/eat` options.
