# October 6
* Can we only select ingredients we have already made from the ingredients list for recipes?
> The new ingredient should just be added. I can have a recipe with
ingredients that aren't in storage and haven't appeared before.

* Can we add single ingredients to meal plans or just recipes
> Both. Certain ingredients could be part of a meal by itself.

* How many meals per day? Unlimited?
> Yes, multiple meals per day. Six is a reasonable limit. Each meal
might involve a number of recipes or individual ingredients.

* Do you need to have enough ingredients to add the recipe to your meal plan? What should happen with the missing ingredients?
> Putting unavailable ingredients on the shopping list with confirmation.

* What are ingredient categories? Can we create any category?
> That should be user defined.

* Should each ingredient in the list hide some of it's information? What at minimum needs to be shown?
> As much information as possible, to reduce having to view each one individually for further details.

# October 11
* (US 01.06.01) How do we sort ingredient category? Does this mean **filter** by ingredient category?
> This is sorting. For example, all ingredients with category "fruit" would appear before those with category "vegetable".

* Do we need state to be retained between app restarts? Do we need user accounts?
> Yes for persistence. Signing up for accounts might be needed, so data can be distinguished between different users in Firestore.

* DO we allow 0 count of ingredients?
> For the storage, yes. Leave it to the user to delete it if they want, or keep it to remind them to buy more.

* Is description just the name of the ingredients? If not, how do we sort based on description?
> Description is whatever the user decides it to be, so you sort alphabetically based on the text. For example, the description "salmon
pink/farmed" would sort before "salmon sockeye/wild".

* How many categories can an ingredient be a part of? If so, is there a limit to how many categories an ingredient be a part of? Is there a limit to how many categories the user can create? 
> If any category, one. I'm open to more, but you should explain the tradeoffs. Categories are user-defined, so there's no limit.

* (US 03.02.01) Are serving sizes restricted to integers?
> In a recipe, servings are counts, so integer is okay there. In a meal plan, if scaled, perhaps not. For example, a kid might eat half an
adult serving of some recipe within some meal.

* Will we be marked on user experience?
> As long as the UI is reasonably intuitive, you should be fine.