Meals and Nutrition
===================

[Removed in v7.0.0] Bob is a running and training coach only. He no longer handles food at all.

### What was removed

* **Food monitoring and Remy** (earlier changes of v7.0.0): the meal log, `/eat`, `/stock`, `/nutrition`, « tu as mangé quoi ? », meal ideas before meals, the evening nutrition recap, the dish of the week, the kitchen stock and the dependency on the nutrition service Remy. See [Leaving Remy](Services#leaving-remy).
* **Shopping list and Emile** (v7.0.0): `/shopping`, `/list` and `/recipes`, the tools `save_shopping_list`, `edit_shopping_list` and `search_recipe`, the meal-box count and the shopping list in the coach's context, the nutrition memory category, and the dependency on the groceries service Emile. See [Leaving Emile](Services#leaving-emile).
* The matching settings: see [Removed food settings](Configuration#removed-food-settings).

### What remains

Nothing food-related. The system prompt tells the coach that he does not handle food; if you ask, he says so in one line, because he has no tool for it. Existing memories stay readable, and old food keys (`shopping`, `pantry`, `meals`, `profile`…) stay in the state file, untouched and ignored.
