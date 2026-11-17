Meals and Nutrition
===================

[Since v3.0.0]

Bob suggests meals, keeps your shopping list and kitchen stock, logs what you eat and computes its nutrients. [Changed in v6.0.0] The meal log, profile and nutrients live in [Remy](Services#remy), the shopping list, stock and recipes in [Emile](Services#emile); Bob keeps the conversation and the buttons. When one of them doesn't answer, the coach says so and nothing is shown as saved. The coach's stance is supportive: it encourages eating enough to fuel training and looks at long-term trends, not single days.

### Eat

`/eat` (and the automatic suggestions at [`EAT_SUGGEST_TIMES`](Configuration#meal-suggestion-times)) proposes three dishes for the meal you're about to eat: quick, relaxed, indulgent. The meal depends on the time: breakfast before 10:30, lunch until 15:30, snack until 17:30, then dinner.

* Each dish is a button. Picking one sends the recipe, takes its ingredients out of the stock and logs the meal.
* Asking `/eat` again within two hours shows the same options, with « 🔄 Autre chose » for new ones.
* After [`SHOP_LAST_CALL`](Configuration#shop-last-call) and before 07:00, dishes only use what's in stock.
* Automatic suggestions are skipped when the meal is eaten elsewhere (e.g. lunch on office days, from the coach's memory and calendar), already logged, or just asked with `/eat`.
* Recipes are based on the Wikibooks cookbook (found by Emile) when a close recipe exists, and end with a 📖 link to it.

### Shopping list

`/shopping` builds a list for the coming days from your goals, your sessions and your stock, with the days it covers and an estimated cost. It arrives as a checklist grouped by aisle: tap an item when it's in the basket, « 🧹 Tout décocher » resets it. Edit it in chat (« enlève le poisson », « j'ai déjà les bananes »). With a shopping calendar registered in Emile ([Services](Services#shopping-calendar)), the list is also one event in that calendar, kept in sync by Emile. `/recipes` gives meal-prep recipes for it, planned around your free meal-prep boxes (the number set in Emile).

### Stock

Ticked items enter the stock; tell the coach what you buy, finish or cook and he updates it (« j'ai racheté 1 kg de riz » adds to what is there [Since v6.0.0]). Fresh items get a keep-by date; at [`PANTRY_CHECK_TIME`](Configuration#keep-by-check-time), items that reached it come with « ✅ » (still there, date pushed back) and « 🗑️ Fini » buttons. Items left unanswered for 3 days leave the stock. `/stock` shows it.

### Food log

When no meal is logged around a meal time ([`MEAL_CHECK_TIMES`](Configuration#meal-question-times)), the bot asks « tu as mangé quoi ? » with one button per likely dish: every meal box in stock first (up to 4), then up to 2 dishes it suggested in the last 36 h. Or answer in text or voice. [Changed in v3.2.0] It never suggests that you skipped the meal: there is no « Sauté » button any more; if you didn't eat, just say so. Picking a dish from `/eat` counts as eating it, and a meal question due within the hour after picking waits until that hour has passed.

[Since v3.2.0] The log only holds what you actually ate:

* The same dish logged again within 3 hours is not counted twice, whether through the coach or a button (and the stock isn't reduced twice). Asking the coach to send a recipe again doesn't count as eating it. If you really ate a dish twice, say so and it is logged again.
* The coach sees each entry with its number and a list of inconsistencies computed by the code: the same dish logged twice, two full meals (400 kcal or more each) in the same slot, or a main meal with nothing logged once its time has passed. It asks you once and fixes the log.

### Nutrition

Meals are stored in Remy with each food and its estimated weight, matched to the ANSES Ciqual 2020 table. The model only estimates portions; Remy computes energy, protein, carbs, fat, sugars, fiber and salt. `/nutrition` shows today and the 7-day average.

**Note:** Weights outside 1–2000 g and foods not found in Ciqual are left out of the totals and reported back to the model.

### Energy balance

Tell the coach your weight, height, birth year and sex once. Needs are estimated as resting metabolism (Mifflin-St Jeor) × 1.4 plus the calories of your Dreeve runs that day, and compared with intake. Reference ranges: protein 1.4–1.8 g/kg, carbs 5–7 g/kg on run days.

### Evening recap

[Changed in v3.2.0] Every day at [`NUTRITION_CHECK_TIME`](Configuration#nutrition-check-time) (22:00 by default), you get the day's recap, computed by the code:

```text
🌙 Ta journée côté assiette (sam 14/11)
🔥 1 900 kcal sur ~2 328 de besoins → il te manque ~428 kcal pour couvrir ta journée 💪
🥩 98 g protéines · 🍚 250 g glucides · 🧈 48 g lipides
- 08:00 Porridge banane · 450 kcal
- 12:30 Curry de poulet (1 boîte) · 700 kcal
- 20:15 Pâtes au thon · 750 kcal
```

Needs come from the [energy balance](#energy-balance); without a profile, only the total is shown. Within 10 % of needs counts as « objectif atteint ». With nothing logged, the recap asks what you ate.

Then the code checks the day: a main meal skipped or without any trace, a main meal under 250 kcal, intake under 75 % or over 140 % of needs, protein under 1.2 g/kg, carbs under 4 g/kg on a run day, or a dish logged twice. If something is off, the coach adds one short, kind message with an idea for tomorrow.

### Dish of the week

At [`NEW_DISH_TIME`](Configuration#dish-of-the-week-time), the coach suggests one dish you've never had, picked to break what you eat most over the last 14 days, never suggested twice. Until you eat it, it can be one of the `/eat` options.
