# Data Model
## Ingredient
Responsibilities:
* Maintain details of an ingredient
  * brief description
  * best before date
  * location
  * amount
  * unit
  * ingredient category

|Ingredient|
| Responsibility | Collaborators |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |

Collaborators:
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)
* [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)


|## Ingredient|
| Responsibility | Collaborators |
| --- | --- |
|Maintain below details of an ingredient: |[Ingredient Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-controller) |
|brief description |
|best before date |
|location |
|amount |
|unit |
|ingredient category |


## Recipe
Responsibilities:
* Maintain details of a recipe
  * title
  * preparation time
  * number of servings
  * recipe category
  * comments
  * photograph
  * list of ingredients
  
Collaborators:
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)
* [Photo](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#photo)



|## Recipe|
| Responsibility | Collaborators |
| --- | --- |
|Maintain below details of a recipe: |[Recipe Controller](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe-controller) |
|title | [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) |
|preparation time |
|number of servings |
|recipe category |
|comments |
|photograph |
|list of ingredients|



## Meal Plan
Responsibilities:
* Maintain details of a meal plan
  * title
  * list of recipes 
  * amount of each recipe
  * list of ingredients

Collaborators:
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)





## Ingredient List

Responsibilities:
* Stores a list of ingredients to display separately,
the list should display some key elements from:
  * brief description
  * best before date
  * location
  * amount
  * unit
  * ingredient category

* Allows ingredients to be added to the list

* Overflow menu
  * View Ingredient button
  * Edit Ingredient button
    * [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)
  * Delete Ingredient button

* Allows ingredients to be deleted from the list
* Allows sorting using different [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) attributes.

Collaborators:
* [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)
* [Ingredient Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-activity)

## Recipe List
Responsibilities:
*Stores a list of meal plans to display separately,
the list should display some key elements from:
  * title
  * preparation time
  * number of servings
  * recipe category
  * comments
  * photograph
  * list of ingredients
*Allows recipes to be added to the list
*Allows recipes to be deleted from the list
* Overflow menu
  * View Recipe button
  * Edit Recipe button
    * [Edit Recipe Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-recipe-fragment)
  * Delete Recipe button
* Allows sorting using different [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) attributes.

Collaborators:
* [Edit Recipe Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-recipe-fragment)
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)
* [Recipe Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe-activity)


## Meal Plan List
Responsibilities:
*Stores a list of recipes to display separately,
the list should display some key elements from:
  * title
  * list of recipes 
  * amount of each recipe
  * list of ingredients
*Allows meal plan to be added to the list
*Allows meal plan to be deleted from the list
* Overflow menu
  * View meal plan button
  * Edit meal plan button
    * [Edit Meal Plan Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-meal-plan-fragment)
  * Delete meal plan button

Collaborators:
* [Edit Meal Plan Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-meal-plan-fragment)
* [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan)
* [Meal Plan Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan-activity)



## Shopping List
Responsibilities:
* Display a list of ingredients that need to be purchased based on the difference between the storage amount and meal plan.
* Amount of items inside the list can be decreased and items get deleted once the amount reaches 0.
* Allows sorting using different [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) attributes.

Collaborators:
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)
* [Shopping List Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#shopping-list-activity)

## Edit Ingredient Fragment
Responsibilities:
* Automatically determines whether this fragment is used to edit existing or add a new ingredient.
* Displays existing details of the selected [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) object if in edit mode.
* Returns a complete [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) if this fragment is in add mode.
* Allows user input to edit ingredient details
  * brief description
  * best before date
  * location
  * amount
  * unit
  * ingredient category
* Perform validation of the ingredient details
  * Ensure description is less than 30 characters.
  * Ensure location, category and unit are less than 20 characters.
  * Ensure best before date is a valid date.
  * Ensure amount is a valid Double.
* Returns a complete [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) if this fragment is in add mode.

Collaborators:
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)
* [Ingredient Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-activity)

## Edit Recipe Fragment
Responsibilities:
* Automatically determines whether this fragment is used to edit existing or add a new ingredient.
* Displays existing details of the selected [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) object if in edit mode.
* Allows user input to edit recipe details
  * title
  * preparation time
  * number of servings
  * recipe category
  * comments
  * photograph
* Allows the user to select multiple items from [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)
* Perform validation of the recipe details
  * Ensure title is less than 30 characters.
  * Ensure preparation time is a valid time.
  * Ensure number of servings is a valid integer.
  * Ensure category is less than 20 characters.
  * Ensure comments is less than 1000 characters.
  * Ensure photograph is selected from a file path and is a valid image file (.jpg, .png)
* Returns a complete [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe) object if this fragment is in add mode.

Collaborators:
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)
* [Photo](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#photo)
* [Recipe Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe-activity)

## Edit Meal Plan Fragment
Responsibilities:
* Automatically determines whether this fragment is used to edit existing or add a new ingredient.
* Displays existing details of the selected [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) object if in edit mode.
* Allows user input to edit recipe details
  * title
  * amount of each recipe
* Allows the user to select multiple items from [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)
* Allows the user to select multiple items from [Recipe List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe-list)
* Perform validation of the recipe details
  * Ensure title is less than 30 characters.
  * Ensure recipe amount is a valid integer.
* Returns a complete [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan) object if this fragment is in add mode.

Collaborators:
* [Meal Plan](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan)
* [Meal Plan Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#meal-plan-activity)


## View Shopping List Fragment
Responsibility:
* Automatically determines whether this fragment is used to view existing or add a picked-up new ingredient.
* Allows the user to view ingredient details if in view mode
  * brief description
  * best before date
  * location
  * amount
  * unit
  * ingredient categorydetails
* Prompts the user to enter deatils for the picked-up ingredient if in add mode
* Perform validation of the ingredient details
  * Ensure description is less than 30 characters.
  * Ensure location, category and unit are less than 20 characters.
  * Ensure best before date is a valid date.
  * Ensure amount is a valid Double.
* Returns a complete [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient) object if this fragment is in add mode.

Collaborators:
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)
* [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)
* [Shopping List Activity](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#shopping-list-activity)


## Photo
Responsibilities:

* Maintains data for a digital image

Collaborators:
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)

# UI Activities

## Ingredients Activity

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