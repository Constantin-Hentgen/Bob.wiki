Shopping List
=============

[Since v3.0.0] [Changed in v7.0.0: shopping list only]

Bob builds your shopping list around your goals and sessions and gives you batch-cooking recipes for it. The list, its checklist and the recipes live in [Emile](Services#emile); Bob keeps the conversation and the buttons. When Emile doesn't answer, the coach says so and nothing is shown as saved.

[Removed in v7.0.0] Bob no longer tracks food: no meal log, `/eat`, `/nutrition`, « tu as mangé quoi ? », meal ideas before meals, evening nutrition recap, dish of the week or kitchen stock. The coach still gives food advice when you ask, and respects the preferences, diets and allergies in its memory. See [Removed food settings](Configuration#removed-food-settings).

### Shopping list

`/shopping` builds a list for the coming days (7 by default, `/shopping 3` for 3) from your goals, your sessions and the preferences in memory, with the days it covers and an estimated cost. It arrives as a checklist grouped by aisle: tap an item when it's in the basket, « 🧹 Tout décocher » resets it. `/list` shows the current checklist again.

Edit it in chat (« enlève le poisson », « ajoute du pain », « j'ai déjà les bananes »): the coach changes the current list without rebuilding it.

With a shopping calendar registered in Emile ([Services](Services#shopping-calendar)), the list is also one event in that calendar, kept in sync by Emile. A shopping list never goes into the training calendar.

### Recipes

`/recipes` gives 4 to 6 easy batch-cooking recipes for the current list, planned so that each cooking session fills at most the number of meal-prep boxes set in Emile, with breakfast and snack ideas. They are generated once per list and shown again for free; `/recipes new` gives different ones. Recipes are sent as text, without buttons.

Recipes can be based on the Wikibooks cookbook (found by Emile) when a close recipe exists, and then end with a 📖 link to it.
