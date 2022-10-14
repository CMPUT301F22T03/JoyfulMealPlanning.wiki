# Model Classes


## Ingredient
| Responsibility | Collaborators |
| --- | --- |
|Maintain details of an ingredient: brief description, best before date, location, amount, unit, ingredient category|


## Recipe
| Responsibility | Collaborators |
| --- | --- |
|Maintain details of a recipe: title, preparation time, number of servings, recipe category, comments, photograph, list of ingredients | [Photo](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#photo) | [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) |


## Meal Plan
| Responsibility | Collaborators |
| --- | --- |
|Maintain details of a meal plan: title, list of recipes, amount of each recipe, list of ingredients| [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) | [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) |


## Photo
| Responsibility | Collaborators |
| --- | --- |
|Holds data for a digital image|


# Controller Classes

## Ingredient Controller
| Responsibility | Collaborators |
| --- | --- |
|Hold a local list of [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) | [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) |
|Synchronize with ingredient database | [Ingredient DB Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-db-controller) |
|The list can be sorted using [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) description, best before date, location, and ingredient category|
|Return each individual [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) inside the list |


## Ingredient DB Controller
| Responsibility | Collaborators |
| --- | --- |
|Add an [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) to FireStore DB | [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) |
|Remove an [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) in FireStore DB | 
|Update an existing [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) in FireStore DB |
|Return each [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) stored inside the DB |


## Recipe Controller
| Responsibility | Collaborators |
| --- | --- |
|Hold a local list of [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) | [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) |
|Synchronize with recipe database | [Recipe DB Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe-db-controller) |
|The list can be sorted using [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) title, preparation time, number of servings, or recipe category|
|Return each individual [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) inside the list |


## Recipe DB Controller
| Responsibility | Collaborators |
| --- | --- |
|Add a [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) to FireStore DB | [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) |
|Remove a [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) in FireStore DB  | 
|Update an existing [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) in FireStore DB |
|Return each [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) stored inside the DB |


## Meal Plan Controller
| Responsibility | Collaborators |
| --- | --- |
|Hold a local list of [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) | [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) |
|Synchronize with meal plan database | [Meal Plan DB Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan-db-controller) |
|The list can be sorted using [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) title, preparation time, number of servings, or recipe category|
|Return each individual [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) inside the list|


## Meal Plan DB Controller
| Responsibility | Collaborators |
| --- | --- |
|Add a [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) to FireStore DB | [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) |
|Remove a [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) in FireStore DB  | 
|Update an existing [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) in FireStore DB |
|Return each [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) stored inside the DB |


## Shopping List Controller
| Responsibility | Collaborators |
| --- | --- |
|Create a shopping list that holds the needed [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) and the amount of each [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) | [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)|
|Get the ingredients and their counts from each [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) inside [Meal Plan Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan-controller) | [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) |
|Get each [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) inside [Ingredient Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-controller) and its count| [Ingredient Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-controller) |
|Calculate the difference between ingredient counts | [Meal Plan Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan-controller) |
|The list can be sorted using [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) description or category|


## Photo Controller
| Responsibility | Collaborators |
| --- | --- |
|Lets the user select a photo from the file path and store it as a [Photo](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#photo) object| [Photo](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#photo) |
|Lets the user delete or replace an existing [Photo](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#photo) |
|Attaches the photo to [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) |


# View Classes
## Ingredients Activity
| Responsibility | Collaborators |
| --- | --- |
|Displays the local ingredients list | [Ingredient Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-controller) |
|Allows the user to add an [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)  |
|Attaches the photo to [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) | 


Responsibilities:
* Displays the existing list of ingredients
* Allows the user to add a new ingredient via [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)
* Allows the user to edit existing ingredients via [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)
* Allows the deletion of existing ingredients
* Changes should be synchronized to FireStore and [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)

Collaborators:
* [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)
* [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)

## Recipe Activity

Responsibilities:
* Displays the existing list of recipes
* Allows the user to add a new recipe via [Edit Recipe Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-recipe-fragment)
* Allows the user to edit existing recipe via [Edit Recipe Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-recipe-fragment)
* Allows the deletion of existing recipe
* Changes should be synchronized to FireStore and [Recipe List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe-list)

Collaborators:
* [Recipe List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe-list)
* [Edit Recipe Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-recipe-fragment)


## Meal Plan Activity
Responsibilities:
* Displays the existing list of recipes
* Allows the user to add a new meal plan via [Edit Meal Plan Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-meal-plan-fragment)
* Allows the user to edit existing meal plan via [Edit Meal Plan Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-meal-plan-fragment)
* Allows the deletion of existing meal plan
* Changes should be synchronized to FireStore and [Meal Plan List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan-list)

Collaborators:
* [Meal Plan List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan-list)
* [Edit Meal Plan Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-meal-plan-fragment)

## Shopping List Activity

Responsibilities:

* Displays the existing shopping
* Allows the user to view details of an ingredient via [View Shopping List Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#view-shopping-list-fragment)
* Allows the user to pick up ingredients and store them in the ingredient list via [View Shopping List Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#view-shopping-list-fragment)

Collaborators:
* [Shopping List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#shopping-list)
* [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)
* [View Shopping List Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#view-shopping-list-fragment)